# 🔐 Permissions & Roles Guide (Laravel + Vue + Inertia)

This document explains how permissions and roles work in this application, and how to use them when building new features.

---

# 🧠 Overview

This app uses a **role + permission system**:

- **Roles** = broad access (admin, editor, viewer)
- **Permissions** = specific actions (view_admin, edit_reports, etc.)

A user gets permissions from:

1. Their role
2. Any additional permissions assigned directly

---

# 🧱 System Architecture

## Backend (Laravel)

| File | Purpose |
|------|--------|
| `config/roles.php` | Defines roles and their permissions |
| `config/devuser.php` | Development user setup |
| `app/Support/CurrentUser.php` | Core permission logic |
| `CheckPermission.php` | Route protection middleware |
| `CheckRole.php` | Role middleware |

---

## Frontend (Vue + Inertia)

| File | Purpose |
|------|--------|
| `useAuth.ts` | Access user data and permissions |
| `PermissionBlock.vue` | Show/hide UI based on permissions |

---

# 👤 How Users Work

A user looks like this:

```
[
    'username' => 'ross.dev',
    'role' => 'editor',
    'permissions' => [
        'view_admin'
    ]
]
```

Final permissions are:

```
role permissions + user permissions
```

---

# 🛠️ When Building New Features

Follow these steps every time you add a feature.

---

# ✅ Step 1: Create a Permission

Example:

```
'edit_orders'
```

Add it to `config/roles.php`

---

# ✅ Step 2: Protect the Backend (REQUIRED)

```
CurrentUser::requirePermission($request, 'edit_orders');
```

---

# ✅ Step 3: Protect the Route (Recommended)

```
->middleware('permission:edit_orders')
```

---

# ✅ Step 4: Protect the UI (Vue)

```
<PermissionBlock permission="edit_orders">
    <button>Edit Order</button>
</PermissionBlock>
```

---

# 🎯 Golden Rule

If it changes data → MUST be protected in PHP

---

# 🧰 Helper Methods

```
CurrentUser::requirePermission($request, 'edit_orders');
CurrentUser::requireRole($request, 'admin');
CurrentUser::requireAnyPermission($request, ['edit_orders', 'manage_orders']);
CurrentUser::requireAllPermissions($request, ['edit_orders', 'delete_orders']);
```

---

# 🧩 Vue Usage

```
const { username, role, permissions, can, hasRole } = useAuth()
```

---

# 🧠 Best Practices

- Use permissions for access control
- Use roles for identity
- Always protect backend
- Keep permissions simple

---

# 🚫 What NOT to do

- Do NOT rely on Vue for security
- Do NOT skip backend checks

---

# 🧪 Testing

Edit `config/devuser.php` and reload app.

---

# 🚀 Example Workflow

Add "Delete User":

1. Create permission: delete_users
2. Add to role
3. Protect controller
4. Protect UI

---

# 🎯 Summary

1. Create permission
2. Add to role
3. Protect backend
4. Protect UI

---

This system is simple, flexible, and production-ready.

# Real-World Protection Examples

This file gives practical examples of what should be protected in the application and how to protect it using the authorization system we created.

---

# The Main Rule

If a feature does any of the following, it should be protected in PHP:

- shows a protected page
- reads sensitive data
- creates data
- updates data
- deletes data
- exports data
- runs admin tools
- performs bulk actions
- changes application settings

The frontend can hide buttons and links, but the backend must still check permissions.

---

# 1. Protecting Routes

Routes should be protected when the entire page or endpoint should only be available to certain users.

## Example: Admin page

```php
Route::get('/admin', function () {
    return Inertia::render('Admin/Index');
})->middleware('permission:view_admin');
```

Use this when the whole page is restricted.

## Example: Reports page

```php
Route::get('/reports', function () {
    return Inertia::render('Reports/Index');
})->middleware('permission:reports.view');
```

## Example: Role-only route

```php
Route::get('/system-tools', function () {
    return Inertia::render('SystemTools/Index');
})->middleware('role:admin');
```

Use role checks only when the identity of the user type matters. In most cases, permission checks are better.

---

# 2. Protecting Controller Methods

Any controller method that changes data should always check permissions.

## Example: Update a record

```php
<?php

namespace App\Http\Controllers;

use App\Support\CurrentUser;
use Illuminate\Http\Request;

class OrderController extends Controller
{
    public function update(Request $request, int $id)
    {
        CurrentUser::requirePermission($request, 'orders.edit');

        // validation
        $validated = $request->validate([
            'status' => ['required', 'string'],
            'notes' => ['nullable', 'string'],
        ]);

        // update logic here

        return back()->with('success', 'Order updated.');
    }
}
```

