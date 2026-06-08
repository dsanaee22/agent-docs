# Modularity Boundary Rule

---

## 1. Purpose

This document defines the mandatory boundary rules between modules in the system.

The objective is to ensure that:

- Modules remain independent and maintainable.
- Internal implementation details are protected.
- Cross-module interactions stay predictable and controlled.
- Changes inside one module do not silently break other modules.
- The architecture scales without turning into tightly coupled chaos.

Each module must be treated as an isolated business unit with a clear public boundary.

---

## 2. Core Principle

A module may only be accessed through its **explicit public boundary**.

This means:

- Other modules may use only what a module intentionally exposes.
- Other modules must not directly rely on hidden internals.
- Internal structure may change at any time unless it is part of the public contract.

In short:

> A module is not a folder for organizing code.  
> A module is a protected business boundary.

---

## 3. Public vs Internal Elements

Each module contains two kinds of elements:

### 3.1 Public Elements

These are safe entry points intentionally exposed for use by other modules.

Examples:

- Public services
- Public contracts / interfaces
- Integration facades
- Shared DTOs specifically designed for cross-module communication
- Events intended for system-wide consumption
- Read models explicitly marked as reusable
- Enums/constants explicitly defined as shared

These elements form the module’s public API.

---

### 3.2 Internal Elements

These belong only to the module itself and must not be used directly by other modules.

Examples:

- Private action classes
- Internal repositories
- Internal models used only for local workflows
- Internal helper classes
- Internal policies, rules, calculators, processors
- Internal database structure assumptions
- Internal exceptions unless explicitly shared
- Internal caching keys and query logic

These elements are implementation details and may change without notice.

---

## 4. Dependency Rule

A module may depend only on another module’s **public boundary**.

Allowed dependencies:

- Public contracts
- Public services
- Integration facades
- Shared abstractions explicitly designed for reuse
- Published events
- Approved read-only query interfaces

Forbidden dependencies:

- Private action classes of another module
- Internal repositories of another module
- Internal Eloquent models used as implementation details
- Direct database table assumptions of another module
- Internal service classes not marked public
- Internal utility/helper classes of another module
- Any hidden workflow logic

---

## 5. Direction of Communication

Cross-module communication must be deliberate.

Modules should interact using one of the following approved patterns:

### 5.1 Service-to-Service via Public Service

A module calls another module through a public application/service layer.

Example:

- Cart module needs payment eligibility check
- Cart calls `PaymentPublicService`
- Cart does not call `VerifyPaymentMethodAction` directly

---

### 5.2 Contract-Based Dependency

A module depends on an interface or contract exposed by another module.

Example:

- Order module depends on `InventoryAvailabilityContract`
- Inventory module provides the implementation

This reduces coupling and protects internal changes.

---

### 5.3 Integration Facade

If interaction is complex, a dedicated integration facade must be created.

Example:

- Checkout needs pricing, inventory, coupon, shipping, and payment coordination
- Instead of accessing internals of each module, it should use dedicated facades

This is preferred for multi-step orchestration.

---

### 5.4 Event-Driven Communication

If direct synchronous dependency is not necessary, modules should communicate through domain/integration events.

Example:

- Payment completed
- Order module emits `OrderPaid`
- Notification module listens and sends notifications
- Loyalty module listens and grants points

This keeps modules decoupled.

---

## 6. Eloquent Model Boundary Rule

Direct cross-module usage of Eloquent models must be heavily restricted.

### Allowed

A model may be shared only if:

- It is explicitly designed as a shared model, or
- It is part of a stable public read interface, or
- It is used in a safe, read-only, tightly controlled way

### Forbidden

A module must not:

- Write business logic against another module’s internal model
- Depend on hidden relationships of another module’s model
- Assume another module’s model lifecycle or observers
- Use another module’s model as if it owns that business domain

### Preferred Alternative

Use:

- Public service methods
- Contracts
- Integration DTOs
- Query/read services

instead of direct model access.

---

## 7. Repository Boundary Rule

Repositories are internal by default.

That means:

- A repository belongs to the module that owns the data and workflow.
- Other modules must not call that repository directly.
- Repositories are implementation details, not integration points.

### Example

Forbidden:

- Payment module uses `CartRepository` directly

Why this is bad:

- Payment now knows cart storage details
- Payment becomes coupled to cart query structure
- Cart refactors may break payment
- Business ownership becomes blurred

Preferred:

- Payment asks Cart module through `CartPublicService` or `CartQueryContract`

---

## 8. Action Boundary Rule

Actions are internal implementation units unless explicitly marked otherwise.

That means:

- Actions should be used inside their own module only
- Cross-module action calls are forbidden by default
- Actions are not public APIs

### Example

Forbidden:

- Order module calls `ReserveInventoryAction` from Inventory module directly

Preferred:

- Order module calls `InventoryPublicService::reserve(...)`

Why:

- Inventory remains free to change its action structure
- Order stays dependent on stable behavior, not internal mechanics

---

## 9. Shared Abstraction Rule

If multiple modules require the same capability, the system must not solve this by leaking one module’s internals.

Instead, one of the following must be done:

