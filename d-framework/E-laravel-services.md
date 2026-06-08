# Architecture Rules: Controller → Service → Action

## Overview

This document defines the rules for when and how to use Controllers, Services, and Action classes in a layered PHP application architecture.

---

## Layer Responsibilities

| Layer | Owns | Does NOT own |
|---|---|---|
| **Controller** | HTTP request/response, input validation, route binding | Business logic, DB queries |
| **Service** | Use case orchestration, entry point for business flows | HTTP concerns, direct DB queries |
| **Action** | One focused business operation or full use case | Orchestration of unrelated use cases |

---

## The Golden Rule

> **One user intent = One Action class.**
> A Service orchestrates use cases. An Action implements one.

---

## Decision Flow

```
Is this logic triggered by a user intent (create, submit, cancel, approve)?
│
├── YES → Put it in an Action class
│         └── Is any sub-step reused elsewhere?
│               ├── YES → Extract that sub-step to its own Action
│               └── NO  → Keep it as a private method inside the Action
│
└── NO  → Is it a simple read / query / transform with no reuse?
          ├── YES → Put it directly in the Service method
          └── NO  → Still consider an Action if it's complex enough to test in isolation
```

---

## Rules

### Rule 1 — Action = One User Intent

An Action class represents a **single, complete user intent**. It owns the full operation from start to finish.

```php
// ✅ Good — one intent, one Action
class CreateShipmentRequestAction
{
    public function execute(ShipmentDTO $dto): Shipment
    {
        $this->ensureUserCanShip($dto->userId);

        $cost = $this->calculateCost($dto);

        $shipment = Shipment::create([
            ...$dto->toArray(),
            'cost' => $cost,
        ]);

        $this->notifyCarrier($shipment);

        return $shipment;
    }

    private function ensureUserCanShip(int $userId): void { ... }
    private function calculateCost(ShipmentDTO $dto): float { ... }
    private function notifyCarrier(Shipment $shipment): void { ... }
}
```

```php
// ❌ Bad — splitting one intent into micro-Actions for no reason
class CreateShipmentRequestAction
{
    public function execute(ShipmentDTO $dto): Shipment
    {
        $this->validateUserAction->execute($dto->userId);      // overkill
        $this->calculateCostAction->execute($dto);             // overkill
        $this->persistShipmentAction->execute($dto);           // overkill
        $this->notifyCarrierAction->execute($shipment);        // overkill
    }
}
```

> Split only when a step is **reused** or **complex enough to deserve its own test**.

---

### Rule 2 — Service = Orchestrator, Not Implementor

The Service is the entry point for the outside world (Controller, Console, Job). It should be thin — it **delegates** to Actions, not implements.

```php
// ✅ Good — Service delegates to Action
class ShipmentService
{
    public function __construct(
        private CreateShipmentRequestAction $createShipmentRequest,
    ) {}

    public function create(array $data): Shipment
    {
        $dto = ShipmentDTO::fromArray($data);
        return $this->createShipmentRequest->execute($dto);
    }
}
```

```php
// ❌ Bad — Service implements complex business logic directly
class ShipmentService
{
    public function create(array $data): Shipment
    {
        // 40 lines of business logic living here
        $this->ensureUserCanShip($data['user_id']);
        $cost = $this->calculateCost($data);
        $shipment = Shipment::create([...$data, 'cost' => $cost]);
        $this->notifyCarrier($shipment);
        return $shipment;
    }
}
```

> If a Service method grows beyond ~10 lines of business logic, it likely needs an Action.

---

### Rule 3 — Controller = HTTP Layer Only

The Controller must never contain business logic. Its only job is to translate HTTP into domain calls and return a response.

```php
// ✅ Good
class ShipmentController extends Controller
{
    public function store(CreateShipmentRequest $request): JsonResponse
    {
        $shipment = $this->shipmentService->create($request->validated());
        return ShipmentResource::make($shipment)->response()->setStatusCode(201);
    }
}
```

```php
// ❌ Bad — business logic leaking into Controller
class ShipmentController extends Controller
{
    public function store(CreateShipmentRequest $request): JsonResponse
    {
        if (!$request->user()->canShip()) {
            return response()->json(['error' => 'Not allowed'], 403);
        }

        $cost = $request->weight * 1.5; // business logic in controller
        $shipment = Shipment::create([...$request->validated(), 'cost' => $cost]);

        return ShipmentResource::make($shipment)->response()->setStatusCode(201);
    }
}
```

