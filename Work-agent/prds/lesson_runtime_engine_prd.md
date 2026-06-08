---

artifact\_version: "1.0"
artifact\_type: "prd-normalized"
schema\_profile: "prd-template"
feature\_id: "lesson-runtime-engine"
feature\_name: "Lesson Runtime Engine"
pipeline\_state: "DRAFT"
source\_prd: "generated-from-product-discussion"
generated\_at: "2026-06-03T00:00:00Z"
gaps:

* "This PRD assumes the Learner Lesson Path read model already exists and returns cached lesson structure enriched with computed learner progress."
* "The core runtime flow should use Action Orchestrator + State Machine + Strategy Pattern + Domain Events, not Pipeline for the main engine."
* "The implementation assumes a strictly linear unit order. If optional units, branching paths, or shortcuts are introduced later, the state machine and milestone resolver must be redesigned."
* "Correct attempts are not stored by default for normal practice units. Detailed attempt persistence is controlled by UnitRuntimePolicy.attempt\_storage\_policy."

---

# Lesson Runtime Engine

## 1. Configuration

| Field                       | Value                                                                                                                                                  |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Type                        | `CORE`                                                                                                                                                 |
| Parent Module               | Learn                                                                                                                                                  |
| Trigger Point               | Learner interacts with a lesson unit after opening it from the lesson path and click on items                                                          |
| Domain                      | Learn / Lesson Runtime / Progress Engine                                                                                                               |
| Primary Actors              | Authenticated learner                                                                                                                                  |
| Related Actors              | Admin/content manager, AI tutor service, Gamification, Review/Leitner, Analytics                                                                       |
| Priority                    | `CRITICAL`                                                                                                                                             |
| Dependencies                | Learner Lesson Path read model, cached lesson structure, learner lesson progress, unit templates, runtime policies, answer evaluators, domain events   |
| Related Existing Components | `Lesson`, `Part`, `Step`, `Unit`, `LearnerLessonProgress`, `LessonStructureDTO`, `FlattenedUnitDTO`, cached lesson path, mobile unit template renderer |

## 2. Overall Description

### Feature name and purpose

* **Feature Name**: Lesson Runtime Engine
* **Purpose**: Handle the learner’s real interaction with lesson units, including answer submission, manual continue, runtime policy validation, answer evaluation, progress transition, milestone detection, and domain event emission.

The existing lesson path system is responsible for showing the learner where they are in a lesson.

The Lesson Runtime Engine is responsible for what happens after the learner enters a unit and interacts with it.

The lesson content hierarchy is:

```css
Lesson
  -> Parts
      -> Steps
          -> Units
```

The learner path is loaded from cache and enriched with learner progress. The frontend uses this data to open a unit and render the correct template. However, the backend must remain the source of truth for:

```css
- access validation
- runtime policy validation
- answer evaluation
- progress transition
- milestone detection
- domain events
- reward/review/analytics side effects
```

### User journey summary

1. The learner opens the lesson path screen.
2. The frontend reads cached path data from its local store.
3. The learner taps a current or completed unit.
4. The frontend renders the unit UI using `unit.type` and `unit.template_id`.
5. The learner interacts with the unit: submits an answer, clicks continue, requests hint/AI help, or submits feedback.
6. For answer/continue interactions, the frontend sends the interaction payload to the backend.
7. The backend validates access, resolves runtime policy, evaluates the answer if needed, and advances progress only if allowed.
8. The backend detects whether a unit, step, part, or lesson was completed.
9. The backend emits domain events after transaction commit.
10. The frontend receives feedback, explanation, progress transition result, milestones, and next action.

### Overall textual flow chart

```css
Learner opens lesson path
  -> Frontend reads cached learner lesson path
  -> Learner taps a unit
  -> Frontend checks cached unit status
      -> locked: show locked message
      -> completed: open in review mode
      -> current: open in learning mode
  -> Frontend renders UI based on unit template
  -> Learner interacts with unit
      -> submit answer
      -> continue
      -> request AI help
      -> submit feedback
  -> Backend validates and processes interaction
  -> Backend returns evaluation/progress result
  -> Frontend shows success/wrong feedback and next action
```

### Sub-process flow chart

* **3.1** Frontend opens and renders a unit from cached path data
* **3.2** Submit unit interaction
* **3.3** Resolve runtime policy and validate interaction
* **3.4** Evaluate answer and return feedback
* **3.5** Advance progress using state machine
* **3.6** Detect milestones after progress transition
* **3.7** Trigger side effects using domain events
* **3.8** Request AI help
* **3.9** Submit unit feedback

### Subprocesses

#### 3.1 Frontend opens and renders a unit from cached path data

* **Goal**: Allow the learner to open a unit without calling the backend again just for navigation/rendering.

* **Detailed Steps**:

  1. The frontend reads the cached learner lesson path from its local store.
  2. The learner taps a part, step, or unit card.
  3. The frontend checks the computed status from cached path data.
  4. If the target is locked, the frontend shows a locked message.
  5. If the target is completed, the frontend opens the unit in review mode.
  6. If the target is current/available, the frontend opens the unit in learning mode.
  7. The frontend resolves the target unit by `unit_id`.
  8. The frontend stores the selected unit in an `activeUnit` state.
  9. The frontend renders the correct UI component based on `unit.type` and `unit.template_id`.

