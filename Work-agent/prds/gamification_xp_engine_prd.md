# Gamification / XP Engine PRD

> Product Requirements Document for the **Gamification / XP Engine** in the language learning app.
>
> This PRD defines an event-driven motivation system focused on XP, level progression, streaks, achievements, and Challenge/Task reward integration.
>
> Out of scope: Leaderboard/League, Coins/Gems/Shop, and standalone Daily Goal ownership.

---

## 0. Metadata

| Field | Value |
| --- | --- |
| Type | Module / Engine-Based Feature |
| Feature / Module Name | Gamification |
| Core Engine Name | MotivationEngine |
| Reward Engine Name | XPEngine |
| Architecture Style | Event-driven reward processing + pipeline-based command flow + query services + reusable domain services |
| Parent Module | Learn Module |
| Domain | Learning Motivation, XP, Levels, Streaks, Achievements, Challenge Rewards |
| Primary Actors | Learner, System |
| Related Actors | Admin, Lesson Module, Smart Review Module, Quiz Module, Speaking Module, Listening Module, Challenge/Task Module, Notification Service |
| Trigger Points | LessonCompleted, ReviewSessionCompleted, QuizCompleted, ChallengeTaskCompleted, WeeklyMissionCompleted, SpeakingPracticeCompleted, ListeningPracticeCompleted, MistakeResolved, LeitnerCardMastered |
| Priority | High |
| Dependencies | User, Authentication, Lesson/Progress events, Smart Review events, Challenge/Task events, Profile/Home UI |
| Target Platforms | Mobile App, API, Admin Panel later |
| Release Phase | MVP + Phase 2 extensions |
| Status | Draft V1 |

---

## 1. Module Scope & Boundaries

### 1.1 Scope

The Gamification module rewards meaningful learning activities, tracks XP and level progression, maintains learning streaks, unlocks achievements, and integrates with the Challenge/Task system for daily tasks and weekly missions.

The module must be event-driven. Source modules emit meaningful completion events; Gamification decides whether the event is rewardable, calculates XP from normalized reward context, persists the XP transaction, updates stats, checks level progression, updates streak, checks achievements, and builds a reward summary.

### 1.2 Included Responsibilities

- Process rewardable events from learning modules.
- Normalize source event payloads into a shared reward context.
- Validate reward eligibility and idempotency.
- Calculate XP from activity value, difficulty, quality, first-completion status, repeat status, and cap rules.
- Persist XP transactions as an immutable ledger.
- Update user gamification stats such as total XP, daily XP, weekly XP, and current level.
- Check level progression after XP is applied.
- Maintain learning streak based on meaningful daily activity.
- Unlock achievements based on configured criteria.
- Reward completed Challenge/Task and Weekly Mission events.
- Provide reward summaries for UI screens.
- Provide profile/read APIs for XP, level, streak, and achievements.

### 1.3 Excluded Responsibilities

- No Leaderboard / League in MVP.
- No Coins / Gems / Shop / spendable currency in MVP.
- No standalone Daily Goal Engine inside Gamification.
- Gamification must not define tasks, daily missions, weekly missions, or task progress.
- Gamification must not own lesson, quiz, review, speaking, listening, or challenge execution logic.
- Gamification must not award XP for page views, app opens, or activity starts.

### 1.4 Challenge / Task Ownership Rule

Challenge/Task system owns:

- Daily task definitions.
- Weekly mission definitions.
- Task progress calculation.
- Mission progress calculation.
- Completion detection.

Gamification owns only:

- Reward processing after `ChallengeTaskCompleted`, `DailyTaskCompleted`, `WeeklyMissionCompleted`, or `ChallengeCompleted` events.

### 1.5 Module Boundaries

| Boundary | Description |
| --- | --- |
| Owns | XP rules, XP transactions, user gamification stats, level progression, streak state, achievements, reward summaries |
| Reads From | Source event payloads from Lesson, Smart Review, Quiz, Speaking, Listening, Challenge/Task |
| Writes To | Gamification tables only |
| Emits | XPRewardGranted, LevelUp, StreakMaintained, AchievementUnlocked, GamificationRewardProcessed |
| Listens To | LessonCompleted, ReviewSessionCompleted, QuizCompleted, ChallengeTaskCompleted, WeeklyMissionCompleted, SpeakingPracticeCompleted, ListeningPracticeCompleted, MistakeResolved, LeitnerCardMastered |
| Must Not Do | Must not calculate rewards based only on source module, must not own challenge progress, must not create duplicate XP transactions |

---

## 2. Overall Description

- **Feature Name**: Gamification / XP Engine
- **Purpose**: Increase learner motivation by rewarding meaningful learning effort and progress with XP, levels, streaks, and achievements.
- **Problem Statement**: Learners need visible motivation and progress feedback to build consistency. However, badly designed XP systems can reward shallow activity or farming instead of real learning.
- **User Value**: The learner gets immediate feedback, a sense of progress, streak motivation, level growth, and meaningful badges.
- **Product Value**: The app builds habit loops, increases retention, makes learning feel rewarding, and connects Challenges/Tasks to visible progress.

### 2.1 Product Principle

XP must reward meaningful completed learning activities, not module names or micro-interactions.

Bad:

```text
Lesson module = fixed XP
Review module = fixed XP
Speaking module = fixed XP
```

Good:

```text
XP = activity value + difficulty + quality + first-completion value + mastery value - repeat/cap adjustments
```

### 2.2 User Journey Summary

1. The learner completes a meaningful activity, such as a lesson, review session, quiz, speaking practice, or challenge task.
2. The source module emits a domain event with activity context.
3. Gamification receives and normalizes the event.
4. The system validates whether the event is rewardable and whether the reward was already granted.
5. The system resolves XP rules and calculates XP from the normalized context.
6. The system persists the XP transaction and updates user gamification stats.
7. The system checks whether the learner leveled up.
8. The system updates streak if the event counts as meaningful daily activity.
9. The system checks achievement unlocks.
10. The system returns or stores a reward summary for the UI.

