# Test Case Rules

## Philosophy

> A test file is documentation that never lies.
> A reader should understand the full feature behaviour by reading the tests alone — no source code needed.

---

## 1 — Structure: Group by Behaviour, Not by Method

Tests are grouped by **user-facing behaviour**, not by which method or class they test.
Each group has a section comment that describes the scenario in plain English.

```php
// ✅ Correct — grouped by behaviour
// ── 1. User can checkout a subscription ──────────────────────────────────────
public function test_authenticated_user_can_checkout_subscription(): void { ... }
public function test_unauthenticated_user_cannot_checkout(): void { ... }

// ── 2. Pending records are created ───────────────────────────────────────────
public function test_pending_order_is_created_on_checkout(): void { ... }
public function test_pending_invoice_is_created_on_checkout(): void { ... }

// ❌ Wrong — random order, no grouping, no story
public function test_order(): void { ... }
public function test_inactive(): void { ... }
public function test_invoice(): void { ... }
public function test_user(): void { ... }
```

### Section Comment Format

```php
// ── {number}. {Behaviour being tested} ───────────────────────────────────────
```

Every group needs at least one `✅` (happy path) test and one `❌` (failure/edge case) test where applicable.

---

## 2 — Test Method Naming

Test names are full English sentences that describe **what happens** and **under what condition**.

```
test_{subject}_{action/outcome}
test_{condition}_{expected_result}
```

```php
// ✅ Correct — reads like a requirement
public function test_authenticated_user_can_checkout_subscription(): void
public function test_unauthenticated_user_cannot_checkout(): void
public function test_pending_order_is_created_on_checkout(): void
public function test_inactive_plan_returns_error(): void
public function test_user_with_active_same_plan_cannot_buy_again(): void

// ❌ Wrong — vague, tells you nothing about what is being tested
public function test_checkout(): void
public function test_order_created(): void
public function test_error(): void
public function testItWorks(): void
```

### Naming Pattern by Test Type

| Test Type | Pattern | Example |
|---|---|---|
| Happy path | `test_{subject}_can_{action}` | `test_authenticated_user_can_checkout_subscription` |
| Unhappy path | `test_{subject}_cannot_{action}` | `test_unauthenticated_user_cannot_checkout` |
| Side effect | `test_{record}_is_{state}_on_{action}` | `test_pending_order_is_created_on_checkout` |
| Rejection | `test_{condition}_returns_{error}` | `test_inactive_plan_returns_error` |
| Business rule | `test_{user_state}_{cannot_do_thing}` | `test_user_with_active_same_plan_cannot_buy_again` |

---

## 3 — Helpers: Extract Repeated Setup

Any setup repeated across more than one test becomes a **private helper method**.
Helpers live at the top of the class under a `// ── Helpers ──` section comment.

```php
// ✅ Correct — shared setup extracted to helpers
// ── Helpers ──────────────────────────────────────────────────────────────────

private function activePlan(array $overrides = []): SubscriptionPlan
{
    return SubscriptionPlan::factory()->create(array_merge([
        'price'     => 19.99,
        'currency'  => 'USD',
        'is_active' => true,
    ], $overrides));
}

private function postCheckout(User $user, SubscriptionPlan $plan): TestResponse
{
    $token = $user->createToken('mobile')->plainTextToken;

    return $this->withToken($token)
        ->postJson('/api/v1/subscriptions/checkout', [
            'subscription_id' => $plan->id,
            'payment_method'  => 'fake',
        ]);
}
```

```php
// ❌ Wrong — setup duplicated in every test
public function test_pending_order_is_created_on_checkout(): void
{
    $user = User::factory()->create();
    $token = $user->createToken('mobile')->plainTextToken;
    $plan = SubscriptionPlan::factory()->create(['price' => 19.99, 'is_active' => true]);

    $this->withToken($token)->postJson('/api/v1/subscriptions/checkout', [...]);
}

public function test_pending_invoice_is_created_on_checkout(): void
{
    $user = User::factory()->create();
    $token = $user->createToken('mobile')->plainTextToken;
    $plan = SubscriptionPlan::factory()->create(['price' => 19.99, 'is_active' => true]);

    $this->withToken($token)->postJson('/api/v1/subscriptions/checkout', [...]);
}
```

