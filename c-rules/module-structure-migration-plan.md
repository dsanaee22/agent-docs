You are a senior Laravel architect.

Task:
Refactor an existing modular Laravel project from an old structure to a new modular architecture.

Context:
Current module structure (OLD):

Modules/Admin/{ModuleName}/
├── Core/
│   ├── Config/
│   ├── Database/
│   │   ├── factories/
│   │   ├── migrations/
│   │   └── seeders/
│   ├── DTO/
│   ├── Enums/
│   ├── Exceptions/
│   ├── Http/Controllers/
│   ├── Models/
│   ├── Policies/
│   ├── Presentation/
│   ├── Providers/
│   ├── Repositories/
│   ├── Resources/
│   ├── Routes/api.php
│   ├── Routes/web.php
│   └── Services/

Target module structure (NEW):

Modules/{ModuleName}/
├── Admin/
│   ├── Resources/
│   ├── Pages/
│   └── Actions/
│
├── Core/
│   ├── Config/
│   ├── Database/
│   │   ├── factories/
│   │   ├── migrations/
│   │   └── seeders/
│   ├── DTO/
│   ├── Enums/
│   ├── Exceptions/
│   ├── Models/
│   ├── Policies/
│   ├── Providers/
│   ├── Repositories/
│   └── Services/
│
├── Feature/
│   ├── Actions/
│   ├── DTO/
│   ├── Events/
│   ├── Jobs/
│   ├── Listeners/
│   ├── Notifications/
│   └── Tests/
│
├── Gateway/
│   ├── Controllers/        # API + Web controllers
│   ├── Requests/
│   ├── Resources/
│   ├── Routes/
│   │   ├── api.php
│   │   └── web.php
│   └── RouteServiceProvider.php

Instructions:
1. Analyze the selected module under `Modules/Admin/{ModuleName}`.
2. Build a migration plan mapping each existing folder/file to its new location.
3. Identify Admin (Filament) related code and move it to `Module/Admin/`.
4. Move all business logic (services, repositories, domain rules) to `Core/` ( for now please dont fill feature ) .
5. Treat `Gateway/` strictly as a presentation layer (controllers, requests, routes, resources).
6. Do NOT place any business logic inside Gateway or Admin.
7. Update namespaces, `use` statements, and references to match the new paths.
9. Generate missing folders if required.
10. Report any files that cannot be automatically classified and require manual review.

Output format:
- Step-by-step migration plan
- List of file moves (OLD → NEW)
- Namespace rewrite examples
- Warnings for ambiguous files
- Final verification checklist

Important rules:
- No business logic in Controllers or Filament classes
- Admin and Gateway are presentation layers only
- Core and Feature contain all business logic
- Do not delete code
- Do not invent functionality

Start by analyzing ONE module only and produce the migration plan before applying changes.
