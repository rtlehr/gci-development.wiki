# Insite Portal — Modular Architecture Blueprint

**Status:** Proposed architecture for review — no application code changed  
**Version:** Draft 1.0 | **Date:** 2026-10-30  
**Source reviewed:** `reArch.zip` (1,119 archive entries; 52 migration files; 60 test files under `tests/Feature` and `tests/Unit`, based on the supplied snapshot)

> **Purpose:** Agree on ownership boundaries, communication rules, module dependencies, and a safe extraction order before implementing the modular monolith. This is the decision record for the GitHub Wiki; it is **not** an implementation sign-off.

## 1. Agreed architectural decisions

- **Topology:** Modular monolith running on Laravel 13, Vue 3, Inertia, TypeScript, Vite, and MySQL.
- **Customer model:** Separate application installation and database per customer, not one shared multi-tenant deployment.
- **Source control:** One Git repository with physically isolated module directories initially; packages may move to independent repositories later without changing namespaces or public contracts.
- **Deployment:** Modules are independently developed/versioned and selectable per customer; they may still require Composer installation, migrations, configuration/cache refresh, frontend compilation, and application deployment.
- **Migration:** Preserve production data, working behavior, routes, security controls, and test coverage. Refactor gradually; no rewrite from scratch unless technical evidence changes this conclusion.
- **Core rule:** Core can load and coordinate modules but must not import or depend on optional business modules.

## 2. What the source snapshot shows

Verified examples from the uploaded code:

- `routes/web.php` requires many feature-specific route files; `routes/portal.php` contains Portal dashboard, People, Positions, Job Titles, and other business routes in one registration group.
- `app/Models/Position.php` owns assignment and job-title relationships **and** defines a direct `candidates()` model relationship.
- `app/Models/Candidate.php` references `Person`, `Position`, and `Workflow` directly; `app/Models/Resume.php` references `Person`.
- `app/Services/DataImport/ImportMappingRegistry.php` explicitly defines Position, Person, Candidate, and Assignment destinations and appends Custom Field and Candidate Workflow data.
- `app/Services/CustomFieldService.php`, `app/Models/CustomField*.php`, and migration `420_create_custom_fields_tables.php` provide a starting point for metadata-driven custom fields.
- Identity providers exist in `app/Services/Identity/` and permission enforcement exists in `app/Http/Middleware/CheckPermission.php` and `app/Services/PermissionService.php`.
- The existing test suite includes Portal, authorization, ADFS identity, resume, data import, content, audit, and encryption coverage.

**Interpretation:** The application is already functionally organized, but its module boundaries are not enforced. Merely moving its files into `modules/` will not create module independence.

## 3. Ownership rules

1. Every persisted business record has **one authoritative owner** (Core or exactly one module).
2. Other modules consume *published read/query or command contracts*, not owner internals or direct write access to the owner's tables.
3. Cross-module references generally store stable IDs and are validated using the owner's published interface. Database foreign keys to optional modules require special review because disabling/uninstalling a module must not invalidate required Core tables.
4. Modules own their validation, policies, migrations, business rules, UI pages, and integration tests.
5. Core owns platform-level security and invocation context, but a module still enforces record-level authorization and business invariants.
6. No cyclic **required** module dependencies. Optional integrations go through contracts, feature checks, and events.
7. Shared UI components are Core design-system primitives; feature-specific UI remains in the owner module.
8. Never infer authorization from whether a tab/button is visible; enforce it on all server operations and data payloads.

## 4. Exact proposed Insite Core boundary

