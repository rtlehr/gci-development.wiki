# IRAD Public Portal and Admin Modernization Plan

## Purpose

This plan guides the transition of IRAD from a primarily administrative application into a three-part experience:

1. **Public Experience** — available when no user is resolved
2. **Authenticated Portal Experience** — available when IRAD automatically detects and resolves a user
3. **Administrative Experience** — available to owners, administrators, and other authorized users

The Public and Portal experiences will share the same professional visual design. The existing admin application will remain in place while it is gradually improved.

IRAD will continue using its existing automatic identity detection. There will be no traditional sign-in or sign-out flow.

---

## Guiding Principles

- Preserve the existing working application.
- Move functionality incrementally instead of rebuilding it.
- Keep the existing admin area operational throughout the transition.
- Reuse existing models, services, permissions, workflows, and business rules.
- Create portal-specific controllers and resources when user-facing data requires a safer or simpler representation.
- Keep Public and Portal pages visually consistent.
- Keep impersonation fully functional.
- Maintain the Help and Alert systems in the upper-right header.
- Use responsive, accessible, reusable components.
- Avoid duplicating business logic between Portal and Admin experiences.
- Keep all configurable branding and public-facing text in Site Settings where practical.

---

# Target Application Structure

## Public Experience

Available when no user is automatically resolved.

Planned areas:

- Public home page
- Program overview
- Public resources
- FAQs
- Program contacts
- Public support entry, where appropriate
- General informational pages

The header will include:

- IRAD branding
- Public navigation
- Help `?` icon
- No Sign In button

---

## Authenticated Portal Experience

Available automatically after IRAD resolves the current user.

Planned areas:

- Portal home/dashboard
- Alerts
- Support tickets
- Requests
- Positions
- People directory
- Resources
- Profile and user-specific information
- Personalized assignments and work items

The header will include:

- IRAD branding
- Portal navigation
- Help `?` icon
- Alert bell and unread count
- Resolved user name
- User menu
- Dashboard button for owners and administrators
- Impersonation banner when active

---

## Administrative Experience

The current sidebar-based admin experience remains in place.

Planned improvements:

- Central Admin Portal landing page
- Global admin search
- Grouped access to modules, pages, settings, and actions
- Permission-aware search results
- Quick actions
- Recently used tools
- Site Settings
- Return-to-Portal navigation

---

# Shared Public/Portal Foundation

## Shared Layout

The Public and Portal experiences will use one shared layout:

- Responsive header
- Desktop navigation
- Mobile navigation
- Help panel
- Alert controls
- Account controls
- Impersonation banner
- Flash messages
- Main content container
- Footer
- Accessible skip link

## Brand Colors

Initial defaults:

- Primary green: `#005c43`
- Light gray: `#e3e3e3`
- Primary text: `#3a3a3a`

These will become configurable through Site Settings.

## Accessibility

Target: WCAG 2.2 AA.

Required behaviors:

- Keyboard-accessible navigation
- Visible focus indicators
- Semantic landmarks
- Correct heading structure
- Accessible labels for icon-only controls
- Sufficient color contrast
- Responsive touch targets
- Reduced-motion support
- No information conveyed by color alone

---

# Identity and Impersonation

## Automatic Identity Resolution

IRAD will continue resolving users through the existing identity system.

Expected behavior:

- No resolved user: public experience
- Resolved regular user: portal experience
- Resolved owner/admin: portal experience plus Dashboard access
- Impersonated user: portal reflects the impersonated identity and permissions

## Impersonation Requirements

- Impersonation remains available.
- The effective user's permissions control portal navigation and data.
- Alerts belong to the impersonated user.
- Help targeting follows the impersonated user's role and permissions.
- A persistent banner identifies the impersonated user.
- A clear return-to-original-user action is always available.
- Administrative permissions must not silently leak into the impersonated session.

---

# Help System

The existing Help system remains a core shared feature.

Requirements:

- Help `?` icon in the upper-right header
- Persistent right-side Help panel
- Page-specific help keys
- Panel can remain open while the user works
- Role and permission targeting
- Public, Portal, and Admin audience targeting
- “Manage help for this page” for authorized users
- Existing export/seed workflow retained
- Keyboard and screen-reader accessibility
- Same shared Help implementation in both Portal and Admin layouts

---

# Alert System

The existing Alert system remains a core Portal feature.

Requirements:

- Alert bell in the upper-right header
- Unread count badge
- Recent alerts popover
- Read/unread state
- Mark one alert as read
- Mark all alerts as read
- Full Alerts page
- Links to related tickets, requests, positions, workflows, or other records
- Effective-user behavior during impersonation
- Hidden when no user is resolved

---

# Detailed Migration Plan

## Phase 1 — Foundation and Boundaries

Status: substantially started

Tasks:

- Establish Public, Portal, and Admin page namespaces
- Establish route conventions
- Preserve current admin routes
- Create shared Public/Portal layout
- Add shared header and footer
- Add Help and Alert controls
- Add user name display
- Add owner/admin Dashboard button
- Preserve automatic identity resolution
- Preserve impersonation
- Add route and layout tests
- Confirm public pages work with no resolved user

Deliverable:

- Stable shared shell for Public and Portal pages
- Existing Admin area remains operational

---

## Phase 2 — Support Tickets

Recommended first migrated module.

### Portal Features

- View own tickets
- Submit a new ticket
- View ticket details
- Add permitted replies or updates
- View status and activity
- Access related attachments
- Receive alerts when tickets change

### Admin Features

Remain in the existing Admin area:

- View all tickets
- Assignment
- Prioritization
- Internal notes
- Status management
- Watchers
- Categories
- Reporting
- Administrative actions

### Technical Approach

- Reuse existing ticket models and services
- Add Portal-specific controllers/resources
- Return only user-safe fields
- Preserve current Admin controllers
- Add portal permissions and tests

---

## Phase 3 — User Dashboard and Alerts

### Portal Dashboard

Planned sections:

- Welcome message
- My alerts
- My assigned tickets
- My assigned positions
- My requests
- Pending actions
- Quick links
- Program announcements

### Admin Dashboard

Keep operational and management-focused content in Admin:

- PMO-wide summaries
- Ticket queues
- Position summaries
- Workflow status
- Administrative tools
- System-level indicators

---

## Phase 4 — Requests

### Portal Features

- Create a request
- View own requests
- View request status
- View request history
- Respond when action is required
- Receive alerts
- Access related Help content

### Admin Features

- Manage all requests
- Assign requests
- Change status
- Add internal notes
- Configure request types
- View reporting and queues

### Technical Requirements

- Define portal-safe request resources
- Add explicit portal permissions
- Reuse workflow and service logic
- Keep administrative actions server-protected

---

## Phase 5 — Positions

### Portal Features

Potential functionality:

- Browse available or relevant positions
- View approved position details
- View assigned positions
- View position status
- Access related tasks, skills, and requirements
- Submit or begin permitted actions

### Admin Features

Remain full-featured:

- Create and edit positions
- Manage assignments
- Manage custom skills and tasks
- Manage status
- Export data
- View internal notes and management fields

### Data Safety

Portal resources must not expose:

- Internal notes
- Sensitive funding information
- Private management fields
- Administrative identifiers
- Restricted assignment details

---

## Phase 6 — People Directory

### Portal Features

- Search directory
- View approved profile information
- Filter by organization, team, group, job title, or role
- View work contact information where permitted
- View organizational relationships

### Admin Features

Remain full-featured:

- Full person record management
- Addresses
- Phone numbers
- Attachments
- Resumes
- Notes
- Employment status
- Account linking
- Exports

### Data Safety

The Portal directory must use dedicated resources and field allowlists.

Do not expose private:

- Addresses
- Personal phone numbers
- Resumes
- Internal notes
- Security data
- Role-management data
- Sensitive employment details

