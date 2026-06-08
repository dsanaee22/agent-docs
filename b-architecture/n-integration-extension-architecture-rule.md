# Integration & Extension Architecture Rule

---

## 1. Purpose

This document defines the official mechanisms through which modules and plugins extend system behavior safely without violating architectural boundaries.

It standardizes:

- extension points
- event-driven integration
- shared abstractions
- external system isolation boundaries

The objective is to ensure that all integrations remain:

- predictable
- replaceable
- testable
- modular
- maintainable

No cross-module interaction should occur outside the mechanisms defined here.

---

## 2. Extension Points Rule

### Rule

Plugins and modules **MUST** interact only through **documented extension points**. Extension points define the safe integration surface of the system.

### Supported Extension Point Types

| Type | Purpose |
|------|---------|
| Public Contracts | Replaceable implementations |
| Public Module APIs | Stable cross-module communication |
| Domain Events | Reactive behavior extension |
| Integration Facades | External orchestration |
| Strategy Interfaces | Runtime behavior switching |
| Pipelines / Hooks | Controlled lifecycle injection |

### Good Example

```php
// Core defines contract — stable extension point
namespace Modules\Payment\Features\Public\Contracts;

interface PaymentGatewayContract
{
    public function charge(MoneyDTO $amount): PaymentResultDTO;
}

// Plugin implements contract
namespace Plugins\StripePayment;

use Modules\Payment\Features\Public\Contracts\PaymentGatewayContract;

class StripeGateway implements PaymentGatewayContract
{
    public function charge(MoneyDTO $amount): PaymentResultDTO
    {
        // Stripe SDK calls
    }
}
```

### Bad Example

```php
// ❌ Plugin depends on internal implementation
namespace Plugins\StripePayment;

use Modules\Payment\Services\StripeInternalClient;

class StripeGateway
{
    public function __construct(
        private StripeInternalClient $client, // not an extension point
    ) {}
}
```

### Why This Is Bad

Internal services are not stable integration surfaces and may change anytime.

---

## 3. Non-Extension Points Rule

### Rule

The following are **NOT** extension points and **MUST NOT** be used by plugins:

- internal repositories
- internal action classes
- internal domain models
- hidden service classes
- private helper utilities

### Bad Example

```php
// ❌ Plugin reaches into Order internals
namespace Plugins\SomePlugin;

use Modules\Order\Features\Actions\CreateOrderAction;

class SomePluginService
{
    public function __construct(
        private CreateOrderAction $createOrder,
    ) {}
}
```

### Why This Is Bad

Internal implementation details are not part of public architecture contracts.

---

## 4. Event-Driven Integration Rule

### Rule

Plugins **SHOULD** extend behavior through **domain events** whenever possible instead of modifying workflows directly. Events enable decoupled extension without lifecycle ownership transfer.

### When Events Must Be Used

Use events when behavior is:

- reactive
- optional
- asynchronous
- side-effect oriented
- cross-module

### Good Example

```php
// Core emits — owns workflow only
namespace Modules\Order\Features\Services;

class OrderService
{
    public function placeOrder(array $data): Order
    {
        $order = Order::create($data);
        event(new OrderPlaced($order->id, $order->user_id, $order->total_cents));
        return $order;
    }
}

// Plugin listens — Core unaware of reward logic
namespace Plugins\Rewards\Listeners;

use Modules\Order\Features\Events\OrderPlaced;

class RewardPointsListener
{
    public function handle(OrderPlaced $event): void
    {
        $this->rewardService->grantPoints($event->orderId);
    }
}
```

### Bad Example

```php
// ❌ Plugin logic embedded in Core workflow
namespace Modules\Order\Features\Services;

class OrderService
{
    public function __construct(
        private RewardService $rewardService, // plugin concern in Core
    ) {}

    public function placeOrder(array $data): Order
    {
        $order = Order::create($data);
        $this->rewardService->grantPoints($order->id);
        return $order;
    }
}
```