* **Flowchart**:

  ```css
  ReadCachedPath
    -> UserTapsNode
    -> CheckCachedStatus
        -> Locked: ShowLockedMessage
        -> Completed: OpenReviewMode
        -> Current: OpenLearningMode
    -> ResolveUnitById
    -> SetActiveUnit
    -> RenderTemplateUI
  ```

* **Implementation notes**:

  * Frontend owns rendering and local UX.
  * Backend owns access validation and progress transition.
  * Frontend cached status is for UX only and must not be trusted by backend.

#### 3.2 Submit unit interaction

* **Goal**: Process learner interactions that may require answer evaluation and/or progress transition.

* **Endpoint**:

  ```css
  POST /api/lessons/{lesson}/units/{unit}/interactions
  ```

* **Interaction types**:

  ```css
  submit_answer
  continue
  ```

* **Detailed Steps**:

  1. Frontend builds a template-specific `answer_payload`.
  2. Frontend sends the interaction request to backend.
  3. Backend builds `UnitInteractionData` from the validated request.
  4. Backend loads cached lesson structure and lesson path index.
  5. Backend starts a database transaction.
  6. Backend locks the learner progress row using `lockForUpdate`.
  7. Backend resolves runtime mode.
  8. Backend validates access and eligibility.
  9. Backend resolves effective runtime policy.
  10. Backend validates interaction against policy.
  11. Backend evaluates the answer if needed.
  12. Backend records the interaction/mistake depending on storage policy and evaluation result.
  13. Backend advances progress only if the interaction is successful and policy allows transition.
  14. Backend detects milestones if progress changed.
  15. Backend commits the transaction.
  16. Backend fires events after commit.
  17. Backend returns `UnitInteractionResultDTO`.

#### 3.3 Resolve runtime policy and validate interaction

* **Goal**: Determine the effective behavior of the unit in the current runtime context.

* **Policy sources**:

  ```css
  Template Default Policy
  +
  Unit Override Policy
  +
  Runtime Context
  =
  Effective Runtime Policy
  ```

* **Policy fields**:

  ```css
  needs_answer
  evaluation_mode
  completion_mode
  hints_allowed
  ai_help_allowed
  feedback_enabled
  progress_transition_allowed
  correct_answer_visible
  passing_score
  time_limit_seconds
  max_attempts
  attempt_storage_policy
  ```

* **Runtime modes**:

  ```css
  learning
  review
  locked
  completed_lesson_review
  ```

* **Validation examples**:

  ```css
  If policy.needs_answer is true:
      answer_payload must exist.

  If policy.hints_allowed is false:
      used_hint must be false.

  If policy.ai_help_allowed is false:
      used_ai_help must be false.

  If policy.time_limit_seconds exists:
      duration_seconds must be within the limit.

  If runtime mode is review:
      progress_transition_allowed must be false.

  If runtime mode is locked:
      interaction must be rejected.
  ```

#### 3.4 Evaluate answer and return feedback

* **Goal**: Evaluate the learner’s submitted answer when the unit requires answer evaluation.

* **Evaluation modes**:

  ```css
  none
  server_evaluated
  ai_evaluated
  ```

* **Evaluator strategy**:

  ```css
  UnitEvaluatorRegistry
    -> MultipleChoiceEvaluator
    -> FillBlankEvaluator
    -> SpeakingEvaluator
    -> ListeningEvaluator
    -> TeachingUnitEvaluator
    -> ConversationEvaluator
  ```

* **Evaluator output**:

  ```css
  UnitEvaluationResultDTO
  - is_correct
  - score
  - feedback_type
  - explanation
  - wrong_parts
  - correct_answer_payload
  - metadata
  ```

* **Wrong answer behavior**:

  ```css
  If answer is wrong:
      Record wrong attempt or mistake if configured.
      Do not run ProgressStateMachine.
      Do not resolve completion milestones.
      Return wrong feedback and explanation.
  ```

* **Correct answer behavior**:

  ```css
  If answer is correct:
      Continue to progress transition if policy allows.
  ```

#### 3.5 Advance progress using state machine

* **Goal**: Move the learner from the completed unit to the next unit when allowed.

* **Component**:

  ```css
  LessonProgressStateMachine
  ```

* **Responsibility**:
  The state machine only handles progress transition. It must not:

  ```css
  - evaluate answers
  - record mistakes
  - award XP
  - update streaks
  - check achievements
  - prepare review items
  ```

* **Next unit resolution rule**:
  The system must always resolve the next unit from the flattened lesson unit order.

  ```css
  completed_unit_index = unit_index_by_id[completed_unit_id]
  next_unit = flattened_units[completed_unit_index + 1]
  ```

* **If next unit exists**:

  ```css
  status = in_progress
  last_completed_unit_id = completed_unit_id
  current_unit_id = next_unit.id
  started_at = started_at if already set, otherwise now
  last_accessed_at = now
  ```

* **If next unit does not exist**:

  ```css
  status = completed
  last_completed_unit_id = completed_unit_id
  current_unit_id = null
  completed_at = now
  last_accessed_at = now
  ```

* **No-progress cases**:

  ```css
  Review mode:
      return review_no_progress

  Already completed retry:
      return already_completed_no_op

  Locked unit:
      reject

  Policy does not allow transition:
      return no_progress
  ```

