# Core–Plugin Classification Rule

---

## 1. Purpose

This document defines how to determine whether a feature belongs in the **Core** domain or should be implemented as a **Plugin** extension.

The objective is to ensure that:

- Core modules remain stable and domain-focused.
- Optional capabilities remain removable.
- Replaceable providers stay isolated.
- Domain invariants remain protected.
- Extension architecture stays predictable and scalable.

Incorrect classification leads to architectural drift, hidden coupling, and long-term maintenance risk.

---

## 2. Classification Principle

### Rule

- A feature **MUST** be implemented inside **Core** if it represents **domain truth** or **lifecycle ownership**.
- A feature **MUST** be implemented as a **Plugin** if it **extends behavior** without defining domain invariants.

### Explanation

- **Core** defines what the system *is*. **Plugins** define what the system can *additionally do*.
- **Core** owns workflows. **Plugins** attach to workflows.

---

## 3. Core Indicators Rule

### Rule

A feature **SHOULD** be implemented inside **Core** if most of the following conditions are true.

---

### Indicator 1 — Domain Identity

If removing the feature changes the nature of the system, it belongs to Core.

#### Good Example (Core)

E-commerce system:

- Product, Order, Cart, Inventory, Payment lifecycle

Without these, the system is no longer e-commerce.

#### Bad Example (Plugin)

Stripe integration implemented inside Core:

```php
// ❌ Provider-specific logic in Core — not domain identity
namespace Modules\Payment\Features\Services;

class PaymentService
{
    public function chargeWithStripe(int $amountCents, string $paymentMethodId): void
    {
        // Stripe SDK calls embedded in Core
    }
}
```

#### Why This Is Bad

Stripe is not domain identity. It is only a provider implementation.

---

### Indicator 2 — Domain Invariants

If the feature enforces rules that must always remain true, it belongs to Core.

#### Good Example (Core)

- Order cannot exist without items.
- Payment must create transaction record.
- Inventory cannot go negative.
- Refund cannot exceed captured amount.

```php
// ✅ Invariant enforced in Core domain layer
public function placeOrder(Cart $cart): Order
{
    if ($cart->items->isEmpty()) {
        throw new DomainException('Order must have items');
    }
    // ...
}
```

#### Bad Example (Plugin)

Inventory validation implemented inside plugin:

```php
// ❌ Core inventory flows without correctness — wrong
namespace Plugins\InventoryProtection;

class InventoryProtectionPlugin
{
    public function validateStock(Order $order): void
    {
        if ($this->wouldGoNegative($order)) {
            throw new RuntimeException('Invalid stock');
        }
    }
}
```

#### Why This Is Bad

Inventory correctness is a domain invariant, not an optional extension.

---

### Indicator 3 — Workflow Ownership

If the feature controls lifecycle orchestration, it belongs to Core.

#### Good Example (Core)

```php
// Core owns orchestration
$this->orderService->placeOrder($command);
$this->paymentService->captureTransaction($captureId);
$this->inventoryService->reserve($lines);
```

#### Bad Example (Plugin)

```php
// ❌ Plugin owns primary order creation workflow
namespace Plugins\MarketplaceAutomation;

class MarketplaceAutomationPlugin
{
    public function createOrder(array $data): Order
    {
        return Order::create($data); // lifecycle owned by plugin
    }
}
```

#### Why This Is Bad

Primary workflow ownership must remain inside Core modules.

---

### Indicator 4 — Universal Deployment Requirement

If the feature is required in nearly every deployment, it belongs to Core.

#### Good Example (Core)

- Order placement, Cart updates, Product persistence

#### Bad Example (Plugin)

```php
// ❌ Cart is not optional in commerce — should not be a plugin
namespace Plugins\Cart;

class CartPluginServiceProvider extends ServiceProvider { /* ... */ }
```

#### Why This Is Bad

Cart is not optional in commerce architecture.

---

### Indicator 5 — Core Data Ownership

If feature data represents domain truth, it belongs to Core schema.

#### Good Example (Core)

Tables: `orders`, `order_items`, `products`, `payments`, `inventory_reservations`

#### Bad Example (Plugin)

```php
// ❌ Domain truth duplicated or shadowed in plugin-only tables
Schema::create('plugin_orders_shadow_table', function (Blueprint $table) {
    $table->id();
    $table->unsignedBigInteger('order_id');
    $table->string('shadow_status'); // order state should live on orders
});
```

#### Why This Is Bad

Domain truth must live in domain schema.

---

## 4. Plugin Indicators Rule

### Rule

A feature **SHOULD** be implemented as a **Plugin** if most of the following conditions are true.

---

### Indicator 1 — Replaceable Provider Logic

If the implementation may change depending on environment, vendor, or configuration, it belongs to Plugin.

#### Good Example (Plugin)

- Stripe gateway, PayPal gateway, Crypto gateway
- SMS provider, Search engine adapter

```php
// ✅ Plugin implements contract; Core depends on interface only
namespace Plugins\StripePayment;

class StripePaymentGateway implements PaymentGatewayContract { /* ... */ }
```

#### Bad Example (Core)

```php
// ❌ Concrete provider inside Core service
namespace Modules\Payment\Features\Services;

class PaymentService
{
    public function process(): void
    {
        $gateway = new StripePaymentGateway();
        $gateway->charge(...);
    }
}
```

#### Why This Is Bad

Provider logic must remain replaceable without modifying Core.

---

