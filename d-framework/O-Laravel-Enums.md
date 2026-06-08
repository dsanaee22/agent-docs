# Laravel Enum Style Rules

A set of conventions to keep enum files self-documenting, consistent, and immediately
understandable to anyone reading the codebase for the first time.

---

## 1. Always use the EnumToArray trait

Every enum must use the `EnumToArray` trait. This gives every enum a consistent set of
utilities (`names()`, `values()`, `array()`, `findByName()`, `options()`) usable across
validation, select boxes, API responses, and seeders without duplicating logic.

```php
// ❌ Enum with no trait — every consumer has to roll their own utility
enum SessionType: string
{
    case Daily = 'daily';
    case Quick = 'quick';
}

// ✅ Trait attached — full utility set available everywhere
enum SessionType: string
{
    use EnumToArray;

    case Daily = 'daily';
    case Quick = 'quick';
}
```

---

## 2. Every enum class must have a doc-block explaining its purpose

A brief class-level doc-block should answer three things: what this enum represents,
where it is used, and what it maps to in the database or system. Keep it to 2–3 lines.
A reader should not need to search the codebase to understand what the enum is for.

```php
// ❌ No explanation — forces the reader to hunt for context
enum SessionType: string
{
    use EnumToArray;

    case Daily = 'daily';
}

// ✅ Brief doc-block answers what, where, and why
/**
 * Represents the type of a flashcard review session.
 * Stored in the `type` column of the `review_sessions` table.
 * Used to control session behaviour, item limits, and analytics grouping.
 */
enum SessionType: string
{
    use EnumToArray;

    case Daily = 'daily';
}
```

---

## 3. Every case must have an inline comment explaining what it represents

Each case should have a one-line comment directly above it describing what the case
means in business or domain terms — not just a restatement of the name. A reader
should understand the behaviour or context of a case without opening another file.

```php
// ❌ Cases with no explanation — name alone is not enough
enum SessionType: string
{
    use EnumToArray;

    case Daily     = 'daily';
    case WeakItems = 'weak_items';
    case AtRisk    = 'at_risk';
}

// ✅ Each case explains its domain meaning in plain language
enum SessionType: string
{
    use EnumToArray;

    // Standard daily review session, capped at the configured daily_max_items limit.
    case Daily = 'daily';

    // Targets only cards the user has answered incorrectly multiple times.
    case WeakItems = 'weak_items';

    // Targets cards approaching their review deadline that risk dropping a box level.
    case AtRisk = 'at_risk';
}
```

---

## 4. Add a blank line between each case

Each case is a distinct domain concept. A blank line between cases gives the inline
comment visual separation and makes the case list easier to scan.

```php
// ❌ All cases packed together — hard to read with comments
enum SessionType: string
{
    use EnumToArray;
    // Standard daily review session.
    case Daily = 'daily';
    // Quick focused session for short practice.
    case Quick = 'quick';
    // Targets only weak cards.
    case WeakItems = 'weak_items';
}

// ✅ One blank line between cases — clean and scannable
enum SessionType: string
{
    use EnumToArray;

    // Standard daily review session, capped at the configured daily_max_items limit.
    case Daily = 'daily';

    // Short focused session for quick on-the-go practice.
    case Quick = 'quick';

    // Targets only cards the user has answered incorrectly multiple times.
    case WeakItems = 'weak_items';
}
```

---

## 5. Define translationPrefix() whenever the enum is used in a select box

Any enum that appears in a UI select box or is returned as options via an API must
implement `translationPrefix()`. This keeps label resolution consistent and avoids
hard-coded strings scattered across controllers, form requests, or Blade files.

```php
// ❌ Label resolved ad-hoc at the call site — duplicated and fragile
SessionType::values()->map(fn ($v) => __('my_module::labels.status.' . $v));

// ✅ translationPrefix() defined on the enum — one place, always consistent
enum SessionType: string
{
    use EnumToArray;

    // ...cases...

    /**
     * Translation key prefix for select box labels.
     * Keys resolve as: enums::labels.session_type.options.{value}
     */
    protected static function translationPrefix(): string
    {
        return 'enums::labels.session_type.options.';
    }
}

// Call site is now clean everywhere:
SessionType::options();
```

---

## Full Example

```php
<?php

namespace App\Enums;

use App\Traits\EnumToArray;

/**
 * Represents the type of a flashcard review session.
 * Stored in the `type` column of the `review_sessions` table.
 * Used to control session behaviour, item limits, and analytics grouping.
 */
enum SessionType: string
{
    use EnumToArray;

    // Standard daily review session, capped at the configured daily_max_items limit.
    case Daily = 'daily';

    // Short focused session for quick on-the-go practice.
    case Quick = 'quick';

    // Targets only cards the user has answered incorrectly multiple times.
    case WeakItems = 'weak_items';

    // Targets cards approaching their review deadline that risk dropping a box level.
    case AtRisk = 'at_risk';

    // Reviews all cards belonging to a specific lesson.
    case Lesson = 'lesson_review';

    // User-defined session with custom filters and item selection.
    case Custom = 'custom';

    /**
     * Translation key prefix for select box labels.
     * Keys resolve as: enums::labels.session_type.options.{value}
     */
    protected static function translationPrefix(): string
    {
        return 'enums::labels.session_type.options.';
    }
}
```