---

## Phase 7 — Resources, FAQs, Contacts, and Informational Pages

Planned content:

- Program overview
- Program details
- Program contacts
- PMO contacts
- Resources
- FAQs
- Policies
- Documentation
- Announcements
- Help links

### Content Management

Add a lightweight page-management system for:

- Title
- Slug
- Navigation label
- Summary
- Rich content
- Visibility
- Publication status
- Menu location
- Sort order
- Effective and expiration dates
- Help key
- Created/updated by

Visibility options:

- Public
- Authenticated Portal
- Both

Application pages such as Positions, Directory, Requests, and Tickets should remain real application modules rather than CMS pages.

---

## Phase 8 — Admin Portal Dashboard and Search

Model this after the successful Unclad Collection Admin Portal.

### Goals

- One central landing page for all administrative functions
- Reduce dependence on memorizing sidebar locations
- Make large-scale application growth easier
- Improve discoverability for occasional administrators

### Search Features

Search should find:

- Modules
- Pages
- Settings
- Common actions
- Reports
- Configuration areas
- Management tools

Examples:

- “People”
- “Create Person”
- “Positions”
- “Page Help”
- “Roles”
- “Ticket Categories”
- “Site Settings”
- “Organizations”
- “Workflow Statuses”

### Search Requirements

- Permission-aware results
- Keyboard navigation
- Clear grouping
- Direct links
- Action descriptions
- No results for unauthorized pages
- Support synonyms and common terms
- Fast client-side filtering where practical

### Admin Portal Sections

Suggested groups:

- People and Workforce
- Positions and Assignments
- Requests and Workflows
- Support
- Organizations and Structure
- Content and Help
- Security and Access
- Configuration
- Reporting
- Site Settings

### Quick Access

Potential additions:

- Recently used tools
- Common actions
- Favorites
- Role-based shortcuts
- Search history, if useful

---

## Phase 9 — Site Settings

Model this after the Unclad Collection Site Settings system.

### Branding Settings

- Primary logo
- Alternate logo
- Compact logo/icon
- Header logo
- Footer logo
- Favicon
- Default image fallbacks

### Color Settings

- Primary color
- Primary hover color
- Secondary color
- Accent color
- Background color
- Surface color
- Border color
- Primary text color
- Muted text color

All values must have safe defaults and accessible contrast validation.

### Text Settings

- Site name
- Program name
- Public home heading
- Public home introduction
- Portal welcome heading
- Footer text
- Copyright text
- Support message
- Default contact text
- Announcement heading
- General metadata text

### Program Information

- Contract year
- Contract number
- Period of performance
- Program summary
- Program contacts
- PMO contacts
- Support contact
- General email
- General phone

### Navigation and Display Settings

- Header visibility options
- Footer visibility options
- Public navigation labels
- Portal navigation labels
- Home page section visibility
- Section ordering
- Contact section visibility
- FAQ section visibility
- Quick-link visibility

### Image Management

Use the same general image-management pattern as Unclad Collection:

- Upload
- Preview
- Replace
- Remove
- Store on configured disk
- Validate dimensions and file types
- Preserve safe fallback branding

### Administration

- Owners/admins only
- Permission-protected
- Audit who changed settings
- Preview before saving
- Clear cache after updates
- Exportable seed/config strategy where appropriate

---

## Phase 10 — Final Navigation and Admin Cleanup

After all user-facing modules have Portal equivalents:

- Remove ordinary user navigation from Admin
- Keep management actions in Admin
- Add consistent “View Portal” access from Admin
- Keep Dashboard access visible to owners/admins in Portal
- Review sidebar organization
- Remove obsolete links
- Add route redirects for legacy URLs
- Review breadcrumbs
- Standardize page titles and descriptions
- Confirm Help coverage
- Confirm Alert links
- Review permission boundaries
- Review mobile behavior
- Run full accessibility review

---

# Permission Strategy