| Core capability | Authoritative scope | Deliberately **not** Core |
|---|---|---|
| Identity & authentication | `users`, user-to-person identity link, ADFS/development identity providers, bootstrapping, owner recovery, account security | Candidate intake, resume processing, business staffing rules |
| Authorization | Roles, permissions, assignments, permission middleware/policies framework, impersonation security | Module-owned individual permission definitions and data-specific checks |
| People directory | `people`, addresses, phone numbers, person notes, common person profile and IDs | Candidacy, position assignments, resumes, travel histories, financial records |
| Organization directory | `organizations`, organization hierarchy and IDs | Position-specific organization assignment semantics, budgeting structure |
| Module runtime | Installed/enabled/configured module registry, dependency/compatibility validation, module providers, shared extension point registry | Module-specific lifecycle rules and business records |
| Shared UI & navigation | App shell, layouts, menu slots, dialogs, design primitives, universal page patterns | Positions/Candidates/Finance feature components |
| Notifications & audit | Alert delivery framework, event/activity logging, security audit, message delivery infrastructure | Interpretation and domain-specific event definitions |
| Attachments & storage | Secure file access, storage abstraction, attachment metadata and authorization framework | Resume parsing, travel receipts rules, procurement invoice processing |
| Forms extension foundation | Field types, schema rendering, extension registrations, shared field validation interfaces, encryption/storage primitives | Per-module field definitions, complex domain validation, module-specific forms |
| Workflow infrastructure | Generic approval/state-machine engine **to be introduced only where supported by use cases** | Existing candidate-specific workflow steps/history until consciously extracted |
| Data import framework | Parsing, mapping interface, validation orchestration, error reporting, dry run, rollback framework | Position/Candidate/People-specific mappings, import persistence handlers |
| List/report foundation | Shared table filtering, sorting, export interfaces, permission-aware query building | Business-specific query definitions, financial reporting calculations |
| Portal shell | Landing screen/navigation integration, shared dashboard placement APIs | Staffing dashboard business metrics, candidate/position analytics |
| Installation settings | Platform settings, environment-specific configuration, module activation state | Module-owned settings |

**People in Core is a deliberate choice:** because authentication resolves through person identity and multiple current business features reference `Person`. If customers later need a radically lean Core without People, splitting identity from the People Directory would be a separate, higher-risk change—not part of this first migration.

**Workflow caution:** The existing `Workflow`, `WorkflowStep`, and `WorkflowStepStatus` are currently recruitment-oriented. Do **not** rename/move them into a generic engine just because their names sound generic. Keep existing data behavior under Recruitment until we explicitly design and migrate a generic workflow model.

## 5. Existing business modules — proposed boundaries

| Module ID | Owns | Consumes/extends | Installation relationship |
|---|---|---|---|
| `positions` | Positions, position activities, position assignments, job titles, job-title skills/tasks, position-specific skills/tasks, position history, staffing semantics | Core People and Organizations, authorization, document and UI services | Requires Core |
| `recruitment` | Candidates, candidate step events, candidate workflows and step statuses, candidate management, candidate-to-position activity | Core People; Positions public contracts; optional Resume search integration | Requires Core + Positions |
| `resumes` | Resumes, resume entries, resume formats, resume parsing/search and profile presentation | Core People/attachments; optional Recruitment and Positions extension panels | Requires Core; integration with Recruitment/Positions optional |
| `support` | Tickets, ticket activities, watchers, assignment and help-desk workflows | Core People/identity, attachments, alerts | Requires Core; can be disabled per customer |
| `content` | Public content pages, FAQs, page publishing and public CMS navigation | Core web/UI/navigation | Requires Core; optional |
| `page-help` | Page Help records and page-specific contextual help | Core route/page identity, permissions | Requires Core; optional; unavailable-module pages do not display help |
| `workforce-dashboard` (later) | Staffing/project manager dashboard calculations and workforce-specific widgets | Positions + Core People/Organizations | Optional, can start as a Positions subfeature rather than separate installable module |

**Important boundary corrections:**

- **Job Titles belongs with Positions**, not an independently installable module.
- **Position Assignments belongs with Positions** even though it links a Core Person to a Position; People must not own those assignments.
- **Candidate workflows initially belong with Recruitment**, rather than assuming the present `workflows` tables are an already generic Core workflow engine.
- **Resumes should be independently installable**, but the existing Person resume tab must be contributed by the Resumes module, not hard-coded in Core's Person screen.
- **Groups and Teams:** place the *group/team directory entities and person memberships* in Core organization/directory services initially because they are used for directory-wide classification. Position-specific team and project-management semantics remain Positions-owned. Revisit after dependency mapping.
- **Alerts and event logging:** frameworks stay Core; business event producers and domain-specific templates belong to modules.
- **Message boxes:** the modal UI/interaction primitive belongs in Core design system; application-wide configured message-box administration can remain a Core extension initially. Reassess if it behaves as an optional product module.

