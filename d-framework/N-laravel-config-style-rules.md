# Laravel Config File Style Rules

A set of conventions to keep config files readable, self-documenting, and safe to modify without fear of breaking something unintended.

---

## 1. Every top-level key must have a Laravel-style block comment

Each section of the config array should be preceded by a full divider comment that explains what the key does, not just what it is called. A reader should understand the purpose without opening the Laravel docs.

```php
// ❌ No comment — forces the reader to guess or look it up
'default' => env('DB_CONNECTION', 'mysql'),

// ✅ Block comment explains what "default" actually controls
/*
|--------------------------------------------------------------------------
| Default Database Connection Name
|--------------------------------------------------------------------------
|
| Here you may specify which of the database connections below you wish
| to use as your default connection for all database work. Of course
| you may use many connections at once using the Database library.
|
*/

'default' => env('DB_CONNECTION', 'mysql'),
```

---

## 2. Blank line between the closing comment and the key

Always leave one blank line between the end of the block comment and the key it describes. This separates the explanation from the value visually.

```php
// ❌ Comment runs directly into the value
/*
|--------------------------------------------------------------------------
| Default Database Connection Name
|--------------------------------------------------------------------------
*/
'default' => env('DB_CONNECTION', 'mysql'),

// ✅ Blank line gives breathing room
/*
|--------------------------------------------------------------------------
| Default Database Connection Name
|--------------------------------------------------------------------------
*/

'default' => env('DB_CONNECTION', 'mysql'),
```

---

## 3. Blank line between each top-level section

Every top-level key in the config array should be separated from the next by at least one blank line (the block comment itself provides natural spacing). Do not run sections back to back.

```php
// ❌ Sections packed together
'default' => env('DB_CONNECTION', 'mysql'),
'connections' => [...],
'migrations' => 'migrations',
'redis' => [...],

// ✅ Each section breathes
'default' => env('DB_CONNECTION', 'mysql'),

/*
|--------------------------------------------------------------------------
| Database Connections
|--------------------------------------------------------------------------
...
*/

'connections' => [...],

/*
|--------------------------------------------------------------------------
| Migration Repository Table
|--------------------------------------------------------------------------
...
*/

'migrations' => 'migrations',
```

---

## 4. Group related connections together inside nested arrays

When a key holds multiple named entries (like `connections` or `redis`), keep related entries together and add a blank line between each entry. Do not mix drivers or purposes without visual separation.

```php
'connections' => [

    'sqlite' => [
        'driver'   => 'sqlite',
        'database' => env('DB_DATABASE', database_path('database.sqlite')),
        // ...
    ],

    'mysql' => [
        'driver' => 'mysql',
        'host'   => env('DB_HOST', '127.0.0.1'),
        // ...
    ],

    'pgsql' => [
        'driver' => 'pgsql',
        'host'   => env('DB_HOST', '127.0.0.1'),
        // ...
    ],

],
```

---

## 5. Custom connections must be visually separated and commented

Any connection that is not a Laravel default (e.g. `mysql_testing`, a read replica, a reporting DB) must have a comment above it explaining why it exists. A reader unfamiliar with the project should not have to guess.

```php
// ❌ Custom connection with no explanation
'mysql_testing' => [
    'driver'   => 'mysql',
    'database' => 'arstore_testing',
    // ...
],

// ✅ Comment explains the purpose
/*
|--------------------------------------------------------------------------
| Testing Connection
|--------------------------------------------------------------------------
|
| Separate MySQL connection used exclusively for the test suite.
| Runs on port 3307 to avoid conflicts with the local development DB.
|
*/

'mysql_testing' => [
    'driver'   => 'mysql',
    'database' => 'arstore_testing',
    // ...
],
```

---

## 6. Never hard-code values that belong in .env

Config values that can differ between environments (hosts, ports, credentials, database names) must always be read from the environment. Hard-coded values create silent discrepancies between local, staging, and production.

```php
// ❌ Hard-coded — breaks in any environment that differs
'database' => 'arstore_testing',
'port'     => '3307',

// ✅ Read from env with a safe fallback
'database' => env('TEST_DB_DATABASE', 'arstore_testing'),
'port'     => env('TEST_DB_PORT', '3307'),
```

