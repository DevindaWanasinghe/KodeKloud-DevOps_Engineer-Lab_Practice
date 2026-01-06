# Day 4: Script Permissions

## Task Overview
Grant executable permissions to the `/tmp/xfusioncorp.sh` backup script on App Server 1, ensuring all users can execute it.

**Script Location:** `/tmp/xfusioncorp.sh` on App Server 1 (stapp01)  
**Requirement:** Make it executable for all users (owner, group, others)

---

## 🖥️ Terminal Session

```bash
# Step 1: SSH into App Server 1
thor@jumphost ~$ ssh tony@stapp01

# Step 2: Check current permissions
[tony@stapp01 ~]$ ls -l /tmp/xfusioncorp.sh
-rw-r--r-- 1 root root 40 Aug 24 06:20 /tmp/xfusioncorp.sh

# Step 3: Grant read + execute to all users
[tony@stapp01 ~]$ sudo chmod a+rx /tmp/xfusioncorp.sh

# Step 4: Verify permissions
[tony@stapp01 ~]$ ls -l /tmp/xfusioncorp.sh
-rwxr-xr-x 1 root root 40 Aug 24 06:20 /tmp/xfusioncorp.sh

# Step 5: Test execution
[tony@stapp01 ~]$ /tmp/xfusioncorp.sh
```

---

## 📝 Step-by-Step Explanation

### Step 1: SSH into App Server 1

```bash
ssh tony@stapp01
```

**What it does:**
- Connects from jumphost to App Server 1 as user `tony`
- You must be on the correct server to change file permissions

---

### Step 2: Check Current Permissions

```bash
ls -l /tmp/xfusioncorp.sh
```

**Example output:**
```
-rw-r--r-- 1 root root 40 Aug 24 06:20 /tmp/xfusioncorp.sh
```

**Understanding the output:**

```
-rw-r--r-- 1 root root 40 Aug 24 06:20 /tmp/xfusioncorp.sh
│    │    │ │  │    │    │  │            │
│    │    │ │  │    │    │  │            └─ File path
│    │    │ │  │    │    │  └─ Last modified date/time
│    │    │ │  │    │    └─ File size (bytes)
│    │    │ │  │    └─ Group owner
│    │    │ │  └─ File owner
│    │    │ └─ Number of hard links
│    │    └─ Others permissions (read only)
│    └─ Group permissions (read only)
└─ Owner permissions (read + write)
```

**Detailed breakdown:**

| Component | Value | Description |
|-----------|-------|-------------|
| File Type | `-` | Regular file (not directory or link) |
| Owner Permissions | `rw-` | Read + Write (no execute) |
| Group Permissions | `r--` | Read only |
| Others Permissions | `r--` | Read only |
| Hard Links | `1` | Number of file names pointing to this data |
| Owner | `root` | User who owns the file |
| Group | `root` | Group that owns the file |
| Size | `40` | File size in bytes |
| Date/Time | `Aug 24 06:20` | Last modification timestamp |

**Problem identified:**
- ❌ No `x` (execute) permission anywhere
- Scripts need **read + execute** (rx) to run
- The shell needs to read the file AND execute it

---

### Step 3: Grant Read + Execute Permissions

```bash
sudo chmod a+rx /tmp/xfusioncorp.sh
```

**Command breakdown:**
- `sudo` - Run as root (required since file is owned by root)
- `chmod` - Change file mode (permissions)
- `a+rx` - Add read and execute for ALL users
  - `a` = all (owner + group + others)
  - `+` = add permission
  - `r` = read permission
  - `x` = execute permission

**What happens:**
- Owner gets: `rwx` (read, write, execute)
- Group gets: `r-x` (read, execute)
- Others get: `r-x` (read, execute)

**Why both `r` and `x`?**
- `r` (read) - Shell must read the script content
- `x` (execute) - System must be able to execute it
- Just `x` alone won't work for scripts!

---

### Step 4: Verify New Permissions

```bash
ls -l /tmp/xfusioncorp.sh
```

**Expected output:**
```
-rwxr-xr-x 1 root root 40 Aug 24 06:20 /tmp/xfusioncorp.sh
```

**New permissions explained:**

| User Type | Permissions | Can Do |
|-----------|-------------|--------|
| Owner (root) | `rwx` | Read, Write, Execute  |
| Group (root) | `r-x` | Read, Execute  |
| Others (all users) | `r-x` | Read, Execute  |

**Visual comparison:**

```
Before: -rw-r--r--  (not executable)
After:  -rwxr-xr-x  (executable by all)
         ↑  ↑  ↑
         │  │  └─ Others can execute
         │  └─ Group can execute
         └─ Owner can execute
```

