# Modular Module Structure Guide (AI-Proof)
**Scope:** This document explains the **module folder structure**, what each part contains, and **where to place new files**.  
**Non-scope:** This is **not** a clean-code / SRP / SOLID guide. No coding-style rules here.

---

## 1) Canonical Module Layout

Modules/{ModuleName}/
├── Admin/
│ ├── Resources/
│ ├── Pages/
│ └── Actions/
│
├── Core/
│ ├── Config/
│ ├── Database/
│ │ ├── factories/
│ │ ├── migrations/
│ │ └── seeders/
│ ├── DTO/
│ ├── Enums/
│ ├── Exceptions/
│ ├── Models/
│ ├── Policies/
│ ├── Providers/
│ ├── Repositories/
│ └── Services/
│ └── Actions/
│ ├── Events/
│ ├── Jobs/
│ ├── Listeners/
│ ├── Notifications/
│ └── Tests/
│
├── Feature/
│ ├── Actions/
│ ├── DTO/
│ ├── Events/
│ ├── Jobs/
│ ├── Listeners/
│ ├── Notifications/
│ └── Tests/
│
└── Gateway/
├── Controllers/
├── Requests/
├── Resources/
├── Routes/
│ ├── api.php
│ └── web.php
└── RouteServiceProvider.php
---

## 2) What Each Top-Level Folder Is

### 2.1 `Gateway/` (HTTP Entry Points)
**What it contains**
- HTTP route files (`Routes/api.php`, `Routes/web.php`)
- Controllers handling HTTP endpoints
- Request validation objects (FormRequests)
- API Resources / Transformers for HTTP responses
- RouteServiceProvider for wiring module routes

**When to add files here**
- New API/Web endpoint
- New request validation
- New response resource/transformer
- New route group/versioning changes

---

### 2.2 `Core/` (Module Foundation)
**What it contains**
- Everything that represents the module’s “foundation”: models, enums, exceptions, and shared services
- Database assets specific to the module (migrations/seeders/factories)
- Providers and config files for the module

**Core folders explained**

- `Config/`  
  Module config files (including feature toggles/registry if used).

- `Database/`
    - `migrations/`: schema changes belonging to this module
    - `seeders/`: module seeders
    - `factories/`: factories for module models

- `Models/`  
  Eloquent models owned by this module.

- `Enums/`  
  Module enums (statuses, types, flags).

- `Exceptions/`  
  Module-specific exception classes.

- `Policies/`  
  Authorization policies owned by this module.

- `Repositories/`  
  Repository classes (data access layer) owned by this module.

- `Services/`  
  Shared service classes owned by the module.

- `DTO/`  
  Module-level DTOs (shared within the module and used by multiple flows).

- `Providers/`  
  Service providers for registering bindings, observers, event listeners, configs, etc.

**When to add files here**
- New model / enum / exception / policy
- New migration, seeder, factory for this module
- New shared DTO used across multiple flows
- New provider registration or module configuration

---

### 2.3 `Admin/` (Filament Admin Layer)
**What it contains**
- Filament resources (`Resources/`)
- Filament pages (`Pages/`)
- Admin-only actions (`Actions/`)

**When to add files here**
- Anything used exclusively in the admin panel (CRUD UI, dashboards, admin workflows)

---

### 2.4 `Feature/` (Optional Add-ons / Plugins)
**What it is**
`Feature/` is for **optional capabilities** that can be added to a module and are **not required** for the module’s foundation to exist.  
Think of it like **WordPress plugins**: the module should still be “healthy” if a feature is not present.

**What it contains**
- `Actions/`: feature-specific operations
- `DTO/`: feature-specific DTOs (only needed by that feature)
- `Events/`: events introduced by the feature
- `Listeners/`: listeners introduced by the feature
- `Jobs/`: feature jobs
- `Notifications/`: feature notifications
- `Tests/`: tests for the feature layer