---

## 3. Architecture Decision: Event-Driven + Pipeline-Based Reward Processing

### 3.1 Decision

Gamification command/write flows must use a single core reward processing pipeline composed of semantic, medium-grained pipes.

Read flows must use query services.

Reusable business logic must live in focused core/domain services.

### 3.2 Main Layering Rule

```text
Controller / Listener / Public Service
    ↓
Application Service
    ↓
Top-Level Action
    ↓
Pipeline
    ↓
Semantic Pipes
    ↓
Core Domain Services
    ↓
Models / Repositories
```

### 3.3 Why Pipeline Fits This Feature

Reward processing is naturally sequential:

1. Normalize source event.
2. Validate reward eligibility.
3. Resolve reward plan.
4. Apply reward.
5. Build reward summary.

Each step has clear domain meaning and can be tested independently without creating tiny technical classes.

### 3.4 Pipeline Design Rule

Pipeline pipes must represent meaningful domain steps, not tiny technical operations.

Good pipes:

- `NormalizeRewardEventPipe`
- `ValidateRewardEligibilityPipe`
- `ResolveXPRewardPlanPipe`
- `ApplyXPRewardPipe`
- `BuildRewardSummaryPipe`

Bad pipes:

- `SetXpPipe`
- `IncrementCounterPipe`
- `SaveTransactionPipe`
- `TrimStringPipe`
- `RunQueryPipe`

Small technical operations must stay inside semantic pipes or domain services.

### 3.5 XP Calculation Rule

XP calculation must be **value-based**, not **module-based**.

Source module is metadata. It helps with traceability and idempotency, but it must not be the main reward formula.

The XP calculation should use:

- `activity_type`
- `reward_scope`
- `difficulty`
- `accuracy`
- `completion_quality`
- `first_completion`
- `repeat_status`
- `duration_seconds`
- `mastery_result`
- `mistake_resolution`
- `task_type`
- configured caps and anti-farming rules

---

## 4. Trigger Catalogue

### 4.1 Learning Activity Triggers

| Trigger | Source | Rewardable? | Notes |
| --- | --- | --- | --- |
| `LessonCompleted` | Lesson Module | Yes | Reward based on completion, difficulty, quality, first completion, and accuracy |
| `UnitCompleted` | Learning Path | Yes | Milestone reward |
| `QuizCompleted` | Quiz Module | Yes | Reward based on score/pass quality |
| `PerfectLessonCompleted` | Lesson Module | Bonus Context | Should usually be a bonus signal inside LessonCompleted context |
| `SpeakingPracticeCompleted` | Speaking Module | Yes | Reward based on completion and future speaking score |
| `ListeningPracticeCompleted` | Listening Module | Yes | Reward based on completion and future listening score |
| `WritingSubmitted` | Writing Module | Phase 2 | Reward based on meaningful submission/feedback |
| `ConversationPracticeCompleted` | Conversation Module | Phase 2 | Reward based on completed session |

### 4.2 Smart Review Triggers

| Trigger | Source | Rewardable? | Notes |
| --- | --- | --- | --- |
| `ReviewSessionCompleted` | Smart Review | Yes | Main Smart Review reward |
| `LeitnerCardMastered` | Smart Review | Yes / Aggregated | Can be rewarded inside review session reward or as its own event |
| `MistakeResolved` | Mistake Bank / Smart Review | Yes | High learning value |
| `WeakItemImproved` | Smart Review | Phase 2 | Future bonus signal |
| `AtRiskItemsReviewed` | Smart Review | Phase 2 | Future bonus signal |

### 4.3 Challenge / Task Triggers

| Trigger | Source | Rewardable? | Notes |
| --- | --- | --- | --- |
| `ChallengeTaskCompleted` | Challenge/Task Module | Yes | Reward daily task completion |
| `DailyTaskCompleted` | Challenge/Task Module | Yes | Alias/subtype of challenge task completion |
| `WeeklyMissionCompleted` | Challenge/Task Module | Yes | Larger mission reward |
| `ChallengeCompleted` | Challenge/Task Module | Yes | Larger challenge completion reward |
| `TaskProgressed` | Challenge/Task Module | No Direct XP | Challenge owns progress; Gamification rewards completion only |

### 4.4 Non-Rewardable Events

The following events must not grant XP:

- `AppOpened`
- `LessonStarted`
- `ReviewSessionStarted`
- `DashboardViewed`
- `QuestionViewed`
- `ProfileViewed`
- `AchievementPageViewed`

These may be analytics events, but they are not rewardable learning activities.

---

## 5. Rewardable Event Matrix

| Event | XP | Level Check | Streak | Achievement Check | Challenge/Task Progress | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| `LessonCompleted` | Yes | Yes | Yes | Yes | Challenge may consume separately | XP from reward context |
| `UnitCompleted` | Yes | Yes | Yes | Yes | Challenge may consume separately | Milestone reward |
| `QuizCompleted` | Yes | Yes | Yes | Yes | Challenge may consume separately | Score-based reward |
| `ReviewSessionCompleted` | Yes | Yes | Yes | Yes | Challenge may consume separately | Review quality-based reward |
| `LeitnerCardMastered` | Yes/Optional | Yes | No | Yes | Challenge may consume separately | Often aggregated inside review completion |
| `MistakeResolved` | Yes | Yes | Optional | Yes | Challenge may consume separately | High learning value |
| `SpeakingPracticeCompleted` | Yes | Yes | Yes | Yes | Challenge may consume separately | MVP if speaking exists |
| `ListeningPracticeCompleted` | Yes | Yes | Yes | Yes | Challenge may consume separately | MVP if listening exists |
| `ChallengeTaskCompleted` | Yes | Yes | Yes if task is meaningful learning | Yes | No | Challenge is source of completion |
| `WeeklyMissionCompleted` | Yes | Yes | Usually No | Yes | No | Mission reward; not necessarily streak activity |
| `DailyGoalCompleted` | Not owned | N/A | N/A | N/A | N/A | Daily goals are Challenge/Task concerns |
| `AppOpened` | No | No | No | No | No | Analytics only |

