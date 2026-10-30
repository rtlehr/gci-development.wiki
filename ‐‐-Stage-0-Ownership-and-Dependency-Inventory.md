# Insite Portal — Stage 0 Ownership and Dependency Inventory
**Status:** Proposed mapping for review; no application files or database records changed.  
**Version:** Draft 1.0 · **Date:** 2026-10-30  
**Source:** `reArch.zip` extracted as `insite_audit`; companion to *Insite Portal — Modular Architecture Blueprint*.

> **Important:** This is a *source-code inventory*, not a verified production schema diagram or execution-tested dependency graph. Assignments marked “review” require decisions before extraction. Laravel migrations and routes were inspected as source; tests/build were not executed.

## 1. Scope and ground rules
- Inventoried **45 model classes**, **52 migration files**, **31 route files**, **46 controller files**, and **107 Vue page components** in the supplied snapshot.
- Table ownership is defined by the owner of the associated business model or infrastructure responsibility; *existing migration filenames and history must remain stable* for legacy installs.
- A model’s location in Core does **not** grant every user permission to view its records. Authorization remains per action, scope and data classification.
- Cross-module direct Eloquent relationships are recorded as extraction risks, not as evidence they should be deleted immediately.

## 2. Authoritative model ownership (all model files)
| Current model | Proposed owner | Migration action |
|---|---|---|
| `app/Models/Address.php` | `Core.People` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/Alert.php` | `Core.Notifications` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/Attachment.php` | `Core.Attachments` | Review foreign keys, UI references, security and migrations before extraction. |
| `app/Models/Candidate.php` | `Recruitment` | Review foreign keys, UI references, security and migrations before extraction. |
| `app/Models/CandidateStepEvent.php` | `Recruitment` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/ContentPage.php` | `Content` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/ContentPageFaqItem.php` | `Content` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/CustomField.php` | `Core.Forms` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/CustomFieldOption.php` | `Core.Forms` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/CustomFieldValue.php` | `Core.Forms` | Review foreign keys, UI references, security and migrations before extraction. |
| `app/Models/DataImport.php` | `Core.Imports` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/DataImportChange.php` | `Core.Imports` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/DataImportMappingTemplate.php` | `Core.Imports` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/DataImportRow.php` | `Core.Imports` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/Group.php` | `Core.Organizations` | Review foreign keys, UI references, security and migrations before extraction. |
| `app/Models/ImpersonationLog.php` | `Core.Security` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/JobTitle.php` | `Positions` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/JobTitleSkill.php` | `Positions` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/JobTitleTask.php` | `Positions` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/MessageBox.php` | `Core.UI` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/Organization.php` | `Core.Organizations` | Review foreign keys, UI references, security and migrations before extraction. |
| `app/Models/PageHelp.php` | `PageHelp` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/Permission.php` | `Core.Authorization` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/Person.php` | `Core.People` | Review foreign keys, UI references, security and migrations before extraction. |
| `app/Models/PersonNote.php` | `Core.People` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/PersonPhoneNumber.php` | `Core.People` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/Position.php` | `Positions` | Review foreign keys, UI references, security and migrations before extraction. |
| `app/Models/PositionActivity.php` | `Positions` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/PositionAssignment.php` | `Positions` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/PositionCustomSkill.php` | `Positions` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/PositionCustomTask.php` | `Positions` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/Resume.php` | `Resumes` | Review foreign keys, UI references, security and migrations before extraction. |
| `app/Models/ResumeEntry.php` | `Resumes` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/ResumeFormat.php` | `Resumes` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/Role.php` | `Core.Authorization` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/SiteSetting.php` | `Core.Settings` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/Team.php` | `Core.Organizations` | Review foreign keys, UI references, security and migrations before extraction. |
| `app/Models/Ticket.php` | `Support` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/TicketActivity.php` | `Support` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/User.php` | `Core.Identity` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/UserEventLog.php` | `Core.Audit` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/UserListPreference.php` | `Core.UI` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/Workflow.php` | `Recruitment` | Review foreign keys, UI references, security and migrations before extraction. |
| `app/Models/WorkflowStep.php` | `Recruitment` | Preserve class alias/adapters first; relocate only after tests. |
| `app/Models/WorkflowStepStatus.php` | `Recruitment` | Preserve class alias/adapters first; relocate only after tests. |

### Explicit decisions embedded in this map
- `Person` is in Core as the authoritative directory identity/person record; candidate, resume, travel and finance records refer to its stable identifier.
- `PositionAssignment` and `JobTitle*` belong to Positions, even though they reference Core entities.
- Existing `Workflow*` models are recruitment-specific **until proven generic by use cases**; they remain Recruitment-owned.
- `MessageBox` is initially Core UI administration, but may become an optional extension if customer variability requires it.
- Groups/Teams are initially Core directory records; validate whether they contain a business-specific concept before moving them.

## 3. Migration ownership and table creation (all migration files)
**Do not rename, replay or rehome these migrations until we have a tested migration-registration approach for existing databases.**

| Existing migration file | Proposed owner | Tables created / schema actions detected |
|---|---|---|
| `000_create_users_table.php` | `Core.Platform` | create: `users`, `password_reset_tokens`, `sessions` |
| `010_create_cache_table.php` | `Core.Platform` | create: `cache`, `cache_locks` |
| `020_create_jobs_table.php` | `Core.Platform` | create: `jobs`, `job_batches`, `failed_jobs` |
| `030_create_permissions_table.php` | `Core.Authorization` | create: `permissions` |
| `040_create_roles_table.php` | `Core.Authorization` | create: `roles` |
| `050_create_permission_user_table.php` | `Core.Authorization` | create: `permission_user` |
| `060_create_role_user_table.php` | `Core.Authorization` | create: `role_user` |
| `070_create_permission_role_table.php` | `Core.Authorization` | create: `permission_role` |
| `080_create_people_table.php` | `Core.People` | create: `people` |
| `090_create_user_list_preferences_table.php` | `Core.UI` | create: `user_list_preferences` |
| `100_create_groups_table.php` | `Core.Organizations` | create: `groups` |
| `110_create_teams_table.php` | `Core.Organizations` | create: `teams` |
| `120_create_person_group_table.php` | `Core.People` | create: `person_group` |
| `130_create_person_team_table.php` | `Core.People` | create: `person_team` |
| `140_create_organizations_table.php` | `Core.Organizations` | create: `organizations` |
| `150_create_job_titles_table.php` | `Positions` | create: `job_titles` |
| `160_create_workflows_table.php` | `Recruitment` | create: `workflows` |
| `170_create_workflow_steps_table.php` | `Recruitment` | create: `workflow_steps` |
| `180_create_workflow_step_statuses_table.php` | `Recruitment` | create: `workflow_step_statuses` |
| `190_create_addresses_table.php` | `Core.People` | create: `addresses` |
| `200_create_person_phone_numbers_table.php` | `Core.People` | create: `person_phone_numbers` |
| `2026_09_18_090000_create_message_boxes_tables.php` | `Core.UI` | create: `message_boxes`, `message_box_user_states`, `message_box_submissions` |
| `2026_10_05_180000_create_resume_database.php` | `Resumes (also writes Core permissions)` | create: `resume_formats`, `resumes`, `resume_entries` |
| `210_create_person_notes_table.php` | `Core.People` | create: `person_notes` |
| `220_create_tickets_table.php` | `Support` | create: `tickets` |
| `230_create_ticket_activities_table.php` | `Support` | create: `ticket_activities` |
| `240_create_ticket_user_table.php` | `Support` | create: `ticket_user` |
| `250_create_ticket_watchers_table.php` | `Support` | create: `ticket_watchers` |
| `260_create_attachments_table.php` | `Core.Attachments` | create: `attachments` |
| `270_create_page_help_table.php` | `PageHelp` | create: `page_help` |
| `280_create_positions_table.php` | `Positions` | create: `positions` |
| `290_create_position_assignments_table.php` | `Positions` | create: `position_assignments` |
| `300_create_candidates_table.php` | `Recruitment` | create: `candidates` |
| `310_create_candidate_step_events_table.php` | `Recruitment` | create: `candidate_step_events` |
| `320_create_alerts_table.php` | `Core.Notifications` | create: `alerts` |
| `330_create_position_activities_table.php` | `Positions` | create: `position_activities` |
| `340_create_job_title_skills_table.php` | `Positions` | create: `job_title_skills` |
| `350_create_job_title_tasks_table.php` | `Positions` | create: `job_title_tasks` |
| `360_create_position_custom_skills_table.php` | `Positions` | create: `position_custom_skills` |
| `370_create_position_custom_tasks_table.php` | `Positions` | create: `position_custom_tasks` |
| `380_create_site_settings_table.php` | `Core.Platform` | create: `site_settings` |
| `390_create_content_pages_table.php` | `Content` | create: `content_pages` |
| `400_create_content_page_faq_items_table.php` | `Content` | create: `content_page_faq_items` |
| `410_create_impersonation_logs_table.php` | `Core.Security` | create: `impersonation_logs` |
| `420_create_custom_fields_tables.php` | `Core.Forms` | create: `custom_fields`, `custom_field_options`, `custom_field_values` |
| `430_create_user_event_logs_table.php` | `Core.Audit` | create: `user_event_logs` |
| `440_encrypt_person_code_with_lookup_hash.php` | `Core.People` | alter: `people` |
| `450_add_sensitive_flag_to_custom_fields.php` | `Core.Forms` | alter: `custom_fields` |
| `450_create_data_import_tables.php` | `Core.Imports` | create: `data_import_mapping_templates`, `data_imports`, `data_import_rows`, `data_import_changes` |
| `460_encrypt_data_import_payloads.php` | `Core.Imports` | alter: `data_imports`, `data_import_rows` |
| `470_create_application_installation_state_table.php` | `Core.Platform` | create: `application_installation_state` |
| `480_make_users_email_nullable.php` | `Core.Platform` | alter: `users` |

### High-risk migration details
- `2026_10_05_180000_create_resume_database.php` creates three Resumes tables but also seeds permission definitions and performs permission-cache invalidation; separating it requires preserving side effects.
- `420_create_custom_fields_tables.php` has polymorphic `fieldable_type` / `fieldable_id` links. Changing model namespaces may make existing polymorphic values unreadable unless a stable morph map/backfill is designed.
- `440_encrypt_person_code_with_lookup_hash.php` and `460_encrypt_data_import_payloads.php` are security-sensitive data transformations; do not replay or regenerate keys.
- `470_create_application_installation_state_table.php` participates in setup state; preserve existing installer behavior.
- Existing foreign keys and `cascadeOnDelete` are significant for optional-module uninstall policy. Disabling does not delete tables or data.

## 4. Route file ownership (all route files)
| Current route file | Proposed registrar | Risk/action |
|---|---|---|
| `routes/Alerts.php` | `Core.Notifications` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/Candidate.php` | `Recruitment` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/Groups.php` | `Core.Organizations` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/Organizations.php` | `Core.Organizations` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/Permissions.php` | `Core.Authorization/Security` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/PositionAssignments.php` | `Positions` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/Roles.php` | `Core.Authorization/Security` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/Teams.php` | `Core.Organizations` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/Ticket.php` | `Support` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/UserPermissions.php` | `Core.Authorization/Security` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/Workflow.php` | `Recruitment` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/console.php` | `Core scheduler + module commands` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/content-pages.php` | `Content (public shell Core)` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/custom-fields.php` | `Core.Forms` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/dashboard-integration.php` | `Core dashboard host + module contributions (review)` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/dashboard-pmo-integration.php` | `Positions dashboard extension (review)` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/data-imports.php` | `Core.Imports + module adapters` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/email.php` | `Core.Notifications` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/impersonation.php` | `Core.Authorization/Security` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/jobTitles.php` | `Positions` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/message-boxes.php` | `Core.UI` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/page-help.php` | `PageHelp` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/people.php` | `Core.People` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/portal.php` | `Mixed: Core portal shell, Core People, Positions, Recruitment, Support, Alerts` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/position.php` | `Positions` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/public.php` | `Content (public shell Core)` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/resumes.php` | `Resumes` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/settings.php` | `Core` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/site-settings.php` | `Core` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/user-event-log.php` | `Core` | Preserve route names, URLs, permission middleware and Wayfinder output |
| `routes/web.php` | `Core bootstrap + modular registrars` | Preserve route names, URLs, permission middleware and Wayfinder output |