### Helper Rules

- Helpers are always `private`
- Helpers are typed — input and return type always declared
- Helpers accept `array $overrides = []` when the factory needs flexibility
- Helpers are named after what they produce, not what they do: `activePlan()` not `createActivePlan()`

---

## 4 — One Behaviour per Test

Each test asserts **one thing**. If a test is asserting two unrelated outcomes, it should be two tests.

```php
// ✅ Correct — one behaviour, focused assertion
public function test_pending_order_is_created_on_checkout(): void
{
    $user = $this->giveMeFactoryUser();
    $plan = $this->activePlan();

    $this->postCheckout($user, $plan);

    $this->assertDatabaseHas('orders', [
        'user_id' => $user->id,
        'status'  => 'pending',
    ]);
}

// ❌ Wrong — testing order, invoice, and transaction all in one test
public function test_checkout_creates_records(): void
{
    $user = $this->giveMeFactoryUser();
    $plan = $this->activePlan();

    $this->postCheckout($user, $plan);

    $this->assertDatabaseHas('orders', [...]);
    $this->assertDatabaseHas('invoices', [...]);
    $this->assertDatabaseHas('payment_transactions', [...]);
}
```

> Exception: asserting multiple fields on the **same record** in one test is fine.
> Asserting records across **different tables** for different concerns is not.

---

## 5 — Assert the Right Thing

Every test must assert the **specific outcome** of the behaviour — not just that no exception was thrown.

```php
// ✅ Correct — asserts status, structure, and values
$response->assertOk()
    ->assertJsonPath('status', 'success')
    ->assertJsonStructure([
        'data' => [
            'order_id',
            'invoice_id',
            'checkout_url',
        ],
    ]);

// ✅ Correct — asserts DB state with meaningful field values
$this->assertDatabaseHas('orders', [
    'user_id' => $user->id,
    'subscription_plan_id' => $plan->id,
    'status' => 'pending',
    'type'   => 'subscription',
]);

// ❌ Wrong — only asserts the response came back, not what it contains
$response->assertOk();

// ❌ Wrong — asserts DB has a row but with no meaningful fields
$this->assertDatabaseHas('orders', [
    'user_id' => $user->id,
]);
```

---

## 6 — Test the Negative — What Should NOT Happen

For every business rule rejection, also assert that the **side effects did not happen**.

```php
// ✅ Correct — asserts both the response AND the missing side effect
public function test_user_is_not_pro_before_payment_success(): void
{
    $user = $this->giveMeFactoryUser();
    $plan = $this->activePlan();

    $this->postCheckout($user, $plan);

    // Assert user state did not change
    $this->assertFalse($user->fresh()->isPro());

    // Assert no active subscription was created
    $this->assertDatabaseMissing('user_subscriptions', [
        'user_id' => $user->id,
        'status'  => 'active',
    ]);
}

// ❌ Wrong — only checks the HTTP response, ignores side effects
public function test_user_is_not_pro_before_payment_success(): void
{
    $this->postCheckout($user, $plan)->assertOk();
}
```

---

## 7 — Use Overrides to Test Edge Cases

Factory helpers should accept `array $overrides` so edge cases are tested without duplicating helper logic.

```php
// ✅ Correct — same helper, override only what the test cares about
public function test_inactive_plan_returns_error(): void
{
    $user = $this->giveMeFactoryUser();
    $plan = $this->activePlan(['is_active' => false]); // one override, clean

    $this->postCheckout($user, $plan)
        ->assertStatus(404)
        ->assertJsonPath('status', 'error');
}

// ❌ Wrong — new factory call duplicated inside the test
public function test_inactive_plan_returns_error(): void
{
    $user = $this->giveMeFactoryUser();
    $plan = SubscriptionPlan::factory()->create([
        'price'     => 19.99,
        'currency'  => 'USD',
        'is_active' => false,
    ]);
    ...
}
```