---

## 6. Use Case Matrix

### 6.1 Learner Use Cases

| ID | Use Case | Result |
| --- | --- | --- |
| UC-L-01 | Earn XP after completing a meaningful learning activity | XP transaction created and stats updated |
| UC-L-02 | See XP reward summary after lesson/review/task | UI shows XP, bonus, level progress, streak, badges |
| UC-L-03 | Level up after gaining enough XP | New level is saved and shown |
| UC-L-04 | Maintain streak after meaningful daily activity | Streak is updated once per local day |
| UC-L-05 | Unlock achievement after milestone | Badge is unlocked and shown |
| UC-L-06 | View gamification profile | Learner sees XP, level, streak, achievements |
| UC-L-07 | View recent XP history | Learner sees recent reward transactions |

### 6.2 System Use Cases

| ID | Use Case | Result |
| --- | --- | --- |
| UC-S-01 | Process rewardable event | Event normalized and reward processed |
| UC-S-02 | Ignore non-rewardable event | No XP transaction created |
| UC-S-03 | Prevent duplicate reward | Idempotency prevents duplicate XP |
| UC-S-04 | Calculate XP from reward context | XP plan is resolved independent of source module |
| UC-S-05 | Apply anti-farming caps | Repeated/low-value rewards reduced or skipped |
| UC-S-06 | Update user gamification stats | Aggregated XP state remains fast to read |
| UC-S-07 | Check level progression | Level updated if threshold crossed |
| UC-S-08 | Update streak | Meaningful activity day is counted |
| UC-S-09 | Unlock achievements | UserAchievement created if criteria met |

### 6.3 Challenge/Task Integration Use Cases

| ID | Use Case | Result |
| --- | --- | --- |
| UC-C-01 | Reward completed daily task | ChallengeTaskCompleted grants XP |
| UC-C-02 | Reward weekly mission completion | WeeklyMissionCompleted grants larger XP |
| UC-C-03 | Do not calculate task progress in Gamification | Challenge remains task progress owner |
| UC-C-04 | Prevent duplicate task reward | Task completion retries do not duplicate XP |

### 6.4 Admin / Config Use Cases

| ID | Use Case | Result |
| --- | --- | --- |
| UC-A-01 | Configure XP rules | Future rewards use updated XP config |
| UC-A-02 | Configure level thresholds | Future level checks use updated thresholds |
| UC-A-03 | Configure achievements | New achievements can be unlocked |
| UC-A-04 | Configure Challenge task reward rules | Task/mission XP values can change |

---

## 7. Main Textual Flow Charts

### 7.1 Universal Reward Flow

1. A source module completes a meaningful learning activity.
2. The source module emits a domain event or calls `GamificationPublicService` with a rewardable event DTO.
3. Gamification normalizes the source event into a standard reward context.
4. The system validates whether the activity is rewardable.
5. The system checks idempotency to avoid duplicate XP.
6. The system resolves the XP rule for the activity type and reward scope.
7. The system calculates base XP and bonus XP from reward context.
8. The system applies repeat, cap, and anti-farming rules.
9. The system persists an XP transaction.
10. The system updates user gamification stats.
11. The system checks level progression.
12. The system updates streak if the event counts as meaningful daily activity.
13. The system checks achievement unlocks.
14. The system builds a reward summary for UI.

### 7.2 Lesson Completion Flow

```text
LessonCompleted
↓
RewardableEventInputDTO
↓
ProcessGamificationEventAction
↓
NormalizeRewardEventPipe
↓
ValidateRewardEligibilityPipe
↓
ResolveXPRewardPlanPipe
    base XP
    first completion bonus
    accuracy bonus
    difficulty bonus
↓
ApplyXPRewardPipe
    xp transaction
    stats update
    level check
    streak update
    achievement check
↓
BuildRewardSummaryPipe
↓
UI shows reward summary
```

### 7.3 Smart Review Completion Flow

```text
ReviewSessionCompleted
↓
Reward context:
    reviewed_items
    due_items_reviewed
    accuracy
    mastered_count
    mistake_resolved_count
↓
ProcessGamificationEventAction
↓
Resolve XP plan:
    base completion XP
    due item bonus
    accuracy bonus
    mastery bonus
    mistake resolution bonus
↓
Persist XP + stats
↓
Check level/streak/achievements
↓
Reward summary
```

### 7.4 Challenge Task Completion Flow

```text
Challenge system completes a task
↓
ChallengeTaskCompleted event
↓
Gamification receives event
↓
Validate reward eligibility
↓
Resolve task reward rule
↓
Award XP
↓
Update level/streak/achievements
↓
Reward summary
```

Important: Gamification does not calculate task progress. It only rewards completed task/mission events.

---

## 8. Technical Solution

### 8.1 Recommended Module Path

```text
Modules/Modules/Learn/Sub/Gamification/
```

This module should mirror the Learn submodule structure used by existing subfeatures such as Challenge and Smart Review.

### 8.2 Suggested Folder Structure

