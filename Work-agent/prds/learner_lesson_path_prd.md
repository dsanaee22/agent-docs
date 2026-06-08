---

artifact\_version: "1.0"
artifact\_type: "prd-normalized"
schema\_profile: "prd-template"
feature\_id: "learner-lesson-path"
feature\_name: "Learner Lesson Path"
pipeline\_state: "DRAFT"
source\_prd: "generated-from-product-discussion"
generated\_at: "2026-05-31T00:00:00Z"
gaps:

* "This implementation intentionally assumes a strictly linear lesson path. If optional units, branching paths, or shortcuts are introduced later, the status resolver must be redesigned."
* "Lesson structure cache invalidation must be connected to admin lesson structure updates."
* "Lesson versioning is recommended for future stability, but the MVP can start with cache invalidation and progress repair."

---

# Learner Lesson Path

## 1. Configuration

| Field                       | Value                                                                                                          |
| --------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Type                        | `CORE`                                                                                                         |
| Parent Module               | Learn                                                                                                          |
| Trigger Point               | Learner opens a lesson path screen from the mobile app                                                         |
| Domain                      | Learn                                                                                                          |
| Primary Actors              | Authenticated learner                                                                                          |
| Related Actors              | Admin                                                                                                          |
| Priority                    | `CRITICAL`                                                                                                     |
| Dependencies                | Lesson content structure, lesson cache service, learner progress table, authentication, API response resources |
| Related Existing Components | `Lesson`, `Part`, `Step`, `Unit`, user authentication, mobile learning flow, progress system                   |

##  

---

### Overall textual flow chart

1. **Open lesson path** — Learner requests `GET /api/lessons/{lesson}/path`.
2. **Load lesson structure** — Backend loads cached `Lesson -> Parts -> Steps -> Units`.
3. **Ensure progress** — Backend creates learner lesson progress if it does not exist.
4. **Compute statuses** — Backend enriches parts, steps, and units with computed status fields.
5. **Return path** — Mobile receives a UI-ready lesson path response.
6. **Complete unit** — Learner completes the current unit.
7. **Advance progress** — Backend moves the current pointer to the next unit.
8. **Emit event** — Backend fires `LessonUnitCompleted` for XP, streak, achievements, review, and analytics.

---

### Sub-process flow chart

* **3.1** Retrieve learner lesson path data
* **3.2** Complete unit and recalculate progress
* **3.3** Trigger side effects after unit completion
* **3.4** Repair invalid progress if lesson structure changes

---

### Subprocesses / Use Cases

#### 3.1 Retrieve learner lesson path data

* **Goal**: Load the complete lesson path for the authenticated learner and return a UI-ready response that includes the lesson structure, learner progress, computed statuses, and next action.

* **Trigger**:

  ```css
  GET /api/lessons/{lesson}/path
  ```

* **Detailed Steps**:

  1. The authenticated learner opens a lesson path screen from the mobile app.

  2. The backend receives `GET /api/lessons/{lesson}/path`.

  3. The system validates that the learner can access this lesson.

     Examples:

     * The lesson exists.
     * The lesson is published/available.
     * The learner has access based on course, level, subscription, or app rules.

  4. The system loads the lesson structure from cache:

     ```css
     Lesson -> Parts -> Steps -> Units
     ```

     The structure must be ordered by the real lesson path order follow response shape please 

     ```css
     parts.sort_order
     steps.sort_order
     units.sort_order
     ```

  5. The system flattens all units into a single ordered list.

     Example:

     ```css
     Unit 1
     Unit 2
     Unit 3
     Unit 4
     Unit 5
     Unit 6
     ```

  6. The system ensures the learner has a progress row for this lesson.

     If no progress row exists:

     * Create one safely.
     * Set `status = not_started`.
     * Set `current_unit_id = first_unit_id`.
     * Set `last_completed_unit_id = null`.
     * Set `started_at = null`.
     * Set `completed_at = null`.
     * Set `last_accessed_at = now()`.

     **Important:
     This creation happens during a GET request, so it must be idempotent and race-safe.**

  7. The system loads the learner progress row:

     ```css
     current_unit_id
     last_completed_unit_id
     status
     started_at
     completed_at
     last_accessed_at
     ```

  8. The system checks whether the stored progress pointer is still valid.

     If `current_unit_id` is not found in the loaded lesson structure, the system delegates to subprocess **3.4 Repair invalid progress if lesson structure changes**.

  9. The system builds internal lookup maps:

     ```css
     unit_id -> unit_index
     unit_id -> part_id
     unit_id -> step_id
     part_id -> units
     step_id -> units
     ```

  10. The system computes unit statuses using the current unit index.

      For a linear path:

      ```css
      Units before current unit => completed
      Current unit              => current
      Units after current unit  => locked
      ```

      If the lesson progress status is `completed`, all units are returned as `completed`.

  11. The system computes step-level progress from the statuses of the units inside each step.

      Computed fields include:

      ```css
      status
      is_locked
      is_current
      is_completed
      completed_units_count
      total_units_count
      remaining_units_count
      progress_percent
      ```

  12. The system computes part-level progress from the statuses of the units inside each part.

      Computed fields include:

      ```css
      status
      is_locked
      is_current
      is_completed
      completed_units_count
      total_units_count
      remaining_units_count
      progress_percent
      ```

  13. The system computes lesson-level progress summary.

      These values must be computed from the loaded structure, not stored in the progress table:

      ```css
      current_part_id
      current_step_id
      total_units_count
      completed_units_count
      remaining_units_count
      progress_percent
      ```

  14. The system builds `next_action`.

      Examples:

      ```css
      If lesson is in progress:
          next_action.type = continue_unit
          next_action.unit_id = current_unit_id

      If lesson is completed:
          next_action.type = review_lesson

      If lesson has no valid units:
          next_action.type = unavailable
      ```

  15. The system returns the final learner lesson path response.

