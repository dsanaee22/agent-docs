# Separation of Concerns Rule

## Purpose

This document defines the architectural responsibility boundaries between the main components of the system.

Clear separation of concerns ensures that each part of the system has a well-defined role and prevents responsibilities from becoming mixed.

The goal is to maintain a system that is:

- understandable
- maintainable
- predictable
- easy to extend

Each architectural component must have a clear and limited responsibility.

---

# Core Principle

A single component should not be responsible for multiple architectural concerns.

Responsibilities must remain clearly separated across the system layers.

Mixing responsibilities leads to:

- hard-to-maintain code
- fragile implementations
- unclear system behavior
- increasing architectural complexity

**Example: Mixed concerns in one place**

A controller that validates input, applies business rules, runs queries, and formats the response is doing too much. The same logic in a model (e.g. "enroll user" workflow inside `Course`) blurs the line between data and behavior.

Bad: one class handling HTTP, validation, business rules, persistence, and response shape. Good: each of those lives in a dedicated layer (Request, Controller, Service/Action, Model, Resource).

---

# Responsibility Layers

The system follows a layered structure where each layer has a clearly defined responsibility.

Typical flow:

```
Controller → Service → Action → Model → Database
```

Each layer should only perform its designated role.

| Layer      | Role in one sentence |
|-----------|------------------------|
| Controller | Receives request, validates (via Request), calls service/action, returns Resource. |
| Service    | Orchestrates a use case by calling one or more actions. |
| Action     | Performs one domain operation (rule, calculation, or state change). |
| Model      | Represents entity, relationships, and simple attribute/query helpers. |
| Database   | Persistence; accessed via Eloquent (Model). |

---

# Controller Responsibilities

Controllers act as the entry point for HTTP requests.

Controllers should remain thin and focus only on request orchestration.

Controllers are responsible for:

- receiving HTTP requests
- invoking validation through Request classes
- calling the appropriate service
- returning API resources or responses

Controllers must NOT contain:

- business rules
- database queries
- complex domain logic
- state mutations

Controllers should primarily delegate responsibility to the service layer.

**Example: Thin controller vs fat controller**

Bad (controller doing validation, rules, queries, and response building):

```php
class EnrollUserController extends Controller
{
    public function __invoke(Request $request)
    {
        $course = Course::findOrFail($request->course_id);
        $user = $request->user();

        if ($user->enrollments()->where('course_id', $course->id)->exists()) {
            throw new Exception('Already enrolled');
        }
        if ($course->capacity && $course->enrollments()->count() >= $course->capacity) {
            throw new Exception('Course full');
        }

        $enrollment = Enrollment::create([
            'user_id' => $user->id,
            'course_id' => $course->id,
            'enrolled_at' => now(),
        ]);

        return response()->json([
            'id' => $enrollment->id,
            'course' => $course->name,
            'enrolled_at' => $enrollment->enrolled_at->toIso8601String(),
        ]);
    }
}
```

Good (controller only orchestrates: validate → service → resource):

```php
class EnrollUserController extends Controller
{
    public function __invoke(EnrollUserRequest $request, EnrollUserService $service)
    {
        $enrollment = $service->handle($request->user(), $request->validatedCourse());
        return new EnrollmentResource($enrollment);
    }
}
```

---

# Service Layer Responsibilities

Services orchestrate application use cases.

A service coordinates multiple actions and represents a business workflow.

Typical responsibilities include:

- coordinating domain operations
- managing transactional flows
- calling action classes
- handling high-level orchestration logic

Services should not contain low-level business rule implementations when those rules can be isolated.

Services should remain readable and focused on use-case orchestration.

**Example: Service as orchestrator vs service with embedded rules**

Bad (service contains business rules and persistence details):

```php
class EnrollUserService
{
    public function handle(User $user, Course $course): Enrollment
    {
        if ($user->enrollments()->where('course_id', $course->id)->exists()) {
            throw new DomainException('User already enrolled');
        }
        if ($course->capacity && $course->enrollments()->count() >= $course->capacity) {
            throw new DomainException('Course is full');
        }

        return Enrollment::create([
            'user_id' => $user->id,
            'course_id' => $course->id,
            'enrolled_at' => now(),
        ]);
    }
}
```

Good (service orchestrates actions; rules live in actions):

```php
class EnrollUserService
{
    public function __construct(
        private EnsureUserCanEnrollAction $ensureCanEnroll,
        private CreateEnrollmentAction $createEnrollment,
        private SendEnrollmentNotificationAction $sendNotification,
    ) {}

    public function handle(User $user, Course $course): Enrollment
    {
        $this->ensureCanEnroll->handle($user, $course);
        $enrollment = $this->createEnrollment->handle($user, $course);
        $this->sendNotification->handle($enrollment);
        return $enrollment;
    }
}
```

