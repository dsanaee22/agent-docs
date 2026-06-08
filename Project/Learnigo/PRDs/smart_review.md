# Smart Review / Leitner PRD V3 — Pipeline Architecture with Optimized Storage

> Product Requirements Document for the **Smart Review** feature in the language learning app.
>
> This version updates the previous pipeline-based PRD with a clearer storage strategy:
>
> - MVP stores **operational state and aggregated learning progress**, not full raw history for every interaction.
> - Leitner cards are created **lazily** only when a learner actually activates an item.
> - `review_attempts` are stored **selectively** for valuable cases such as wrong answers, hard/again feedback, typed answers, speaking/listening answers, AI-evaluated answers, and debugging/analytics needs.
> - `review_sessions` are stored for resume, stable queues, idempotency, and session summaries, but detailed session data must have a retention policy.
> - Elasticsearch is a **future read/search/analytics layer**, not the source of truth.

---

## 0. Metadata

| Field | Value |
| --- | --- |
| Type | Module / Engine-Based Feature |
| Feature / Module Name | Smart Review |
| Core Engine Name | MemoryEngine |
| Scheduling Strategy | Leitner-based spaced repetition |
| Architecture Style | Pipeline-based command flows + optimized operational storage + query services + reusable core/domain services |
| Parent Module | Learning Module |
| Module Path | `Modules/Modules/Learn/Sub/SmartReview` |
| Domain | Learning, Memory, Vocabulary, Grammar, Review, Notifications, Analytics |
| Primary Actors | Learner, System Scheduler |
| Related Actors | Admin, Lesson Module, Quiz Module, Reading Module, Conversation Module, Speaking Module, Listening Module, Notification Service, Analytics Service |
| Trigger Points | Lesson completion, save-to-review action, incorrect quiz answer, speaking weakness, listening weakness, review dashboard opened, review session started, answer submitted, difficulty feedback selected, scheduled daily job, notification reminder job |
| Priority | High |
| Dependencies | Lesson content, learning items, user progress, quiz attempts, notification system, authentication, mobile client, admin panel settings |
| Related Existing Components | User, Lesson, Unit, Step, ContentBlock, Question, QuizAttempt, UserProgress, Notification, Admin Configuration |
| Target Platforms | Mobile App, API, Admin Panel |
| Release Phase | MVP + Phase 2 extensions |
| Status | Draft V3 |

---

## 1. Module Scope & Boundaries

### 1.1 Scope

Smart Review is a memory-training module that helps learners retain vocabulary, phrases, grammar patterns, sentences, pronunciation items, listening items, and mistakes through structured spaced repetition.

The module collects reviewable items from learning activities, creates user-specific Leitner cards only when needed, schedules future reviews, generates review sessions, evaluates learner responses, updates card progress, and provides lightweight learner-facing analytics.

### 1.2 Included Responsibilities

- Collect reviewable items from lessons, reading, conversation, quiz, listening, speaking, and manual save actions.
- Create reusable `learning_items` that are shared across users.
- Create user-specific `leitner_cards` lazily when the user activates an item.
- Schedule review dates using a configurable Leitner box algorithm.
- Build daily, quick, weak-item, lesson-specific, and custom review sessions.
- Generate question payloads for review cards.
- Evaluate answers and update card state.
- Store detailed review attempts selectively when they support product value.
- Track weak items, at-risk items, mastered items, retention, accuracy, memory score, and daily review activity through counters and snapshots.
- Support notifications for daily review reminders.
- Provide admin configuration for review intervals, question templates, daily limits, and mastery thresholds.

### 1.3 Excluded Responsibilities

- Smart Review must not own lesson authoring.
- Smart Review must not own the full quiz engine.
- Smart Review must not replace course progression logic.
- Smart Review must not directly modify lesson completion status unless explicitly required by product rules.
- Smart Review must not own the full AI chatbot system.
- Smart Review must not generate core course content by itself in MVP.
- MVP must not store a full long-term raw answer history for every interaction.
- MVP must not create review cards for all course items upfront.

### 1.4 Module Boundaries

| Boundary | Description |
| --- | --- |
| Owns | Reusable learning items for review, Leitner cards, review sessions, selective attempts, mistake bank, memory analytics, scheduling rules |
| Reads From | Lessons, units, steps, content blocks, quiz attempts, user progress, saved vocabulary, speaking/listening evaluation results |
| Writes To | Smart Review operational tables, user review stats, daily snapshots, notifications queue |
| Emits | ReviewSessionStarted, ReviewAnswerSubmitted, ReviewAttemptRecorded, LeitnerCardPromoted, LeitnerCardDemoted, LeitnerCardMastered, ReviewSessionCompleted |
| Listens To | LessonCompleted, LearningItemSaved, QuestionAnsweredIncorrectly, SpeakingEvaluationFailed, ListeningQuestionFailed |
| Must Not Do | Must not duplicate lesson content ownership, must not hard-code scheduling intervals, must not create duplicate active cards for the same user and item, must not eagerly create all user-item records |

---

## 2. Overall Description

- **Feature Name**: Smart Review
- **Purpose**: Help learners remember what they learned by reviewing the right item at the right time using Leitner-based spaced repetition.
- **Problem Statement**: Learners forget vocabulary, grammar, expressions, and mistakes after completing lessons. Without structured review, lesson completion does not guarantee long-term retention.
- **User Value**: The learner gets a simple daily review habit, sees weak areas, receives targeted practice, and feels steady improvement.
- **Product Value**: Smart Review increases retention, creates a daily habit loop, improves lesson completion value, and gives the platform useful learning analytics without overloading the primary database.

### 2.1 User Journey Summary

1. The learner completes lessons or interacts with learning content.
2. The system collects reviewable items automatically or through manual save actions.
3. The system creates reusable learning item records if needed.
4. The system creates a user-specific Leitner card only when the item is activated by the learner.
5. The system schedules review dates using Leitner rules.
6. The learner opens Smart Review and sees today’s due items, weak items, at-risk items, and memory score.
7. The learner starts a daily, quick, weak-items, lesson-specific, or custom review session.
8. The system generates questions for each review card.
9. The learner answers and receives feedback.
10. The learner selects Again, Hard, Good, or Easy.
11. The system updates card progression and schedules the next review.
12. The system updates card counters, session counters, daily snapshots, and learner stats.
13. Detailed attempts are stored only when they create future value.

---

## 3. Architecture Decision: Pipeline-Based Command Flows

### 3.1 Decision

Smart Review command/write flows must be implemented using **pipelines composed of semantic, medium-grained actions**.

Read flows should use **query services**.

Reusable business algorithms should live in **core/domain services**.

### 3.2 Why Pipeline Fits This Feature

Smart Review has several sequential flows:

- Ingesting review items from lessons, reading, quiz mistakes, listening, speaking, or manual save.
- Creating review sessions.
- Submitting answers.
- Applying difficulty feedback.
- Completing sessions.
- Running daily scheduled review preparation.

These flows are naturally step-by-step, but each step must be meaningful from a product/domain perspective.

### 3.3 Pipeline Design Rule

Pipeline actions must represent **meaningful domain steps**, not tiny technical operations.

Good pipeline actions:

- `PrepareReviewItemsAction`
- `ResolveReusableLearningItemsAction`
- `ActivateReviewCardsForUserAction`
- `BuildReviewCardSelectionAction`
- `EvaluateReviewAnswerAction`
- `ApplyLeitnerProgressionAction`
- `PersistReviewProgressAction`