* **Flowchart**:

  ```css
  GET Lesson Path
    -> Authorize Learner Access
    -> Load Cached Lesson Structure
    -> Flatten Ordered Units ( Parts , Steps , Units Shoould Load Ordered base on order_index ) 
    -> Create Or Fetch Progress
    -> Validate Progress
    -> Repair Progress If Needed
    -> Build Unit/Part/Step Lookup Maps
    -> Compute Statuses ( Parts , Steps , Units )
    -> Compute Lesson Summary
    -> Build Next Action
    -> Return Response
  ```

* **Implementation Notes**:

  * This subprocess should be handled by `LoadLearnerLessonPathAction`.
  * A pipeline is acceptable here because the flow has multiple clear stages.
  * The controller must stay thin.
  * The original lesson structure must not be mutated in the database.
  * Status fields are computed only for the response.
  * `total_units_count`, `completed_units_count`, `remaining_units_count`, `progress_percent`, `current_part_id`, and `current_step_id` should not be stored in the progress table.

---

#### 3.2 Complete unit and recalculate progress

* **Goal**: Mark the current unit as completed, move the learner to the next unit, and recalculate the learner's lesson progress.

* **Trigger**:

  ```css
  POST /api/lessons/{lesson}/units/{unit}/complete
  ```

* **Detailed Steps**:

  1. The learner completes a unit in the mobile app.

  2. The mobile app sends:

     ```css
     POST /api/lessons/{lesson}/units/{unit}/complete
     ```

  3. The system validates that the learner can access the lesson.

  4. The system loads the cached lesson structure.

  5. The system validates that the requested unit belongs to the requested lesson.

     If the unit does not belong to the lesson, return a validation or authorization error.

  6. The system flattens all lesson units into the same ordered list used by the lesson path endpoint.

  7. The system starts a database transaction.

  8. The system loads the learner lesson progress row using row-level locking.

     Example:

     ```php
     lockForUpdate()
     ```

     This prevents two concurrent complete-unit requests from advancing the same progress row incorrectly.

  9. If the progress row does not exist, the system creates or fetches it safely before continuing.

  10. The system compares the requested unit position with the current unit position.

      There are three possible cases:

      **Case A — Requested unit is the current unit**

      The system should complete the unit and advance progress.

      **Case B — Requested unit is behind the current unit**

      The unit was already completed before. This is an idempotent retry.

      The system should return `200 OK` and the latest progress without changing the progress row.

      **Case C — Requested unit is ahead of the current unit**

      The learner is trying to skip locked content.

      The system should reject the request with a safe 4xx error.

  11. For Case A, the system finds the next unit in the flattened unit list.

  12. If a next unit exists:

      * Set `last_completed_unit_id = requested_unit_id`.
      * Set `current_unit_id = next_unit_id`.
      * Set `status = in_progress`.
      * Set `started_at = now()` only if it is currently null.
      * Set `last_accessed_at = now()`.
      * Keep `completed_at = null`.

  13. If no next unit exists:

      * Set `last_completed_unit_id = requested_unit_id`.
      * Set `current_unit_id = null`.
      * Set `status = completed`.
      * Set `started_at = now()` only if it is currently null.
      * Set `completed_at = now()`.
      * Set `last_accessed_at = now()`.

  14. The system commits the transaction.

  15. After the transaction commits, the system fires a domain event:

      ```php
      LessonUnitCompleted
      ```

      This event should only be fired when a new unit completion actually happened.

      It should not be fired for an idempotent retry where the unit was already completed.

  16. The system returns the updated progress summary and next action.