### Proposed new modules (design targets, not implemented)

| Module ID | Owns | Key public integration |
|---|---|---|
| `travel` | Trip requests, travelers, authorizations, itineraries, travel documents, expense/receipt submissions | Consume Core People and Organizations; publish `TravelRequestApproved`, `TravelExpenseSubmitted`; Finance optional |
| `procurement` | Requisitions, purchase requests/orders, vendors **if scoped to procurement**, receipt/fulfillment tracking | Publish purchase approvals/commitments; Finance optional |
| `finance` | Budget lines, cost centers, financial position extensions, funding allocations, expenses, obligations, financial approvals and reporting | Reads Position and Organization summaries by contract; contributes Finance panels and permissions; consumes Travel/Procurement events |

Do not put financial amounts in Core just because several modules use them. Finance owns financial meaning and rules. Financial fields already embedded in `positions` or `candidates` (e.g., `Position.funding_info` and `Candidate.candidate_fbr`) require **field-level classification before any relocation**; avoid assuming every field with a money-like name should migrate to Finance.

## 6. Cross-module contract design

Use three integration types, each with an explicit purpose:

1. **Synchronous query/command contracts** for required immediate behavior. Example: `PositionDirectory::findSummary(positionId, actorContext)` and `PositionAssignmentService::assignPerson(...)`. Return DTOs/scalars, not mutable Eloquent objects owned by another module.
2. **Domain events** for consequences that can run asynchronously and recover from failures. Example: `PositionFilledV1`, `TravelRequestApprovedV1`, `ProcurementOrderApprovedV1`. Include stable IDs, event ID, occurred timestamp, and schema version. Consumers must be idempotent; queue/event failures need monitoring and replay/reconciliation.
3. **UI/field/action extension points** for optional contributions. Example: Finance registers a `position.details.finance` panel with its permission policy and request-time data provider. If Finance is not installed or active, the panel and endpoint do not exist.

Avoid routing every internal call *through* Core as a massive business service hub. Core **hosts the registry and integration rules**; modules call other modules' published contracts via dependency injection. This avoids growing a central dependency bottleneck.

### Example Positions + Finance extension

- Positions remains owner of: position code, title, staffing state, assignments, operational organization/team, location, and position status.
- Finance owns: approved budget, cost center, budget/account allocations, financial transactions, funding constraints.
- Finance stores a `position_id` reference and validates it through `PositionDirectory`.
- Finance registers an optional panel for the Position detail page and controls the panel endpoint with Finance permissions.
- Positions can work and render without Finance; no `Finance` imports in Positions source.
- Changes to position identifiers/status produce versioned events, with Finance consuming only the fields it needs.

## 7. Module lifecycle and security

**Separate states:** `not installed`, `installed/inactive`, `active`, `upgrade required`, `incompatible`, `failed`. Distinguish installation state from feature visibility and individual permissions.

- Each package declares stable ID, semantic version, Core compatibility range, required/optional dependencies, service provider, migrations, routes, nav contributions, permissions, and extensions.
- Activation checks required dependencies and compatible versions; failure is a **fail-closed** state, not silent permission bypass.
- Disabling a module hides its routes, navigation, extensions, jobs, and scheduled tasks, while leaving historical business data intact by default.
- **Uninstalling code is not deleting data.** Database deletion is a separate, explicitly authorized retention/destruction workflow.
- Production package installation and upgrades are deployment-level operations, not ordinary administrator button actions.
- The module manager UI can display status, health, compatibility and supported actions, but should not execute arbitrary Composer commands via HTTP.
- Core Owner/Admin status does not automatically authorize Finance data access unless explicitly granted by the relevant Finance access policy. Server authorization always applies.

## 8. Target source layout