---

# Action Class Responsibilities

Action classes represent small, focused units of business logic.

Each action should perform a single domain operation.

Examples of action responsibilities include:

- applying business rules
- mutating domain state
- calculating domain values
- performing domain validations

Actions should remain small and focused.

Actions should be reusable across services where appropriate.

**Example: Single-responsibility action vs action doing multiple things**

Bad (one action does eligibility check, creation, and notification):

```php
class EnrollUserAction
{
    public function handle(User $user, Course $course): Enrollment
    {
        if ($user->enrollments()->where('course_id', $course->id)->exists()) {
            throw new DomainException('Already enrolled');
        }
        if ($course->capacity && $course->enrollments()->count() >= $course->capacity) {
            throw new DomainException('Course full');
        }
        $enrollment = Enrollment::create([...]);
        Mail::to($user)->send(new EnrollmentConfirmation($enrollment));
        return $enrollment;
    }
}
```

Good (separate actions; each does one thing):

```php
class EnsureUserCanEnrollAction
{
    public function handle(User $user, Course $course): void
    {
        if ($user->enrollments()->where('course_id', $course->id)->exists()) {
            throw new DomainException('User already enrolled.');
        }
        if ($course->capacity && $course->enrollments()->count() >= $course->capacity) {
            throw new DomainException('Course is full.');
        }
    }
}

class CreateEnrollmentAction
{
    public function handle(User $user, Course $course): Enrollment
    {
        return Enrollment::create([
            'user_id' => $user->id,
            'course_id' => $course->id,
            'enrolled_at' => now(),
        ]);
    }
}
```

---

# Model Responsibilities

Models represent persistent domain entities.

Models are responsible for:

- representing database records
- defining relationships
- defining simple domain helpers
- encapsulating simple attribute logic

Models should avoid complex domain workflows.

Heavy business logic should live in actions or services.

**Example: Model as entity vs model with workflow logic**

Bad (model contains enrollment workflow and side effects):

```php
class Course extends Model
{
    public function enroll(User $user): Enrollment
    {
        if ($this->enrollments()->where('user_id', $user->id)->exists()) {
            throw new DomainException('Already enrolled');
        }
        if ($this->capacity && $this->enrollments()->count() >= $this->capacity) {
            throw new DomainException('Course full');
        }
        $enrollment = $this->enrollments()->create(['user_id' => $user->id, 'enrolled_at' => now()]);
        event(new UserEnrolled($user, $this));
        return $enrollment;
    }
}
```

Good (model defines structure and relationships; enrollment is an action/service):

```php
class Course extends Model
{
    public function enrollments(): BelongsToMany
    {
        return $this->belongsToMany(User::class, 'enrollments')
            ->withPivot('enrolled_at')
            ->withTimestamps();
    }

    public function isFull(): bool
    {
        return $this->capacity && $this->enrollments()->count() >= $this->capacity;
    }
}

// Enrollment workflow: EnsureUserCanEnrollAction + CreateEnrollmentAction + optional event dispatch in service
```

---

# Request Validation Responsibilities

Request classes are responsible for validating incoming HTTP input.

Responsibilities include:

- defining validation rules
- normalizing request input
- providing validated data

Validation classes should not implement business rules.

Business rules should be placed in domain actions.

**Example: Request for input only vs request with domain rules**

Bad (request runs business logic: "can this user enroll in this course?"):

```php
class EnrollUserRequest extends FormRequest
{
    public function rules(): array
    {
        return ['course_id' => ['required', 'exists:courses,id']];
    }

    public function withValidator($validator)
    {
        $validator->after(function () {
            $course = Course::find($this->course_id);
            if ($this->user()->enrollments()->where('course_id', $course->id)->exists()) {
                throw new ValidationException('You are already enrolled.');
            }
        });
    }
}
```

Good (request validates shape and presence; eligibility is a domain action):

```php
class EnrollUserRequest extends FormRequest
{
    public function rules(): array
    {
        return ['course_id' => ['required', 'exists:courses,id']];
    }

    public function validatedCourse(): Course
    {
        return Course::findOrFail($this->validated('course_id'));
    }
}
```

Eligibility ("can this user enroll?") is enforced in `EnsureUserCanEnrollAction`, not in the request.

---

# DTO Responsibilities

Data Transfer Objects are used to move structured data across layers.

