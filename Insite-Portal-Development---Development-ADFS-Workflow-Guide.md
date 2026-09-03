This guide explains how to switch between normal Insite Portal development identity mode and the local development ADFS environment, and how to start and shut down the complete lab in the correct order.

---

# 1. Development Modes

Insite Portal has two useful local development modes.

## Mode A — Normal Development Login

Use this for normal application development when you do not need to test Active Directory / ADFS.

Laravel resolves the user directly from `DEV_PERSON_CODE`.

Use:

```env
IRAD_IDENTITY_DRIVER=development
DEV_USER_ENABLED=true
DEV_PERSON_CODE=1111111

# IRAD_IDENTITY_DRIVER=adfs
# DEV_USER_ENABLED=false
# IRAD_ADFS_PERSON_CODE_SOURCE=HTTP_PERSON_CODE
# IRAD_TRUSTED_PROXIES=127.0.0.1,::1
```

After changing `.env`:

```powershell
cd C:\Development\Vue\IRAD
php artisan optimize:clear
```

Start Laravel:

```powershell
php artisan serve --host=127.0.0.1 --port=8000
```

Open:

```text
http://127.0.0.1:8000
```

The Owner identity is:

```text
person_code = 1111111
```

The ADFS VMs and authentication gateway do not need to be running in this mode.

---

## Mode B — Development ADFS Login

Use this when testing the same identity path intended for production.

Use:

```env
# IRAD_IDENTITY_DRIVER=development
# DEV_USER_ENABLED=true
# DEV_PERSON_CODE=1111111

IRAD_IDENTITY_DRIVER=adfs
DEV_USER_ENABLED=false
IRAD_ADFS_PERSON_CODE_SOURCE=HTTP_PERSON_CODE
IRAD_TRUSTED_PROXIES=127.0.0.1,::1
```

For the local lab:

```env
APP_URL=https://insite.local:44350
ASSET_URL=https://insite.local:44350
```

After changing `.env`:

```powershell
cd C:\Development\Vue\IRAD
php artisan optimize:clear
```

---

# 2. Starting the Development ADFS Environment

Always start the ADFS environment in this order:

```text
1. INSITE-DC01
2. INSITE-ADFS01
3. Verify VM health and time
4. Start Laravel on the local development PC
5. Start InsiteAuthGateway on the local development PC
6. Test ADFS identity
7. Open Insite Portal
```

---

## Step 1 — Start INSITE-DC01

Power on:

```text
INSITE-DC01
```

Wait until Windows has fully started.

From the development PC, verify connectivity:

```powershell
ping 192.168.209.10
ping dc01.insite.test
```

Optional health/time check inside DC01:

```powershell
Get-Date
(Get-Date).ToUniversalTime()
Get-TimeZone
w32tm /query /source
```

The time should closely match the physical development PC.

---

## Step 2 — Start INSITE-ADFS01

After DC01 is fully available, power on:

```text
INSITE-ADFS01
```

Wait until Windows has fully started.

From the development PC:

```powershell
ping 192.168.209.20
ping adfs.insite.test
```

Inside ADFS01, verify the ADFS service:

```powershell
Get-Service adfssrv
```

Expected:

```text
Running
```

If it is not running:

```powershell
Start-Service adfssrv
```

Verify automatic startup:

```powershell
Get-Service adfssrv | Select-Object Name, Status, StartType
```

---

## Step 3 — Verify Time Synchronization

ADFS authentication is very sensitive to clock differences.

On the physical development PC:

```powershell
Get-Date
(Get-Date).ToUniversalTime()
```

On INSITE-DC01:

```powershell
Get-Date
(Get-Date).ToUniversalTime()
```

On INSITE-ADFS01:

```powershell
Get-Date
(Get-Date).ToUniversalTime()
w32tm /query /source
```

All three machines should be within seconds of one another.

ADFS01 should normally report:

```text
INSITE-DC01.insite.test
```

as its time source.

If the clocks differ significantly, correct the time before attempting ADFS login.

---

## Step 4 — Configure Insite Portal for ADFS

On the local development PC, make sure `.env` contains:

```env
# IRAD_IDENTITY_DRIVER=development
# DEV_USER_ENABLED=true
# DEV_PERSON_CODE=1111111

IRAD_IDENTITY_DRIVER=adfs
DEV_USER_ENABLED=false
IRAD_ADFS_PERSON_CODE_SOURCE=HTTP_PERSON_CODE
IRAD_TRUSTED_PROXIES=127.0.0.1,::1

APP_URL=https://insite.local:44350
ASSET_URL=https://insite.local:44350
```