* **Flowchart**:

  ```css
  Complete Unit Request
    -> Authorize Learner Access
    -> Load Cached Lesson Structure
    -> Validate Unit Belongs To Lesson
    -> Flatten Units
    -> Begin Transaction
    -> Lock Learner Lesson Progress
    -> Compare Requested Unit With Current Unit
        -> If Current Unit:
             Advance To Next Unit
             Or Mark Lesson Completed
             Commit
             Fire LessonUnitCompleted After Commit
             Return Updated Progress
        -> If Already Completed:
             Commit/No-op
             Return 200 With Latest Progress
        -> If Future Locked Unit:
             Rollback
             Return 4xx Error
  ```

* **Implementation Notes**:

  * This subprocess should be handled by `CompleteLessonUnitAction`.
  * Core progress updates must be synchronous.
  * The progress update should happen inside a transaction.
  * The progress row should be locked during recalculation.
  * The endpoint must be idempotent for already-completed units.
  * The client should not send completed unit lists as the source of truth.
  * The backend must calculate the next unit from the lesson structure.
  * Derived values such as `progress_percent` are recalculated for the response, not stored.

---

#### 3.3 Trigger side effects after unit completion

* **Goal**: Run all secondary systems that should react to a successful unit completion without coupling them directly to the progress action.

* **Trigger**:

  ```php
  event(new LessonUnitCompleted(...))
  ```

* **Detailed Steps**:

  1. `CompleteLessonUnitAction` successfully advances the learner progress.

  2. The database transaction commits.

  3. After commit, the system fires the domain event:

     ```php
     LessonUnitCompleted
     ```

  4. The event payload should contain enough information for downstream listeners:

     ```css
     user
     lesson
     unit
     learner_lesson_progress
     completed_at
     metadata
     ```

  5. Independent listeners react to the event.

     Possible listeners:

     ```css
     AwardXpForLessonUnitCompletedListener
     UpdateDailyGoalProgressListener
     UpdateStreakListener
     CheckAchievementsListener
     PrepareReviewItemsListener
     TrackLearningAnalyticsListener
     ```

  6. Each listener handles one specific responsibility.

  7. Listener failures must not rollback the already-committed learner progress update.

  8. Listeners should be queued where possible.

  9. Each listener should be idempotent or protected against duplicate processing.

     Example:
     If the same event is processed twice, XP should not be awarded twice.

* **Flowchart**:

  ```css
  Progress Advanced Successfully
    -> DB Transaction Committed
    -> Fire LessonUnitCompleted Event
    -> XP Listener
    -> Daily Goal Listener
    -> Streak Listener
    -> Achievement Listener
    -> Review Preparation Listener
    -> Analytics Listener
  ```

* **Implementation Notes**:

  * Use a domain event instead of dispatching many jobs directly from `CompleteLessonUnitAction`.
  * The action should not know about XP, streak, achievements, review, or analytics implementations.
  * The event should be fired only after the DB transaction commits.
  * Side-effect listeners should not directly mutate the core progress pointer.
  * If a listener fails, it should be retried independently.
  * Use unique event keys or listener-level guards if duplicate side effects are possible.

---

#### 3.4 Repair invalid progress if lesson structure changes

* **Goal**: Prevent broken learner paths when the stored progress pointer no longer matches the current lesson structure.

* **Trigger**:

  This can happen during:

  ```css
  GET /api/lessons/{lesson}/path
  ```

  after loading the lesson structure and learner progress.

* **Risk Scenarios**:

  ```css
  Admin deletes the unit stored in current_unit_id.
  Admin deletes the unit stored in last_completed_unit_id.
  Admin reorders units.
  Admin adds new units before or after the learner's current unit.
  Admin removes a step or part that contains the learner's current unit.
  Lesson structure cache is stale.
  ```

