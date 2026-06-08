---
artifact_version: "1.0"
artifact_type: "implementation-plan"
feature_id: "social-oauth-login"
pipeline_state: "SUCCESS"
upstream_artifact: "docs/Work-agent/artifacts/new-prd-prd-normalized.md"
generated_at: "2026-04-05T12:00:00Z"
rules_registry_version: "1"
gaps:
  - "06-api-lifecycle: API Resources + optional SocialAuth orchestrator would match the lifecycle doc more strictly than current manual JSON in ApiAuthGoogleController."
  - "BR-03 (OAuth email vs existing manual account): product must choose link vs reject before implementation is final."
---

# Implementation Plan: Login & Registration via Google and Apple

## 1. Summary

- **What is this change?** Extend backend **social OAuth** so **Apple Sign-In** matches the existing **Google** path (ID token POST → verify → resolve/create user → Sanctum token → login activity). **Google** is largely implemented; **Apple** is new. Lock a **single API contract** with the mobile client (path + JSON envelope).
- **Why is it needed?** Product requires Google and Apple login/register with minimal friction; backend must enforce **BR-01**–**BR-06** from the normalized PRD and stay inside **Auth** / **User** module boundaries.
- **Which type is it?** **Feature** + **Integration** (external identity providers: Google, Apple; internal: Sanctum).

## 2. Scope

### In scope

- **Modules:** **Auth** (HTTP routes, controllers, requests, Core services, DTOs, actions, exceptions, providers), **User** (`User`, `SocialAccount`, `login_activities` as already used by Google).
- **Behavior:** Verify provider ID tokens, find or create user + social row, issue token, audit success/failure, rate-limited routes.
- **Alignment:** Same layering as `ApiAuthGoogleController` + `GoogleTokenVerifier` + `ResolveOrCreateUserFromGoogle` (see `tests/Feature/GoogleAuthenticationTest.php` for expected HTTP behavior).

### Out of scope

- **Onboarding / walkthrough slides** (admin content, BE module not defined in repo for this PRD).
- **Mobile OAuth UI** (SDK, redirects) except **documented** request/response contract.
- **Switching** from Sanctum to JWT globally.
- **Final BR-03 policy** — implement only after product selects link-account vs error; until then, preserve **ResolveOrCreateUserFromGoogle** behavior and mirror for Apple.

## 3. Proposed Solution

### Pattern

Follow **`docs/c-rules/06-api-lifecycle-rules.md`**: **Route → Controller → FormRequest → verifier Service + Actions → JSON response**, with validation only in Requests and business writes in Actions. This matches the **live** Google stack:

- `Modules/Auth/HTTP/Controller/Api/ApiAuthGoogleController.php`
- `GoogleAuthRequest`, `GoogleTokenVerifier`, `ResolveOrCreateUserFromGoogle`, `IssueSanctumToken`, `LogLoginActivity`

**Decision (explicit):** Do **not** introduce a new “SocialAuthService” orchestrator in this iteration unless refactoring Google first; keep **parity** with Google so one review covers both providers. Optionally add **API Resources** later under a follow-up gap.

### Core vs Feature vs plugin

**Core Auth**, not `Modules/Auth/Feature/`. Social login is required product behavior, not an optional plugin — per **`docs/c-rules/02-module-structure-rules.md`** and **`f-core-plugin-classification-rule.md`**.

### Steps

