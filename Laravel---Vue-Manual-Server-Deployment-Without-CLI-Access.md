# 03 — Laravel + Vue Manual Server Deployment Without CLI Access

This guide explains how to deploy a Laravel + Vue app to a web server where you cannot run:

- npm
- composer
- php artisan
- SSH commands

The goal is to build everything locally, then upload the prepared files.

---

## 1. Important Concept

Because the server cannot run commands, you must prepare the app locally.

Locally, you will run:

```powershell
composer install --no-dev --optimize-autoloader
npm run build
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

Then upload the completed project.

---

## 2. Confirm Server Requirements

Before deploying, confirm the server has:

- PHP 8.4 or newer
- MySQL or MariaDB
- ability to point the domain to Laravel's `public` folder
- phpMyAdmin or another database import tool
- writable storage folders

If the server PHP version is lower than your app requires, the app will fail.

---

## 3. Prepare Local .env for Production

Your production `.env` should use the real deployed URL.

Example:

```env
APP_NAME="Your App Name"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com

DB_CONNECTION=mysql
DB_HOST=server_database_host
DB_PORT=3306
DB_DATABASE=server_database_name
DB_USERNAME=server_database_user
DB_PASSWORD=server_database_password
```

Important:

```env
APP_URL
```

will change depending on the deployment location.

Examples:

```env
APP_URL=https://example.com
APP_URL=https://app.example.com
APP_URL=https://clientdomain.com
APP_URL=http://intranet-server.local
```

Do not hardcode `irad-test.local` for real deployment.

---

## 4. Build the App Locally

From your local project root:

```powershell
cd C:\xampp\htdocs\your-project-name
composer install --no-dev --optimize-autoloader
npm install
npm run build
```

This prepares:

```txt
vendor
public/build
```

These are required on the server.

---

## 5. Clear Laravel Cache Before Upload

Run:

```powershell
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

Do not run this unless your `.env` is already correct for the target production environment:

```powershell
php artisan config:cache
```

For manual shared-host deployments, it is usually safer to skip `config:cache`.

---

## 6. Export the Database

Open local phpMyAdmin:

```txt
http://localhost/phpmyadmin
```

Select your database.

Click:

```txt
Export
```

Use:

```txt
Quick
SQL
```

Download the `.sql` file.

---

## 7. Create the Server Database

In the hosting control panel:

1. Create a database.
2. Create or assign a database user.
3. Give the user permissions to the database.
4. Record:

```txt
Database host
Database name
Database username
Database password
Database port
```

---

## 8. Import the Database

Open server phpMyAdmin.

Select the production database.

Click:

```txt
Import
```

Upload your exported `.sql` file.

Click:

```txt
Go
```

---

## 9. Files to Upload

Upload these:

```txt
app
bootstrap
config
database
public
resources
routes
storage
vendor
.env
artisan
composer.json
composer.lock
package.json
package-lock.json
```

Most important:

```txt
vendor
public/build
.env
```

Do not upload:

```txt
node_modules
.git
tests
```

---

## 10. Best Server Folder Structure

Best option:

```txt
/home/username/your-laravel-app
/home/username/your-laravel-app/public
```

The domain document root should point to:

```txt
/home/username/your-laravel-app/public
```

This is the cleanest Laravel setup.

---

## 11. If the Host Only Gives You public_html

Some hosts only expose:

```txt
public_html
```

Preferred structure:

```txt
/home/username/laravel-app
/home/username/public_html
```

Put Laravel core files here:

```txt
/home/username/laravel-app
```

Put the contents of Laravel's `public` folder here:

```txt
/home/username/public_html
```

Then edit:

```txt
public_html/index.php
```

Original Laravel paths often look like:

```php
require __DIR__.'/../vendor/autoload.php';

$app = require_once __DIR__.'/../bootstrap/app.php';
```

Change them to point to your Laravel root:

```php
require __DIR__.'/../laravel-app/vendor/autoload.php';

$app = require_once __DIR__.'/../laravel-app/bootstrap/app.php';
```

The exact path depends on your host.

---

## 12. Set Server .env

On the server, confirm:

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com