DTOs help isolate the application logic from framework-specific request structures.

DTO responsibilities include:

- carrying structured input data
- standardizing service inputs
- reducing direct dependency on request objects

DTOs should not contain business logic.

**Example: DTO as data only vs DTO with behavior**

Bad (DTO applies business rules or performs lookups):

```php
class CreateLessonDto
{
    public function __construct(
        public string $title,
        public int $unitId,
        public int $order,
    ) {}

    public function resolveUnit(): Unit
    {
        $unit = Unit::findOrFail($this->unitId);
        if ($unit->lessons()->count() >= 50) {
            throw new DomainException('Unit has too many lessons');
        }
        return $unit;
    }
}
```

Good (DTO holds data; rules and resolution live in actions or services):

```php
class CreateLessonDto
{
    public function __construct(
        public string $title,
        public int $unitId,
        public int $order,
    ) {}

    public static function fromRequest(CreateLessonRequest $request): self
    {
        return new self(
            title: $request->validated('title'),
            unitId: $request->validated('unit_id'),
            order: $request->validated('order'),
        );
    }
}
```

---

# Resource Responsibilities

API Resources define how domain models are transformed into API responses.

Responsibilities include:

- formatting response structures
- exposing safe API fields
- controlling response representation

Resources should not contain domain logic.

**Example: Resource for output only vs resource with logic or side effects**

Bad (resource runs queries or applies domain rules):

```php
class CourseResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'is_enrolled' => $this->when(
                $request->user(),
                fn () => $this->enrollments()->where('user_id', $request->user()->id)->exists()
            ),
            'progress' => $this->when(
                $request->user(),
                fn () => $this->computeProgressFor($request->user())
            ),
        ];
    }
}
```

Good (resource only shapes already-loaded or passed data; enrollment and progress are resolved in controller/service):

```php
class CourseResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'slug' => $this->slug,
            'is_enrolled' => $this->when(isset($this->is_enrolled), $this->is_enrolled),
            'progress' => $this->when(isset($this->progress), $this->progress),
        ];
    }
}
```

Controller or service loads enrollment/progress and attaches them to the model (or a DTO) before passing to the resource.

---

# Event and Job Responsibilities

Events represent system state changes.

Jobs handle asynchronous work.

Events should be used for:

- broadcasting domain events
- triggering side effects

Jobs should be used for:

- background processing
- heavy asynchronous tasks

Events and jobs should not contain core business logic.

**Example: Event/listener and job boundaries**

Bad (listener contains core business rule: "whether user can enroll" and performs the enrollment):

```php
class SendEnrollmentNotificationListener
{
    public function handle(UserEnrolled $event): void
    {
        $user = $event->user;
        $course = $event->course;
        // Core rule and persistence in a listener
        if ($user->enrollments()->where('course_id', $course->id)->doesntExist()) {
            Enrollment::create([...]);
        }
        Mail::to($user)->send(new EnrollmentMail($course));
    }
}
```

Good (listener only performs a side effect; enrollment itself happened in an action):

```php
class SendEnrollmentNotificationListener
{
    public function handle(UserEnrolled $event): void
    {
        Mail::to($event->user)->send(new EnrollmentConfirmationMail($event->enrollment));
    }
}
```

**Example: Job for async work, not for core rules**

Bad (job decides eligibility and creates enrollment):

```php
class ProcessEnrollmentJob
{
    public function handle(): void
    {
        if ($this->user->enrollments()->where('course_id', $this->course->id)->exists()) {
            return;
        }
        Enrollment::create([...]);
    }
}
```

Good (job does deferred work; enrollment was already created in a synchronous action):

```php
class SendEnrollmentWelcomeEmailJob
{
    public function handle(): void
    {
        Mail::to($this->enrollment->user)->send(new WelcomeToCourseMail($this->enrollment));
    }
}
```

---

# Typical Request Flow

The following illustrates the expected execution flow in the system:

```
HTTP Request
  → Controller (receives, delegates)
  → Request Validation (Form Request)
  → DTO Creation (optional; from request)
  → Service Layer (orchestrates)
  → Action Classes (domain operations)
  → Model Interaction (persistence / queries)
  → Resource Transformation (response shape)
  → HTTP Response
```

Each stage performs a clearly defined responsibility.

**Example: Trace for "Enroll user in course"**

