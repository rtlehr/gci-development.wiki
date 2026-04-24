# 01 — Laravel + Vue Local Development Setup

This guide explains how to set up a Laravel + Vue development environment on Windows 11.

Use this for normal day-to-day development before preparing a production build.

---

## 1. Install Required Software

Install the following:

- PHP 8.4 or newer
- Composer
- Node.js LTS
- Git
- VS Code
- XAMPP with PHP 8.4 or newer

Recommended XAMPP install location:

```txt
C:\xampp
```

---

## 2. Verify PHP

Open PowerShell and run:

```powershell
php -v
```

You should see PHP 8.4 or newer.

If you installed XAMPP PHP, make sure this path is in your Windows PATH:

```txt
C:\xampp\php
```

Then close and reopen PowerShell.

---

## 3. Verify Composer

Run:

```powershell
composer -V
```

If Composer works, continue.

---

## 4. Verify Node and npm

Run:

```powershell
node -v
npm -v
```

You should see version numbers for both.

---

## 5. Place Your Laravel Project

For XAMPP-based local work, place your app here:

```txt
C:\xampp\htdocs\your-project-name
```

Example:

```txt
C:\xampp\htdocs\irad-test
```

A Laravel root folder should contain:

```txt
artisan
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
```

---

## 6. Install PHP Dependencies

From the Laravel project root:

```powershell
cd C:\xampp\htdocs\your-project-name
composer install
```

---

## 7. Install JavaScript Dependencies

Run:

```powershell
npm install
```

---

## 8. Configure Your Local .env

Open:

```txt
C:\xampp\htdocs\your-project-name\.env
```

Example local settings:

```env
APP_NAME="Your App Name"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://your-project.local

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_local_database
DB_USERNAME=root
DB_PASSWORD=
```

---

## 9. Generate APP_KEY If Needed

If `APP_KEY` is blank:

```powershell
php artisan key:generate
```

---

## 10. Create the Local Database

Open phpMyAdmin:

```txt
http://localhost/phpmyadmin
```

Create a database matching your `.env` value:

```env
DB_DATABASE=your_local_database
```

---

## 11. Run Migrations and Seeders

If this is a normal development environment where you can use Artisan:

```powershell
php artisan migrate
php artisan db:seed
```

Or reset and reseed:

```powershell
php artisan migrate:fresh --seed
```

Only use `migrate:fresh --seed` if you are okay deleting all existing local database data.

---

## 12. Run the Development Server

Laravel:

```powershell
php artisan serve
```

Vite:

```powershell
npm run dev
```

You may have two terminals open:

Terminal 1:

```powershell
php artisan serve
```

Terminal 2:

```powershell
npm run dev
```

---

## 13. Common Development Commands

Clear Laravel caches:

```powershell
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

Run frontend dev server:

```powershell
npm run dev
```

Build frontend assets:

```powershell
npm run build
```

---

## 14. Troubleshooting

### PHP command not found

Add this to Windows PATH:

```txt
C:\xampp\php
```

Then reopen PowerShell.

### Could not find driver

Enable MySQL extensions in:

```txt
C:\xampp\php\php.ini
```

Make sure these are enabled:

```ini
extension_dir = "C:\xampp\php\ext"
extension=pdo_mysql
extension=mysqli
```

Restart Apache and reopen PowerShell.

### mbstring error

Enable:

```ini
extension=mbstring
```

### fileinfo / curl / openssl errors

Enable:

```ini
extension=fileinfo
extension=curl
extension=openssl
```

---

## 15. Development Goal

At the end of this setup, you should be able to:

- run Laravel locally
- run Vue/Vite locally
- connect to MySQL
- run migrations
- seed test data
- develop and test pages before production build