DB_CONNECTION=mysql
DB_HOST=server_database_host
DB_PORT=3306
DB_DATABASE=server_database_name
DB_USERNAME=server_database_user
DB_PASSWORD=server_database_password
```

Also confirm:

```env
APP_KEY=base64:...
```

Do not leave `APP_KEY` blank.

---

## 13. Folder Permissions

These folders must be writable:

```txt
storage
bootstrap/cache
```

Common permissions:

```txt
775
```

Some shared hosts may require:

```txt
755
```

Only use `777` temporarily if absolutely required by the host.

---

## 14. Test the Site

Visit:

```txt
https://yourdomain.com
```

Test:

- homepage/dashboard
- login
- navigation
- database pages
- create/edit forms
- uploads
- built CSS/JS
- permissions
- admin pages

---

## 15. If You Get a 500 Error

Temporarily set:

```env
APP_DEBUG=true
```

Reload the site.

Check:

```txt
storage/logs/laravel.log
```

After fixing the issue, set:

```env
APP_DEBUG=false
```

---

## 16. Common Deployment Problems

### Missing vendor folder

Error may mention autoload.

Fix: upload:

```txt
vendor
```

### Missing built assets

Vue/CSS/JS not loading.

Fix: run locally:

```powershell
npm run build
```

Upload:

```txt
public/build
```

### Wrong database settings

Fix `.env`:

```env
DB_HOST
DB_DATABASE
DB_USERNAME
DB_PASSWORD
```

### Domain points to wrong folder

Fix document root so it points to:

```txt
public
```

### APP_URL is wrong

Update:

```env
APP_URL=https://actual-domain.com
```

### Server PHP too old

Confirm server uses PHP 8.4 or newer.

---

## 17. Future Update Workflow

For future updates:

```powershell
composer install --no-dev --optimize-autoloader
npm run build

php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

Upload changed files, usually:

```txt
app
config
database
public/build
resources
routes
vendor
```

If database structure changed, update the database using phpMyAdmin.

---

## 18. Deployment Checklist

Before upload:

- [ ] Local app works
- [ ] Production `.env` prepared
- [ ] `composer install --no-dev --optimize-autoloader` completed
- [ ] `npm run build` completed
- [ ] `public/build` exists
- [ ] `vendor` exists
- [ ] database exported
- [ ] production database created
- [ ] database imported
- [ ] server `.env` updated
- [ ] domain points to `public`
- [ ] `storage` writable
- [ ] `bootstrap/cache` writable
- [ ] site tested
- [ ] `APP_DEBUG=false` after testing

---

## 19. Main Rule

The local test URL can change.

Examples:

```txt
http://irad-test.local
http://client-app.local
http://myapp.local
```

The production URL can also change.

Examples:

```txt
https://example.com
https://app.example.com
https://clientdomain.com
```

Always update:

```env
APP_URL
```

to match the environment.
# 03 — Laravel + Vue Manual Server Deployment Without CLI Access

This guide explains how to deploy a Laravel + Vue app to a web server where you cannot run:

- npm
- composer
- php artisan
- SSH commands

The goal is to build everything locally, then upload the prepared files.

---

## 1. Important Concept

Because the server cannot run commands, you must prepare the app locally.

Locally, you will run:

```powershell
composer install --no-dev --optimize-autoloader
npm run build
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

Then upload the completed project.

---

## 2. Confirm Server Requirements

Before deploying, confirm the server has:

- PHP 8.4 or newer
- MySQL or MariaDB
- ability to point the domain to Laravel's `public` folder
- phpMyAdmin or another database import tool
- writable storage folders

If the server PHP version is lower than your app requires, the app will fail.

---

## 3. Prepare Local .env for Production

Your production `.env` should use the real deployed URL.

Example:

```env
APP_NAME="Your App Name"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com

DB_CONNECTION=mysql
DB_HOST=server_database_host
DB_PORT=3306
DB_DATABASE=server_database_name
DB_USERNAME=server_database_user
DB_PASSWORD=server_database_password
```

Important:

```env
APP_URL
```

will change depending on the deployment location.

Examples:

```env
APP_URL=https://example.com
APP_URL=https://app.example.com
APP_URL=https://clientdomain.com
APP_URL=http://intranet-server.local
```

Do not hardcode `irad-test.local` for real deployment.

---

## 4. Build the App Locally

From your local project root:

```powershell
cd C:\xampp\htdocs\your-project-name
composer install --no-dev --optimize-autoloader
npm install
npm run build
```

This prepares:

```txt
vendor
public/build
```

These are required on the server.

---

## 5. Clear Laravel Cache Before Upload

Run:

```powershell
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

Do not run this unless your `.env` is already correct for the target production environment:

```powershell
php artisan config:cache
```

For manual shared-host deployments, it is usually safer to skip `config:cache`.

---

## 6. Export the Database

Open local phpMyAdmin:

```txt
http://localhost/phpmyadmin
```

Select your database.

Click:

```txt
Export
```

Use:

```txt
Quick
SQL
```

Download the `.sql` file.

---

## 7. Create the Server Database

In the hosting control panel:

1. Create a database.
2. Create or assign a database user.
3. Give the user permissions to the database.
4. Record:

```txt
Database host
Database name
Database username
Database password
Database port
```

---

## 8. Import the Database

Open server phpMyAdmin.

Select the production database.

Click:

```txt
Import
```

Upload your exported `.sql` file.

Click:

```txt
Go
```

---

## 9. Files to Upload

Upload these:

```txt
app
bootstrap
config
database
public
resources
routes
storage
vendor
.env
artisan
composer.json
composer.lock
package.json
package-lock.json
```

Most important:

```txt
vendor
public/build
.env
```

Do not upload:

```txt
node_modules
.git
tests
```

---

## 10. Best Server Folder Structure

Best option:

```txt
/home/username/your-laravel-app
/home/username/your-laravel-app/public
```

The domain document root should point to:

```txt
/home/username/your-laravel-app/public
```

This is the cleanest Laravel setup.

---

## 11. If the Host Only Gives You public_html

Some hosts only expose:

```txt
public_html
```

Preferred structure:

```txt
/home/username/laravel-app
/home/username/public_html
```

Put Laravel core files here:

```txt
/home/username/laravel-app
```

Put the contents of Laravel's `public` folder here:

```txt
/home/username/public_html
```

Then edit:

```txt
public_html/index.php
```

Original Laravel paths often look like:

```php
require __DIR__.'/../vendor/autoload.php';

$app = require_once __DIR__.'/../bootstrap/app.php';
```

Change them to point to your Laravel root:

```php
require __DIR__.'/../laravel-app/vendor/autoload.php';

$app = require_once __DIR__.'/../laravel-app/bootstrap/app.php';
```

The exact path depends on your host.

---

## 12. Set Server .env

On the server, confirm:

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com

DB_CONNECTION=mysql
DB_HOST=server_database_host
DB_PORT=3306
DB_DATABASE=server_database_name
DB_USERNAME=server_database_user
DB_PASSWORD=server_database_password
```

Also confirm:

```env
APP_KEY=base64:...
```

Do not leave `APP_KEY` blank.

---

## 13. Folder Permissions

These folders must be writable:

```txt
storage
bootstrap/cache
```

Common permissions:

```txt
775
```

Some shared hosts may require:

```txt
755
```

Only use `777` temporarily if absolutely required by the host.

---

## 14. Test the Site

Visit:

```txt
https://yourdomain.com
```

Test:

- homepage/dashboard
- login
- navigation
- database pages
- create/edit forms
- uploads
- built CSS/JS
- permissions
- admin pages

---

## 15. If You Get a 500 Error

Temporarily set:

```env
APP_DEBUG=true
```

Reload the site.

Check:

```txt
storage/logs/laravel.log
```

After fixing the issue, set:

```env
APP_DEBUG=false
```

---

## 16. Common Deployment Problems

### Missing vendor folder

Error may mention autoload.

Fix: upload:

```txt
vendor
```

### Missing built assets

Vue/CSS/JS not loading.

Fix: run locally:

```powershell
npm run build
```

Upload:

```txt
public/build
```

### Wrong database settings

Fix `.env`:

```env
DB_HOST
DB_DATABASE
DB_USERNAME
DB_PASSWORD
```

### Domain points to wrong folder

Fix document root so it points to:

```txt
public
```

### APP_URL is wrong

Update:

```env
APP_URL=https://actual-domain.com
```

### Server PHP too old

Confirm server uses PHP 8.4 or newer.

---

## 17. Future Update Workflow

For future updates:

```powershell
composer install --no-dev --optimize-autoloader
npm run build

php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

Upload changed files, usually:

```txt
app
config
database
public/build
resources
routes
vendor
```

If database structure changed, update the database using phpMyAdmin.

---

## 18. Deployment Checklist

Before upload:

- [ ] Local app works
- [ ] Production `.env` prepared
- [ ] `composer install --no-dev --optimize-autoloader` completed
- [ ] `npm run build` completed
- [ ] `public/build` exists
- [ ] `vendor` exists
- [ ] database exported
- [ ] production database created
- [ ] database imported
- [ ] server `.env` updated
- [ ] domain points to `public`
- [ ] `storage` writable
- [ ] `bootstrap/cache` writable
- [ ] site tested
- [ ] `APP_DEBUG=false` after testing

---

## 19. Main Rule

The local test URL can change.

Examples:

```txt
http://irad-test.local
http://client-app.local
http://myapp.local
```

The production URL can also change.

Examples:

```txt
https://example.com
https://app.example.com
https://clientdomain.com
```

Always update:

```env
APP_URL
```

to match the environment.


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