- Extract a shared contract
- Create a shared abstraction
- Introduce an integration facade
- Publish a reusable domain service intentionally

Shared reuse must be **designed**, not accidentally discovered through internal classes.

---

## 10. Ownership Rule

Each business responsibility must have exactly one owner module.

Examples:

- Cart owns cart state and cart item rules
- Payment owns payment processing and transaction state
- Inventory owns stock availability and reservation logic
- Order owns order lifecycle
- Shipping owns shipment creation and tracking
- Promotion owns discount calculation rules

A module may consume another module’s capability, but must not steal ownership of its business logic.

---

## 11. Read vs Write Access Rule

Cross-module access must distinguish between read concerns and write concerns.

### Read Access

May be allowed through:

- Query services
- Read models
- Public DTOs
- Public query contracts

### Write Access

Must be much stricter and usually go through:

- Public service methods
- Explicit commands
- Orchestrated workflow services
- Events when asynchronous

Other modules must never write directly into another module’s internals.

---

## 12. Anti-Corruption Rule

When integrating with another module, a module should avoid importing foreign internal concepts directly into its own core logic.

If needed:

- Translate external data through DTOs
- Use adapters/facades
- Keep foreign terminology at the boundary layer

This prevents one module’s design decisions from polluting another module.

---

## 13. Examples

### 13.1 Correct Example — Cart uses Payment

Scenario:

Cart needs to know whether a selected payment method is available.

Correct approach:

- Cart calls `PaymentPublicService`
- Payment module evaluates rules internally
- Payment returns a stable DTO/result

Why this is correct:

- Cart uses payment capability
- Cart does not know payment internals
- Payment can change implementation safely

**Laravel — Good:**

```php
// Modules\Cart\Features\Services\CartCheckoutService
namespace Modules\Cart\Features\Services;

use Modules\Payment\Features\Public\PaymentPublicService;
use Modules\Payment\Features\Public\DTOs\PaymentEligibilityResult;

class CartCheckoutService
{
    public function __construct(
        private PaymentPublicService $payment,
    ) {}

    public function canProceedToCheckout(string $cartId, string $methodKey): PaymentEligibilityResult
    {
        $cart = $this->getCart($cartId);
        return $this->payment->checkEligibility($cart->totalCents(), $methodKey);
    }
}
```

**Laravel — Bad (Cart calling Payment internals):**

```php
// ❌ Cart must not call Payment's internal action
use Modules\Payment\Features\Actions\VerifyPaymentMethodAction;

class CartCheckoutService
{
    public function __construct(
        private VerifyPaymentMethodAction $verifyPayment,  // internal action
    ) {}
}
```

---

### 13.2 Wrong Example — Payment uses CartRepository directly

Scenario:

Payment wants cart totals and directly calls `CartRepository`.

Why this is wrong:

- Payment now depends on Cart storage details
- Payment bypasses Cart business rules
- Cart cannot safely refactor repository/query logic
- Ownership boundary is violated

Correct approach:

- Payment calls `CartPublicService`
- Or Payment receives cart summary through orchestrator/DTO

**Laravel — Bad (Payment → CartRepository):**

```php
// ❌ Payment must not use Cart's internal repository
namespace Modules\Payment\Features\Services;

use Modules\Cart\Features\Repositories\CartRepository;  // internal

class PaymentValidationService
{
    public function __construct(
        private CartRepository $cartRepo,
    ) {}

    public function validateForCheckout(string $cartId): bool
    {
        $cart = $this->cartRepo->findWithItems($cartId);  // knows Cart storage
        return $cart->totalCents() > 0;
    }
}
```

**Laravel — Good (Payment → Cart public boundary):**

```php
// ✅ Payment uses Cart's public service
namespace Modules\Payment\Features\Services;

use Modules\Cart\Features\Public\CartPublicService;
use Modules\Cart\Features\Public\DTOs\CartSummaryDTO;

class PaymentValidationService
{
    public function __construct(
        private CartPublicService $cart,
    ) {}

    public function validateForCheckout(string $cartId): bool
    {
        $summary = $this->cart->getSummary($cartId);  // stable DTO
        return $summary->totalCents > 0;
    }
}
```

---

### 13.3 Correct Example — Order triggers Notification by event

Scenario:

After order creation, user must receive a notification.

Correct approach:

- Order module emits `OrderCreated`
- Notification module listens to the event

Why this is correct:

- No direct hard dependency
- Order does not know notification internals
- New listeners can be added later

**Laravel — Good (event-driven):**

```php
// Modules\Order\Features\Events\OrderCreated (in Order module)
namespace Modules\Order\Features\Events;

class OrderCreated
{
    public function __construct(
        public readonly string $orderId,
        public readonly string $userId,
        public readonly int $totalCents,
    ) {}
}

// Order module: emit after creation
$order = $this->createOrderAction->execute($data);
event(new OrderCreated($order->id, $order->user_id, $order->total_cents));

// Modules\Notification\Features\Listeners\SendOrderConfirmation (in Notification module)
namespace Modules\Notification\Features\Listeners;

use Modules\Order\Features\Events\OrderCreated;

class SendOrderConfirmation
{
    public function handle(OrderCreated $event): void
    {
        $this->notificationService->sendOrderConfirmation($event->orderId, $event->userId);
    }
}
```

