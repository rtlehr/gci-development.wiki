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
