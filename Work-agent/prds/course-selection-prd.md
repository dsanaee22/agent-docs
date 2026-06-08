---

artifact\_version: "1.0"
artifact\_type: "prd-normalized"
schema\_profile: "prd-template"
feature\_id: "course-filtering"
feature\_name: "Course Filtering"
pipeline\_state: "SUCCESS"
source\_prd: "docs/Work-agent/prds/new-prd.md"
generated\_at: "2026-04-05T00:00:00Z"
gaps:

* "Playbook docs/e-playbooks/01-implement-prd-analysis-playbook.md is empty; analysis used PRD Parser target shape (01-prd-parser-agent.md), docs/c-rules/06-api-lifecycle-rules.md, 00-coding-general-rules.md, and docs/c-rules/02-module-structure-rules.md (AI-workflow/Rules/module-structure.md not present in repo)."
* "Current DB: courses have a single `level` enum per row; chapters have no `level_id`. PRD assumes per-course optional levels and chapter filtering by course+level—requires schema/product alignment (see §8, §11)."
* "PRD subprocess 4.1 step 3 says 'one course' while journey says multiple selections—normalized to multi-select as primary behavior."

---

# Course Filtering

## 1. Configuration

| Field                       | Value                                                                                                                               |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Type                        | `Feature`                                                                                                                           |
| Parent Module               | Learn (courses, chapters, lessons); User (preferences)                                                                              |
| Trigger Point               | User opens course filter modal from dashboard                                                                                       |
| Domain                      | Learning path personalization — course and level scoped content                                                                     |
| Primary Actors              | Authenticated mobile/web app user (learner)                                                                                         |
| Related Actors              | Admin (course publish, level metadata, descriptions)                                                                                |
| Priority                    | `High` (inferred — core learning UX)                                                                                                |
| Dependencies                | Published courses API; persistence for user course/level preferences; chapter/lesson listing filtered by rules                      |
| Related Existing Components | `Modules/Learn/Core/Models/Course`, `Chapter`, `Lesson`; `CourseService` / `CourseRepository`; Filament admin for courses/languages |

## 2. Overall Description

### Feature name and purpose

* **Feature Name**: Course Filtering
* **Purpose**: Let learners personalize English learning by **selecting one or more courses** (topics such as Business English, Travel English) and, **when a course supports levels**, choosing a **CEFR-style level** so that only **chapters (and downstream lessons)** matching **selected course(s) and level constraints** are shown for continued study.

### User journey summary

After onboarding or at any time, the user opens a **course filter modal**, selects **one course**, optionally selects **levels** for courses that require them, may open **More Info** for course or level descriptions, then continues to a **filtered chapter/lesson** experience based on stored preferences.

### Overall textual flow chart

1. **Entry** — User opens filter from dashboard or learning section; modal lists **available course cards**.
2. **Course selection** — User selects **multiple** courses; system records which courses need **level** selection (`has_levels` or equivalent).
3. **Level selection (conditional)** — For each course that supports levels, user picks a level (e.g. A1, B2); preference stored.
4. **Filter** — System applies filters so **chapters** (and then lessons) match selected course + level rules.
5. **Info** — User may use **More Info** for course detail and level meaning pages.
6. **Continue** — User proceeds to chapter/lesson view with filtered scope.

## 3. Detailed Description

### Main flow (story-driven)

The learner narrows the catalog to **their** course mix and **per-course level** where applicable. The backend must **list publishable courses**, **expose level options per course** when configured, **persist user preferences**, and **return filtered chapters** (and related lessons) for the client to navigate. The client owns modal UX; the server owns **consistent filtering rules** and **authorization** (user can only read their own preferences).

### Sub-process flow chart

* **3.1** Course selection (modal, multi-select, More Info)
* **3.2** Level selection (conditional per course)
* **3.3** Persist preferences and filter chapters

### Subprocesses

#### 3.1 Course selection