**Laravel — Bad (Order → Notification directly):**

```php
// ❌ Order must not depend on Notification module internals
namespace Modules\Order\Features\Services;

use Modules\Notification\Features\Services\EmailNotificationService;  // internal

class OrderService
{
    public function __construct(
        private EmailNotificationService $notifier,
    ) {}

    public function createOrder(array $data): Order
    {
        $order = $this->createOrderAction->execute($data);
        $this->notifier->sendOrderConfirmation($order);  // tight coupling
        return $order;
    }
}
```

---

## 13.4 Laravel Examples (Bad vs Good) — All Topics

### Public vs Internal — Structure and Naming

**Good — clear public boundary (folder + naming):**

```
Modules/Cart/
├── Features/
│   ├── Public/                    # Public API
│   │   ├── CartPublicService.php
│   │   ├── Contracts/
│   │   │   └── CartQueryContract.php
│   │   ├── DTOs/
│   │   │   └── CartSummaryDTO.php
│   │   └── Events/
│   │       └── CartAbandoned.php
│   ├── Actions/                   # Internal
│   │   └── AddItemToCartAction.php
│   ├── Repositories/              # Internal
│   │   └── CartRepository.php
│   └── Services/                  # Internal orchestration
│       └── CartItemService.php
```

**Bad — no boundary; other modules import internals:**

```php
// ❌ Another module using Cart internals directly
use Modules\Cart\Features\Repositories\CartRepository;
use Modules\Cart\Features\Actions\RecalculateCartTotalsAction;
```

---

### Dependency Rule — Allowed vs Forbidden

**Good — depend only on public boundary:**

```php
// Modules\Checkout\Features\Services\CheckoutService
use Modules\Cart\Features\Public\CartPublicService;
use Modules\Payment\Features\Public\PaymentPublicService;
use Modules\Inventory\Features\Public\Contracts\InventoryAvailabilityContract;

class CheckoutService
{
    public function __construct(
        private CartPublicService $cart,
        private PaymentPublicService $payment,
        private InventoryAvailabilityContract $inventory,
    ) {}
}
```

**Bad — depend on internals:**

```php
// ❌ Forbidden: internal repository, internal action, internal model
use Modules\Cart\Features\Repositories\CartRepository;
use Modules\Payment\Features\Actions\ChargePaymentAction;
use Modules\Inventory\Features\Models\StockReservation;
```

---

### Service-to-Service via Public Service (5.1)

**Good:**

```php
// Cart module — uses Payment's public service only
class CartCheckoutService
{
    public function __construct(
        private PaymentPublicService $payment,
    ) {}

    public function isPaymentMethodAvailable(string $methodKey, int $amountCents): bool
    {
        $result = $this->payment->checkEligibility($amountCents, $methodKey);
        return $result->eligible;
    }
}
```

**Bad:**

```php
// ❌ Cart must not call Payment's internal action
class CartCheckoutService
{
    public function __construct(
        private VerifyPaymentMethodAction $verifyAction,
    ) {}
}
```

---

### Contract-Based Dependency (5.2)

**Good — Order depends on contract; Inventory implements:**

```php
// Modules\Inventory\Features\Public\Contracts\InventoryAvailabilityContract.php
namespace Modules\Inventory\Features\Public\Contracts;

interface InventoryAvailabilityContract
{
    public function isAvailable(string $sku, int $quantity): bool;
    public function reserve(string $sku, int $quantity, string $reference): ReservationResultDTO;
}

// Modules\Order\Features\Services\OrderFulfillmentService.php
namespace Modules\Order\Features\Services;

use Modules\Inventory\Features\Public\Contracts\InventoryAvailabilityContract;

class OrderFulfillmentService
{
    public function __construct(
        private InventoryAvailabilityContract $inventory,
    ) {}

    public function canFulfill(Order $order): bool
    {
        foreach ($order->lines as $line) {
            if (!$this->inventory->isAvailable($line->sku, $line->quantity)) {
                return false;
            }
        }
        return true;
    }
}
```

**Bad — Order depends on Inventory implementation:**

```php
// ❌ Order must not depend on Inventory's internal service/action
use Modules\Inventory\Features\Services\StockQueryService;
use Modules\Inventory\Features\Actions\ReserveStockAction;
```

---

### Integration Facade (5.3)

**Good — Checkout uses a facade that coordinates multiple modules:**

```php
// Modules\Checkout\Features\Public\CheckoutFacade.php
namespace Modules\Checkout\Features\Public;

use Modules\Cart\Features\Public\CartPublicService;
use Modules\Payment\Features\Public\PaymentPublicService;
use Modules\Inventory\Features\Public\Contracts\InventoryAvailabilityContract;
use Modules\Promotion\Features\Public\PromotionPublicService;

class CheckoutFacade
{
    public function __construct(
        private CartPublicService $cart,
        private PaymentPublicService $payment,
        private InventoryAvailabilityContract $inventory,
        private PromotionPublicService $promotion,
    ) {}

    public function getCheckoutSummary(string $cartId): CheckoutSummaryDTO
    {
        $cartSummary = $this->cart->getSummary($cartId);
        $discounts = $this->promotion->applyEligibleDiscounts($cartId);
        $availability = $this->inventory->getAvailabilityForCart($cartId);
        return new CheckoutSummaryDTO($cartSummary, $discounts, $availability);
    }
}
```