```text
insite-portal/
├── app/Core/                       # identity, authorization, directories, shared runtime
├── modules/
│   ├── Positions/
│   │   ├── composer.json           # path-package compatible from day one
│   │   ├── module.json             # metadata and compatibility
│   │   ├── src/{Contracts,DTO,Models,Services,Http,Providers,Events}/
│   │   ├── routes/
│   │   ├── database/migrations/
│   │   ├── resources/js/{pages,components,extensions}/
│   │   └── tests/
│   ├── Recruitment/
│   ├── Resumes/
│   ├── Support/
│   ├── Content/
│   ├── PageHelp/
│   ├── Travel/
│   ├── Procurement/
│   └── Finance/
├── resources/js/Core/             # shell and design system
├── tests/Architecture/            # enforced dependency boundaries
└── composer.json
```

Preferred namespacing: `Insite\\Modules\\Positions\\...` and equivalent per module. Composer path repositories can be introduced iteratively. Avoid moving or renaming legacy classes before compatibility tests and transition adapters exist.

## 9. Database migration and ownership safeguards

- Existing migration filenames, records in Laravel's `migrations` table, and **up/down behavior** must be inventoried before moving files. Do not duplicate previously executed migrations under new paths with new names.
- Existing installed customer databases must continue upgrading without replaying old migrations or losing data.
- New module migrations should have collision-resistant names and clear owner directories; test clean installs and upgrades from existing populated installations.
- Keep current foreign keys and relational constraints until there is a tested replacement strategy; do not drop them simply to achieve optional modules.
- Inventory all cross-domain foreign keys, cascade/delete behavior, Eloquent relationships, and data imports before extraction.
- Modules must not run migrations on inactive installations unless specified by the approved deployment policy.
- Before major extraction, take a **database backup** in addition to the source backup.

## 10. Route, UI, authorization, and import compatibility

- Preserve route names and URLs (`portal.*`, legacy admin URLs) during extraction. Make module providers register routes with existing names until an explicit URL-versioning decision.
- Keep old links, Wayfinder generation, controller request/response semantics, Inertia page identifiers, and existing frontend workflows stable where feasible.
- Register module pages and Vue extensions using a build-time discoverable manifest; require a Vite build for newly installed frontend code unless a future supported asset-loading strategy exists.
- Register permission definitions per module; retain existing permission keys and role assignments during migration. Add module-activation middleware **in addition to**, never instead of, existing authorization.
- Refactor `ImportMappingRegistry` from hard-coded Position/Person/Candidate/Assignment groups to owner-provided mapping registrars. Preserve legacy template keys and rollback semantics.
- Core forms expose schemas, renderers, validation hooks, and field-type registration; modules provide their own fields, storage rules, and permissions.

## 11. Dependency matrix (proposed)

Legend: **R** = required, **O** = optional integration, **—** = none. Core is required by every module.

| Consumer → Provider | Core | Positions | Recruitment | Resumes | Finance | Travel | Procurement |
|---|---|---|---|---|---|---|---|
| Positions | R | — | — | — | — | — | — |
| Recruitment | R | R | — | O | — | — | — |
| Resumes | R | O | O | — | — | — | — |
| Finance | R | O | — | — | — | O | O |
| Travel | R | O | — | — | O | — | — |
| Procurement | R | O | — | — | O | — | — |

**Cycle policy:** Optional **integration** on both sides must not introduce circular *installation* dependencies. For Finance/Travel/Procurement, prefer Core-owned extension contracts plus event subscribers so each runs without the others; test each independently. Revisit this matrix when their business requirements are written.

## 12. Safe phased migration plan

### Stage 0 — Baseline and inventory (no code changes)
- Record application version/commit; identify production-like database and take verified backup.
- Run `php artisan test`, `npm run types:check`, `npm run build`; capture all failures and environment requirements.
- Inventory all route names, permissions, migrations, tables, foreign keys, services, scheduled commands, UI pages, external integrations, and tests.
- Create migration coverage map: old code location → target owner → dependent modules → safeguarding tests.
- **Gate:** accepted baseline and reviewed inventory.

### Stage 1 — Non-disruptive module runtime
- Introduce module manifest + discovery + dependency validator + read-only status output.
- Prove with a tiny **demonstration module** that has no production dependencies.
- Add architecture tests preventing Core→optional-module imports.
- **Gate:** tests/build still pass and demo can activate/deactivate safely.

### Stage 2 — Shared runtime adaptation
- Introduce contracts/DTOs and adapters around current identity, People, Organizations, authorization, routing, navigation, imports, form extensions.
- No database ownership changes yet.
- **Gate:** existing ADFS/development identity, permissions and URLs unchanged.