Bad pipeline actions:

- `TrimTextAction`
- `SetStatusAction`
- `IncrementCounterAction`
- `InsertCardAction`
- `SetNextReviewAtAction`
- `RunQueryAction`

Small technical operations must stay inside semantic actions or reusable domain services.

### 3.4 Layering Rule

```text
Controller
    ↓
Application Service / Use Case Service
    ↓
Pipeline
    ↓
Semantic Actions
    ↓
Core Domain Services
    ↓
Repositories / Models
```

### 3.5 Service Role After Pipeline Adoption

| Service Type | Responsibility |
| --- | --- |
| Application Service | Starts use cases and runs pipelines. It should stay thin. |
| Query Service | Builds read models for dashboard, weak words, progress, and analytics pages. |
| Core/Domain Service | Holds reusable business decisions and algorithms used inside actions. |

---

## 4. Data Storage & Scalability Decision

### 4.1 Decision

The MVP database design must prioritize operational correctness, lean storage, and scalability.

The system must store:

- Current card state.
- Current or recent active sessions.
- Aggregated progress and daily snapshots.
- Detailed answer history only when it has product value.

The system must not store:

- A card for every course item when a user joins a course.
- A detailed attempt row for every simple correct answer by default.
- Permanent raw session-item history without retention.
- Daily review queues for all users by default.

### 4.2 Source of Truth

| Data Type | Source of Truth |
| --- | --- |
| Current review state | Relational database, mainly `leitner_cards` |
| Active/recent session state | Relational database, `review_sessions` and `review_session_items` |
| Learner dashboard counters | `user_review_stats` and `daily_review_snapshots` |
| Mistake details | `mistake_bank_items` |
| Search / advanced analytics | Future Elasticsearch read model, not MVP source of truth |
| Old raw history | Future archive or analytics store, not MVP operational DB |

### 4.3 Lazy Card Activation Rule

The system must never create review cards for all course items when a learner joins a course.

Cards may be created only when the learner:

- Completes a lesson that contains reviewable items.
- Saves an item manually.
- Makes a mistake that should become reviewable.
- Fails a speaking/listening practice that should become reviewable.
- Receives an AI/system-generated review item that should be activated.

### 4.4 Selective Attempt Persistence Rule

The system should not persist every user answer in full detail by default.

Detailed review attempts should be stored only when:

- The answer is wrong.
- The learner selects Again or Hard.
- The question type is typed, speaking, listening, or AI-evaluated.
- The answer is needed for mistake analysis.
- The answer is needed for debugging, quality review, or advanced analytics.
- Product configuration explicitly requires full attempt tracking for a certain mode.

Simple correct multiple-choice answers should update counters and snapshots without creating unnecessary detailed history records.

### 4.5 Session Persistence Rule

Review sessions should be persisted to support:

- Resume.
- Stable review queues.
- Idempotent answer submission.
- Session completion summaries.
- Basic learning analytics.

However, `review_session_items` are operational state, not permanent analytical history. They must have a retention policy.

### 4.6 Analytics Storage Rule

Long-term dashboards should use aggregated read models:

- `user_review_stats`
- `daily_review_snapshots`

Raw detailed history must not be required for normal dashboard rendering.

### 4.7 Elasticsearch Rule

Elasticsearch may be introduced later for:

- Learning item search.
- Admin analytics.
- High-volume review event history.
- Mistake pattern analysis.
- Hard item discovery.

Elasticsearch must not be used as the source of truth for:

- `leitner_cards`
- active sessions
- `next_review_at`
- box progression
- feedback application
- session idempotency

---

## 5. Trigger Catalogue

| Trigger | Source | Type | Sync / Async | Main Flow |
| --- | --- | --- | --- | --- |
| `LessonCompleted` | Lesson Module | Event | Async preferred | Ingest review items from lesson |
| `LearningItemSaved` | Reading / Story / Conversation / User Action | User Action | Sync | Save selected item into review |
| `QuestionAnsweredIncorrectly` | Quiz Module | Event | Async preferred | Record mistake and create review item |
| `SpeakingEvaluationFailed` | Speaking Module | Event | Async preferred | Create pronunciation/speaking review item |
| `ListeningQuestionFailed` | Listening Module | Event | Async preferred | Create listening review item |
| `ReviewDashboardOpened` | Mobile UI | Page Load | Sync | Return dashboard summary |
| `ReviewSessionStarted` | Mobile UI | Button Click | Sync | Create review session |
| `ReviewAnswerSubmitted` | Mobile UI | Form Submit | Sync | Evaluate answer and update temporary/attempt state |
| `ReviewFeedbackSelected` | Mobile UI | Button Click | Sync | Apply Leitner progression |
| `ReviewSessionCompleted` | System | Internal Event | Sync / Async | Finalize session and analytics |
| `DailyReviewPreparationJob` | Scheduler | Cron | Async | Prepare due counts and dashboard read model |
| `SendReviewReminderJob` | Scheduler | Cron | Async | Send reminder notification |
| `GenerateWeeklyMemoryReportJob` | Scheduler | Cron | Async | Generate weekly memory report |

---

## 6. Use Case Matrix

| ID | Use Case | Actor | Trigger | Main Pipeline / Service | Result |
| --- | --- | --- | --- | --- | --- |
| UC-01 | Ingest items after lesson completion | System | `LessonCompleted` | `IngestReviewItemsPipeline` | Review cards created lazily for reached items |
| UC-02 | Save item manually | Learner | `LearningItemSaved` | `IngestReviewItemsPipeline` | Item activated for review |
| UC-03 | Convert mistake into review item | System | `QuestionAnsweredIncorrectly` | `IngestReviewItemsPipeline` + `MistakeBankService` | Mistake stored and scheduled if eligible |
| UC-04 | Open Smart Review dashboard | Learner | Page load | `ReviewDashboardQueryService` | Dashboard summary returned from counters/snapshots |
| UC-05 | Start daily review | Learner | Button click | `CreateReviewSessionPipeline` | Active review session created |
| UC-06 | Start quick review | Learner | Button click | `CreateReviewSessionPipeline` | Short priority session created |
| UC-07 | Submit review answer | Learner | Answer submit | `SubmitReviewAnswerPipeline` | Answer evaluated, counters updated, detail stored selectively |
| UC-08 | Apply Again/Hard/Good/Easy | Learner | Feedback click | `ApplyReviewFeedbackPipeline` | Card progression and next review updated |
| UC-09 | Complete review session | System | Last session item completed | `CompleteReviewSessionPipeline` | Summary and stats updated |
| UC-10 | Prepare daily review summary | Scheduler | Daily cron | `DailyReviewPreparationPipeline` | Read model and reminders prepared |
| UC-11 | View weak words | Learner | Page load | `WeakReviewItemsQueryService` | Weak items returned from card state |
| UC-12 | View progress analytics | Learner | Page load | `ReviewProgressQueryService` | Progress dashboard returned from stats/snapshots |
| UC-13 | Configure review rules | Admin | Admin action | Admin CRUD / Config Service | Intervals and thresholds updated |

---

## 7. Functional Requirements

### 7.1 Review Item Ingestion