```text
Modules/Modules/Learn/Sub/Gamification/
├── Core/
│   ├── GamificationServiceProvider.php
│   ├── Config/
│   │   └── gamification.php
│   ├── Database/
│   │   ├── migrations/
│   │   ├── factories/
│   │   └── seeders/
│   ├── Enums/
│   │   ├── GamificationEventTypeEnum.php
│   │   ├── ActivityTypeEnum.php
│   │   ├── SourceTypeEnum.php
│   │   ├── RewardScopeEnum.php
│   │   ├── XPTransactionStatusEnum.php
│   │   ├── AchievementCategoryEnum.php
│   │   └── StreakStatusEnum.php
│   ├── Models/
│   │   ├── XPTransaction.php
│   │   ├── UserGamificationStat.php
│   │   ├── UserStreak.php
│   │   ├── Achievement.php
│   │   └── UserAchievement.php
│   ├── DTOs/
│   │   ├── Inputs/
│   │   │   └── RewardableEventInputDTO.php
│   │   ├── Contexts/
│   │   │   └── GamificationRewardContext.php
│   │   └── Results/
│   │       ├── XPRewardPlanDTO.php
│   │       ├── LevelProgressionResultDTO.php
│   │       ├── StreakUpdateResultDTO.php
│   │       ├── AchievementUnlockResultDTO.php
│   │       └── RewardSummaryDTO.php
│   ├── Actions/
│   │   └── ProcessGamificationEventAction.php
│   ├── Pipes/
│   │   └── RewardProcessing/
│   │       ├── NormalizeRewardEventPipe.php
│   │       ├── ValidateRewardEligibilityPipe.php
│   │       ├── ResolveXPRewardPlanPipe.php
│   │       ├── ApplyXPRewardPipe.php
│   │       └── BuildRewardSummaryPipe.php
│   ├── Services/
│   │   ├── GamificationEventApplicationService.php
│   │   ├── GamificationProfileQueryService.php
│   │   ├── AchievementQueryService.php
│   │   ├── XPHistoryQueryService.php
│   │   └── Domain/
│   │       ├── RewardEligibilityService.php
│   │       ├── RewardContextResolverService.php
│   │       ├── XPRuleService.php
│   │       ├── XPCalculationService.php
│   │       ├── XPCapService.php
│   │       ├── XPTransactionService.php
│   │       ├── GamificationStatsService.php
│   │       ├── LevelProgressionService.php
│   │       ├── StreakService.php
│   │       ├── AchievementService.php
│   │       ├── RewardSummaryService.php
│   │       └── GamificationConfigService.php
│   ├── Public/
│   │   └── GamificationPublicService.php
│   ├── Listeners/
│   │   ├── ProcessLessonCompletedRewardListener.php
│   │   ├── ProcessReviewSessionCompletedRewardListener.php
│   │   ├── ProcessQuizCompletedRewardListener.php
│   │   ├── ProcessChallengeTaskCompletedRewardListener.php
│   │   ├── ProcessWeeklyMissionCompletedRewardListener.php
│   │   ├── ProcessSpeakingPracticeCompletedRewardListener.php
│   │   └── ProcessListeningPracticeCompletedRewardListener.php
│   ├── Events/
│   │   ├── XPRewardGranted.php
│   │   ├── LevelUp.php
│   │   ├── StreakMaintained.php
│   │   ├── AchievementUnlocked.php
│   │   └── GamificationRewardProcessed.php
│   └── Jobs/
│       ├── ResetWeeklyXPJob.php
│       └── BackfillAchievementProgressJob.php
└── Gateway/
    ├── GamificationRouteServiceProvider.php
    ├── Controllers/Api/
    │   ├── LearnerGamificationProfileController.php
    │   ├── LearnerAchievementController.php
    │   └── LearnerXPHistoryController.php
    ├── Requests/
    ├── Resources/
    │   ├── GamificationProfileResource.php
    │   ├── AchievementResource.php
    │   ├── XPTransactionResource.php
    │   └── RewardSummaryResource.php
    └── Routes/
        └── api.php
```

---

## 9. Core Flow Implementation Details

## 9.1 `RewardableEventInputDTO`

### Purpose

Standard input contract used by source modules, listeners, and public services.

### Fields

| Field | Description |
| --- | --- |
| `userId` | Target learner |
| `eventType` | High-level event type |
| `activityType` | Learning activity type used for reward calculation |
| `sourceType` | Source entity type, such as lesson, review_session, challenge_task |
| `sourceId` | Source entity ID |
| `rewardScope` | Scope used for idempotency and repeat handling |
| `context` | Reward calculation payload |
| `idempotencyKey` | Optional external idempotency key |
| `occurredAt` | Event occurrence time |

### Example

```json
{
  "user_id": "user-1",
  "event_type": "learning_activity_completed",
  "activity_type": "lesson_completed",
  "source_type": "lesson",
  "source_id": "lesson-3",
  "reward_scope": "first_completion",
  "context": {
    "difficulty": "normal",
    "accuracy": 92,
    "first_completion": true,
    "duration_seconds": 420
  }
}
```

---

## 9.2 `GamificationRewardContext`

### Purpose

Mutable pipeline state object used internally by reward processing pipes.

### Must Contain

- User.
- Event type.
- Activity type.
- Source type and source ID.
- Reward scope.
- Raw context.
- Normalized context.
- Rewardability flags.
- Duplicate/idempotency flags.
- XP reward plan.
- XP transaction.
- User stats.
- Level progression result.
- Streak update result.
- Achievement unlock results.
- Reward summary payload.

### Rule

Do not use one global God DTO for future unrelated flows. This context is only for reward processing.

---

## 9.3 `ProcessGamificationEventAction`

### Responsibility

Top-level Action representing one intent: process a gamification reward event.

### Logic

```text
Input DTO
↓
Create GamificationRewardContext
↓
Run pipeline:
    NormalizeRewardEventPipe
    ValidateRewardEligibilityPipe
    ResolveXPRewardPlanPipe
    ApplyXPRewardPipe
    BuildRewardSummaryPipe
↓
Return RewardSummaryDTO
```

### Architectural Rule

Use `app(self::class)->handle($input)` instead of `new self` to support dependency injection and testing.

---

## 9.4 `NormalizeRewardEventPipe`

### Responsibility

Convert source-specific event data into normalized reward context.

### Logic

- Resolve user.
- Normalize event type.
- Normalize activity type.
- Normalize source type and source ID.
- Normalize context keys such as accuracy, score, difficulty, duration, first completion, mastered count.
- Generate idempotency key if not provided.
- Validate required source metadata exists.

### Must Not Do

- Must not calculate XP.
- Must not persist XP.
- Must not update stats.

---

## 9.5 `ValidateRewardEligibilityPipe`

### Responsibility

Decide whether the normalized event is eligible for reward processing.

### Logic

