---
artifact_version: "1.0"
artifact_type: "prd-normalized"
schema_profile: "prd-template"
feature_id: "course-filtering"
feature_name: "Course Filtering"
pipeline_state: "SUCCESS"
source_prd: "docs/Project/Learnigo/PRDs/course-prd.md"
generated_at: "2026-04-12T00:00:00Z"
gaps:
  - "§4.1 subprocess step 3 says 'one course' while overall journey and POST body use multiple courses—normalized behavior is multi-select; confirm with product."
  - "§7–§8: Source PRD describes UserCoursePreference, UserLevelPreference, Course→Levels, Level→Chapters. Current codebase: Course has a single required `level` enum (A1–C2); chapters have `course_id` only—no `level_id`, no separate `levels` table, no user preference tables for this feature yet."
  - "§8: Source lists `courses.id` as UUID; existing migration uses bigint `id`."
  - "§6: Endpoints are design targets; not verified as implemented routes in this repo."
---

# Course Filtering

## 1. Configuration

| Field | Value |
| --- | --- |
| Type | `Feature` |
| Parent Module | Learn (courses, chapters, lessons); User preferences (persistence for selections); client app (modal, dashboard, learning section) |
| Trigger Point | Learner opens the **course filter modal** from the dashboard or learning area (after onboarding or anytime) |
| Domain | Personalized learning path — scoping visible chapters (and downstream lessons) by **selected course(s)** and **per-course level** when applicable |
| Primary Actors | Authenticated learner (mobile/web app user) |
| Related Actors | Admin / content (course publish, level metadata, descriptions for “More Info”) |
| Priority | `High` |
| Dependencies | List of active/published courses; optional per-course level catalog; persistence APIs for user course and level choices; chapter listing filtered by resolved preferences |
| Related Existing Components | `Modules/Learn/Core/Models/Course`, `Chapter`, `Lesson`; Filament admin for courses; published-course scopes (`Course::scopePublished`) |

## 2. Overall Description

### Feature name and purpose

- **Feature Name**: Course Filtering
- **Purpose**: Allow learners to **personalize** their English learning by **selecting courses** by interest (e.g. Business English, Travel English) and, **when a course supports levels**, **choosing a level** so that **only chapters matching** the selected course(s) and level rules are shown for continued study.

### User journey summary

After onboarding or at any time, the learner opens a **course filter modal**, selects **one or more courses**, is prompted to choose a **level** for any selected course that requires it, may open **More Info** for course or level explanations, then continues with a **filtered chapter (and lesson) experience** driven by stored preferences.

### Overall textual flow chart

1. **Initial state** — Learner is in dashboard or learning section with access to the filter entry point.
2. **User action** — Opens the filter modal; sees **available course cards**.
3. **System response** — Loads and displays active courses; records selections.
4. **User action** — Selects one or more courses; may tap **More Info** for course description pages.
5. **System response** — Detects whether any selected course requires level selection.
6. **User action (conditional)** — If required, selects a level (e.g. A1, B2); may use **More Info** for level meaning.
7. **System response** — Stores course and level preferences; **filters chapters** (query params or resolved server-side rules).
8. **Continuation** — Learner proceeds to chapter/lesson view scoped to the filter.

## 3. Detailed Description

### Main flow (story-driven)

The learner narrows the catalog to their **chosen courses** and **per-course proficiency level** where the product supports it. The system must expose **publishable courses**, optionally **levels per course**, **persist** the learner’s choices, and return **filtered chapters** (and related lessons) for navigation. The client owns modal UX; the backend owns **authoritative filtering**, **validation**, and **authorization** (users read/write only their own preferences).

### Sub-process flow chart

- **3.1** Course selection (modal, multi-select, More Info)
- **3.2** Level selection (conditional, per course that supports levels)
- **3.3** Persist preferences and serve filtered chapters

### Subprocesses

#### 3.1 Course selection

- **Goal**: Let the user choose from available English learning courses by interest or need.
- **Detailed Steps**:
  1. User opens the filter modal.
  2. System shows **available** (active/published) courses.
  3. User selects **one or more** courses (see **BR-03** for single vs multi product decision).
  4. System stores selected course identifiers (client and/or server).
  5. If any selected course supports levels, transition to **3.2**.
  6. User may open **More Info** to a course description page.