Then run:

```powershell
cd C:\Development\Vue\IRAD
php artisan optimize:clear
```

---

## Step 5 — Start Laravel

On the local development PC:

```powershell
cd C:\Development\Vue\IRAD
php artisan serve --host=127.0.0.1 --port=8000
```

Leave this PowerShell window open.

---

## Step 6 — Start InsiteAuthGateway

Open a second PowerShell window:

```powershell
cd C:\Development\InsiteAuthGateway\InsiteAuthGateway

$env:ASPNETCORE_ENVIRONMENT="Development"
$env:DOTNET_ENVIRONMENT="Development"

dotnet run --no-launch-profile
```

Expected:

```text
Now listening on: https://0.0.0.0:44350
```

Leave this PowerShell window open.

---

## Step 7 — Verify ADFS Identity

Open:

```text
https://insite.local:44350/gateway/whoami
```

If prompted, sign in with the desired AD test account.

For the Owner account:

```text
owner@insite.test
```

Expected result includes:

```text
authenticated = true
personCode = 11***11
```

and the claim:

```text
http://schemas.insite.local/identity/claims/person_code = 1111111
```

---

## Step 8 — Open Insite Portal

Open:

```text
https://insite.local:44350/
```

Do not use:

```text
http://127.0.0.1:8000
```

when testing ADFS.

The browser must enter through the gateway so the trusted identity header is injected.

---

# 3. Starting Normal Development Without ADFS

If you do not need to test ADFS, leave both VMs off.

Set `.env` to:

```env
IRAD_IDENTITY_DRIVER=development
DEV_USER_ENABLED=true
DEV_PERSON_CODE=1111111

# IRAD_IDENTITY_DRIVER=adfs
# DEV_USER_ENABLED=false
# IRAD_ADFS_PERSON_CODE_SOURCE=HTTP_PERSON_CODE
# IRAD_TRUSTED_PROXIES=127.0.0.1,::1
```

Then:

```powershell
cd C:\Development\Vue\IRAD
php artisan optimize:clear
php artisan serve --host=127.0.0.1 --port=8000
```

Open:

```text
http://127.0.0.1:8000
```

The gateway and VMs are not needed.

---

# 4. Ending Work for the Evening

When using Development ADFS mode, shut everything down in this order:

```text
1. Stop InsiteAuthGateway
2. Stop Laravel
3. Shut down INSITE-ADFS01
4. Shut down INSITE-DC01
```

---

## Step 1 — Stop InsiteAuthGateway

In the PowerShell window running the gateway:

```text
Ctrl+C
```

If needed:

```powershell
Get-Process InsiteAuthGateway -ErrorAction SilentlyContinue | Stop-Process
```

---

## Step 2 — Stop Laravel

In the PowerShell window running:

```powershell
php artisan serve
```

press:

```text
Ctrl+C
```

---

## Step 3 — Shut Down INSITE-ADFS01

Inside ADFS01, use a normal Windows shutdown.

Or:

```powershell
Stop-Computer
```

Wait until the VM is fully powered off.

---

## Step 4 — Shut Down INSITE-DC01

After ADFS01 is off, shut down DC01.

Inside DC01:

```powershell
Stop-Computer
```

Wait until the VM is fully powered off.

Do not force-power-off the VMs unless a VM is hung.

---

# 5. Quick Daily ADFS Startup Checklist

```text
[ ] Start INSITE-DC01
[ ] Wait for DC01 to finish booting
[ ] Confirm DC01 responds to ping
[ ] Start INSITE-ADFS01
[ ] Wait for ADFS01 to finish booting
[ ] Confirm ADFS service is Running
[ ] Confirm ADFS01 time source is INSITE-DC01.insite.test
[ ] Confirm PC / DC / ADFS UTC clocks match
[ ] Set Insite .env to ADFS mode
[ ] Run php artisan optimize:clear
[ ] Start Laravel on 127.0.0.1:8000
[ ] Start InsiteAuthGateway in Development mode
[ ] Open https://insite.local:44350/gateway/whoami
[ ] Open https://insite.local:44350/
```

---

# 6. Quick Daily ADFS Shutdown Checklist

```text
[ ] Stop InsiteAuthGateway with Ctrl+C
[ ] Stop Laravel with Ctrl+C
[ ] Shut down INSITE-ADFS01
[ ] Shut down INSITE-DC01
```

