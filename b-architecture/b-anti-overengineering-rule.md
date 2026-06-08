# Anti Overengineering Rule

## Purpose

This document defines the architectural guidelines that prevent unnecessary complexity in the system.

Overengineering occurs when abstractions, layers, patterns, or structures are introduced without solving a real problem.

The goal of this rule is to keep the system:

- simple
- understandable
- maintainable
- pragmatic

Complexity should only exist when it is required by real system needs.

---

# Scope

This rule applies to:

- class design
- service structure
- repository usage
- abstraction decisions
- design pattern usage
- module design
- dependency structure

All new implementations must be evaluated against this rule.

---

# What Overengineering Means

Overengineering is the introduction of unnecessary complexity into the system.

This can appear as:

- **Excessive abstractions** — e.g. an `UserRepositoryInterface` with a single `EloquentUserRepository` when you never swap storage.
- **Speculative flexibility** — e.g. a "notification strategy" layer when you only send email today and have no concrete plan for SMS/push.
- **Unnecessary layers** — e.g. a "CourseManager" that only forwards to "CourseService" which forwards to actions, with no real logic in between.
- **Premature generalization** — e.g. a generic "ContentPublishable" trait and pipeline when only courses are published and the flow is simple.
- **Complex patterns solving simple problems** — e.g. a full event-driven workflow for "mark lesson as complete" when a single action class would suffice.

The system must favor **pragmatic design over theoretical perfection**.

---

# Common Sources of Overengineering

## Unnecessary Abstractions

Creating abstractions when there is no real variation in behavior.

Typical symptoms include:

- interfaces with only one implementation
- abstract classes that provide no flexibility
- wrappers around framework features with no added value

**Example: Interface with a single implementation**

You only ever fetch courses from the database. Adding an interface adds no benefit.

Bad:

```php
interface CourseRepositoryInterface
{
    public function find(int $id): ?Course;
    public function list(): Collection;
}

class EloquentCourseRepository implements CourseRepositoryInterface
{
    public function find(int $id): ?Course
    {
        return Course::find($id);
    }

    public function list(): Collection
    {
        return Course::all();
    }
}
```

Good (use Eloquent directly where it’s needed, or a simple service if you have real logic):

```php
// In a service or controller, when there’s no need to swap implementations:
$course = Course::find($id);
// or
$courses = Course::query()->where('is_published', true)->get();
```

**Example: Wrapper around framework feature with no added value**

Bad:

```php
class EloquentQueryWrapper
{
    public function __construct(private Builder $query) {}

    public function where(string $column, $value): self
    {
        $this->query->where($column, $value);
        return $this;
    }

    public function get(): Collection
    {
        return $this->query->get();
    }
}
```

Good: use Laravel’s `Builder` (and Eloquent) directly; add a layer only when you encapsulate real behavior (e.g. a named scope or a small action class).

---

## Speculative Future Flexibility

Designing systems for hypothetical future requirements.

Examples include:

- plugin systems without real plugins
- strategy patterns without multiple strategies
- configuration layers for features that do not vary

Systems should evolve when new requirements appear, not before.

**Example: Strategy pattern with only one strategy**

You currently only compute lesson progress as "completed steps / total steps". Building a strategy layer "in case we add other algorithms" is speculative.

Bad:

```php
interface ProgressCalculatorStrategy
{
    public function calculate(Lesson $lesson, User $user): float;
}

class LinearProgressCalculator implements ProgressCalculatorStrategy
{
    public function calculate(Lesson $lesson, User $user): float
    {
        $completed = $lesson->completions()->where('user_id', $user->id)->count();
        return $lesson->steps_count > 0 ? $completed / $lesson->steps_count : 0;
    }
}

// Injected everywhere even though there is only one implementation
class LessonProgressService
{
    public function __construct(private ProgressCalculatorStrategy $calculator) {}
}
```

Good: introduce a strategy only when you have a second, real algorithm (e.g. weighted steps, time-based).

```php
class CalculateLessonProgressAction
{
    public function handle(Lesson $lesson, User $user): float
    {
        $completed = $lesson->completions()->where('user_id', $user->id)->count();
        return $lesson->steps_count > 0 ? $completed / $lesson->steps_count : 0;
    }
}
```

**Example: Plugin system with no real plugins**

Bad: a "hook" or "plugin" registry for "publishing content" when only courses are published and there’s one flow.

```php
class ContentPublishPipeline
{
    /** @var array<string, callable[]> */
    private array $hooks = [];

    public function register(string $event, callable $handler): void
    {
        $this->hooks[$event][] = $handler;
    }

    public function run(string $event, $payload): void
    {
        foreach ($this->hooks[$event] ?? [] as $handler) {
            $handler($payload);
        }
    }
}
```

Good: a single, explicit action (or service) that does what’s needed today; add extension points when you actually have a second plugin or integration.

---

## Layer Explosion

Introducing too many architectural layers.

Examples may include:

- controller → service → manager → handler → executor → repository