| ID | Requirement |
| --- | --- |
| FR-01 | The system must ingest reviewable items from lessons after lesson completion. |
| FR-02 | The system must allow learners to manually save words, phrases, or expressions into Smart Review. |
| FR-03 | The system must ingest mistakes from quizzes and convert eligible mistakes into reviewable items. |
| FR-04 | The system must ingest speaking and listening weaknesses as reviewable items when available. |
| FR-05 | The system must prevent duplicate active cards for the same user and learning item. |
| FR-06 | The system must track each item’s source context. |
| FR-07 | The system must create user-specific cards lazily, not for all course items upfront. |

### 7.2 Review Scheduling

| ID | Requirement |
| --- | --- |
| FR-08 | The system must schedule initial reviews after item ingestion. |
| FR-09 | The system must schedule future reviews using configurable Leitner intervals. |
| FR-10 | The system must update `next_review_at` after feedback selection. |
| FR-11 | The system must support Box 0 through Box 6 and Mastered state for MVP. |
| FR-12 | The system must support future replacement of simple Leitner rules with adaptive scheduling without breaking API contracts. |

### 7.3 Review Sessions

| ID | Requirement |
| --- | --- |
| FR-13 | The system must support daily review sessions. |
| FR-14 | The system must support quick review sessions limited by count or estimated duration. |
| FR-15 | The system must support weak-item review sessions. |
| FR-16 | The system must support lesson-specific review sessions. |
| FR-17 | The system must persist review sessions and recent session items for resume, stable queue, and idempotency. |
| FR-18 | The system must support completing, abandoning, and resuming sessions. |
| FR-19 | The system must define retention rules for detailed session items. |

### 7.4 Answer Evaluation

| ID | Requirement |
| --- | --- |
| FR-20 | The system must generate question payloads for review cards. |
| FR-21 | The system must evaluate multiple-choice answers. |
| FR-22 | The system must evaluate typed answers using normalization rules. |
| FR-23 | The system must update card counters and stats for every submitted answer. |
| FR-24 | The system must store detailed review attempts selectively, not for every simple correct answer by default. |
| FR-25 | The system must return clear answer feedback to the mobile client. |
| FR-26 | The system must support future speaking/listening evaluation integration. |

### 7.5 Progression and Analytics

| ID | Requirement |
| --- | --- |
| FR-27 | The system must update card box level after feedback selection. |
| FR-28 | The system must update weak count, mastered count, at-risk count, memory score, and accuracy rate. |
| FR-29 | The system must detect mastered cards based on configurable thresholds. |
| FR-30 | The system must expose progress analytics for the learner using stats and snapshots. |
| FR-31 | The system must expose basic hard-item analytics for admin in MVP. |
| FR-32 | Advanced full-history analytics must be deferred to Phase 2 or an external read/analytics layer. |

---

## 8. Overall Textual Flow Chart

### 8.1 Item Entry Flow

1. A learner completes a lesson, saves an item manually, or makes a mistake.
2. The system receives a trigger with source metadata.
3. The system runs the `IngestReviewItemsPipeline`.
4. The pipeline prepares incoming review items.
5. The pipeline resolves reusable learning items by finding existing records or creating new ones.
6. The pipeline registers source relationships.
7. The pipeline activates user-specific Leitner cards only for items that the learner reached, saved, failed, or otherwise activated.
8. The pipeline schedules initial review dates.
9. The learner later sees these cards in Smart Review.

### 8.2 Review Session Flow

1. The learner opens Smart Review.
2. The dashboard query service returns due items, weak items, at-risk items, memory score, and suggested review packs.
3. The learner starts a review session.
4. The system runs the `CreateReviewSessionPipeline`.
5. The pipeline resolves session intent and builds a card selection from active Leitner cards.
6. The pipeline creates a review session and session items.
7. The learner receives the first question.
8. The learner answers the question.
9. The system runs the `SubmitReviewAnswerPipeline`.
10. The system evaluates the answer.
11. The system updates necessary counters and stores detailed attempt data only when valuable.
12. The learner sees feedback.
13. The learner selects Again, Hard, Good, or Easy.
14. The system runs the `ApplyReviewFeedbackPipeline`.
15. The system updates card progression and stats.
16. The system either returns the next question or completes the session.
17. At completion, the system runs the `CompleteReviewSessionPipeline` and returns a session summary.

---

## 9. Pipeline Catalogue

### 9.1 `IngestReviewItemsPipeline`

#### Purpose

Convert incoming reviewable content from lessons, reading, conversation, mistakes, speaking, listening, or manual save into reusable learning items and user-specific Leitner cards.

#### Pipeline Actions

| Order | Action | Responsibility |
| --- | --- | --- |
| 1 | `PrepareReviewItemsAction` | Normalize incoming items, detect item type, validate minimum required data, remove invalid or duplicated incoming items. |
| 2 | `ResolveReusableLearningItemsAction` | Find existing reusable learning items or create missing ones. This action owns duplicate resolution at the global item level. |
| 3 | `RegisterLearningItemSourcesAction` | Register where the item came from, such as lesson, reading, quiz, or manual save. |
| 4 | `ActivateReviewCardsForUserAction` | Create or refresh user-specific Leitner cards only for activated items. Avoid duplicate active cards. |
| 5 | `ScheduleInitialReviewPlanAction` | Assign initial box level, status, and first `next_review_at` according to review config. |

#### Transaction Boundary

The following actions should run inside one database transaction:

- `ResolveReusableLearningItemsAction`
- `RegisterLearningItemSourcesAction`
- `ActivateReviewCardsForUserAction`
- `ScheduleInitialReviewPlanAction`

Side effects such as notifications or async analytics must run after commit.

---

### 9.2 `CreateReviewSessionPipeline`

#### Purpose

Create an active review session based on learner intent and return the first question.

#### Pipeline Actions

| Order | Action | Responsibility |
| --- | --- | --- |
| 1 | `ResolveReviewSessionIntentAction` | Interpret requested mode, selected filters, count limits, time limits, and session constraints. |
| 2 | `BuildReviewCardSelectionAction` | Fetch eligible cards from `leitner_cards`, prioritize them, apply limits, and create the final selection. |
| 3 | `CreateReviewSessionPlanAction` | Build the ordered session plan, attach metadata, estimate duration, and prepare session items. |
| 4 | `StartReviewSessionAction` | Persist session, persist session items, generate first question, and return the active session payload. |

---

### 9.3 `SubmitReviewAnswerPipeline`

#### Purpose

Validate and evaluate a learner’s answer, update answer-related counters, optionally store detailed attempt data, and return feedback.

#### Pipeline Actions

| Order | Action | Responsibility |
| --- | --- | --- |
| 1 | `ValidateReviewAnswerSubmissionAction` | Validate session ownership, active state, card/session item relationship, and duplicate submission rules. |
| 2 | `EvaluateReviewAnswerAction` | Normalize the user answer, compare it with the expected answer, calculate correctness/score, and prepare evaluation result. |
| 3 | `PersistAnswerResultAction` | Update session/card counters and selectively store a detailed attempt if required by attempt persistence rules. |
| 4 | `PrepareAnswerFeedbackAction` | Build UI-ready feedback, including explanation, correct answer, example sentence, pronunciation, and difficulty feedback choices. |

#### Important Rule

This pipeline must not update the card box level yet. Card progression happens only after the learner selects Again, Hard, Good, or Easy.

---

### 9.4 `ApplyReviewFeedbackPipeline`

#### Purpose

Apply Again, Hard, Good, or Easy feedback to update the card’s Leitner progression and continue or complete the session.

#### Pipeline Actions

