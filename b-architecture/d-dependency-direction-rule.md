# Dependency Direction Rule

## Purpose

This document defines the allowed dependency directions between the main layers and components of the system.

Its purpose is to keep the architecture predictable, stable, and easy to evolve by preventing improper coupling and circular dependencies.

Dependency direction must remain intentional and controlled.

---

# Core Principle

Dependencies must always flow from outer layers toward inner business-oriented layers in a controlled and predictable way.

Higher-level orchestration layers may depend on lower-level implementation layers only according to the architectural structure defined by the system.

No component should depend on a layer that conceptually belongs above it.

---

# Why Dependency Direction Matters

Incorrect dependency direction leads to:

- circular dependencies
- hidden coupling
- fragile architecture
- difficult testing
- poor maintainability
- architectural drift over time

Clear dependency direction allows the system to remain understandable and safe to change.

---

# Architectural Dependency Flow

The expected dependency direction in this system is:

Controller  
↓  
Service  
↓  
Action  
↓  
Model / Infrastructure

This represents the default application flow.

Each layer may depend only on the layer(s) that are architecturally below or adjacent to it, according to its role.

---

# Allowed Dependencies

## Controller Layer

Controllers may depend on:

- Request classes
- DTO creation helpers
- Service classes
- API Resources / Response classes
- Policies where applicable

Controllers should not depend directly on:

- repositories for business flow
- low-level infrastructure concerns
- unrelated modules
- internal details of downstream layers

Controllers act only as entry points and coordinators of HTTP-level flow.

---

## Service Layer

Services may depend on:

- Action classes
- Models when necessary
- Repository abstractions if the project uses them in a justified way
- Transaction management helpers
- Domain-oriented supporting services

Services should not depend on:

- controllers
- request objects
- API resources
- presentation-layer concerns

Services represent application use-case orchestration.

---

## Action Layer

Actions may depend on:

- Models
- domain value objects
- enums
- narrowly scoped helpers
- infrastructure abstractions only when truly necessary

Actions should not depend on:

- controllers
- request objects
- response resources
- HTTP concerns
- unrelated orchestration layers

Actions should remain focused on business behavior.

---

## Model Layer

Models may depend on:

- Eloquent relationships
- casts
- accessors / mutators
- simple internal helpers
- framework-provided model behavior

Models should not depend on:

- services
- controllers
- action classes
- request validation
- response formatting
- module orchestration logic

Models represent persistent entities, not workflow coordinators.

---

## Resource / Response Layer

Resources may depend on:

- models
- DTO-like response formatting helpers
- transformation helpers

Resources should not depend on:

- services
- action classes
- request objects
- domain mutation logic

Resources are output-only components.

---

## Request / Validation Layer

Request classes may depend on:

- validation rules
- authorization checks where appropriate
- input normalization helpers

Request classes should not depend on:

- services
- actions
- repositories
- domain workflows

Request validation belongs to input validation, not business orchestration.

---

# Forbidden Dependency Directions

The following dependency directions are forbidden:

- Model → Service
- Model → Controller
- Action → Controller
- Action → Request
- Service → Controller
- Service → Resource
- Resource → Service
- Request → Service
- Cross-module dependency on internal implementation details

These directions violate architectural clarity and must not be introduced.

---

# Cross-Module Dependency Rules

Modules may interact only through explicit and stable boundaries.

A module may depend on:

- public contracts
- public services
- integration facades
- shared abstractions explicitly designed for reuse

A module must not depend on:

- private action classes of another module
- internal repositories of another module
- internal models used only for module-local workflows
- hidden implementation details

Cross-module dependencies must be deliberate and limited.

---

# Dependency Direction and Abstraction

Abstraction should be used to control dependencies only when there is a real architectural reason.

Good reasons include:

- multiple implementations
- stable integration boundaries
- clear module contracts
- infrastructure isolation when needed

Bad reasons include:

- speculative future flexibility
- “it might be useful later”
- wrapping everything by default
- adding interfaces for trivial classes

Dependency control must remain pragmatic.

---

# Laravel-Oriented Examples

## Example 1: Correct Dependency Direction

Controller depends on Request and Service, returns Resource. Service depends on Action classes. Action depends on Model. This structure keeps the flow traceable and consistent.

**Good — correct flow:**

```php
// Controller: entry point only
class CourseController extends Controller
{
    public function store(StoreCourseRequest $request, CourseService $service): CourseResource
    {
        $course = $service->createCourse($request->validated());
        return new CourseResource($course);
    }
}

// Service: orchestration
class CourseService
{
    public function __construct(
        private CreateCourseAction $createCourse,
    ) {}

    public function createCourse(array $data): Course
    {
        return DB::transaction(fn () => $this->createCourse->execute($data));
    }
}

// Action: single business behavior
class CreateCourseAction
{
    public function execute(array $data): Course
    {
        return Course::create($data);
    }
}
```

---

## Example 2: Incorrect — Model Calls Service

A Model must not call a Service internally. The persistence layer must not depend on orchestration.

**Bad — Model → Service:**

```php
// ❌ Model must not depend on Service
class Course extends Model
{
    public function publish(): void
    {
        $this->coursePublishService->publish($this);  // forbidden
    }
}
```