When layers do not introduce real responsibility boundaries, they increase complexity.

A clear structure should always be preferred over deep call stacks.

**Example: Too many layers for "list published courses"**

Bad: each layer only forwards to the next with no distinct responsibility.

```php
// Controller
class CourseController
{
    public function index(CourseIndexManager $manager)
    {
        return $manager->handle();
    }
}

// Manager
class CourseIndexManager
{
    public function __construct(private CourseListHandler $handler) {}
    public function handle() { return $this->handler->handle(); }
}

// Handler
class CourseListHandler
{
    public function __construct(private CourseListExecutor $executor) {}
    public function handle() { return $this->executor->execute(); }
}

// Executor
class CourseListExecutor
{
    public function __construct(private CourseRepository $repo) {}
    public function execute() { return $this->repo->getPublished(); }
}
```

Good: one or two layers with clear roles (e.g. controller + optional service if you need orchestration or reuse).

```php
class CourseController
{
    public function index()
    {
        $courses = Course::query()->where('is_published', true)->get();
        return CourseResource::collection($courses);
    }
}
// Or, if you need reuse: Controller → Service that runs a single query or action.
```

---

## Pattern Driven Development

Using design patterns because they are fashionable rather than necessary.

Examples include:

- strategy pattern for a single algorithm
- factory patterns for simple object creation
- repository pattern for trivial Eloquent queries

Design patterns should solve problems, not create structure for its own sake.

**Example: Factory for simple object creation**

Bad: a factory that only wraps `new` and one or two parameters.

```php
class LessonCompletionFactory
{
    public function create(Lesson $lesson, User $user): LessonCompletion
    {
        return new LessonCompletion([
            'lesson_id' => $lesson->id,
            'user_id' => $user->id,
            'completed_at' => now(),
        ]);
    }
}
```

Good: create the model where it’s used, or in a single action if there’s real logic (validations, side effects).

```php
LessonCompletion::create([
    'lesson_id' => $lesson->id,
    'user_id' => $user->id,
    'completed_at' => now(),
]);
```

**Example: Repository for trivial Eloquent queries**

Bad: a repository that only forwards to Eloquent with no added behavior.

```php
class UnitRepository
{
    public function getByCourse(int $courseId): Collection
    {
        return Unit::where('course_id', $courseId)->orderBy('order')->get();
    }
}
```

Good: call Eloquent at the point of use (controller, service, or action).

```php
$units = Unit::query()->where('course_id', $courseId)->orderBy('order')->get();
```

---

## Framework Reimplementation

Recreating functionality already provided by the framework.

Examples include:

- custom query layers replacing Eloquent
- custom validation frameworks
- unnecessary data mappers

Framework features should be used unless there is a clear limitation.

**Example: Custom query layer instead of Eloquent**

Bad: reimplementing basic CRUD and filtering that Eloquent already provides.

```php
class CustomCourseQueryBuilder
{
    private array $wheres = [];
    public function wherePublished(): self { ... }
    public function whereCategory(int $id): self { ... }
    public function execute(): array
    {
        $query = DB::table('courses');
        foreach ($this->wheres as $w) { ... }
        return $query->get()->toArray();
    }
}
```

Good: use Eloquent (and scopes, resource classes) directly.

```php
Course::query()
    ->where('is_published', true)
    ->when($categoryId, fn ($q) => $q->where('category_id', $categoryId))
    ->get();
```

**Example: Unnecessary data mapper between Eloquent and DTOs**

Bad: mapping every model to a DTO for internal use when the model is already the source of truth in the same layer.

```php
class CourseMapper
{
    public function toDto(Course $course): CourseDto
    {
        return new CourseDto(
            id: $course->id,
            title: $course->title,
            slug: $course->slug,
            // ... 20 more fields
        );
    }
}
// Used only to pass from service to action in the same app, no API boundary
```

Good: pass the Eloquent model inside the app; use DTOs or resources at the boundary (e.g. API request/response) when they add value (validation, shaping response).

---

# Signs That a System Is Becoming Overengineered

The following signals indicate potential architectural problems:

- **Simple features require many files** — e.g. "mark lesson as complete" needs a controller, service, handler, repository, and three DTOs for a single DB update.
- **Tracing a request flow requires jumping across many classes** — e.g. to understand "list courses" you must open Controller → Manager → Handler → Repository, with no logic in between.
- **Abstractions exist without clear responsibility** — e.g. `CourseService` and `CourseOperationsService` where it’s unclear which one to use for a given operation.
- **Developers struggle to understand the system** — e.g. new contributors ask "where do I add this?" because there are several plausible but overlapping layers.
- **Small changes require modifications in multiple layers** — e.g. adding a filter to "list courses" forces changes in controller, service, repository, and a request DTO.

When these signs appear, simplification should be considered.

---

# Practical Laravel Examples

## Example: Unnecessary Repository

**Bad:** A repository that only wraps a single Eloquent query and is used in one place.