### Why This Is Bad

Workflow ownership must remain inside the Order module.

---

## 5. Domain Event vs Integration Event Rule

### Rule

Events **MUST** be classified correctly as **Domain Events** or **Integration Events**.

### Domain Events

Represent internal lifecycle transitions.

Examples: `OrderPlaced`, `PaymentCaptured`, `ProductSaved`, `InventoryReserved`

Used inside system modules and plugins.

### Integration Events

Represent communication with external systems.

Examples: `OrderExportRequested`, `InvoiceSyncTriggered`, `ShipmentDispatchedExternally`

Used by adapters and infrastructure plugins.

```php
// Domain event — internal fact
namespace Modules\Order\Features\Events;
class OrderPlaced { /* ... */ }

// Integration event — outward / sync boundary
namespace Modules\Integrations\Features\Events;
class OrderExportRequested { /* ... */ }
```

### Why Separation Matters

- **Domain events** protect internal logic.
- **Integration events** protect infrastructure boundaries.

---

## 6. Shared Abstractions Rule

### Rule

Only **intentionally designed** abstractions may be shared between modules. Shared abstractions must never become a dumping ground for reusable utilities.

### Valid Shared Abstractions

Examples: `MoneyDTO`, `AddressDTO`, `PaginationResult`, `ExecutionContext`, `DomainIdentifier` — represent cross-domain language.

```php
namespace Modules\Shared\DTO;

readonly class MoneyDTO
{
    public function __construct(
        public int $amountCents,
        public string $currency,
    ) {}
}
```

### Invalid Shared Abstractions

Examples: `BaseRepository`, `HelperFunctions`, `GenericServiceManager`, `UniversalDataTransformer`

### Bad Example

```php
// ❌ Hidden coupling via generic utilities
namespace Modules\Shared\Helpers;

class UniversalDataTransformer
{
    public static function transformAny(mixed $any): array { /* ... */ }
}
```

### Why This Is Bad

These create hidden coupling across modules.

---

## 7. Shared Abstraction Placement Rule

### Rule

Shared abstractions **MUST** live inside a **dedicated shared layer**.

### Example Structure

```
Modules/
  Shared/
    Contracts/
    DTO/
    Enums/
    ValueObjects/
```

### Good Example

```php
// Modules/Shared/DTO/MoneyDTO.php
namespace Modules\Shared\DTO;

readonly class MoneyDTO { /* ... */ }
```

### Bad Example

```php
// ❌ "Shared" helper living inside Order module

// Modules/Order/Helpers/MoneyHelper.php
namespace Modules\Order\Helpers;

class MoneyHelper
{
    public static function toCents(float $amount): int { /* ... */ }
}

// Used from Payment, Cart, Inventory — accidental dependency on Order
```

### Why This Is Bad

Creates accidental dependency on Order module.

---

## 8. Strategy Interface Extension Rule

### Rule

Replaceable behaviors **MUST** be exposed through **strategy interfaces**.

### Good Example

```php
namespace Modules\Search\Features\Public\Contracts;

interface SearchEngineContract
{
    public function search(string $query): SearchResultDTO;
}

// Plugins: ElasticsearchPlugin, MeilisearchPlugin, AlgoliaPlugin — each implements SearchEngineContract
```

### Bad Example

```php
// ❌ Core branches on engine name instead of strategy
namespace Modules\Search\Features\Services;

class SearchService
{
    public function search(string $query): array
    {
        $engine = config('search.engine');
        if ($engine === 'elastic') {
            return $this->elastic->search($query);
        }
        if ($engine === 'meili') {
            return $this->meili->search($query);
        }
        // ...
    }
}
```

### Why This Is Bad

Violates open/closed principle.

---

## 9. Integration Facade Rule

### Rule

Complex cross-module interactions **SHOULD** be wrapped inside **integration facades**. Facades provide stable orchestration boundaries.

### Good Example

