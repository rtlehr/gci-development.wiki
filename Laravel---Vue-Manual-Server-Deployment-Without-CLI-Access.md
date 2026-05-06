# 03 — Laravel + Vue Manual Server Deployment Without CLI Access

## IMPORTANT — Vite Development Mode vs Production Build

When running `npm run dev`, Laravel creates this file:

```txt
public/hot
```

This tells Laravel to load assets from the Vite development server.

This is ONLY for local development.

If `public/hot` exists on your build-testing environment or production server, you may see CORS/Vite errors.

### IMPORTANT RULE

Before testing a production build or uploading to a server:

Delete:

```txt
public/hot
```

Keep:

```txt
public/build
```

Never upload:

```txt
public/hot
```

Always upload:

```txt
public/build
```

---

## Build Workflow

```powershell
composer install --no-dev --optimize-autoloader
npm install
npm run build

php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

Then confirm:

- `public/build` exists
- `public/hot` does NOT exist

---

## Deployment Checklist

- [ ] Local app works
- [ ] `npm run build` completed
- [ ] `public/build` exists
- [ ] `public/hot` deleted
- [ ] `vendor` exists
- [ ] production `.env` updated
- [ ] database ready
- [ ] site tested locally

# 03 — Laravel + Vue Manual Server Deployment Without CLI Access

## IMPORTANT — Vite Development Mode vs Production Build

When running `npm run dev`, Laravel creates this file:

```txt
public/hot
```

This tells Laravel to load assets from the Vite development server.

This is ONLY for local development.

If `public/hot` exists on your build-testing environment or production server, you may see CORS/Vite errors.

### IMPORTANT RULE

Before testing a production build or uploading to a server:

Delete:

```txt
public/hot
```

Keep:

```txt
public/build
```

Never upload:

```txt
public/hot
```

Always upload:

```txt
public/build
```

---

## Build Workflow

```powershell
composer install --no-dev --optimize-autoloader
npm install
npm run build

php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

Then confirm:

- `public/build` exists
- `public/hot` does NOT exist

---

## Deployment Checklist

- [ ] Local app works
- [ ] `npm run build` completed
- [ ] `public/build` exists
- [ ] `public/hot` deleted
- [ ] `vendor` exists
- [ ] production `.env` updated
- [ ] database ready
- [ ] site tested locally