| Step | Action | Reason |
| --- | --- | --- |
| 1 | Agree with client on **one** path pattern: e.g. `POST /api/auth/google` and `POST /api/auth/apple` (or add `/callback` aliases for both). | Removes PRD vs code mismatch (**Risk** in §6). |
| 2 | Implement **`AppleTokenVerifier`**: JWKS, `iss`, `aud`, `exp`, Apple’s issuer URLs. | **BR-01** — no session without verified token. |
| 3 | Add **`AppleUserDTO`**, **`ResolveOrCreateUserFromApple`**, **`InvalidAppleTokenException`** (or shared invalid-token type). | Same lifecycle as Google; **BR-04** for profile refresh. |
| 4 | Add **`ApiAuthAppleController`** + **`AppleAuthRequest`**; mirror success/error JSON shape to Google. | **18-error-handling-rules**, predictable client. |
| 5 | Register **`POST`** in **`Modules/Auth/HTTP/Routes/api.php`** with **`throttle`** matching Google (`10,1`). | **BR-06**. |
| 6 | Bind classes in **`AuthServiceProvider`** if needed. | DI clarity. |
| 7 | Add **`tests/Feature/AppleAuthenticationTest.php`** (mirror `GoogleAuthenticationTest` patterns). | Normalized PRD **§12**. |
| 8 | Document **env** (Apple client ID, team ID, key / JWKS usage per chosen verification approach). | Operations (**n-integration**). |

## 4. Module / Boundary Map

| Module | Responsibility | Depends On |
| --- | --- | --- |
| Auth (HTTP) | POST endpoints; delegate to verifiers + actions; map exceptions to HTTP | Auth (Core), Laravel |
| Auth (Core) | Token verification, user resolution, Sanctum issuance, login audit | User models, Sanctum, HTTP to Apple JWKS / Google APIs |
| User | `User`, `SocialAccount`, login activity persistence | DB, framework |
| External (Google / Apple) | Token issuance / JWKS | Outbound HTTPS from Auth verifiers |

## 5. File Plan

Paths use the **repository layout** (`Modules/Auth/HTTP/...`).

| Path | Module | Action | Reason |
| --- | --- | --- | --- |
| `Modules/Auth/HTTP/Controller/Api/ApiAuthAppleController.php` | Auth | Create | Apple HTTP entry; mirror Google controller |
| `Modules/Auth/HTTP/Requests/AppleAuthRequest.php` | Auth | Create | Validate `token` |
| `Modules/Auth/Core/Services/AppleTokenVerifier.php` | Auth | Create | Verify Apple ID token |
| `Modules/Auth/Core/DTO/AppleUserDTO.php` | Auth | Create | Normalized claims for resolver |
| `Modules/Auth/Core/Actions/ResolveOrCreateUserFromApple.php` | Auth | Create | Transactional find/create + `SocialAccount` |
| `Modules/Auth/Core/Exceptions/InvalidAppleTokenException.php` | Auth | Create (or shared) | Map to 401 |
| `Modules/Auth/HTTP/Routes/api.php` | Auth | Modify | `POST` Apple route + throttle; optional **alias** routes for `*/callback` → same controller methods |
| `Modules/Auth/Core/Providers/AuthServiceProvider.php` | Auth | Modify | Bindings if needed |
| `Modules/Auth/HTTP/Controller/Api/ApiAuthGoogleController.php` | Auth | Modify (optional) | Only if response/route contract is unified |
| `Modules/User/Core/Models/SocialAccount.php` | User | Modify (optional) | e.g. `scopeApple()` for consistency with `scopeGoogle()` |
| `tests/Feature/AppleAuthenticationTest.php` | Tests | Create | Feature parity with `GoogleAuthenticationTest.php` |
| `.env.example` / `config/services.php` | Config | Modify (optional) | Apple-related keys documented |

## 6. External Integrations & Risks

### Integrations

| System | Direction | Purpose |
| --- | --- | --- |
| Google OAuth (token verification) | Outbound HTTPS + JWT validation | **BR-01** for Google |
| Apple Sign-In (JWKS) | Outbound HTTPS | **BR-01** for Apple |
| Laravel Sanctum | Internal | Issue personal access token |

### Risks

- **Route naming:** PRD vs `POST /api/auth/google` — must be one contract (**§3 step 1**).
- **BR-03:** Blocking until product decides **link** vs **reject** when email exists without OAuth link.
- **06-api-lifecycle partial:** Manual `response()->json()` vs API Resources — acceptable short-term if Apple matches Google (**gaps** in front matter).
- **Apple config mistakes** (audience, key rotation) causing production 401s.

## 7. Rules coverage

One row per file in **`02-architecture-agent.md` — Rules registry**. Use **Y** = applies fully, **Partial** = applies with documented gap, **N** = not applicable.