| Order | Action | Responsibility |
| --- | --- | --- |
| 1 | `ValidateReviewFeedbackAction` | Validate session state, feedback value, session item state, and ensure feedback has not already been applied. |
| 2 | `ApplyLeitnerProgressionAction` | Interpret feedback, calculate new box level, status, risk, mastery candidate state, and next review date. |
| 3 | `PersistReviewProgressAction` | Persist card state, session item completion, counters, snapshots, and stats. |
| 4 | `ContinueOrCompleteReviewSessionAction` | Return the next question or complete the session and return completion payload. |

---

### 9.5 `CompleteReviewSessionPipeline`

#### Purpose

Finalize a review session and prepare the learner-facing completion summary.

#### Pipeline Actions

| Order | Action | Responsibility |
| --- | --- | --- |
| 1 | `CalculateReviewSessionOutcomeAction` | Calculate total reviewed, correct/wrong count, accuracy, mastered items, weak items, and next due estimate. |
| 2 | `FinalizeReviewSessionAction` | Mark the session completed, update streak, daily stats, and session final counters. |
| 3 | `PrepareCompletionSummaryAction` | Build learner-facing completion summary for mobile UI. |

---

### 9.6 `DailyReviewPreparationPipeline`

#### Purpose

Prepare daily review counts, risk indicators, dashboard read model, and reminders without physically creating daily queues for all users.

#### Pipeline Actions

| Order | Action | Responsibility |
| --- | --- | --- |
| 1 | `BuildDailyReviewSnapshotAction` | Calculate due cards, overdue cards, expected review load, and daily summary per user. |
| 2 | `DetectReviewRisksAction` | Identify weak items and at-risk items using card state and counters. |
| 3 | `UpdateDailyReviewReadModelAction` | Store or refresh dashboard-friendly daily stats. |
| 4 | `PrepareReviewReminderDispatchAction` | Prepare notification jobs for users who should receive reminders. |

---

## 10. Application Services

| Service | Responsibility |
| --- | --- |
| `ReviewItemIngestionApplicationService` | Receives ingestion commands/events and runs `IngestReviewItemsPipeline`. |
| `ReviewSessionApplicationService` | Starts, resumes, abandons, or completes review sessions. Runs session-related pipelines. |
| `ReviewAnswerApplicationService` | Handles answer submission and feedback application pipelines. |
| `ReviewDashboardQueryService` | Builds Smart Review dashboard data. Read-only. |
| `WeakReviewItemsQueryService` | Returns weak and at-risk review items from `leitner_cards`. Read-only. |
| `ReviewProgressQueryService` | Returns progress analytics from stats and snapshots. Read-only. |
| `AdminReviewConfigApplicationService` | Handles admin configuration updates. |

---

## 11. Core / Domain Services

| Service | Responsibility | Used By |
| --- | --- | --- |
| `ReviewSchedulerService` | Calculates initial and next review dates based on box level, feedback, overdue status, and config. | `ScheduleInitialReviewPlanAction`, `ApplyLeitnerProgressionAction` |
| `ReviewQueueBuilderService` | Builds eligible card lists for daily, quick, weak, lesson-specific, and custom review modes. | `BuildReviewCardSelectionAction` |
| `ReviewPriorityService` | Scores and prioritizes review cards by due status, weakness, risk, mistake status, source, and difficulty. | `BuildReviewCardSelectionAction` |
| `QuestionGeneratorService` | Creates question payloads for words, phrases, grammar, mistakes, listening, and speaking items. | `StartReviewSessionAction`, `ContinueOrCompleteReviewSessionAction` |
| `AnswerEvaluationService` | Evaluates multiple-choice, typed, and future speaking/listening answers. | `EvaluateReviewAnswerAction` |
| `AttemptPersistencePolicyService` | Decides whether a detailed `review_attempts` row should be stored. | `PersistAnswerResultAction` |
| `TextNormalizationService` | Normalizes Persian/English text, punctuation, whitespace, and character variants. | `PrepareReviewItemsAction`, `EvaluateReviewAnswerAction` |
| `MistakeBankService` | Records mistakes, classifies mistake types, and connects mistakes to review items. | `PersistAnswerResultAction`, ingestion flows |
| `MemoryAnalyticsService` | Calculates memory score, accuracy, retention, weak count, at-risk count, and mastered count. | `PersistReviewProgressAction`, query services, scheduled jobs |
| `MasteryDetectionService` | Detects whether a card should become mastered or long-term review. | `ApplyLeitnerProgressionAction`, `CalculateReviewSessionOutcomeAction` |
| `ReviewConfigService` | Reads admin-configured scheduling intervals, limits, thresholds, and question rules. | All scheduling and session actions |

---

## 12. API Design

### 12.1 Learner APIs

| Method | Endpoint | Action | Request Fields | Response |
| --- | --- | --- | --- | --- |
| GET | `/api/smart-review/dashboard` | Get dashboard summary | none | due counts, weak count, memory score, suggested packs |
| GET | `/api/smart-review/due` | Get due cards preview | filters | due card list summary |
| POST | `/api/smart-review/items/save` | Save item manually | item payload, source context | created/refreshed card |
| POST | `/api/smart-review/sessions` | Start review session | mode, filters, limits | session + first question |
| GET | `/api/smart-review/sessions/{session}/next` | Get next question | none | question payload |
| POST | `/api/smart-review/sessions/{session}/answer` | Submit answer | session_item_id, answer, response_time | feedback payload |
| POST | `/api/smart-review/sessions/{session}/feedback` | Apply feedback | session_item_id or attempt_id, feedback | next question or completion summary |
| POST | `/api/smart-review/sessions/{session}/complete` | Complete session manually | none | completion summary |
| GET | `/api/smart-review/weak-items` | Get weak items | filters | weak item list |
| GET | `/api/smart-review/at-risk-items` | Get at-risk items | filters | at-risk item list |
| GET | `/api/smart-review/progress` | Get progress analytics | range | memory score, chart, achievements |
| POST | `/api/smart-review/cards/{card}/archive` | Archive card | reason optional | archived card |

### 12.2 Example Start Session Request

```json
{
  "mode": "daily",
  "filters": {
    "item_types": ["word", "phrase", "grammar"],
    "include_mistakes": true
  },
  "limit": {
    "max_items": 32,
    "estimated_minutes": 10
  }
}
```

### 12.3 Example Start Session Response

```json
{
  "session": {
    "id": "uuid",
    "type": "daily",
    "status": "active",
    "total_items": 32,
    "estimated_minutes": 8
  },
  "question": {
    "session_item_id": "uuid",
    "card_id": "uuid",
    "question_type": "multiple_choice_meaning",
    "prompt": "What does borrow mean?",
    "term": "borrow",
    "options": [
      { "id": "a", "text": "قرض گرفتن" },
      { "id": "b", "text": "قرض دادن" },
      { "id": "c", "text": "خریدن" },
      { "id": "d", "text": "فروختن" }
    ]
  }
}
```

### 12.4 Example Submit Answer Request

```json
{
  "session_item_id": "uuid",
  "answer": {
    "selected_option_id": "a"
  },
  "response_time_ms": 4200
}
```

### 12.5 Example Feedback Response

```json
{
  "answer_result": {
    "is_correct": true,
    "detailed_attempt_stored": false
  },
  "message": "Great job!",
  "correct_answer": "قرض گرفتن",
  "explanation": "borrow means to take something temporarily; lend means to give something temporarily.",
  "example": {
    "sentence": "Can I borrow your pen?",
    "translation": "می‌تونم خودکارت رو قرض بگیرم؟"
  },
  "feedback_options": ["again", "hard", "good", "easy"]
}
```

