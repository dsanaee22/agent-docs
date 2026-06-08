# Laravel Migration Style Rules

A set of conventions to keep migration files readable, consistent, and easy to understand at a glance.

---

## 1. Group columns by responsibility

Columns that serve the same purpose belong together. Do not scatter related columns across the schema definition.

**Order to follow:**

1. Primary key
2. Foreign keys
3. Core domain fields (type, status, etc.)
4. Timestamps (started_at, completed_at, etc.)
5. Counter / numeric fields
6. Optional / metadata fields
7. Idempotency / deduplication fields
8. Laravel timestamps (`$table->timestamps()`)

```php
// ✅ Good
$table->bigIncrements('id');
$table->unsignedBigInteger('user_id');

$table->string('type', 50);
$table->string('status', 30)->default('active');

$table->timestamp('started_at')->nullable();
$table->timestamp('completed_at')->nullable();

$table->unsignedInteger('total_items')->default(0);
$table->unsignedInteger('answered_count')->default(0);

$table->json('metadata')->nullable();
$table->string('idempotency_key', 64)->nullable();

$table->timestamps();
```

---

## 2. Add a blank line between groups

A single blank line between logical groups makes the schema scannable without any extra tooling.

```php
// ❌ Hard to scan
$table->bigIncrements('id');
$table->string('type', 50);
$table->unsignedInteger('total_items')->default(0);
$table->timestamp('started_at')->nullable();
$table->json('metadata')->nullable();
$table->timestamps();

// ✅ Easy to scan
$table->bigIncrements('id');
$table->unsignedBigInteger('user_id');

$table->string('type', 50);
$table->string('status', 30)->default('active');

$table->timestamp('started_at')->nullable();
$table->timestamp('completed_at')->nullable();

$table->unsignedInteger('total_items')->default(0);
$table->unsignedInteger('correct_count')->default(0);

$table->json('metadata')->nullable();

$table->timestamps();
```

---

## 3. Declare foreign keys next to their column

Define the foreign key constraint on the line immediately after the column it references, so the relationship is obvious without jumping around the file.

```php
// ❌ Foreign key defined far away from the column
$table->unsignedBigInteger('user_id');
$table->string('type', 50);
// ... many lines later ...
$table->foreign('user_id')->references('id')->on('users')->cascadeOnDelete();

// ✅ Foreign key defined right after the column
$table->unsignedBigInteger('user_id');
$table->foreign('user_id')->references('id')->on('users')->cascadeOnDelete();
```

---

## 4. Use inline comments to describe allowed values

When a column accepts a fixed set of values, list them in a comment directly above the column. This saves the reader a trip to the codebase.

```php
// session type: daily, quick, weak_items, at_risk, lesson_review, custom
$table->string('type', 50);

// session status: active, completed, abandoned
$table->string('status', 30)->default('active');
```

---

## 5. Separate indexes from column definitions

Place all index definitions at the bottom of the schema closure, separated by a blank line and a section divider comment. Mixing indexes into the column list makes both harder to read.

```php
$table->timestamps();

/*
|--------------------------------------------------------------------------
| Indexes
|--------------------------------------------------------------------------
*/

$table->index(['user_id', 'status', 'started_at'], 'review_sessions_user_status_started_idx');
$table->index(['user_id', 'type', 'started_at'],   'review_sessions_user_type_started_idx');
$table->index(['status', 'completed_at'],           'review_sessions_status_completed_idx');
```

---

## 6. Add a comment above each index explaining its purpose

A one-line comment above each index tells the next developer why it exists, which matters more than what columns it covers (that is already visible).

```php
// Main query: find a user's active or recent sessions.
$table->index(['user_id', 'status', 'started_at'], 'review_sessions_user_status_started_idx');

// Analytics and session history queries, filtered by type.
$table->index(['user_id', 'type', 'started_at'], 'review_sessions_user_type_started_idx');

// Cleanup and retention jobs that scan by status and completion time.
$table->index(['status', 'completed_at'], 'review_sessions_status_completed_idx');
```

---

## 7. Name indexes and unique constraints explicitly

Always provide a custom name as the second argument. Auto-generated names are long, inconsistent, and break when columns are renamed.

```php
// ❌ Auto-generated name — fragile and unreadable in logs
$table->index(['user_id', 'status', 'started_at']);

// ✅ Explicit name — clear and stable
$table->index(['user_id', 'status', 'started_at'], 'review_sessions_user_status_started_idx');
```

**Naming convention:** `{table}_{columns}_{type}` where type is `idx`, `unique`, or `fk`.

---

## 8. Explain non-obvious constraints with a block comment

When a constraint has a subtle reason behind it (like allowing multiple NULLs for idempotency), add a block comment above it. Do not leave clever behavior silent.

```php
/*
|--------------------------------------------------------------------------
| Idempotency
|--------------------------------------------------------------------------
|
| Multiple NULL values are permitted in most databases, so normal requests
| without an idempotency_key will not conflict with each other. When a key
| is provided, the unique constraint prevents duplicate session creation
| during mobile or network retries.
|
*/

$table->unique(['user_id', 'idempotency_key'], 'review_sessions_user_idempotency_unique');
```

---

## Full Example

Applying all rules to the `review_sessions` table:

```php
Schema::create('review_sessions', function (Blueprint $table) {

    $table->bigIncrements('id');

    $table->unsignedBigInteger('user_id');
    $table->foreign('user_id')->references('id')->on('users')->cascadeOnDelete();

    // session type: daily, quick, weak_items, at_risk, lesson_review, custom
    $table->string('type', 50);

    // session status: active, completed, abandoned
    $table->string('status', 30)->default('active');

    $table->timestamp('started_at')->nullable();
    $table->timestamp('completed_at')->nullable();

    $table->unsignedInteger('total_items')->default(0);
    $table->unsignedInteger('answered_count')->default(0);
    $table->unsignedInteger('correct_count')->default(0);
    $table->unsignedInteger('wrong_count')->default(0);
    $table->unsignedInteger('hard_count')->default(0);
    $table->unsignedInteger('again_count')->default(0);

    $table->unsignedInteger('estimated_minutes')->nullable();
    $table->unsignedInteger('duration_seconds')->nullable();

    // Store session filters, limits, selected modes, client context, etc.
    $table->json('metadata')->nullable();

    // Prevent duplicate session creation during mobile/network retries.
    $table->string('idempotency_key', 64)->nullable();

    $table->timestamps();

    /*
    |--------------------------------------------------------------------------
    | Indexes
    |--------------------------------------------------------------------------
    */

    // Main query: find a user's active or recent sessions.
    $table->index(
        ['user_id', 'status', 'started_at'],
        'review_sessions_user_status_started_idx'
    );

    // Analytics and session history queries, filtered by type.
    $table->index(
        ['user_id', 'type', 'started_at'],
        'review_sessions_user_type_started_idx'
    );

    // Cleanup and retention jobs that scan by status and completion time.
    $table->index(
        ['status', 'completed_at'],
        'review_sessions_status_completed_idx'
    );

    /*
    |--------------------------------------------------------------------------
    | Idempotency
    |--------------------------------------------------------------------------
    |
    | Multiple NULL values are permitted in most databases, so normal requests
    | without an idempotency_key will not conflict with each other. When a key
    | is provided, the unique constraint prevents duplicate session creation
    | during mobile or network retries.
    |
    */

    $table->unique(
        ['user_id', 'idempotency_key'],
        'review_sessions_user_idempotency_unique'
    );

});
```