**Bad — Checkout reaching into each module’s internals:**

```php
// ❌ Checkout must not use repositories/actions of Cart, Payment, Inventory
use Modules\Cart\Features\Repositories\CartRepository;
use Modules\Payment\Features\Actions\ValidatePaymentAction;
use Modules\Inventory\Features\Repositories\StockRepository;
```

---

### Event-Driven Communication (5.4)

**Good — Order emits; Notification and Loyalty listen:**

```php
// Order module — emit only
event(new OrderPaid($order->id, $order->user_id, $order->total_cents));

// Notification module — listener
class SendPaymentReceiptListener
{
    public function handle(OrderPaid $event): void
    {
        $this->notificationService->sendReceipt($event->orderId, $event->userId);
    }
}

// Loyalty module — listener
class GrantLoyaltyPointsListener
{
    public function handle(OrderPaid $event): void
    {
        $this->loyaltyService->grantPointsForOrder($event->userId, $event->totalCents);
    }
}
```

**Bad — Order calling other modules directly:**

```php
// ❌ Order must not call Notification/Loyalty services directly
class OrderService
{
    public function markAsPaid(Order $order): void
    {
        $order->update(['status' => 'paid']);
        $this->notificationService->sendReceipt($order);   // direct dependency
        $this->loyaltyService->grantPoints($order->user_id, $order->total_cents);
    }
}
```

---

### Eloquent Model Boundary (Section 6)

**Good — use public DTO/query service instead of foreign model:**

```php
// ✅ Consuming module uses DTO returned by public service
$summary = $this->cartPublicService->getSummary($cartId);
// $summary is CartSummaryDTO, not Cart model

// Or read-only contract that returns simple data
$eligibility = $this->paymentPublicService->checkEligibility($amountCents, $methodKey);
```

**Bad — using another module’s model and relationships:**

```php
// ❌ Payment module must not use Cart model and its internals
use Modules\Cart\Features\Models\Cart;

class PaymentService
{
    public function chargeForCart(Cart $cart): void  // foreign model in public API
    {
        $cart->load('items.product');           // hidden relationships
        foreach ($cart->items as $item) {
            $this->charge($item->product->price * $item->quantity);
        }
    }
}
```

---

### Repository Boundary (Section 7)

**Good — Payment asks Cart via public service:**

```php
// ✅ Payment uses Cart's public service
$summary = $this->cartPublicService->getSummary($cartId);
```

**Bad — Payment uses Cart’s repository:**

```php
// ❌ Payment must not use CartRepository
use Modules\Cart\Features\Repositories\CartRepository;

class PaymentService
{
    public function __construct(
        private CartRepository $cartRepo,
    ) {}

    public function getCartTotal(string $cartId): int
    {
        $cart = $this->cartRepo->findWithItems($cartId);
        return $cart->items->sum('total_cents');
    }
}
```

---

### Action Boundary (Section 8)

**Good — Order calls Inventory public service:**

```php
// ✅ Order uses Inventory's public API
$this->inventoryPublicService->reserve($orderId, $order->lines);
```

**Bad — Order calls Inventory’s internal action:**

```php
// ❌ Order must not call ReserveInventoryAction directly
use Modules\Inventory\Features\Actions\ReserveInventoryAction;

class OrderService
{
    public function __construct(
        private ReserveInventoryAction $reserveInventory,
    ) {}

    public function placeOrder(Order $order): void
    {
        $this->reserveInventory->execute($order->lines);  // internal action
    }
}
```

---

### Shared Abstraction (Section 9)

**Good — shared contract; each module implements:**

```php
// Shared package or designated module — contract
interface PricingProviderContract
{
    public function getPriceForSku(string $sku): PriceDTO;
}

// Catalog module implements
class CatalogPricingProvider implements PricingProviderContract { ... }

// Promotion module implements for overrides
class PromotionPricingProvider implements PricingProviderContract { ... }
```

**Bad — one module’s internals used as “shared”:**

```php
// ❌ Catalog module's internal calculator used by Promotion
use Modules\Catalog\Features\Services\InternalPriceCalculator;
```

---

### Read vs Write Access (Section 11)

**Good — read via query contract; write via public service:**

```php
// Read: query contract or read model
$summary = $this->cartQueryContract->getSummary($cartId);

// Write: public service method only
$this->orderPublicService->placeOrder($command);
```

**Bad — writing into another module’s internals:**

```php
// ❌ Must not write to another module's model/repository directly
use Modules\Order\Features\Models\Order;

class ShipmentService
{
    public function createShipment(Order $order): void
    {
        $order->update(['status' => 'shipped']);           // writing Order's state
        $order->shipment()->create([...]);                 // touching Order's relations
    }
}
```

---

### Anti-Corruption (Section 12)

**Good — translate at boundary with DTO/adapter:**