Do not reuse broad administrative permissions for Portal visibility.

Suggested Portal permissions:

- `access_portal`
- `portal_view_dashboard`
- `portal_view_directory`
- `portal_view_positions`
- `portal_view_requests`
- `portal_create_requests`
- `portal_view_own_tickets`
- `portal_create_tickets`
- `portal_view_resources`
- `portal_view_program_contacts`

Suggested Admin permissions remain separate:

- `view_admin`
- Existing `access_*`, `create_*`, `read_*`, `update_*`, and `delete_*` permissions
- New Site Settings permissions
- New Admin Portal permissions, if needed

All authorization must remain enforced server-side.

---

# Recommended Technical Pattern

For modules shared by Portal and Admin:

```text
Shared model and business service
├── Portal controller
│   └── Portal-safe resource
└── Admin controller
    └── Full administrative resource
```

This keeps business logic reusable while maintaining safe data boundaries.

---

# Testing Strategy

## Public Tests

- Guest can view public home
- Guest can view published public pages
- Guest cannot access Portal
- Guest cannot access Admin
- No Sign In control is shown

## Portal Tests

- Resolved user can access Portal
- Portal permissions control modules
- User sees only permitted records
- Portal resources exclude private fields
- Help targets correct audience
- Alerts belong to effective user

## Admin Tests

- Owner/admin can access Admin
- Unauthorized user receives 403
- Admin Portal search hides unauthorized results
- Quick actions enforce permissions
- Site Settings require authorization

## Impersonation Tests

- Portal reflects impersonated identity
- Navigation reflects effective permissions
- Alerts reflect impersonated user
- Help reflects impersonated user
- Admin privileges do not leak
- Stopping impersonation restores original user

## Site Settings Tests

- Defaults load when settings are absent
- Authorized user can update settings
- Unauthorized user cannot update settings
- Logo uploads validate correctly
- Invalid colors are rejected
- Settings changes appear in Public/Portal layout
- Cache invalidation works

## Regression Tests

- Existing Admin modules continue working
- Existing exports continue working
- Existing ticket workflows continue working
- Existing Page Help export remains functional
- Automatic identity detection remains functional
- Full test suite passes after every migration phase

---

# Recommended Delivery Packages

## Package 1 — Support Portal

- Portal ticket routes
- Portal ticket pages
- Portal-safe ticket resources
- Alerts integration
- Tests
- No Admin disruption

## Package 2 — Portal Dashboard and Requests

- Personalized dashboard
- Request submission and tracking
- Help integration
- Alerts
- Tests

## Package 3 — Positions and Directory

- Portal-safe positions
- Portal-safe directory
- Search and filters
- Permission controls
- Tests

## Package 4 — Public Content Management

- Program pages
- Resources
- FAQs
- Contacts
- Navigation controls
- Exportable seed strategy
- Tests

## Package 5 — Admin Portal Search

- Central Admin Portal
- Search index/configuration
- Permission-aware results
- Grouped modules
- Quick actions
- Tests

## Package 6 — Site Settings

- Branding
- Logos
- Colors
- Text
- Program details
- Preview
- Cache handling
- Tests

## Package 7 — Final Cleanup

- Navigation cleanup
- Legacy redirects
- Accessibility review
- Permission audit
- Help coverage
- Final regression testing

---

# Immediate Next Step

Begin with the Support Tickets migration.

Why:

- It already has a natural user/admin split.
- The models and administrative functionality already exist.
- It validates the new Portal architecture with limited risk.
- It exercises Help, Alerts, permissions, identity, navigation, and impersonation.
- It provides a repeatable pattern for Requests, Positions, and Directory.

Before coding the Support package, review the latest relevant ticket files and confirm:

- Current routes
- Controllers
- Models
- Policies/permissions
- Vue pages
- Alert behavior
- Attachment behavior
- Watcher behavior
- Current tests

Then create a non-destructive package that adds Portal functionality while preserving the existing Admin ticket workspace.