#### 3.6 Detect milestones after progress transition

* **Goal**: Detect whether completing the unit also completed a step, part, or entire lesson.

* **Component**:

  ```css
  LessonMilestoneResolver
  ```

* **Run condition**:

  ```css
  Run only if transition.progress_changed = true.
  ```

* **Rules**:

  ```css
  Unit completed:
      true if progress actually advanced.

  Step completed:
      completed_unit_index == step_range.end_index

  Part completed:
      completed_unit_index == part_range.end_index

  Lesson completed:
      next_unit is null
  ```

* **Output**:

  ```css
  MilestoneResultDTO
  - unit_completed
  - completed_step_id
  - completed_part_id
  - lesson_completed
  ```

* **Event order**:

  ```css
  LessonUnitCompleted
  LessonStepCompleted
  LessonPartCompleted
  LessonCompleted
  ```

#### 3.7 Trigger side effects using domain events

* **Goal**: Keep the runtime engine extensible and decoupled from side-effect systems.

* **Core writes inside transaction**:

  ```css
  - progress update
  - wrong attempt/mistake record if needed
  - summary stats update if needed
  ```

* **Side effects through events/listeners**:

  ```css
  - XP
  - streaks
  - daily goal
  - achievements
  - review/Leitner preparation
  - analytics
  - notifications
  ```

* **Events**:

  ```css
  LessonUnitAnswerEvaluated
  LessonUnitCompleted
  LessonStepCompleted
  LessonPartCompleted
  LessonCompleted
  MistakeRecorded
  HintUsed
  AiHelpUsed
  UnitFeedbackSubmitted
  ```

* **Important rule**:
  Events must be fired after the database transaction commits.

#### 3.8 Request AI help

* **Goal**: Allow the learner to ask AI for help inside a unit.

* **Endpoint**:

  ```css
  POST /api/lessons/{lesson}/units/{unit}/ai-help
  ```

* **Detailed Steps**:

  1. Load lesson structure and learner progress.
  2. Resolve runtime mode.
  3. Validate access.
  4. Resolve effective runtime policy.
  5. Validate `ai_help_allowed`.
  6. Build AI context from lesson, unit, user, and request.
  7. Call AI service.
  8. Store AI help log if needed.
  9. Fire `AiHelpUsed` event.
  10. Return AI help response.

* **Important rule**: AI help must not advance learner progress.

#### 3.9 Submit unit feedback

* **Goal**: Let learners give feedback about a unit/question/content quality.

* **Endpoint**:

  ```css
  POST /api/lessons/{lesson}/units/{unit}/feedback
  ```

* **Feedback examples**:

  ```css
  liked
  disliked
  too_easy
  too_hard
  confusing
  wrong_answer
  bad_question
  ```

* **Detailed Steps**:

  1. Load lesson structure and learner progress.
  2. Resolve runtime mode.
  3. Validate access.
  4. Resolve runtime policy.
  5. Validate `feedback_enabled`.
  6. Store feedback.
  7. Fire `UnitFeedbackSubmitted` event.
  8. Return success.

* **Important rule**: Feedback submission must not advance learner progress.

### Embedded use cases

| ID    | Name                                     | Actor   | Preconditions                       | Main result                                                    |
| ----- | ---------------------------------------- | ------- | ----------------------------------- | -------------------------------------------------------------- |
| UC-01 | Open current unit from cached path       | Learner | Lesson path already loaded          | Unit rendered by frontend                                      |
| UC-02 | Submit correct answer                    | Learner | Unit is current and answer required | Answer evaluated and progress may advance                      |
| UC-03 | Submit wrong answer                      | Learner | Unit is current and answer required | Feedback returned, mistake recorded, progress does not advance |
| UC-04 | Continue teaching unit                   | Learner | Unit does not need answer           | Progress advances if policy allows                             |
| UC-05 | Review completed unit                    | Learner | Unit index is behind current unit   | Interaction allowed, no progress transition                    |
| UC-06 | Attempt locked unit                      | Learner | Unit index is ahead of current unit | Backend rejects interaction                                    |
| UC-07 | Complete final unit                      | Learner | Current unit is last unit in lesson | Lesson marked as completed                                     |
| UC-08 | Complete last unit of step               | Learner | Current unit is step end index      | `LessonStepCompleted` event emitted                            |
| UC-09 | Complete last unit of part               | Learner | Current unit is part end index      | `LessonPartCompleted` event emitted                            |
| UC-10 | Request AI help                          | Learner | AI help allowed by policy           | AI help response returned                                      |
| UC-11 | Submit feedback                          | Learner | Feedback enabled by policy          | Feedback stored                                                |
| UC-12 | Retry same request after network failure | Learner | Unit already completed              | Return idempotent success without duplicate events             |

## 4. Proposed Implementation Solution

### Recommended technical direction

The Lesson Runtime Engine should be implemented as:

```css
Action Orchestrator
+
Dedicated Services
+
Progress State Machine
+
Evaluator Strategy Pattern
+
Domain Events
```

The main core runtime flow should not be implemented as a Pipeline for MVP because it has sensitive state transitions, row locks, idempotency, branching, and after-commit events.

### Expected architecture