* **Detailed Steps**:

  1. The system loads the lesson structure.

  2. The system loads the learner progress row.

  3. The system verifies whether `current_unit_id` exists in the loaded structure.

  4. If `current_unit_id` is valid, no repair is needed.

  5. If `current_unit_id` is invalid, the system checks `last_completed_unit_id`.

  6. If `last_completed_unit_id` exists and is still valid:

     * Find the next valid unit after `last_completed_unit_id`.

     * If a next unit exists:

       * Set `current_unit_id = next_valid_unit_id`.
       * Set `status = in_progress`.
       * Set `completed_at = null`.
       * Set `last_accessed_at = now()`.

     * If no next unit exists:

       * Set `current_unit_id = null`.
       * Set `status = completed`.
       * Set `completed_at = now()` if null.
       * Set `last_accessed_at = now()`.

  7. If `last_completed_unit_id` is also invalid or null:

     * Reset `current_unit_id` to the first valid unit in the lesson.
     * Set `last_completed_unit_id = null`.
     * Set `status = not_started`.
     * Set `started_at = null`.
     * Set `completed_at = null`.
     * Set `last_accessed_at = now()`.

  8. If the lesson has no valid units:

     * Do not crash.
     * Return a safe unavailable/empty path response.
     * Log the issue for admin/developer review.

  9. The system logs the repair action.

     Suggested log context:

     ```css
     user_id
     lesson_id
     old_current_unit_id
     old_last_completed_unit_id
     new_current_unit_id
     repair_reason
     repaired_at
     ```

  10. The system continues building the lesson path response using the repaired progress.

* **Flowchart**:

  ```css
  Load Path
    -> Load Structure
    -> Load Progress
    -> Is Current Unit Valid?
        -> Yes:
             Continue Normally
        -> No:
             Is Last Completed Unit Valid?
                -> Yes:
                     Move Current To Next Valid Unit
                     Or Mark Lesson Completed
                -> No:
                     Reset To First Valid Unit
             Log Repair
             Continue Response Build
  ```

* **Implementation Notes**:

  * This subprocess should be handled by `LessonPathProgressRepairService`.
  * Repair should happen before computing statuses.
  * Repair should be conservative and safe.
  * Admin lesson structure updates must invalidate the lesson path cache.
  * For MVP, repair is acceptable.
  * For a more robust future system, introduce lesson versioning.
  * If lesson versioning is added, progress should point to a specific `lesson_version_id`.

---

### Embedded use cases

| ID    | Name                                                   | Actor   | Preconditions                                  | Main result                                                   |
| ----- | ------------------------------------------------------ | ------- | ---------------------------------------------- | ------------------------------------------------------------- |
| UC-01 | Retrieve learner lesson path data                      | Learner | Authenticated, lesson exists                   | Full lesson path returned with computed learner progress      |
| UC-02 | Complete unit and recalculate progress                 | Learner | Requested unit is current or already completed | Progress advances or returns idempotent success               |
| UC-03 | Trigger side effects after unit completion             | System  | A new unit completion was committed            | XP, streak, achievements, review, and analytics are processed |
| UC-04 | Repair invalid progress after lesson structure changes | System  | Stored progress pointer is invalid             | Progress is repaired and safe path response is returned       |

 

---

## 4. Proposed Implementation Solution

### Recommended technical direction

The feature should be implemented as a read model builder:

```css
Cached Lesson Structure
+
Learner Lesson Progress
+
Computed Status Resolver
=
Learner Lesson Path Response
```

The system should not store per-unit progress rows at this stage because the lesson path is strictly linear.

The system should store only the minimum learner progress state and compute all derived fields at response time.

---

### Expected architecture

Suggested files:

```css
app/Actions/LessonPath/LoadLearnerLessonPathAction.php
app/Actions/LessonProgress/CompleteLessonUnitAction.php

app/Services/LessonPath/LessonStructureCacheService.php
app/Services/LessonPath/LessonPathStatusResolver.php
app/Services/LessonPath/LessonPathProgressRepairService.php
app/Services/LessonProgress/LearnerLessonProgressService.php

app/DTOs/LessonPath/LearnerLessonPathContext.php
app/DTOs/LessonPath/LearnerLessonPathData.php
app/DTOs/LessonProgress/CompleteLessonUnitData.php

app/Events/LessonUnitCompleted.php

app/Listeners/LessonProgress/AwardXpForLessonUnitCompletedListener.php
app/Listeners/LessonProgress/UpdateDailyGoalProgressListener.php
app/Listeners/LessonProgress/UpdateStreakListener.php
app/Listeners/LessonProgress/CheckAchievementsListener.php
app/Listeners/LessonProgress/PrepareReviewItemsListener.php
app/Listeners/LessonProgress/TrackLearningAnalyticsListener.php

app/Http/Controllers/Api/LearnerLessonPathController.php
app/Http/Controllers/Api/LearnerLessonProgressController.php

app/Http/Resources/LessonPath/LearnerLessonPathResource.php
```

Optional pipeline for loading lesson path:

```css
LoadLearnerLessonPathAction
  -> ResolveLessonPathContextPipe
  -> AuthorizeLessonAccessPipe
  -> LoadCachedLessonStructurePipe
  -> EnsureLearnerLessonProgressPipe
  -> RepairInvalidProgressPipe
  -> ApplyLearnerProgressToPathPipe
  -> BuildLearnerLessonPathResponsePipe
```

---

### Required existing components

```css
Lesson
Part
Step
Unit
Authenticated User
Lesson access rules
Lesson content ordering
Cache service
```

---

### Suggested data flow

#### Load path

```css
Client
  -> GET /api/lessons/{lesson}/path
  -> Controller
  -> LoadLearnerLessonPathAction
  -> LoadCachedLessonStructurePipe
  -> EnsureLearnerLessonProgressPipe
  -> LessonPathStatusResolver
  -> LearnerLessonPathResource
  -> Response
```

#### Complete unit

```css
Client
  -> POST /api/lessons/{lesson}/units/{unit}/complete
  -> Controller
  -> CompleteLessonUnitAction
  -> DB transaction + lock progress row
  -> Update progress synchronously
  -> Commit
  -> Fire LessonUnitCompleted event
  -> Response
```

---

### Important constraints

* This implementation assumes a strictly linear unit order.
* The learner cannot skip units.
* The learner progresses one unit at a time.
* `current_unit_id` is the only stored pointer.
* `current_part_id` and `current_step_id` must be computed from the lesson structure.
* `total_units_count` and `progress_percent` must be computed from the loaded structure.
* GET progress creation must be race-safe.
* Unit completion must be idempotent.
* Side effects must be handled via domain events/listeners.

---

### Design intent / notes

* Avoid storing derived fields in the progress table.
* Avoid per-unit progress rows for MVP.
* Keep frontend simple by returning UI-ready status fields.
* Keep progress update reliable by making it synchronous.
* Keep side effects decoupled using events.
* Prepare for future lesson versioning without implementing it immediately.

## 5. Diagrams

### Load path sequence

```css
Client
  -> LearnerLessonPathController@show
  -> LoadLearnerLessonPathAction
  -> LessonStructureCacheService@getLessonPath(lesson)
  -> LearnerLessonProgressService@createOrFetchSafely(user, lesson, firstUnit)
  -> LessonPathProgressRepairService@repairIfNeeded(progress, structure)
  -> LessonPathStatusResolver@resolve(structure, progress)
  -> LearnerLessonPathResource
  -> Client
```

### Complete unit sequence

```css
Client
  -> LearnerLessonProgressController@completeUnit
  -> CompleteLessonUnitAction
  -> LoadCachedLessonStructure
  -> BeginTransaction
  -> LockLearnerLessonProgressRow
  -> ValidateUnitBelongsToLesson
  -> CompareRequestedUnitWithCurrentUnit
  -> AdvanceProgress OR ReturnIdempotentSuccess OR RejectSkip
  -> CommitTransaction
  -> Fire LessonUnitCompleted
  -> Client
```

### Events / async

```css
LessonUnitCompleted
  -> Award XP
  -> Update streak
  -> Update daily goal
  -> Check achievements
  -> Prepare review items
  -> Track analytics
```

## 6. API Design

| Method | Endpoint                                      | Action                                     | Request               | Response                           |
| ------ | --------------------------------------------- | ------------------------------------------ | --------------------- | ---------------------------------- |
| GET    | `/api/lessons/{lesson}/path`                  | Load learner lesson path                   | Authenticated request | Lesson path with computed progress |
| POST   | `/api/lessons/{lesson}/units/{unit}/complete` | Complete current unit and advance progress | Optional metadata     | Updated progress / next action     |

---

### GET `/api/lessons/{lesson}/path`

#### Purpose

Return the full lesson path enriched with learner progress.

#### Behavior

* Loads cached lesson structure.
* Ensures progress row exists.
* Computes part, step, and unit statuses.
* Returns current unit and next action.

#### Response example

