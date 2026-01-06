# Day 91: Ansible Lineinfile Module 📝

## Task Overview
Install Apache web server and create a web page using Ansible's lineinfile module to insert content at the top of the file.

**Requirements:**
- Install httpd on all app servers
- Start and enable httpd service
- Create `/var/www/html/index.html` with initial content
- Use lineinfile to add line at the TOP of file
- File owner: apache:apache
- File permissions: 0655

---

## What Are We Doing and Why?

### What is lineinfile? 

**lineinfile = Add/modify/remove single line in file**

```
Think of it like Find & Replace in Word 

Regular file edit:
- Replace entire file ❌
- Manual editing ❌
- Overwrite everything ❌

lineinfile:
- Find specific line ✅
- Add new line ✅
- Modify existing line ✅
- Remove line ✅
- Surgical precision! ✅

Like editing one sentence without rewriting entire document!
```

---

### Why Use lineinfile? 

```
Scenario: Configuration file with 500 lines

Need: Add one line at the top

Manual approach:
1. Open file
2. Go to top
3. Insert line
4. Save
5. Hope you didn't break anything ❌

lineinfile approach:
1. Ansible finds file
2. Inserts line at top
3. Preserves rest of file
4. Idempotent (safe to rerun) ✅

Automation + Safety!
```

---

### Real-World Analogy 

```
Library Book with Bookmark 

Without lineinfile:
- Rewrite entire book to add dedication
- Might mess up other pages ❌
- Time-consuming ❌

With lineinfile:
- Add dedication page at front
- All other pages stay the same ✅
- Quick and safe ✅

lineinfile = Smart page insertion!
```

---

## Architecture

```
Jump Host (thor)
    ├── /home/thor/ansible/
    │   ├── inventory (exists)
    │   └── playbook.yml (to create)
    └── Runs Ansible
        ↓
    Connects to all app servers
        ↓
    ┌─────────┬─────────┬─────────┐
    ↓         ↓         ↓
App Server 1  App Server 2  App Server 3
stapp01       stapp02       stapp03

Each gets:
├── httpd installed & running
└── /var/www/html/index.html
    ├── Line 1: "Welcome to xFusionCorp Industries!"
    ├── Line 2: "This is a Nautilus sample file, created using Ansible!"
    ├── Owner: apache:apache
    └── Mode: 0655
```

---

## Server Information

| Server | IP Address | Hostname | Username | Password |
|--------|-----------|----------|----------|----------|
| Jump Host | Dynamic | jump_host | thor | mjolnir123 |
| App Server 1 | 172.16.238.10 | stapp01 | tony | Ir0nM@n |
| App Server 2 | 172.16.238.11 | stapp02 | steve | Am3ric@ |
| App Server 3 | 172.16.238.12 | stapp03 | banner | BigGr33n |

---

## Implementation Steps

### Step 1: Navigate to Ansible Directory 

```bash
cd /home/thor/ansible/
```

**Verify location:**
```bash
pwd
# Output: /home/thor/ansible
```

---

### Step 2: Check Existing Inventory 

```bash
cat inventory
```

**Should show all 3 app servers**

---

### Step 3: Test Connectivity 

```bash
ansible all -i inventory -m ping
```

**All 3 should show SUCCESS** 

---

### Step 4: Create Playbook File 

```bash
vi playbook.yml
```

**Or:**
```bash
nano playbook.yml
```

---

### Step 5: Write Playbook Content 

**Type exactly:**

```yaml
---
- name: Setup Httpd and Index file on App Servers
  hosts: all
  become: yes
  tasks:
    - name: Install httpd server
      yum:
        name: httpd
        state: present
    
    - name: Start httpd service
      service:
        name: httpd
        state: started
        enabled: yes
    
    - name: Create index.html with initial content
      copy:
        content: "This is a Nautilus sample file, created using Ansible!"
        dest: /var/www/html/index.html
        owner: apache
        group: apache
        mode: '0655'
    
    - name: Add a line at the top of index.html
      lineinfile:
        path: /var/www/html/index.html
        line: "Welcome to xFusionCorp Industries!"
        insertbefore: BOF
        owner: apache
        group: apache
        mode: '0655'
```

**CRITICAL: Exact spacing (2 spaces per level)!**

---

## Understanding the Playbook

### Play Configuration

```yaml
---
- name: Setup Httpd and Index file on App Servers
  hosts: all
  become: yes
```

**hosts: all** = All servers in inventory

**become: yes** = Use sudo (required for httpd and /var/www/)

