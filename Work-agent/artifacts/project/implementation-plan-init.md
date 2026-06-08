---
artifact_version: "1.0"
artifact_type: "implementation-plan"
feature_id: "course-filtering"
pipeline_state: "SUCCESS"
upstream_artifact: "docs/Work-agent/artifacts/course-prd-normalized.md"
generated_at: "2026-04-12T12:00:00Z"
rules_registry_version: "1"
gaps:
  - "Product: confirm single-select vs multi-select courses (BR-03) before locking validation and DB uniqueness."
  - "Product: define multi-course chapter list semantics—union across courses, primary course only, or separate endpoints (BR-04)."
  - "Schema: choose migration path—add `has_levels` + optional `levels` + `chapters.level_id` vs map filtering to existing `courses.level` enum and one-course-per-track MVP."
  - "Living codebase: `docs/c-rules/02-module-structure-rules.md` describes `Gateway/`; Auth uses `HTTP/`; Learn has no learner Gateway/HTTP yet—new HTTP entry layer should mirror Auth (`Modules/Learn/HTTP/`) unless team standardizes on Gateway."
---

# Implementation Plan: Course Filtering

## 1. Summary

- **What is this change?** Backend support for **learner course filtering**: list **published** courses for a filter UI, persist **per-user course selections** and optional **per-course level** choices, and return **filtered chapters** (and later lessons) consistent with those preferences.
- **Why is it needed?** The normalized PRD defines the core personalization loop for the learning path (modal → preferences → scoped content). Without persisted preferences and filtered reads, the client cannot implement the journey safely or consistently across devices.
- **Which type is it?** **Feature** (new learner-facing APIs, new persistence, likely schema evolution).

## 2. Scope

### Affected parts of the system

- **Learn module (`Modules/Learn`)**: course/chapter read paths, filtering rules, migrations for new columns/tables, services/actions, optional new HTTP layer.
- **User module (`Modules/User`)**: `User` model relationships to preference rows (foreign keys); authorization that preferences are scoped to `auth()->id()`.
- **API surface**: new authenticated routes (Sanctum or existing API auth stack) under a versioned prefix if the project adopts `/v1/...` per `06-api-lifecycle-rules.md`.
- **Admin / Filament**: optional later—`has_levels`, level descriptions, or level entities may need admin fields (out of scope for minimal slice unless required by schema).

### Modules included

| Module | Role |
| --- | --- |
| `Learn` | Catalog read, chapter query, domain rules for published courses, migrations for course/chapter/level alignment |
| `User` | User-owned preference records (or Learn-owned tables with `user_id` FK to `users`) |
| `Auth` (existing) | Middleware + token/session for “authenticated learner” |

### Explicitly out of scope (unless PRD extended)

- Offline download pipelines, push notifications, full analytics dashboards.
- Replacing **Admin/Learn** internal route wiring (`LearnRouteServiceProvider` currently maps `Modules/Admin/Learn/...`); learner APIs should **not** piggyback on admin Feature routes without a deliberate security review—prefer a **dedicated learner route group** with `auth:sanctum` (or project equivalent).

## 3. Proposed Solution

### Pattern

- **REST-style resources** with **thin controllers**, **FormRequests** for input validation, **services as orchestrators**, **actions** for non-trivial write paths (per `06-api-lifecycle-rules.md`).
- **Core-first**: course listing, chapter filtering, and user preference persistence are **domain workflows** for Learn—they belong in **`Modules/Learn/Core`** (models, migrations, services, actions, repositories). **Not** a plugin unless the product explicitly treats filtering as swappable behavior (`f-core-plugin-classification-rule.md`—here it is core journey).
- **HTTP entry**: add **`Modules/Learn/HTTP/`** (mirror `Modules/Auth/HTTP/`) with `Routes/api.php`, controllers, requests, API resources—**delta**: canonical doc shows `Gateway/`; this repo’s Auth pattern uses `HTTP/`—follow **living codebase** for consistency; document in §7.

### Why this approach

- Matches existing **CourseService** / **CourseRepository** usage and keeps DB changes co-located under Learn.
- Avoids leaking preference SQL into controllers; keeps **testable** units (actions + repositories).
- Respects **module boundary**: other modules consume Learn through public services or HTTP only, not direct model reach-around from unrelated modules (`e-modularity-boundary-rule.md`).

### High-level step-by-step architecture direction

