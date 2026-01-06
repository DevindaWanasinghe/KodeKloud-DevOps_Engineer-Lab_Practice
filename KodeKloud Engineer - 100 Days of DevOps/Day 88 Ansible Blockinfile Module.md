# Day 88: Ansible Blockinfile Module 📝

## Task Overview
Install Apache web server on all app servers and create a sample web page using Ansible's blockinfile module.

**Requirements:**
- Install httpd on all app servers
- Start and enable httpd service
- Create `/var/www/html/index.html` with specific content
- Use blockinfile module
- File owner: apache:apache
- File permissions: 0644
- No custom markers

---

## What Are We Doing and Why?

### What is blockinfile? 

**blockinfile = Insert/update text blocks in files**

```
Think of it like Track Changes in Word 

Regular file edit:
- Replace entire file ❌
- Overwrite everything ❌
- Lose other content ❌

blockinfile:
- Insert specific section ✅
- Keep other content ✅
- Mark managed section ✅
- Easy to update ✅

Like adding paragraph without affecting rest of document!
```

---

### Why Use blockinfile? 

```
Scenario: Configuration file with 500 lines

Manual approach:
1. Find correct location
2. Add your lines
3. Hope you didn't break anything ❌

blockinfile approach:
1. Ansible finds location
2. Adds your block
3. Marks it with comments
4. Updates only your section ✅

Safe! Repeatable! Reversible!
```

---

### Real-World Analogy 

```
Textbook with Sticky Notes 

Without blockinfile:
- Rewrite entire page
- Might mess up other notes ❌

With blockinfile:
- Add sticky note with your content
- Original text untouched
- Easy to update your note
- Easy to remove if needed ✅

blockinfile = Smart sticky notes!
```

---

## What We're Building

```
Apache Web Server Setup:

1. Install httpd package 
   ↓
2. Start httpd service 
   ↓
3. Enable httpd (auto-start) 
   ↓
4. Create index.html 
   ↓
5. Set content using blockinfile 
   ↓
6. Set owner: apache 
   ↓
7. Set permissions: 0644 
   ↓
Web server ready!
```

---

##  Architecture

```
Jump Host (thor)
    ├── /home/thor/ansible/
    │   ├── inventory (exists)
    │   └── playbook.yml (to create)
    └── Ansible orchestrates deployment
        ↓
    Connects to all app servers
        ↓
    ┌─────────┬─────────┬─────────┐
    ↓         ↓         ↓
App Server 1  App Server 2  App Server 3
stapp01       stapp02       stapp03
Each gets:
├── httpd installed
├── httpd running
└── /var/www/html/index.html
    ├── Content: Welcome message
    ├── Owner: apache:apache
    └── Mode: 0644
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

## 📝 Implementation Steps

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

**Should show all 3 app servers** with credentials

**If empty or missing servers, create:**
```ini
[app_servers]
stapp01 ansible_host=172.16.238.10 ansible_user=tony ansible_ssh_pass=Ir0nM@n
stapp02 ansible_host=172.16.238.11 ansible_user=steve ansible_ssh_pass=Am3ric@
stapp03 ansible_host=172.16.238.12 ansible_user=banner ansible_ssh_pass=BigGr33n
```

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
- name: Install and Setup HTTPD on App Servers
  hosts: all
  serial: 1
  become: yes
  tasks:
    - name: Install httpd package
      yum:
        name: httpd
        state: present
    
    - name: Start httpd service
      service:
        name: httpd
        state: started
        enabled: yes
    
    - name: Create index.html with specific content
      blockinfile:
        path: /var/www/html/index.html
        create: yes
        owner: apache
        group: apache
        mode: '0644'
        block: |
          Welcome to XfusionCorp!
          This is Nautilus sample file, created using Ansible!
          Please do not modify this file manually!
```

---

## 🔍 Understanding the Playbook

### Complete Playbook Structure

```yaml
---
- name: Install and Setup HTTPD on App Servers
  hosts: all
  serial: 1
  become: yes
  tasks:
    ...
```

---

### Play Configuration

#### Line 1: YAML Start

```yaml
---
```

**YAML document marker** 

---

#### Line 2: Play Name

```yaml
- name: Install and Setup HTTPD on App Servers
```

**Descriptive name for what play does**

---

#### Line 3: Target Hosts

```yaml
  hosts: all
```

**What it means:**
```
hosts: all = All servers in inventory
Targets: stapp01, stapp02, stapp03

Alternative targets:
- hosts: app_servers (group name)
- hosts: stapp01 (specific server)
```

---

#### Line 4: Serial Execution

```yaml
  serial: 1
```

**⚠️ CRITICAL for this task!**