---

## 8 — HTTP Status Codes Are Always Asserted Explicitly

Never assume a response is correct. Assert the exact HTTP status code alongside the body.

```php
// ✅ Correct
$this->postCheckout($user, $plan)
    ->assertStatus(409)
    ->assertJsonPath('status', 'error');

// ✅ Correct for success
$response->assertOk(); // 200
$response->assertCreated(); // 201

// ❌ Wrong — assertJson passes even on a 500 with matching body
$response->assertJsonPath('status', 'error');
```

### Standard Status Codes to Assert

| Scenario | Code | Assert |
|---|---|---|
| Success read | 200 | `assertOk()` |
| Success created | 201 | `assertCreated()` |
| Unauthenticated | 401 | `assertUnauthorized()` |
| Forbidden | 403 | `assertForbidden()` |
| Not found | 404 | `assertNotFound()` |
| Conflict / business rule | 409 | `assertStatus(409)` |
| Validation error | 422 | `assertUnprocessable()` |

---

## Full Structure Template

```php
class FeatureNameTest extends TestCase
{
    use DatabaseTransactions;

    // ── Helpers ──────────────────────────────────────────────────────────────

    private function someHelper(array $overrides = []): Model { ... }
    private function postSomeAction(User $user, Model $model): TestResponse { ... }

    // ── 1. Happy path behaviour ───────────────────────────────────────────────

    public function test_authenticated_user_can_do_action(): void { ... }
    public function test_unauthenticated_user_cannot_do_action(): void { ... }

    // ── 2. Side effects are created ───────────────────────────────────────────

    public function test_record_is_created_on_action(): void { ... }

    // ── 3. What should NOT happen ─────────────────────────────────────────────

    public function test_user_state_does_not_change_before_confirmation(): void { ... }

    // ── 4. Business rule rejections ───────────────────────────────────────────

    public function test_inactive_resource_returns_error(): void { ... }
    public function test_duplicate_action_is_rejected(): void { ... }
}
```

---

## 9 — Comment Every Block Inside a Test

Every logical block inside a test — Arrange, Act, Assert — gets a one-line comment above it.
This makes the test readable as a plain English story without needing to parse the code.

```php
// ✅ Correct — every block has a comment, reads like a story
public function test_pending_order_is_created_on_checkout(): void
{
    // Arrange — a verified user and an active plan
    $user = $this->giveMeFactoryUser();
    $plan = $this->activePlan();

    // Act — user submits a checkout request
    $this->postCheckout($user, $plan);

    // Assert — a pending order is persisted with the correct fields
    $this->assertDatabaseHas('orders', [
        'user_id'              => $user->id,
        'subscription_plan_id' => $plan->id,
        'status'               => 'pending',
        'type'                 => 'subscription',
    ]);
}
```

```php
// ❌ Wrong — no comments, reader must decode each line
public function test_pending_order_is_created_on_checkout(): void
{
    $user = $this->giveMeFactoryUser();
    $plan = $this->activePlan();

    $this->postCheckout($user, $plan);

    $this->assertDatabaseHas('orders', [
        'user_id' => $user->id,
        'status'  => 'pending',
    ]);
}
```

### Comment Rules Inside Tests

- `// Arrange —` describes the state being set up and why it matters
- `// Act —` describes the action the user is taking
- `// Assert —` describes what outcome is being verified
- Add context after the dash — never just write `// Arrange` alone
- When a test has multiple assert blocks (allowed for related assertions), each gets its own comment