```php
// Order module receives Payment result as its own DTO
namespace Modules\Order\Features\Public\DTOs;

class PaymentResultDTO
{
    public function __construct(
        public readonly bool $success,
        public readonly string $transactionId,
        public readonly int $amountCents,
    ) {}
}

// Adapter in Order module translates Payment module's response
class PaymentModuleAdapter
{
    public function toOrderDTO(PaymentCompletionResponse $response): PaymentResultDTO
    {
        return new PaymentResultDTO(
            success: $response->isSuccessful(),
            transactionId: $response->getExternalId(),
            amountCents: $response->getAmountInCents(),
        );
    }
}
```

**Bad — importing foreign concepts into core:**

```php
// ❌ Order module must not use Payment's internal response type in its core
use Modules\Payment\Features\Internal\PaymentCompletionResponse;

class OrderService
{
    public function completeOrder(PaymentCompletionResponse $paymentResponse): void
    {
        $this->order->update([
            'payment_status' => $paymentResponse->getInternalStatus(),  // foreign concept
        ]);
    }
}
```

---

### Recommended Implementation Pattern — Public vs Internal (Section 15)

**Good — explicit public layer:**

```php
// Public: stable API
namespace Modules\Cart\Features\Public;

class CartPublicService
{
    public function getSummary(string $cartId): CartSummaryDTO { ... }
    public function addItem(string $cartId, AddItemDTO $dto): CartItemResultDTO { ... }
}

// Internal: not used outside module
namespace Modules\Cart\Features\Actions;

class AddItemToCartAction { ... }

namespace Modules\Cart\Features\Repositories;

class CartRepository { ... }
```

---

### Architectural Smells — Code to Avoid (Section 16)

**Smell: cross-module action imports**

```php
// ❌ Smell: one module importing another's Actions
use Modules\Inventory\Features\Actions\ReserveInventoryAction;
use Modules\Payment\Features\Actions\ChargePaymentAction;
```

**Smell: depending on another module’s table structure**

```php
// ❌ Smell: assuming Cart's schema
DB::table('cart_items')->where('cart_id', $cartId)->sum('quantity');
```

**Smell: repository across boundary**

```php
// ❌ Smell: using another module's repository
$cart = $this->cartRepository->find($cartId);  // CartRepository is in Cart module
```

**Good — respect boundaries; use public API only:**

```php
// ✅ No smell: only public services and contracts
use Modules\Cart\Features\Public\CartPublicService;
use Modules\Cart\Features\Public\CartQueryService;

$summary = $this->cartQueryService->getSummary($cartId);
$this->cartPublicService->addItem($cartId, $dto);
```

---

## 14. Boundary Enforcement Rules

The following rules are mandatory:

- No module may directly use another module’s internal repository.
- No module may directly call another module’s internal action.
- No module may write logic based on another module’s hidden model relationships.
- No module may depend on another module’s table structure.
- Public APIs between modules must be explicit.
- If cross-module usage becomes frequent, a formal integration layer must be introduced.
- If a dependency feels convenient but bypasses the boundary, it is probably wrong.

---

## 15. Recommended Implementation Pattern

For every module, clearly separate:

- **Public Layer**
  - Public services
  - Contracts
  - Facades
  - Shared DTOs
  - Events

- **Internal Layer**
  - Actions
  - Repositories
  - Internal models
  - Internal processors
  - Internal rules
  - Internal exceptions

This separation should be visible in folder structure, naming, and documentation.

---

## 16. Architectural Smells

The following are warning signs of broken modularity:

- One module frequently imports classes from another module’s `Actions`
- One module knows too much about another module’s database structure
- Repositories are used across module boundaries
- Business rules are duplicated because boundaries are unclear
- A module cannot change its internal logic without updating many other modules
- Cross-module interactions happen through “whatever class works”
- Eloquent models become shared everywhere as global objects

These are symptoms of hidden coupling and must be corrected.

---

## 17. Final Rule

Cross-module dependencies must be:

- explicit
- minimal
- stable
- intentional
- business-safe

If a dependency is not clearly part of a module’s public boundary, it must be treated as forbidden.

> Convenience is not a valid architectural reason to break boundaries.

---

## 18. Public Module API Rule

This section defines how each module must expose its **public API** to the rest of the system. It merges and extends the former Public Module API Rule with Laravel examples.

---

### 18.1 Purpose

- Modules expose clear and stable entry points.
- Internal implementation details remain protected.
- Cross-module communication stays controlled.
- Refactoring inside a module does not break other modules.

Every module must define an intentional **Public API layer**.

---

### 18.2 The Concept of a Module API

Every module represents a **business capability**. Other modules interact through a clearly defined interface (e.g. Cart, Inventory, Payment, Order, Shipping). External modules must interact **only through this API**.

**Good — module exposes capability via public service:**

```php
// ✅ Checkout depends on Cart's public capability, not internals
$this->cartPublicService->getSummary($cartId);
$this->cartPublicService->addItem($cartId, $dto);
```

**Bad — treating module as a bag of internal classes:**