- **Flowchart** (text):

```text
Start → OpenModal → ListCourses → SelectCourse(s) → AnyCourseNeedsLevel?
  → Yes → 3.2 Level selection
  → No  → StoreSelection → End
```

- **Implementation notes**:
  - **Backend**: Query active/published courses (see **BR-02**); include flag or rule indicating level support (`has_levels` or equivalent).
  - **Frontend**: On modal open, fetch course list; on valid selection, enable continue.
  - **Dependencies**: Admin or config defining which courses require level selection.

#### 3.2 Level selection

- **Goal**: For courses that support levels, capture a level so chapter content matches proficiency (e.g. CEFR A2, B2).
- **Detailed Steps**:
  1. System detects whether the selected course supports levels.
  2. If yes, show level picker.
  3. User selects a level.
  4. System stores level preference and applies chapter filtering.
  5. User may open **More Info** for level descriptions.
- **Flowchart** (text):

```text
Course.hasLevels? → No  → Filter chapters (course scope only) → End
                → Yes → ShowLevels → UserSelectsLevel → StoreLevel → FilterChapters → End
```

- **Implementation notes**:
  - **Backend**: Provide levels tied to the course; map to chapter filtering (see entity/DB alignment in **§7–§8** and **gaps**).
  - **Frontend**: Activate level picker when `has_levels` (or equivalent) is true.

#### 3.3 Filtered chapters and continuation

- **Goal**: Display only chapters consistent with selected course(s) and level constraints.
- **Detailed Steps**:
  1. Resolve current user preferences (courses + levels).
  2. Query chapters with filters (e.g. `course_id`, `level_id` as per final schema).
  3. Return ordered list for the next UI step.
  4. User navigates into lessons within that scope.

### Embedded use cases

| ID | Name | Actor | Preconditions | Main result |
| --- | --- | --- | --- | --- |
| UC-01 | Select courses | Learner | Modal open; courses available | Course id(s) stored |
| UC-02 | Select level for leveled course | Learner | At least one selected course requires levels | Level stored per course (or equivalent model) |
| UC-03 | View filtered chapters | Learner | Preferences available | Chapter list matches filters |
| UC-04 | View course or level details | Learner | Content configured | Description / info screen shown |

## 4. Proposed Implementation Solution

### Recommended Technical Direction

Implement a **layered API**: read-only catalog (`courses`, `levels` per course if modeled separately), **mutation endpoints** for user preferences (`user-courses`, `user-levels`), and a **read endpoint** for **filtered chapters** (query or dedicated resource). Align persistence with **§7 Entity Relations** and **§8 Database Design** after resolving gaps against the existing Learn schema (see **§11**).

### Expected Architecture

- **HTTP**: Thin controllers delegating to application services.
- **Domain**: `CourseService` (list published courses), `LevelService` (levels by course, if applicable), `ChapterService` or query object (filter by course + level), preference services for user-course and user-level storage.
- **Data**: Repositories or Eloquent models per tables in **§8**; FormRequests for POST validation.

### Required Existing Components

- Published course listing (align with `Course::published()` or equivalent).
- `Chapter` (and `Lesson`) models for filtered navigation.

### Suggested Data Flow

1. Client `GET /api/courses` → course cards + `has_levels`.
2. Client `POST /api/user-courses` → persist course selection.
3. If needed, client `GET /api/courses/{id}/levels` then `POST /api/user-levels`.
4. Client `GET /api/chapters?course_id=&level_id=` (or multi-course semantics as product defines) → filtered list.

### Suggested State Handling

- **Server**: Source of truth for persisted preferences (recommended for cross-device).
- **Client**: May cache last selection for offline UX; reconcile on sync.
- **Idempotency**: Preference POSTs should be safe to repeat with same payload.

### Important Constraints

- Only **published/active** courses should appear in the picker (**BR-02**).
- Filtering must be consistent between list APIs and any downstream lesson APIs in scope.

### Design Intent / Notes

The source PRD’s UML sketch maps UI actions to REST calls; final route names, authentication (Sanctum/session), and pagination should follow project API conventions (`docs/c-rules` if present).

## 5. Diagrams

### Layering (from source PRD, textual)

- `CourseController` → `CourseService` → `CourseRepository` → `Course`
- `LevelController` → `LevelService` → `LevelRepository` → `Level` (when separate level entity exists)

