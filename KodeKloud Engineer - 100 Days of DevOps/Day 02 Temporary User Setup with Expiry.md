# Day 2: Temporary User Setup with Expiry

## Task Overview
Create a temporary user named `mark` on App Server 2 (stapp02) and set the account expiry to `2024-01-28`.

**Important Note:** Setting an expiry date in the past will immediately expire (disable) the account.

---

## 🖥️ Terminal Session

```bash
thor@jumphost ~$ ssh steve@stapp02

[steve@stapp02 ~]$ hostname
stapp02.stratos.xfusioncorp.com

[steve@stapp02 ~]$ sudo useradd -m -s /bin/bash -e 2024-01-28 mark

[steve@stapp02 ~]$ sudo passwd mark
Changing password for user mark.
New password:
BAD PASSWORD: The password is shorter than 8 characters
Retype new password:
passwd: all authentication tokens updated successfully.

[steve@stapp02 ~]$ sudo chage -d 0 mark

[steve@stapp02 ~]$ grep ^mark: /etc/passwd
mark:x:1002:1002::/home/mark:/bin/bash

[steve@stapp02 ~]$ sudo chage -l mark
Last password change                                    : password must be changed
Password expires                                        : password must be changed
Password inactive                                       : password must be changed
Account expires                                         : Jan 28, 2024
Minimum number of days between password change          : 0
Maximum number of days between password change          : 99999
Number of days of warning before password expires       : 7

[steve@stapp02 ~]$ ssh mark@stapp02
mark@stapp02's password:
Your account has expired; please contact your system administrator.

Connection closed by 172.16.238.11 port 22
```

---

## 📝 Step-by-Step Explanation

### Step 1: SSH into App Server 2
```bash
ssh steve@stapp02
```
**What it does:**
- Connects from jumphost to App Server 2 as user `steve`
- Accept host key prompt by typing `yes`

---

### Step 2: Verify the Server
```bash
hostname
```
**Output:** `stapp02.stratos.xfusioncorp.com`

**Why check?**
- Confirms you're on the correct server before making changes

---

### Step 3: Create User with Expiry Date
```bash
sudo useradd -m -s /bin/bash -e 2024-01-28 mark
```

**Command breakdown:**
- `sudo` - Run with administrator privileges
- `useradd` - Create new user
- `-m` - Create home directory `/home/mark`
- `-s /bin/bash` - Set login shell to bash (interactive shell)
- `-e 2024-01-28` - Set account expiry date (YYYY-MM-DD format)
- `mark` - Username

**Important:**
- If the expiry date is in the **past**, the account is immediately expired
- User cannot login to an expired account

---

### Step 4: Set Password for the User
```bash
sudo passwd mark
```

**What it does:**
- Sets a password for user `mark`
- You'll be prompted to enter the password twice

**Password Policy Warning:**
```
BAD PASSWORD: The password is shorter than 8 characters
```
- System warns about weak passwords
- Depending on PAM settings, it may still allow the password
- **Best Practice:** Use strong passwords (8+ characters, mixed case, numbers, symbols)

---

### Step 5: Force Password Change at Next Login
```bash
sudo chage -d 0 mark
```

**Command breakdown:**
- `chage` - Change user password expiry information
- `-d 0` - Set "last password change" to day 0 (epoch/never changed)
- Forces user to change password on first login

---

### Step 6: Verify User Creation
```bash
grep ^mark: /etc/passwd
```

**Output:**
```
mark:x:1002:1002::/home/mark:/bin/bash
```

**What it shows:**
- User `mark` exists
- Has home directory `/home/mark`
- Shell is `/bin/bash` (can login interactively)

---

### Step 7: Check Account Expiry Details
```bash
sudo chage -l mark
```

**Output breakdown:**

| Field | Value | Meaning |
|-------|-------|---------|
| Last password change | password must be changed | Password never set/must change |
| Account expires | Jan 28, 2024 | Account expiry date |
| Minimum days between change | 0 | Can change password anytime |
| Maximum days between change | 99999 | Password valid for ~273 years |

---

### Step 8: Test Login (Account Expired)
```bash
ssh mark@stapp02
```

**Result:**
```
Your account has expired; please contact your system administrator.
Connection closed by 172.16.238.11 port 22
```

**Why it failed:**
- Account expiry date (Jan 28, 2024) is in the past
- System blocks login to expired accounts

---

##  How to Fix Expired Account

If you need to make the account active:

### Option 1: Set Future Expiry Date
```bash
sudo usermod -e 2025-12-31 mark
# OR
sudo chage -E 2025-12-31 mark
```

### Option 2: Remove Expiry (Never Expires)
```bash
sudo chage -E -1 mark
```

### Option 3: Set Strong Password Non-Interactively
```bash
echo 'mark:StrongP@xxxx!' | sudo chpasswd {Test}
```

### Verify Changes
```bash
sudo chage -l mark
```

---

##  Verification Commands

```bash
# Check if user exists
getent passwd mark

# View user's expiry info
sudo chage -l mark

# Check password file entry
grep ^mark: /etc/passwd

# Check shadow file (password info)
sudo grep ^mark: /etc/shadow
```

---

## 🎯 Key Takeaways

1. **`-e` flag** sets account expiry date in `YYYY-MM-DD` format
2. **Past expiry dates** immediately disable the account
3. **`chage -d 0`** forces password change at next login
4. **`chage -l`** displays detailed account and password info
5. **Expired accounts** cannot login until expiry is updated
6. **`usermod -e`** or **`chage -E`** modifies existing account expiry

---

## 🔗 Related Commands Cheat Sheet

```bash
# Create user with expiry
sudo useradd -m -s /bin/bash -e YYYY-MM-DD username

# Change expiry date
sudo usermod -e YYYY-MM-DD username
sudo chage -E YYYY-MM-DD username

# Remove expiry (never expires)
sudo chage -E -1 username

# Set password interactively
sudo passwd username

# Set password non-interactively
echo 'username:password' | sudo chpasswd

# Force password change at next login
sudo chage -d 0 username

# View account expiry info
sudo chage -l username

# Delete user and home directory
sudo userdel -r username
```

---

**Day 2 Complete!** ✨