---

# 7. Switching from Normal Development to ADFS

Change `.env` from:

```env
IRAD_IDENTITY_DRIVER=development
DEV_USER_ENABLED=true
DEV_PERSON_CODE=1111111
```

to:

```env
IRAD_IDENTITY_DRIVER=adfs
DEV_USER_ENABLED=false
IRAD_ADFS_PERSON_CODE_SOURCE=HTTP_PERSON_CODE
IRAD_TRUSTED_PROXIES=127.0.0.1,::1

APP_URL=https://insite.local:44350
ASSET_URL=https://insite.local:44350
```

Then:

```powershell
php artisan optimize:clear
```

Make sure both VMs are running before starting the gateway.

---

# 8. Switching from ADFS Back to Normal Development

Change `.env` to:

```env
IRAD_IDENTITY_DRIVER=development
DEV_USER_ENABLED=true
DEV_PERSON_CODE=1111111

# IRAD_IDENTITY_DRIVER=adfs
# DEV_USER_ENABLED=false
# IRAD_ADFS_PERSON_CODE_SOURCE=HTTP_PERSON_CODE
# IRAD_TRUSTED_PROXIES=127.0.0.1,::1
```

Then:

```powershell
php artisan optimize:clear
```

The gateway and both VMs can then be stopped/shut down.

Use:

```text
http://127.0.0.1:8000
```

for normal development.

---

# 9. Local ADFS Lab Reference

## INSITE-DC01

Role:

- Active Directory Domain Services
- DNS
- Domain: `insite.test`

IP:

```text
192.168.209.10
```

Test Owner account:

```text
owner@insite.test
employeeID = 1111111
```

---

## INSITE-ADFS01

Role:

- Active Directory Federation Services

IP:

```text
192.168.209.20
```

Federation hostname:

```text
adfs.insite.test
```

Normal time source:

```text
INSITE-DC01.insite.test
```

---

## Development PC

Hosts file entries:

```text
192.168.209.20    adfs.insite.test
192.168.209.10    dc01.insite.test
127.0.0.1         insite.local
```

VMware host-only network:

```text
VMnet1
192.168.209.0/24
```

Development PC VMware adapter:

```text
192.168.209.1
```

---

# 10. Troubleshooting

## Browser says insite.local cannot be reached

Verify the gateway is running:

```powershell
Get-Process InsiteAuthGateway -ErrorAction SilentlyContinue
```

If not:

```powershell
cd C:\Development\InsiteAuthGateway\InsiteAuthGateway

$env:ASPNETCORE_ENVIRONMENT="Development"
$env:DOTNET_ENVIRONMENT="Development"

dotnet run --no-launch-profile
```

---

## Gateway cannot find the insite.local certificate

Development should use:

```json
"Certificate": {
  "Subject": "insite.local",
  "Store": "My",
  "Location": "CurrentUser",
  "AllowInvalid": true
}
```

Verify:

```powershell
Get-ChildItem Cert:\CurrentUser\My |
Where-Object { $_.Subject -eq "CN=insite.local" } |
Select-Object Subject, Thumbprint, HasPrivateKey, NotAfter
```

---

## ADFS token says it is not yet valid

Check UTC time on:

```text
Ross-Desktop
INSITE-DC01
INSITE-ADFS01
```

Compare UTC time, not only displayed local time.

---

## ADFS service is stopped

On ADFS01:

```powershell
Start-Service adfssrv
```

---

## Site loads but JavaScript/CSS is blocked by CORS

When using the gateway:

```env
APP_URL=https://insite.local:44350
ASSET_URL=https://insite.local:44350
```

Then:

```powershell
php artisan optimize:clear
```

---

# 11. Development vs Production Reminder

Development:

```text
Browser
  -> https://insite.local:44350
  -> InsiteAuthGateway
  -> adfs.insite.test
  -> Local AD
  -> PERSON_CODE
  -> Laravel 127.0.0.1:8000
```

Production:

```text
Browser
  -> Production Insite HTTPS hostname
  -> Production Insite Authentication Gateway
  -> Customer ADFS
  -> Customer Active Directory
  -> Trusted person-code claim
  -> Insite Portal backend
```

Production will use a real production certificate in `LocalMachine\My` and the gateway will run as a Windows Service. Development uses the `insite.local` certificate from `CurrentUser\My`.