### 12.6 Example Apply Feedback Request

```json
{
  "session_item_id": "uuid",
  "feedback": "good"
}
```

### 12.7 Example Apply Feedback Response

```json
{
  "card_progress": {
    "old_box_level": 2,
    "new_box_level": 3,
    "next_review_at": "2026-05-28T09:00:00Z",
    "status": "reviewing"
  },
  "next_question": {
    "session_item_id": "uuid",
    "question_type": "fill_blank",
    "prompt": "Can I ____ your book?"
  }
}
```

---

## 13. Entity Relations

### 13.1 MVP Relations

- `User` has many `LeitnerCard`.
- `LearningItem` has many `LearningItemSource`.
- `LearningItem` has many `LessonReviewItem`.
- `LearningItem` has many `LeitnerCard`.
- `Lesson` has many `LessonReviewItem`.
- `LeitnerCard` belongs to `User`.
- `LeitnerCard` belongs to `LearningItem`.
- `ReviewSession` belongs to `User`.
- `ReviewSession` has many `ReviewSessionItem`.
- `ReviewSessionItem` belongs to `ReviewSession`.
- `ReviewSessionItem` belongs to `LeitnerCard`.
- `ReviewAttempt` belongs to `User`.
- `ReviewAttempt` belongs to `ReviewSession`.
- `ReviewAttempt` belongs to `ReviewSessionItem`.
- `ReviewAttempt` belongs to `LeitnerCard`.
- `MistakeBankItem` belongs to `User`.
- `MistakeBankItem` may belong to `LearningItem`.
- `ReviewUserStat` belongs to `User`.
- `DailyReviewSnapshot` belongs to `User`.

### 13.2 Deferred Relations

`UserLearningItem` is deferred from MVP. It should be introduced later if the product needs a personal vocabulary library that is independent from review cards.

---

## 14. Database Design

## 14.1 Required MVP Tables

```text
learning_items
learning_item_sources
lesson_review_items

leitner_cards

review_sessions
review_session_items

review_attempts
mistake_bank_items

review_user_stats
daily_review_snapshots
```

## 14.2 Deferred Tables

```text
user_learning_items
leitner_card_sources
review_attempt_archives
weekly_review_reports
materialized_weak_items
materialized_at_risk_items
daily_review_queues
elasticsearch_event_indices
```

---

### 14.3 `learning_items`

Shared reusable content. This table is not user-specific.

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `type` | enum | word, phrase, grammar, sentence, pronunciation, listening, speaking, mistake |
| `term` | string | Main term or pattern |
| `normalized_term` | string nullable | Normalized term for duplicate detection |
| `meaning` | text nullable | Meaning or translation |
| `definition` | text nullable | Explanation |
| `example_sentence` | text nullable | Example sentence |
| `translation` | text nullable | Example translation |
| `pronunciation` | string nullable | Pronunciation text |
| `audio_url` | string nullable | Audio file URL |
| `image_url` | string nullable | Optional image URL |
| `part_of_speech` | string nullable | Verb, noun, adjective, etc. |
| `level` | string nullable | CEFR or course level |
| `language` | string | Target language |
| `visibility` | enum | system, user, ai |
| `status` | enum | active, archived |
| `metadata` | json nullable | Additional data |
| `created_by_user_id` | UUID nullable | Only for user-generated items |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |

Recommended indexes:

```text
index(type, language, status)
index(normalized_term, language)
```

---

### 14.4 `learning_item_sources`

Stores where a reusable learning item appears.

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `learning_item_id` | UUID | FK to learning items |
| `source_type` | string | lesson, unit, step, content_block, reading, quiz, conversation, speaking, listening, manual |
| `source_id` | UUID nullable | Source entity ID |
| `lesson_id` | UUID nullable | Optional lesson FK |
| `unit_id` | UUID nullable | Optional unit FK |
| `step_id` | UUID nullable | Optional step FK |
| `content_block_id` | UUID nullable | Optional content block FK |
| `context_text` | text nullable | Source context |
| `position` | integer nullable | Position inside source |
| `metadata` | json nullable | Additional context |
| `created_at` | timestamp | Created time |

Recommended indexes:

```text
index(learning_item_id)
index(source_type, source_id)
index(lesson_id)
```

---

### 14.5 `lesson_review_items`

Defines which learning items from a lesson should be activated when a learner reaches or completes the lesson.

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `lesson_id` | UUID | FK to lessons |
| `unit_id` | UUID nullable | Optional unit |
| `step_id` | UUID nullable | Optional step |
| `content_block_id` | UUID nullable | Optional content block |
| `learning_item_id` | UUID | FK to learning items |
| `is_required` | boolean | Whether item is required for review |
| `priority` | enum | low, medium, high |
| `review_mode` | enum | vocabulary, grammar, listening, speaking, mistake, mixed |
| `initial_review_delay_minutes` | integer nullable | Optional override |
| `metadata` | json nullable | Extra admin configuration |
| `created_by_admin_id` | UUID nullable | Admin who configured it |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |

Recommended indexes:

```text
index(lesson_id, is_required)
index(learning_item_id)
unique(lesson_id, learning_item_id, content_block_id)
```

---

### 14.6 `leitner_cards`

Main user-specific review state. This replaces `user_learning_items` for MVP.

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `user_id` | UUID | FK to users |
| `learning_item_id` | UUID | FK to learning items |
| `activation_source_type` | string nullable | lesson, reading, quiz, manual, speaking, listening |
| `activation_source_id` | UUID nullable | Source that activated the card |
| `acquisition_type` | enum | lesson_completed, manual_save, mistake, speaking_failure, listening_failure, ai_generated |
| `box_level` | integer | 0 to 6 |
| `status` | enum | learning, reviewing, weak, strong, mastered, archived |
| `risk_level` | enum nullable | low, medium, high |
| `next_review_at` | timestamp nullable | Next due time |
| `last_reviewed_at` | timestamp nullable | Last review time |
| `correct_count` | integer | Correct answer count |
| `wrong_count` | integer | Wrong answer count |
| `hard_count` | integer | Hard feedback count |
| `again_count` | integer | Again feedback count |
| `streak_correct` | integer | Consecutive correct count |
| `ease_score` | decimal nullable | Future adaptive scheduling |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |
| `archived_at` | timestamp nullable | Archive time |

Important constraint:

```text
unique(user_id, learning_item_id)
```

Recommended indexes:

```text
index(user_id, status, next_review_at)
index(user_id, risk_level, status)
index(user_id, box_level, status)
index(user_id, activation_source_type, activation_source_id)
```

Hot table rule:

- Avoid large JSON metadata in this table.
- Keep operational fields compact.
- Store heavy details in related tables only if needed.

---

### 14.7 `review_sessions`

Stores active and recent review sessions.

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `user_id` | UUID | FK to users |
| `type` | enum | daily, quick, weak_items, at_risk, lesson_review, custom |
| `status` | enum | active, completed, abandoned |
| `started_at` | timestamp nullable | Start time |
| `completed_at` | timestamp nullable | Completion time |
| `total_items` | integer | Planned item count |
| `answered_count` | integer | Answered items |
| `correct_count` | integer | Correct answers |
| `wrong_count` | integer | Wrong answers |
| `hard_count` | integer | Hard feedback count |
| `again_count` | integer | Again feedback count |
| `estimated_minutes` | integer nullable | Estimated duration |
| `duration_seconds` | integer nullable | Actual duration |
| `metadata` | json nullable | Session filters/constraints |
| `idempotency_key` | string nullable | Client retry safety |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |

Recommended indexes:

```text
index(user_id, status, started_at)
index(user_id, type, started_at)
unique(user_id, idempotency_key)
```

Retention:

- Keep recent session summaries for 90 to 180 days by default.
- Long-term reporting should rely on `daily_review_snapshots`.

---

### 14.8 `review_session_items`

Stores the stable queue for an active or recent session.

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `review_session_id` | UUID | FK to review sessions |
| `leitner_card_id` | UUID | FK to cards |
| `order` | integer | Question order |
| `status` | enum | pending, answered, skipped |
| `question_type` | string nullable | Generated question type |
| `question_snapshot` | json nullable | Optional generated question snapshot |
| `answered_at` | timestamp nullable | Answer time |
| `feedback_applied_at` | timestamp nullable | Feedback application time |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |

Recommended indexes:

```text
index(review_session_id, status, order)
unique(review_session_id, leitner_card_id)
```

Retention:

- Keep active/recent details for resume and idempotency.
- Delete/archive completed session items after retention period unless needed for audit or debugging.

---

### 14.9 `review_attempts`

Selective detailed answer history.

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `user_id` | UUID | FK to users |
| `review_session_id` | UUID nullable | FK to sessions |
| `review_session_item_id` | UUID nullable | FK to session items |
| `leitner_card_id` | UUID | FK to cards |
| `learning_item_id` | UUID | FK to learning items |
| `question_type` | string | Question type |
| `user_answer` | json nullable | Submitted answer |
| `correct_answer` | json nullable | Expected answer |
| `is_correct` | boolean | Correctness |
| `score` | decimal nullable | Evaluation score |
| `difficulty_feedback` | enum nullable | again, hard, good, easy |
| `persistence_reason` | enum | wrong_answer, hard_feedback, again_feedback, typed_answer, speaking_answer, listening_answer, ai_evaluation, debug, analytics |
| `response_time_ms` | integer nullable | Time to answer |
| `metadata` | json nullable | Evaluation metadata |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |

Recommended indexes:

```text
index(user_id, created_at)
index(learning_item_id, is_correct)
index(leitner_card_id, created_at)
index(persistence_reason, created_at)
```

Important rule:

- This table must not receive rows for every simple correct multiple-choice answer by default.
- Card counters and snapshots must be updated regardless of whether an attempt row is stored.

---

### 14.10 `mistake_bank_items`

Stores valuable learner mistakes.

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `user_id` | UUID | FK to users |
| `source_type` | string | quiz, review, speaking, listening, writing |
| `source_id` | UUID nullable | Source entity ID |
| `mistake_type` | enum | vocabulary, grammar, spelling, pronunciation, listening, speaking |
| `wrong_answer` | text nullable | User wrong answer |
| `correct_answer` | text nullable | Correct answer |
| `explanation` | text nullable | Explanation |
| `related_learning_item_id` | UUID nullable | Related learning item |
| `related_leitner_card_id` | UUID nullable | Related card |
| `status` | enum | unresolved, reviewing, resolved |
| `metadata` | json nullable | Additional data |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |
| `resolved_at` | timestamp nullable | Resolution time |

Recommended indexes:

```text
index(user_id, status, mistake_type)
index(related_learning_item_id)
index(created_at)
```

---

### 14.11 `review_user_stats`

Current learner review summary for dashboard.

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `user_id` | UUID | FK to users |
| `memory_score` | decimal | Overall memory score |
| `retention_rate` | decimal | Retention rate |
| `accuracy_rate` | decimal | Correct answer rate |
| `mastered_count` | integer | Mastered items |
| `weak_count` | integer | Weak items |
| `at_risk_count` | integer | At-risk items |
| `due_count` | integer | Items due now/today |
| `review_streak` | integer | Daily review streak |
| `last_reviewed_at` | timestamp nullable | Last review time |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |

Recommended indexes:

```text
unique(user_id)
```

---

### 14.12 `daily_review_snapshots`

Aggregated daily history used for charts and reports.

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `user_id` | UUID | FK to users |
| `date` | date | Snapshot date |
| `due_count` | integer | Due items for the day |
| `reviewed_count` | integer | Reviewed items |
| `correct_count` | integer | Correct answers |
| `wrong_count` | integer | Wrong answers |
| `hard_count` | integer | Hard feedback count |
| `again_count` | integer | Again feedback count |
| `mastered_count` | integer | Items mastered that day |
| `weak_count` | integer | Weak items count |
| `at_risk_count` | integer | At-risk items count |
| `review_minutes` | integer | Estimated/actual review minutes |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |

Recommended indexes:

```text
unique(user_id, date)
index(date)
```

---

## 15. Indexing, Retention & Scale Strategy

### 15.1 Primary Query for Due Cards

```sql
SELECT *
FROM leitner_cards
WHERE user_id = ?
  AND status IN ('learning', 'reviewing', 'weak')
  AND next_review_at <= NOW()
ORDER BY next_review_at ASC
LIMIT 50;
```

Required index:

```text
index(user_id, status, next_review_at)
```

### 15.2 No Daily Queue Table in MVP

The system must not create daily review queue rows for all users.

Due cards are selected dynamically from `leitner_cards`.

`review_session_items` are created only when the learner actually starts a session.

### 15.3 Weak and At-Risk Items

MVP should derive weak and at-risk items from `leitner_cards`.

Materialized tables such as `materialized_weak_items` and `materialized_at_risk_items` are deferred.

### 15.4 Review Attempts Retention

- Detailed `review_attempts` are selective by default.
- Old attempts may be archived or removed after a configurable period.
- Aggregated data should remain in `daily_review_snapshots`.

### 15.5 Session Items Retention

- Active session items are required for resume and idempotency.
- Completed session items should be retained for a limited period.
- Long-term reports should not require raw session-item history.

### 15.6 Future Elasticsearch Layer

Elasticsearch may later store:

```text
smart_review_attempt_events
smart_review_session_events
learning_item_search_index
admin_review_analytics_index
```

But Elasticsearch must not store the authoritative card state.

---

## 16. Algorithm Rules

| ID | Rule |
| --- | --- |
| AR-01 | New cards start at Box 0 or Box 1 based on admin configuration. |
| AR-02 | `Again` moves the card one box backward, with minimum Box 0. |
| AR-03 | `Hard` keeps the card in the same box for MVP. |
| AR-04 | `Good` moves the card one box forward. |
| AR-05 | `Easy` moves the card two boxes forward. |
| AR-06 | Box 0 review interval defaults to same day. |
| AR-07 | Box 1 review interval defaults to 1 day. |
| AR-08 | Box 2 review interval defaults to 3 days. |
| AR-09 | Box 3 review interval defaults to 7 days. |
| AR-10 | Box 4 review interval defaults to 14 days. |
| AR-11 | Box 5 review interval defaults to 30 days. |
| AR-12 | Box 6 review interval defaults to 90 days. |
| AR-13 | Mastered review interval defaults to 180 days or long-term review. |
| AR-14 | Wrong answers increase weak/risk signals. |
| AR-15 | Again and Hard feedback increase weak/risk signals. |
| AR-16 | Repeated correct answers increase mastery signals. |
| AR-17 | Overdue cards should be prioritized in daily review sessions. |
| AR-18 | Mistake cards should be prioritized above normal due cards when recent and unresolved. |