| Step | Action | Reason |
| --- | --- | --- |
| 1 | **Freeze product decisions**: single vs multi course; chapter list semantics for multiple courses; whether `levels` are a new table or reuse `LanguageLevel` / `Course.level` | Prevents rework on migrations and APIs (normalized PRD gaps). |
| 2 | **Design schema minimally**: add `user_course_preferences` and `user_level_preferences` (or one normalized `learner_course_settings` table with `course_id`, `level_id` nullable); add `courses.has_levels` boolean; add `levels` + `chapters.level_id` **or** document MVP that filters by `courses.id` + existing `courses.level` | Closes gap vs current schema (course has single `level` enum; chapter has no `level_id`). |
| 3 | **Implement Core**: Eloquent models, factories, migrations, repositories for preferences; extend **CourseService** (or add `LearnerCourseCatalogService`, `LearnerChapterQuery`) for published list + filtered chapters | Keeps orchestration out of controllers. |
| 4 | **Implement Actions**: e.g. `SyncUserCoursePreferencesAction`, `SetUserCourseLevelPreferenceAction` encapsulating validation + transaction boundaries | Aligns with `12-action-layer-rules.md` for multi-step writes. |
| 5 | **Implement HTTP**: routes registered from `LearnServiceProvider` or new `LearnHttpRouteServiceProvider`; controllers delegate to services; API Resources as response contract | `06-api-lifecycle-rules.md` standard flow. |
| 6 | **Policies**: ensure users can only `view/update` own preference rows | `08-authorization-rules.md` + BR-06. |
| 7 | **Tests**: feature tests per normalized §12; unit tests for query objects | `15-testing-rules.md`. |

## 4. Module / Boundary Map

| Module | Responsibility | Depends On |
| --- | --- | --- |
| `Learn\Core` | Models, migrations, repositories, services, actions, chapter filtering queries, published course rules | Laravel Eloquent; `User` model for FK |
| `Learn\HTTP` (new) | API controllers, FormRequests, API Resources, `Routes/api.php` | `Learn\Core` services/actions only (no repository calls from controllers) |
| `User\Core` | `User` identity; optional relations `hasMany` preferences if models live under User namespace—**prefer Learn-owned preference models** with `user_id` to avoid cross-module model sprawl | — |
| `Auth` | Authenticated routes middleware | — |

**Cross-module rule:** User module should not import Learn internals; Learn can depend on `User` model by ID. Preference models should remain under **`Modules\Learn\Core\Models`** (or `Learn\Core` namespace) unless architecture standards require User to own all `user_*` tables.

## 5. File Plan

| Path | Module | Action | Reason |
| --- | --- | --- | --- |
| `Modules/Learn/HTTP/Routes/api.php` | Learn | **Create** | Learner API entry; group `auth:sanctum` (or project default). |
| `Modules/Learn/HTTP/Controller/Api/LearnerCourseController.php` | Learn | **Create** | `GET` published courses for filter. |
| `Modules/Learn/HTTP/Controller/Api/LearnerCoursePreferenceController.php` | Learn | **Create** | `POST` sync course ids. |
| `Modules/Learn/HTTP/Controller/Api/LearnerChapterController.php` | Learn | **Create** | `GET` filtered chapters (query params). |
| `Modules/Learn/HTTP/Controller/Api/CourseLevelController.php` | Learn | **Create** | `GET` levels for course—**if** separate `levels` table exists. |
| `Modules/Learn/HTTP/Requests/...` | Learn | **Create** | One request per write endpoint; validation only. |
| `Modules/Learn/HTTP/Resources/...` | Learn | **Create** | Stable JSON contract for courses, chapters, levels. |
| `Modules/Learn/Core/Database/migrations/*_create_user_course_preferences_table.php` | Learn | **Create** | Persist selections. |
| `Modules/Learn/Core/Database/migrations/*_create_user_level_preferences_table.php` | Learn | **Create** | If per-course level FK is required. |
| `Modules/Learn/Core/Database/migrations/*_add_has_levels_to_courses_table.php` | Learn | **Create** | If product adds `has_levels`. |
| `Modules/Learn/Core/Database/migrations/*_add_level_id_to_chapters_table.php` | Learn | **Create** | If filtering is by chapter-level; else skip with documented MVP. |
| `Modules/Learn/Core/Models/UserCoursePreference.php` (names TBD) | Learn | **Create** | Domain entity for preferences. |
| `Modules/Learn/Core/Services/LearnerCatalogService.php` (or split) | Learn | **Create** | Orchestrate list + filter; keeps controllers thin. |
| `Modules/Learn/Core/Actions/...` | Learn | **Create** | Preference sync / level set actions if logic non-trivial. |
| `Modules/Learn/Core/Repositories/CourseRepository.php` | Learn | **Extend** | Add methods: published for learner, with chapter scope helpers. |
| `Modules/Learn/Core/Providers/LearnRouteServiceProvider.php` | Learn | **Extend** | `mapLearnerApiRoutes()` loading `Modules/Learn/HTTP/Routes/api.php` (or register new provider). |
| `Modules/Learn/Core/Models/Course.php` | Learn | **Extend** | `has_levels` cast; relations to preferences/levels as designed. |
| `Modules/Learn/Core/Models/Chapter.php` | Learn | **Extend** | Optional `level()` relation if `level_id` added. |

