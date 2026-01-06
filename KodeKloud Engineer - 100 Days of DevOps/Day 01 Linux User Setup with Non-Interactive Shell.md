# Day 1: Linux User Setup with Non-Interactive Shell

## Task Overview
Create a user named `mark` on App Server 1 (stapp01) with a non-interactive shell (`/usr/sbin/nologin`).

---

## 🖥️ Terminal Session

```bash
ssh tony@stapp01

sudo useradd -m -s /usr/sbin/nologin mark

Administrator. It usually boils down to these three things:

    #1) Respect the privacy of others.
    #2) Think before you type.
    #3) With great power comes great responsibility.


[tony@stapp01 ~]$ grep mark /etc/passwd
mark:x:1002:1002::/home/mark:/usr/sbin/nologin
```

---

## 📝 Step-by-Step Explanation

### Step 1: SSH into the Target Server
```bash
ssh tony@stapp01
```
**What it does:**
- Connects from the jumphost to App Server 1 as user `tony`
- You must be on the correct target server to make changes

**First-time connection prompt:**
- The system asks to trust the server's host key
- Type `yes` to accept and add it to `~/.ssh/known_hosts`
- This prevents man-in-the-middle attacks in future connections

**Password prompt:**
- Enter tony's password (nothing will appear while typing - this is normal)

---

### Step 2: Create the User with Non-Interactive Shell
```bash
sudo useradd -m -s /usr/sbin/nologin mark
```

**Command breakdown:**
- `sudo` - Run command with root privileges
- `useradd` - Command to create a new user
- `-m` - Create home directory `/home/mark` if it doesn't exist
- `-s /usr/sbin/nologin` - Set the shell to nologin (prevents interactive logins)
- `mark` - Username to create

**Why use `/usr/sbin/nologin`?**
- Good for service or automation accounts
- User can own files but cannot open an interactive shell
- Enhances security for accounts that don't need shell access

**Sudo password:**
- Enter tony's password when prompted
- Nothing displays while typing (security feature)

---

### Step 3: Verify User Creation
```bash
grep mark /etc/passwd
```

**What it does:**
- Searches for "mark" in the `/etc/passwd` file
- This file stores user account information

**Output explained:**
```
mark:x:1002:1002::/home/mark:/usr/sbin/nologin
```

| Field | Value | Description |
|-------|-------|-------------|
| Username | `mark` | The user's login name |
| Password | `x` | Password stored in `/etc/shadow` (encrypted) |
| UID | `1002` | User ID number |
| GID | `1002` | Primary group ID number |
| GECOS | (empty) | User description/full name (optional) |
| Home Directory | `/home/mark` | User's home directory path |
| Shell | `/usr/sbin/nologin` | User cannot log in interactively |

---

##  Verification

The user `mark` was successfully created on App Server 1 with:
- ✓ Home directory: `/home/mark`
- ✓ Non-interactive shell: `/usr/sbin/nologin`
- ✓ Entry visible in `/etc/passwd`

---

## Key Takeaways

1. **SSH** is used to remotely access servers
2. **`useradd`** creates new user accounts in Linux
3. **`-m` flag** ensures a home directory is created
4. **`/usr/sbin/nologin`** prevents interactive shell access (security best practice)
5. **`/etc/passwd`** stores user account information
6. **`grep`** is useful for searching and verifying entries in files

---

## Related Commands

```bash
# View all users
cat /etc/passwd

# Check if user exists
id mark

# View user's home directory
ls -la /home/mark

# Delete a user (if needed)
sudo userdel mark

# Delete user and home directory
sudo userdel -r mark
```

---

**Day 1 Complete!** ✨