Suggested folder structure:

```css
Modules/Learn/
  Http/
    Controllers/
      LessonRuntimeController.php
      LessonAiHelpController.php
      LessonUnitFeedbackController.php

    Requests/
      LessonRuntime/
        SubmitUnitInteractionRequest.php
        RequestAiHelpRequest.php
        SubmitUnitFeedbackRequest.php

    Resources/
      LessonRuntime/
        UnitInteractionResultResource.php
        AiHelpResponseResource.php

  Core/
    LessonRuntime/
      Actions/
        SubmitUnitInteractionAction.php
        RequestAiHelpAction.php
        SubmitUnitFeedbackAction.php

      Access/
        LessonRuntimeAccessGuard.php

      Policies/
        UnitRuntimePolicyResolver.php
        UnitRuntimePolicyValidator.php

      Evaluators/
        UnitEvaluatorInterface.php
        UnitEvaluatorRegistry.php
        MultipleChoiceEvaluator.php
        FillBlankEvaluator.php
        TeachingUnitEvaluator.php
        SpeakingEvaluator.php
        ListeningEvaluator.php
        ConversationEvaluator.php

      Recorders/
        AttemptRecorder.php
        MistakeRecorder.php
        FeedbackRecorder.php
        AiHelpRecorder.php
        LessonRuntimeStatsRecorder.php

      StateMachines/
        LessonProgressStateMachine.php

      Milestones/
        LessonMilestoneResolver.php

      Services/
        LessonRuntimeEventFactory.php
        LessonRuntimeEventDispatcher.php

      DTOs/
        UnitInteractionData.php
        UnitRuntimePolicyDTO.php
        UnitEvaluationResultDTO.php
        ProgressTransitionResultDTO.php
        MilestoneResultDTO.php
        UnitInteractionResultDTO.php
        AiHelpRequestData.php
        AiHelpResultDTO.php
        UnitFeedbackData.php
        UnitFeedbackResultDTO.php

      Enums/
        RuntimeModeEnum.php
        EvaluationModeEnum.php
        CompletionModeEnum.php
        ProgressTransitionTypeEnum.php
        AttemptStoragePolicyEnum.php

      Events/
        LessonUnitAnswerEvaluated.php
        LessonUnitCompleted.php
        LessonStepCompleted.php
        LessonPartCompleted.php
        LessonCompleted.php
        MistakeRecorded.php
        HintUsed.php
        AiHelpUsed.php
        UnitFeedbackSubmitted.php
```

### Required existing components

```css
Lesson
Part
Step
Unit
LearnerLessonProgress
LessonStructureDTO
FlattenedUnitDTO
LessonStructureCacheService
Lesson path index:
  - flattened_units
  - unit_index_by_id
  - part_id_by_unit_id
  - step_id_by_unit_id
  - step_ranges
  - part_ranges
```

### Suggested data flow

#### Submit interaction

```css
Client
  -> POST /api/lessons/{lesson}/units/{unit}/interactions
  -> LessonRuntimeController
  -> SubmitUnitInteractionAction
  -> Load lesson structure/index
  -> Begin transaction
  -> Lock learner progress
  -> Resolve runtime mode
  -> AccessGuard
  -> PolicyResolver
  -> PolicyValidator
  -> EvaluatorRegistry
  -> Attempt/Mistake Recorder
  -> ProgressStateMachine
  -> MilestoneResolver
  -> EventFactory
  -> Commit
  -> Dispatch events after commit
  -> UnitInteractionResultResource
  -> Client
```

#### AI help

```css
Client
  -> POST /api/lessons/{lesson}/units/{unit}/ai-help
  -> LessonAiHelpController
  -> RequestAiHelpAction
  -> Policy validation
  -> AI context builder / AI service
  -> AiHelpRecorder
  -> AiHelpUsed event
  -> AiHelpResponseResource
```

#### Feedback

```css
Client
  -> POST /api/lessons/{lesson}/units/{unit}/feedback
  -> LessonUnitFeedbackController
  -> SubmitUnitFeedbackAction
  -> Policy validation
  -> FeedbackRecorder
  -> UnitFeedbackSubmitted event
  -> Success response
```

### Important constraints

* Frontend can render from cached lesson path data.
* Backend must validate all progress-affecting interactions.
* The engine assumes a strictly linear unit order.
* Next unit is resolved from flattened unit order.
* Wrong answers do not advance progress.
* Review interactions do not advance progress.
* Locked units are rejected.
* Correct attempts are not stored by default for normal practice.
* Wrong attempts/mistakes are stored for review and personalization.
* Exam/quiz attempts may store all attempts.
* Core progress update is synchronous.
* Side effects are event-driven.
* Events are fired after transaction commit.

### Design intent / notes

* Keep `SubmitUnitInteractionAction` as an orchestrator.
* Keep state transition inside `LessonProgressStateMachine`.
* Keep template evaluation inside strategy-based evaluators.
* Keep policy rules inside `UnitRuntimePolicyResolver` and `UnitRuntimePolicyValidator`.
* Keep milestone detection inside `LessonMilestoneResolver`.
* Keep side effects outside the engine using domain events/listeners.
* Avoid static helpers.
* Avoid storing derived progress fields unless required for analytics.

## 5. Diagrams

### Submit interaction sequence