**When to add files here**
- A capability that is “attachable” and not a core requirement
- An optional workflow that extends module behavior
- Add-on logic that you may want to enable/disable per environment/customer

---

## 3) How to Decide: Core vs Feature

Use this simple placement rule:

### Put it in `Core/` if:
- It is part of the module’s foundation.
- The module cannot function without it.
- It is a shared building block used by multiple flows.

### Put it in `Feature/` if:
- It is optional.
- Removing it should not break the module foundation.
- It’s an “add-on” capability (plugin-style).

---

## 4) Where to Add Things (Placement Rules)

### 4.1 Adding a New Endpoint
Add:
- Route definition → `Gateway/Routes/api.php` or `Gateway/Routes/web.php`
- Controller → `Gateway/Controllers/`
- FormRequest (if needed) → `Gateway/Requests/`
- API Resource/Transformer (if needed) → `Gateway/Resources/`

---

### 4.2 Adding a New Model
Add:
- Model → `Core/Models/`
- Migration → `Core/Database/migrations/`
- Factory → `Core/Database/factories/` (if needed)
- Seeder → `Core/Database/seeders/` (if needed)

---

### 4.3 Adding a New DTO
Decide first:

- **Shared / module-level** DTO → `Core/DTO/`
- **Feature-only** DTO → `Feature/DTO/`

---

### 4.4 Adding a New Event / Listener
Decide scope:

- If it belongs to the module foundation → `Core/` (typically via `Providers/` for registrations)
- If it belongs to an optional add-on → `Feature/Events/` and `Feature/Listeners/`

---

### 4.5 Adding a New Job
Decide scope:

- Core required async operation → `Core/` (if you later create a dedicated folder; otherwise keep in Feature only)
- Feature add-on async operation → `Feature/Jobs/`

> Note: In the current structure, Jobs live under `Feature/Jobs/`. If you later add `Core/Jobs/`, core jobs should be moved there.

---

### 4.6 Adding Admin Panel UI
Add:
- Filament resource → `Admin/Resources/`
- Filament page → `Admin/Pages/`
- Admin-only actions → `Admin/Actions/`

---

## 5) Feature Enable/Disable (Plugin Concept)

This repo structure assumes features can be treated as plugins.  
How features are enabled/disabled is a project-level decision, but the most common approach is:

- a module config file under `Core/Config/` (e.g., `features.php`) listing enabled features
- feature wiring handled in a module provider under `Core/Providers/`

**Example conceptual config**
- `Modules/{ModuleName}/Core/Config/features.php` → list enabled feature keys/providers

This document only defines **where feature code lives** and **what “feature” means**.

---

## 6) Naming Conventions (Structure-Level)

This section only covers structure naming (not code style):

- `Gateway/Controllers/*Controller.php`
- `Gateway/Requests/*Request.php`
- `Gateway/Resources/*Resource.php`
- `Core/Models/*`
- `Core/Enums/*`
- `Core/Exceptions/*`
- `Core/DTO/*DTO.php` (module-level DTOs)
- `Feature/DTO/*` (feature-level DTOs)
- `Admin/Resources/*Resource.php` (Filament)

---

## 7) Quick Placement Checklist (AI-Proof)

Before adding a new file, decide:

1) Is it HTTP entry point? → `Gateway/`
2) Is it Admin panel UI? → `Admin/`
3) Is it module foundation (required)? → `Core/`
4) Is it optional add-on capability? → `Feature/`

Then place the file in the matching subfolder:
- Model → `Core/Models`
- Migration → `Core/Database/migrations`
- DTO (shared) → `Core/DTO`
- DTO (feature-only) → `Feature/DTO`
- Controller → `Gateway/Controllers`
- Request → `Gateway/Requests`
- Resource (HTTP) → `Gateway/Resources`
- Routes → `Gateway/Routes`

---

## 8) Notes

- This structure is intentionally explicit so humans and AI can locate files predictably.
- Any additions to the structure (e.g., adding `Core/Jobs/`) must be documented in this file to keep it the single source of truth.