---

### Task 1: Install httpd

```yaml
    - name: Install httpd server
      yum:
        name: httpd
        state: present
```

**Same as previous days** - installs Apache web server

---

### Task 2: Start httpd Service

```yaml
    - name: Start httpd service
      service:
        name: httpd
        state: started
        enabled: yes
```

**state: started** = Running now

**enabled: yes** = Auto-start on boot

---

### Task 3: Create Initial File

```yaml
    - name: Create index.html with initial content
      copy:
        content: "This is a Nautilus sample file, created using Ansible!"
        dest: /var/www/html/index.html
        owner: apache
        group: apache
        mode: '0655'
```

---

#### copy Module with content

```yaml
      copy:
        content: "..."
```

**What it does:**
```
copy module with content parameter
Creates file with specified text
Alternative to creating file separately

vs copy with src:
- src: Copy existing file
- content: Create with text 
```

---

#### content Parameter

```yaml
        content: "This is a Nautilus sample file, created using Ansible!"
```

**Initial file content** - will be line 2 after lineinfile adds line 1

---

#### dest Parameter

```yaml
        dest: /var/www/html/index.html
```

**Where to create file** - Apache's default document root

---

#### owner and group

```yaml
        owner: apache
        group: apache
```

**File ownership** - apache user and group (required for httpd to serve)

---

#### mode: '0655'

```yaml
        mode: '0655'
```

**File permissions:**
```
0655
│││└ Others: read+execute (5 = 4+1)
││└─ Group: read+execute (5 = 4+1)
│└── Owner: read+write+execute (6 = 4+2)
└─── Special: none (0)

Breakdown:
- Owner (apache): rw- (6) = read + write
- Group (apache): r-x (5) = read + execute
- Others (everyone): r-x (5) = read + execute

Note: Execute on file allows reading through web server
```

---

### Task 4: Add Line at Top (lineinfile)

```yaml
    - name: Add a line at the top of index.html
      lineinfile:
        path: /var/www/html/index.html
        line: "Welcome to xFusionCorp Industries!"
        insertbefore: BOF
        owner: apache
        group: apache
        mode: '0655'
```

**CRITICAL TASK - Uses lineinfile module!**

---

#### lineinfile Module

```yaml
      lineinfile:
```

**What it is:**
```
lineinfile = Line-by-line file editor
Ensures specific line exists/absent
Can insert at specific position
Idempotent (safe to rerun)

Use cases:
- Add configuration line
- Insert at top/bottom
- Replace existing line
- Remove line
- Ensure line exists
```

---

#### path Parameter

```yaml
        path: /var/www/html/index.html
```

**File to modify** (must exist!)

---

#### line Parameter

```yaml
        line: "Welcome to xFusionCorp Industries!"
```

**Text to add:**
```
line: = Exact text to insert
Must match exactly
No quotes in final file

Final file will contain:
Welcome to xFusionCorp Industries!
(without quotes)
```

---

#### insertbefore: BOF

```yaml
        insertbefore: BOF
```

**CRITICAL PARAMETER!**

**What BOF means:**
```
BOF = Beginning Of File
Special keyword in Ansible
Inserts line at very top
Before first existing line

Without this:
- Line added at end ❌
- Or based on other rules ❌

With BOF:
- Line guaranteed at top ✅
- Task requirement met! ✅
```

**Other insert options:**
```
insertbefore: BOF  ← Insert at top (our task)
insertafter: EOF   ← Insert at end
insertbefore: "pattern"  ← Insert before matching line
insertafter: "pattern"   ← Insert after matching line
```

---

#### owner, group, mode

```yaml
        owner: apache
        group: apache
        mode: '0655'
```

**Preserve file attributes:**
```
lineinfile can reset permissions!
Always specify:
- owner ✅
- group ✅
- mode ✅

Ensures file stays correct after modification
```

---

### Complete File Creation Flow

```
Step 1: copy module creates file
Content: "This is a Nautilus sample file, created using Ansible!"

File looks like:
────────────────────────────
This is a Nautilus sample file, created using Ansible!
────────────────────────────

Step 2: lineinfile adds line at top (insertbefore: BOF)
Line: "Welcome to xFusionCorp Industries!"

File now looks like:
────────────────────────────
Welcome to xFusionCorp Industries!
This is a Nautilus sample file, created using Ansible!
────────────────────────────

Perfect! ✅
```

---

### Step 6: Save Playbook 

**If using vi:**
```
1. Press Esc
2. Type :wq
3. Press Enter
```

