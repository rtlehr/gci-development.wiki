This guide explains how to switch between the normal Insite Portal development identity mode and the local development ADFS environment, plus how to safely shut down and restart the lab between work sessions.

---

## 1. Two Development Modes

Insite Portal currently supports two useful local development modes:

### Mode A — Normal Development Login

Use this for normal application development when you do not need to test Active Directory / ADFS.

Laravel resolves the user directly from `DEV_PERSON_CODE`.

Example Owner identity:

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

Start Laravel normally:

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

### Mode B — Development ADFS Login

Use this mode when testing the same identity path intended for production.

Set `.env` to:

```env
# IRAD_IDENTITY_DRIVER=development
# DEV_USER_ENABLED=true
# DEV_PERSON_CODE=1111111

IRAD_IDENTITY_DRIVER=adfs
DEV_USER_ENABLED=false
IRAD_ADFS_PERSON_CODE_SOURCE=HTTP_PERSON_CODE
IRAD_TRUSTED_PROXIES=127.0.0.1,::1
```

For the local lab, the public application URL should also be:

```env
APP_URL=https://insite.local:44350
ASSET_URL=https://insite.local:44350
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

Start the authentication gateway in a second PowerShell window:

```powershell
cd C:\Development\InsiteAuthGateway\InsiteAuthGateway

$env:ASPNETCORE_ENVIRONMENT="Development"
$env:DOTNET_ENVIRONMENT="Development"

dotnet run --no-launch-profile
```

The gateway should report:

```text
Now listening on: https://0.0.0.0:44350
```

Open:

```text
https://insite.local:44350/
```

Do not use `http://127.0.0.1:8000` when testing ADFS. The browser must enter through the gateway so the trusted identity header is injected.

To verify the authenticated ADFS identity:

```text
https://insite.local:44350/gateway/whoami
```

For the Owner account you should see:

```json
{
  "authenticated": true,
  "personCode": "11***11"
}
```

and a claim containing:

```text
http://schemas.insite.local/identity/claims/person_code = 1111111
```

---

## 2. Local ADFS Lab Components

The development ADFS lab contains:

### INSITE-DC01

Role:

- Active Directory Domain Services
- DNS
- Domain: `insite.test`

IP:

```text
192.168.209.10
```

Important test account:

```text
owner@insite.test
employeeID = 1111111
```

### INSITE-ADFS01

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

The ADFS server obtains domain time from:

```text
INSITE-DC01.insite.test
```

### Development PC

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

## 3. Ending Work for the Evening

If you are using normal Development Login mode, only Laravel and the normal frontend/build tools need to be stopped. The ADFS VMs and gateway can remain off.

If you are using Development ADFS mode, use this shutdown order.

### Step 1 — Stop the Authentication Gateway

In the PowerShell window running the gateway:

```text
Ctrl+C
```

If needed, force-stop a remaining gateway process:

```powershell
Get-Process InsiteAuthGateway -ErrorAction SilentlyContinue | Stop-Process
```

### Step 2 — Stop Laravel

In the PowerShell window running:

```powershell
php artisan serve
```

press:

```text
Ctrl+C
```

### Step 3 — Shut Down INSITE-ADFS01

Inside the VM, perform a normal Windows shutdown.

You can also run from an elevated PowerShell window inside the VM:

```powershell
Stop-Computer
```

Wait until the VM is fully powered off.

### Step 4 — Shut Down INSITE-DC01

After ADFS01 is off, shut down the domain controller normally.

Inside DC01:

```powershell
Stop-Computer
```

Wait until it is fully powered off.

### Recommended VM Shutdown Order

```text
1. INSITE-ADFS01
2. INSITE-DC01
```

This keeps the domain controller available while the domain member shuts down.

Do not simply kill VMware processes or force-power-off the VMs unless a VM is hung.

---

## 4. Starting the Lab the Next Work Day

Use the reverse order.

### Step 1 — Start INSITE-DC01

Power on:

```text
INSITE-DC01
```

Wait until Windows finishes starting.

Log in if needed.

Verify the DC is reachable from the development PC:

```powershell
ping 192.168.209.10
ping dc01.insite.test
```

Optional time check inside DC01:

```powershell
Get-Date
(Get-Date).ToUniversalTime()
Get-TimeZone
w32tm /query /source
```

The local and UTC times should closely match the physical development PC.

### Step 2 — Start INSITE-ADFS01

After DC01 is fully available, power on:

```text
INSITE-ADFS01
```

Wait until Windows finishes starting.

