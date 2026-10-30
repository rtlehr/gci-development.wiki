# Insite Portal — Planned Modular Architecture and Module Breakdown

**Status:** Planning baseline  
**Architecture:** Modular monolith  
**Repository strategy:** Single GitHub repository initially; modules organized so they may eventually become independently maintained packages  
**Deployment model:** Separate application installation and database for each customer  
**Core requirement:** Insite Core is mandatory; business modules are optional subject to dependencies

## 1. Planned module inventory

| # | Module | Purpose | Deployment status |
|---|---|---|---|
| 1 | **Insite Core** | Shared platform infrastructure and services | **Required** |
| 2 | **Positions** | Position management, staffing, job titles, assignments | Optional |
| 3 | **Recruitment** | Candidates, hiring and selection workflows | Optional; requires Positions |
| 4 | **Resumes** | Resume upload, parsing, searching and matching | Optional |
| 5 | **Support** | Help-desk tickets and support workflows | Optional |
| 6 | **Content Management** | Public pages, FAQs and publishing | Optional |
| 7 | **Page Help** | Context-sensitive page assistance | Optional |
| 8 | **Travel Management** | Travel requests, approvals, itineraries and expenses | Optional; new module |
| 9 | **Procurement** | Requisitions, purchasing, vendors and orders | Optional; new module |
| 10 | **Finance** | Budgets, cost centers, expenses and financial reporting | Optional; new module |
| 11 | **AI Services** | AI assistance and module-specific automation | Optional; future module |
| 12 | **Workforce Dashboard** | Dedicated workforce reporting and dashboards | Potential future standalone module |

The first ten entries constitute the baseline module plan. AI Services is a planned future optional capability. Workforce Dashboard **may remain within Positions** rather than becoming a separate installable module.

## 2. Insite Core — Required foundation

Insite Core is present in every customer installation. It owns capabilities shared across the platform, including:

- **Identity and authentication:** ADFS integration, development identities, user accounts, login security, recovery, and authorized impersonation.
- **Roles and permissions:** Role management, fine-grained permissions and module permission registration.
- **People Directory:** People, contact information, addresses, phone numbers, notes and identity links.
- **Organization Directory:** Organizations, hierarchy, groups, teams and related directory relationships.
- **Module management:** Module discovery, activation, dependencies, version compatibility, diagnostics and deployment checks.
- **Shared user interface:** Layouts, navigation, dialogs, message boxes, reusable controls and dashboard infrastructure.
- **Notifications and auditing:** Alerts, event logs, security auditing and common messaging infrastructure.
- **Documents and attachments:** Secure uploads, private storage, encryption and attachment access.
- **Forms and custom fields:** Reusable field definitions, form components and validation infrastructure.
- **Shared services:** Data-import infrastructure, reporting foundations, configurable tables and platform settings.

**Boundary:** Core does not own the business logic for Positions, Candidates, Travel, Procurement or Finance. The People Directory intentionally stays in Core because identity and multiple business modules need it.

## 3. Existing business modules

### 3.1 Positions

**Depends on:** Core  
**Owns:** Positions, job titles, position assignments, staffing status, position history, skills, tasks and operational staffing relationships.

### 3.2 Recruitment

**Depends on:** Core + Positions  
**Owns:** Candidates, candidate-to-position associations, recruitment and selection workflows, workflow steps, and candidate activity.

### 3.3 Resumes

**Depends on:** Core  
**Optional integrations:** Positions and Recruitment  
**Owns:** Resume uploads, parsing, indexing, searching, skill matching and resume history. Position-aware matching is available only when its related module is enabled.

### 3.4 Support

**Depends on:** Core  
**Owns:** Support tickets, assignment, comments, attachments and help-desk workflows.

### 3.5 Content Management

**Depends on:** Core  
**Owns:** Public pages, FAQs, content publishing and public content navigation.

### 3.6 Page Help

**Depends on:** Core  
**Owns:** Contextual help linked to application pages, help display and administration. Individual business modules can contribute their own help content.

## 4. New and future modules

### 4.1 Travel Management

**Depends on:** Core  
**Scope:** Travel requests, approvals, traveler information, itineraries, reservations, travel documents and receipt submissions. Can integrate with Finance for expenses and reimbursements.

### 4.2 Procurement

**Depends on:** Core  
**Scope:** Purchase requisitions, approvals, purchase orders, vendor records, order tracking, receiving and fulfillment. Can integrate with Finance for budgets, commitments and expenditures.

