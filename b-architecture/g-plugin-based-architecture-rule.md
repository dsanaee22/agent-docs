# Plugin-Based Architecture Rule

---

## 1. Purpose

This document defines how the system supports safe extensibility through plugins without violating modular boundaries or introducing architectural instability.

The objective is to ensure:

- Core modules remain stable and minimal.
- Optional features are implemented as plugins.
- External integrations remain isolated.
- Module boundaries remain protected.
- The system stays replaceable and scalable over time.

Plugins extend behavior. They must never reshape core workflows.

---

## 2. Plugin Scope Rule

### Rule

Optional features, external integrations, and replaceable providers **MUST** be implemented as plugins instead of being embedded into core modules.

### Explanation

Core modules should contain domain invariants and lifecycle orchestration only. Provider-specific or environment-specific logic belongs to plugins.

### Good Example

```php
// Modules/Payment/Features/Public/Contracts/PaymentGatewayContract.php
namespace Modules\Payment\Features\Public\Contracts;

interface PaymentGatewayContract
{
    public function charge(int $amountCents, array $metadata): ChargeResultDTO;
}

// Modules/Payment/Features/Services/PaymentService.php (core — provider-agnostic)
namespace Modules\Payment\Features\Services;

class PaymentService
{
    public function __construct(
        private PaymentGatewayContract $gateway,
    ) {}

    public function processPayment(PaymentCommand $command): void
    {
        $this->gateway->charge($command->amountCents, $command->metadata);
    }
}

// Plugins/StripePayment/StripePaymentGateway.php (plugin — Stripe-specific)
namespace Plugins\StripePayment;

use Modules\Payment\Features\Public\Contracts\PaymentGatewayContract;

class StripePaymentGateway implements PaymentGatewayContract
{
    public function charge(int $amountCents, array $metadata): ChargeResultDTO
    {
        // Stripe SDK calls only here
    }
}
```

### Bad Example

```php
// ❌ Core PaymentService embeds every provider
namespace Modules\Payment\Features\Services;

class PaymentService
{
    public function chargeWithStripe(int $amountCents): void { /* ... */ }
    public function chargeWithPaypal(int $amountCents): void { /* ... */ }
    public function chargeWithCrypto(int $amountCents): void { /* ... */ }
}
```

### Why This Is Bad

Every new provider forces modification of core logic and increases coupling.

---

## 3. Public Extension Point Rule

### Rule

Plugins **MUST** interact with the system only through public extension points such as contracts, events, and public APIs.

### Explanation

Extension points define safe integration boundaries. Internal actions and repositories are not extension points.

### Good Example

```php
// Modules/Order/Features/Services/OrderService.php — core emits event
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

// Plugins/Rewards/Listeners/RewardUserAfterOrderListener.php — plugin reacts
namespace Plugins\Rewards\Listeners;

use Modules\Order\Features\Events\OrderPlaced;

class RewardUserAfterOrderListener
{
    public function handle(OrderPlaced $event): void
    {
        $this->rewardService->grantPointsForOrder($event->orderId);
    }
}
```

### Bad Example

```php
// ❌ Plugin reaches into Order internals
namespace Plugins\Rewards\Services;

use Modules\Order\Features\Actions\CreateOrderAction;

class RewardService
{
    public function __construct(
        private CreateOrderAction $createOrderAction, // internal action — not an extension point
    ) {}
}
```

### Why This Is Bad

Internal actions are not stable integration contracts and may change anytime.

---

## 4. Internal Dependency Restriction Rule

### Rule

Plugins **MUST NOT** depend on internal repositories, models, or action classes of other modules.

### Explanation

Only public APIs and contracts are considered stable integration surfaces.

### Good Example

```php
// Plugins/PriceComparison/Features/Services/PriceComparisonService.php
namespace Plugins\PriceComparison\Features\Services;

use Modules\Catalog\Features\Public\ProductPublicApi;

class PriceComparisonService
{
    public function __construct(
        private ProductPublicApi $products,
    ) {}

    public function compare(string $productId): array
    {
        $dto = $this->products->find($productId);
        return $this->buildComparison($dto);
    }
}
```