- Check if activity type is rewardable.
- Check if user is valid and can receive rewards.
- Check whether source metadata is present.
- Check idempotency using `XPTransactionService`.
- Mark context as already rewarded if duplicate.
- Stop or short-circuit reward application when duplicate/non-rewardable.

### Must Not Do

- Must not throw errors for safe duplicate retries.
- Must not create XP transactions.

---

## 9.6 `ResolveXPRewardPlanPipe`

### Responsibility

Build an XP reward plan using rules, context, bonuses, and caps.

### Logic

- Resolve XP rule from `XPRuleService`.
- Calculate base and bonus XP through `XPCalculationService`.
- Apply repeat/cap/farming adjustments through `XPCapService`.
- Build `XPRewardPlanDTO`.

### Must Not Do

- Must not persist database records.
- Must not update user stats.
- Must not use source module name as the formula.

---

## 9.7 `ApplyXPRewardPipe`

### Responsibility

Persist XP reward and update related gamification state.

### Logic

Inside a database transaction:

1. Create an idempotent XP transaction.
2. Update user gamification stats.
3. Check and apply level progression.
4. Update streak if activity is meaningful for streak.
5. Check and unlock achievements.

After commit:

- Emit `XPRewardGranted`.
- Emit `LevelUp` if level changed.
- Emit `StreakMaintained` if streak updated.
- Emit `AchievementUnlocked` for unlocked achievements.
- Emit `GamificationRewardProcessed`.

### Transaction Rule

The following must be atomic:

- XP transaction creation.
- User gamification stats update.
- Level update.
- Streak update.
- Achievement unlocks created as part of reward processing.

---

## 9.8 `BuildRewardSummaryPipe`

### Responsibility

Build UI-ready reward summary.

### Output Must Include

- XP gained.
- Base XP.
- Bonus XP.
- Bonus breakdown.
- Cap/reduction messages if any.
- Current total XP.
- Current level.
- Level-up result.
- Level progress percentage.
- Streak result.
- Unlocked achievements.
- User-facing reward messages.

---

## 10. Core / Domain Services

| Service | Responsibility | Used By |
| --- | --- | --- |
| `RewardEligibilityService` | Determines whether activity type is rewardable and whether user is eligible | `ValidateRewardEligibilityPipe` |
| `RewardContextResolverService` | Converts source payloads into normalized reward context | `NormalizeRewardEventPipe` |
| `XPRuleService` | Resolves XP rule based on activity type and reward scope | `ResolveXPRewardPlanPipe` |
| `XPCalculationService` | Calculates base XP and bonuses from context | `ResolveXPRewardPlanPipe` |
| `XPCapService` | Applies repeat, daily, activity, and anti-farming caps | `ResolveXPRewardPlanPipe` |
| `XPTransactionService` | Checks duplicate rewards and persists XP transactions idempotently | `ValidateRewardEligibilityPipe`, `ApplyXPRewardPipe` |
| `GamificationStatsService` | Updates aggregated total/daily/weekly/monthly XP stats | `ApplyXPRewardPipe` |
| `LevelProgressionService` | Calculates and applies level progression after XP changes | `ApplyXPRewardPipe`, profile query |
| `StreakService` | Updates streak once per user local day for meaningful activity | `ApplyXPRewardPipe` |
| `AchievementService` | Resolves relevant achievements and unlocks newly satisfied achievements | `ApplyXPRewardPipe` |
| `RewardSummaryService` | Builds reward summary payload | `BuildRewardSummaryPipe` |
| `GamificationConfigService` | Reads XP rules, level thresholds, streak rules, achievements config | All reward services |

---

## 11. XP Calculation Rules

### 11.1 General Formula

```text
Final XP = Base XP + Bonus XP - Cap/Repeat Adjustments
```

### 11.2 Base XP Inputs

- Activity type.
- Reward scope.
- Completion scope.
- Difficulty.
- Task/mission type.

### 11.3 Bonus Inputs

- Accuracy.
- First completion.
- Perfect completion.
- Mastered item count.
- Mistake resolved count.
- Hard difficulty.
- Meaningful effort.
- Weekly mission completion.

### 11.4 Cap / Anti-Farming Inputs

- Same source repeated.
- Same activity repeated too often.
- Very easy activity repeatedly completed.
- Daily cap per activity type.
- Max repeat XP for same source.

### 11.5 Non-Negative Rule

Final XP must never be negative.

---

## 12. Level Rules

### 12.1 Level Source

Level is calculated from `total_xp` only.

### 12.2 Level Is Not CEFR

Gamification level is separate from language proficiency level.

```text
Gamification Level ≠ CEFR Level
```

### 12.3 Level Flow

```text
XP transaction created
↓
User total_xp updated
↓
LevelProgressionService checks threshold
↓
If threshold crossed:
    current_level updated
    LevelUp result added to reward summary
```

### 12.4 MVP Level Thresholds

MVP may use config-based thresholds.

Example:

| Level | Required Total XP |
| --- | --- |
| 1 | 0 |
| 2 | 100 |
| 3 | 250 |
| 4 | 500 |
| 5 | 900 |
| 6 | 1400 |
| 7 | 2100 |
| 8 | 3000 |
| 9 | 4200 |
| 10 | 5600 |

---

## 13. Streak Rules

### 13.1 Meaningful Activity Rule

Streak only updates after meaningful completed learning activity.

Valid examples:

- Lesson completed.
- Review session completed.
- Quiz completed.
- Speaking practice completed.
- Listening practice completed.
- Challenge task completed if it represents meaningful learning.

Invalid examples:

- App opened.
- Lesson started.
- Dashboard viewed.
- Review session started.

### 13.2 Once Per Day Rule

A user can increase streak only once per local calendar day.

### 13.3 Timezone Rule

Streak must be calculated using user local date, not server date.

### 13.4 Streak Update Flow

```text
Meaningful reward event processed
↓
StreakService checks user local date
↓
If already counted today:
    no change
If last streak date was yesterday:
    current_streak += 1
If gap exists:
    current_streak = 1
Update longest_streak if needed
```