```php
// ❌ Checkout must not use Cart's internal actions/repositories
$this->addItemToCartAction->execute($cart, $dto);
$this->cartRepository->findWithItems($cartId);
```

---

### 18.3 Public API Boundary

Each module must define a **Public Layer** as the only entry point. Other modules must not access Core/Internal.

**Good — clear boundary (folder structure):**

```
Modules/Cart/
  Core/           # Internal — do not use from other modules
    Actions/
    Repositories/
    Models/
  Public/         # Public API only
    CartPublicService.php
    CartQueryService.php
    Contracts/
    DTO/
```

**Bad — other module imports from Core:**

```php
// ❌ Forbidden
use Modules\Cart\Core\Repositories\CartRepository;
use Modules\Cart\Core\Actions\AddItemToCartAction;
```

---

### 18.4 Types of Public APIs

#### 18.4.1 Command APIs

Command APIs modify state (addItemToCart, reserveInventory, processPayment, createOrder, etc.). Exposed via **PublicService** classes.

**Good:**

```php
// CartPublicService — command API
public function addItem(string $cartId, AddItemDTO $dto): CartItemResultDTO
{
    return $this->addItemAction->execute($this->cartRepo->findOrFail($cartId), $dto);
}
```

**Bad:**

```php
// ❌ Other module must not call internal action
use Modules\Cart\Core\Actions\AddItemToCartAction;
```

#### 18.4.2 Query APIs

Query APIs are read-only (getCartSummary, getInventoryAvailability, etc.). Exposed via **QueryService** or query contracts. Return DTOs/read models.

**Good:**

```php
// CartQueryService — query API
public function getSummary(string $cartId): CartSummaryDTO
{
    return CartSummaryDTO::fromCart($this->cartRepo->findWithItems($cartId));
}
```

**Bad:**

```php
// ❌ Other module must not use repository for reads
$cart = $this->cartRepository->findWithItems($cartId);
```

#### 18.4.3 Contract APIs

Contracts provide abstraction (e.g. `InventoryAvailabilityContract`, `ShippingCostEstimatorContract`). Consumer depends on interface; provider implements.

**Good:**

```php
// Order depends on contract only
public function __construct(
    private InventoryAvailabilityContract $inventory,
) {}
```

**Bad:**

```php
// ❌ Order must not depend on concrete implementation
use Modules\Inventory\Core\Services\StockQueryService;
```

---

### 18.5 Public API Responsibilities

Public APIs should: represent business capabilities, provide stable integration points, hide internal complexity. They must NOT: expose repositories, actions, internal models, or database structure.

**Good — public service orchestrates, hides internals:**

```php
// CartPublicService exposes only what callers need
public function applyCoupon(string $cartId, string $code): ApplyCouponResultDTO
{
    $cart = $this->cartRepo->findOrFail($cartId);
    return $this->applyCouponAction->execute($cart, $code);
}
```

**Bad — exposing internal type:**

```php
// ❌ Public method must not return internal model
public function getCart(string $cartId): Cart { ... }
```

---

### 18.6 Internal Implementation Isolation

Actions, Repositories, internal services, domain rules, internal models, helpers, query optimizers, and caching must remain internal. Other modules must never access them directly.

**Good — internals stay inside module:**

```php
// Inside Cart module only
namespace Modules\Cart\Core\Actions;
class AddItemToCartAction { ... }
```

**Bad — another module using Cart internals:**

```php
// ❌ Payment must not use Cart's repository
use Modules\Cart\Core\Repositories\CartRepository;
```

---

### 18.7 Command vs Query Separation

- **Commands:** change state, trigger workflows, may use transactions.
- **Queries:** read-only, optimized for retrieval.

**Good — separate command and query services:**

```php
$this->cartPublicService->addItem($cartId, $dto);   // command
$summary = $this->cartQueryService->getSummary($cartId);  // query
```

**Bad — single service that both writes and exposes repository:**

```php
// ❌ Caller should not get repository or raw model
$cart = $this->cartRepository->find($cartId);
$cart->items()->create([...]);
```

---

### 18.8 DTO Usage

Public APIs should use **DTOs** for data crossing boundaries. DTOs live in the Public layer. Do not return internal models.

**Good:**

```php
// Public layer — DTO
readonly class CartSummaryDTO
{
    public function __construct(
        public string $cartId,
        public int $totalCents,
        public array $items,
    ) {}
}
// Service returns DTO
public function getSummary(string $cartId): CartSummaryDTO { ... }
```

**Bad:**

```php
// ❌ Leaking internal model
public function getCart(string $cartId): Cart
{
    return $this->cartRepository->findWithItems($cartId);
}
```

---

### 18.9 API Stability Rule

Public APIs are integration contracts. Keep them stable; version or deprecate carefully. Internal implementation may change freely.

**Good — stable method signature, internal implementation can change:**

```php
// Stable: getSummary(string $cartId): CartSummaryDTO
// Internal: can switch from CartRepository to read model later
```

**Bad — changing public method signature without contract:**

```php
// ❌ Breaking: getSummary($cartId) → getSummary($cartId, $includeDeleted)
// without versioning or backward compatibility
```

---

### 18.10 Example Public API Structure