### Bad Example

```php
// ❌ Plugin depends on Catalog internals
namespace Plugins\PriceComparison\Features\Services;

use Modules\Catalog\Features\Repositories\EloquentProductRepository;
use Modules\Catalog\Features\Models\Product;

class PriceComparisonService
{
    public function __construct(
        private EloquentProductRepository $productRepo,
    ) {}

    public function compare(string $productId): ?Product
    {
        return $this->productRepo->findWithRelations($productId);
    }
}
```

### Why This Is Bad

Repository structure may change without notice and break plugin behavior.

---

## 5. Plugin Removability Rule

### Rule

Plugins **MUST** remain removable without breaking core workflows.

### Explanation

A plugin should never become a hidden dependency of the domain lifecycle.

### Good Example

```php
// Modules/Catalog/Features/Services/ProductService.php — core never calls plugin
namespace Modules\Catalog\Features\Services;

class ProductService
{
    public function saveProduct(array $data): Product
    {
        $product = Product::updateOrCreate(['id' => $data['id'] ?? null], $data);
        event(new ProductSaved($product->id));
        return $product;
    }
}

// Plugins/AiReview/Listeners/GenerateAiSuggestionsListener.php — optional side effect
namespace Plugins\AiReview\Listeners;

use Modules\Catalog\Features\Events\ProductSaved;

class GenerateAiSuggestionsListener
{
    public function handle(ProductSaved $event): void
    {
        $this->suggestionStore->storeForProduct($event->productId);
    }
}
```

### Bad Example

```php
// ❌ Core cannot run without the plugin
namespace Modules\Catalog\Features\Services;

use Plugins\AiReview\AiReviewPlugin;

class ProductService
{
    public function saveProduct(array $data): Product
    {
        $product = Product::updateOrCreate(['id' => $data['id'] ?? null], $data);
        $seo = AiReviewPlugin::generateSeo($product);
        $product->update(['seo_meta' => $seo]);
        return $product;
    }
}
```

### Why This Is Bad

Removing plugin breaks product persistence.

---

## 6. Single Responsibility Plugin Rule

### Rule

Each plugin **MUST** implement one clear responsibility.

### Explanation

Plugins are extensions, not feature bundles.

### Good Example

```php
// Plugins/StripePayment/StripePaymentServiceProvider.php
namespace Plugins\StripePayment;

use Illuminate\Support\ServiceProvider;

class StripePaymentServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->bind(PaymentGatewayContract::class, StripePaymentGateway::class);
    }

    public function boot(): void
    {
        Route::post('/webhooks/stripe', [StripeWebhookController::class, 'handle']);
    }
}
```

### Bad Example

```php
// ❌ One plugin does everything
namespace Plugins\CommerceMega;

class CommerceMegaServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->registerPayment();
        $this->registerDiscounts();
        $this->registerAnalytics();
        $this->registerShipping();
        $this->registerNotifications();
        $this->registerReferrals();
        $this->registerFraud();
    }
}
```

### Why This Is Bad

Creates a hidden monolith inside plugin architecture.

---

## 7. Contract-Based Integration Rule

### Rule

Plugins **MUST** integrate using contracts instead of concrete implementations.

### Explanation

Contracts guarantee replaceability and stability.

### Good Example

```php
// Core binds contract in AppServiceProvider or module provider
$this->app->bind(
    PaymentGatewayContract::class,
    config('payment.driver') === 'stripe'
        ? StripePaymentGateway::class
        : PaypalPaymentGateway::class
);

// Plugin registers implementation
// Plugins/StripePayment/StripePaymentGateway.php
class StripePaymentGateway implements PaymentGatewayContract
{
    public function charge(int $amountCents, array $metadata): ChargeResultDTO
    {
        // ...
    }
}
```

### Bad Example

```php
// ❌ Core hard-codes concrete class
namespace Modules\Payment\Features\Services;

class PaymentService
{
    public function charge(int $amountCents): void
    {
        $gateway = new StripePaymentGateway();
        $gateway->charge($amountCents, []);
    }
}
```