**Good — orchestration in Service, Model stays dumb:**

```php
// ✅ Service orchestrates; Model is just data + relations
class Course extends Model
{
    public function markAsPublished(): void
    {
        $this->update(['status' => 'published']);
    }
}

class CoursePublishService
{
    public function publish(Course $course): void
    {
        DB::transaction(function () use ($course) {
            $this->publishAction->execute($course);
        });
    }
}
```

---

## Example 3: Incorrect — Service Returns API Resource

The application layer must not be coupled to presentation (API Resources). The controller should build the response.

**Bad — Service → Resource:**

```php
// ❌ Service must not return Resource
class CourseService
{
    public function getCourse(int $id): CourseResource
    {
        $course = Course::findOrFail($id);
        return new CourseResource($course);  // forbidden
    }
}
```

**Good — Service returns domain/data; Controller returns Resource:**

```php
// ✅ Service returns Model; Controller formats response
class CourseService
{
    public function getCourse(int $id): Course
    {
        return Course::findOrFail($id);
    }
}

class CourseController extends Controller
{
    public function show(int $id, CourseService $service): CourseResource
    {
        $course = $service->getCourse($id);
        return new CourseResource($course);
    }
}
```

---

# Per-Layer Examples (Bad vs Good)

## Controller Layer

**Good — depends on Request, Service; returns Resource:**

```php
class LessonController extends Controller
{
    public function store(StoreLessonRequest $request, LessonService $service): LessonResource
    {
        $lesson = $service->createLesson($request->validated());
        return new LessonResource($lesson);
    }
}
```

**Bad — Controller depends on repository and low-level details:**

```php
// ❌ Controller should not drive business flow via repository
class LessonController extends Controller
{
    public function store(StoreLessonRequest $request, LessonRepository $repo): JsonResponse
    {
        $lesson = $repo->create($request->validated());
        return response()->json($lesson->toArray());  // mixing HTTP and formatting
    }
}
```

---

## Service Layer

**Good — depends on Actions (and optionally Models/Repositories); no HTTP:**

```php
class LessonService
{
    public function __construct(
        private CreateLessonAction $createLesson,
        private NotifyLessonCreatedAction $notifyCreated,
    ) {}

    public function createLesson(array $data): Lesson
    {
        return DB::transaction(function () use ($data) {
            $lesson = $this->createLesson->execute($data);
            $this->notifyCreated->execute($lesson);
            return $lesson;
        });
    }
}
```

**Bad — Service depends on Request or Resource:**

```php
// ❌ Service must not depend on Request or Resource
class LessonService
{
    public function createFromRequest(StoreLessonRequest $request): LessonResource
    {
        $lesson = Lesson::create($request->validated());
        return new LessonResource($lesson);
    }
}
```

---

## Action Layer

**Good — depends on Models, value objects, enums; no HTTP:**

```php
class CreateLessonAction
{
    public function execute(array $data): Lesson
    {
        return Lesson::create([
            'title' => $data['title'],
            'course_id' => $data['course_id'],
            'status' => LessonStatus::Draft,
        ]);
    }
}
```

**Bad — Action depends on Request or Controller:**

```php
// ❌ Action must not depend on Request or HTTP
class CreateLessonAction
{
    public function execute(StoreLessonRequest $request): Lesson
    {
        return Lesson::create($request->validated());
    }
}
```

---

## Model Layer

**Good — relations, casts, accessors; no orchestration:**

```php
class Lesson extends Model
{
    protected $casts = ['published_at' => 'datetime'];

    public function course(): BelongsTo
    {
        return $this->belongsTo(Course::class);
    }

    public function getDurationInMinutesAttribute(): int
    {
        return (int) ceil($this->duration_seconds / 60);
    }
}
```

**Bad — Model calls Service or coordinates workflow:**

```php
// ❌ Model must not depend on Service or orchestration
class Lesson extends Model
{
    public function publish(): void
    {
        app(LessonPublishService::class)->publish($this);
    }
}
```

---

## Resource / Response Layer

**Good — depends only on Model and formatting helpers:**

```php
class LessonResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'course' => new CourseResource($this->whenLoaded('course')),
        ];
    }
}
```

**Bad — Resource calls Service or performs mutations:**

```php
// ❌ Resource must not call Service or mutate domain
class LessonResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        $recommendations = app(LessonService::class)->getRecommendations($this->resource);
        return [
            'id' => $this->id,
            'recommendations' => $recommendations,
        ];
    }
}
```

---

## Request / Validation Layer

**Good — validation and authorization only; no business logic:**

```php
class StoreLessonRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'title' => ['required', 'string', 'max:255'],
            'course_id' => ['required', 'exists:courses,id'],
        ];
    }

    public function authorize(): bool
    {
        return $this->user()->can('create', Lesson::class);
    }
}
```

**Bad — Request calls Service or repository:**

```php
// ❌ Request must not depend on Service or repository
class StoreLessonRequest extends FormRequest
{
    public function rules(): array
    {
        $maxOrder = app(LessonService::class)->getNextOrderForCourse($this->course_id);
        return [
            'title' => ['required', 'string'],
            'order' => ['required', 'integer', 'max:' . $maxOrder],
        ];
    }
}
```