**What it does:**
```
serial: 1 = Process one server at a time
Prevents memory issues
Avoids timeout errors

Without it:
All 3 servers install simultaneously
May run out of RAM ❌
Error: rc=137 (OOM killer) ❌

With it:
Server 1 completes ✅
Then Server 2 ✅
Then Server 3 ✅
```

---

#### Line 5: Privilege Escalation

```yaml
  become: yes
```

**Why needed:**
```
become: yes = Use sudo
Required for:
- Installing packages (yum) ✅
- Starting services ✅
- Creating system files ✅
- Setting ownership ✅
```

---

### Task 1: Install httpd

```yaml
    - name: Install httpd package
      yum:
        name: httpd
        state: present
```

---

#### yum Module

```yaml
      yum:
```

**What it is:**
```
yum = Package manager for RHEL/CentOS
Like apt for Ubuntu
Installs software from repositories
```

---

#### name Parameter

```yaml
        name: httpd
```

**What it means:**
```
name: httpd = Apache web server package
httpd = HTTP Daemon

Other examples:
- name: nginx (different web server)
- name: git (version control)
- name: vim (text editor)
```

---

#### state Parameter

```yaml
        state: present
```

**What it means:**
```
state: present = Ensure installed
If not installed: Install it ✅
If already installed: Do nothing ✅

Other states:
- state: latest (install + update)
- state: absent (remove)
```

---

### Task 2: Start httpd Service

```yaml
    - name: Start httpd service
      service:
        name: httpd
        state: started
        enabled: yes
```

---

#### service Module

```yaml
      service:
```

**What it is:**
```
service = Manages system services
Controls start/stop/restart
Handles service enablement
```

---

#### state: started

```yaml
        state: started
```

**What it means:**
```
state: started = Ensure service running
If stopped: Start it ✅
If running: Do nothing ✅

Web server must be running to serve pages!
```

---

#### enabled: yes

```yaml
        enabled: yes
```

**What it means:**
```
enabled: yes = Auto-start on boot
Server restarts? Service starts automatically ✅

Without it:
Server restarts → Service stopped ❌
Must manually start ❌

With it:
Server restarts → Service starts automatically ✅
```

---

### Task 3: Create index.html

```yaml
    - name: Create index.html with specific content
      blockinfile:
        path: /var/www/html/index.html
        create: yes
        owner: apache
        group: apache
        mode: '0644'
        block: |
          Welcome to XfusionCorp!
          This is Nautilus sample file, created using Ansible!
          Please do not modify this file manually!
```

---

#### blockinfile Module

```yaml
      blockinfile:
```

**What it is:**
```
blockinfile = Insert/update text blocks
Adds content between markers
Idempotent (safe to rerun)
Preserves other content
```

---

#### path Parameter

```yaml
        path: /var/www/html/index.html
```

**What it is:**
```
path: = File location
/var/www/html/index.html = Apache default page

Apache serves files from:
/var/www/html/ = Document root
index.html = Default page
```

---

#### create Parameter

```yaml
        create: yes
```

**What it means:**
```
create: yes = Create file if doesn't exist
If exists: Update it ✅
If doesn't exist: Create it ✅

Without it:
File doesn't exist → Task fails ❌
```

---

#### owner Parameter

```yaml
        owner: apache
```

**What it means:**
```
owner: apache = File owned by apache user
Apache process runs as 'apache' user
Must own files it serves

Who is apache:
System user created when httpd installed
Web server runs under this account
Security: Limited permissions
```

---

#### group Parameter

```yaml
        group: apache
```

**What it means:**
```
group: apache = File group is apache
Works with owner for permissions
apache:apache = user:group format
```

---

#### mode Parameter

```yaml
        mode: '0644'
```

**What it means:**
```
mode: '0644' = File permissions

Permission breakdown:
0644
│││└ Others: read (4)
││└─ Group: read (4)
│└── Owner: read+write (6=4+2)
└─── Special: none (0)

In practice:
Owner (apache): Read + Write ✅
Group (apache): Read only ✅
Others (everyone): Read only ✅

Perfect for web pages! 🌐
```

---

#### block Parameter

```yaml
        block: |
          Welcome to XfusionCorp!
          This is Nautilus sample file, created using Ansible!
          Please do not modify this file manually!
```

**Understanding the block:**

---

##### The Pipe Symbol |

```yaml
block: |
```

**What | means:**
```
| = Literal block scalar (YAML term)
Preserves line breaks
Preserves exact formatting
Everything indented after it is the block
```

---

##### Block Content

```
Welcome to XfusionCorp!
This is Nautilus sample file, created using Ansible!
Please do not modify this file manually!
```

**⚠️ Must be exact text!**