*Naming:* align controllers and routes with `05-api-design-rules.md` and avoid verb URLs; prefer `PATCH /v1/me/course-preferences` style if project uses “me” resources—**confirm** with existing API conventions.

## 6. External Integrations & Risks

### Integrations

| System | Direction | Purpose |
| --- | --- | --- |
| Client app (mobile/web) | Inbound HTTP | Filter modal, preference sync |
| Sanctum / API tokens | Inbound | Authenticated learner |
| None external | — | No payment/queue required for MVP |

### Risks

- **Schema drift**: Implementing full PRD (`levels` table, `chapter.level_id`) is a **breaking** conceptual change from “one `level` per course row.” Mitigation: MVP that matches current DB (`Course.level` fixed per course row) + single course selection, then iterate.
- **Security**: Accidental exposure of admin-only course routes—learner routes must use **published** scopes and **policy** checks.
- **Performance**: Unbounded `GET /api/courses` / chapters—add pagination + indexes (`17-performance-rules.md`, `14-database-design-rules.md`).
- **Rule doc vs repo**: `Gateway/` vs `HTTP/`—team should align documentation or codify exception in `20-documentation-rules.md`.

## 7. Rules coverage (required)

| Rule document | Applicable (Y/N/Partial) | How this plan complies (or N/A reason) |
| --- | --- | --- |
| `docs/b-architecture/a-architecture-principles-rule.md` | Y | Clear boundaries: HTTP → Service/Action → Model; single responsibility per layer. |
| `docs/b-architecture/b-anti-overengineering-rule.md` | Y | Prefer extending `CourseService` / one query object before new abstraction layers; MVP schema if full ER is overkill. |
| `docs/b-architecture/c-separation-of-concerns-rule.md` | Y | Validation in Requests; orchestration in Services/Actions; persistence in Repositories/Models. |
| `docs/b-architecture/d-dependency-direction-rule.md` | Y | Controller → Service → Action → Model; no upward deps from Model to Service. |
| `docs/b-architecture/e-modularity-boundary-rule.md` | Y | Learn exposes HTTP + services; User is not coupled to Learn internals—FK only. |
| `docs/b-architecture/f-core-plugin-classification-rule.md` | Y | Feature is core learning path—not a plugin. |
| `docs/b-architecture/g-plugin-based-architecture-rule.md` | N | No plugin composition required for baseline filtering. |
| `docs/b-architecture/n-integration-extension-architecture-rule.md` | N | No external integration or extension registry for this slice. |
| `docs/b-architecture/i-code-quality-principles-rule.md` | Y | Small classes, testable actions, explicit naming. |
| `docs/b-architecture/j-design-pattern-usage-rule.md` | Partial | Use patterns only as needed (e.g. Action for writes); no mandatory GoF layering. |
| `docs/b-architecture/Patterns/pipeline-pattern-rule.md` | N | No multi-stage pipeline unless preference sync becomes staged processing. |
| `docs/b-architecture/Patterns/strategy-pattern-rule.md` | N | Not required for first version. |
| `docs/b-architecture/Patterns/state-pattern-rule.md` | N | No complex state machine in backend for this feature. |
| `docs/b-architecture/Patterns/adapter-pattern-rule.md` | N | No external adapter until third-party LMS. |
| `docs/b-architecture/Patterns/factory-pattern-rule.md` | N | Use Laravel container; avoid extra factories unless testing demands. |
| `docs/b-architecture/Patterns/specification-pattern-rule.md` | Partial | Optional for complex chapter filters; start with query scopes. |
| `docs/c-rules/00-coding-general-rules.md` | Y | Follow project PHP/Laravel style and naming (`01-naming-convention-rules.md`). |
| `docs/c-rules/01-naming-convention-rules.md` | Y | Controllers, requests, resources named consistently with Auth module. |
| `docs/c-rules/02-module-structure-rules.md` | Partial | Doc prefers `Gateway/`; plan uses `HTTP/` to match Auth—**delta** noted in gaps. |
| `docs/c-rules/03-dependency-rules.md` | Y | Aligns with `d-dependency-direction-rule.md` and Laravel DI. |
| `docs/c-rules/04-configuration-rules.md` | Partial | Use `config/` or module config only if feature flags needed (e.g. enable learner API). |
| `docs/c-rules/05-api-design-rules.md` | Y | Resource-oriented URLs, consistent errors, versioning if project uses `/v1`. |
| `docs/c-rules/06-api-lifecycle-rules.md` | Y | Endpoint → Route → Controller → Request → Service → Action → Resource. |
| `docs/c-rules/07-security-rules.md` | Y | Auth middleware on preference mutations; mass-assignment protection; validate course IDs exist and are published. |
| `docs/c-rules/08-authorization-rules.md` | Y | Policies for “own preferences only”; align with BR-06. |
| `docs/c-rules/09-validation-rules.md` | Y | FormRequests for `course_ids`, `level_id`; array rules, exists rules scoped to published courses. |
| `docs/c-rules/10-service-layer-rules.md` | Y | Services orchestrate; fat logic moves to Actions. |
| `docs/c-rules/12-action-layer-rules.md` | Y | Use Actions for transactional preference sync. |
| `docs/c-rules/13-dto-rules.md` | Partial | DTOs optional; API Resources may suffice for HTTP boundary. |
| `docs/c-rules/14-database-design-rules.md` | Y | FK indexes, migration order, avoid nullable soup—document level FK clearly. |
| `docs/c-rules/15-testing-rules.md` | Y | Feature tests for API; unit tests for filter queries. |
| `docs/c-rules/16-caching-rules.md` | Partial | Cache published course list later if needed; not required day one. |
| `docs/c-rules/17-performance-rules.md` | Y | Pagination, eager loads for chapters+lessons if response includes nested data. |
| `docs/c-rules/18-error-handling-rules.md` | Y | Map domain failures to predictable HTTP errors per project handler. |
| `docs/c-rules/19-logging-rules.md` | Y | Log unexpected filter failures; avoid PII in logs. |
| `docs/c-rules/20-documentation-rules.md` | Partial | Update module README or internal API doc when routes ship. |
| `docs/c-rules/module-structure-migration-plan.md` | N | No module folder migration/renaming in this plan—only new files under Learn. |