```php
interface LessonRepositoryInterface
{
    public function getByUnit(Unit $unit): Collection;
}

class EloquentLessonRepository implements LessonRepositoryInterface
{
    public function getByUnit(Unit $unit): Collection
    {
        return Lesson::where('unit_id', $unit->id)->orderBy('order')->get();
    }
}

// Usage: controller or service depends on LessonRepositoryInterface
$lessons = $this->lessonRepository->getByUnit($unit);
```

**Good:** Use Eloquent at the call site, or a small action if the logic is reused.

```php
$lessons = Lesson::query()
    ->where('unit_id', $unit->id)
    ->orderBy('order')
    ->get();
```

Introduce a repository only when you have real reasons to abstract data access (e.g. multiple implementations, complex query reuse, testing with fakes).

---

## Example: Unnecessary Service Layer

**Bad:** A "service" that only forwards to one action or one query, with no orchestration or rules.

```php
class LessonCompletionService
{
    public function __construct(private MarkLessonCompleteAction $action) {}

    public function complete(Lesson $lesson, User $user): void
    {
        $this->action->handle($lesson, $user);
    }
}

// Controller
$this->lessonCompletionService->complete($lesson, $user);
```

**Good:** Call the action (or model) directly from the controller when there’s no orchestration.

```php
// Controller
$this->markLessonCompleteAction->handle($lesson, $user);
// or, if the use case is trivial:
$lesson->completions()->firstOrCreate(['user_id' => $user->id], ['completed_at' => now()]);
```

Use a service when you coordinate multiple actions, apply cross-cutting rules, or need a single entry point reused from several controllers.

---

## Example: Premature Strategy Pattern

**Bad:** A strategy (or "handler") for computing something when you have only one algorithm.

```php
interface ScoreCalculatorInterface
{
    public function calculate(QuizAttempt $attempt): int;
}

class DefaultScoreCalculator implements ScoreCalculatorInterface
{
    public function calculate(QuizAttempt $attempt): int
    {
        return $attempt->answers->sum('points');
    }
}

// Bound in container as the only implementation, used everywhere
class QuizScoringService
{
    public function __construct(private ScoreCalculatorInterface $calculator) {}
}
```

**Good:** A single action (or method) that does the calculation; introduce a strategy when you have a second, real algorithm.

```php
class CalculateQuizScoreAction
{
    public function handle(QuizAttempt $attempt): int
    {
        return $attempt->answers->sum('points');
    }
}
```

---

# Decision Checklist

Before introducing new structure, ask the following questions:

1. Does this abstraction solve a real problem?
2. Does it improve clarity?
3. Does it reduce meaningful duplication?
4. Does the system become easier to maintain?
5. Would a simpler solution work just as well?

If the answer to most questions is no, the structure should not be introduced.

---

# Recommended Default Structure

For most features, the preferred structure is:

```
Controller → Service (when needed) → Action → Model
```

- **Controller:** HTTP input/output, validation (Form Request), calls one service or one action.
- **Service:** Only when you orchestrate multiple actions or need a single entry point for several controllers.
- **Action:** One clear responsibility (e.g. "mark lesson complete", "recalculate progress"); can be used by controllers or services.
- **Model:** Eloquent model; avoid hiding simple queries behind repositories.

**Example: When a service is justified**

```php
// Controller: thin
class EnrollUserController
{
    public function __invoke(EnrollRequest $request, EnrollUserService $service)
    {
        $enrollment = $service->handle($request->user(), $request->course());
        return new EnrollmentResource($enrollment);
    }
}

// Service: orchestrates multiple actions (check eligibility, create enrollment, send notification)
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

**Example: When a service is not justified**

For "get course by ID" or "list lessons for unit", a controller calling an action or Eloquent directly is enough; no need for a dedicated service class.

---

# Simplification Strategy

When overengineering is detected, the system should be simplified by:

- **Removing unnecessary layers** — e.g. delete a "Manager" or "Handler" that only forwards to the next class; call the action or repository from the controller or a single service.
- **Collapsing meaningless abstractions** — e.g. remove `CourseRepositoryInterface` and use `Course` model (or a single service) where the repository was used; keep one implementation and delete the interface.
- **Replacing speculative patterns with direct implementations** — e.g. replace a "notification strategy" with a single `SendCourseEnrollmentNotification` action; introduce strategies only when a second channel (e.g. SMS) is actually added.
- **Consolidating responsibilities** — e.g. merge two thin services ("CourseQueryService" and "CourseWriteService") into one "CourseService" if they share the same domain and no real boundary exists.

**Example: Before and after**

Before: Controller → CourseListManager → CourseListHandler → CourseRepository → Model.

After: Controller → `Course::query()->where(...)->get()` (or Controller → one action if the query is reused). Same behavior, fewer files and less indirection.

Refactoring toward simplicity should always be encouraged.

---

# Relationship to Other Architecture Rules

This document works together with:

- architecture-principles-rule.md
- separation-of-concerns-rule.md
- design-pattern-usage-rule.md
- dependency-direction-rule.md

These rules together maintain architectural clarity.