### Why This Is Bad

Prevents adding new providers without modifying core.

---

## 8. Plugin Data Isolation Rule

### Rule

Plugins **SHOULD** store their own data separately from core tables whenever possible.

### Explanation

Plugin removal must not affect core schema integrity.

### Good Example

```php
// Plugins/Referral/Database/Migrations/2025_01_01_000001_create_referral_links_table.php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('referral_links', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained()->cascadeOnDelete();
            $table->string('code')->unique();
            $table->timestamps();
        });
    }
};
```

### Bad Example

```php
// ❌ Plugin alters core domain table
Schema::table('orders', function (Blueprint $table) {
    $table->string('referral_code')->nullable();
    $table->decimal('referral_reward_amount', 10, 2)->nullable();
});
```

### Why This Is Bad

Pollutes domain schema and prevents safe removal.

---

## 9. Explicit Plugin Registration Rule

### Rule

Plugins **MUST** register themselves through a clear and centralized service provider.

### Explanation

Plugin bootstrapping must remain predictable and traceable.

### Good Example

```php
// Plugins/StripePayment/StripePaymentServiceProvider.php
namespace Plugins\StripePayment;

use Illuminate\Support\ServiceProvider;

class StripePaymentServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->mergeConfigFrom(__DIR__.'/../config/stripe.php', 'stripe');
        $this->app->bind(PaymentGatewayContract::class, StripePaymentGateway::class);
    }

    public function boot(): void
    {
        $this->loadRoutesFrom(__DIR__.'/../routes/webhooks.php');
        $this->loadMigrationsFrom(__DIR__.'/../Database/Migrations');
        Event::listen(OrderPaid::class, RecordStripePaymentListener::class);
    }
}
```

### Bad Example

```php
// ❌ Scattered bootstrap in random files
// routes/web.php
require base_path('plugins/stripe/helpers.php');

// bootstrap/app.php
include_once __DIR__.'/../plugins/stripe/init.php';

// config/app.php — manual fragment
'providers' => [
    // ...
    // someone added Stripe by hand without a package
];
```

### Why This Is Bad

Makes plugin lifecycle unpredictable and difficult to debug.

---

## 10. Boundary Respect Rule

### Rule

Plugins **MUST** respect modular boundaries and **MUST NOT** bypass module APIs.

### Explanation

Plugin architecture does not relax modular architecture rules.

### Good Example

```php
// Plugins/VendorCommission/Features/Services/CommissionCalculator.php
namespace Plugins\VendorCommission\Features\Services;

use Modules\Order\Features\Public\OrderPublicApi;
use Modules\Payment\Features\Public\PaymentPublicApi;

class CommissionCalculator
{
    public function __construct(
        private OrderPublicApi $orders,
        private PaymentPublicApi $payments,
    ) {}

    public function calculateForVendor(string $vendorId): MoneyDTO
    {
        $orderSummaries = $this->orders->getSummariesForVendor($vendorId);
        $settlements = $this->payments->getSettlementsForVendor($vendorId);
        return $this->compute($orderSummaries, $settlements);
    }
}
```

### Bad Example

```php
// ❌ Plugin bypasses module public APIs
namespace Plugins\VendorCommission\Features\Services;

use Modules\Order\Features\Repositories\OrderRepository;
use Modules\Inventory\Features\Actions\InventoryMutationAction;
use Modules\Shipping\Features\Services\ShipmentPersistenceService;

class CommissionCalculator
{
    public function __construct(
        private OrderRepository $orderRepository,
        private InventoryMutationAction $inventoryMutation,
        private ShipmentPersistenceService $shipmentPersistence,
    ) {}
}
```

### Why This Is Bad

Breaks module isolation guarantees.

---

## 11. Summary Principle

- **Plugins** extend behavior.
- **Core** owns workflows.
- **Contracts** define communication.
- **Events** enable integration.
- **Boundaries** protect architecture.

---