```css
Client
  -> LessonRuntimeController@submit
  -> SubmitUnitInteractionAction
  -> LessonStructureCacheService@load
  -> DB Transaction
      -> LearnerLessonProgressRepository@lockForUserAndLesson
      -> RuntimeModeResolver@resolve
      -> LessonRuntimeAccessGuard@validate
      -> UnitRuntimePolicyResolver@resolve
      -> UnitRuntimePolicyValidator@validate
      -> UnitEvaluatorRegistry@evaluateIfNeeded
      -> AttemptRecorder@recordIfNeeded
      -> MistakeRecorder@recordIfNeeded
      -> LessonProgressStateMachine@advanceIfAllowed
      -> LessonMilestoneResolver@resolve
      -> LessonRuntimeEventFactory@makeEvents
  -> Commit
  -> LessonRuntimeEventDispatcher@dispatchAfterCommit
  -> UnitInteractionResultResource
  -> Client
```

### Progress transition

```css
Current unit completed
  -> completed_unit_index = unit_index_by_id[completed_unit_id]
  -> next_unit = flattened_units[completed_unit_index + 1]
      -> exists:
          status = in_progress
          current_unit_id = next_unit.id
          last_completed_unit_id = completed_unit_id
      -> missing:
          status = completed
          current_unit_id = null
          last_completed_unit_id = completed_unit_id
          completed_at = now
```

### Events / async

```css
LessonUnitAnswerEvaluated
  -> analytics listener

MistakeRecorded
  -> review/mistake bank listener

LessonUnitCompleted
  -> XP listener
  -> streak listener
  -> daily goal listener
  -> analytics listener
  -> review preparation listener

LessonStepCompleted
  -> step analytics / optional bonus listener

LessonPartCompleted
  -> part completion bonus / celebration listener

LessonCompleted
  -> lesson completion reward
  -> final analytics
  -> next lesson unlock if needed
```

## 6. API Design

| Method | Endpoint                                          | Action                                | Request                        | Response                        |
| ------ | ------------------------------------------------- | ------------------------------------- | ------------------------------ | ------------------------------- |
| POST   | `/api/lessons/{lesson}/units/{unit}/interactions` | Submit answer or continue interaction | `SubmitUnitInteractionRequest` | `UnitInteractionResultResource` |
| POST   | `/api/lessons/{lesson}/units/{unit}/ai-help`      | Request AI help for a unit            | `RequestAiHelpRequest`         | `AiHelpResponseResource`        |
| POST   | `/api/lessons/{lesson}/units/{unit}/feedback`     | Submit learner feedback for a unit    | `SubmitUnitFeedbackRequest`    | Success response                |

### POST `/api/lessons/{lesson}/units/{unit}/interactions`

#### Purpose

Process a learner interaction with a unit. This endpoint may evaluate an answer and may advance progress if the interaction is valid and policy allows it.

#### Request example: answer submission

```css
{
  "interaction_type": "submit_answer",
  "answer_payload": {
    "selected_option_id": 3
  },
  "interaction_context": {
    "used_hint": false,
    "used_ai_help": false,
    "duration_seconds": 42
  },
  "client_attempt_id": "client-generated-id-123"
}
```

#### Request example: teaching unit continue

```css
{
  "interaction_type": "continue",
  "answer_payload": null,
  "interaction_context": {
    "used_hint": false,
    "used_ai_help": false,
    "duration_seconds": 30
  },
  "client_attempt_id": "client-generated-id-456"
}
```

#### Success response example

```css
{
  "data": {
    "interaction": {
      "status": "correct",
      "feedback_type": "correct",
      "explanation": "Correct. We use 'go' with the subject 'I'.",
      "wrong_parts": []
    },
    "progress": {
      "transition_type": "advanced",
      "progress_changed": true,
      "current_unit_id": 202,
      "last_completed_unit_id": 201
    },
    "milestones": {
      "unit_completed": true,
      "completed_step_id": null,
      "completed_part_id": null,
      "lesson_completed": false
    },
    "next_action": {
      "type": "continue_unit",
      "unit_id": 202
    },
    "ui": {
      "show_success_effect": true,
      "show_wrong_effect": false,
      "show_step_completed_modal": false,
      "show_part_completed_modal": false,
      "show_lesson_completed_modal": false
    }
  }
}
```

#### Wrong answer response example

```css
{
  "data": {
    "interaction": {
      "status": "incorrect",
      "feedback_type": "incorrect",
      "explanation": "This answer is incorrect because the subject is 'I', so the verb should be 'go'.",
      "wrong_parts": [
        {
          "field": "blank_1",
          "user_answer": "goes",
          "expected": "go"
        }
      ]
    },
    "progress": {
      "transition_type": "no_progress",
      "progress_changed": false,
      "current_unit_id": 201,
      "last_completed_unit_id": 200
    },
    "milestones": {
      "unit_completed": false,
      "completed_step_id": null,
      "completed_part_id": null,
      "lesson_completed": false
    },
    "next_action": {
      "type": "retry_unit",
      "unit_id": 201
    },
    "ui": {
      "show_success_effect": false,
      "show_wrong_effect": true,
      "show_step_completed_modal": false,
      "show_part_completed_modal": false,
      "show_lesson_completed_modal": false
    }
  }
}
```