```css
{
  "data": {
    "lesson": {
      "id": 1,
      "title": "Lesson 1",
      "description": "Basic greetings and introductions",

      "status": "in_progress",
      "progress_percent": 40,

      "completed_units_count": 4,
      "total_units_count": 10,
      "remaining_units_count": 6,

      "current_part_id": 2,
      "current_step_id": 5,
      "current_unit_id": 18,
      "last_completed_unit_id": 17,

      "started_at": "2026-05-30T10:00:00Z",
      "completed_at": null,
      "last_accessed_at": "2026-05-30T10:20:00Z"
    },
    "parts": [
      {
        "id": 1,
        "name": "Part 1",
        "description": "Start learning the basics",
        "sort_order": 1,

        "status": "completed",
        "is_locked": false,
        "is_current": false,
        "is_completed": true,

        "progress_percent": 100,
        "completed_units_count": 3,
        "total_units_count": 3,
        "remaining_units_count": 0,

        "steps": [
          {
            "id": 10,
            "name": "Introduction",
            "description": "Learn the first concepts",
            "type": "intro",
            "sort_order": 1,

            "status": "completed",
            "is_locked": false,
            "is_current": false,
            "is_completed": true,

            "progress_percent": 100,
            "completed_units_count": 3,
            "total_units_count": 3,
            "remaining_units_count": 0,

            "units": [
              {
                "id": 100,
                "title": "Welcome Unit",
                "description": "Start your lesson",
                "template_id": 5,
                "type": "teaching",
                "sort_order": 1,

                "status": "completed",
                "is_locked": false,
                "is_current": false,
                "is_completed": true
              }
            ]
          }
        ]
      },
      {
        "id": 2,
        "name": "Part 2",
        "description": "Practice and continue",
        "sort_order": 2,

        "status": "in_progress",
        "is_locked": false,
        "is_current": true,
        "is_completed": false,

        "progress_percent": 33,
        "completed_units_count": 1,
        "total_units_count": 3,
        "remaining_units_count": 2,

        "steps": [
          {
            "id": 20,
            "name": "Vocabulary",
            "description": "Learn useful words",
            "type": "vocabulary",
            "sort_order": 1,

            "status": "in_progress",
            "is_locked": false,
            "is_current": true,
            "is_completed": false,

            "progress_percent": 33,
            "completed_units_count": 1,
            "total_units_count": 3,
            "remaining_units_count": 2,

            "units": [
              {
                "id": 200,
                "title": "Vocabulary Unit 1",
                "template_id": 7,
                "type": "question",
                "sort_order": 1,

                "status": "completed",
                "is_locked": false,
                "is_current": false,
                "is_completed": true
              },
              {
                "id": 201,
                "title": "Vocabulary Unit 2",
                "template_id": 7,
                "type": "question",
                "sort_order": 2,

                "status": "current",
                "is_locked": false,
                "is_current": true,
                "is_completed": false
              },
              {
                "id": 202,
                "title": "Vocabulary Unit 3",
                "template_id": 7,
                "type": "question",
                "sort_order": 3,

                "status": "locked",
                "is_locked": true,
                "is_current": false,
                "is_completed": false
              }
            ]
          }
        ]
      }
    ],
    "next_action": {
      "type": "continue_unit",
      "label": "Continue Lesson",
      "part_id": 2,
      "step_id": 20,
      "unit_id": 201
    }
  }
}
```

---

### POST `/api/lessons/{lesson}/units/{unit}/complete`

#### Purpose

Mark the current unit as completed and advance learner progress.

#### Request example

```css
{
  "metadata": {
    "duration_seconds": 120,
    "source": "mobile"
  }
}
```

#### Success response example

```css
{
  "data": {
    "lesson": {
      "id": 1,
      "status": "in_progress",
      "progress_percent": 50,
      "current_unit_id": 202,
      "last_completed_unit_id": 201
    },
    "next_action": {
      "type": "continue_unit",
      "unit_id": 202
    }
  }
}
```

#### Idempotent success response example

If the user retries completing an already-completed unit:

```css
{
  "data": {
    "message": "Unit already completed.",
    "lesson": {
      "id": 1,
      "status": "in_progress",
      "current_unit_id": 202,
      "last_completed_unit_id": 201
    }
  }
}
```

#### Error response example

If the user tries to skip ahead:

```css
{
  "message": "This unit is locked and cannot be completed yet.",
  "errors": {
    "unit": ["The requested unit is ahead of the current learning position."]
  }
}
```

## 7. Entity Relations

| ID     | Relationship                                                        |
| ------ | ------------------------------------------------------------------- |
| ENT-01 | `Lesson` hasMany `Part`                                             |
| ENT-02 | `Part` hasMany `Step`                                               |
| ENT-03 | `Step` hasMany `Unit`                                               |
| ENT-04 | `User` hasMany `LearnerLessonProgress`                              |
| ENT-05 | `Lesson` hasMany `LearnerLessonProgress`                            |
| ENT-06 | `LearnerLessonProgress` belongsTo `User`                            |
| ENT-07 | `LearnerLessonProgress` belongsTo `Lesson`                          |
| ENT-08 | `LearnerLessonProgress.current_unit_id` references `Unit.id`        |
| ENT-09 | `LearnerLessonProgress.last_completed_unit_id` references `Unit.id` |