---

## 14. Achievement Rules

### 14.1 Achievement Unlocking

Achievements unlock when configured criteria are satisfied.

Examples:

- First lesson completed.
- 7-day streak.
- 100 XP earned.
- 10 review sessions completed.
- 50 cards mastered.
- 5 mistakes resolved.
- First weekly mission completed.

### 14.2 Relevant Achievement Rule

Do not evaluate all achievements for every event. Evaluate only relevant achievement categories.

Examples:

- `StreakMaintained` checks streak achievements.
- `ReviewSessionCompleted` checks review achievements.
- `XPRewardGranted` checks XP achievements.
- `ChallengeTaskCompleted` checks task achievements.

### 14.3 Duplicate Unlock Rule

A user must not unlock the same achievement twice.

---

## 15. Database Design

### 15.1 Required MVP Tables

```text
xp_transactions
user_gamification_stats
user_streaks
achievements
user_achievements
```

### 15.2 Optional / Phase 2 Tables

```text
user_achievement_progress
gamification_reward_summaries
gamification_event_logs
xp_rules
level_rules
```

For MVP, XP rules and level rules may live in config.

---

### 15.3 `xp_transactions`

Immutable XP ledger.

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `user_id` | UUID | FK to users |
| `event_type` | string | High-level event type |
| `activity_type` | string | Activity type used for reward rule |
| `source_type` | string | Source entity type |
| `source_id` | UUID/string | Source entity ID |
| `reward_scope` | string | Scope for idempotency/repeat handling |
| `idempotency_key` | string nullable | External or generated key |
| `base_xp` | integer | Base XP before bonuses |
| `bonus_xp` | integer | Bonus XP amount |
| `final_xp` | integer | Final XP after bonuses/caps |
| `reason` | string nullable | Human-readable reward reason |
| `metadata` | json nullable | Breakdown and source context |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |

Unique constraint:

```text
unique(user_id, activity_type, source_type, source_id, reward_scope)
```

### 15.4 `user_gamification_stats`

Fast read model for user XP and level.

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `user_id` | UUID | FK to users |
| `total_xp` | integer | Lifetime XP |
| `daily_xp` | integer | Current local day XP |
| `weekly_xp` | integer | Current week XP |
| `monthly_xp` | integer | Current month XP |
| `current_level` | integer | Current gamification level |
| `lifetime_reward_count` | integer | Number of rewarded activities |
| `last_rewarded_at` | timestamp nullable | Last XP reward time |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |

Unique constraint:

```text
unique(user_id)
```

### 15.5 `user_streaks`

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `user_id` | UUID | FK to users |
| `current_streak` | integer | Current streak days |
| `longest_streak` | integer | Longest streak days |
| `last_streak_date` | date nullable | Last counted local date |
| `last_meaningful_activity_at` | timestamp nullable | Last meaningful activity time |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |

Unique constraint:

```text
unique(user_id)
```

### 15.6 `achievements`

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `code` | string | Unique achievement code |
| `name` | string | Display name |
| `description` | text | Display description |
| `category` | string | xp, streak, lesson, review, challenge, mastery |
| `criteria` | json | Unlock criteria |
| `reward_xp` | integer nullable | Optional XP bonus |
| `is_active` | boolean | Active flag |
| `sort_order` | integer | Display order |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |

Unique constraint:

```text
unique(code)
```

### 15.7 `user_achievements`

| Field | Type | Description |
| --- | --- | --- |
| `id` | UUID | Primary key |
| `user_id` | UUID | FK to users |
| `achievement_id` | UUID | FK to achievements |
| `progress_value` | integer nullable | Current progress value if stored |
| `unlocked_at` | timestamp nullable | Unlock time |
| `metadata` | json nullable | Unlock context |
| `created_at` | timestamp | Created time |
| `updated_at` | timestamp | Updated time |

Unique constraint:

```text
unique(user_id, achievement_id)
```

---

## 16. API Design

Reward processing mostly happens through internal events/public services. Mobile-facing APIs are read-oriented.

### 16.1 Learner APIs

| Method | Endpoint | Controller | Purpose |
| --- | --- | --- | --- |
| GET | `/api/gamification/profile` | `LearnerGamificationProfileController@show` | Return XP, level, streak, achievement summary |
| GET | `/api/gamification/achievements` | `LearnerAchievementController@index` | Return locked/unlocked achievements |
| GET | `/api/gamification/xp-history` | `LearnerXPHistoryController@index` | Return recent XP transactions |

### 16.2 Internal Public Service

Other modules should integrate through domain events or this public service:

```php
GamificationPublicService::processEvent(RewardableEventInputDTO $event): RewardSummaryDTO
```

### 16.3 Example Reward Summary Response

```json
{
  "xp": {
    "base": 20,
    "bonus": 10,
    "total": 30,
    "bonus_breakdown": {
      "accuracy_bonus": 5,
      "first_completion_bonus": 5
    }
  },
  "level": {
    "old_level": 5,
    "current_level": 6,
    "leveled_up": true,
    "progress_percentage": 4
  },
  "streak": {
    "current_streak": 5,
    "updated_today": true
  },
  "achievements": [
    {
      "code": "first_lesson",
      "name": "First Step"
    }
  ],
  "messages": [
    "Lesson completed",
    "High accuracy bonus",
    "Level up!"
  ]
}
```

---

## 17. Events

### 17.1 Inbound Events

- `LessonCompleted`
- `UnitCompleted`
- `QuizCompleted`
- `ReviewSessionCompleted`
- `LeitnerCardMastered`
- `MistakeResolved`
- `SpeakingPracticeCompleted`
- `ListeningPracticeCompleted`
- `ChallengeTaskCompleted`
- `WeeklyMissionCompleted`
- `ChallengeCompleted`

### 17.2 Internal Events