---

# Forbidden Directions — Quick Reference

| Forbidden direction      | Bad (conceptual) | Good approach |
|--------------------------|------------------|---------------|
| Model → Service          | `$this->service->do()` in Model | Service calls Action; Action uses Model |
| Model → Controller       | Model resolves controller | Controller uses Model via Service |
| Action → Controller      | Action uses `CourseController` | Action receives data; Controller calls Action |
| Action → Request         | Action type-hints `StoreCourseRequest` | Action accepts array/DTO |
| Service → Controller     | Service returns redirect/response | Service returns domain objects |
| Service → Resource       | Service returns `CourseResource` | Service returns `Course`; Controller wraps in Resource |
| Resource → Service       | Resource calls `LessonService` | Resource only uses `$this->resource` (model) |
| Request → Service        | Request uses Service in `rules()` or logic | Request only validates input |

---

# Cross-Module Examples

**Good — depend on public API / contract only:**

```php
// Module A uses Module B via a public contract
namespace Modules\Course\Features;

use Modules\Payment\Contracts\PaymentGatewayInterface;

class EnrollUserAction
{
    public function __construct(
        private PaymentGatewayInterface $payment,
    ) {}

    public function execute(Course $course, User $user): Enrollment
    {
        $this->payment->charge($user, $course->price);
        return Enrollment::create([...]);
    }
}
```

**Bad — depend on another module’s internals:**

```php
// ❌ Module Course must not use Module Payment's internal action
namespace Modules\Course\Features;

use Modules\Payment\Features\StripeChargeAction;  // internal, not a contract

class EnrollUserAction
{
    public function __construct(
        private StripeChargeAction $charge,
    ) {}
}
```

---

# Abstraction — When to Use

**Good — abstraction for real boundaries (e.g. multiple implementations):**

```php
// Contract for infrastructure that has more than one implementation
interface PaymentGatewayInterface
{
    public function charge(User $user, int $amountCents): PaymentResult;
}

// Service depends on interface; binding in container
class EnrollmentService
{
    public function __construct(
        private PaymentGatewayInterface $payment,
    ) {}
}
```

**Bad — interface for a single, trivial class:**

```php
// ❌ Unnecessary interface when there is only one implementation
interface CreateCourseActionInterface
{
    public function execute(array $data): Course;
}
// One implementation only — no need for interface until a second implementation exists
```

---

# Circular Dependency — Bad Example and Fix

**Bad — Service A ↔ Service B:**

```php
// ❌ Circular: OrderService → ShipmentService → OrderService
class OrderService
{
    public function __construct(private ShipmentService $shipment) {}

    public function placeOrder(Order $order): void
    {
        $this->shipment->createShipment($order);
    }
}

class ShipmentService
{
    public function __construct(private OrderService $order) {}

    public function createShipment(Order $order): void
    {
        $this->order->markAsShippable($order);  // back to OrderService
    }
}
```

**Good — break cycle: shared action or move responsibility up:**

```php
// ✅ OrderService orchestrates; single action for order state
class OrderService
{
    public function __construct(
        private CreateShipmentAction $createShipment,
        private MarkOrderShippableAction $markShippable,
    ) {}

    public function placeOrder(Order $order): void
    {
        DB::transaction(function () use ($order) {
            $this->markShippable->execute($order);
            $this->createShipment->execute($order);
        });
    }
}

class ShipmentService
{
    public function __construct(private CreateShipmentAction $createShipment) {}

    public function createShipment(Order $order): Shipment
    {
        return $this->createShipment->execute($order);
    }
}
// No dependency from ShipmentService back to OrderService
```

---

# Circular Dependency Prevention

Circular dependencies must not be introduced.

Typical examples of dangerous cycles include:

- Service A depends on Service B while Service B depends on Service A
- Module A depends on Module B internals while Module B depends on Module A internals
- Action classes indirectly depending on controllers through shared helpers

If two components need each other, the architecture should be redesigned.

Typical resolution strategies include:

- extracting a lower-level shared component
- moving orchestration responsibility upward
- defining a stable contract
- simplifying the design

---

# Signs of Dependency Direction Problems

The following signs suggest dependency direction issues:

- difficult-to-trace execution flow
- classes importing higher-level concerns
- services aware of presentation details
- models coordinating workflows
- modules tightly coupled to each other
- frequent cascading changes after small modifications

These are signals that dependency structure should be reviewed.

---

# Design Decision Checklist

Before introducing a new dependency, ask:

1. Which layer owns this responsibility?
2. Is this dependency pointing downward in the architecture?
3. Am I depending on a stable boundary or an internal detail?
4. Does this dependency increase coupling unnecessarily?
5. Would a simpler structure remove the need for this dependency?

If the dependency weakens architectural clarity, it should not be introduced.

---

# Relationship to Other Architecture Rules

This rule complements:

- architecture-principles-rule.md
- separation-of-concerns-rule.md
- anti-overengineering-rule.md
- modularity-boundary-rule.md

Together these rules define the structural discipline of the system.