**Route hotspot:** `routes/web.php` explicitly requires many feature route files. `routes/portal.php` contains dashboard, People, Job Titles, Positions and Candidates routes together. Introduce module route registrars behind adapters, rather than deleting these files in a single change.

## 5. Controller ownership inventory
| Existing controller | Proposed owner |
|---|---|
| `app/Http/Controllers/Admin/ContentPageController.php` | `Content (public shell Core)` |
| `app/Http/Controllers/Admin/CustomFieldController.php` | `Core.Forms` |
| `app/Http/Controllers/Admin/DataImportController.php` | `Core.Imports + module adapters` |
| `app/Http/Controllers/Admin/ImpersonationController.php` | `Core.Authorization/Security` |
| `app/Http/Controllers/Admin/MessageBoxController.php` | `Core.UI` |
| `app/Http/Controllers/Admin/UserEventLogController.php` | `Core/shared — verify` |
| `app/Http/Controllers/AdminController.php` | `Core/shared — verify` |
| `app/Http/Controllers/AttachmentController.php` | `Core.Attachments` |
| `app/Http/Controllers/Auth/OwnerRecoveryController.php` | `Core` |
| `app/Http/Controllers/CandidateController.php` | `Recruitment` |
| `app/Http/Controllers/Controller.php` | `Core/shared — verify` |
| `app/Http/Controllers/GroupController.php` | `Core.Organizations` |
| `app/Http/Controllers/JobTitleController.php` | `Positions` |
| `app/Http/Controllers/MessageBoxInteractionController.php` | `Core.UI` |
| `app/Http/Controllers/OrganizationController.php` | `Core.Organizations` |
| `app/Http/Controllers/PageHelpAdminController.php` | `PageHelp` |
| `app/Http/Controllers/PageHelpController.php` | `PageHelp` |
| `app/Http/Controllers/PeopleController.php` | `Core.People` |
| `app/Http/Controllers/PermissionController.php` | `Core.Authorization/Security` |
| `app/Http/Controllers/Portal/AlertController.php` | `Core.Notifications` |
| `app/Http/Controllers/Portal/CandidateController.php` | `Recruitment` |
| `app/Http/Controllers/Portal/DashboardController.php` | `Core.UI + Positions adapter (review)` |
| `app/Http/Controllers/Portal/JobTitleController.php` | `Positions` |
| `app/Http/Controllers/Portal/PeopleController.php` | `Core.People` |
| `app/Http/Controllers/Portal/PersonNoteController.php` | `Core.People` |
| `app/Http/Controllers/Portal/PositionController.php` | `Positions` |
| `app/Http/Controllers/Portal/TicketController.php` | `Support` |
| `app/Http/Controllers/PositionAssignmentsController.php` | `Positions` |
| `app/Http/Controllers/PositionCandidateController.php` | `Recruitment ↔ Positions integration adapter` |
| `app/Http/Controllers/PositionCustomSkillTaskController.php` | `Positions` |
| `app/Http/Controllers/PositionsController.php` | `Positions` |
| `app/Http/Controllers/Public/ContentPageController.php` | `Content (public shell Core)` |
| `app/Http/Controllers/Public/HomeController.php` | `Content (public shell Core)` |
| `app/Http/Controllers/ResumeController.php` | `Resumes` |
| `app/Http/Controllers/ResumeFormatController.php` | `Resumes` |
| `app/Http/Controllers/RoleController.php` | `Core.Authorization/Security` |
| `app/Http/Controllers/Settings/ProfileController.php` | `Core` |
| `app/Http/Controllers/Settings/SecurityController.php` | `Core` |
| `app/Http/Controllers/Setup/InitialSetupController.php` | `Core` |
| `app/Http/Controllers/SiteSettingController.php` | `Core/shared — verify` |
| `app/Http/Controllers/TeamController.php` | `Core.Organizations` |
| `app/Http/Controllers/TicketAdminController.php` | `Support` |
| `app/Http/Controllers/TicketController.php` | `Support` |
| `app/Http/Controllers/TicketScreenshotController.php` | `Support` |
| `app/Http/Controllers/UserPermissionController.php` | `Core.Authorization/Security` |
| `app/Http/Controllers/WorkflowController.php` | `Recruitment` |