## 8. Database Design

### New table: `learner_lesson_progresses`

| Field                     | Type          | Nullable | Description                                   |
| ------------------------- | ------------- | -------- | --------------------------------------------- |
| id                        | bigint / uuid | no       | Primary key                                   |
| user\_id                  | foreignId     | no       | Learner                                       |
| lesson\_id                | foreignId     | no       | Lesson                                        |
| status                    | enum/string   | no       | `not_started`, `in_progress`, `completed`     |
| current\_unit\_id         | foreignId     | yes      | Current active unit                           |
| last\_completed\_unit\_id | foreignId     | yes      | Last completed unit                           |
| started\_at               | timestamp     | yes      | Set when learner actually starts learning     |
| completed\_at             | timestamp     | yes      | Set when lesson is completed                  |
| last\_accessed\_at        | timestamp     | yes      | Updated when learner opens path or progresses |
| created\_at               | timestamp     | no       | Laravel timestamp                             |
| updated\_at               | timestamp     | no       | Laravel timestamp                             |

---

### Fields intentionally not stored

Do not store these fields in the progress table:

```css
total_units_count
completed_units_count
remaining_units_count
progress_percent
current_part_id
current_step_id
```

Reason:

These fields are derived from the lesson structure and `current_unit_id`. Storing them creates stale data risk if the lesson structure changes.

They must be computed at response time.

---

### Indexes

| Index                            | Purpose                                 |
| -------------------------------- | --------------------------------------- |
| unique(user\_id, lesson\_id)     | One progress row per learner per lesson |
| index(user\_id, status)          | Query learner active/completed lessons  |
| index(lesson\_id)                | Lesson analytics / admin reporting      |
| index(current\_unit\_id)         | Optional lookup/debugging               |
| index(last\_completed\_unit\_id) | Optional lookup/debugging               |

---

### Enum values

`learner_lesson_progresses.status`

```css
not_started
in_progress
completed
```

Recommended enum:

```php
LearnerLessonProgressStatusEnum
```

---

### Optional future field

For future lesson versioning:

```css
lesson_version_id
```

This is not required for MVP but recommended before allowing major lesson structure edits after publishing.

## 9. Business Rules

| ID    | Rule                                                                                                         |
| ----- | ------------------------------------------------------------------------------------------------------------ |
| BR-01 | Only authenticated learners can load their own lesson path.                                                  |
| BR-02 | Lesson path structure is loaded from cached lesson content whenever possible.                                |
| BR-03 | If progress does not exist, it must be created safely and idempotently.                                      |
| BR-04 | Each learner can have only one progress row per lesson.                                                      |
| BR-05 | The lesson path is strictly linear in the MVP.                                                               |
| BR-06 | Learners cannot skip locked units.                                                                           |
| BR-07 | Units before the current unit are computed as completed.                                                     |
| BR-08 | Units after the current unit are computed as locked.                                                         |
| BR-09 | `current_part_id` and `current_step_id` must be computed from `current_unit_id`.                             |
| BR-10 | `total_units_count` and `progress_percent` must be computed from lesson structure.                           |
| BR-11 | Completing the current unit advances the learner to the next unit.                                           |
| BR-12 | Completing the final unit marks the lesson as completed.                                                     |
| BR-13 | Completing an already-completed unit must return idempotent success.                                         |
| BR-14 | Attempting to complete a future locked unit must return a 4xx error.                                         |
| BR-15 | Core progress update must be synchronous.                                                                    |
| BR-16 | XP, streak, achievements, review preparation, and analytics must be handled through domain events/listeners. |
| BR-17 | If `current_unit_id` is not found in the lesson structure, the system must repair or safely reset progress.  |
| BR-18 | Admin updates to lesson structure must invalidate the lesson path cache.                                     |

## 10. Permission Matrix

| Actor                 | Allowed                                         | Restrictions                                                      |
| --------------------- | ----------------------------------------------- | ----------------------------------------------------------------- |
| Authenticated learner | Load own lesson path; complete own current unit | Cannot access or mutate another learner’s progress                |
| Guest                 | Not allowed                                     | Must authenticate first                                           |
| Admin                 | Manage lesson structure through admin panel     | Admin changes must invalidate cache                               |
| System/listeners      | React to `LessonUnitCompleted` event            | Must not directly change core progress unless explicitly designed |

## 11. Assumptions & Constraints

### Assumptions

* A-01: Lesson content follows this hierarchy:

  ```css
  Lesson -> Parts -> Steps -> Units
  ```

