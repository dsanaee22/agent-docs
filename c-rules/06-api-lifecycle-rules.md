## Philosophy

The goal of this lifecycle is to create a **predictable, scalable, and testable flow** from endpoint to response . so developers , ai and everyone looking into the code understand how we coding

**Core principles:**

- Route names and format should follow standard laravel approach
- Requests handle **validation and normalization and optional authorization** , not domain logic.
- Controllers must stay **thin ,** responsibility is passing data to service class and return response
- Services act as **orchestrators**, not logic containers , but if and only if , the logic was simple we can write it into service other-wise we are going to write it into action classes
- Business logic lives in **Actions**
- Responses are **standardized and predictable using resources as a contract**

**Standard flow:**

```text
Endpoint → Route → Controller → Request → Service → Action(s) → Response
```

---

# 1. Endpoint (API Contract)

## Responsibility

Defines the external contract between client and system.

## Rules

- Use resource-based naming.
- Follow HTTP semantics.
- Keep endpoint naming stable and versioned.
- Avoid verbs in URLs whenever possible.

### Bad Example

```http
POST /user/updateAddressNow
```

Problems:

- Verb-based
- Not RESTful
- Hard to evolve

### Good Example

```http
PATCH /v1/users/{user}/address
```

Benefits:

- Clear resource ownership
- Predictable
- Extensible

---

# 2. Route

## Responsibility

Map endpoint → controller action

- Endpoint should connect to related controller action .

## Rules

