This package adds separate **Development** and **QA/UAT** database seed profiles while keeping the normal development workflow intact.

## Files Included

The ZIP contains only new or changed files and preserves the existing project directory structure.

- `database/seeders/DatabaseSeeder.php`
- `database/seeders/DevelopmentDatabaseSeeder.php`
- `database/seeders/QaDatabaseSeeder.php`
- `database/seeders/Qa/QaScenarioSeeder.php`
- `app/Console/Commands/ResetDevelopmentDatabase.php`
- `app/Console/Commands/ResetQaDatabase.php`

## Installation

1. Download the ZIP package.
2. Extract it into the **root of the Insite Portal project**.
3. Allow the extracted files to merge into the existing project folders.
4. Replace files when prompted for files that were intentionally changed.

The package is designed so you can unzip it directly over the current project.

## Development Database

Your normal development workflow remains available.

Run:

```powershell
php artisan migrate:fresh --seed
```

This now uses the Development seed profile.

You can also use the new explicit command:

```powershell
php artisan app:reset-development
```

This command:

- Runs a fresh migration.
- Loads the normal development seed data.
- Keeps the development dataset separate from the QA/UAT dataset.
- Refuses to run when Laravel reports the environment as `production`.

## QA / UAT Database

To rebuild the application with the deterministic QA dataset, run:

```powershell
php artisan app:reset-qa
```

This command:

- Runs a fresh migration.
- Loads shared application configuration.
- Loads the purpose-built QA/UAT dataset.
- Creates predictable users, positions, candidates, tickets, alerts, workflows, assignments, and custom fields.
- Refuses to run when Laravel reports the environment as `production`.

You can also invoke the QA seeder directly if needed:

```powershell
php artisan migrate:fresh --seed --seeder=QaDatabaseSeeder
```

The custom command is preferred because it is easier to remember and clearly identifies which database profile you are loading.

## QA User Accounts

The deterministic QA accounts use the following password:

```text
password
```

Available QA accounts include:

```text
qa.owner@localhost
qa.admin@localhost
qa.developer@localhost
qa.cotr@localhost
qa.pmo@localhost
qa.pm1@localhost
qa.pm2@localhost
qa.candidate@localhost
qa.restricted@localhost
qa.empty@localhost
```

Each account exists for a specific role, permission, or scope-testing purpose.

### Role Purposes

| Account | Intended Purpose |
|---|---|
| `qa.owner@localhost` | Full Owner-level testing |
| `qa.admin@localhost` | Admin operational testing |
| `qa.developer@localhost` | Developer/support and impersonation testing |
| `qa.cotr@localhost` | COTR workforce testing |
| `qa.pmo@localhost` | PMO workforce and dashboard testing |
| `qa.pm1@localhost` | Project Manager scoped-position testing |
| `qa.pm2@localhost` | Secondary Project Manager / cross-scope testing |
| `qa.candidate@localhost` | Candidate Portal and workflow-progress testing |
| `qa.restricted@localhost` | Granular permission customization testing |
| `qa.empty@localhost` | Empty-state and no-assignment testing |

## Why the QA Data Is Deterministic

The QA/UAT database is intentionally different from the development database.

Development data can be broader and more realistic for day-to-day development.

QA data should remain small and predictable so formal test procedures can reference exact records.

For example, future test cases may instruct a tester to open records such as:

```text
QA-POS-VAC
QA-POS-SEL
QA-POS-FILL
QA-CAND-PART
QA-CAND-FILL
```

Those records should begin in the same state every time `app:reset-qa` is run.

This makes the testing process repeatable across:

- different testers,
- different application builds,
- regression-testing cycles,
- release-candidate testing.

## Shared Configuration vs. Profile-Specific Data

Both seed profiles reuse shared application configuration where appropriate, including items such as:

- Site Settings
- Permissions
- Roles
- Default workflow/status configuration
- Public content configuration
- Page Help configuration

The Development profile then loads the existing development-oriented sample data.

The QA profile instead loads a smaller deterministic dataset specifically designed around the Master Feature/Test Matrix.

## Automated Tests

The QA/UAT seeder is intended for **manual functional and acceptance testing**.

It should not replace factories or isolated setup used by Pest/PHPUnit tests.

The intended separation is:

```text
Development
    Broad representative data for application development

QA / UAT
    Small deterministic data tied to formal manual test cases

Automated Tests
    Isolated factories and fixtures created by individual tests
```

## Switching Between Development and QA

To switch back to your normal development data:

```powershell
php artisan app:reset-development
```

To switch to the formal QA/UAT dataset:

```powershell
php artisan app:reset-qa
```

Both commands use `migrate:fresh`, so the current database contents are deleted and rebuilt.

Do not use these commands against a database containing data you need to preserve.

## Production Safeguard

Both custom reset commands contain a production safeguard.

If Laravel reports:

```text
APP_ENV=production
```

the command will refuse to run.

This is important because both reset commands intentionally rebuild the database using `migrate:fresh`.

## Important On-Hold Status Finding

While creating the QA dataset, a schema inconsistency was identified.

The current `positions.status` database field only permits:

```text
Open
In Process
Closed
```

However, the dashboard logic includes an **On-Hold** position state/filter.

Because `On Hold` cannot currently be stored as an actual Position status, the QA seeder does **not** create a fake `QA-POS-HOLD` record.

The QA reset output calls attention to this condition so the planned On-Hold test is not accidentally treated as valid.

This should be resolved before the final detailed QA test procedures are completed.

## Recommended Day-to-Day Usage

During normal development:

```powershell
php artisan app:reset-development
```

Before giving the application to formal testers:

```powershell
php artisan app:reset-qa
```

After testing is complete and you want your development data back:

```powershell
php artisan app:reset-development
```

This provides a clean and repeatable way to move between development work and formal functional testing without manually editing `DatabaseSeeder.php` or commenting seeders in and out.