#### Locked unit error example

```css
{
  "message": "This unit is locked and cannot be accessed yet.",
  "errors": {
    "unit": [
      "The requested unit is ahead of the current learning position."
    ]
  }
}
```

### POST `/api/lessons/{lesson}/units/{unit}/ai-help`

#### Purpose

Ask AI for contextual help inside a unit.

#### Request example

```css
{
  "message": "I do not understand why this answer is wrong.",
  "selected_text": "I goes to school",
  "answer_payload": {
    "selected_option_id": 2
  },
  "metadata": {}
}
```

#### Response example

```css
{
  "data": {
    "message": "Look at the subject first. Since the subject is 'I', the verb should be 'go', not 'goes'.",
    "suggested_hint": "Check subject-verb agreement.",
    "metadata": {}
  }
}
```

### POST `/api/lessons/{lesson}/units/{unit}/feedback`

#### Purpose

Submit feedback about the unit/question/content.

#### Request example

```css
{
  "feedback_type": "confusing",
  "rating": 2,
  "comment": "The question explanation was not clear.",
  "metadata": {}
}
```

#### Response example

```css
{
  "message": "Feedback submitted successfully."
}
```

## 7. Entity Relations

| ID     | Relationship                                                         |
| ------ | -------------------------------------------------------------------- |
| ENT-01 | `Lesson` hasMany `Part`                                              |
| ENT-02 | `Part` hasMany `Step`                                                |
| ENT-03 | `Step` hasMany `Unit`                                                |
| ENT-04 | `User` hasMany `LearnerLessonProgress`                               |
| ENT-05 | `Lesson` hasMany `LearnerLessonProgress`                             |
| ENT-06 | `LearnerLessonProgress.current_unit_id` references `Unit.id`         |
| ENT-07 | `LearnerLessonProgress.last_completed_unit_id` references `Unit.id`  |
| ENT-08 | `User` hasMany `LearnerUnitAttempt` if attempts table is implemented |
| ENT-09 | `Unit` hasMany `LearnerUnitAttempt` if attempts table is implemented |
| ENT-10 | `User` hasMany `MistakeBankItem`                                     |
| ENT-11 | `Unit` may haveMany `MistakeBankItem` through source metadata        |
| ENT-12 | `User` hasMany `UnitFeedback` if feedback table is implemented       |
| ENT-13 | `User` hasMany `AiHelpLog` if AI help logging is implemented         |

## 8. Database Design

### Existing table: `learner_lesson_progresses`

This table remains the source of truth for the learner’s current lesson position.

| Field                     | Type        | Nullable | Description                               |
| ------------------------- | ----------- | -------- | ----------------------------------------- |
| id                        | bigint/uuid | no       | Primary key                               |
| user\_id                  | foreignId   | no       | Learner                                   |
| lesson\_id                | foreignId   | no       | Lesson                                    |
| status                    | enum/string | no       | `not_started`, `in_progress`, `completed` |
| current\_unit\_id         | foreignId   | yes      | Current active unit                       |
| last\_completed\_unit\_id | foreignId   | yes      | Last completed unit                       |
| started\_at               | timestamp   | yes      | Set when learner starts progress          |
| completed\_at             | timestamp   | yes      | Set when lesson is completed              |
| last\_accessed\_at        | timestamp   | yes      | Updated on runtime interactions           |
| created\_at               | timestamp   | no       | Laravel timestamp                         |
| updated\_at               | timestamp   | no       | Laravel timestamp                         |

### Optional table: `learner_unit_attempts`

This table should not be used as the source of truth for progress.

It stores important interaction history depending on `attempt_storage_policy`.

Default policy recommendation:

```css
Normal practice units:
  store wrong attempts only

Teaching units:
  store no detailed attempts

Exam / final quiz:
  store all attempts
```

| Field               | Type            | Nullable | Description                        |
| ------------------- | --------------- | -------- | ---------------------------------- |
| id                  | bigint/uuid     | no       | Primary key                        |
| user\_id            | foreignId       | no       | Learner                            |
| lesson\_id          | foreignId       | no       | Lesson                             |
| unit\_id            | foreignId       | no       | Unit                               |
| template\_id        | bigint/uuid     | yes      | Template used by unit              |
| runtime\_mode       | string/enum     | no       | `learning`, `review`, etc.         |
| interaction\_type   | string/enum     | no       | `submit_answer`, `continue`        |
| answer\_payload     | json            | yes      | Template-specific submitted answer |
| evaluation\_result  | json            | yes      | Evaluation result snapshot         |
| is\_correct         | boolean         | yes      | Whether answer was correct         |
| score               | decimal/integer | yes      | Optional score                     |
| used\_hint          | boolean         | no       | Whether hint was used              |
| used\_ai\_help      | boolean         | no       | Whether AI help was used           |
| duration\_seconds   | integer         | yes      | Time spent                         |
| client\_attempt\_id | string          | yes      | Client-generated idempotency key   |
| metadata            | json            | yes      | Extra context                      |
| created\_at         | timestamp       | no       | Laravel timestamp                  |
| updated\_at         | timestamp       | no       | Laravel timestamp                  |

### Existing or related table: `mistake_bank_items`

Wrong answers should be stored with enough detail to power review, Leitner, AI tutoring, and learner weakness detection.