## 6. Vue Inertia pages (all page files)
Generated Wayfinder route/action types are **build artifacts**, not independent business modules. Maintain backward-compatible page identifiers during transition.

| Existing Vue page | Proposed owner |
|---|---|
| `resources/js/pages/Admin/ComponentShowcase.vue` | `Core/shared — verify` |
| `resources/js/pages/Admin/ContentPages/Create.vue` | `Content (public shell Core)` |
| `resources/js/pages/Admin/ContentPages/Edit.vue` | `Content (public shell Core)` |
| `resources/js/pages/Admin/ContentPages/Index.vue` | `Content (public shell Core)` |
| `resources/js/pages/Admin/CustomFields/Create.vue` | `Core.Forms` |
| `resources/js/pages/Admin/CustomFields/Edit.vue` | `Core.Forms` |
| `resources/js/pages/Admin/CustomFields/Index.vue` | `Core.Forms` |
| `resources/js/pages/Admin/DataImport/Create.vue` | `Core.Imports + module adapters` |
| `resources/js/pages/Admin/DataImport/Index.vue` | `Core.Imports + module adapters` |
| `resources/js/pages/Admin/DataImport/Show.vue` | `Core.Imports + module adapters` |
| `resources/js/pages/Admin/Groups/Create.vue` | `Core.Organizations` |
| `resources/js/pages/Admin/Groups/Edit.vue` | `Core.Organizations` |
| `resources/js/pages/Admin/Groups/Index.vue` | `Core.Organizations` |
| `resources/js/pages/Admin/Impersonation/Index.vue` | `Core.Authorization/Security` |
| `resources/js/pages/Admin/Index.vue` | `Core/shared — verify` |
| `resources/js/pages/Admin/MessageBoxes/Create.vue` | `Core.UI` |
| `resources/js/pages/Admin/MessageBoxes/Edit.vue` | `Core.UI` |
| `resources/js/pages/Admin/MessageBoxes/Index.vue` | `Core.UI` |
| `resources/js/pages/Admin/Organizations/Create.vue` | `Core.Organizations` |
| `resources/js/pages/Admin/Organizations/Edit.vue` | `Core.Organizations` |
| `resources/js/pages/Admin/Organizations/Index.vue` | `Core.Organizations` |
| `resources/js/pages/Admin/PageHelp/Create.vue` | `PageHelp` |
| `resources/js/pages/Admin/PageHelp/Edit.vue` | `PageHelp` |
| `resources/js/pages/Admin/PageHelp/Index.vue` | `PageHelp` |
| `resources/js/pages/Admin/Permissions/Create.vue` | `Core.Authorization/Security` |
| `resources/js/pages/Admin/Permissions/Edit.vue` | `Core.Authorization/Security` |
| `resources/js/pages/Admin/Permissions/Index.vue` | `Core.Authorization/Security` |
| `resources/js/pages/Admin/ResumeFormats/Edit.vue` | `Resumes` |
| `resources/js/pages/Admin/ResumeFormats/Index.vue` | `Resumes` |
| `resources/js/pages/Admin/Roles/Create.vue` | `Core.Authorization/Security` |
| `resources/js/pages/Admin/Roles/Edit.vue` | `Core.Authorization/Security` |
| `resources/js/pages/Admin/Roles/Index.vue` | `Core.Authorization/Security` |
| `resources/js/pages/Admin/SiteSettings/Index.vue` | `Core` |
| `resources/js/pages/Admin/Teams/Create.vue` | `Core.Organizations` |
| `resources/js/pages/Admin/Teams/Edit.vue` | `Core.Organizations` |
| `resources/js/pages/Admin/Teams/Index.vue` | `Core.Organizations` |
| `resources/js/pages/Admin/Tickets/Index.vue` | `Support` |
| `resources/js/pages/Admin/Tickets/Show.vue` | `Support` |
| `resources/js/pages/Admin/UserEventLog/Day.vue` | `Core/shared — verify` |
| `resources/js/pages/Admin/UserEventLog/Index.vue` | `Core/shared — verify` |
| `resources/js/pages/Admin/UserEventLog/UserActivity.vue` | `Core/shared — verify` |
| `resources/js/pages/Admin/Users/EditPermissions.vue` | `Core.Authorization/Security` |
| `resources/js/pages/Admin/Users/Index.vue` | `Core/shared — verify` |
| `resources/js/pages/Candidates/Create.vue` | `Recruitment` |
| `resources/js/pages/Candidates/Edit.vue` | `Recruitment` |
| `resources/js/pages/Candidates/Index.vue` | `Recruitment` |
| `resources/js/pages/Candidates/Show.vue` | `Recruitment` |
| `resources/js/pages/Dashboard.vue` | `Core.UI dashboard + Positions widgets` |
| `resources/js/pages/JobTitleRequirements/Index.vue` | `Positions` |
| `resources/js/pages/JobTitleSkills/Index.vue` | `Positions` |
| `resources/js/pages/JobTitleTasks/Index.vue` | `Positions` |
| `resources/js/pages/People/Create.vue` | `Core.People` |
| `resources/js/pages/People/Edit.vue` | `Core.People` |
| `resources/js/pages/People/Index.vue` | `Core.People` |
| `resources/js/pages/People/Show.vue` | `Core.People` |
| `resources/js/pages/Portal/Alerts/Index.vue` | `Core.Notifications` |
| `resources/js/pages/Portal/Candidates/Create.vue` | `Recruitment` |
| `resources/js/pages/Portal/Candidates/Edit.vue` | `Recruitment` |
| `resources/js/pages/Portal/Candidates/Index.vue` | `Recruitment` |
| `resources/js/pages/Portal/Candidates/Show.vue` | `Recruitment` |
| `resources/js/pages/Portal/Dashboard.vue` | `Core.UI dashboard + Positions widgets` |
| `resources/js/pages/Portal/JobTitleRequirements/Index.vue` | `Positions` |
| `resources/js/pages/Portal/JobTitles/Create.vue` | `Positions` |
| `resources/js/pages/Portal/JobTitles/Edit.vue` | `Positions` |
| `resources/js/pages/Portal/JobTitles/Index.vue` | `Positions` |
| `resources/js/pages/Portal/JobTitles/Show.vue` | `Positions` |
| `resources/js/pages/Portal/People/Create.vue` | `Core.People` |
| `resources/js/pages/Portal/People/Edit.vue` | `Core.People` |
| `resources/js/pages/Portal/People/Index.vue` | `Core.People` |
| `resources/js/pages/Portal/People/Show.vue` | `Core.People` |
| `resources/js/pages/Portal/Positions/Create.vue` | `Positions` |
| `resources/js/pages/Portal/Positions/Edit.vue` | `Positions` |
| `resources/js/pages/Portal/Positions/Index.vue` | `Positions` |
| `resources/js/pages/Portal/Positions/Show.vue` | `Positions` |
| `resources/js/pages/Portal/Resumes/Edit.vue` | `Resumes` |
| `resources/js/pages/Portal/Resumes/Index.vue` | `Resumes` |
| `resources/js/pages/Portal/Resumes/Show.vue` | `Resumes` |
| `resources/js/pages/Portal/Resumes/Upload.vue` | `Resumes` |
| `resources/js/pages/Portal/Tickets/Create.vue` | `Support` |
| `resources/js/pages/Portal/Tickets/Index.vue` | `Support` |
| `resources/js/pages/Portal/Tickets/Show.vue` | `Support` |
| `resources/js/pages/PositionAssignments/Create.vue` | `Positions` |
| `resources/js/pages/PositionAssignments/Edit.vue` | `Positions` |
| `resources/js/pages/Positions/Create.vue` | `Positions` |
| `resources/js/pages/Positions/Edit.vue` | `Positions` |
| `resources/js/pages/Positions/Index.vue` | `Positions` |
| `resources/js/pages/Positions/Show.vue` | `Positions` |
| `resources/js/pages/Public/ContentPages/Show.vue` | `Content (public shell Core)` |
| `resources/js/pages/Public/Home.vue` | `Core shell + Content extension` |
| `resources/js/pages/Tickets/Create.vue` | `Support` |
| `resources/js/pages/Welcome.vue` | `Core/shared — verify` |
| `resources/js/pages/Workflows/Create.vue` | `Recruitment` |
| `resources/js/pages/Workflows/Edit.vue` | `Recruitment` |
| `resources/js/pages/Workflows/Index.vue` | `Recruitment` |
| `resources/js/pages/auth/BootstrapLogin.vue` | `Core` |
| `resources/js/pages/auth/ConfirmPassword.vue` | `Core` |
| `resources/js/pages/auth/ForgotPassword.vue` | `Core` |
| `resources/js/pages/auth/Login.vue` | `Core` |
| `resources/js/pages/auth/OwnerRecovery.vue` | `Core` |
| `resources/js/pages/auth/Register.vue` | `Core` |
| `resources/js/pages/auth/ResetPassword.vue` | `Core` |
| `resources/js/pages/auth/TwoFactorChallenge.vue` | `Core` |
| `resources/js/pages/auth/VerifyEmail.vue` | `Core.Notifications` |
| `resources/js/pages/settings/Appearance.vue` | `Core` |
| `resources/js/pages/settings/Profile.vue` | `Core` |
| `resources/js/pages/settings/Security.vue` | `Core` |
| `resources/js/pages/setup/InitialSetup.vue` | `Core` |