## Reuse vs Create

| Component | Decision | Reason |
| --- | --- | --- |
| `CourseService` / `CourseRepository` | **Reuse + extend** | Already has `getPublished()`, `getById`; add learner-specific listing/filter helpers. |
| `Course`, `Chapter` models | **Extend** | Add relations and scopes for filter; migrations as needed. |
| `LanguageLevel` | **Evaluate** | May overlap with “levels per course”—reuse only if product maps course levels to language levels; else new `levels` table to avoid wrong semantics. |
| Auth HTTP layout | **Reuse pattern** | Mirror `Modules/Auth/HTTP` for Learn learner APIs. |
| Admin Learn routes (`Modules/Admin/Learn/...`) | **Do not reuse for learner** | Different middleware and trust boundary—keep learner routes separate. |

## Dependency Rules

Summary (must match `docs/b-architecture/d-dependency-direction-rule.md`):

- **Controllers** coordinate HTTP only: resolve Request, call Service/Action, return Resource/JSON.
- **Services** orchestrate; delegate heavy mutations to **Actions**.
- **Repositories** encapsulate queries; no calls upward to Services/Controllers.
- **Cross-module**: Learn references `User` by id; no Learn models imported into User domain layer unless agreed ownership of preferences.

Full reference: [Dependency direction rule](../../b-architecture/d-dependency-direction-rule.md)

---

## Appendix: Use-case traceability (optional)

| Use case | HTTP (conceptual) | Core components |
| --- | --- | --- |
| UC-01 Select courses | `POST` preferences | `SyncUserCoursePreferencesAction`, `UserCoursePreference` |
| UC-02 Select level | `POST` level preference | `SetUserCourseLevelPreferenceAction` (if applicable) |
| UC-03 Filtered chapters | `GET` chapters | `LearnerCatalogService` + `Chapter` scopes |
| UC-04 More info | `GET` course / level detail | Existing fields or future CMS—read-only |

Allowed dependency arrows: `HTTP\Controller` → `Core\Service` → `Core\Action` → `Core\Model` / `Core\Repository`.