---

## 17. Business Rules

| ID | Rule |
| --- | --- |
| BR-01 | A user must not have duplicate active Leitner cards for the same learning item. |
| BR-02 | The system must never create cards for all course items upfront. |
| BR-03 | Cards must be created lazily when the user reaches, saves, fails, or activates a learning item. |
| BR-04 | A user may archive a review item without deleting the reusable learning item. |
| BR-05 | Manual saved items should enter review immediately or according to initial review configuration. |
| BR-06 | Lesson-derived items should be attached to their original lesson source. |
| BR-07 | Mistakes should be reviewed until resolved or mastered. |
| BR-08 | The system must not hard-code review intervals. |
| BR-09 | Review sessions must belong to the authenticated user. |
| BR-10 | A review answer must not be accepted for a completed or abandoned session. |
| BR-11 | Feedback must not be applied twice to the same session item or attempt. |
| BR-12 | Dashboard stats may be eventually consistent when recalculated asynchronously. |
| BR-13 | Detailed answer history must be stored selectively in MVP. |
| BR-14 | Simple correct multiple-choice answers should update counters/snapshots without mandatory detailed attempt rows. |
| BR-15 | Long-term analytics should rely on snapshots/read models, not raw operational session rows. |

---

## 18. Permission Matrix

| Actor | Allowed Actions | Restrictions |
| --- | --- | --- |
| Learner | View dashboard, start session, answer questions, apply feedback, view progress, save/archive own items | Can only access own review data |
| Admin | Configure review rules, view aggregate analytics, manage lesson review items | Must not access private learner answer details unless permitted by privacy policy |
| System Scheduler | Run daily jobs, update read models, queue reminders | Must not create duplicate reminders or duplicate cards |
| Lesson Module | Emit lesson completion events | Must not directly update Smart Review internals |
| Quiz Module | Emit mistake events | Must not directly create Leitner cards |

---

## 19. State Flow

### 19.1 Leitner Card State

```text
learning → reviewing → strong → mastered → long_term_review
       ↘ weak ↗
       ↘ archived
```

### 19.2 Review Session State

```text
active → completed
active → abandoned
```

### 19.3 Review Session Item State

```text
pending → answered
pending → skipped
```

### 19.4 Mistake State

```text
unresolved → reviewing → resolved
```

---

## 20. Data Lifecycle

### 20.1 Learning Item Lifecycle

```text
Created → Reused Across Users → Updated by Admin/System → Archived if deprecated
```

### 20.2 Leitner Card Lifecycle

```text
Created Lazily → Scheduled → Due → Reviewed → Rescheduled → Mastered / Archived
```

### 20.3 Review Session Lifecycle

```text
Created → Active → Completed / Abandoned → Retained Temporarily → Aggregated / Deleted / Archived
```

### 20.4 Review Attempt Lifecycle

```text
Answer Submitted → Evaluated → Stored Only If Valuable → Used for Mistake/Analytics/Debug → Archived / Deleted
```

### 20.5 Daily Snapshot Lifecycle

```text
Created / Refreshed Daily → Used for Dashboard and Reports → Retained Long-Term
```

---

## 21. Idempotency & Duplicate Handling

| Area | Rule |
| --- | --- |
| Item ingestion | Processing the same lesson completion event twice must not create duplicate cards. |
| Manual save | Saving the same item twice should refresh or return the existing card. |
| Mistake ingestion | Similar repeated mistakes may update an existing unresolved mistake pattern instead of creating unlimited duplicates. |
| Session creation | Client retries should not create duplicate active sessions when an idempotency key is provided. |
| Answer submission | Re-submitting the same session item must not double-count counters. |
| Feedback application | Feedback must be applied only once per session item/attempt. |
| Scheduled jobs | Re-running the daily job must refresh the same snapshot instead of duplicating summaries/reminders. |

Recommended request header:

```text
Idempotency-Key: <uuid>
```

Critical endpoints:

- Save item.
- Start session.
- Submit answer.
- Apply feedback.

---

## 22. Transaction & Side Effect Rules

| Rule | Description |
| --- | --- |
| TX-01 | Database state changes within one pipeline should be atomic when partial state would corrupt the flow. |
| TX-02 | External side effects must not run inside database transactions. |
| TX-03 | Notifications should be dispatched after commit. |
| TX-04 | Analytics that can be recomputed can be async/eventual. |
| TX-05 | User-facing counters required immediately should be updated synchronously. |
| TX-06 | Selective attempt persistence must not block card progression unless the attempt is required for correctness/idempotency. |

Example:

```text
ApplyReviewFeedbackPipeline transaction:
- validate feedback has not been applied
- update card progression
- update session item status
- update session counters
- update required stats/snapshots

After commit:
- dispatch analytics recalculation
- dispatch achievement detection
- prepare notification if needed
```

---

## 23. UI Screens & States

### 23.1 Screens

| Screen | Purpose |
| --- | --- |
| Smart Review Dashboard | Shows today’s due review, weak items, memory score, suggested packs |
| Review Queue Setup | Lets learner choose review packs and start a session |
| Active Review Question | Shows one question at a time |
| Answer Feedback | Shows correct answer, explanation, and Again/Hard/Good/Easy buttons |
| Weak Words | Shows weak items and lets learner review them |
| Progress Analytics | Shows memory score, activity chart, achievements |
| Session Completion | Shows session result summary |

### 23.2 UI State Matrix

| Screen | Loading | Empty | Error | Success |
| --- | --- | --- | --- | --- |
| Dashboard | Skeleton cards | No review today | Retry card | Due summary shown |
| Queue Setup | Loading packs | No selectable cards | Retry | Packs shown |
| Review Question | Question skeleton | No card | Retry / exit | Question shown |
| Feedback | Feedback loading | N/A | Retry feedback | Explanation shown |
| Weak Words | List skeleton | No weak words | Retry | Weak list shown |
| Progress | Chart skeleton | No data yet | Retry | Stats shown |
| Completion | Summary loading | N/A | Retry | Summary shown |

---

## 24. Non-Functional Requirements

| ID | Requirement |
| --- | --- |
| NFR-01 | Dashboard response should be fast, preferably under 300ms with cached/read-model stats. |
| NFR-02 | Starting a review session should be reliable and idempotent. |
| NFR-03 | Answer submission should be fast enough to feel real-time. |
| NFR-04 | Scheduled jobs must be retry-safe. |
| NFR-05 | Core algorithm services must be unit-testable. |
| NFR-06 | The module must support mobile clients with poor network conditions. |
| NFR-07 | The module must avoid duplicate data creation during retries/events. |
| NFR-08 | The module must support future adaptive review algorithms without rewriting the whole module. |
| NFR-09 | The module must avoid unbounded raw history growth in the primary database. |
| NFR-10 | Operational tables must be indexed according to primary query patterns. |

---

## 25. Assumptions & Constraints

### 25.1 Assumptions

- A-01: Users are authenticated before entering Smart Review.
- A-02: Lessons have structured vocabulary, phrases, grammar, or reviewable items.
- A-03: The mobile app can store session state temporarily, but backend remains the source of truth.
- A-04: Initial MVP will use simple Leitner rules, not advanced adaptive scheduling.
- A-05: Admin settings can be stored in database or config-backed settings.
- A-06: Full answer history is not required for MVP user-facing features.
- A-07: Aggregated snapshots are sufficient for MVP progress analytics.