1. **Controller** — `EnrollUserController` receives request, uses `EnrollUserRequest` for validation, gets `Course` from request, calls `EnrollUserService::handle($user, $course)`.
2. **Request** — Validates `course_id` (required, exists); provides `validatedCourse()`.
3. **Service** — Calls `EnsureUserCanEnrollAction`, then `CreateEnrollmentAction`, then `SendEnrollmentNotificationAction` (or dispatches event).
4. **Actions** — One checks eligibility (no DB write), one creates `Enrollment`, one sends mail or dispatches event.
5. **Model** — `Enrollment::create([...])`; `Course` and `User` used for reads/relationships.
6. **Resource** — `EnrollmentResource::make($enrollment)` formats the JSON response.
7. **Response** — Controller returns `new EnrollmentResource($enrollment)`.

---

# Responsibility Violations

The following are examples of responsibility violations. Each should be avoided.

**Controller performing database operations**

```php
// Bad
class CourseController
{
    public function index()
    {
        return Course::where('is_published', true)->orderBy('title')->get();
    }
}
// Good: controller calls a service or action that encapsulates the query; or a dedicated read action.
```

**Service containing large blocks of business logic**

```php
// Bad: 50 lines of if/else and calculations inside the service
class CalculateProgressService
{
    public function handle(User $user, Course $course): float
    {
        $lessons = $course->lessons;
        $completed = 0;
        foreach ($lessons as $lesson) {
            if ($lesson->completions()->where('user_id', $user->id)->exists()) {
                $completed++;
            }
        }
        // ... more logic
    }
}
// Good: service calls CalculateCourseProgressAction; the action holds the rule and calculation.
```

**Model implementing complex workflows**

```php
// Bad: Course::enroll($user) with eligibility checks, creation, events, mail
// Good: Model has relationships and simple helpers; enrollment is done by EnsureUserCanEnrollAction + CreateEnrollmentAction.
```

**Validation class implementing domain rules**

```php
// Bad: EnrollUserRequest::withValidator() checking "user not already enrolled" and "course not full"
// Good: Request validates input only; EnsureUserCanEnrollAction enforces "can enroll" rules.
```

**Resource performing state mutations or heavy logic**

```php
// Bad: CourseResource loading enrollment status and progress via extra queries in toArray()
// Good: Resource only formats data already provided; controller/service attach enrollment/progress before passing to resource.
```

These violations must be avoided.

---

# Architectural Smells

Signs that separation of concerns is being violated include:

- **Controllers growing beyond simple orchestration** — e.g. controller with 80+ lines, multiple queries, conditionals for business rules, and manual JSON building instead of a resource.
- **Services exceeding reasonable complexity** — e.g. service with many private methods implementing rules that could be separate actions (eligibility, calculation, notification).
- **Business rules appearing in multiple layers** — e.g. "user can enroll" checked in Request, Service, and Model; one source of truth (e.g. `EnsureUserCanEnrollAction`) should own it.
- **Database queries scattered across unrelated classes** — e.g. `CourseResource` running queries for enrollment, `EnrollUserRequest` loading course and checking capacity, controller building list with custom query.
- **Duplicated domain logic** — e.g. "course is full" expressed in Request, Service, and a policy; should live in one place (action or policy) and be reused.

These smells indicate the need for architectural refactoring.

---

# Design Decision Checklist

Before implementing new logic, ask:

1. **Which architectural layer owns this responsibility?** — Input shape → Request. "Can user do X?" → Action (or Policy). Coordinating several steps → Service. Single domain operation → Action. Response shape → Resource.
2. **Does the logic belong to orchestration or domain behavior?** — "Call A, then B, then C" is orchestration (service). "User can enroll if not enrolled and course not full" is domain behavior (action).
3. **Is this logic reusable across use cases?** — If yes, extract to an action (or service) and call it from multiple entry points (controllers, jobs, commands).
4. **Would moving this logic improve clarity?** — If the current class is doing HTTP + validation + rules + persistence + response, split by layer.

**Example: "Where does 'recalculate user progress' go?"**

- **Controller:** Only receives request (e.g. POST `/users/1/recalculate-progress`), validates user/IDs, calls service, returns resource.
- **Service:** Orchestrates "recalculate progress" (e.g. load user/course, call `RecalculateCourseProgressAction`, optionally dispatch event).
- **Action:** Contains the rule and calculation: which lessons/completions count, how progress is computed, and the update of progress records.
- **Model:** No workflow; only relationships and simple helpers (e.g. `Lesson::completions()`).

These questions help place logic in the correct layer.

---

# Relationship to Other Architecture Rules

This rule complements:

- architecture-principles-rule.md
- anti-overengineering-rule.md
- dependency-direction-rule.md
- design-pattern-usage-rule.md

Together these rules maintain architectural discipline across the system.