---

### Rule 4 — Extract to a Sub-Action Only on Reuse

Do not split an Action into smaller Actions unless a piece of logic is needed in **more than one place**.

```php
// CalculateShipmentCostAction is reused → deserves its own class
class GetShipmentQuoteAction
{
    public function execute(ShipmentDTO $dto): float
    {
        return $this->calculateCost->execute($dto); // reused ✅
    }
}

class CreateShipmentRequestAction
{
    public function execute(ShipmentDTO $dto): Shipment
    {
        $cost = $this->calculateCost->execute($dto); // reused ✅
        $shipment = Shipment::create([...$dto->toArray(), 'cost' => $cost]);
        $this->notifyCarrier($shipment);
        return $shipment;
    }
}
```

> If the logic is only used in one Action → private method. If reused → its own Action class.

---

### Rule 5 — Skip the Action for Simple Operations

Not every Service method needs an Action. Simple reads, lookups, or transformations with no reuse live directly in the Service.

```php
// ✅ Fine in Service — simple, not reused, no complex logic
class OrderService
{
    public function getSummary(int $orderId): array
    {
        $order = Order::with('items')->findOrFail($orderId);

        return [
            'total' => $order->items->sum('price'),
            'count' => $order->items->count(),
        ];
    }
}
```

---

### Rule 6 — Actions Must Be Independently Testable

Each Action should be unit-testable in isolation, without booting the full application. This is one of their core benefits.

```php
// ✅ Test the Action directly, no HTTP, no Service
it('creates a shipment and notifies the carrier', function () {
    $action = new CreateShipmentRequestAction(...);
    $shipment = $action->execute(ShipmentDTO::fake());

    expect($shipment)->toBeInstanceOf(Shipment::class);
    // assert carrier was notified
});
```

---

### Rule 7 — Name Actions After Intent, Not Implementation

Action class names should describe **what the user is doing**, not how it works internally.

```php
// ✅ Intent-based names
CreateShipmentRequestAction
ApproveSelerProductAction
CancelSubscriptionAction
SubmitOrderAction

// ❌ Implementation-based names
InsertShipmentRowAction
RunShipmentPipelineAction
HandleProductAction
```

---

## Quick Reference

| Situation | Where does it go? |
|---|---|
| Simple read/query, used once | Service method |
| Complex business flow, user intent | Action class |
| Sub-step reused across multiple Actions | Its own Action class |
| Sub-step only used in one Action | Private method inside that Action |
| HTTP input/output, validation | Controller |
| Routing between use cases | Service |

---

## Full Example — Seller Creates a Product

```
POST /products
    └── ProductController::store()
            └── ProductService::create()
                    └── CreateProductAction::execute()
                            ├── ensureSellerIsVerified()        [private method]
                            ├── UploadProductImagesAction        [reused in UpdateProductAction]
                            ├── Persist product to DB           [private method]
                            └── NotifyAdminOfNewProductAction   [reused elsewhere]
```

```php
// Controller
class ProductController extends Controller
{
    public function store(CreateProductRequest $request): JsonResponse
    {
        $product = $this->productService->create($request->validated());
        return ProductResource::make($product)->response()->setStatusCode(201);
    }
}

// Service
class ProductService
{
    public function create(array $data): Product
    {
        $dto = ProductDTO::fromArray($data);
        return $this->createProductAction->execute($dto);
    }
}

// Action
class CreateProductAction
{
    public function execute(ProductDTO $dto): Product
    {
        $this->ensureSellerIsVerified($dto->sellerId);

        $images = $this->uploadProductImages->execute($dto->images);  // reused Action

        $product = Product::create([
            ...$dto->toArray(),
            'images' => $images,
        ]);

        $this->notifyAdminOfNewProduct->execute($product);  // reused Action

        return $product;
    }

    private function ensureSellerIsVerified(int $sellerId): void
    {
        $seller = Seller::findOrFail($sellerId);

        if (!$seller->isVerified()) {
            throw new UnverifiedSellerException();
        }
    }
}
```

---

## Summary

- **Always** use an Action for anything that represents a user intent
- **Never** put business logic in a Controller
- **Only** split an Action into sub-Actions when there is real reuse or isolated complexity
- **Keep** Services thin — they orchestrate, they do not implement
- **Name** everything after intent, not implementation