```php
// ✅ Multiple assert blocks — each commented
public function test_user_is_not_pro_before_payment_success(): void
{
    // Arrange — a fresh user with no subscription
    $user = $this->giveMeFactoryUser();
    $plan = $this->activePlan();

    // Act — user completes checkout but payment is not yet confirmed
    $this->postCheckout($user, $plan);

    // Assert — user Pro status is not granted yet
    $this->assertFalse($user->fresh()->isPro());

    // Assert — no active subscription record exists
    $this->assertDatabaseMissing('user_subscriptions', [
        'user_id' => $user->id,
        'status'  => 'active',
    ]);
}
```

---

## 10 — Test Data Should Be Meaningless Unless It Matters

Only set values the test actually cares about. Every hardcoded value is a question — "why this value?" If you can't answer it, remove it.

```php
// ❌ Wrong — why 19.99? why USD? does this test care?
$plan = SubscriptionPlan::factory()->create([
    'price'    => 19.99,
    'currency' => 'USD',
]);

// ✅ Correct — test doesn't care about price, don't set it
$plan = SubscriptionPlan::factory()->create();

// ✅ Correct — test DOES care, so the value has meaning
public function test_invoice_amount_matches_plan_price(): void
{
    // Arrange — a plan with a known price to assert against
    $plan = $this->activePlan(['price' => 49.99]);

    // now 49.99 has a reason — we're about to assert it
}
```

---

## 11 — Arrange, Act, Assert — Always in That Order

Every test follows three sections in strict order. Never mix them.

```php
// ✅ Correct — clean AAA order
public function test_pending_order_is_created_on_checkout(): void
{
    // Arrange
    $user = $this->giveMeFactoryUser();
    $plan = $this->activePlan();

    // Act
    $this->postCheckout($user, $plan);

    // Assert
    $this->assertDatabaseHas('orders', [
        'user_id' => $user->id,
        'status'  => 'pending',
    ]);
}

// ❌ Wrong — asserting before acting, setup mixed with assertions
public function test_pending_order_is_created_on_checkout(): void
{
    $user = $this->giveMeFactoryUser();
    $this->assertDatabaseMissing('orders', ['user_id' => $user->id]);
    $plan = $this->activePlan();
    $this->postCheckout($user, $plan);
    $this->assertDatabaseHas('orders', ['user_id' => $user->id]);
}
```

---

## 12 — Never Assert on Data You Created

Only assert on data the **system produced** — not data you put in yourself.

```php
// ❌ Wrong — asserting your own factory data proves nothing
$plan = SubscriptionPlan::factory()->create(['is_active' => true]);
$this->assertTrue($plan->is_active); // you just set this yourself

// ✅ Correct — asserting what the system did in response to your input
$this->postCheckout($user, $plan);
$this->assertDatabaseHas('orders', ['status' => 'pending']); // system set this
```

---

## 13 — Database Assertions Must Be Scoped Enough to Be Unique

Always include enough fields to ensure the assertion matches the specific record created by this test — not any row in the table.

```php
// ❌ Risky — could match any pending order row from any test
$this->assertDatabaseHas('orders', [
    'status' => 'pending',
]);

// ✅ Correct — scoped to this user and plan, cannot false-positive
$this->assertDatabaseHas('orders', [
    'user_id'              => $user->id,
    'subscription_plan_id' => $plan->id,
    'status'               => 'pending',
    'type'                 => 'subscription',
]);
```

---

## 14 — Use `->fresh()` When Asserting State Changes on Models

After an action that modifies a model, always reload it from the database before asserting on it.

```php
// ❌ Wrong — $user is the stale in-memory instance
$this->postCheckout($user, $plan);
$this->assertFalse($user->isPro()); // may give false confidence

// ✅ Correct — reload from DB to get the actual current state
$this->postCheckout($user, $plan);
$this->assertFalse($user->fresh()->isPro());
```

---

## 15 — Test Class Covers One Feature, Not One Class

A test file maps to a **user-facing feature**, not a service, action, or pipe class.