External modules interact only with Public layer (CartPublicService, CartQueryService, Contracts, DTOs). Everything inside Core is internal.

```
Modules/Cart/
  Core/
    Actions/AddItemAction.php, RemoveItemAction.php
    Repositories/CartRepository.php
    Models/Cart.php, CartItem.php
  Public/
    CartPublicService.php, CartQueryService.php
    Contracts/, DTO/CartSummaryDTO.php, CartItemDTO.php
```

---

### 18.11 Example Interaction Flow

**Correct:** Module A → ModuleBPublicService → (internal Actions → Repositories → Models).  
**Incorrect:** Module A → ModuleBRepository → Database.

**Good:**

```php
$summary = $this->cartPublicService->getSummary($cartId);
$this->paymentPublicService->processPayment($paymentCommand);
```

**Bad:**

```php
$cart = $this->cartRepository->find($cartId);
DB::table('cart_items')->where('cart_id', $cartId)->update([...]);
```

---

### 18.12 Public API Design Principles

- **Clear capability exposure** — APIs represent meaningful business operations.
- **Minimal surface area** — Expose only what is necessary.
- **Stable contracts** — Avoid frequent breaking changes.
- **Encapsulation** — Internal logic hidden.
- **Consistency** — Same API design pattern across modules.

---

### 18.13 Anti-Patterns

- Direct repository access across modules (ModuleA → ModuleBRepository).
- Direct action invocation (ModuleA → ModuleBAction).
- Model leakage (returning internal models from public APIs).
- Database coupling (assuming another module’s tables).
- Utility class coupling (using another module’s helpers).

**Bad:**

```php
use Modules\Cart\Core\Repositories\CartRepository;
use Modules\Inventory\Core\Actions\ReserveInventoryAction;
public function getCart(string $id): Cart { ... }
DB::table('cart_items')->where(...)->get();
```

**Good:**

```php
use Modules\Cart\Public\CartPublicService;
use Modules\Cart\Public\CartQueryService;
$summary = $this->cartQueryService->getSummary($cartId);
$this->cartPublicService->addItem($cartId, $dto);
```

---

### 18.14 Final Rule

Correct integration: Module → Public API → Internal Implementation. Incorrect: Module → Internal Classes. The Public API is the **contract of the module**.

---

## 19. Cross-Module Communication Rule

This section defines approved patterns for communication between modules. It merges the former Cross-Module Communication Rule with Laravel examples.

---

### 19.1 Purpose

- Communication through controlled, explicit mechanisms.
- Module boundaries protected; dependencies minimal and intentional.
- Business capabilities reusable without exposing internals.

Modules may collaborate only through **approved integration points**.

---

### 19.2 Core Principle

Communication must happen through public APIs, contracts, facades, or events. Direct access to internal implementation is forbidden.

> Modules may collaborate, but they must not invade each other.

**Good — explicit integration:**

```php
$this->inventoryPublicService->reserve($orderId, $lines);
```

**Bad — invading another module:**

```php
$this->reserveInventoryAction->execute($lines);  // internal action
```

---

### 19.3 Approved vs Forbidden Patterns

**Approved:** Public Service, Query Service, Contract-based, Integration Facade, Event-driven.  
**Forbidden:** Direct repository/action/internal service/model/database usage across modules.

**Good — approved only:**

```php
$this->cartPublicService->getSummary($cartId);
$this->inventoryContract->isAvailable($sku, $qty);
event(new OrderPaid($orderId, $userId, $totalCents));
```

**Bad — forbidden:**

```php
$this->cartRepository->findWithItems($cartId);
$this->reserveInventoryAction->execute($lines);
```

---

### 19.4 Public Service Communication

Use when one module needs another to **perform a business action** (state change, immediate result). Call only Public Service classes; do not call internal actions or repositories.

**Good:**

```php
// Checkout calls Payment's public service
$this->paymentPublicService->processPayment($command);
// Order calls Inventory's public service
$this->inventoryPublicService->reserve($orderId, $order->lines);
```

**Bad:**

```php
// ❌ Must not call internal action
$this->chargePaymentAction->execute($order);
```

---

### 19.5 Query Service Communication

Use when the caller needs **read-only information**. Query services must be read-only, return DTOs/read models; repositories stay internal.

**Good:**

```php
$summary = $this->cartQueryService->getSummary($cartId);
$availability = $this->inventoryQueryService->getAvailabilityForSkus($skus);
```

**Bad:**

```php
// ❌ Must not use repository for cross-module read
$cart = $this->cartRepository->findWithItems($cartId);
```

---

### 19.6 Contract-Based Integration

Use when loose coupling is required: depend on **Contract/Interface**; provider implements. Consumer depends on capability, not concrete class.

**Good:**

```php
// Order module
public function __construct(
    private InventoryAvailabilityContract $inventory,
) {}
// Inventory module implements InventoryAvailabilityContract
```

**Bad:**

```php
// ❌ Order must not depend on concrete implementation
use Modules\Inventory\Core\Services\StockQueryService;
```

---

### 19.7 Integration Facade Communication

Use when interaction is **complex** and requires orchestration. Facade simplifies entry point; callers must not bypass it to call internals.