| Event | Purpose |
| --- | --- |
| `XPRewardGranted` | Fired after XP transaction is created |
| `LevelUp` | Fired when user reaches a new level |
| `StreakMaintained` | Fired when streak is counted for the day |
| `AchievementUnlocked` | Fired when an achievement is unlocked |
| `GamificationRewardProcessed` | Fired after full reward processing completes |

---

## 18. Configuration

### 18.1 `Core/Config/gamification.php`

MVP should use config-based rules before building admin CRUD.

Suggested config sections:

```php
return [
    'xp_rules' => [
        'lesson_completed' => [
            'base_xp' => 20,
            'first_completion_bonus' => 5,
            'high_accuracy_bonus' => 5,
            'high_accuracy_threshold' => 90,
            'repeat_multiplier' => 0.3,
        ],

        'review_session_completed' => [
            'base_xp' => 10,
            'per_due_item_xp' => 1,
            'high_accuracy_bonus' => 5,
            'mastered_card_bonus' => 5,
            'mistake_resolved_bonus' => 5,
        ],

        'challenge_task_completed' => [
            'base_xp' => 20,
        ],

        'weekly_mission_completed' => [
            'base_xp' => 100,
        ],
    ],

    'level_thresholds' => [
        1 => 0,
        2 => 100,
        3 => 250,
        4 => 500,
        5 => 900,
        6 => 1400,
    ],

    'caps' => [
        'max_repeat_xp_per_source_per_day' => 20,
        'max_daily_xp_from_repeats' => 100,
    ],
];
```

### 18.2 Hard-Code Rule

XP values, level thresholds, and cap rules must not be hard-coded in pipes or controllers.

---

## 19. Business Rules

| ID | Rule |
| --- | --- |
| BR-01 | XP must only be awarded for meaningful completed activities. |
| BR-02 | XP calculation must use normalized reward context, not just source module name. |
| BR-03 | Every XP reward must be idempotent. |
| BR-04 | Micro-interactions must not create XP transactions. |
| BR-05 | Repeated easy activities must receive reduced XP or be capped. |
| BR-06 | XP transactions are immutable ledger records. |
| BR-07 | User gamification stats must be updated transactionally with XP transaction creation. |
| BR-08 | Level check happens after XP stats update. |
| BR-09 | Streak must only count meaningful learning activities. |
| BR-10 | Streak can increase only once per user local day. |
| BR-11 | Challenge/Task system owns task progress; Gamification only rewards completion. |
| BR-12 | Achievements must not unlock twice for the same user. |
| BR-13 | Leaderboard and Coins are out of scope for MVP. |

---

## 20. State Flow

### 20.1 XP Transaction Flow

```text
Planned → Persisted → Included in Stats
```

XP transactions should not be updated after creation except metadata corrections through controlled admin/debug flows.

### 20.2 Level Flow

```text
Current Level → XP Applied → Threshold Checked → Same Level / Level Up
```

### 20.3 Streak Flow

```text
No Activity Today → Meaningful Activity → Day Counted
Already Counted Today → Additional Activity → No Streak Increment
Missed Day → New Activity → Streak Reset to 1
```

### 20.4 Achievement Flow

```text
Locked → Progressing → Unlocked
```

---

## 21. Idempotency & Duplicate Handling

| Area | Rule |
| --- | --- |
| XP Reward | `unique(user_id, activity_type, source_type, source_id, reward_scope)` prevents duplicate XP |
| Source Event Retry | Safe duplicate retries must not throw user-facing errors |
| Challenge Reward | Same completed task/mission must not grant XP twice |
| Level Up | Level should not be increased twice for the same XP threshold |
| Streak | Same local day must not increase streak multiple times |
| Achievement | Same achievement must not unlock twice |

---

## 22. Transaction & Side Effect Rules

| Rule | Description |
| --- | --- |
| TX-01 | XP transaction and gamification stats update must be atomic. |
| TX-02 | Level, streak, and achievement updates produced by the same reward should be part of the same transaction when possible. |
| TX-03 | External side effects must run after commit. |
| TX-04 | Internal events can be dispatched after commit. |
| TX-05 | Reward summary should be built from persisted state. |

---

## 23. Query Services

### 23.1 `GamificationProfileQueryService`

Returns:

- Total XP.
- Current level.
- Level progress.
- Current streak.
- Longest streak.
- Weekly XP.
- Achievement counts.
- Recent reward summary.

### 23.2 `AchievementQueryService`

Returns:

- Unlocked achievements.
- Locked achievements.
- Progress values.
- Categories.

### 23.3 `XPHistoryQueryService`

Returns recent XP transactions for learner history.

---

## 24. UI Screens & States

### 24.1 Screens

| Screen | Purpose |
| --- | --- |
| Reward Summary | Shown after lesson/review/task completion |
| Gamification Profile Card | Shows level, XP, streak on home/profile |
| Achievement List | Shows badges and progress |
| XP History | Shows recent XP rewards |

### 24.2 Reward Summary UI Data

- XP gained.
- Bonus breakdown.
- Level progress.
- Level-up state.
- Streak state.
- Achievement unlocks.
- Main congratulation message.

### 24.3 UI State Matrix

| Screen | Loading | Empty | Error | Success |
| --- | --- | --- | --- | --- |
| Profile | Skeleton | New user stats | Retry | XP/level/streak shown |
| Achievements | Skeleton | No achievements configured | Retry | Achievement list shown |
| XP History | Skeleton | No rewards yet | Retry | Recent rewards shown |
| Reward Summary | Loading summary | No reward granted | Retry/continue | Reward summary shown |

---

## 25. Non-Functional Requirements

| ID | Requirement |
| --- | --- |
| NFR-01 | Reward processing should be idempotent and retry-safe. |
| NFR-02 | Reward processing should feel near real-time for core activities. |
| NFR-03 | Profile query should be fast and read from aggregated stats. |
| NFR-04 | XP calculation services must be unit-testable. |
| NFR-05 | The system must avoid creating XP transactions for micro-interactions. |
| NFR-06 | The system must support future admin-managed rules without rewriting core flow. |
| NFR-07 | The system must use user local date for streak calculations. |
| NFR-08 | The system must not depend on Leaderboard or Coins. |