**Result in file:**
```html
# BEGIN ANSIBLE MANAGED BLOCK
Welcome to XfusionCorp!
This is Nautilus sample file, created using Ansible!
Please do not modify this file manually!
# END ANSIBLE MANAGED BLOCK
```

**Ansible adds markers automatically!**

---

### What blockinfile Creates

**Actual file content:**
```
# BEGIN ANSIBLE MANAGED BLOCK
Welcome to XfusionCorp!
This is Nautilus sample file, created using Ansible!
Please do not modify this file manually!
# END ANSIBLE MANAGED BLOCK
```

**Markers:**
- `# BEGIN ANSIBLE MANAGED BLOCK` = Start marker
- `# END ANSIBLE MANAGED BLOCK` = End marker
- Ansible knows what it manages
- Can update just this section
- Won't affect other content

---

### Step 6: Save Playbook 💾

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

### Step 7: Verify Playbook Syntax 🔍

```bash
ansible-playbook playbook.yml --syntax-check
```

**Expected:**
```
playbook: playbook.yml
```

**No errors = Good!** ✅

---

### Step 8: Run Playbook 🚀

```bash
ansible-playbook -i inventory playbook.yml
```

**⚠️ This is the exact validation command!**

---

**Expected output:**
```
PLAY [Install and Setup HTTPD on App Servers] **********************************

TASK [Gathering Facts] *********************************************************
ok: [stapp01]

TASK [Install httpd package] ***************************************************
changed: [stapp01]

TASK [Start httpd service] *****************************************************
changed: [stapp01]

TASK [Create index.html with specific content] *********************************
changed: [stapp01]

TASK [Gathering Facts] *********************************************************
ok: [stapp02]

TASK [Install httpd package] ***************************************************
changed: [stapp02]

TASK [Start httpd service] *****************************************************
changed: [stapp02]

TASK [Create index.html with specific content] *********************************
changed: [stapp02]

TASK [Gathering Facts] *********************************************************
ok: [stapp03]

TASK [Install httpd package] ***************************************************
changed: [stapp03]

TASK [Start httpd service] *****************************************************
changed: [stapp03]

TASK [Create index.html with specific content] *********************************
changed: [stapp03]

PLAY RECAP *********************************************************************
stapp01                    : ok=4    changed=3    unreachable=0    failed=0
stapp02                    : ok=4    changed=3    unreachable=0    failed=0
stapp03                    : ok=4    changed=3    unreachable=0    failed=0
```

**Perfect: All 3 servers successful!** ✅✅✅

---

## 🔍 Understanding serial: 1

### Without serial (Default)

```
All servers simultaneously:
[stapp01] Installing httpd...
[stapp02] Installing httpd...
[stapp03] Installing httpd...

Problem:
- High memory usage across all
- May exceed RAM limits ❌
- Error: rc=137 (OOM killer) ❌
```

---

### With serial: 1

```
One server at a time:
[stapp01] Installing httpd... ✅ Done
Then:
[stapp02] Installing httpd... ✅ Done
Then:
[stapp03] Installing httpd... ✅ Done

Benefits:
- Lower memory usage ✅
- More reliable ✅
- Prevents timeouts ✅
```

---

## ✅ Verification

### Test 1: Check File Exists 📄

```bash
ansible all -i inventory -m shell -a "ls -l /var/www/html/index.html" -b
```

**Expected for all 3:**
```
-rw-r--r-- 1 apache apache XXX Dec 20 10:30 /var/www/html/index.html
```

**Verify:**
- ✅ Owner: apache
- ✅ Group: apache  
- ✅ Permissions: -rw-r--r-- (0644)

---

### Test 2: Check File Content 📝

```bash
ansible all -i inventory -m shell -a "cat /var/www/html/index.html" -b
```

**Expected for all 3:**
```
# BEGIN ANSIBLE MANAGED BLOCK
Welcome to XfusionCorp!
This is Nautilus sample file, created using Ansible!
Please do not modify this file manually!
# END ANSIBLE MANAGED BLOCK
```

---

### Test 3: Check httpd Running 🚀

```bash
ansible all -i inventory -m shell -a "systemctl status httpd" -b
```

**Should show:** `active (running)` for all 3

---

### Test 4: Test Web Server 🌐

```bash
ansible all -i inventory -m shell -a "curl localhost" -b
```

**Should show welcome message from all 3**

---

## 📊 Complete Workflow