* A-02: The lesson path is strictly linear.

* A-03: The learner must complete units one by one.

* A-04: The frontend should receive UI-ready statuses and should not implement core path progression logic.

* A-05: Lesson structure changes are rare and mostly happen through the admin panel.

* A-06: Lesson content can be cached because it does not change frequently.

* A-07: The progress row stores only the learner’s pointer, not the full unit progress history.

---

### Constraints

* C-01: This MVP does not support optional units.
* C-02: This MVP does not support branching lesson paths.
* C-03: This MVP does not support skipping units.
* C-04: This MVP does not require `user_unit_progresses`.
* C-05: If detailed per-unit analytics, attempts, scores, or time tracking are required later, a separate table such as `learner_unit_attempts` or `learner_unit_completions` may be introduced.
* C-06: `GET /api/lessons/{lesson}/path` may create progress, but it must be idempotent and race-safe.
* C-07: `POST /api/lessons/{lesson}/units/{unit}/complete` must be idempotent for already-completed units.
* C-08: Cache invalidation is required when lesson structure changes.
* C-09: Domain events must be fired after the DB transaction commits.

---

### Code note to include in resolver

```php
// NOTE: This resolver assumes a strictly linear unit order.
// Unit status is computed by comparing each unit's order with current_unit_id.
// If optional units, branching paths, shortcuts, or non-linear progression
// are introduced later, this implementation must be replaced with a
// per-unit progress model or another graph-aware resolver.
```

## 12. Testing

### Unit tests

* `LessonPathStatusResolver` computes unit statuses correctly.
* Units before current unit are completed.
* Current unit is marked as current.
* Units after current unit are locked.
* Step progress is computed from its units.
* Part progress is computed from its steps/units.
* Lesson progress percent is computed from structure.
* `current_part_id` and `current_step_id` are derived from `current_unit_id`.
* Completed lesson marks all units as completed.
* Invalid `current_unit_id` triggers repair logic.

---

### Feature tests

* `GET /api/lessons/{lesson}/path` returns lesson structure with parts, steps, and units. all returned data should tests in one test
* First path load creates learner progress if missing.
* Progress creation is idempotent.
* Progress creation is race-safe under duplicate requests.
* Existing progress is reused on later path loads.
* Response includes computed lesson progress.
* Response includes computed part statuses.
* Response includes computed step statuses.
* Response includes computed unit statuses.
* `POST /api/lessons/{lesson}/units/{unit}/complete` advances from current unit to next unit.
* Completing the final unit marks lesson as completed.
* Retrying completion for an already-completed unit returns 200 success.
* Attempting to complete a locked future unit returns validation/authorization error.
* `LessonUnitCompleted` event is fired after successful completion.
* Side-effect listeners do not run before transaction commit.

---

### Edge cases

* Lesson has no parts.
* Part has no steps.
* Step has no units.
* Lesson has only one unit.
* Current unit is deleted by admin.
* Last completed unit is deleted by admin.
* Lesson structure cache is stale.
* User opens path from two devices at the same time.
* User retries complete-unit request after network failure.
* User attempts to complete a unit from another lesson.
* User attempts to complete a future locked unit.
* User opens a completed lesson.

---

### Regression tests

* Existing lesson loading remains unaffected.
* Existing content admin flow remains unaffected.
* Existing authentication rules remain unaffected.
* Existing XP/streak/achievement systems continue receiving completion events.
* Lesson path cache invalidation works after admin structure updates.

---

```css
{
  "feature_id": "learner-lesson-path",
  "feature_name": "Learner Lesson Path",
  "domain": "Learn / Lesson Progress",
  "parent_module": "Learn",
  "priority": "High",
  "sections_present": ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12"],
  "business_rule_ids": [
    "BR-01",
    "BR-02",
    "BR-03",
    "BR-04",
    "BR-05",
    "BR-06",
    "BR-07",
    "BR-08",
    "BR-09",
    "BR-10",
    "BR-11",
    "BR-12",
    "BR-13",
    "BR-14",
    "BR-15",
    "BR-16",
    "BR-17",
    "BR-18"
  ],
  "api_endpoints": [
    "GET /api/lessons/{lesson}/path",
    "POST /api/lessons/{lesson}/units/{unit}/complete"
  ],
  "main_tables": [
    "lessons",
    "parts",
    "steps",
    "units",
    "learner_lesson_progresses"
  ],
  "explicitly_excluded_for_mvp": [
    "user_unit_progresses",
    "non_linear_path",
    "branching_path",
    "optional_units"
  ]
}
```