---

### Step 5: Test Script Execution

```bash
/tmp/xfusioncorp.sh
```

**Expected behavior:**
- ✅ Script runs successfully
- ❌ No "Permission denied" error

---

## 🚀 Alternative: Single-Line Command

For faster execution (useful in KodeKloud environments):

```bash
ssh tony@stapp01 "sudo chmod a+rx /tmp/xfusioncorp.sh && ls -l /tmp/xfusioncorp.sh"
```

**What it does:**
- Connects via SSH
- Changes permissions
- Verifies changes
- All in one command!

---

## 📊 Understanding chmod Syntax

### Symbolic Mode (what we used):

```bash
chmod a+rx file    # Add read+execute for all
chmod u+x file     # Add execute for owner only
chmod g-w file     # Remove write from group
chmod o=r file     # Set others to read only
```

**Letters:**
- `u` = user (owner)
- `g` = group
- `o` = others
- `a` = all (u+g+o)

**Operators:**
- `+` = add permission
- `-` = remove permission
- `=` = set exact permission

**Permissions:**
- `r` = read (4)
- `w` = write (2)
- `x` = execute (1)

### Numeric Mode (alternative):

```bash
chmod 755 file     # rwxr-xr-x
chmod 644 file     # rw-r--r--
chmod 777 file     # rwxrwxrwx (all permissions)
```

**How to calculate:**
- Read (r) = 4
- Write (w) = 2
- Execute (x) = 1

**Example: 755**
- Owner: 7 = 4+2+1 = rwx
- Group: 5 = 4+0+1 = r-x
- Others: 5 = 4+0+1 = r-x

---

##  Verification Commands

```bash
# Check permissions
ls -l /tmp/xfusioncorp.sh

# Check if file is executable
test -x /tmp/xfusioncorp.sh && echo "Executable" || echo "Not executable"

# View permissions in numeric format
stat -c "%a %n" /tmp/xfusioncorp.sh

# Try to execute
/tmp/xfusioncorp.sh
```

---

## 🎯 Key Takeaways

1. **Scripts need `r+x`** - Both read and execute permissions are required
2. **Use `sudo`** when modifying files owned by root
3. **`chmod a+rx`** grants read+execute to all users (owner, group, others)
4. **Verify changes** with `ls -l` before testing
5. **`-rwxr-xr-x`** means the script is executable by everyone
6. **Test execution** to confirm permissions work correctly

---

## 🔗 Related Commands

```bash
# Add execute permission for all
sudo chmod a+x /path/to/script.sh

# Add read and execute for all
sudo chmod a+rx /path/to/script.sh

# Make executable for owner only
sudo chmod u+x /path/to/script.sh

# Set specific permissions (numeric)
sudo chmod 755 /path/to/script.sh

# View detailed file permissions
ls -l /path/to/script.sh

# View numeric permissions
stat -c "%a" /path/to/script.sh

# Check file type and permissions
file /path/to/script.sh

# Remove execute permission
sudo chmod a-x /path/to/script.sh

# Make file read-only for all
sudo chmod a-w /path/to/script.sh
```

---

## 🔧 Common Permission Patterns

| Pattern | Numeric | Use Case |
|---------|---------|----------|
| `-rwxr-xr-x` | 755 | Executable scripts (public) |
| `-rwx------` | 700 | Executable scripts (private) |
| `-rw-r--r--` | 644 | Regular files (readable by all) |
| `-rw-------` | 600 | Private files (owner only) |
| `-rw-rw-r--` | 664 | Shared files (group writable) |

---

## 🛠️ Troubleshooting

### Problem: "Permission denied" when running script

**Solution 1:** Add execute permission
```bash
sudo chmod +x /tmp/xfusioncorp.sh
```

**Solution 2:** Use bash explicitly
```bash
bash /tmp/xfusioncorp.sh
```

### Problem: Can execute but script doesn't work

**Check:**
- Shebang line: `#!/bin/bash` at the top
- Script syntax errors
- Required tools/commands are installed

### Problem: Need sudo to modify permissions

**Reason:** File is owned by root
**Solution:** Always use `sudo` with `chmod`

---

## 💡 Best Practices

1. **Minimum required permissions** - Don't give more access than needed
2. **755 for public scripts** - Standard for system-wide scripts
3. **700 for private scripts** - Only owner can read/execute
4. **Never 777** - Avoid giving full permissions to everyone
5. **Verify after changes** - Always check with `ls -l`

---

**Day 4 Complete!** 🎉