### Request sequence (from source PRD)

1. Frontend calls `GET /api/courses` for the modal.
2. On selection, persist via `POST /api/user-courses`.
3. If levels exist for a course, `GET /api/courses/{id}/levels`.
4. Persist level via `POST /api/user-levels`.
5. Load filtered content via `GET /api/chapters?course_id=…&level_id=…`.

### Activity (merged)

```text
[Open Modal] → [GET courses] → [User selects courses]
  → [POST user-courses]
  → {needs level?}
      → yes → [GET levels] → [POST user-levels]
      → no  → skip
  → [GET chapters filtered] → [Navigate to chapter/lesson]
```

## 6. API Design

| Method | Endpoint | Action | Request Fields | Response |
| --- | --- | --- | --- | --- |
| GET | `/api/courses` | List courses available for filtering | — | Array of course objects (include fields needed for cards + level support flag) |
| POST | `/api/user-courses` | Save learner’s selected courses | `course_ids`: array of identifiers | Success + optional normalized preference payload |
| GET | `/api/courses/{id}/levels` | List levels for a course that supports levels | — | Array of level objects |
| POST | `/api/user-levels` | Save level choice for a course | `course_id`, `level_id` | Success |
| GET | `/api/chapters` | List chapters matching filter | Query: `course_id`, `level_id` (and product-defined multi-course rules) | Array of chapter objects |

**API-01** — Example success body (illustrative): `POST /api/user-courses` with `{ "course_ids": [1, 2] }` → `{ "ok": true }`.

**API-02** — Example: `GET /api/chapters?course_id=1&level_id=3` returns ordered chapters for UI.

*Note: Request/response field names and auth headers must match project-wide API standards; treat table above as functional contract from the source PRD.*

## 7. Entity Relations

| ID | Relationship | Cardinality | Notes |
| --- | --- | --- | --- |
| ENT-01 | `User` → `UserCoursePreference` | 1:N | Learner may have multiple course preference rows (or one JSON row—implementation choice). |
| ENT-02 | `User` → `UserLevelPreference` | 1:N | Per-course level choice when levels are modeled per user+course. |
| ENT-03 | `Course` → `Chapter` | 1:N | Chapters belong to a course. |
| ENT-04 | `Level` → `Chapter` | 1:N | *As in source PRD* — requires `level_id` on chapters or join table if chapters are level-scoped. |
| ENT-05 | `Course` → `Level` | 1:N | *As in source PRD* — separate level catalog per course when `has_levels` is true. |

**Alignment note:** Current `Chapter` model relates only to `Course`. Introducing `Level` as in the PRD implies migrations and possibly backfill. Current `Course` has a single `level` column on the course row—different from “course has many levels for filtering chapters.”

## 8. Database Design

### Tables (from source PRD + inferred preference tables)

| Table | Field | Type | Description |
| --- | --- | --- | --- |
| `courses` | id | PK (source: UUID; **existing migration: bigint**) | Primary key |
| | title | string | Display name |
| | description | text | Long description |
| | has_levels | boolean | Whether learner must pick a level for filtering |
| | slug | string | URL-safe identifier |
| | *(other publish/status fields)* | *varies* | Align with existing `courses` migration |

| Table | Field | Type | Description |
| --- | --- | --- | --- |
| `user_course_preferences` *(inferred name)* | id | PK | |
| | user_id | FK → users | |
| | course_id | FK → courses | |
| | created_at / updated_at | timestamps | |

| Table | Field | Type | Description |
| --- | --- | --- | --- |
| `user_level_preferences` *(inferred name)* | id | PK | |
| | user_id | FK → users | |
| | course_id | FK → courses | |
| | level_id | FK → levels | |
| | created_at / updated_at | timestamps | |

| Table | Field | Type | Description |
| --- | --- | --- | --- |
| `levels` *(if separate)* | id | PK | |
| | course_id | FK → courses | |
| | code | string | e.g. A1, B2 |
| | description | text | Optional; powers “More Info” |

**Indexes / migration notes**

- Index foreign keys on `user_course_preferences` and `user_level_preferences` (`user_id`, `course_id`).
- Index `chapters(course_id, level_id)` if `level_id` is added.
- Soft deletes: not specified in source PRD — follow project defaults.