## Example: Delete a record

```php
public function destroy(Request $request, int $id)
{
    CurrentUser::requirePermission($request, 'orders.delete');

    // delete logic here

    return back()->with('success', 'Order deleted.');
}
```

## Example: Create a record

```php
public function store(Request $request)
{
    CurrentUser::requirePermission($request, 'orders.create');

    $validated = $request->validate([
        'customer_name' => ['required', 'string'],
        'total' => ['required', 'numeric'],
    ]);

    // create logic here

    return back()->with('success', 'Order created.');
}
```

---

# 3. Protecting Database Changes

Anything that writes to the database should be protected.

This includes:

- create
- update
- delete
- restore
- duplicate
- archive
- bulk update
- status change

## Example: Archive a record

```php
public function archive(Request $request, int $id)
{
    CurrentUser::requirePermission($request, 'orders.archive');

    // archive logic here

    return back()->with('success', 'Order archived.');
}
```

## Example: Change a status

```php
public function changeStatus(Request $request, int $id)
{
    CurrentUser::requirePermission($request, 'orders.status.change');

    $validated = $request->validate([
        'status' => ['required', 'string'],
    ]);

    // status update logic here

    return back()->with('success', 'Status changed.');
}
```

## Example: Bulk update

```php
public function bulkClose(Request $request)
{
    CurrentUser::requirePermission($request, 'orders.bulk_close');

    $validated = $request->validate([
        'ids' => ['required', 'array'],
        'ids.*' => ['integer'],
    ]);

    // bulk update logic here

    return back()->with('success', 'Orders closed.');
}
```

---

# 4. Protecting Read Access to Sensitive Data

Not all reads are harmless. Some pages or endpoints expose sensitive information and should also be protected.

Examples:

- payroll data
- employee records
- admin notes
- internal reports
- audit logs
- user email lists
- customer private details

## Example: Sensitive page

```php
Route::get('/audit-log', function () {
    return Inertia::render('AuditLog/Index');
})->middleware('permission:audit.view');
```

## Example: Controller method returning protected data

```php
public function index(Request $request)
{
    CurrentUser::requirePermission($request, 'employees.view_private');

    // query data here

    return inertia('Employees/Index', [
        'employees' => $employees,
    ]);
}
```

---

# 5. Protecting Exports

Exports are often forgotten. If a user can export data, they can often take a full copy of sensitive information.

Examples:

- CSV export
- Excel export
- PDF report export
- printing large reports
- emailing reports

## Example: CSV export

```php
public function export(Request $request)
{
    CurrentUser::requirePermission($request, 'orders.export');

    // export logic here

    return response()->streamDownload(function () {
        // write CSV
    }, 'orders.csv');
}
```

## Example: Payroll export

```php
public function exportPayroll(Request $request)
{
    CurrentUser::requirePermission($request, 'payroll.export');

    // export logic here
}
```

---

# 6. Protecting Admin Tools and Settings

Administrative tools should always be protected.

Examples:

- user management
- role management
- permission management
- system settings
- application configuration
- maintenance tools

## Example: Settings page

```php
Route::get('/settings/system', function () {
    return Inertia::render('Settings/System');
})->middleware('permission:settings.system.manage');
```

## Example: Save settings

```php
public function updateSystemSettings(Request $request)
{
    CurrentUser::requirePermission($request, 'settings.system.manage');

    $validated = $request->validate([
        'site_name' => ['required', 'string'],
        'support_email' => ['required', 'email'],
    ]);

    // save settings here

    return back()->with('success', 'Settings updated.');
}
```

---

# 7. Protecting Buttons, Links, and UI Elements

The frontend should hide items the user should not see, but that is only for user experience.

Use `PermissionBlock` for:

- buttons
- forms
- edit sections
- admin panels
- navigation items

## Example: Hide delete button

```vue
<PermissionBlock permission="orders.delete">
    <button class="btn btn-danger">Delete Order</button>
</PermissionBlock>
```

## Example: Hide admin link

```vue
<PermissionBlock permission="view_admin">
    <a href="/admin">Admin</a>
</PermissionBlock>
```

## Example: Hide report export button

```vue
<PermissionBlock permission="orders.export" fallback="You do not have export access.">
    <button>Export Orders</button>
</PermissionBlock>
```

Important: even if the button is hidden, the backend route and controller must still be protected.

---

# 8. Protecting Navigation Menus

Menus are easy to forget. If a link points to a protected page, hide it in the UI.

## Example: Sidebar menu item