| Rule document | Applicable | How this plan complies (or N/A reason) |
| --- | --- | --- |
| `docs/b-architecture/a-architecture-principles-rule.md` | Y | Clear module roles; integrations explicit. |
| `docs/b-architecture/b-anti-overengineering-rule.md` | Y | Clone Google path for Apple; shared abstractions only if duplication hurts. |
| `docs/b-architecture/c-separation-of-concerns-rule.md` | Y | Verifier ≠ resolver ≠ HTTP; requests validate only. |
| `docs/b-architecture/d-dependency-direction-rule.md` | Y | Controllers do not own persistence rules; actions + models. |
| `docs/b-architecture/e-modularity-boundary-rule.md` | Y | Auth orchestrates; User stores; no cross-leak of private internals. |
| `docs/b-architecture/f-core-plugin-classification-rule.md` | Y | OAuth in **Core**, not optional `Feature/`. |
| `docs/b-architecture/g-plugin-based-architecture-rule.md` | Y | Additional providers can follow same pattern later. |
| `docs/b-architecture/n-integration-extension-architecture-rule.md` | Y | Google/Apple/Sanctum boundaries and outbound HTTP isolated in verifiers/config. |
| `docs/c-rules/00-coding-general-rules.md` | Y | Match existing naming (`ApiAuth*`, PSR-12, module paths). |
| `docs/c-rules/02-module-structure-rules.md` | Y | `Core` + `HTTP` placement; **HTTP** folder is canonical in this repo vs `Gateway/` in doc — noted here. |
| `docs/c-rules/06-api-lifecycle-rules.md` | Partial | Thin controller + request + actions + verifier; JSON Resources / orchestrator service optional follow-up (**gaps**). |
| `docs/c-rules/18-error-handling-rules.md` | Y | Reuse Google-style JSON errors for Apple (401 invalid token, 500 server). |
| `docs/c-rules/19-logging-rules.md` | Y | `Log` + `LogLoginActivity` on success/failure. |
| `docs/c-rules/module-structure-migration-plan.md` | N | No module directory migration in this feature. |

## Reuse vs Create

| Component | Decision | Reason |
| --- | --- | --- |
| `ApiAuthGoogleController`, `GoogleTokenVerifier`, `ResolveOrCreateUserFromGoogle` | Reuse | Already define the standard |
| `IssueSanctumToken`, `LogLoginActivity` | Reuse | Provider-agnostic |
| `GoogleAuthenticationTest` | Reuse (reference) | Template for Apple feature tests |
| Apple controller, request, verifier, DTO, resolver, tests | Create | Not in codebase |

## Dependency Rules

- **Controllers:** coordinate HTTP only; inject verifiers + actions; no repository orchestration for business flow.
- **Services (`*TokenVerifier`):** provider I/O and crypto/JWKS; return DTOs or throw domain exceptions.
- **Actions:** transactions, user/social create-update, call into `User` models as today.
- **Models:** no upward calls to services/controllers.
- **Cross-module:** Auth may use **public** `User` / `SocialAccount` APIs; avoid importing another module’s private internals.

Full reference: [Dependency direction rule](../../../b-architecture/d-dependency-direction-rule.md) (`docs/b-architecture/d-dependency-direction-rule.md`)

---

### Appendix — Use-case traceability

| UC | Controller | Verifier | Resolver | Token / audit |
| --- | --- | --- | --- | --- |
| UC-01 Google | `ApiAuthGoogleController` | `GoogleTokenVerifier` | `ResolveOrCreateUserFromGoogle` | `IssueSanctumToken`, `LogLoginActivity` |
| UC-02 Apple | `ApiAuthAppleController` | `AppleTokenVerifier` | `ResolveOrCreateUserFromApple` | `IssueSanctumToken`, `LogLoginActivity` |

**Allowed dependency arrows:** `ApiAuth*Controller` → `*TokenVerifier`, `ResolveOrCreateUserFrom*`, `IssueSanctumToken`, `LogLoginActivity`.