**Good:**

```php
// Checkout uses facade that coordinates cart, inventory, promotion, payment
$summary = $this->checkoutFacade->getCheckoutSummary($cartId);
$this->checkoutFacade->placeOrder($cartId, $command);
```

**Bad:**

```php
// ❌ Checkout must not coordinate internals of each module directly
$this->cartRepository->find($cartId);
$this->promotionService->apply(...);  // internal
$this->paymentAction->execute(...);
```

---

### 19.8 Event-Driven Communication

Use when the **publisher should not know** which modules react; side effects or plugin-style behavior; asynchronous acceptable. Publisher emits event; listeners react independently.

**Good:**

```php
// Order module — emit only
event(new OrderCreated($order->id, $order->user_id, $order->total_cents));
// Notification / Loyalty listen
class SendOrderConfirmationListener {
    public function handle(OrderCreated $event): void { ... }
}
```

**Bad:**

```php
// ❌ Order must not call Notification/Loyalty directly
$this->notificationService->sendOrderConfirmation($order);
$this->loyaltyService->grantPoints($order->user_id, $order->total_cents);
```

---

### 19.9 Choosing the Right Pattern

- **Public Service:** business action, state change, immediate result.
- **Query Service:** read-only information.
- **Contract:** abstraction, replaceable implementation.
- **Integration Facade:** complex interaction, single entry point.
- **Events:** publisher unaware of consumers, side effects, decoupled reactions.

---

### 19.10 Communication Ownership Rule

A module may **request** another module’s capability but must not **take over** its business ownership. Order may request stock reservation from Inventory; Order must not implement Inventory rules itself.

**Good:**

```php
// Order requests reservation via public API
$this->inventoryPublicService->reserve($orderId, $lines);
```

**Bad:**

```php
// ❌ Order must not implement inventory logic
if ($this->stockRepository->getQuantity($sku) >= $qty) {
    $this->stockRepository->decrement($sku, $qty);
}
```

---

### 19.11 Communication Data Rule

Data across boundaries must be stable and explicit: DTOs, read models, contract-defined payloads, clear event payloads. Forbidden: internal Eloquent models passed across modules, repositories, hidden objects, implicit DB assumptions.

**Good:**

```php
$summary = $this->cartQueryService->getSummary($cartId);  // CartSummaryDTO
$result = $this->paymentPublicService->processPayment($command);  // PaymentResultDTO
```

**Bad:**

```php
// ❌ Do not pass internal models across modules
public function processOrder(Order $order, Cart $cart): void { ... }
```

---

### 19.12 Synchronous vs Asynchronous Communication

- **Synchronous** (Public Service, Query Service, Contract, Facade): when caller needs immediate answer or workflow cannot continue without result.
- **Asynchronous** (Events): when reaction can happen later, side effects acceptable, publisher should stay independent.

**Good — sync for critical path, async for side effects:**

```php
// Sync: need result to continue
$eligible = $this->paymentPublicService->checkEligibility($amount, $method);
// Async: notification can happen after
event(new OrderPaid($orderId, $userId, $totalCents));
```

**Bad — sync where async is appropriate (tight coupling):**

```php
// ❌ Order should not call notification synchronously
$this->notificationService->sendReceipt($order);
```

---

### 19.13 Forbidden Communication Patterns

- **Direct repository access** — leaks storage, tight coupling.
- **Direct action invocation** — actions are implementation details.
- **Direct model logic dependency** — leaks domain internals.
- **Database coupling** — assuming or writing to another module’s tables.
- **Random utility dependency** — using another module’s helper for convenience.

**Bad:**

```php
$this->cartRepository->find($id);
$this->reserveInventoryAction->execute($lines);
$order->load('items.product');  // foreign model relationships
DB::table('inventory_stock')->where('sku', $sku)->decrement('qty');
use Modules\Cart\Core\Helpers\CartCalculator;
```

**Good:**

```php
$this->cartPublicService->getSummary($id);
$this->inventoryPublicService->reserve($orderId, $lines);
```

---

### 19.14 Architectural Smells

Warning signs: one module imports many classes from another’s internal folders; repositories used across boundaries; listeners mutate foreign modules without public APIs; orchestration scattered; duplicated business rules; small refactor breaks many modules.

**Bad — smell:**

```php
// Many internal imports from Cart
use Modules\Cart\Core\Actions\AddItemAction;
use Modules\Cart\Core\Repositories\CartRepository;
use Modules\Cart\Core\Rules\CartValidationRules;
```

**Good — no smell:**

```php
use Modules\Cart\Public\CartPublicService;
use Modules\Cart\Public\CartQueryService;
```

---

### 19.15 Recommended Communication Philosophy

- Communicate explicitly.
- Communicate minimally.
- Communicate through stable boundaries.
- Communicate through business capabilities.
- Never communicate through hidden internals.

The goal is to make collaboration **safe**, not to eliminate it.

---

### 19.16 Final Rule

**Correct:** Module → Public Service / Query Service / Contract / Facade / Event → Module Capability.  
**Incorrect:** Module → Repository / Action / Internal Model / Table Assumption.

> Collaboration is required. Boundary violation is not.