```
// ❌ Wrong — mirrors code structure, not user behaviour
SubscriptionCheckoutActionTest
SubscriptionServiceTest
CreatePendingOrderPipeTest

// ✅ Correct — mirrors features the user actually experiences
SubscriptionCheckoutTest       → the full checkout flow
SubscriptionWebhookTest        → payment gateway callbacks
SubscriptionCancellationTest   → cancellation flow
```

> If your test class name ends in `ServiceTest` or `ActionTest`, it is testing implementation — not behaviour. Rename it around the feature.

---

## Full Structure Template

```php
class FeatureNameTest extends TestCase
{
    use DatabaseTransactions;

    // ── Helpers ──────────────────────────────────────────────────────────────

    private function someHelper(array $overrides = []): Model { ... }
    private function postSomeAction(User $user, Model $model): TestResponse { ... }

    // ── 1. Happy path behaviour ───────────────────────────────────────────────

    public function test_authenticated_user_can_do_action(): void
    {
        // Arrange — a verified user with the required state
        $user = $this->giveMeFactoryUser();
        $model = $this->someHelper();

        // Act — user performs the action
        $response = $this->postSomeAction($user, $model);

        // Assert — response is correct and expected records exist
        $response->assertOk()->assertJsonPath('status', 'success');
    }

    // ── 2. Side effects are created ───────────────────────────────────────────

    public function test_record_is_created_on_action(): void
    {
        // Arrange
        $user = $this->giveMeFactoryUser();
        $model = $this->someHelper();

        // Act
        $this->postSomeAction($user, $model);

        // Assert — the expected record was persisted with correct fields
        $this->assertDatabaseHas('table', [
            'user_id' => $user->id,
            'status'  => 'pending',
        ]);
    }

    // ── 3. What should NOT happen ─────────────────────────────────────────────

    public function test_user_state_does_not_change_before_confirmation(): void
    {
        // Arrange
        $user = $this->giveMeFactoryUser();
        $model = $this->someHelper();

        // Act
        $this->postSomeAction($user, $model);

        // Assert — user status was not upgraded prematurely
        $this->assertFalse($user->fresh()->isPro());

        // Assert — no active record was created
        $this->assertDatabaseMissing('table', ['user_id' => $user->id, 'status' => 'active']);
    }

    // ── 4. Business rule rejections ───────────────────────────────────────────

    public function test_inactive_resource_returns_error(): void
    {
        // Arrange — an inactive resource that should be rejected
        $user  = $this->giveMeFactoryUser();
        $model = $this->someHelper(['is_active' => false]);

        // Act + Assert — system rejects with correct status and error body
        $this->postSomeAction($user, $model)
            ->assertNotFound()
            ->assertJsonPath('status', 'error');
    }
}
```

---

## Quick Reference

| Rule | Do | Don't |
|---|---|---|
| Structure | Group by behaviour with section comments | Random order, no grouping |
| Naming | Full English sentence describing outcome | `test_checkout`, `testItWorks` |
| Setup | Private typed helpers with `$overrides` | Duplicate factory calls in every test |
| Focus | One behaviour per test | Multiple unrelated assertions |
| Assertions | Assert status + body + DB state | Assert only that no exception was thrown |
| Negative tests | Assert what did NOT happen | Only assert the HTTP response |
| Edge cases | Override helper with `$overrides` | New factory call inside the test |
| HTTP status | Always assert explicitly | Assume 200 if body looks right |
| Block comments | Comment every Arrange / Act / Assert block | No comments, bare code |
| Test data | Only set values the test cares about | Hardcode irrelevant fields |
| AAA order | Arrange → Act → Assert, strictly | Mix setup and assertions |
| Own data | Only assert what the system produced | Assert values you set yourself |
| DB scoping | Include enough fields to be unique | Assert on a single generic field |
| Model state | Use `->fresh()` after mutations | Assert on stale in-memory instance |
| Test class scope | One feature per class | One service or action per class |