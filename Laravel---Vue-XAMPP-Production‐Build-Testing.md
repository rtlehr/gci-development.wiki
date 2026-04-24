# 02 — Laravel + Vue XAMPP Production-Build Testing

This guide explains how to test a built Laravel + Vue app locally using XAMPP and an Apache Virtual Host.

Use this when you want to simulate how the app will behave after deployment.

---

## 1. Why Use a Virtual Host?

For Laravel, the web root should point to:

```txt
public
```

Not the main Laravel project folder.

Correct:

```txt
C:\xampp\htdocs\your-project-name\public
```

Incorrect:

```txt
C:\xampp\htdocs\your-project-name
```

A virtual host lets you use a clean local URL like:

```txt
http://your-project.local
```

instead of:

```txt
http://localhost/your-project-name/public
```

---

## 2. Example Folder Structure

Your Laravel app should be here:

```txt
C:\xampp\htdocs\your-project-name
```

Example:

```txt
C:\xampp\htdocs\irad-test
```

The Laravel public folder should be here:

```txt
C:\xampp\htdocs\your-project-name\public
```

---

## 3. Create the Apache Virtual Host

Open:

```txt
C:\xampp\apache\conf\extra\httpd-vhosts.conf
```

Add:

```apache
<VirtualHost *:80>
    ServerName your-project.local
    DocumentRoot "C:/xampp/htdocs/your-project-name/public"

    <Directory "C:/xampp/htdocs/your-project-name/public">
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

Replace:

```txt
your-project.local
```

with your local test URL.

Replace:

```txt
your-project-name
```

with your actual folder name.

---

## 4. Enable Virtual Hosts

Open:

```txt
C:\xampp\apache\conf\httpd.conf
```

Make sure this line is not commented out:

```apache
Include conf/extra/httpd-vhosts.conf
```

If it starts with `#`, remove the `#`.

---

## 5. Update the Windows Hosts File

Open Notepad as Administrator.

Open:

```txt
C:\Windows\System32\drivers\etc\hosts
```

Add:

```txt
127.0.0.1 your-project.local
```

Example:

```txt
127.0.0.1 irad-test.local
```

Save the file.

---

## 6. Test Apache Config

Open PowerShell:

```powershell
cd C:\xampp\apache\bin
.\httpd.exe -t
```

You want:

```txt
Syntax OK
```

If it shows an error, fix the file and line number it reports.

---

## 7. Restart Apache

Open XAMPP Control Panel.

Stop Apache.

Start Apache.

Then visit:

```txt
http://your-project.local
```

---

## 8. Configure Laravel .env for Local Build Testing

Open:

```txt
C:\xampp\htdocs\your-project-name\.env
```

Example:

```env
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

## 9. Build Vue/Vite Assets

From the Laravel project root:

```powershell
cd C:\xampp\htdocs\your-project-name
npm run build
```

This creates:

```txt
public\build
```

This folder is required for production-style testing.

---

## 10. Prepare PHP Dependencies

For production-style testing:

```powershell
composer install --no-dev --optimize-autoloader
```

For normal development:

```powershell
composer install
```

---

## 11. Clear Laravel Cache

Run:

```powershell
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

If your cache uses the database and you get a database error, confirm:

- MySQL is running
- `pdo_mysql` is enabled
- the database exists
- `.env` database settings are correct

---

## 12. Confirm PHP Extensions

Run:

```powershell
php -m
```

Make sure these are listed:

```txt
curl
fileinfo
mbstring
mysqli
openssl
pdo_mysql
```

If extensions fail to load, open:

```txt
C:\xampp\php\php.ini
```

Make sure this is set:

```ini
extension_dir = "C:\xampp\php\ext"
```

And these are enabled:

```ini
extension=curl
extension=fileinfo
extension=mbstring
extension=mysqli
extension=openssl
extension=pdo_mysql
```

Restart Apache and reopen PowerShell.

---

## 13. Test the App

Visit:

```txt
http://your-project.local
```

Test:

- dashboard
- navigation
- forms
- create/edit/delete actions
- validation messages
- file uploads
- database-driven pages
- built Vue assets

---

## 14. Check Logs

Laravel log:

```txt
C:\xampp\htdocs\your-project-name\storage\logs\laravel.log
```

Apache log:

```txt
C:\xampp\apache\logs\error.log
```

---

## 15. Common Errors

### HTTP ERROR 500

Set temporarily:

```env
APP_DEBUG=true
```

Then reload the page.

Also check:

```txt
storage\logs\laravel.log
```

### Composer requires PHP 8.4 but Apache uses PHP 8.2

Install or configure XAMPP to use PHP 8.4+.

Check:

```powershell
php -v
```

Also create a temporary phpinfo file to confirm Apache PHP version.

### Could not find driver

Enable:

```ini
extension=pdo_mysql
extension=mysqli
```

### mbstring missing

Enable:

```ini
extension=mbstring
```

### Extension loading from C:\php\ext instead of C:\xampp\php\ext

Fix:

```ini
extension_dir = "C:\xampp\php\ext"
```

---

## 16. Goal of This Setup

This setup lets you test the app locally as if it were deployed, while still being able to run local commands.

It is especially useful when your real server does not allow:

- npm commands
- Composer commands
- php artisan commands
- SSH access