- **No business logic**
- Use clear naming conventions following naming conventions rules ( use - between each word ) [Route naming](https://www.notion.so/Route-naming-308429282f2f808dabe0c498b05eb9b0?pvs=21)
- If endpoint is related to a business logic route name ,  Url should define the concept
- **Group routes by version and middleware or a shared concept if its need**
- Put each route in related module
- **Dont use string class name , use class with import [ UsersController , ‘getUser’]**
- **Dont use resource routes since its hide routes , if any thing need to CRUD routes mention each route separately**
- **Since we use modular pattern we have a XRouteServiceProvider that define general concepts like general naming and generalmiddlewares like this :**

```php
    class ReferralRouteServiceProvider extends ServiceProvider
    {
        /**
         * Define the routes for the application.
         *
         * @return void
         */
        public function map()
        {
            $this->mapApiRoutes();
        }
    
        /**
         * Define the "api" routes for the application.
         *
         * These routes are typically stateless.
         *
         * @return void
         */
        protected function mapApiRoutes(): void
        {
            Route::prefix('api/'.config('corals.api_version'))
                ->middleware('api')
                ->domain(config('app.api_domain'))
                ->group(__DIR__.'/../Routes/api.php');
        }
    }
```


### Good Pattern

- Named routes
- Not using resource
- Using controller and related action correctly **[APIProductController::class, 'index']**
- Using prefix to avoid having repetitive users/products

```php
Route::prefix('users/products')->group(function () {
	Route::get('/list', [APIProductController::class, 'index'])->name('user.product.list');
}
```

### Bad Pattern

- Random middleware scattered per route.
- Inconsistent naming.

---

# 3. Controller (Thin Layer)

## Responsibility

Controller is orchestration only there is no logic in controller , its just pass the request to service or related action class and throw a response

**It should:**

1. Receive Request
2. Call Service with validated , sanitized and exact data that method want using toData() comes from request class
3. Return Resource/Response
4. **Response pre-defined message structure to user i mean we define a helper function for success and fail messages and throw it when response is sucsess or fail each of these have a deferent structure**
5. **If Controller is related to api , Name of Controller should be ApiXX ( ApiUserController , ApiOrder Controller ) these are mostly related to application business logic**
6. **For each method it should add 2-3 line comments with correct structure to define , this comments should explain the action and shape of input and output**

## Controller MUST NOT

- Contain business logic
- Execute heavy queries
- Contain complex condition trees
- Manipulate domain state directly

---

### Bad Example (Anti-pattern)

Controller that:

- Validates manually
- Runs queries
- Applies business rules
- Updates models
- Dispatches events

This becomes impossible to maintain.

---

### Good Example (Pattern)

```php
class ReferralController extends APIPublicController
{
    public function __construct(protected ReferralService $service)
    {
        parent::__construct();
    }
		 /**
		     * Getting referral links for user 
		     *
		     * @authenticated
		     *
		     * @route POST api/v1/referral/get-referral-link
		     *
		     * @bodyParam order_id integer required The ID of the order associated with the promotion. Example: 123
		     *
		     * @response 200 {
		     *   "status": "success",
		     *   "message": null,
		     *   "data": []
		     * } Successfully added seller promotion.
		     * @response 401 {"message": "Unauthenticated."} Unauthenticated.
		     * @response 500 {"message": "Server error.", "status": "error", "data": []} Server error message.
		     */
    public function getReferralLink(GetReferralLinkRequest $request): JsonResponse
    {
        $data = $request->getValidatedFormData();
        $response = $this->service->generateReferralLink($data);
        return apiResponse($response, 'Referral Link Successfully Created');
    }
} 

```

### Some Explanation

**API sucsess response:**

```php
if (! function_exists('apiResponse')) {
    /**
     * @return JsonResponse
     */
    function apiResponse($data = [], string $message = '', string $status = 'success', int $HttpStatus = 200, array $headers = [], int $options = 0)
    {
        return response()->json([
            'status' => $status,
            'message' => strip_tags($message),
            'data' => $data,
        ], $HttpStatus, $headers, $options);
    }
}
```

**API error response:**

```php
if (! function_exists('errorResponse')) {

    function errorResponse($message, int $statusCode = 400): JsonResponse
    {
        return response()->json([
            'status' => 'error',
            'message' => $message,
            'data' => [
                'code' => $statusCode,
            ],
        ], $statusCode);
    }
}

```

Insread pure data we can call resource and collections also for data part .

---

# 4. Request (Authorization + Validation + Normalization)

## Responsibility

Request is responsible for turning **raw incoming input** into a **canonical, validated payload** that is safe to pass to the next layer (Service/Action).

Request handles:

- **Authorization** (via `authorize()` using Policies/Gates)
- **Normalization / Sanitization** (convert raw input into canonical format)
- **Validation** (format + constraints)
- **Consistent validation error response** *(only if project standard requires overriding default)*
- **Producing final validated data** (DTO-ready array / payload for Service or Action)

> **Authentication is handled by middleware** (e.g. `auth:sanctum`, `auth:api`) and is not a Request responsibility.

---

## Rules

### Request SHOULD

- Normalize / sanitize input:
    - trim strings
    - convert empty strings to `null`
    - standardize formats (e.g., phone, locale, currency code)
- Validate input structure and format
- Keep output **predictable and canonical** (same input ⇒ same normalized output)

### Request MUST

- Enforce validation rules and return only **validated** data forward
- Perform authorization checks in `authorize()` when needed
- Keep the class thin and deterministic

### Request MUST NOT

- Perform **domain/business logic**
- Execute workflows (create/update entities, dispatch jobs/events, call services)
- Contain multi-step business rules or orchestration
- Perform database queries **except** what validation rules inherently need (e.g., `exists`, `unique`, `Rule::in`, etc.)


---

## Bad Example

A Request that:

- creates shipments / orders
- calculates pricing or commission
- dispatches events / notifications
- calls repositories/services/actions
- performs multi-step decisions (“if X then do Y then do Z”)

---

## Good Example

### Validation Examples

- Using prepareForValidation for sanitizing data with correct approach
- Using array format for rules  ['required', 'email'] instead separator format
- Using attributes part for deferent langs if we have
- Using authorize method
- Using toData method to passed final corrected data to action or service class

```php
use Illuminate\Foundation\Http\FormRequest;

class GetReferralLinkRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    protected function prepareForValidation(): void
    {
        $this->merge([
            'invite_sender_email' => $this->invite_sender_email
                ? strtolower(trim($this->invite_sender_email))
                : null,

            'invite_receiver_email' => $this->invite_receiver_email
                ? strtolower(trim($this->invite_receiver_email))
                : null,

            'invite_sender_name' => $this->invite_sender_name !== null
                ? trim($this->invite_sender_name)
                : null,
        ]);
    }

    public function rules(): array
    {
        return [
            'invite_sender_email'   => ['required', 'email'],
            'invite_receiver_email' => ['nullable', 'email'],
            'invite_sender_name'    => ['nullable', 'string', 'max:255'],
        ];
    }

    public function attributes(): array
    {
        return [
            'invite_sender_email'   => __('validation.attributes.invite_sender_email'),
            'invite_receiver_email' => __('validation.attributes.invite_receiver_email'),
            'invite_sender_name'    => __('validation.attributes.invite_sender_name'),
        ];
    }

    public function toData(): array
    {
        $v = $this->validated();

        return [
            'sender_email'   => $v['invite_sender_email'],
            'receiver_email' => $v['invite_receiver_email'] ?? null,
            'sender_name'    => $v['invite_sender_name'] ?? null,
        ];
    }
}
```

---

## Output Contract

Request should output:

- `validated()` array containing **normalized + validated** fields
- `toData()` — canonical payload for Service/Action: a **typed Input DTO** when multiple fields are needed, not a raw array

**Next layer (Service/Action) assumes:**

- Input is normalized
- Input is validated
- Input is passed as `toData()` (prefer **Input DTO** over associative array)
- Authorization has already been enforced (unless explicitly designed otherwise)

## Some Explanation

Authorization is about **permissions**, not business state.

Typical authorization checks:

- User is authenticated
- User has required role/permission
- User owns the resource
- User belongs to correct tenant / organization
- Feature access is allowed

Authorization SHOULD be implemented in:

- authorize() method inside Request
- Policies / Gates

Authorization MUST NOT include business workflow rules.

# 6. Service Class (Orchestrator)

## Responsibility

Service class is the **use-case entry point** for a specific domain concept (Order, Referral, Payment, Shipment). for example , for user pay , user refund request , user pay remaining balance or such these business logics .

It coordinates the workflow from start to finish and keeps the overall flow **predictable and readable**, while delegating real domain logic to Actions.

Service handles:

- Orchestrating the full use-case flow (step ordering) , if use-case is complex call action class
- Managing transaction boundaries when multiple writes are involved
- Coordinating calls to one or more Actions
- Triggering side effects only after success (events / jobs / notifications)
- Returning a standardized output contract (Result/DTO/array) to the Controller layer

> Service is not the place for heavy domain rules.
>
>
> Service describes **what happens next**, Actions decide **what is valid** and **how it is done**.
>

---

## Rules

### Service SHOULD

- Act as the main entry point for endpoint use-cases
- Orchestrate flow (sequence of steps) mostly action , side effects , return
- Manage high-level concerns:
    - transactions
    - retries / safe boundaries (when relevant)
    - after-success side effects (preferably after commit)
- Delegate business rules and complex logic to Actions if concept is complex but if its simple like 10 line code , we can use same service to handle it or Use Repositories for data access (avoid raw Eloquent queries here) or even Helper classes

### Service SHOULD NOT

- Contain deep business logic or complex decision trees
- Become a “fat service” with dozens of nested `if/else`
- Perform request/auth concerns (`request()`, `auth()`), HTTP responses, or validation
- Contain direct persistence logic everywhere (raw model queries/creates/updates)
- Duplicate logic across multiple methods (extract to Action/Repository)

---

## Example

### Bad Example

A Service with 800 lines of conditional logic, mixed responsibilities:

- eligibility checks
- query building
- record creation
- event dispatch
- response formatting

This becomes a hidden monolith and is hard to test.

---

### Good Example

```php
class ReferralService
{
    public function __construct(
        private GenerateReferralLinkAction $generateReferralLinkAction,
    ) {}

    public function generateReferralLink(ReferralLinkDTO $dto): GenerateReferralLinkResult
    {
        $payload = DB::transaction(function () use ($dto) {
            return $this->generateReferralLinkAction->handle($dto);
        });

        if ($payload->shouldSendInvitation && $payload->invitationDTO) {
            // Ensure invite is only dispatched after DB commit
            SendInvitationJob::dispatch($payload->invitationDTO)->afterCommit();
        }

        return new GenerateReferralLinkResult(
            referralLink: $payload->referralLink,
            referralCode: $payload->referralCode->code,
        );
    }
}
```

---

## Explanation

Think of Service as a **workflow controller** at the application layer:

- It tells the story of the use-case:
    - “Validate → Persist → Notify”
- It ensures atomicity when needed (transactions)
- It guarantees side effects happen only when the main operation succeeds
- It keeps Controllers thin and makes behavior consistent across the system

If someone reads only the Service method, they should understand the high-level behavior without digging into internal logic.

---

## AntiPatterns

### 1) Fat Service (Hidden Monolith)

Signs:

- 300–800+ lines in one method
- nested conditionals everywhere
- mixing validation + persistence + side effects + business rules

Fix:

- Move business rules and complex steps into Actions
- Keep Service as orchestrator

---

### 2) Service Coupled to HTTP/Auth

Bad:

- `auth()` / `request()` inside Service
- returning `response()->json(...)`

Fix:

- Pass required context (user/email/locale) via DTO
- Controller builds HTTP response; Service returns Result/DTO

---

### 3) Service Doing Raw Data Access Everywhere

Bad:

- `Model::query()` scattered inside Service methods
- multiple direct `create/update/delete` calls

Fix:

- Put data access in Repositories (or dedicated persistence Actions)
- Service calls repository/action methods, not raw queries

---

### 4) Side Effects Before Success

Bad:

- dispatching job/event before transaction commit
- sending notifications before DB writes are confirmed

Fix:

- dispatch after success, preferably after commit (`afterCommit`)

---

## Practical Checklist

A Service method is “good” when:

- You can read it like a short story of the workflow
- Transaction boundaries are clear
- Side effects happen only after success
- Business rules live in Actions
- Data access lives in Repositories (or dedicated actions)

This keeps the architecture consistent, testable, and scalable as the system grows.

---

# 7. Action Class (Business Logic Unit)

## Responsibility

Action = single, focused domain operation , that do a business logic

---

## Rules

Action must:

- **Have one responsibility**
- Be directly unit-testable
- **Inputs must be a DTO when the action needs more than one value** — never accept a raw `array` or multiple loose scalar parameters (`execute($user, $id, $method)`). Use a dedicated **Input DTO** (e.g. `SubscriptionCheckoutInputDTO`) built from `Request::toData()` and passed through Service unchanged.
- Inputs should be validated comprehensively before they reach the Action; `user()`, `auth()`, and `request()` must not be called inside the Action — pass `User` and context on the Input DTO only.
- When a use-case also needs a **pipeline / orchestration object** (mutable state across pipes), use a **separate DTO** from the Input DTO (e.g. `SubscriptionCheckoutInputDTO` → Action → `SubscriptionCheckoutDTO` for the pipeline).
- **Output can be array or DTO** — if simple, array is enough; otherwise return a Result/output DTO.
- Able to accessed via a static method , to be able to called outside in deferent files
- Dont trigger a notification , if any notification or email need to trigger , they should trigger out side of action class in service class , we will pass a flag to service class and service class check that flag and if it was true , trigger notification
- In Services , code writted should be like an story readable and divided to small functions , write code from high-level to low-level
- In functions that is generated , mostly is private , but some of them can used in deferent , in these cases , call them from ServiceHelper with an static method .

Use Action when:

- Logic becomes complex
- Logic is related to a business class that is a bit complex
- Logic deserves independent testing

---

### Bad Example

One Action doing:

- Validation
- Persistence
- Notifications
- Analytics

Too many responsibilities , action just need to run main business logic , side effects should handle in Service

---

### Bad Example (multiple loose parameters)

```php
// ❌ Do not pass raw arrays or many scalars into Actions
SubscriptionCheckoutAction::execute(
    $data['user'],
    $data['subscription_id'],
    $data['payment_method'],
);
```

### Good Example

**Request → Service → Action** with a single Input DTO:

```php
// Request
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
```

Separate actions (referral pattern — same DTO rule):

```php
class GenerateReferralLinkAction
{
    /**
     * Constructor
     * @param ReferralService $service
     * @param ReferralLinkDTO $dto
     * @see ReferralCodeGenerateActionTest
     */
    public function __construct(public ReferralService $service, public ReferralLinkDTO $dto)
    {

    }

    /**
     * Execute the action
     * @param ReferralLinkDTO $dto
     * @return self
     */
    public static function execute(ReferralLinkDTO $dto): self
    {
        return (new self(new ReferralService(), $dto));
    }

    /**
     * Handle the action
     * @return array
     * @throws ReferralException
     */
    public function handle(): array
    {
        // Generate Referral Link
        $referralRecord = $this->generateReferralLink();

        // Send Invitation Only if receiver email is provided and its enabled in config
        if ($this->isNeedToSendInvitationLink()) {
            $this->sendInvitationEmail($referralRecord);
        }

        // Return Referral Link
        $code = data_get($referralRecord, 'code');
        return [
            'referral_link' => $this->generateLink($code),
            'referral_code' => $code,
        ];
    }

    /**
     * Check If User Already Logged In
     * @return bool
     */
    public function isUserAlreadyLoggedIn(): bool
    {
        return auth('api')->check();
    }

    /**
     * Check If Need To Send Invitation Link
     * @return bool
     */
    public function isNeedToSendInvitationLink(): bool
    {
        return config('referral.send_invitation_email') && $this->dto->getReceiverEmail();
    }

    /**
     * Generate referral link
     *
     * @return ReferralCode
     * @throws ReferralException
     */
    private function generateReferralLink(): ReferralCode
    {
        // Check if the receiver already exists for guest users
        if ($this->isGuestUserExistsByEmail()) {
            throw new ReferralException('User with this email already exists');
        }

        // Get Or Create Referral Code
        $referralCode = $this->service->getReferralRecord($this->dto->inviteSenderEmail);
        if ($referralCode) {
            return $referralCode;
        }

        // Create new referral code
        $referralUniqueCode = $this->generateUniqueCode();
        $expiresAt = $this->service->getExpiryDate();
        $maxUses = $this->service->getMaxUse();

        // Prepare data for referral record
        $data = [
            'code' => $referralUniqueCode,
            'expires_at' => $expiresAt,
            'max_uses' => $maxUses,
            'status' => ReferralCodeStatusEnum::ACTIVE->value,
        ];

        // Add user-specific data
        if ($this->isUserAlreadyLoggedIn()) {
            $user = auth('api')->user();
            $data['user_id'] = $user->id;
            $data['referrer_email'] = $user->email ?? null;
        } else {
            $data['referrer_email'] = $this->dto->getSenderEmail();
        }

        // Create new referral record
        return ReferralCode::create($data);
    }

    /**
     * Check if user exists by email
     * @return bool
     */
    private function isGuestUserExistsByEmail(): bool
    {
        // If User Already Logged In It's Not Guest
        if ($this->isUserAlreadyLoggedIn()) {
            return false;
        }

        // Sender Email
        $sender_email = $this->dto->getSenderEmail();
        $is_user_existed_by_sender_email = isUserExistedBy('email', $sender_email);

        // Check Is Sender Email Passed And Already Existed
        return $sender_email && $is_user_existed_by_sender_email;
    }

    /**
     * Generate Unique Code To Be Used In Referral Link
     * @return string
     */
    public function generateUniqueCode(): string
    {
        return Str::random(config('referral.referral_code_length', 10));
    }

    /**
     * Send Invitation Email
     * @param ReferralCode $referralRecord
     * @return void
     */
    public function sendInvitationEmail(ReferralCode $referralRecord): void
    {
        // Fill invitation DTO
        $InvitationDTO = new InvitationDTO(
            referralRecord: $referralRecord,
            inviteSenderEmail: user()->email ?? $this->dto->inviteSenderEmail,
            inviteReceiverEmail: $this->dto->inviteReceiverEmail,
            referralLink: $this->generateLink($referralRecord->code) /** @phpstan-ignore-line */
        );

        // Send invitation email if receiver email is provided
        SendInvitationJob::dispatch($InvitationDTO);
    }

    /**
     * Make Referral Link by adding referral code as parameter
     * @param string $referralCode
     * @param string $locale
     * @return string
     */
    public function generateLink(string $referralCode, string $locale = 'en'): string
    {
        return config('app.frontend_url') . '/' . $locale . '/signup?referral_code=' . $referralCode;
    }
} 
```

Each is small, predictable, testable.

---

# 8. Response (Output Layer)

## Responsibility

Provide consistent API responses , we have to general functions for success and fail operations , it means that , if response is error , we have a template otherwise also we have another template , if response be success and expected to pass some details to front end , then we need to Transformer resources .

---

## Rules

- Standard JSON structure.
- Predictable format across all endpoints.
- Consistent error representation.

### Template Example Standard

Success:

```php
if (! function_exists('apiResponse')) {
    /**
     * @return JsonResponse
     */
    function apiResponse($data = [], string $message = '', string $status = 'success', int $HttpStatus = 200, array $headers = [], int $options = 0)
    {
        return response()->json([
            'status' => $status,
            'message' => strip_tags($message),
            'data' => $data,
        ], $HttpStatus, $headers, $options);
    }
}
```

Error:

```php
if (! function_exists('errorResponse')) {

    function errorResponse($message, int $statusCode = 400): JsonResponse
    {
        return response()->json([
            'status' => 'error',
            'message' => $message,
            'data' => [
                'code' => $statusCode,
            ],
        ], $statusCode);
    }
}
```

---

## Data Standard:

- Data is an array contain what ever result system wanted
- Data mostly is a transformer , we use transfer to sync data format that clients want to us
- Its used simply when we want to pass some proceed information to Front-end for example when system asked for list of stories , or getting a details related to an story
- Its also used for the moments that we want to show details to user in our format and user accepted format

```php
return apiResponse(PromotionApiResource::collection($promotions));
```

```php
class PromotionApiResource extends JsonResource
{
    public function toArray($request)
    {
        $value = data_get($this->resource, 'value');
        $currency = data_get($this->resource, 'currency');

        return [
            'id' => data_get($this, 'id'),
            'name' => data_get($this->resource, 'name'),
            'slug' => data_get($this->resource, 'slug'),
            'status' => data_get($this->resource, 'status'),
            'actor_type' => data_get($this->resource, 'actor_type'),
            'type' => data_get($this->resource, 'type'),
            'created_at' => data_get($this->resource, 'created_at'),
            'discount_percentage' => data_get($this->resource, 'discount_percentage'),
            'value' => getPriceSupportedCurrencies($value, $currency),
            'currency' => $currency,
            'start_date' => data_get($this->resource, 'start_date'),
            'end_date' => data_get($this->resource, 'end_date'),
        ];
    }
}
```

### Bad Example

Different response shapes per endpoint:

- `{result: ...}`
- `{ok: true}`
- raw array
- `{data: ...}`

This destroys frontend predictability.

---

### Good Example

Every endpoint follows the same response contract.

---

# Full Lifecycle Example (Narrative)

Request:

```http
PATCH /v1/users/123/address
```

Flow:

1. Route maps endpoint → controller.
2. Controller receives Request + User.
3. Policy validates permissions.
4. Request validates and normalizes input.
5. Controller builds DTO.
6. Service starts transaction.
7. Service executes Actions.
8. Actions apply business rules.
9. Service dispatches events.
10. Controller returns standardized Resource.

---