### 4.3 Finance

**Depends on:** Core  
**Scope:** Budgets, cost centers, allocations, expenses, financial approvals and reporting. Can integrate with Positions, Travel and Procurement without requiring those modules in every installation.

### 4.4 AI Services — Future

**Depends on:** Core  
**Scope:** Optional intelligent search, document analysis, summaries, suggestions and module-specific assistance. AI must **not** be a requirement for Core or other business modules; integrations are enabled only when AI Services is installed and authorized.

### 4.5 Workforce Dashboard — Possible future separation

A dedicated dashboard/reporting module could eventually be separated if its independence adds value. Initially, workforce-specific reporting may remain part of Positions, while general dashboard infrastructure belongs to Core.

## 5. Intended dependency model

```text
                          +---------------------------+
                          |        Insite Core        |
                          | Identity, People, Org,    |
                          | Permissions, UI, Services |
                          +-------------+-------------+
                                        |
             +--------------------------+-------------------------+
             |                |             |          |           |
         Positions          Resumes       Support    Content    Page Help
             |
         Recruitment

Other optional Core-based modules:
  Travel Management     Procurement     Finance     AI Services

Optional integrations:
  Travel  <----> Finance
  Procurement <-> Finance
  Positions <--> Finance
  Resumes <--> Positions / Recruitment
  Other modules <--> AI Services (when installed and authorized)
```

Modules should integrate through explicit contracts and published events rather than depending directly on one another's internal implementation. Mandatory dependencies are validated before activation; optional integrations gracefully disappear if their partner module is unavailable.

## 6. Example customer configurations

| Customer installation | Enabled modules |
|---|---|
| Basic Directory | Core only |
| Staffing Office | Core + Positions + Recruitment + Resumes |
| Procurement Office | Core + Procurement + Finance |
| Travel Department | Core + Travel + Finance |
| Full Enterprise | Core + all applicable business modules, optionally AI |
| Specialized Customer | Core + any compatible subset of modules |

Each installation has **its own application and database**. Customer data is not combined into a shared cross-customer database.

## 7. Planned implementation and extraction order

1. Finish Core's module lifecycle, migration ownership and upgrade safeguards.
2. Establish shared contracts, events and extension points between Core and modules.
3. Extract **Positions** first, including job titles and assignments.
4. Extract **Recruitment**, then **Resumes**.
5. Extract **Support**, **Content Management** and **Page Help**.
6. Decide whether workforce-specific dashboards warrant a separate module.
7. Validate installation, upgrades, module disablement and data preservation independently.
8. Develop **Travel Management**, **Procurement** and **Finance**.
9. Add optional **AI Services** and integrations when appropriate.

Changes will be incremental, with automated testing and production-safe deployment verification at each checkpoint. Existing functionality should continue working during extraction.

## 8. Architecture rules and safeguards

- **Core is always installed.** Other modules can be selected independently within their declared dependency requirements.
- **One installation/database per customer.** Never assume shared customer data or shared migrations.
- **Single Git repository initially.** Maintain clearly defined module boundaries to support future packaging.
- **One module owns its business logic and database structures.** Shared primitives belong in Core.
- **Disablement preserves data.** Disabling a module hides and blocks its functionality but does not automatically drop its tables or delete records.
- **Backend authorization is mandatory.** Disabled modules remain inaccessible even with stale route caches; hiding menus alone is insufficient.
- **Upgrade preflight precedes deployment changes.** Check compatibility and dependencies before any migration or activation change.
- **Migrations are explicit and controlled.** Backups, migration execution, rollback feasibility and data retention require separate verification; a successful static preflight alone does not prove them.
- **Optional integrations remain optional.** Finance and AI must not become implicit requirements for unrelated modules.
- **Keep Core reusable.** Resist adding business-specific logic solely because more than one module might need it.

## 9. Current milestone context

As of the verified **Milestone 4C.3** checkpoint, commit `5d61740` on `architecture/modular-foundation`:

- Module discovery, dependency resolution, activation, startup loading and route caching have been tested.
- Module diagnostics and protection against disabled-module access through stale cached routes have been tested.
- Read-only deployment preflight and Core contract compatibility checks have been added.
- The complete application test suite passed **300 tests (1,577 assertions)**, and the frontend build passed.
- **Next:** Milestone 4C.4 — module database ownership and migration safety, before extracting existing business features.

---

*Planning document: this describes the intended module boundaries and implementation sequence, not a claim that all listed modules are already implemented or separately installable.*