```vue
<PermissionBlock permission="reports.view">
    <NavLink href="/reports">Reports</NavLink>
</PermissionBlock>
```

## Example: Admin section in menu

```vue
<PermissionBlock permission="view_admin">
    <NavLink href="/admin">Admin</NavLink>
</PermissionBlock>
```

This keeps the interface cleaner and avoids teasing pages the user cannot access.

---

# 9. Protecting API Endpoints

If the app later adds API routes, they need the same protection as web routes.

## Example: API route

```php
Route::post('/api/orders/{id}/close', [OrderController::class, 'close'])
    ->middleware('permission:orders.close');
```

## Example: API controller method

```php
public function close(Request $request, int $id)
{
    CurrentUser::requirePermission($request, 'orders.close');

    // close logic here

    return response()->json([
        'success' => true,
    ]);
}
```

---

# 10. Protecting Bulk Actions

Bulk actions are powerful and easy to overlook.

Examples:

- delete selected users
- close selected orders
- assign users to roles
- mass export

## Example: Bulk delete users

```php
public function bulkDelete(Request $request)
{
    CurrentUser::requirePermission($request, 'users.bulk_delete');

    $validated = $request->validate([
        'ids' => ['required', 'array'],
        'ids.*' => ['integer'],
    ]);

    // bulk delete logic here

    return back()->with('success', 'Users deleted.');
}
```

---

# 11. Protecting Background or Utility Actions

If the user triggers an action that is not a normal CRUD action, it may still need protection.

Examples:

- resend email
- regenerate report
- sync data
- run import
- trigger workflow
- approve request
- reject request

## Example: Approve request

```php
public function approve(Request $request, int $id)
{
    CurrentUser::requirePermission($request, 'requests.approve');

    // approval logic here

    return back()->with('success', 'Request approved.');
}
```

## Example: Run data sync

```php
public function sync(Request $request)
{
    CurrentUser::requirePermission($request, 'data.sync');

    // sync logic here

    return back()->with('success', 'Data sync completed.');
}
```

---

# 12. Using requireAnyPermission and requireAllPermissions

These helpers are useful when a feature can be accessed in more than one way.

## Example: Any permission

If either managers or admins can export:

```php
CurrentUser::requireAnyPermission($request, [
    'orders.export',
    'orders.manage',
]);
```

## Example: All permissions

If a dangerous tool should only be used by someone with multiple capabilities:

```php
CurrentUser::requireAllPermissions($request, [
    'users.delete',
    'audit.view',
]);
```

Use this carefully. Most of the time, a single permission is easier to manage.

---

# 13. A Good Development Checklist

When building a new feature, walk through this list:

## New page
- Should the route be protected?
- Should the menu link be hidden?
- Should the page contents be partially protected?

## New form
- Can everyone open it?
- Can everyone submit it?
- Does saving change data in the database?

## New button or action
- Does it delete something?
- Does it update something?
- Does it export something?
- Does it trigger a process?

## New report
- Can it show sensitive data?
- Can it be exported?
- Can it be emailed?

If the answer is yes to any of these, add backend protection.

---

# 14. Example Full Protection Pattern

Here is a full example for an Orders page.

## Route

```php
Route::get('/orders', function () {
    return Inertia::render('Orders/Index');
})->middleware('permission:orders.view');
```

## Controller update action

```php
public function update(Request $request, int $id)
{
    CurrentUser::requirePermission($request, 'orders.edit');

    $validated = $request->validate([
        'status' => ['required', 'string'],
    ]);

    // update logic here

    return back()->with('success', 'Order updated.');
}
```

## Export action

```php
public function export(Request $request)
{
    CurrentUser::requirePermission($request, 'orders.export');

    // export logic here
}
```

## Vue button

```vue
<PermissionBlock permission="orders.edit">
    <button>Edit Order</button>
</PermissionBlock>
```

## Vue export button

```vue
<PermissionBlock permission="orders.export">
    <button>Export Orders</button>
</PermissionBlock>
```

This is the pattern to follow in most of the app.

---

# 15. Common Things Developers Forget to Protect

These are often missed:

- exports
- bulk actions
- status changes
- approval actions
- archive actions
- restore actions
- settings save actions
- admin utilities
- hidden API endpoints
- audit logs
- sensitive reports

If you are unsure, protect it.

---

# 16. Final Recommendation

Keep the authorization system simple:

- use permissions for access control
- use roles for identity and grouping
- protect routes when a whole page is restricted
- protect controller actions when data changes or sensitive data is exposed
- use `PermissionBlock` for UI cleanup, not real security

The safest mindset is:

> hide in Vue, enforce in PHP

That rule will keep the application secure and consistent.