## 9. Business Rules

| ID | Rule |
| --- | --- |
| BR-01 | The filter modal SHALL only present courses that are **active/published** and intended for learner selection. |
| BR-02 | If a selected course has **level support** (`has_levels` true), the learner SHALL select a level before chapters are filtered by level for that course (or system applies a documented default). |
| BR-03 | **Selection cardinality**: User journey specifies **multiple** courses; subprocess **4.1** step 3 says “one course.” Product SHALL confirm whether **multi-select** or **single-select** is required; implementation SHALL match. |
| BR-04 | Chapter results SHALL respect the **union or intersection** of selected courses and level constraints as defined by product (source PRD implies filter by `course_id` + `level_id` for a focused path—clarify multi-course behavior). |
| BR-05 | **More Info** for courses and levels SHALL use admin-managed or CMS content where applicable; missing content SHOULD degrade gracefully (hide link or show placeholder). |
| BR-06 | Persisted preferences SHALL be attributable to the **authenticated user** only; users SHALL NOT read or modify other users’ course/level preferences. |

## 10. Permission Matrix

| Actor | Allowed Actions | Restrictions |
| --- | --- | --- |
| Learner (authenticated) | Open filter; list published courses; save own course/level preferences; list own filtered chapters | Cannot alter catalog content; cannot access other users’ preferences |
| Guest / unauthenticated | Not in scope for preference persistence | May be allowed read-only marketing course list if product extends—**TBD** |
| Admin | CRUD courses, levels, descriptions, publish flags | Not an end-user of the learner filter modal |

## 11. Assumptions & Constraints

### Assumptions

- A-01: Learners are **authenticated** when saving `user-courses` / `user-levels`.
- A-02: Course and level **descriptions** for “More Info” exist or will be added in admin/CMS.
- A-03: **English** is the primary language context for the example courses; taxonomy (CEFR) may be reused.

### Constraints

- C-01: **Schema gap**: Implementing the PRD’s `has_levels`, separate `levels`, chapter-level filtering, and preference tables requires **migration and possibly data model changes** versus current `courses` + single `level` on course and chapters without `level_id`.
- C-02: **Performance**: Course list and chapter list endpoints should support pagination if catalogs grow.
- C-03: **Offline**: Download/offline behavior is **out of scope** unless specified elsewhere.

## 12. Testing

### Unit Tests

- **TC-01**: Course service — returns only published/active courses for the filter list.
- **TC-02**: Level service — returns levels only for courses with `has_levels` (when implemented).
- **TC-03**: Chapter filtering — correct SQL/query for `course_id` + `level_id` (or documented equivalent).

### Feature Tests

- **TC-04**: End-to-end: open filter → select courses → save → optional level → chapters match filter.
- **TC-05**: Course without levels skips level step; chapters still list for that course per rules.
- **TC-06**: Multi-course selection (if confirmed) mixes courses with and without level support.

### Edge Cases

- **TC-07**: No levels for course → no level picker; no server error.
- **TC-08**: Slow network / API failure → client error handling and retry (behavior per app standards).
- **TC-09**: Empty published catalog → empty modal with appropriate UX message.

### Required Regression Tests

- **TC-10**: After schema changes, existing published course and chapter admin flows still pass.
- **TC-11**: Changing level preference updates filtered chapter list on next fetch.

```json
{
  "feature_id": "course-filtering",
  "feature_name": "Course Filtering",
  "domain": "Personalized learning path (course + level scoped content)",
  "parent_module": "Learn; User preferences",
  "priority": "High",
  "sections_present": ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12"],
  "business_rule_ids": ["BR-01", "BR-02", "BR-03", "BR-04", "BR-05", "BR-06"],
  "use_case_ids": ["UC-01", "UC-02", "UC-03", "UC-04"],
  "entity_names": ["User", "Course", "Chapter", "Level", "UserCoursePreference", "UserLevelPreference"],
  "api_endpoints": ["/api/courses", "/api/user-courses", "/api/courses/{id}/levels", "/api/user-levels", "/api/chapters"],
  "api_ids": ["API-01", "API-02"],
  "test_case_ids": ["TC-01", "TC-02", "TC-03", "TC-04", "TC-05", "TC-06", "TC-07", "TC-08", "TC-09", "TC-10", "TC-11"]
}
```