**If using nano:**
```
1. Press Ctrl+X
2. Press Y
3. Press Enter
```

---

### Step 7: Verify Playbook Syntax 

```bash
ansible-playbook playbook.yml --syntax-check
```

**Expected:**
```
playbook: playbook.yml
```

**No errors = Good!** 

---

### Step 8: Run Playbook 

```bash
ansible-playbook -i inventory playbook.yml
```

**Expected output:**
```
PLAY [Setup Httpd and Index file on App Servers] *******************************

TASK [Gathering Facts] *********************************************************
ok: [stapp01]
ok: [stapp02]
ok: [stapp03]

TASK [Install httpd server] ****************************************************
changed: [stapp01]
changed: [stapp02]
changed: [stapp03]

TASK [Start httpd service] *****************************************************
changed: [stapp01]
changed: [stapp02]
changed: [stapp03]

TASK [Create index.html with initial content] **********************************
changed: [stapp01]
changed: [stapp02]
changed: [stapp03]

TASK [Add a line at the top of index.html] *************************************
changed: [stapp01]
changed: [stapp02]
changed: [stapp03]

PLAY RECAP *********************************************************************
stapp01                    : ok=5    changed=4    unreachable=0    failed=0
stapp02                    : ok=5    changed=4    unreachable=0    failed=0
stapp03                    : ok=5    changed=4    unreachable=0    failed=0
```

**Perfect:**
- ✅ All 3 servers: ok=5, changed=4
- ✅ All 3 servers: failed=0

---

## ✅ Verification

### Test 1: Check File Exists 

```bash
ansible all -i inventory -m shell -a "ls -l /var/www/html/index.html" -b
```

**Expected for all 3:**
```
-rw-r-xr-x 1 apache apache XXX Dec 20 10:30 /var/www/html/index.html
```

**Verify permissions:** `-rw-r-xr-x` = 0655 ✅

---

### Test 2: Check File Content 

```bash
ansible all -i inventory -m shell -a "cat /var/www/html/index.html" -b
```

**Expected for all 3:**
```
Welcome to xFusionCorp Industries!
This is a Nautilus sample file, created using Ansible!
```

**⚠️ Order matters!**
- Line 1: "Welcome to xFusionCorp Industries!" ✅
- Line 2: "This is a Nautilus sample file..." ✅

---

### Test 3: Check File Ownership 👤

```bash
ansible all -i inventory -m shell -a "stat -c '%U:%G' /var/www/html/index.html" -b
```

**Expected for all 3:**
```
apache:apache
```

---

### Test 4: Check httpd Running 

```bash
ansible all -i inventory -m shell -a "systemctl status httpd" -b
```

**Should show:** `active (running)` for all 3

---

### Test 5: Test Web Server 

```bash
ansible all -i inventory -m shell -a "curl http://localhost" -b
```

**Expected:**
```
Welcome to xFusionCorp Industries!
This is a Nautilus sample file, created using Ansible!
```

**Web server serving content!** ✅

---

## 📊 Complete Workflow

```
1. Navigate to /home/thor/ansible/
   ↓
2. Check inventory exists
   ↓
3. Test connectivity
   ↓
4. Create playbook.yml
   ↓
5. Task 1: Install httpd (yum)
   ↓
6. Task 2: Start httpd (service)
   ↓
7. Task 3: Create file with content (copy)
   ↓
8. Task 4: Add line at top (lineinfile + BOF)
   ↓
9. Save playbook
   ↓
10. Check syntax
   ↓
11. Run playbook
   ↓
12. Verify file exists
   ↓
13. Verify content order correct
   ↓
14. Verify ownership apache:apache
   ↓
15. Verify permissions 0655
   ↓
16. Test web server response
   ↓
✅ Web page deployed with lineinfile!
```

---

## 🔗 Related Commands

```bash
# Playbook operations
ansible-playbook -i inventory playbook.yml              # Run playbook
ansible-playbook -i inventory playbook.yml -v           # Verbose
ansible-playbook playbook.yml --syntax-check            # Check syntax

# File operations
ansible all -i inventory -m shell -a "cat /var/www/html/index.html" -b           # View content
ansible all -i inventory -m shell -a "head -1 /var/www/html/index.html" -b       # First line only
ansible all -i inventory -m shell -a "wc -l /var/www/html/index.html" -b         # Count lines
ansible all -i inventory -m shell -a "stat /var/www/html/index.html" -b          # Full file info

# Web testing
ansible all -i inventory -m shell -a "curl http://localhost" -b                  # Test locally
ansible all -i inventory -m shell -a "curl -I http://localhost" -b               # Headers only

# Service operations
ansible all -i inventory -m shell -a "systemctl status httpd" -b                 # Check status
ansible all -i inventory -m shell -a "systemctl restart httpd" -b                # Restart
```

