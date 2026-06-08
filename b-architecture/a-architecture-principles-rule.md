# Architecture Principles Rule

## Purpose

This document defines the architectural principles that guide system design and implementation decisions in this project.

These principles establish a consistent foundation for how code should be structured, how responsibilities should be separated, and how complexity should be managed.

They apply to both human developers and AI-assisted implementations.

The goal is to maintain a system that is:

- understandable
- maintainable
- scalable
- consistent
- resistant to architectural decay

Architecture decisions should prioritize **clarity, stability, and long-term maintainability** over short-term convenience.

---

# Scope

These architectural principles apply to:

- module design
- service orchestration
- action class usage
- domain logic placement
- abstraction decisions
- dependency direction
- framework usage patterns

All new features and refactoring efforts must respect these principles.

---

# Core Architectural Principles

## 1. Prefer Simplicity First (KISS)

The system must prefer the simplest design that correctly solves the current requirement.

Complexity should only be introduced when it is necessary to solve real problems.

Developers should avoid adding unnecessary layers, abstractions, or patterns.

### Example (Laravel)

Bad:

```php
interface OrderRepositoryInterface
{
    public function find(int $id): Order;
}

class OrderRepository implements OrderRepositoryInterface
{
    public function find(int $id): Order
    {
        return Order::findOrFail($id);
    }
}
```
Good:

```php
$order = Order::query()->findOrFail($orderId);
```
Abstraction should only be introduced when it reduces complexity or enables meaningful flexibility.


## 2. Clear Responsibility Separation (Separation of Concerns)

Each component should have a clear responsibility.
Responsibilities must not be mixed.
Typical responsibilities include:

- request handling

- orchestration

- business rule execution

- persistence

- data transformation

- Laravel Structure

Correct structure:

```
Controller → Service → Action → Model
```

Example:

**Controller:**

```php
class ConfirmOrderController extends Controller
{
    public function __invoke(ConfirmOrderRequest $request, ConfirmOrderService $service)
    {
        $dto = ConfirmOrderDto::fromRequest($request);

        $order = $service->handle($dto);

        return new OrderResource($order);
    }
}
```

**Service (orchestrates the use case):**

```php
class ConfirmOrderService
{
    public function __construct(
        private EnsureOrderCanBeConfirmedAction $ensureOrderCanBeConfirmed,
        private ConfirmOrderAction $confirmOrder
    ) {}

    public function handle(ConfirmOrderDto $dto): Order
    {
        $order = Order::findOrFail($dto->orderId);

        $this->ensureOrderCanBeConfirmed->handle($order);

        return $this->confirmOrder->handle($order, $dto);
    }
}
```

**Action (single responsibility):**

```php
class EnsureOrderCanBeConfirmedAction
{
    public function handle(Order $order): void
    {
        if ($order->status !== OrderStatus::PENDING) {
            throw new DomainException('Order cannot be confirmed.');
        }
    }
}
```

Responsibilities remain isolated and easy to reason about.

## 3. Business Logic Must Be Traceable

Business rules must not be hidden inside controllers, middleware, or framework configuration.
Important domain behavior should be placed in explicit classes.

Bad:

```php
class OrderController extends Controller
{
    public function confirm(Request $request)
    {
        $order = Order::find($request->id);

        if ($order->status !== 'pending') {
            throw new Exception("Invalid status");
        }

        $order->status = 'confirmed';
        $order->save();
    }
}
```

Good (business rule moved into an Action):

```php
class ConfirmOrderAction
{
    public function handle(Order $order): Order
    {
        if ($order->status !== OrderStatus::PENDING) {
            throw new DomainException("Invalid order state");
        }

        $order->update([
            'status' => OrderStatus::CONFIRMED
        ]);

        return $order;
    }
}
```

This makes the business logic:

- reusable

- testable

- visible

## 4. Avoid Premature Abstraction

Abstractions should not be introduced for hypothetical future use cases.

This includes:

- unnecessary interfaces

- generic repositories

- overly flexible service layers

- speculative plugin systems

Example of premature abstraction:

```php
interface PaymentProcessorInterface
{
    public function process(array $data);
}
```

If there is only one payment processor in the system, this abstraction adds no value.

Correct approach:

Introduce abstraction only when multiple implementations exist or are realistically expected.

## 5. Prefer Explicit Flow Over Hidden Behavior

Important system behavior should be easy to trace from the entry point.

Hidden logic inside:

- observers

- global scopes

- model events

- macros

- can make systems difficult to understand.

Bad example:

```php
Order::creating(function ($order) {
    $order->status = 'pending';
});
```

Hidden behavior can surprise developers.

Better approach:

```php
class CreateOrderAction
{
    public function handle(CreateOrderDto $dto): Order
    {
        return Order::create([
            'status' => OrderStatus::PENDING,
            'customer_id' => $dto->customerId
        ]);
    }
}
```

The system behavior becomes explicit.

## 6. Control Dependency Direction

Dependencies should always point toward stable layers.

Controllers depend on services.

Services depend on actions.

Actions depend on models.

Example structure:

```
Controller
   ↓
Service
   ↓
Action
   ↓
Model
```

Models should never depend on services or controllers.

This prevents circular dependencies and keeps the architecture predictable.

## 7. Reduce Coupling Between Modules

Modules should interact through well-defined boundaries.

Cross-module dependencies should remain minimal.

Example:

Bad:

```
OrderService
   → ProductRepository
   → InventoryRepository
   → PricingRepository
   → ShippingRepository
```

Better approach: introduce a service that encapsulates related logic.

```
OrderService
   → InventoryService
```

Encapsulation reduces coupling.

### Practical Interpretation of DRY

DRY should remove meaningful duplication, not superficial similarity.

Bad interpretation:

Two similar functions are merged into a complicated abstraction.

Example:

```php
function sendOrderEmail()
function sendInvoiceEmail()
```

These should remain separate if their behavior differs.

Good DRY removes duplicated business rules, not harmless repetition.

### Practical Interpretation of SOLID

SOLID should improve maintainability, not introduce unnecessary indirection.

Correct usage (Single Responsibility):

```php
class CalculateOrderTotalAction
{
    public function handle(Order $order): Money
    {
        return $order->items->sum('price');
    }
}
```

Incorrect usage:

Splitting trivial logic into many small classes with no benefit.

## Architectural Smells

The following patterns indicate architectural problems:

Fat controllers

Services with hundreds of lines

Classes with multiple unrelated responsibilities

Excessive interfaces with single implementations

Heavy reliance on model observers

Hidden domain rules inside middleware

When these smells appear, the architecture should be reconsidered.

## Architectural Decision Checklist

Before introducing a structural change, ask:

Does this change simplify or complicate the system?

Does it improve clarity?

Is the abstraction justified by real complexity?

Will the system be easier to maintain?

Is the responsibility clearly defined?

If the answer is mostly negative, the change should not be introduced.