### 25.2 Constraints

- C-01: Must work with the existing learning module.
- C-02: Must not require rewriting the quiz engine.
- C-03: Must not hard-code intervals or thresholds.
- C-04: Must support future AI-generated examples and explanations.
- C-05: Must support RTL UI for Persian-speaking learners.
- C-06: Pipeline actions must stay semantic and must not become tiny technical classes.
- C-07: MVP must not create user-specific records for all course items upfront.
- C-08: Elasticsearch must not be required for MVP.

---

## 26. Testing Strategy

### 26.1 Unit Tests

| Target | Test Focus |
| --- | --- |
| `ReviewSchedulerService` | Box movement, next review date, overdue handling |
| `AnswerEvaluationService` | Multiple-choice, typed answer normalization, correctness |
| `AttemptPersistencePolicyService` | Whether detailed attempt should be stored |
| `ReviewPriorityService` | Priority scoring for due, weak, overdue, mistake cards |
| `MasteryDetectionService` | Mastered state rules |
| `PrepareReviewItemsAction` | Normalization and invalid item filtering |
| `ApplyLeitnerProgressionAction` | Feedback to box/status/next-review calculation |

### 26.2 Pipeline Tests

| Pipeline | Test Focus |
| --- | --- |
| `IngestReviewItemsPipeline` | Creates/refreshes items, sources, cards, schedule without duplicates |
| `CreateReviewSessionPipeline` | Builds correct card selection and persists session |
| `SubmitReviewAnswerPipeline` | Validates, evaluates, updates counters, stores attempt selectively |
| `ApplyReviewFeedbackPipeline` | Applies feedback once, updates card/session, returns next question |
| `CompleteReviewSessionPipeline` | Finalizes stats and summary |
| `DailyReviewPreparationPipeline` | Builds snapshots safely and queues reminders |

### 26.3 Feature Tests

- Lesson completion creates only relevant review cards.
- Course join does not create cards for all course items.
- Manual save creates or refreshes one card.
- Start daily review session.
- Submit correct simple multiple-choice answer without mandatory detailed attempt storage.
- Submit wrong answer and store detailed attempt/mistake.
- Apply Good feedback and move card forward.
- Apply Again feedback and move card backward.
- Complete session and see summary.
- Dashboard returns due, weak, at-risk, and score summary from stats/snapshots.

### 26.4 Edge Cases

- Duplicate lesson completion event.
- Duplicate manual save.
- Submit answer for another user’s session.
- Submit answer after session completed.
- Apply feedback twice.
- No due cards available.
- Quick review requested but insufficient cards.
- Card archived while session active.
- Scheduled job retries.
- Timezone differences for daily review.
- Network retry from mobile app.
- Attempt persistence fails but card progression should remain safe according to transaction rules.

### 26.5 Regression Tests

- Lesson completion flow.
- Quiz attempt flow.
- User progress flow.
- Notification flow.
- Admin settings flow.
- Existing vocabulary/reading interactions.

---

## 27. MVP Scope

### 27.1 Included in MVP

- Learning item ingestion from lessons.
- Manual save to Smart Review.
- Basic mistake ingestion from quiz wrong answers.
- Lazy Leitner card creation.
- Daily review scheduling.
- Daily review session.
- Quick review session.
- Multiple-choice and simple typed answer evaluation.
- Again / Hard / Good / Easy feedback.
- Weak words list derived from card state.
- At-risk basic logic derived from card state.
- Basic dashboard and progress stats.
- Daily review snapshots.
- Review session persistence for resume/idempotency.
- Selective detailed attempt storage.
- Admin-configurable box intervals.
- Pipeline-based command flows with semantic actions.

### 27.2 Not Included in MVP

- Full personal vocabulary library independent from review cards.
- Full raw answer history for every interaction.
- Permanent detailed session history.
- Daily review queues for all users.
- Materialized weak/at-risk tables.
- Elasticsearch analytics/search layer.
- Advanced AI-generated explanations.
- Full speaking pronunciation scoring.
- Full listening transcription scoring.
- FSRS or advanced adaptive scheduling.
- Social leaderboard.
- Complex achievement system.
- Deep admin analytics beyond basic hard-item list.

---

## 28. Phase 2 Extensions

- `user_learning_items` table for personal vocabulary library independent from review cards.
- `leitner_card_sources` table for multi-source tracking per card.
- Full or configurable answer history for premium analytics/debugging.
- Review attempt archive.
- Elasticsearch search and analytics indices.
- AI-generated examples based on learner interests.
- AI mnemonic generation.
- Confusing word detection, such as borrow/lend.
- Speaking review with pronunciation scoring.
- Listening review with transcription matching.
- Adaptive scheduling algorithm.
- Weekly memory reports.
- Achievement badges.
- Smart review recommendations based on upcoming quizzes.
- Materialized weak/at-risk read models if scale requires them.

---

## 29. Final Architecture Summary

Smart Review lives under the Learn module as a sub-module at `Modules/Modules/Learn/Sub/SmartReview`, registered in `Modules/SystemServiceProvider.php` next to `ChallengeServiceProvider`, `VocabularyServiceProvider`, and the other Learn sub-modules.

Smart Review should be implemented as an engine-based module with this structure:

```text
SmartReview Module — Modules/Modules/Learn/Sub/SmartReview
    ├── Command Flows
    │   ├── IngestReviewItemsPipeline
    │   ├── CreateReviewSessionPipeline
    │   ├── SubmitReviewAnswerPipeline
    │   ├── ApplyReviewFeedbackPipeline
    │   ├── CompleteReviewSessionPipeline
    │   └── DailyReviewPreparationPipeline
    │
    ├── Query Flows
    │   ├── ReviewDashboardQueryService
    │   ├── WeakReviewItemsQueryService
    │   └── ReviewProgressQueryService
    │
    ├── Core Services
    │   ├── ReviewSchedulerService
    │   ├── ReviewQueueBuilderService
    │   ├── ReviewPriorityService
    │   ├── QuestionGeneratorService
    │   ├── AnswerEvaluationService
    │   ├── AttemptPersistencePolicyService
    │   ├── MistakeBankService
    │   ├── MemoryAnalyticsService
    │   └── MasteryDetectionService
    │
    ├── MVP Storage
    │   ├── learning_items
    │   ├── learning_item_sources
    │   ├── lesson_review_items
    │   ├── leitner_cards
    │   ├── review_sessions
    │   ├── review_session_items
    │   ├── review_attempts [selective]
    │   ├── mistake_bank_items
    │   ├── review_user_stats
    │   └── daily_review_snapshots
    │
    └── Future Read/Analytics Layer
        └── Elasticsearch / archive / materialized models when needed
```

The key architectural rules are:

```text
Use pipelines for sequential command flows.
Use semantic, medium-grained actions inside pipelines.
Use core services for reusable algorithms.
Use query services for read-only screens.
Create Leitner cards lazily.
Store detailed answer history selectively.
Use snapshots for normal analytics.
Do not use Elasticsearch as the source of truth.
Avoid tiny technical pipeline actions.
```

This keeps the system clean, testable, scalable, and realistic for MVP while preserving a clear path for advanced analytics, AI feedback, and high-scale search/reporting later.
