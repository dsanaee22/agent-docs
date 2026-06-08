
---

## 7. Action Input — Always Use a DTO (Never Raw Arrays or Loose Parameters)

When an Action needs **more than one input value**, it must receive a single **Input DTO** — not a raw `array`, and not multiple scalar arguments.

### Rules

| Do | Don't |
|---|---|
| `execute(SubscriptionCheckoutInputDTO $input)` | `execute($user, $planId, $method)` |
| `Request::toData()` returns `SubscriptionCheckoutInputDTO` | `toData()` returns `['user' => …, 'subscription_id' => …]` |
| Service forwards the same DTO: `Action::execute($input)` | Service unpacks array keys into Action parameters |
| Put `User`, tenant, locale, etc. on the DTO | Call `auth()` / `request()` inside the Action |

### Input DTO vs pipeline DTO

- **Input DTO** — immutable validated input from HTTP (`SubscriptionCheckoutInputDTO`). Passed Request → Service → Action.
- **Pipeline / state DTO** — mutable object used inside the Action for pipes (`SubscriptionCheckoutDTO`). Built inside the Action from the Input DTO.

Do not reuse the pipeline DTO as the public Action input when it accumulates DB models and provider state.

### Example (subscription checkout)

```php
// Gateway Request
public function toData(): SubscriptionCheckoutInputDTO
{
    $validated = $this->validated();

    return new SubscriptionCheckoutInputDTO(
        user: $this->user(),
        subscriptionPlanId: (int) $validated['subscription_id'],
        paymentMethod: $validated['payment_method'],
    );
}

// Service
public function checkout(SubscriptionCheckoutInputDTO $input): array
{
    return SubscriptionCheckoutAction::execute($input);
}

// Action
public static function execute(SubscriptionCheckoutInputDTO $input): array
{
    return (new self)->handle($input);
}

public function handle(SubscriptionCheckoutInputDTO $input): array
{
    $dto = new SubscriptionCheckoutDTO(
        user: $input->user,
        subscriptionPlanId: $input->subscriptionPlanId,
        paymentMethod: $input->paymentMethod,
    );

    // … pipeline uses $dto …
}
```

See also: `docs/c-rules/06-api-lifecycle-rules.md` → **§7 Action Class**.