### Indicator 2 — Optional Behavior Extension

If removing the feature does not break domain workflows, it belongs to Plugin.

#### Good Example (Plugin)

- Referral rewards, AI-generated SEO, Slack notifications, Analytics exporters

```php
// Optional: listener can be removed; order flow unchanged
class SendSlackNotificationOnOrderPlaced { /* ... */ }
```

#### Bad Example (Core Dependency)

```php
// ❌ Core cannot save product without optional AI
namespace Modules\Catalog\Features\Services;

class ProductService
{
    public function __construct(
        private AiSeoGenerator $aiSeo, // required optional feature
    ) {}

    public function save(Product $product): void
    {
        $product->seo = $this->aiSeo->generate($product);
        $product->save();
    }
}
```

#### Why This Is Bad

Optional logic must never become required logic.

---

### Indicator 3 — Environment-Specific Logic

If behavior changes per country, tenant, or deployment environment, it belongs to Plugin.

#### Good Example (Plugin)

- German VAT formatter, Iran payment gateway, EU invoice numbering, Tenant-specific pricing

```php
namespace Plugins\GermanVat;

class GermanVatFormatterPlugin implements TaxFormatterContract { /* ... */ }
```

#### Bad Example (Core)

```php
// ❌ Country-specific rules hardcoded in Core
namespace Modules\Tax\Features\Services;

class TaxCalculationService
{
    public function vatForProduct(Product $product): float
    {
        if (config('app.country') === 'DE') {
            return 0.19; // Germany VAT hardcoded in Core
        }
        return 0.0;
    }
}
```

#### Why This Is Bad

Environment-specific logic reduces portability of Core.

---

### Indicator 4 — Event-Reactive Behavior

If the feature reacts to events instead of owning workflows, it belongs to Plugin.

#### Good Example (Plugin)

- Reward points after `OrderPlaced`
- Email after `PaymentSucceeded`
- Webhook dispatch after `ProductSaved`

```php
class GrantPointsAfterOrderPlaced
{
    public function handle(OrderPlaced $event): void { /* ... */ }
}
```

#### Bad Example (Core Workflow Hijack)

```php
// ❌ Reactive concern mutates order creation inside Core
namespace Modules\Reward\Features\Services;

class RewardService
{
    public function hookIntoOrderCreation(Order $order): void
    {
        $order->points_reserved = $this->calculatePoints($order);
        $order->save(); // side effect inside reward module controlling order flow
    }
}
```

#### Why This Is Bad

Reactive logic must not control lifecycle execution.

---

### Indicator 5 — Feature-Specific Data Storage

If feature data is isolated from domain truth, it belongs to Plugin schema.

#### Good Example (Plugin)

Tables: `referral_links`, `referral_rewards`, `ai_suggestions`, `search_sync_logs`

#### Bad Example (Core Pollution)

```php
// ❌ Feature columns on domain aggregate
Schema::table('orders', function (Blueprint $table) {
    $table->foreignId('referral_campaign_id')->nullable();
    $table->decimal('ai_score', 5, 2)->nullable();
    $table->unsignedInteger('search_rank_cache')->nullable();
});
```

#### Why This Is Bad

Feature-specific data must not pollute domain schema.

---

## 5. Gray Zone Classification Rule

### Rule

If classification is unclear, apply the **decision matrix** (Section 6) before implementation.

### Examples

| Topic | Case A | Case B |
|--------|--------|--------|
| **Loyalty points** | Optional reward feature → **Plugin** | Core payment currency abstraction → **Core** |
| **Vendor commission** | Single-vendor platform, optional marketplace → **Plugin** | Marketplace-first architecture → **Core module** |
| **Search** | Search capability (domain) → **Core** (interfaces / orchestration) | Elasticsearch adapter → **Plugin** |

---

## 6. Decision Matrix Rule

Evaluate each feature using the following matrix.

| Question | If YES → Likely |
|----------|-----------------|
| Is it required in every deployment? | **Core** |
| Is it a domain invariant? | **Core** |
| Does it own lifecycle orchestration? | **Core** |
| Does removing it break system correctness? | **Core** |
| Is it provider-specific? | **Plugin** |
| Is it environment-specific? | **Plugin** |
| Is it replaceable without domain impact? | **Plugin** |
| Is it event-reactive only? | **Plugin** |

Classification should follow the **majority** outcome.

---

## 7. Architecture Review Checklist

Before implementing a new feature, reviewers **MUST** verify:

- Does this feature define domain truth?
- Does it control lifecycle orchestration?
- Can the system function without it?
- Is it provider-specific?
- Is it environment-specific?
- Is it replaceable?
- Does it introduce schema coupling?
- Does it depend on extension points only?

**If most answers indicate optionality → Plugin.**  
**If most indicate invariants → Core.**

---

## 8. Anti-Patterns to Avoid

### Never place inside Core

- Payment provider SDK logic
- Analytics exporters
- External API adapters
- AI enrichment services
- Notification channel implementations
- Search engine implementations
- Tenant-specific overrides
- Country-specific formatting rules

### Never place inside Plugin

- Order lifecycle orchestration
- Inventory correctness validation
- Payment transaction state machine
- Domain aggregate invariants
- Core persistence logic

---

## 9. Summary Principle

- **Core** defines system identity.
- **Plugins** define system variability.
- **Core** owns invariants.
- **Plugins** attach behaviors.
- **Core** remains stable.
- **Plugins** remain replaceable.

---