**Exception:** Safe, universal defaults (charset, collation, engine) may be hard-coded since they are identical across environments and rarely change.

---

## 7. Keep fallback values explicit and meaningful

Every `env()` call should include a fallback that is either a safe local default or `null`. An empty string `''` is a valid fallback for passwords. Omitting the fallback entirely returns `null`, which may cause a silent failure — be deliberate.

```php
// ❌ No fallback — silently returns null
'password' => env('DB_PASSWORD'),

// ❌ Misleading fallback — 'forge' has no meaning in dev
'username' => env('DB_USERNAME', 'forge'),

// ✅ Explicit and honest
'password' => env('DB_PASSWORD', ''),
'username' => env('DB_USERNAME', 'root'),
```

---

## 8. Commented-out options must include a note explaining why

When a config option is commented out, add a short inline note. Otherwise future readers cannot tell if the option is disabled intentionally, was forgotten, or is environment-specific.

```php
// ❌ Silently commented — leaves readers guessing
// 'encrypt' => env('DB_ENCRYPT', 'yes'),
// 'trust_server_certificate' => env('DB_TRUST_SERVER_CERTIFICATE', 'false'),

// ✅ Comment explains the intent
// Uncomment when connecting to Azure SQL or any TLS-enforced SQL Server instance.
// 'encrypt' => env('DB_ENCRYPT', 'yes'),
// 'trust_server_certificate' => env('DB_TRUST_SERVER_CERTIFICATE', 'false'),
```

---

## 9. Align array keys inside a connection block for readability

Within a single connection block, align the `=>` operators to the longest key in that block. This makes it easy to scan values without reading key names character by character.

```php
// ❌ Ragged — hard to skim values
'driver' => 'mysql',
'url' => env('DATABASE_URL'),
'host' => env('DB_HOST', '127.0.0.1'),
'port' => env('DB_PORT', '3306'),
'database' => env('DB_DATABASE', 'forge'),

// ✅ Aligned — values form a clean column
'driver'   => 'mysql',
'url'      => env('DATABASE_URL'),
'host'     => env('DB_HOST', '127.0.0.1'),
'port'     => env('DB_PORT', '3306'),
'database' => env('DB_DATABASE', 'forge'),
```

---

## 10. Open and close nested arrays on their own lines

Every nested array (`[`) should open on its own line and close (`]`) with a trailing comma on its own line, with consistent indentation. Inline arrays are only acceptable for very short, stable values.

```php
// ❌ Inline — hard to diff and extend
'options' => extension_loaded('pdo_mysql') ? array_filter([PDO::MYSQL_ATTR_SSL_CA => env('MYSQL_ATTR_SSL_CA')]) : [],

// ✅ Expanded — easy to read, easy to add options later
'options' => extension_loaded('pdo_mysql') ? array_filter([
    PDO::MYSQL_ATTR_SSL_CA => env('MYSQL_ATTR_SSL_CA'),
]) : [],
```

---

## Full Example

Applying all rules to the `database.php` config file:

```php
<?php

use Illuminate\Support\Str;

return [

    /*
    |--------------------------------------------------------------------------
    | Default Database Connection Name
    |--------------------------------------------------------------------------
    |
    | Specifies which connection below is used as the default for all database
    | work. You may use many connections at once via the DB facade.
    |
    */

    'default' => env('DB_CONNECTION', 'mysql'),

    /*
    |--------------------------------------------------------------------------
    | Database Connections
    |--------------------------------------------------------------------------
    |
    | Each entry configures one database platform. Laravel uses PHP PDO under
    | the hood, so make sure the relevant PDO driver is installed.
    |
    */

    'connections' => [

        'sqlite' => [
            'driver'                  => 'sqlite',
            'url'                     => env('DATABASE_URL'),
            'database'                => env('DB_DATABASE', database_path('database.sqlite')),
            'prefix'                  => '',
            'foreign_key_constraints' => env('DB_FOREIGN_KEYS', true),
        ],

        'mysql' => [
            'driver'     => 'mysql',
            'url'        => env('DATABASE_URL'),
            'host'       => env('DB_HOST', '127.0.0.1'),
            'port'       => env('DB_PORT', '3306'),
            'database'   => env('DB_DATABASE', 'forge'),
            'username'   => env('DB_USERNAME', 'forge'),
            'password'   => env('DB_PASSWORD', ''),
            'charset'    => 'utf8mb4',
            'collation'  => 'utf8mb4_unicode_ci',
            'prefix'     => '',
            'strict'     => true,
            'engine'     => null,
            'options'    => extension_loaded('pdo_mysql') ? array_filter([
                PDO::MYSQL_ATTR_SSL_CA => env('MYSQL_ATTR_SSL_CA'),
            ]) : [],
        ],

        'pgsql' => [
            'driver'      => 'pgsql',
            'url'         => env('DATABASE_URL'),
            'host'        => env('DB_HOST', '127.0.0.1'),
            'port'        => env('DB_PORT', '5432'),
            'database'    => env('DB_DATABASE', 'forge'),
            'username'    => env('DB_USERNAME', 'forge'),
            'password'    => env('DB_PASSWORD', ''),
            'charset'     => 'utf8',
            'prefix'      => '',
            'search_path' => 'public',
            'sslmode'     => 'prefer',
        ],

        /*
        |----------------------------------------------------------------------
        | Testing Connection
        |----------------------------------------------------------------------
        |
        | Separate MySQL instance used exclusively by the test suite.
        | Runs on port 3307 to avoid conflicts with the local dev database.
        |
        */

        'mysql_testing' => [
            'driver'    => 'mysql',
            'url'       => env('TEST_DATABASE_URL'),
            'host'      => env('TEST_DB_HOST', '127.0.0.1'),
            'port'      => env('TEST_DB_PORT', '3307'),
            'database'  => env('TEST_DB_DATABASE', 'arstore_testing'),
            'username'  => env('TEST_DB_USERNAME', 'root'),
            'password'  => env('TEST_DB_PASSWORD', ''),
            'charset'   => 'utf8mb4',
            'collation' => 'utf8mb4_unicode_ci',
            'strict'    => true,
            'engine'    => null,
            'options'   => extension_loaded('pdo_mysql') ? array_filter([
                PDO::MYSQL_ATTR_SSL_CA => env('MYSQL_ATTR_SSL_CA'),
            ]) : [],
        ],

    ],

    /*
    |--------------------------------------------------------------------------
    | Migration Repository Table
    |--------------------------------------------------------------------------
    |
    | This table tracks every migration that has already run. Laravel uses it
    | to determine which migrations still need to be executed.
    |
    */

    'migrations' => 'migrations',

    /*
    |--------------------------------------------------------------------------
    | Redis Databases
    |--------------------------------------------------------------------------
    |
    | Redis is a fast key-value store with a rich command set. Laravel's Redis
    | integration supports both PhpRedis and Predis out of the box.
    |
    */

    'redis' => [

        'client' => env('REDIS_CLIENT', 'phpredis'),

        'options' => [
            'cluster' => env('REDIS_CLUSTER', 'redis'),
            'prefix'  => env('REDIS_PREFIX', Str::slug(env('APP_NAME', 'laravel'), '_').'_database_'),
        ],

        // Default connection — used for general Redis operations.
        'default' => [
            'url'      => env('REDIS_URL'),
            'host'     => env('REDIS_HOST', '127.0.0.1'),
            'username' => env('REDIS_USERNAME'),
            'password' => env('REDIS_PASSWORD'),
            'port'     => env('REDIS_PORT', '6379'),
            'database' => env('REDIS_DB', '0'),
        ],

        // Cache connection — isolated database index to avoid key collisions.
        'cache' => [
            'url'      => env('REDIS_URL'),
            'host'     => env('REDIS_HOST', '127.0.0.1'),
            'username' => env('REDIS_USERNAME'),
            'password' => env('REDIS_PASSWORD'),
            'port'     => env('REDIS_PORT', '6379'),
            'database' => env('REDIS_CACHE_DB', '1'),
        ],

    ],

];
```