Suggested fields if not already present:

| Field           | Type        | Nullable | Description                  |
| --------------- | ----------- | -------- | ---------------------------- |
| user\_id        | foreignId   | no       | Learner                      |
| lesson\_id      | foreignId   | yes      | Lesson context               |
| unit\_id        | foreignId   | yes      | Unit context                 |
| source\_type    | string      | no       | Example: `lesson_unit`       |
| source\_id      | bigint/uuid | yes      | Unit or attempt id           |
| wrong\_answer   | json/text   | yes      | Learner wrong answer         |
| correct\_answer | json/text   | yes      | Correct answer               |
| explanation     | text        | yes      | Why it is wrong              |
| mistake\_type   | string      | yes      | Grammar/vocab/listening/etc. |
| status          | string      | no       | unresolved/resolved          |
| metadata        | json        | yes      | Extra evaluator metadata     |
| created\_at     | timestamp   | no       | Timestamp                    |

### Optional table: `learner_unit_feedbacks`

| Field          | Type        | Nullable | Description                                 |
| -------------- | ----------- | -------- | ------------------------------------------- |
| id             | bigint/uuid | no       | Primary key                                 |
| user\_id       | foreignId   | no       | Learner                                     |
| lesson\_id     | foreignId   | no       | Lesson                                      |
| unit\_id       | foreignId   | no       | Unit                                        |
| feedback\_type | string      | no       | liked/disliked/confusing/wrong\_answer/etc. |
| rating         | integer     | yes      | 1-5 rating                                  |
| comment        | text        | yes      | User comment                                |
| metadata       | json        | yes      | Extra context                               |
| created\_at    | timestamp   | no       | Timestamp                                   |

### Optional table: `learner_ai_help_logs`

| Field             | Type        | Nullable | Description                 |
| ----------------- | ----------- | -------- | --------------------------- |
| id                | bigint/uuid | no       | Primary key                 |
| user\_id          | foreignId   | no       | Learner                     |
| lesson\_id        | foreignId   | no       | Lesson                      |
| unit\_id          | foreignId   | no       | Unit                        |
| request\_payload  | json        | yes      | User AI request context     |
| response\_payload | json        | yes      | AI response snapshot        |
| metadata          | json        | yes      | Provider/model/latency/etc. |
| created\_at       | timestamp   | no       | Timestamp                   |

## 9. Business Rules

| ID    | Rule                                                                                                |
| ----- | --------------------------------------------------------------------------------------------------- |
| BR-01 | Frontend may render unit UI from cached learner lesson path data.                                   |
| BR-02 | Backend must validate all interactions that can affect evaluation, progress, rewards, or unlocks.   |
| BR-03 | A learner cannot progress through a locked future unit.                                             |
| BR-04 | A learner can review previously completed units, but review interactions must not advance progress. |
| BR-05 | Runtime policy must be resolved from template defaults, unit overrides, and runtime context.        |
| BR-06 | Policy validation must run before evaluation and progress transition.                               |
| BR-07 | Unit evaluation must use evaluator strategy based on template type/id.                              |
| BR-08 | Wrong answers must not advance progress.                                                            |
| BR-09 | Wrong answers should be stored in mistake bank if the unit/policy requires it.                      |
| BR-10 | Correct attempts are not stored in detail by default for normal practice units.                     |
| BR-11 | Attempt storage is controlled by `attempt_storage_policy`.                                          |
| BR-12 | Progress transition must be handled by `LessonProgressStateMachine`.                                |
| BR-13 | The next unit must be resolved from the flattened lesson unit order.                                |
| BR-14 | Completing the final unit marks the lesson as completed.                                            |
| BR-15 | Milestone detection runs only when progress actually changed.                                       |
| BR-16 | Unit, step, part, and lesson completion events must not be duplicated on retry/no-op requests.      |
| BR-17 | Core progress writes must be synchronous and transactional.                                         |
| BR-18 | Domain events must be fired after transaction commit.                                               |
| BR-19 | AI help must not advance progress.                                                                  |
| BR-20 | Feedback submission must not advance progress.                                                      |
| BR-21 | Final exam units may disable hints and AI help through runtime policy.                              |
| BR-22 | Frontend answer correctness must not be trusted for rewards, progress, achievements, or unlocks.    |

## 10. Permission Matrix

| Actor                 | Allowed                                        | Restrictions                                                  |
| --------------------- | ---------------------------------------------- | ------------------------------------------------------------- |
| Authenticated learner | Interact with own accessible lesson units      | Cannot interact with another learner’s progress               |
| Authenticated learner | Review completed units                         | Review must not move progress                                 |
| Authenticated learner | Request AI help if policy allows               | AI help may be disabled for exams                             |
| Authenticated learner | Submit feedback if policy allows               | Feedback does not change progress                             |
| Guest                 | Not allowed                                    | Must authenticate                                             |
| Admin                 | Manage lesson/unit content through admin panel | Admin changes must follow cache/version/progress safety rules |
| System listeners      | React to runtime events                        | Must not mutate core progress unless explicitly designed      |

## 11. Assumptions & Constraints

### Assumptions