```
1. Navigate to /home/thor/ansible/
   ↓
2. Check inventory exists
   ↓
3. Test connectivity (ping)
   ↓
4. Create playbook.yml
   ↓
5. Add serial: 1 (memory safety)
   ↓
6. Task 1: Install httpd
   ↓
7. Task 2: Start + enable httpd
   ↓
8. Task 3: Create index.html (blockinfile)
   ↓
9. Set owner: apache:apache
   ↓
10. Set mode: 0644
   ↓
11. Save playbook
   ↓
12. Check syntax
   ↓
13. Run playbook
   ↓
14. Verify all 3 servers: ok=4, changed=3
   ↓
15. Test file exists
   ↓
16. Test content correct
   ↓
17. Test web server responding
   ↓
✅ Web servers deployed!
```

---

## 🔗 Related Commands

```bash
# Playbook operations
ansible-playbook -i inventory playbook.yml              # Run playbook
ansible-playbook -i inventory playbook.yml --check      # Dry run
ansible-playbook -i inventory playbook.yml -v           # Verbose
ansible-playbook playbook.yml --syntax-check            # Check syntax

# Service operations
ansible all -i inventory -m shell -a "systemctl status httpd" -b      # Check status
ansible all -i inventory -m shell -a "systemctl restart httpd" -b     # Restart
ansible all -i inventory -m shell -a "systemctl stop httpd" -b        # Stop

# File operations
ansible all -i inventory -m shell -a "cat /var/www/html/index.html" -b          # View content
ansible all -i inventory -m shell -a "ls -l /var/www/html/index.html" -b        # Check permissions
ansible all -i inventory -m shell -a "stat /var/www/html/index.html" -b         # Full file info

# Web testing
ansible all -i inventory -m shell -a "curl -I localhost" -b                     # HTTP headers
ansible all -i inventory -m shell -a "curl localhost" -b                        # Full response
```

---

## 🛠️ Troubleshooting

### Issue: rc=137 (Out of Memory)

**Error:** `MODULE FAILURE... rc=137`

**Cause:** Multiple servers installing simultaneously

**Fix:** Add `serial: 1` to playbook

```yaml
# ✅ Correct
- hosts: all
  serial: 1  ← Add this!
  become: yes

# ❌ Causes memory issues
- hosts: all
  # Missing serial
  become: yes
```

---

### Issue: Permission denied

**Error:** Can't write to `/var/www/html/`

**Fix:** Ensure `become: yes` present

```yaml
# ✅ Correct
- hosts: all
  become: yes  ← Must have!
  
# ❌ Will fail
- hosts: all
  # Missing become
```

---

### Issue: httpd won't start

**Check if already running:**
```bash
ansible all -i inventory -m shell -a "systemctl status httpd" -b
```

**Check for errors:**
```bash
ansible all -i inventory -m shell -a "journalctl -u httpd -n 20" -b
```

---

### Issue: Wrong file ownership

**Check current ownership:**
```bash
ansible all -i inventory -m shell -a "ls -l /var/www/html/index.html" -b
```

**Fix if wrong:**
```bash
ansible all -i inventory -m shell -a "chown apache:apache /var/www/html/index.html" -b
```

---

## 💡 Best Practices

### 1. Use serial for Resource-Intensive Tasks

```yaml
# ✅ Good - prevents memory issues
- hosts: all
  serial: 1
  tasks:
    - yum: name=httpd...

# ⚠️ May cause issues with many servers
- hosts: all
  tasks:
    - yum: name=httpd...
```

---

### 2. Always Enable Services

```yaml
# ✅ Good - auto-starts on boot
service:
  name: httpd
  state: started
  enabled: yes

# ❌ Bad - won't survive reboot
service:
  name: httpd
  state: started
  # Missing enabled
```

---

### 3. Set File Permissions Explicitly

```yaml
# ✅ Good - explicit mode
blockinfile:
  path: /path/to/file
  mode: '0644'

# ⚠️ Less secure - default mode
blockinfile:
  path: /path/to/file
  # No mode specified
```

---

### 4. Use create: yes for New Files

```yaml
# ✅ Good - creates if missing
blockinfile:
  path: /var/www/html/index.html
  create: yes

# ❌ Bad - fails if file doesn't exist
blockinfile:
  path: /var/www/html/index.html
  # No create parameter
```

---

## 🎯 Key Takeaways

1. **blockinfile** inserts managed text blocks 📝
2. **serial: 1** prevents memory issues ⚡
3. **become: yes** required for system tasks 👑
4. **enabled: yes** makes service persistent 🔄
5. **create: yes** creates file if missing ✅
6. **owner/group** control file ownership 👤
7. **mode: '0644'** sets permissions 🔐
8. **Markers** added automatically by Ansible 🏷️
9. **Idempotent** safe to run multiple times ♻️
10. **Web server** ready to serve pages! 🌐

---

**Day 88 Complete!** 🎉✨

**Remember:** blockinfile is perfect for managing specific sections of configuration files - Ansible marks your block and can update just that section without affecting the rest of the file!