## 7. Service hotspots and published contracts
| Current source | Current issue | Target boundary |
|---|---|---|
| `app/Services/PositionService.php` | Business mutations on Positions | Move behavior to Positions; publish `PositionDirectory` and controlled commands |
| `app/Services/ProjectManagerDashboardService.php` | Uses workforce data in shared services | Positions contribution to Core dashboard host |
| `app/Services/PortalWorkforceAccessService.php` | Crosses UI + workforce access | Positions policy/query adapter; retain Core authorization |
| `app/Services/DataImport/ImportMappingRegistry.php` | Hard-coded People/Position/Candidate/Assignment mappings | Core import registry + per-owner mapping providers |
| `app/Services/DataImport/ImportExecutionService.php` | Business persistence mixed with generic import orchestration | Core execution engine delegates writes to module-owned handlers |
| `app/Services/CustomFieldService.php` | Generic field framework bound to entity types | Core form schema engine; module-defined entity bindings |
| `app/Services/Resumes/DocxResumeParser.php` | Resume-specific parsing | Resumes-owned internal service |
| `app/Services/ContentPageNavigationService.php` | Public content menus in shared services | Content contributes nav to Core shell |
| `app/Services/PermissionService.php` | Universal authorization | Core authorization; module-defined permission catalog |
| `app/Services/Identity/AdfsPersonCodeProvider.php` | Identity provider | Core identity, unchanged until smoke-tested |
| `app/Services/AttachmentService.php` | Generic storage and visibility | Core secure attachments, module-specific attachment policies |
| `app/Services/AlertService.php` | Shared notifications | Core notification delivery; module event publishers |