---

## 26. MVP Scope

### Included in MVP

- Gamification module foundation.
- XP transactions.
- User gamification stats.
- Config-based XP rules.
- Config-based level thresholds.
- Level progression.
- Streak tracking.
- Basic achievements.
- Reward summary.
- ChallengeTaskCompleted reward integration.
- WeeklyMissionCompleted reward integration.
- Learner profile API.
- Achievement API.
- XP history API.

### Not Included in MVP

- Leaderboard / League.
- Coins / Gems / Shop.
- Standalone Daily Goal engine.
- Task/Mission definition and progress calculation.
- Admin CRUD for XP rules.
- Advanced reward analytics.
- Social challenges.
- Season pass.

---

## 27. Phase 2 Extensions

- Admin panel for XP rules.
- Admin panel for achievements.
- Admin panel for level thresholds.
- Achievement progress backfill.
- More detailed reward analytics.
- Writing and conversation reward events.
- Dynamic XP rules based on learner level.
- More advanced anti-farming detection.
- Optional social features later, but not Leaderboard in current roadmap.

---

## 28. Testing Strategy

### 28.1 Unit Tests

| Target | Test Focus |
| --- | --- |
| `RewardEligibilityService` | Rewardable/non-rewardable activity types |
| `XPRuleService` | Correct rule resolution |
| `XPCalculationService` | Base XP, bonus XP, context-based calculation |
| `XPCapService` | Repeat reductions and caps |
| `XPTransactionService` | Idempotency and transaction creation |
| `GamificationStatsService` | XP aggregate updates |
| `LevelProgressionService` | Threshold crossing and level progression |
| `StreakService` | Local date and once-per-day logic |
| `AchievementService` | Unlock logic and duplicate prevention |

### 28.2 Pipeline Tests

| Pipeline Step | Test Focus |
| --- | --- |
| `NormalizeRewardEventPipe` | Converts source payload to normalized context |
| `ValidateRewardEligibilityPipe` | Skips non-rewardable and duplicate events |
| `ResolveXPRewardPlanPipe` | Builds correct XP plan |
| `ApplyXPRewardPipe` | Persists XP, updates stats, checks level/streak/achievements |
| `BuildRewardSummaryPipe` | Returns UI-ready reward summary |

### 28.3 Feature Tests

- LessonCompleted grants XP once.
- Duplicate LessonCompleted does not grant duplicate XP.
- ReviewSessionCompleted grants context-based XP.
- ChallengeTaskCompleted grants XP but does not own task progress.
- WeeklyMissionCompleted grants larger XP.
- XP reward updates total/daily/weekly XP.
- XP reward triggers level up when threshold crossed.
- Meaningful activity updates streak once per day.
- Achievement unlocks once.
- AppOpened does not grant XP.
- LessonStarted does not grant XP.

### 28.4 Edge Cases

- Duplicate event retries.
- Missing source ID.
- Inactive user.
- Invalid activity type.
- Final XP becomes zero after caps.
- Same activity repeated many times.
- Timezone boundary near midnight.
- Achievement already unlocked.
- Level threshold changed in config.
- Challenge event arrives before source model is available.

---

## 29. Implementation Phasing

### Phase 1 — Foundation

- Create module folder.
- Create config file.
- Create enums.
- Create DTOs.
- Create migrations/models/factories.
- Register service provider.
- Create basic route provider and read routes.

### Phase 2 — XP Engine

- Implement `ProcessGamificationEventAction`.
- Implement reward processing pipes.
- Implement XP services.
- Implement XP transaction persistence.
- Implement gamification stats update.
- Add unit and feature tests for XP.

### Phase 3 — Level + Streak

- Implement `LevelProgressionService`.
- Implement `StreakService`.
- Add level/streak to reward summary.
- Add profile query outputs.

### Phase 4 — Achievements

- Implement achievement models and seed basic achievements.
- Implement `AchievementService`.
- Add achievement unlocks to reward processing.
- Add achievement API.

### Phase 5 — Challenge/Task Integration

- Add listeners for `ChallengeTaskCompleted` and `WeeklyMissionCompleted`.
- Ensure Challenge owns progress.
- Reward completed tasks/missions idempotently.

### Phase 6 — Learning Integrations

- Add listeners/public service calls for LessonCompleted, ReviewSessionCompleted, QuizCompleted, SpeakingPracticeCompleted, ListeningPracticeCompleted.

### Phase 7 — Admin / Improvements

- Add admin rules management if needed.
- Add reward analytics.
- Add achievement backfill.

---

## 30. Final Architecture Summary

Gamification should be implemented as an event-driven motivation engine:

```text
Source Modules
Lesson / SmartReview / Quiz / Speaking / Listening / Challenge
        ↓
Domain Events or Public Service Calls
        ↓
GamificationEventApplicationService
        ↓
ProcessGamificationEventAction
        ↓
Reward Processing Pipeline
        ↓
NormalizeRewardEventPipe
ValidateRewardEligibilityPipe
ResolveXPRewardPlanPipe
ApplyXPRewardPipe
BuildRewardSummaryPipe
        ↓
Core Services
XPRuleService
XPCalculationService
XPCapService
XPTransactionService
GamificationStatsService
LevelProgressionService
StreakService
AchievementService
        ↓
XP Transaction + Stats + Streak + Achievement
        ↓
Reward Summary
```

The key architectural rules are:

```text
1. Use event-driven reward processing.
2. Use one top-level Action for processing a gamification event.
3. Use semantic medium-grained pipes inside the pipeline.
4. Calculate XP from normalized reward context, not source module name.
5. Keep Challenge/Task ownership outside Gamification.
6. Keep Leaderboard and Coins out of scope.
7. Make all XP rewards idempotent.
8. Do not reward micro-interactions.
9. Keep rules in config/admin settings, not hard-coded in pipes.
10. Use query services for profile, achievements, and XP history.
```
