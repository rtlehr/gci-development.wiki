This checklist defines the standard process for building or updating modules in the IRAD Laravel + Vue + Inertia application.

Use this as the official module build pattern so each module stays consistent, maintainable, and production-ready.

---

## 1. Module Planning

Before writing code, define the purpose of the module.

- Module name
- Primary users
- Required permissions
- Main database table
- Related tables
- Required list columns
- Required filters
- Required actions
- CSV export needs
- Activity logging needs
- Any special business rules

Example module names:

- People
- Positions
- Candidates
- Organizations
- Companies
- Tickets
- Workflow Steps

---

## 2. Database and Migration

Create or update the migration.

Confirm:

- Primary key exists
- Required fields are defined
- Nullable fields are intentional
- Foreign keys are defined where appropriate
- Indexes are added for searchable or filtered fields
- Soft deletes are added if needed
- Timestamps are included
- Default values are documented

Recommended checks:

```bash
php artisan migrate
php artisan migrate:status
```

For development reset only:

```bash
php artisan migrate:fresh --seed
```

---

## 3. Model

Create or update the Eloquent model.

Confirm:

- `$fillable` is complete
- Relationships are defined
- Casts are added for booleans, dates, arrays, and JSON fields
- Accessors are added only when useful
- Scopes are added for common query logic
- Any protected/system records are handled safely

Common relationships:

```php
belongsTo()
hasMany()
belongsToMany()
morphMany()
```

---

## 4. List Definition

Create or update the module list definition.

Location pattern:

```text
app/Support/ListDefinitions
```

Confirm every column includes the correct metadata:

- key
- label
- db_field
- default_visible
- default_order
- sortable
- searchable
- exportable

Example:

```php
[
    'key' => 'name',
    'label' => 'Name',
    'db_field' => 'name',
    'default_visible' => true,
    'default_order' => 10,
    'sortable' => true,
    'searchable' => true,
    'exportable' => true,
]
```

---

## 5. Permissions

Create or confirm permissions for the module.

Standard permission pattern:

```text
access_module
create_module
read_module
update_module
delete_module
```

Examples:

```text
access_people
create_people
read_people
update_people
delete_people
```

Confirm:

- Permissions are seeded
- Roles are assigned correctly
- Sidebar visibility uses permissions
- Routes are protected
- Buttons/actions are hidden when unauthorized

---

## 6. Routes

Create routes using the standard pattern.

Example:

```php
Route::get('/people', [PeopleController::class, 'index'])
    ->name('people.index')
    ->middleware('permission:access_people');

Route::post('/people/preferences', [PeopleController::class, 'savePreferences'])
    ->name('people.preferences.save')
    ->middleware('permission:access_people');

Route::delete('/people/preferences', [PeopleController::class, 'resetPreferences'])
    ->name('people.preferences.reset')
    ->middleware('permission:access_people');

Route::post('/people/export/csv', [PeopleController::class, 'exportCsv'])
    ->name('people.export.csv')
    ->middleware('permission:access_people');
```

Important:

- Export routes should use `POST`, not `GET`.
- Export routes should be above resource-style dynamic routes.
- Avoid duplicate route names.
- Clear route cache after production route changes.

```bash
php artisan route:clear
php artisan optimize:clear
```

---

## 7. Controller

Create or update the controller.

Standard controller methods:

```php
index()
create()
store()
show()
edit()
update()
destroy()
savePreferences()
resetPreferences()
exportCsv()
```

Confirm:

- `index()` handles filters, sorting, pagination, and list definition
- `store()` and `update()` validate input
- `destroy()` checks related records before deleting
- `savePreferences()` stores visible columns and column order
- `resetPreferences()` removes saved preferences
- `exportCsv()` uses POST request data
- Controller uses `$request->input()`, not `$request->query()`, for export values

---

## 8. CSV Export

Use the shared export pattern.

Backend:

```php
public function exportCsv(
    Request $request,
    ListExportService $listExportService
): StreamedResponse {
    return $listExportService->exportCsv(
        request: $request,
        definition: ModuleDefinition::get(),
        query: Module::query(),
        filenamePrefix: 'module-export'
    );
}
```

Frontend:

```js
function exportCsv() {
    downloadFile(
        '/module/export/csv',
        getExportPayload()
    )
}
```

Confirm:

- Export route is `POST`
- Vue uses `useFileDownload()`
- Export button disables while downloading
- Export uses `getExportPayload()`
- Browser Network tab shows `POST`
- URL does not become a long query string
- Filename comes from server response

---

## 9. Vue Index Page

Each module index page should follow the standard list page pattern.