* A-01: The learner lesson path read model already exists.
* A-02: The frontend has cached lesson path data before opening a unit.
* A-03: Lesson content follows `Lesson -> Parts -> Steps -> Units`.
* A-04: The lesson path is strictly linear.
* A-05: The learner must complete current units one by one.
* A-06: Unit statuses such as locked/current/completed are computed, not stored per unit.
* A-07: The backend has access to a flattened lesson unit order.
* A-08: Runtime policies can be derived from template defaults, unit overrides, and runtime context.
* A-09: Answer payload schema differs per template.
* A-10: Side effect systems listen to events rather than being directly called by the runtime engine.

### Constraints

* C-01: No branching paths in MVP.
* C-02: No optional bonus units in MVP.
* C-03: No skipping locked future units.
* C-04: No per-unit progress table is required for core progress.
* C-05: Correct attempts are not persisted by default for normal practice.
* C-06: Detailed attempts may be stored for exams, wrong answers, or policy-specific analytics.
* C-07: Backend must not trust frontend-provided status, correctness, or unlock decisions.
* C-08: Events must fire after commit.
* C-09: Progress transition must use row locking to prevent concurrent advancement issues.
* C-10: `LessonProgressStateMachine` must not contain side-effect logic.

### Code note to include in state machine

```php
// NOTE: This state machine assumes a strictly linear unit order.
// The next unit is resolved from LessonStructureDTO::flattenedUnits.
// If optional units, branching paths, shortcuts, or non-linear progression
// are introduced later, this implementation must be redesigned.
```

## 12. Testing

### Unit tests

* `UnitRuntimePolicyResolver` returns correct policy for teaching units.
* `UnitRuntimePolicyResolver` disables hints in final exam context.
* `UnitRuntimePolicyValidator` rejects answerless payload when answer is required.
* `UnitRuntimePolicyValidator` rejects hint usage when hints are disabled.
* `UnitEvaluatorRegistry` resolves correct evaluator by template type/id.
* `MultipleChoiceEvaluator` returns correct/incorrect result.
* `FillBlankEvaluator` returns wrong parts.
* `LessonProgressStateMachine` advances to next flattened unit.
* `LessonProgressStateMachine` completes lesson when no next unit exists.
* `LessonProgressStateMachine` returns no-progress for review mode.
* `LessonMilestoneResolver` detects step completion.
* `LessonMilestoneResolver` detects part completion.
* `LessonMilestoneResolver` detects lesson completion.
* `AttemptRecorder` respects `wrong_only` policy.
* `AttemptRecorder` stores all attempts for exam policy.
* `MistakeRecorder` records wrong answer metadata.

### Feature tests

* Learner submits correct answer for current unit and progress advances.
* Learner submits wrong answer and progress does not advance.
* Learner clicks continue on teaching unit and progress advances.
* Learner reviews completed unit and progress does not advance.
* Learner attempts locked unit and receives error.
* Learner completes last unit of step and step completion event is emitted.
* Learner completes last unit of part and part completion event is emitted.
* Learner completes final lesson unit and lesson completion event is emitted.
* Retried already-completed request returns idempotent success without duplicate events.
* AI help is blocked when policy disables it.
* AI help succeeds when policy allows it.
* Feedback is stored when feedback is enabled.
* Feedback is blocked when feedback is disabled.
* Events are dispatched after transaction commit.

### Edge cases

* Unit does not belong to the requested lesson.
* Unit exists in database but not in cached lesson structure.
* Learner progress row is missing.
* Learner progress pointer is invalid.
* Lesson has no units.
* Last unit is completed.
* Request is retried after network failure.
* Concurrent requests try to complete the same unit.
* Frontend sends `used_hint=false` after using a local hint.
* Frontend sends answer for a unit that does not need answer.
* Answer evaluator throws a controlled validation error.
* AI service fails or times out.
* Feedback submitted for inaccessible unit.

### Regression tests

* Existing learner lesson path response remains unchanged.
* Existing lesson structure cache behavior remains intact.
* Existing gamification/review systems receive events correctly.
* Progress table remains the source of truth for current position.
* Runtime engine does not create `user_unit_progresses`.
* Correct attempts are not stored by default for normal practice.

---

```css
{
  "feature_id": "lesson-runtime-engine",
  "feature_name": "Lesson Runtime Engine",
  "domain": "Learn / Lesson Runtime",
  "parent_module": "Learn",
  "priority": "CRITICAL",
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
    "BR-18",
    "BR-19",
    "BR-20",
    "BR-21",
    "BR-22"
  ],
  "api_endpoints": [
    "POST /api/lessons/{lesson}/units/{unit}/interactions",
    "POST /api/lessons/{lesson}/units/{unit}/ai-help",
    "POST /api/lessons/{lesson}/units/{unit}/feedback"
  ],
  "main_tables": [
    "learner_lesson_progresses",
    "mistake_bank_items",
    "learner_unit_attempts",
    "learner_unit_feedbacks",
    "learner_ai_help_logs"
  ],
  "explicitly_excluded_for_mvp": [
    "user_unit_progresses",
    "branching_paths",
    "optional_units",
    "pipeline_based_core_runtime"
  ],
  "implementation_style": [
    "Action Orchestrator",
    "Progress State Machine",
    "Evaluator Strategy Pattern",
    "Runtime Policy Resolver",
    "Milestone Resolver",
    "Domain Events"
  ]
}
```