* **Goal**: Present active/published courses and capture multi-select.

* **Detailed Steps**:

    1. User opens filter modal.
    2. System loads **active/published** courses (see **BR-02**).
    3. User selects **one or more** courses (aligned with journey; step "select one" in raw PRD treated as UI minimum; multi-select is primary).
    4. System stores selection (client and/or server via preference API).
    5. If any selected course requires level, transition to **3.2**.
    6. Optional: **More Info** navigates to course description (static/content or CMS-backed).

* **Flowchart** (text):

  ```css
  OpenModal → ListCourses → MultiSelect → ForEachCourseNeedingLevel → LevelFlow | StoreSelection → End
  ```

* **Implementation notes**:

    * **Backend**: List endpoint(s) for courses with fields needed for cards + `has_levels` (or derived flag).
    * **Frontend**: Modal, Continue enabled when selection valid.
    * **c-rules**: Validation in **FormRequests** for POST bodies; controllers stay thin (**06-api-lifecycle**).

#### 3.2 Level selection

* **Goal**: For courses that support levels, store a **level choice** so content matches proficiency.

* **Detailed Steps**:

    1. Detect courses with level support.
    2. Show level picker (CEFR or custom taxonomy).
    3. User selects level per applicable course.
    4. Store preference; drive chapter filter.
    5. **More Info** for level descriptions.

* **Flowchart** (text):

  ```css
  Course.hasLevels? → Yes → PickLevel → Store → FilterChapters
                    → No  → Skip → FilterChapters (course scope only)
  ```

* **Implementation notes**:

    * **Backend**: Levels may be **enum**, **related table**, or **metadata** — must align with **§8** after product/DB decision.
    * Filtering may apply to **lessons** via `level_tag` if chapters are not level-scoped in DB (**gap**).

#### 3.3 Filtered chapters and continuation

* **Goal**: Show only chapters matching **course + level** constraints.

* **Detailed Steps**:

    1. Resolve current user preferences (courses + levels).
    2. Query chapters (and lessons) with filters.
    3. Return ordered list for UI.
    4. User navigates into lesson flow.

### Embedded use cases

| ID    | Name                   | Actor   | Preconditions                    | Main result             |
| ----- | ---------------------- | ------- | -------------------------------- | ----------------------- |
| UC-01 | Select courses         | Learner | App open, courses published      | Course IDs stored       |
| UC-02 | Select levels          | Learner | At least one course needs levels | Level per course stored |
| UC-03 | View filtered chapters | Learner | Preferences saved                | Chapter list scoped     |
| UC-04 | Open course/level info | Learner | Content available                | Descriptive screen      |

## 4. Proposed Implementation Solution

### Recommended technical direction

* **Modular placement** (per **02-module-structure-rules**): New **HTTP endpoints** under Learn module’s HTTP/Gateway-equivalent folder (`Modules/Learn/...` routes + controllers + requests + API resources as project standard); **domain logic** in **Core** services/actions/repositories; **User** or **Learn** tables for preferences depending on boundary choice.
* **API lifecycle** `(06-api-lifecycle-rules)`: `Route → Api*Controller → *Request → Service → Action(s) → JsonResource/apiResponse` , this feature not have complexity 
* **Read paths**: `CourseService` / `CourseRepository` (existing) extended or wrapped for **published** + **filter** listings.
* **Write paths**: Actions to **upsert user course** and **user level** preferences (transactions where multiple rows updated).
* **Filter paths**: Chapter query scoped by `course_id` IN (...); level filter **TBD** until schema matches (lesson `level_tag`, chapter metadata, or new FK).

### Required existing components

* `Modules/Learn/Core/Models/Course`, `Chapter`, `Lesson`
* Potential: `LanguageLevel` pattern differs from “course levels” — **do not conflate** without analysis.

### Suggested data flow