Verify from the development PC:

```powershell
ping 192.168.209.20
ping adfs.insite.test
```

Inside ADFS01 verify the ADFS service:

```powershell
Get-Service adfssrv
```

Expected:

```text
Status   Name
------   ----
Running  adfssrv
```

If it is not running:

```powershell
Start-Service adfssrv
```

Verify it is configured for automatic startup:

```powershell
Get-Service adfssrv | Select-Object Name, Status, StartType
```

### Step 3 — Verify Time Synchronization

ADFS authentication is very sensitive to clock differences.

On the physical development PC:

```powershell
Get-Date
(Get-Date).ToUniversalTime()
```

On DC01:

```powershell
Get-Date
(Get-Date).ToUniversalTime()
```

On ADFS01:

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

### Step 4 — Start Laravel

On the development PC:

```powershell
cd C:\Development\Vue\IRAD
php artisan optimize:clear
php artisan serve --host=127.0.0.1 --port=8000
```

### Step 5 — Start the Authentication Gateway

In another PowerShell window:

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

### Step 6 — Test ADFS

Open:

```text
https://insite.local:44350/gateway/whoami
```

If authentication is required, sign in with the desired AD test account.

For the Owner account:

```text
owner@insite.test
```

The response should show:

```text
authenticated = true
personCode = 11***11
```

Then open:

```text
https://insite.local:44350/
```

---

## 5. Quick Daily Startup Checklist

For ADFS development:

```text
[ ] Start INSITE-DC01
[ ] Wait for DC01 to finish booting
[ ] Start INSITE-ADFS01
[ ] Verify ADFS service is Running
[ ] Confirm PC / DC / ADFS clocks match
[ ] Start Laravel on 127.0.0.1:8000
[ ] Start InsiteAuthGateway in Development mode
[ ] Open https://insite.local:44350/gateway/whoami
[ ] Open https://insite.local:44350/
```

For normal non-ADFS development:

```text
[ ] Leave both VMs off
[ ] Use IRAD_IDENTITY_DRIVER=development
[ ] Set DEV_USER_ENABLED=true
[ ] Set DEV_PERSON_CODE to the desired test user
[ ] Run php artisan optimize:clear
[ ] Start Laravel normally
[ ] Open http://127.0.0.1:8000
```

---

## 6. Quick Daily Shutdown Checklist

For ADFS development:

```text
[ ] Stop InsiteAuthGateway with Ctrl+C
[ ] Stop Laravel with Ctrl+C
[ ] Shut down INSITE-ADFS01
[ ] Shut down INSITE-DC01
```

For normal development:

```text
[ ] Stop Laravel
[ ] No VM shutdown is necessary because the ADFS VMs can remain off
```

---

## 7. Switching Back to ADFS After Normal Development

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
```

Then:

```powershell
php artisan optimize:clear
```

Make sure both VMs and the gateway are running before opening:

```text
https://insite.local:44350/
```

---

## 8. Switching Back to Normal Development After ADFS Testing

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

The gateway and both VMs can then be shut down.

Use:

```text
http://127.0.0.1:8000
```

for normal development.

---

## 9. Troubleshooting

### Browser says insite.local cannot be reached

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

### Gateway cannot find the insite.local certificate

Development should use:

```json
"Certificate": {
  "Subject": "insite.local",
  "Store": "My",
  "Location": "CurrentUser",
  "AllowInvalid": true
}
```

Verify the certificate:

```powershell
Get-ChildItem Cert:\CurrentUser\My |
Where-Object { $_.Subject -eq "CN=insite.local" } |
Select-Object Subject, Thumbprint, HasPrivateKey, NotAfter
```

### ADFS token says it is not yet valid

Check the clocks on:

```text
Ross-Desktop
INSITE-DC01
INSITE-ADFS01
```

Compare UTC time, not only displayed local time.

### ADFS service is stopped

On ADFS01:

```powershell
Start-Service adfssrv
```

### Site loads but JavaScript/CSS is blocked by CORS

When using the gateway, make sure:

```env
APP_URL=https://insite.local:44350
ASSET_URL=https://insite.local:44350
```

Then:

```powershell
php artisan optimize:clear
```

---

## 10. Production vs Development Reminder

The local ADFS lab is designed to reproduce the production identity flow, but production will not use these development certificates, hostnames, VM addresses, or test accounts.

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

The production gateway should use a real production certificate in `LocalMachine\My` and run as a Windows Service. The local development gateway uses the `insite.local` certificate from `CurrentUser\My`.
