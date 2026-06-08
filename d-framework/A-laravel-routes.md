# API Route Naming Rules

## Versioning — Handled in RouteServiceProvider, Not Route Files

Versioning is **never written in route files**. It is applied once in `RouteServiceProvider` as a global prefix. Route files stay clean and version-unaware.

```php
// ✅ RouteServiceProvider — version applied once here
Route::prefix('api/v1')
    ->middleware('api')
    ->group(base_path('routes/api.php'));
```

```php
// ✅ Route file — no version, clean
Route::middleware('auth:sanctum')
    ->prefix('learner')
    ->group(function () {
        Route::get('/courses', [LearnerCourseController::class, 'index'])
            ->name('api.v1.learner.courses.index');
    });
```

```php
// ❌ Wrong — version hardcoded in route file
Route::prefix('api/v1/learner')->group(function () { ... });
```

When introducing `v2`, only the provider changes — route files are untouched.

Route names include the version: `api.v1.{role}.{resource}.{action}`

---

## 1 — Use Prefixes to Eliminate Repetition

If multiple routes share a segment, group them under a prefix — never repeat the segment.

```php
// ❌ Repetition
Route::get('/me/course-preferences', ...);
Route::put('/me/course-preferences', ...);
Route::get('/me/chapters', ...);
Route::get('/me/course-levels', ...);

// ✅ Grouped
Route::prefix('me')->group(function () {
    Route::get('/course-preferences', ...);
    Route::put('/course-preferences', ...);
    Route::get('/chapters', ...);
    Route::get('/course-levels', ...);
});
```

---

## 2 — Route Names Follow the URL

Route names mirror the URL exactly, using dot notation.

```
api.v1.{role}.{resource}.{action}
api.v1.{role}.me.{resource}.{action}
```

Standard actions: `index`, `show`, `store`, `update`, `destroy`

```php
// ✅ Correct
'api.v1.learner.courses.index'
'api.v1.learner.me.course-preferences.show'
'api.v1.learner.me.course-preferences.update'
'api.v1.learner.me.chapters.index'

// ❌ Wrong
'api.learner.getUserCourses'        // verb, no structure, no version
'api.v1.learner.me.courses.get'     // 'get' is not a standard action
'learner.courses'                   // missing prefix entirely
```

---

## 3 — HTTP Verb Defines the Action, Not the URL

Never put verbs in URLs. The HTTP method carries the intent.

| Intent | Verb | URL |
|---|---|---|
| List resources | GET | `/courses` |
| Get one resource | GET | `/courses/{id}` |
| Create | POST | `/courses` |
| Full replace | PUT | `/me/course-preferences` |
| Partial update | PATCH | `/me/course-preferences` |
| Delete | DELETE | `/me/course-preferences` |

```php
// ❌ Verb in URL
Route::get('/me/sync-courses', ...);
Route::post('/me/update-preferences', ...);

// ✅ Verb carried by HTTP method
Route::put('/me/course-preferences', ...);
```

---

## 4 — Comments Are Mandatory, One Line Per Route

Every route must have exactly one line explaining:
- What data it returns or mutates
- Any non-obvious query parameters

```php
// ✅ Correct
// Published course catalog — available to all authenticated learners
Route::get('/courses', [LearnerCourseController::class, 'index'])
    ->name('api.v1.learner.courses.index');

// Chapters + lessons for a selected course (query: ?course_id)
Route::get('/me/chapters', [LearnerCourseController::class, 'showChapters'])
    ->name('api.v1.learner.me.chapters.index');

// ❌ No comment — why does this exist? What does it return?
Route::get('/me/course-levels', [LearnerCourseController::class, 'showLevels'])
    ->name('api.v1.learner.me.course-levels.index');
```

---

## 5 — Controller Method Names Are Verbs + Noun

Controller methods should read like plain English. No `get` prefix — the HTTP verb provides that context.

| Action | ✅ Correct | ❌ Wrong |
|---|---|---|
| List courses | `index` | `getCourses` |
| Show preferences | `showPreferences` | `getUserCourses` |
| Sync preferences | `syncPreferences` | `syncUserCourses` |
| Show chapters | `showChapters` | `getCourseDetails` |
| Show levels | `showLevels` | `getCourseLevels` |