### Stage 3 — First real extraction: Positions (incremental)
- Register Position services and routes through module providers, initially allowing compatibility adapters to legacy classes.
- Keep old route names and migrated data unchanged; detach direct Candidate reads behind a Recruitment extension/query contract.
- Move business code and frontend in small, testable batches.
- **Gate:** Positions works both with and without optional Recruitment/Resumes contributions as designed.

### Stage 4 — Recruitment, then Resumes
- Separate candidate workflows from hypothetical generic Core workflow engine.
- Extract resume parser/storage/search and make Person/Position tab contributions optional.
- **Gate:** workflows, resume search, record linking and import rollback tests pass.

### Stage 5 — Remaining modules and shared extensions
- Extract Support, Content and Page Help as useful; refactor dashboards, data import registrations and admin navigation.
- **Gate:** toggling each optional module does not break Core or leave unauthorized routes visible.

### Stage 6 — Operational proof before new development
- Verify blank installs, existing-database upgrades, version compatibility, rollback recovery, individual module changes, disabled-module behavior, audit trails, and customer installation manifests.
- Only then begin new Travel, Procurement and Finance business implementation.

**Per-delivery standard:** ZIP of new/modified files only (relative paths); exact commands, expected results, rollback instructions, and concise manual frontend tests. No automatic production deployments.

## 13. Acceptance tests for modularity

1. Core boots when all optional modules are disabled.
2. Enabling/disabling a module updates route availability, menu entries, registered extensions, and jobs in accordance with policy.
3. An inactive or missing module never exposes controller endpoints or sensitive props.
4. Positions opens without Recruitment, Resumes, or Finance installed (once dependencies are refactored).
5. Finance's Position panel appears only when installed, enabled, permitted, and the Position exists.
6. A non-Finance user cannot fetch a Finance panel by guessing its URL.
7. Events are versioned, idempotent and recoverable on listener failure.
8. All prior route names, critical permissions, person/position associations, candidate workflows, and import mappings remain compatible.
9. Populated legacy databases upgrade without replaying or dropping historical records.
10. A change to an isolated module does not require changes to another module's internal code; required build/deployment steps are documented.
11. Architecture tests fail on a Core import of an optional module's internals, or a module's forbidden access to another module's internals.
12. Existing security, encryption, audit, ADFS and test-environment safeguards remain effective.

## 14. Decisions still requiring explicit approval

These are *proposals*, not silently finalized decisions:

1. **People as Core:** Recommended because it is central to existing authentication and broad cross-feature references.
2. **Recruitment versus Candidates name:** Recommend `Recruitment` as module name; preserve current candidate routes and labels.
3. **Resumes separate:** Recommend separate optional module with People-screen contributions.
4. **Groups and Teams:** Recommend Core directory primitives, with Position-specific project teams in Positions; verify actual usage before moving.
5. **Staffing dashboard:** Initially Positions feature; extract as separate optional module only if actual customer needs justify it.
6. **Generic workflow engine:** Build new contracts/infrastructure incrementally; keep existing candidate workflow behavior owned by Recruitment.
7. **Finance field ownership:** Audit current `funding_info`, `candidate_fbr`, sponsoring/funding organization references, and other financial-looking fields before any schema moves.
8. **Customer package manifest:** Decide whether customers receive only selected package code or one deployed artifact with a selection of enabled modules; recommendation is eventually code-selected packages, but prove runtime activation first.
9. **User-entered custom fields versus module financial records:** Keep operational form metadata generic but persist real financial ledger data in Finance-owned relational tables, not generic custom-field values.

## 15. Next concrete deliverable

**Stage 0 dependency and database ownership inventory**, mapping every actual model/table/migration, route group, authorization point, and frontend page to a target owner. This inventory is the required bridge between today's code and the folders in this proposal. No application files should be moved until it is reviewed.

---

**Wiki suggestion:** Create a page named **Insite Portal — Modular Architecture Blueprint** and paste this Markdown into it. Keep future revisions with dated decisions and a changelog rather than overwriting architectural rationale silently.