1. GET courses → client.
2. POST user course preferences → server persists.
3. GET levels for course (if multi-level model introduced) OR derive from course metadata.
4. POST user level preferences.
5. GET chapters with `course_id` + level query params → filtered list.

### Important constraints

* **Single level per course row today** in `courses.level` — conflicts with “level picker per course family” unless product defines **course groups** or **metadata.has\_levels** + multiple rows (**gap**).
* Align API naming with **resource-oriented** URLs where possible (**06**); avoid verb-heavy paths in new endpoints.

### Design intent / notes

* Prefer **explicit**`has_levels` (or computed) over implicit guesses.
* Pagination on list endpoints for mobile performance.

## 5. Diagrams

### Sequence (text)

```css
Client → ApiCourseController@index → CourseService → CourseRepository → Course
Client → ApiUserCoursePreferenceController@store → UserCoursePreferenceAction → DB
Client → ApiChapterController@index (query: course_ids, level) → ChapterService → Chapter/Lesson query
```

### Events / async

* None required in source PRD; optional analytics events later.

## 6. API Design

Aligned with **06-api-lifecycle-rules** (thin controller, FormRequest, predictable JSON). Paths below follow PRD; **versioning** (`/api/v1/...`) should match project convention when implemented.

| Method | Endpoint (PRD)             | Action                   | Request                                                   | Response                   |
| ------ | -------------------------- | ------------------------ | --------------------------------------------------------- | -------------------------- |
| GET    | `/api/courses`             | List publishable courses | Query: `status`, pagination                               | Paginated course resources |
| POST   | `/api/user-courses`        | Save selected courses    | `{ "course_ids": ["uuid", ...] }`                         | Success + stored snapshot  |
| GET    | `/api/courses/{id}/levels` | Levels for a course      | —                                                         | Level list (empty if N/A)  |
| POST   | `/api/user-levels`         | Save level per course    | `{ "course_id", "level_id" }` or level code per contract  | Success                    |
| GET    | `/api/chapters`            | Filtered chapters        | Query: `course_id`, `level_id` or `level`, `course_ids[]` | Chapter collection         |

**Examples (illustrative)**

Request (save courses):

```css
{ "course_ids": ["550e8400-e29b-41d4-a716-446655440000", "660e8400-e29b-41d4-a716-446655440001"] }
```

Response (chapters):

```css
{
  "data": [{ "id": 1, "title": "...", "course_id": 1, "order_index": 0 }],
  "meta": { "current_page": 1 }
}
```

**Naming note (06)**: Prefer **nouns** and stable resource names; if the project uses `apiResponse({ status, message, data })`, apply consistently across these endpoints.

## 7. Entity Relations

| ID     | Relationship                                                                                                                                                |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ENT-01 | `User` **hasMany** `UserCoursePreference` (or pivot)                                                                                                        |
| ENT-02 | `User` **hasMany** `UserLevelPreference` (course-scoped level choice)                                                                                       |
| ENT-03 | `Course` **hasMany** `Chapter`                                                                                                                              |
| ENT-04 | `Chapter` **hasMany** `Lesson`                                                                                                                              |
| ENT-05 | `Course` **relation to levels** — **TBD**: either enum on course, `course_levels` pivot, or separate `Level` table (PRD sketch vs current schema — **gap**) |

## 8. Database Design

### Source PRD sketch (`courses`)

| Table     | Field       | Type                          | Description                          |
| --------- | ----------- | ----------------------------- | ------------------------------------ |
| `courses` | id          | UUID (PRD) / bigint (current) | PK — **type mismatch with codebase** |
|           | title       | string                        | Name                                 |
|           | description | text                          |                                      |
|           | has\_levels | boolean                       | Feature flag for level picker        |
|           | slug        | string                        | Unique route key                     |

### Current codebase snapshot (partial)

* `courses`: `id` bigint, `slug`, `level`**enum single row** (A1–C2), **no**`has_levels` column today.
* `chapters`: `course_id`, **no**`level_id`.
* `lessons`: `level_tag` optional string for filtering by level at lesson layer.