### Minimum contract set for first migration
- `PersonDirectory`: read authorized person summaries by stable ID; prevent business modules from writing arbitrary People columns.
- `OrganizationDirectory`: read organization tree and identifiers; no Positions-specific data.
- `PositionDirectory`: read positions/availability/status and validate references; returns DTOs, not shared mutable Eloquent models.
- `PositionAssignmentCommands`: scoped staffing updates with authorization and audit.
- `ModuleRegistry` + `ModuleManifest`: installed, enabled, compatibility, dependencies and provider registration.
- `NavigationContributor`, `PageExtensionContributor`, `FieldSchemaContributor`: module-owned capabilities with server-side permission checks.
- `ImportMappingContributor`: import entity keys and record adapters registered by the entity owner; keep legacy keys stable.
- `EventEnvelopeV1`: event UUID, version, timestamp, actor/context, relevant entity IDs, payload, idempotency/retry rules.

## 8. Cross-module dependency hotspots
1. **Recruitment ↔ Positions:** `Candidate` references `Position` and its recruitment workflow; `Position` exposes candidate relationships. Direction should become Recruitment → Positions contract, with Positions using optional Recruitment-provided extension or read model.
2. **Resumes ↔ People:** `Resume` references Core `Person`; current Person tabs and resume workflows must become optional Resumes contributions. No resume-specific field is required for Core to boot.
3. **Imports ↔ domain models:** `ImportMappingRegistry` has specific business entity definitions. Extract registrations with ownership-aware rollback and matching.
4. **Dashboard ↔ Positions:** workforce dashboard queries and access checks should move into Positions while Core owns layout and contribution APIs.
5. **Files ↔ business records:** attachment authorization must ask the record owner. Do not assume an accessible Person implies access to all Resume/Finance/Travel attachments.
6. **Permissions ↔ modules:** module manifest registers permission keys and policy services. Keep existing role grants through the move; disabled modules deny route access regardless of grants.