For non-CRUD operations where a standard name doesn't fit, use a descriptive verb:
`syncPreferences`, `approveRequest`, `publishCourse`

---

## 6 — Middleware Is Declared at the Group Level

Never attach middleware to individual routes unless that route genuinely needs different middleware. Apply it once to the group.

```php
// ❌ Repeated on every route
Route::get('/courses', ...)->middleware('auth:sanctum');
Route::get('/me/chapters', ...)->middleware('auth:sanctum');
Route::put('/me/course-preferences', ...)->middleware('auth:sanctum');

// ✅ Applied once to the group
Route::middleware('auth:sanctum')->prefix('learner')->group(function () {
    Route::get('/courses', ...);
    Route::get('/me/chapters', ...);
    Route::put('/me/course-preferences', ...);
});
```

---

## 7 — One Controller Per Role + Resource

Never mix concerns in a single controller. Split by role and resource.

```php
// ❌ Wrong — one controller handling everything
class CourseController
{
    public function adminIndex() { ... }
    public function learnerIndex() { ... }
    public function sellerIndex() { ... }
}

// ✅ Correct — one controller per role
class Admin\CourseController { ... }
class Learner\CourseController { ... }
class Seller\CourseController { ... }
```

Route files reflect this:

```php
// routes/api/learner.php
Route::prefix('learner')->group(function () {
    Route::get('/courses', [Learner\CourseController::class, 'index']);
});

// routes/api/admin.php
Route::prefix('admin')->group(function () {
    Route::get('/courses', [Admin\CourseController::class, 'index']);
});
```

---

## 8 — Split Route Files by Role, Load in Provider

One route file per role. The provider loads them all. Never put every route in a single `api.php`.

```php
// ✅ RouteServiceProvider
Route::prefix('api/v1')->middleware('api')->group(function () {
    require base_path('routes/api/learner.php');
    require base_path('routes/api/seller.php');
    require base_path('routes/api/admin.php');
});
```

```
routes/
  api/
    learner.php
    seller.php
    admin.php
```

---

## Full Example — Applied

**RouteServiceProvider:**
```php
Route::prefix('api/v1')
    ->middleware('api')
    ->group(function () {
        require base_path('routes/api/learner.php');
    });
```

**routes/api/learner.php:**
```php
Route::middleware('auth:sanctum')
    ->prefix('learner')
    ->group(function () {

        // Published course catalog — available to all authenticated learners
        Route::get('/courses', [LearnerCourseController::class, 'index'])
            ->name('api.v1.learner.courses.index');

        Route::prefix('me')->group(function () {

            // Learner's selected course preferences
            Route::get('/course-preferences', [LearnerCourseController::class, 'showPreferences'])
                ->name('api.v1.learner.me.course-preferences.show');

            // Replace learner's course preferences (full sync)
            Route::put('/course-preferences', [LearnerCourseController::class, 'syncPreferences'])
                ->name('api.v1.learner.me.course-preferences.update');

            // Chapters + lessons for a selected course (query: ?course_id)
            Route::get('/chapters', [LearnerCourseController::class, 'showChapters'])
                ->name('api.v1.learner.me.chapters.index');

            // Language levels linked to a selected course (query: ?course_id)
            Route::get('/course-levels', [LearnerCourseController::class, 'showLevels'])
                ->name('api.v1.learner.me.course-levels.index');
        });
    });
```

---

## Quick Reference

| Rule | Do | Don't |
|---|---|---|
| Versioning | Provider only, once | Hardcode in route files |
| Repeated segments | `prefix()` group | Repeat in every route |
| Route names | `api.v1.role.resource.action` | Free-form, no version |
| HTTP actions | `index store update destroy` | Verbs in URLs |
| Comments | One line per route | No comment |
| Controller methods | `index`, `showPreferences` | `getCourses`, `getUserData` |
| Middleware | On the group | On every individual route |
| Controllers | One per role + resource | Mixed roles in one controller |
| Route files | One per role, loaded in provider | Everything in `api.php` |