### Migration notes

* Introduce **user preference** tables (or JSON profile) for `course_ids` and per-course level.
* Resolve **PRD vs schema**: either add `has_levels` + level dimension tables, or interpret “level filter” as **filter lessons by&#x20;**`level_tag` within selected courses — **product decision**.

**Indexes (suggested)**

* `(user_id, course_id)` unique on preference rows
* `chapters(course_id, order_index)` (existing pattern)

## 9. Business Rules

| ID    | Rule                                                                                                                                                                           |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| BR-01 | Only **published** (and within app rules, **active**) courses appear in the filter modal.                                                                                      |
| BR-02 | User must be **authenticated** to persist course/level preferences (unless product allows guest local-only — **not** in PRD).                                                  |
| BR-03 | If a course **does not** support levels, **skip** level selection and filter without level constraint for that course.                                                         |
| BR-04 | If multiple courses are selected, filtering must combine sets per **defined policy** (union of chapters across courses vs intersection — **default: union** unless specified). |
| BR-05 | Chapter list must respect **order\_index** (or equivalent) for stable UX.                                                                                                      |
| BR-06 | Invalid `course_id` or `level_id` returns **4xx** with safe validation messages (**18-error-handling** alignment).                                                             |

## 10. Permission Matrix

| Actor                 | Allowed                                                           | Restrictions                               |
| --------------------- | ----------------------------------------------------------------- | ------------------------------------------ |
| Authenticated learner | CRUD own course/level preferences; GET published courses/chapters | Cannot read/write other users’ preferences |
| Guest                 | GET public course catalog (if product allows)                     | No server preference storage without auth  |
| Admin                 | Manage courses, levels, descriptions                              | Via Filament / admin only                  |

## 11. Assumptions & Constraints

### Assumptions

* A-01: “Chapters” in PRD maps to `chapters`**&#x20;table**; lessons may be filtered in a follow-on step.
* A-02: **Multi-course** selection is the primary UX despite one ambiguous bullet in raw PRD §4.1.
* A-03: **Module structure** follows **02-module-structure-rules** (Core vs HTTP/Gateway vs Feature) until `AI-workflow/Rules/module-structure.md` exists.

### Constraints

* C-01: **00-coding-general-rules**: validation in **FormRequests**, `config()` not raw `env()` in app code, PSR-12 naming.
* C-02: **06-api-lifecycle**: no domain logic in route files; controllers orchestrate Services/Actions only.
* C-03: Existing **Course** model uses **single**`level` per course — implementing PRD literally may require **schema evolution** or **product clarification**.

## 12. Testing

### Unit tests

* Course listing: published scope; `has_levels` logic when implemented.
* Preference actions: create/update idempotent behavior.
* Chapter filter: given preferences, query returns expected IDs.

### Feature tests

* `GET /api/courses` returns only eligible courses.
* `POST /api/user-courses` stores and returns validation errors for bad IDs.
* Level flow: course with levels vs without.
* `GET /api/chapters` respects course + level parameters.

### Edge cases

* Course with **no** levels → skip level step (**BR-03**).
* **Multiple** courses with mixed level support.
* Empty selection / clear filters.
* Slow network: pagination and loading states (client; server supports pagination).

### Regression

* Existing Learn admin and course publishing flows remain intact.

---

```css
{
  "feature_id": "course-filtering",
  "feature_name": "Course Filtering",
  "domain": "Learn / User preferences",
  "parent_module": "Learn",
  "priority": "High",
  "sections_present": ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12"],
  "business_rule_ids": ["BR-01", "BR-02", "BR-03", "BR-04", "BR-05", "BR-06"],
  "api_endpoints": ["/api/courses", "/api/user-courses", "/api/courses/{id}/levels", "/api/user-levels", "/api/chapters"]
}
```