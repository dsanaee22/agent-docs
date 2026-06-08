### **Single responsibility principle**

A class should have only one responsibility.

Bad:

```php
public function update(Request $request): string
{
    $validated = $request->validate([
        'title' => 'required|max:255',
        'events' => 'required|array:date,type'
    ]);

    foreach ($request->events as $event) {
        $date = $this->carbon->parse($event['date'])->toString();

        $this->logger->log('Update event ' . $date . ' :: ' . $);
    }

    $this->event->updateGeneralEvent($request->validated());

    return back();
}
```

Good:

```php
public function update(UpdateRequest $request): string
{
    $this->logService->logEvents($request->events);

    $this->event->updateGeneralEvent($request->validated());

    return back();
}
```

[🔝 Back to contents](#contents)

### **Methods should do just one thing**

A function should do just one thing and do it well.

Bad:

```php
public function getFullNameAttribute(): string
{
    if (auth()->user() && auth()->user()->hasRole('client') && auth()->user()->isVerified()) {
        return 'Mr. ' . $this->first_name . ' ' . $this->middle_name . ' ' . $this->last_name;
    } else {
        return $this->first_name[0] . '. ' . $this->last_name;
    }
}
```

Good:

```php
public function getFullNameAttribute(): string
{
    return $this->isVerifiedClient() ? $this->getFullNameLong() : $this->getFullNameShort();
}

public function isVerifiedClient(): bool
{
    return auth()->user() && auth()->user()->hasRole('client') && auth()->user()->isVerified();
}

public function getFullNameLong(): string
{
    return 'Mr. ' . $this->first_name . ' ' . $this->middle_name . ' ' . $this->last_name;
}

public function getFullNameShort(): string
{
    return $this->first_name[0] . '. ' . $this->last_name;
}
```

[🔝 Back to contents](#contents)

### **Fat models, skinny controllers**

Put all DB related logic into Eloquent models.

Bad:

```php
public function index()
{
    $clients = Client::verified()
        ->with(['orders' => function ($q) {
            $q->where('created_at', '>', Carbon::today()->subWeek());
        }])
        ->get();

    return view('index', ['clients' => $clients]);
}
```

Good:

```php
public function index()
{
    return view('index', ['clients' => $this->client->getWithNewOrders()]);
}

class Client extends Model
{
    public function getWithNewOrders(): Collection
    {
        return $this->verified()
            ->with(['orders' => function ($q) {
                $q->where('created_at', '>', Carbon::today()->subWeek());
            }])
            ->get();
    }
}
```

[🔝 Back to contents](#contents)

### **Validation**

Move validation from controllers to Request classes.

Bad:

```php
public function store(Request $request)
{
    $request->validate([
        'title' => 'required|unique:posts|max:255',
        'body' => 'required',
        'publish_at' => 'nullable|date',
    ]);

    ...
}
```

Good:

```php
public function store(PostRequest $request)
{
    ...
}

class PostRequest extends Request
{
    public function rules(): array
    {
        return [
            'title' => 'required|unique:posts|max:255',
            'body' => 'required',
            'publish_at' => 'nullable|date',
        ];
    }
}
```

[🔝 Back to contents](#contents)

### **Business logic should be in service class**

A controller must have only one responsibility, so move business logic from controllers to service classes.

Bad:

```php
public function store(Request $request)
{
    if ($request->hasFile('image')) {
        $request->file('image')->move(public_path('images') . 'temp');
    }
    
    ...
}
```

Good:

```php
public function store(Request $request)
{
    $this->articleService->handleUploadedImage($request->file('image'));

    ...
}

class ArticleService
{
    public function handleUploadedImage($image): void
    {
        if (!is_null($image)) {
            $image->move(public_path('images') . 'temp');
        }
    }
}
```

[🔝 Back to contents](#contents)

### **Don't repeat yourself (DRY)**

Reuse code when you can. SRP is helping you to avoid duplication. Also, reuse Blade templates, use Eloquent scopes etc.

Bad:

```php
public function getActive()
{
    return $this->where('verified', 1)->whereNotNull('deleted_at')->get();
}

public function getArticles()
{
    return $this->whereHas('user', function ($q) {
            $q->where('verified', 1)->whereNotNull('deleted_at');
        })->get();
}
```

Good:

```php
public function scopeActive($q)
{
    return $q->where('verified', true)->whereNotNull('deleted_at');
}

public function getActive(): Collection
{
    return $this->active()->get();
}

public function getArticles(): Collection
{
    return $this->whereHas('user', function ($q) {
            $q->active();
        })->get();
}
```

[🔝 Back to contents](#contents)

### **Prefer to use Eloquent over using Query Builder and raw SQL queries. Prefer collections over arrays**

Eloquent allows you to write readable and maintainable code. Also, Eloquent has great built-in tools like soft deletes, events, scopes etc. You may want to check out [Eloquent to SQL reference](https://github.com/alexeymezenin/eloquent-sql-reference)

Bad:

```sql
SELECT *
FROM `articles`
WHERE EXISTS (SELECT *
              FROM `users`
              WHERE `articles`.`user_id` = `users`.`id`
              AND EXISTS (SELECT *
                          FROM `profiles`
                          WHERE `profiles`.`user_id` = `users`.`id`) 
              AND `users`.`deleted_at` IS NULL)
AND `verified` = '1'
AND `active` = '1'
ORDER BY `created_at` DESC
```

Good:

```php
Article::has('user.profile')->verified()->latest()->get();
```

[🔝 Back to contents](#contents)

### **Mass assignment**

Bad:

```php
$article = new Article;
$article->title = $request->title;
$article->content = $request->content;
$article->verified = $request->verified;

// Add category to article
$article->category_id = $category->id;
$article->save();
```

Good:

```php
$category->article()->create($request->validated());
```

[🔝 Back to contents](#contents)

### **Do not execute queries in Blade templates and use eager loading (N + 1 problem)**

Bad (for 100 users, 101 DB queries will be executed):

```blade
@foreach (User::all() as $user)
    {{ $user->profile->name }}
@endforeach
```

Good (for 100 users, 2 DB queries will be executed):

```php
$users = User::with('profile')->get();

@foreach ($users as $user)
    {{ $user->profile->name }}
@endforeach
```

[🔝 Back to contents](#contents)

### **Chunk data for data-heavy tasks**

Bad:

```php
$users = $this->get();

foreach ($users as $user) {
    ...
}
```

Good:

```php
$this->chunk(500, function ($users) {
    foreach ($users as $user) {
        ...
    }
});
```

[🔝 Back to contents](#contents)

### **Prefer descriptive method and variable names over comments**

Bad:

```php
// Determine if there are any joins
if (count((array) $builder->getQuery()->joins) > 0)
```

Good:

```php
if ($this->hasJoins())
```

[🔝 Back to contents](#contents)

### **Do not put JS and CSS in Blade templates and do not put any HTML in PHP classes**

Bad:

```javascript
let article = `{{ json_encode($article) }}`;
```

Better:

```php
<input id="article" type="hidden" value='@json($article)'>

Or

<button class="js-fav-article" data-article='@json($article)'>{{ $article->name }}<button>
```

In a Javascript file:

```javascript
let article = $('#article').val();
```

The best way is to use specialized PHP to JS package to transfer the data.

[🔝 Back to contents](#contents)

### **Use config and language files, constants instead of text in the code**

Bad:

```php
public function isNormal(): bool
{
    return $article->type === 'normal';
}

return back()->with('message', 'Your article has been added!');
```

Good:

```php
public function isNormal()
{
    return $article->type === Article::TYPE_NORMAL;
}

return back()->with('message', __('app.article_added'));
```

[🔝 Back to contents](#contents)

### **Use standard Laravel tools accepted by community**

Prefer to use built-in Laravel functionality and community packages instead of using 3rd party packages and tools. Any developer who will work with your app in the future will need to learn new tools. Also, chances to get help from the Laravel community are significantly lower when you're using a 3rd party package or tool. Do not make your client pay for that.

Task | Standard tools | 3rd party tools
------------ | ------------- | -------------
Authorization | Policies | Entrust, Sentinel and other packages
Compiling assets | Laravel Mix, Vite | Grunt, Gulp, 3rd party packages
Development Environment | Laravel Sail, Homestead | Docker
Deployment | Laravel Forge | Deployer and other solutions
Unit testing | PHPUnit, Mockery | Phpspec, Pest
Browser testing | Laravel Dusk | Codeception
DB | Eloquent | SQL, Doctrine
Templates | Blade | Twig
Working with data | Laravel collections | Arrays
Form validation | Request classes | 3rd party packages, validation in controller
Authentication | Built-in | 3rd party packages, your own solution
API authentication | Laravel Passport, Laravel Sanctum | 3rd party JWT and OAuth packages
Creating API | Built-in | Dingo API and similar packages
Working with DB structure | Migrations | Working with DB structure directly
Localization | Built-in | 3rd party packages
Realtime user interfaces | Laravel Echo, Pusher | 3rd party packages and working with WebSockets directly
Generating testing data | Seeder classes, Model Factories, Faker | Creating testing data manually
Task scheduling | Laravel Task Scheduler | Scripts and 3rd party packages
DB | MySQL, PostgreSQL, SQLite, SQL Server | MongoDB

[🔝 Back to contents](#contents)

### **Follow Laravel naming conventions**

Follow [PSR standards](https://www.php-fig.org/psr/psr-12/).

Also, follow naming conventions accepted by Laravel community:

What | How | Good | Bad
------------ | ------------- | ------------- | -------------
Controller | singular | ArticleController | ~~ArticlesController~~
Route | plural | articles/1 | ~~article/1~~
Route name | snake_case with dot notation | users.show_active | ~~users.show-active, show-active-users~~
Model | singular | User | ~~Users~~
hasOne or belongsTo relationship | singular | articleComment | ~~articleComments, article_comment~~
All other relationships | plural | articleComments | ~~articleComment, article_comments~~
Table | plural | article_comments | ~~article_comment, articleComments~~
Pivot table | singular model names in alphabetical order | article_user | ~~user_article, articles_users~~
Table column | snake_case without model name | meta_title | ~~MetaTitle; article_meta_title~~
Model property | snake_case | $model->created_at | ~~$model->createdAt~~
Foreign key | singular model name with _id suffix | article_id | ~~ArticleId, id_article, articles_id~~
Primary key | - | id | ~~custom_id~~
Migration | - | 2017_01_01_000000_create_articles_table | ~~2017_01_01_000000_articles~~
Method | camelCase | getAll | ~~get_all~~
Method in resource controller | [table](https://laravel.com/docs/master/controllers#resource-controllers) | store | ~~saveArticle~~
Method in test class | camelCase | testGuestCannotSeeArticle | ~~test_guest_cannot_see_article~~
Variable | camelCase | $articlesWithAuthor | ~~$articles_with_author~~
Collection | descriptive, plural | $activeUsers = User::active()->get() | ~~$active, $data~~
Object | descriptive, singular | $activeUser = User::active()->first() | ~~$users, $obj~~
Config and language files index | snake_case | articles_enabled | ~~ArticlesEnabled; articles-enabled~~
View | kebab-case | show-filtered.blade.php | ~~showFiltered.blade.php, show_filtered.blade.php~~
Config | snake_case | google_calendar.php | ~~googleCalendar.php, google-calendar.php~~
Contract (interface) | adjective or noun | AuthenticationInterface | ~~Authenticatable, IAuthentication~~
Trait | adjective | Notifiable | ~~NotificationTrait~~
Trait [(PSR)](https://www.php-fig.org/bylaws/psr-naming-conventions/) | adjective | NotifiableTrait | ~~Notification~~
Enum | singular | UserType | ~~UserTypes~~, ~~UserTypeEnum~~
FormRequest | singular | UpdateUserRequest | ~~UpdateUserFormRequest~~, ~~UserFormRequest~~, ~~UserRequest~~
Seeder | singular | UserSeeder | ~~UsersSeeder~~

[🔝 Back to contents](#contents)

### **Convention over configuration**

As long as you follow certain conventions, you do not need to add additional configuration.

Bad:

```php
// Table name 'Customer'
// Primary key 'customer_id'
class Customer extends Model
{
    const CREATED_AT = 'created_at';
    const UPDATED_AT = 'updated_at';

    protected $table = 'Customer';
    protected $primaryKey = 'customer_id';

    public function roles(): BelongsToMany
    {
        return $this->belongsToMany(Role::class, 'role_customer', 'customer_id', 'role_id');
    }
}
```

Good:

```php
// Table name 'customers'
// Primary key 'id'
class Customer extends Model
{
    public function roles(): BelongsToMany
    {
        return $this->belongsToMany(Role::class);
    }
}
```

[🔝 Back to contents](#contents)

### **Use shorter and more readable syntax where possible**

Bad:

```php
$request->session()->get('cart');
$request->input('name');
```

Good:

```php
session('cart');
$request->name;
```

More examples:

Common syntax | Shorter and more readable syntax
------------ | -------------
`Session::get('cart')` | `session('cart')`
`$request->session()->get('cart')` | `session('cart')`
`Session::put('cart', $data)` | `session(['cart' => $data])`
`$request->input('name'), Request::get('name')` | `$request->name, request('name')`
`return Redirect::back()` | `return back()`
`is_null($object->relation) ? null : $object->relation->id` | `optional($object->relation)->id` (in PHP 8: `$object->relation?->id`)
`return view('index')->with('title', $title)->with('client', $client)` | `return view('index', compact('title', 'client'))`
`$request->has('value') ? $request->value : 'default';` | `$request->get('value', 'default')`
`Carbon::now(), Carbon::today()` | `now(), today()`
`App::make('Class')` | `app('Class')`
`->where('column', '=', 1)` | `->where('column', 1)`
`->orderBy('created_at', 'desc')` | `->latest()`
`->orderBy('age', 'desc')` | `->latest('age')`
`->orderBy('created_at', 'asc')` | `->oldest()`
`->select('id', 'name')->get()` | `->get(['id', 'name'])`
`->first()->name` | `->value('name')`

[🔝 Back to contents](#contents)

### **Use IoC / Service container instead of new Class**

new Class syntax creates tight coupling between classes and complicates testing. Use IoC container or facades instead.

Bad:

```php
$user = new User;
$user->create($request->validated());
```

Good:

```php
public function __construct(protected User $user) {}

...

$this->user->create($request->validated());
```

[🔝 Back to contents](#contents)

### **Do not get data from the `.env` file directly**

Pass the data to config files instead and then use the `config()` helper function to use the data in an application.

Bad:

```php
$apiKey = env('API_KEY');
```

Good:

```php
// config/api.php
'key' => env('API_KEY'),

// Use the data
$apiKey = config('api.key');
```

[🔝 Back to contents](#contents)

### **Store dates in the standard format. Use accessors and mutators to modify date format**

A date as a string is less reliable than an object instance, e.g. a Carbon-instance. It's recommended to pass Carbon objects between classes instead of date strings. Rendering should be done in the display layer (templates):

Bad:

```php
{{ Carbon::createFromFormat('Y-d-m H-i', $object->ordered_at)->toDateString() }}
{{ Carbon::createFromFormat('Y-d-m H-i', $object->ordered_at)->format('m-d') }}
```

Good:

```php
// Model
protected $casts = [
    'ordered_at' => 'datetime',
];

// Blade view
{{ $object->ordered_at->toDateString() }}
{{ $object->ordered_at->format('m-d') }}
```

[🔝 Back to contents](#contents)

### **Do not use DocBlocks**

DocBlocks reduce readability. Use a descriptive method name and modern PHP features like return type hints instead.

Bad:

```php
/**
 * The function checks if given string is a valid ASCII string
 *
 * @param string $string String we get from frontend which might contain
 *                       illegal characters. Returns True is the string
 *                       is valid.
 *
 * @return bool
 * @author  John Smith
 *
 * @license GPL
 */

public function checkString($string)
{
}
```

Good:

```php
public function isValidAsciiString(string $string): bool
{
}
```

[🔝 Back to contents](#contents)

### **Other good practices**

Avoid using patterns and tools that are alien to Laravel and similar frameworks (i.e. RoR, Django). If you like Symfony (or Spring) approach for building apps, it's a good idea to use these frameworks instead.

Never put any logic in routes files.

Minimize usage of vanilla PHP in Blade templates.

Use in-memory DB for testing.

Do not override standard framework features to avoid problems related to updating the framework version and many other issues.

Use modern PHP syntax where possible, but don't forget about readability.

Avoid using View Composers and similar tools unless you really know what you're doing. In most cases, there is a better way to solve the problem.

# Clean Code Rules: Comments & Vertical Grouping

## Rule 1 — One-Line Comment per Logical Block

Every logical block of code gets exactly one line above it.
The comment explains **what** the block does or **why** it exists — never **how**.

```php
// ✅ Correct — explains what and why
// Build the initial pipeline context from input
$context = new SubscriptionCheckoutContext(
    user:               $data->user,
    subscriptionPlanId: $data->subscriptionPlanId,
    paymentMethod:      $data->paymentMethod,
);

// Create pending records atomically — no payment moves yet
$contextAfterRecords = DB::transaction(fn () =>
    app(Pipeline::class)
        ->send($context)
        ->through([
            ResolveSubscriptionPlanPipe::class,
            EnsureUserCanPurchaseSubscriptionPipe::class,
            CreatePendingSubscriptionOrderPipe::class,
            CreatePendingInvoicePipe::class,
            CreatePendingPaymentTransactionPipe::class,
        ])
        ->thenReturn()
);

// Hand off to payment provider and build the checkout response
return app(Pipeline::class)
    ->send($contextAfterRecords)
    ->through([
        InitializePaymentProviderPipe::class,
        BuildSubscriptionCheckoutResponsePipe::class,
    ])
    ->thenReturn()
    ->response;
```

```php
// ❌ Wrong — no comments, reader must reverse-engineer intent
$context = new SubscriptionCheckoutContext(
    user:               $data->user,
    subscriptionPlanId: $data->subscriptionPlanId,
    paymentMethod:      $data->paymentMethod,
);

$contextAfterRecords = DB::transaction(fn () =>
    app(Pipeline::class)
        ->send($context)
        ->through([...])
        ->thenReturn()
);

return app(Pipeline::class)
    ->send($contextAfterRecords)
    ->through([...])
    ->thenReturn()
    ->response;
```

```php
// ❌ Wrong — comment describes how, not what
// Calling new SubscriptionCheckoutContext with user, plan id and payment method
$context = new SubscriptionCheckoutContext(...);
```

---

### Comment Rules

- One line only — never a paragraph above a block
- Describes intent, not implementation
- Written in plain English, no technical noise
- No redundant comments — if the code already reads clearly, skip it

```php
// ❌ Redundant — the code says this already
// Get the user
$user = $request->user();

// ✅ Only comment when it adds meaning
// Resolve the authenticated learner for preference scoping
$user = $request->user();
```

---

## Rule 2 — Vertical Grouping

Code that belongs together has **no blank line** between it.
A blank line means a **new concern starts here**.

```php
// ✅ Correct — tight grouping, blank lines only between concerns
// Resolve the subscription plan and validate user eligibility
$plan = SubscriptionPlan::findOrFail($data->subscriptionPlanId);
$this->ensureUserCanPurchase($data->user, $plan);

// Create pending order and attach the resolved plan
$order = SubscriptionOrder::create([
    'user_id' => $data->user->id,
    'plan_id' => $plan->id,
    'status'  => 'pending',
]);
$order->plan()->associate($plan);

// Dispatch confirmation event
OrderCreated::dispatch($order);
```

```php
// ❌ Wrong — blank lines inside a single logical unit
$plan = SubscriptionPlan::findOrFail($data->subscriptionPlanId);

$this->ensureUserCanPurchase($data->user, $plan);  // belongs with above

$order = SubscriptionOrder::create([
    'user_id' => $data->user->id,

    'plan_id' => $plan->id,                         // no reason to split this

    'status'  => 'pending',
]);
```

---

### Grouping Rules

- Lines that work on the same data or same step → no blank line between them
- Lines that start a different concern → blank line before them
- Never put a blank line inside a constructor, array, or method call
- A comment above a block is part of that block — no blank line between the comment and its code

```php
// ❌ Wrong — blank line between comment and its block breaks the unit
// Create pending records atomically

$contextAfterRecords = DB::transaction(...);

// ✅ Correct — comment sits directly on top of its block
// Create pending records atomically
$contextAfterRecords = DB::transaction(...);
```

---

## The Combined Mental Model

```
[blank line]
// What this block does
$related = code();
$thatBelongs = together();
$inOneUnit = here();

[blank line]
// What this next block does
$different = concern();
$startsHere = now();
```

> **Blank line** = a new thought starts here
> **Comment** = here is what this thought is about
> **No blank line** = this is still the same thought

---

## Full Example — Before and After

### Before
```php
public function handle(SubscriptionCheckoutData $data): array
{
    $context = new SubscriptionCheckoutContext(
        user: $data->user,
        subscriptionPlanId: $data->subscriptionPlanId,
        paymentMethod: $data->paymentMethod,
    );
    $contextAfterRecords = DB::transaction(fn () =>
        app(Pipeline::class)
            ->send($context)
            ->through([
                ResolveSubscriptionPlanPipe::class,
                EnsureUserCanPurchaseSubscriptionPipe::class,
                CreatePendingSubscriptionOrderPipe::class,
                CreatePendingInvoicePipe::class,
                CreatePendingPaymentTransactionPipe::class,
            ])
            ->thenReturn()
    );
    return app(Pipeline::class)
        ->send($contextAfterRecords)
        ->through([
            InitializePaymentProviderPipe::class,
            BuildSubscriptionCheckoutResponsePipe::class,
        ])
        ->thenReturn()
        ->response;
}
```

### After
```php
public function handle(SubscriptionCheckoutData $data): array
{
    // Build the initial pipeline context from input
    $context = new SubscriptionCheckoutContext(
        user:               $data->user,
        subscriptionPlanId: $data->subscriptionPlanId,
        paymentMethod:      $data->paymentMethod,
    );

    // Create pending records atomically — no payment moves yet
    $contextAfterRecords = DB::transaction(fn () =>
        app(Pipeline::class)
            ->send($context)
            ->through([
                ResolveSubscriptionPlanPipe::class,
                EnsureUserCanPurchaseSubscriptionPipe::class,
                CreatePendingSubscriptionOrderPipe::class,
                CreatePendingInvoicePipe::class,
                CreatePendingPaymentTransactionPipe::class,
            ])
            ->thenReturn()
    );

    // Hand off to payment provider and build the checkout response
    return app(Pipeline::class)
        ->send($contextAfterRecords)
        ->through([
            InitializePaymentProviderPipe::class,
            BuildSubscriptionCheckoutResponsePipe::class,
        ])
        ->thenReturn()
        ->response;
}
```

---

## Rule 3 — Every Function Has a One-Line DocBlock with Typed Input and Output

Every method must have a DocBlock with one sentence describing what it does, fully typed parameters in the signature, and a declared return type. The DocBlock clarifies what the signature alone cannot.

---

### The Structure

```php
/**
 * One sentence — what this method does.
 *
 * @param  Type  $param  What this param represents (only when not self-evident)
 * @return Type          What is returned (only when the type alone is unclear)
 */
public function methodName(Type $param): ReturnType
```

---

### Rules

- **One sentence only** in the description — if you need more, the method does too much
- **Every parameter typed** in the signature — never `$data`, never untyped arrays
- **Return type always declared** in the signature — never omit it
- **`@param`** only when the name or type alone doesn't explain the purpose
- **`@return`** only when the return type alone isn't clear — use it to describe array shapes, union meanings, or nullable intent
- **Never** use `@param` and `@return` just to repeat what the signature already says

---

### Examples

```php
// ✅ Correct — one sentence, typed signature, @return clarifies the array shape
/**
 * Run the subscription checkout pipeline and return the payment gateway response.
 *
 * @return array{checkout_url: string, order_id: int, expires_at: string}
 */
public function handle(SubscriptionCheckoutData $data): array
{
    ...
}
```

```php
// ✅ Correct — simple method, signature is fully self-explanatory, no @param/@return needed
/**
 * Check whether the user has an active subscription.
 */
public function hasActiveSubscription(User $user): bool
{
    ...
}
```

```php
// ✅ Correct — nullable return worth a one-line @return clarification
/**
 * Find a published course by ID, or null if not found or unpublished.
 *
 * @return Course|null
 */
public function findPublished(int $courseId): ?Course
{
    ...
}
```

```php
// ✅ Correct — @param adds meaning the type alone doesn't give
/**
 * Sync the learner's selected courses and dispatch the sync event.
 *
 * @param  int[]  $courseIds  IDs of courses the learner wants selected
 */
public function syncPreferences(int $userId, array $courseIds): void
{
    ...
}
```

```php
// ❌ Wrong — no DocBlock, untyped input, no return type
public function checkout($data)
{
    ...
}
```

```php
// ❌ Wrong — DocBlock just repeats the signature, adds nothing
/**
 * Handle the data.
 *
 * @param  SubscriptionCheckoutData  $data
 * @return array
 */
public function handle(SubscriptionCheckoutData $data): array
{
    ...
}
```

```php
// ❌ Wrong — description is vague, tells you nothing
/**
 * Process the request.
 */
public function handle(SubscriptionCheckoutData $data): array
{
    ...
}
```

---

### When to Use `@param` and `@return`

| Situation | Use DocBlock tag? |
|---|---|
| `int $userId` | ❌ Self-evident |
| `User $user` | ❌ Self-evident |
| `array $courseIds` → needs to signal `int[]` | ✅ `@param int[] $courseIds` |
| `array` return with known shape | ✅ `@return array{key: type}` |
| `?Course` return | ✅ Optionally clarify why null |
| `bool` return | ❌ Self-evident |
| `void` return | ❌ Never document void |

---

## Quick Reference

| Rule | Do | Don't |
|---|---|---|
| Block comments | One line per block, explains intent | Paragraph comments, describes how |
| Redundant comments | Skip if code is self-evident | Comment every single line |
| Comment placement | Directly above its block, no gap | Blank line between comment and code |
| Blank lines | Between different concerns only | Inside a single logical unit |
| Constructor / array args | No blank lines between arguments | Split args with blank lines |
| Grouping signal | No blank line = same thought | Blank line = new thought |
| DocBlock description | One sentence, explains what/why | Vague ("process", "handle"), or missing |
| Parameter types | Always typed in signature | Untyped `$data`, raw `array` |
| Return type | Always declared in signature | Omitted |
| `@param` / `@return` | Only when signature isn't enough | Repeating what signature already says |
[🔝 Back to contents](#contents)