Required pieces:

- Page title
- Column Settings button
- Export CSV button
- Create button if allowed
- Filters section
- Table
- Sortable headers
- Actions menu
- Pagination
- Delete confirmation dialog
- `getFilterPayload()`
- `getExportPayload()`
- `exportCsv()`

Required import:

```js
import { useFileDownload } from '@/composables/useFileDownload'
```

Required setup:

```js
const {
    downloadFile,
    isDownloading,
} = useFileDownload()
```

Export button:

```vue
<Button
    variant="outline"
    :disabled="isDownloading"
    @click="exportCsv"
>
    {{ isDownloading ? 'Exporting...' : 'Export CSV' }}
</Button>
```

---

## 10. Filter Payload Pattern

Each index page should include a local `getFilterPayload()` helper.

Example:

```js
function getFilterPayload() {
    return {
        search: filterForm.search,
        status: filterForm.status,
    }
}
```

Use it in:

- Apply filters
- Sorting
- Pagination
- Export payload

Example:

```js
router.get('/positions', {
    ...getFilterPayload(),
    sort: props.sort,
    direction: props.direction,
}, {
    preserveState: true,
    replace: true,
})
```

---

## 11. Export Payload Pattern

Each index page should include a local `getExportPayload()` helper.

```js
function getExportPayload() {
    return {
        ...getFilterPayload(),
        visible_columns: settingsForm.visibleColumns,
        column_order: settingsForm.columnOrder,
    }
}
```

This keeps exports consistent across all modules.

---

## 12. Create and Edit Pages

Confirm:

- Form fields match database fields
- Validation errors display clearly
- Required fields are marked
- Select lists are populated from controller props
- Cancel/back navigation works
- Form uses Inertia submit methods
- Create and edit pages use consistent layout
- Permissions protect access

---

## 13. Show Page

Confirm:

- Important details are clearly grouped
- Related records display if needed
- Edit button respects permissions
- Back button works
- Empty values display cleanly
- Activity history is shown if available

---

## 14. Delete Handling

Confirm:

- Delete button only appears when authorized
- Delete confirmation dialog is used
- Related-record checks happen server-side
- Protected/system records cannot be deleted
- Success/error messages are returned
- UI resets dialog state after delete

---

## 15. Activity Logging

Administrative actions should be logged where appropriate.

Recommended events:

- Created record
- Updated record
- Deleted record
- Exported CSV
- Reset preferences
- Status changed
- Assignment changed
- Workflow step changed

Log entry should include:

- Acting user
- Action
- Module
- Record ID
- Record label/name
- Before/after values when useful

---

## 16. Sidebar Navigation

Confirm:

- Sidebar link exists if the module should appear in navigation
- Sidebar visibility uses permissions
- Icon is appropriate
- URL matches route
- Label matches module name

Example:

```js
if (can(Permissions.PEOPLE_ACCESS)) {
    navItems.push({
        title: 'People',
        href: '/people',
        icon: Users,
    })
}
```

---

## 17. Flash Messages and Errors

Confirm:

- Success messages display
- Error messages display
- Validation errors display
- Download errors are handled by `useFileDownload()`
- Avoid browser `alert()` in page components when possible

---

## 18. Testing Checklist

For every module, test:

- Index page loads
- Search works
- Filters work
- Sorting works
- Pagination works
- Column visibility works
- Column order works
- Preferences save
- Preferences reset
- CSV export downloads
- CSV export uses POST
- CSV export respects filters
- CSV export respects visible columns
- CSV export respects column order
- Create works
- Edit works
- Show works
- Delete works
- Permissions hide/show actions correctly
- Unauthorized routes are blocked

---

## 19. Production Deployment Checklist

Before deploying module changes:

```bash
php artisan route:list
php artisan test
npm run build
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
```

Confirm on production:

- Route exists
- Export route is POST
- No long query string is used
- Permissions are seeded
- Static assets are rebuilt
- Browser console has no errors
- Laravel logs have no new errors

---

## 20. Standard Module Completion Criteria

A module is considered complete when:

- Database is migrated
- Model relationships are complete
- Permissions exist
- Routes are protected
- Controller supports CRUD
- Index page supports filtering, sorting, pagination, column settings, and export
- Create/edit/show pages work
- Delete handling is safe
- CSV export uses POST
- Activity logging is implemented where needed
- Sidebar navigation is correct
- Production build succeeds
- Module has been tested under at least two permission levels

---

## Notes

This checklist should evolve as the IRAD application matures.

When a new pattern becomes standard, update this document so every future module benefits from the improvement.
