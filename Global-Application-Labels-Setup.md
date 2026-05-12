This guide explains how to create a centralized label system for your Laravel + Vue + Inertia application.

The goal is to avoid hardcoding labels like:

- AIN Number
- Employee ID
- Position Number
- Organization

inside Vue pages.

Instead, labels will be managed in one centralized configuration file.

---

# Overview

Instead of this:

```vue
<Label>AIN Number</Label>
```

You will use:

```vue
<Label>{{ label('person_code') }}</Label>
```

The actual label text will come from:

```text
config/app_labels.php
```

This allows all labels across the application to be changed in one place.

---

# Step 1 - Create the Labels Config File

Create this file:

```text
config/app_labels.php
```

Add the following:

```php
<?php

return [

    /*
    |--------------------------------------------------------------------------
    | People Labels
    |--------------------------------------------------------------------------
    */

    'person_code' => 'AIN Number',
    'first_name' => 'First Name',
    'last_name' => 'Last Name',
    'email' => 'Email',

    /*
    |--------------------------------------------------------------------------
    | Position Labels
    |--------------------------------------------------------------------------
    */

    'position_code' => 'Position Number',
    'job_title' => 'Job Title',
    'organization_name' => 'Organization',

];
```

This file becomes the global dictionary for all application labels.

---

# Step 2 - Share Labels with Inertia

Open:

```text
app/Http/Middleware/HandleInertiaRequests.php
```

Locate the `share()` method.

Example:

```php
public function share(Request $request): array
{
    return [
        ...parent::share($request),
    ];
}
```

Add:

```php
'appLabels' => config('app_labels'),
```

Final version:

```php
public function share(Request $request): array
{
    return [
        ...parent::share($request),

        'appLabels' => config('app_labels'),
    ];
}
```

This makes the labels available globally in every Vue page.

---

# Step 3 - Create the Vue Label Helper

Create this file:

```text
resources/js/composables/useAppLabels.js
```

Add:

```js
import { usePage } from '@inertiajs/vue3'

export function useAppLabels() {

    const page = usePage()

    function label(key) {

        const configured =
            page.props.appLabels?.[key]

        if (configured) {
            return configured
        }

        // Automatic fallback formatting
        return key
            .replace(/_/g, ' ')
            .replace(/\b\w/g, char => char.toUpperCase())
    }

    return {
        label,
    }
}
```

---

# Step 4 - Use Labels in Vue Pages

Inside your Vue page:

```vue
<script setup>
import { useAppLabels } from '@/composables/useAppLabels'

const { label } = useAppLabels()
</script>
```

---

# Step 5 - Replace Hardcoded Labels

OLD:

```vue
<Label for="person_code">
    AIN Number
</Label>
```

NEW:

```vue
<Label for="person_code">
    {{ label('person_code') }}
</Label>
```

---

# Step 6 - Use Labels in Table Columns

OLD:

```js
{
    key: 'person_code',
    label: 'AIN Number',
}
```

NEW:

```js
{
    key: 'person_code',
    label: label('person_code'),
}
```

---

# Step 7 - Add New Labels

Whenever a new field is added to the application:

1. Add the label to:

```text
config/app_labels.php
```

Example:

```php
'customer_name' => 'Customer Name',
```

2. Use it in Vue:

```vue
{{ label('customer_name') }}
```

---

# Step 8 - Config Cache

After modifying:

```text
config/app_labels.php
```

run:

```bash
php artisan optimize:clear
```

In production:

```bash
php artisan config:cache
```

This ensures Laravel reloads the updated configuration.

---

# Benefits of This Approach

## Centralized

All labels are controlled in one file.

---

## Consistent

The same field always uses the same label everywhere.

---

## Easy to Rename

Changing:

```php
'person_code' => 'AIN Number',
```

to:

```php
'person_code' => 'Employee ID',
```

updates the entire application automatically.

---

## Cleaner Vue Files

Vue pages no longer contain hardcoded customer-specific terminology.

---

## Easier Future Expansion

This system can later support:

- localization
- multi-tenant branding
- customer-specific terminology
- dynamic translations

without rewriting Vue pages.

---

# Recommended Naming Convention

Use database field names as label keys whenever possible.

Example:

```php
'person_code'
'first_name'
'position_code'
```

This keeps labels predictable and standardized across the application.

---

# Example Final Usage

```vue
<Label for="person_code">
    {{ label('person_code') }}
    <span class="text-red-500">*</span>
</Label>
```

Result:

```text
AIN Number *
```

controlled entirely from:

```text
config/app_labels.php
```

```php
return [

    'person_code' => 'AIN Number',

]
```