## 9. Future AI connectivity — explicitly optional
**New requirement recorded:** Some customer installations will have AI integration; others will not. This is a proposed boundary, not implemented functionality.

| Layer | Owns | Must not own |
|---|---|---|
| Core extension points | Provider-neutral capability registration, authorization checks, audit hook interfaces, optional navigation slots | AI vendors, prompts, embeddings, inference jobs, model credentials |
| Optional `ai-integration` module | Provider adapters, API credentials, model configuration, usage limits, approved prompting/orchestration, AI job lifecycle, logging/redaction policies | Core authentication, People identity, Finance or Positions authoritative data |
| Business modules | Specific opt-in AI use cases (e.g., resume matching assistance, travel document extraction), their consent/data scope and human review rules | Hard dependency on AI for normal business workflows |

- **No installed AI module:** Core, Positions, Recruitment, Resumes, Travel, Procurement and Finance remain operational; AI buttons/endpoints/jobs are absent, not broken placeholders.
- **AI enabled:** check *installation activation*, *user permission*, *record permission*, *data classification*, and *provider policy* before sending data to an AI vendor.
- Use customer-specific secrets management; never commit model API keys or transmit protected information by default. Define retention, data residency, audit and vendor handling before production use.
- Prefer one provider-neutral AI capability interface; business modules request a capability and handle “not available,” rather than import a vendor SDK directly.
- AI outputs are advisory by default and require review before mutating authoritative business records, especially staffing, finance or procurement.
- Future AI functionality should have its own package/version, integration tests, off-switch, and provider outage fallback path.