---

## 🛠️ Troubleshooting

### Issue: Line added at end instead of top

**Cause:** Missing `insertbefore: BOF`

**Fix:**
```yaml
# ❌ Wrong - line at end
lineinfile:
  path: /path/to/file
  line: "text"
  # Missing insertbefore

# ✅ Correct - line at top
lineinfile:
  path: /path/to/file
  line: "text"
  insertbefore: BOF
```

---

### Issue: File permissions wrong

**Cause:** Missing owner/group/mode in lineinfile task

**Fix:**
```yaml
# ⚠️ Incomplete - permissions may reset
lineinfile:
  path: /path/to/file
  line: "text"
  # Missing owner/group/mode

# ✅ Complete - preserves permissions
lineinfile:
  path: /path/to/file
  line: "text"
  owner: apache
  group: apache
  mode: '0655'
```

---

### Issue: File not found

**Error:** `Destination /var/www/html/index.html does not exist`

**Cause:** lineinfile runs before copy

**Fix:** Ensure task order correct (copy before lineinfile)

---

### Issue: Duplicate lines

**Symptom:** Line appears multiple times

**Cause:** Running playbook multiple times without idempotency

**Solution:** lineinfile is idempotent by default - checks if line exists

```yaml
# Default behavior (good):
lineinfile:
  path: file
  line: "text"
  # Only adds if not present ✅

# Force add every time (bad):
lineinfile:
  path: file
  line: "text"
  state: present
  insertbefore: BOF
  # Still idempotent with BOF ✅
```

---

## 💡 Best Practices

### 1. Use insertbefore/insertafter for Position

```yaml
# ✅ Good - explicit position
insertbefore: BOF  # At top
insertafter: EOF   # At end

# ⚠️ Unclear - default position
# No insert parameter
# Adds at end or replaces
```

---

### 2. Always Set File Attributes

```yaml
# ✅ Good - preserves attributes
lineinfile:
  path: file
  line: "text"
  owner: apache
  group: apache
  mode: '0655'

# ❌ Bad - may reset to defaults
lineinfile:
  path: file
  line: "text"
  # Missing attributes
```

---

### 3. Create File Before lineinfile

```yaml
# ✅ Good - create then modify
- copy: ...         # Creates file
- lineinfile: ...   # Modifies file

# ❌ Bad - modify non-existent
- lineinfile: ...   # File doesn't exist!
```

---

### 4. Use Quotes for Special Characters

```yaml
# ✅ Good - quoted
line: "Welcome to xFusionCorp Industries!"

# ⚠️ May fail with special chars
line: Welcome to xFusionCorp Industries!
```

---

## 🎯 lineinfile Parameters Reference

| Parameter | Purpose | Example |
|-----------|---------|---------|
| path | File to modify | `/var/www/html/index.html` |
| line | Text to add/ensure | `"Welcome message"` |
| insertbefore | Insert before pattern/BOF | `BOF` (top of file) |
| insertafter | Insert after pattern/EOF | `EOF` (end of file) |
| regexp | Pattern to find/replace | `^ServerName` |
| state | present/absent | `present` (add), `absent` (remove) |
| owner | File owner | `apache` |
| group | File group | `apache` |
| mode | File permissions | `'0655'` |
| create | Create if doesn't exist | `yes`/`no` |
| backup | Backup before modify | `yes`/`no` |

---

## 🎯 Key Takeaways

1. **lineinfile** = Single line editor 📝
2. **insertbefore: BOF** = Insert at top 🔝
3. **insertafter: EOF** = Insert at end 🔚
4. **Always set** owner/group/mode 🔐
5. **Create file first** then lineinfile ✅
6. **Idempotent** safe to rerun ♻️
7. **copy with content** creates inline text 📄
8. **Mode 0655** = rw-r-xr-x permissions 🔒
9. **apache:apache** required for httpd 👤
10. **BOF** = Beginning Of File! 🎯

---

**Day 91 Complete!** 🎉✨

**Remember:** lineinfile is perfect for adding specific lines to files without rewriting the entire file. Use `insertbefore: BOF` to guarantee your line appears at the top - essential for headers, warnings, or welcome messages!