```php
// Plugin uses public APIs only
namespace Plugins\VendorCommission\Features\Services;

use Modules\Order\Features\Public\OrderPublicApi;
use Modules\Payment\Features\Public\PaymentPublicApi;

class CommissionService
{
    public function __construct(
        private OrderPublicApi $orders,
        private PaymentPublicApi $payments,
    ) {}

    public function settlementForVendor(string $vendorId): SettlementDTO
    {
        $summaries = $this->orders->getSummariesForVendor($vendorId);
        return $this->payments->buildSettlement($summaries);
    }
}
```

### Bad Example

```php
// ❌ Plugin bypasses module boundaries
use Modules\Order\Features\Repositories\OrderRepository;
use Modules\Inventory\Features\Actions\InventoryMutationAction;
use Modules\Shipping\Features\Services\ShipmentPersistenceService;
```

### Why This Is Bad

Breaks module isolation guarantees.

---

## 10. Anti-Corruption Boundary Rule

### Rule

External systems **MUST** never interact directly with domain models. All external integrations must pass through **anti-corruption layers**.

### What Is an Anti-Corruption Layer

A translation boundary between external representation and internal domain model.

### Good Example

```php
// External payload → adapter → domain DTO
namespace Plugins\StripePayment;

class StripePaymentAdapter
{
    public function toMoneyDTO(array $response): MoneyDTO
    {
        return new MoneyDTO(
            amountCents: (int) $response['amount'],
            currency: strtoupper($response['currency']),
        );
    }
}

// Usage in Core/plugin boundary
$money = $this->stripeAdapter->toMoneyDTO($stripeResponse);
```

### Bad Example

```php
// ❌ Infrastructure shape leaks into domain
$order->amount = $response['amt'];
$order->currency = $response['currency_code'];
```

### Why This Is Bad

Leaks infrastructure format into domain model.

---

## 11. External Adapter Isolation Rule

### Rule

All external integrations **MUST** be implemented as **adapters inside plugins**. Never inside domain services.

### Good Example

```
Plugins/StripePayment/StripeAdapter.php
Plugins/SAPIntegration/SapOrderExporter.php
Plugins/ElasticSearch/SearchIndexer.php
```

### Bad Example

```php
// ❌ Infrastructure inside domain module
namespace Modules\Order\Features\Services;

class SapExporter
{
    public function exportToSap(Order $order): void
    {
        // SAP SDK calls directly in Order module
    }
}
```

### Why This Is Bad

Domain becomes dependent on infrastructure.

---

## 12. Hook vs Contract vs Event Selection Rule

### Rule

Choose extension mechanism based on behavior ownership type.

| Situation | Use |
|-----------|-----|
| Replace algorithm | Contract |
| React to lifecycle change | Event |
| Cross-module query | Public API |
| External translation | Adapter |
| Optional workflow injection | Pipeline / Hook |

### Example Mapping

| Need | Mechanism |
|------|-----------|
| Search engine replacement | `SearchEngineContract` |
| Reward after order | `OrderPlaced` event listener |
| Vendor settlement summary query | `PaymentPublicApi` |
| Stripe webhook parsing | `StripeAdapter` |

---

## 13. Extension Point Stability Rule

### Rule

Extension points **MUST** remain stable across refactors. Internal services may change; extension points must not.

### Good Example

```php
// PaymentGatewayContract — stable; implementations swap
interface PaymentGatewayContract
{
    public function charge(MoneyDTO $amount): PaymentResultDTO;
}
```

### Bad Example

```php
// ❌ Plugin depends on pipeline internals
use Modules\Payment\Pipelines\ProcessPaymentPipelineStage3Service
```

### Why This Is Bad

Pipeline internals are not architecture contracts.

---

## 14. Summary Principle

- **Extension points** define safe entry paths.
- **Events** enable safe reactions.
- **Contracts** enable safe replacement.
- **Shared abstractions** enable safe communication.
- **Anti-corruption layers** enable safe external integration.
- **Adapters** protect domain purity.
- **Boundaries** protect system stability.

---