## 10. Immediate validation commands — before first source change
Run from your **separate working branch**, against a development/test database only:

```powershell
git status
git switch -c architecture/modular-foundation
php artisan test
npm run build
php artisan route:list > route-baseline.txt
php artisan migrate:status > migration-baseline.txt
```

If the branch already exists, switch to it instead. Store command output outside deployed web content. `route:list`/`migrate:status` may require a configured development environment. Record pre-existing failures rather than mixing unrelated fixes into the modular migration.

**Database backup gate:** a source copy is not a database backup. Export the relevant dev database before any schema-affecting work, and verify it can be restored in a disposable database.

## 11. Decisions to approve before implementation
1. Confirm `People`, `Organization`, `Group`, and `Team` Core ownership; verify personnel-related use cases that may make `Group/Team` business-specific.
2. Confirm Recruitment requires Positions, and Resumes is separately optional.
3. Confirm keeping candidate workflows in Recruitment rather than moving current tables to Core.
4. Decide initial installed-package policy: one source artifact with enablement controls first, or customer-specific Composer package set from day one. **Recommendation:** start with runtime registration/activation proof while retaining one repository.
5. Decide whether Page Help, Support, and public Content are optional deployable modules or always-on shared extensions.
6. Confirm AI is optional *and cannot be a dependency of Core or any mandatory module*; approve separate AI capability module in future.
7. Confirm no existing migration files are renamed and route name aliases stay intact during first refactors.

## 12. Proposed next work package (still no business code movement)
**Stage 0B — baseline and dependency validation**: collect route list, migration status, test/build outcomes, cross-domain foreign keys, model polymorphic values, import registration keys, nav registrations, and permissions; resolve the seven decisions above. Then Stage 1 can introduce a read-only module manifest and demonstration module with safe install/disable behavior.

---
**GitHub Wiki:** Page title: **Insite Portal — Stage 0 Ownership and Dependency Inventory**. Link it from the Modular Architecture Blueprint. Keep revisions dated and preserve historical decisions.
