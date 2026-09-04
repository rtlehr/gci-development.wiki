Use these steps when you want to test Insite Portal as a different ADFS user.

### 1. Create the user in Active Directory

On `INSITE-DC01`:

1. Open **Server Manager**.
2. Go to:
   ```text
   Tools → Active Directory Users and Computers
   ```
3. Expand:
   ```text
   insite.test
   ```
4. Open the:
   ```text
   Insite Users
   ```
   OU.
5. Right-click in the user list and choose:
   ```text
   New → User
   ```
6. Enter the user's name and logon name.

Example:

```text
First name: Test
Last name: Manager
User logon name: manager
```

That would create:

```text
manager@insite.test
```

7. Set a password.
8. For the lab, you can clear:
   ```text
   User must change password at next logon
   ```
9. Finish creating the user.

---

### 2. Give the user a unique Insite identity value

Right-click the new user and choose:

```text
Properties
```

Find the Active Directory attribute being used for Insite identity.

In the current development lab, we are using:

```text
employeeID
```

Set it to a unique value.

Example:

```text
employeeID = 2222222
```

Each ADFS test user must have a different value.

The important relationship is:

```text
AD employeeID
        ↓
ADFS person_code claim
        ↓
Insite people.person_code
```

---

### 3. Create the matching Person/User in Insite

In Insite Portal, create or verify a Person record with:

```text
person_code = 2222222
```

That value must exactly match the AD user's `employeeID`.

The person also needs to be linked to an Insite User and assigned the role/permissions you want to test.

For example:

```text
AD User:
manager@insite.test

AD employeeID:
2222222

Insite Person:
person_code = 2222222

Insite Role:
manager
```

The names do not have to be what Insite uses for authentication. The `person_code` match is what determines the identity.

---

### 4. Make sure Insite is in ADFS mode

Your `.env` should use:

```env
IRAD_IDENTITY_DRIVER=adfs
DEV_USER_ENABLED=false
IRAD_ADFS_PERSON_CODE_SOURCE=HTTP_PERSON_CODE
IRAD_TRUSTED_PROXIES=127.0.0.1,::1
```

Then run:

```powershell
cd C:\Development\Vue\IRAD
php artisan optimize:clear
```

---

### 5. Sign in as the new AD user

Make sure the ADFS lab is running:

```text
INSITE-DC01
INSITE-ADFS01
Laravel
InsiteAuthGateway
```

Then use a new Incognito/private browser window and open:

```text
https://insite.local:44350/gateway/whoami
```

Sign in with the new account, for example:

```text
manager@insite.test
```

---

### 6. Verify the identity claim

`/gateway/whoami` should show something like:

```json
{
  "authenticated": true,
  "personCode": "22***22"
}
```

and the claims should include:

```text
http://schemas.insite.local/identity/claims/person_code = 2222222
```

Then open:

```text
https://insite.local:44350/
```

Insite should now resolve the Person/User whose:

```text
people.person_code = 2222222
```

and apply that user's assigned role and permissions.

---

### Quick Reference

```text
Create AD user
→ Set unique employeeID
→ Create matching Insite Person with same person_code
→ Link Person to Insite User
→ Assign desired Insite role
→ Sign into ADFS as that AD account
→ Verify /gateway/whoami
→ Open Insite Portal
```

For the lab, easy-to-recognize test codes such as `2222222`, `3333333`, etc. work well while keeping `1111111` reserved for the Owner.
