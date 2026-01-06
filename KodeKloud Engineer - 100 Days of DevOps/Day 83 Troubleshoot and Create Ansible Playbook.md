# Day 83: Troubleshoot and Create Ansible Playbook 🔧

## Task Overview
Fix an existing Ansible inventory and create a playbook to create a file on App Server 2.

**Requirements:**
- Fix inventory: `/home/thor/ansible/inventory`
- Target: App Server 2 (stapp02)
- Create playbook: `/home/thor/ansible/playbook.yml`
- Task: Create empty file `/tmp/file.txt` on stapp02

---

## What Are We Doing and Why?

### What is a Playbook? 

**Playbook = Instruction manual for Ansible**

```
Think of it like a recipe book 

Recipe (Playbook):
1. Preheat oven to 350°F
2. Mix flour and sugar
3. Bake for 30 minutes

Ansible Playbook:
1. Connect to server
2. Create file
3. Set permissions

Follow steps → Get result! 
```

---

### Why Use Playbooks? 

```
Without Ansible:
Server 1: SSH, create file 
Server 2: SSH, create file 
Server 3: SSH, create file 
...
Server 100: SSH, create file 
= 100 times manual work! 

With Ansible Playbook:
Write once: "Create file"
Run once: All 100 servers done! 
= Automation magic!
```

---

### Real-World Analogy

```
School Announcements 

Without playbook (manual):
Go to Class 1: Make announcement
Go to Class 2: Make announcement
Go to Class 3: Make announcement
= Slow, tiring, error-prone ❌

With playbook (automated):
PA System: One announcement
All classes hear simultaneously
= Fast, consistent, reliable ✅

Ansible playbook = PA system for servers!
```

---

## Architecture

```
Jump Host (thor)
    ├── /home/thor/ansible/
    │   ├── inventory (needs fixing)
    │   └── playbook.yml (to create)
    └── Ansible installed
        ↓
    Reads inventory
        ↓
    Executes playbook on:
        ↓
App Server 2 (stapp02)
    ├── IP: 172.16.238.11
    ├── User: steve
    ├── Password: Am3ric@
    └── Creates: /tmp/file.txt
```

---

## Server Information

| Server | IP Address | Hostname | Username | Password |
|--------|-----------|----------|----------|----------|
| Jump Host | Dynamic | jump_host | thor | mjolnir123 |
| App Server 2 | 172.16.238.11 | stapp02 | steve | Am3ric@ |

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

**Expected current content:**
```ini
stapp02 ansible_host=172.16.238.11 ansible_user=steve ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

**Problem identified:** Missing password! 

---

## 🔍 Understanding the Issue

### Current Inventory (Broken)

```ini
stapp02 ansible_host=172.16.238.11 ansible_user=steve ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

**What's missing:**
```
❌ No password specified
❌ Ansible will ask for password
❌ Playbook will fail without -k flag
```

---

### Why It Needs Fixing

```
Without password in inventory:
ansible-playbook -i inventory playbook.yml
↓
Asks: "SSH password:"
↓
Waits for user input ⌨️
↓
Task says: "without any additional arguments"
↓
FAILS! ❌

With password in inventory:
ansible-playbook -i inventory playbook.yml
↓
Reads password from inventory
↓
Connects automatically ✅
↓
SUCCESS! ✅
```

---

### Step 3: Fix Inventory File 

**Open inventory:**
```bash
vi inventory
```

**Or:**
```bash
nano inventory
```

---

**Current line:**
```ini
stapp02 ansible_host=172.16.238.11 ansible_user=steve ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

**Change to:**
```ini
stapp02 ansible_host=172.16.238.11 ansible_user=steve ansible_password=Am3ric@ ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

**What we added:**
```
ansible_password=Am3ric@
```

**⚠️ Add after `ansible_user=steve` and before `ansible_ssh_common_args`**

---

### Understanding Each Parameter

```ini
stapp02 ansible_host=172.16.238.11 ansible_user=steve ansible_password=Am3ric@ ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

---

#### Part 1: stapp02

```
Inventory hostname
Nickname for server
Used in playbooks ✅
```

---

#### Part 2: ansible_host=172.16.238.11

```
Real IP address
Where Ansible connects
App Server 2 IP ✅
```

---
s
#### Part 3: ansible_user=steve

```
SSH username
Who to log in as
From infrastructure table ✅
```

---

#### Part 4: ansible_password=Am3ric@

```
SSH password
Authentication credential
Enables automatic login ✅

⚠️ Password details:
Am3ric@
│││││││
│││││││ @ symbol
││││││c (lowercase)
│││││i (lowercase)
││││r (lowercase)
│││e (lowercase)
││m (lowercase)
│capital A

Must be exact!
```

---

#### Part 5: ansible_ssh_common_args

```
ansible_ssh_common_args='-o StrictHostKeyChecking=no'

Additional SSH options
-o = Option flag
StrictHostKeyChecking=no = Don't verify host key

Prevents: "Are you sure (yes/no)?" prompt
Auto-accepts connection ✅
```

---

### Step 4: Save Inventory File 💾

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

### Step 5: Verify Inventory Fixed ✅

```bash
cat inventory
```

**Should show:**
```ini
stapp02 ansible_host=172.16.238.11 ansible_user=steve ansible_password=Am3ric@ ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

**Verify:**
- ✅ `ansible_password=Am3ric@` present
- ✅ All on one line
- ✅ Spaces between parameters

---

### Step 6: Test Inventory Connection 🧪

```bash
ansible stapp02 -i inventory -m ping
```

**Expected output:**
```
stapp02 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

**SUCCESS means:** Inventory fixed! ✅

---

### Step 7: Create Playbook File 📝

```bash
vi playbook.yml
```

**Or:**
```bash
nano playbook.yml
```

---

### Step 8: Write Playbook Content ✍️

**Type exactly:**

```yaml
---
- name: Create a file on App Server 2
  hosts: stapp02
  become: yes
  tasks:
    - name: Create an empty file at /tmp/file.txt
      file:
        path: /tmp/file.txt
        state: touch
```

**⚠️ CRITICAL: Indentation matters in YAML!**

---

## 🔍 Understanding the Playbook

### Complete Playbook Structure

```yaml
---
- name: Create a file on App Server 2
  hosts: stapp02
  become: yes
  tasks:
    - name: Create an empty file at /tmp/file.txt
      file:
        path: /tmp/file.txt
        state: touch
```

---

### Line 1: YAML Document Start

```yaml
---
```

**What it is:**
```
YAML document marker
Indicates start of file
Convention in Ansible ✅
```

---

### Line 2: Play Name

```yaml
- name: Create a file on App Server 2
```

**What it is:**
```
- = Start of play (list item)
name: = Description of play
Shows in output when running

Like title of chapter in book 📖
```

---

### Line 3: Target Hosts

```yaml
  hosts: stapp02
```

**What it is:**
```
hosts: = Which servers to run on
stapp02 = From inventory file

Tells Ansible: "Do this on stapp02"
Could be: all, group name, or specific host
```

---

### Line 4: Privilege Escalation

```yaml
  become: yes
```

**What it is:**
```
become: yes = Use sudo
Elevate to root privileges
Required for system operations

Like "Run as Administrator" in Windows 🔐
```

**Why needed:**
```
Creating files in /tmp usually OK
But become: yes is safer
Ensures permissions for any operation
```

---

### Line 5: Tasks Section

```yaml
  tasks:
```

**What it is:**
```
tasks: = List of things to do
Starts task definitions
Contains one or more tasks
```

---

### Line 6: Task Name

```yaml
    - name: Create an empty file at /tmp/file.txt
```

**What it is:**
```
- = Start of task (list item)
name: = Description of task
Shows in output during execution

Like step in recipe 📝
```

---

### Line 7-9: File Module

```yaml
      file:
        path: /tmp/file.txt
        state: touch
```

**Breaking it down:**

---

#### Module Name

```yaml
      file:
```

**What it is:**
```
file = Ansible module for file operations
Built-in module
Handles files and directories
```

---

#### Path Parameter

```yaml
        path: /tmp/file.txt
```

**What it is:**
```
path: = File location
/tmp/file.txt = Full path to file
Where file will be created ✅
```

---

#### State Parameter

```yaml
        state: touch
```

**What it is:**
```
state: touch = Create empty file
Like Linux "touch" command
If exists: Updates timestamp
If doesn't exist: Creates it

Other options:
- state: absent (delete)
- state: directory (create directory)
- state: file (ensure exists)
```

---

### YAML Indentation Rules

```yaml
# ✅ Correct indentation
---
- name: Play
  hosts: server
  tasks:
    - name: Task
      module:
        param: value

# ❌ Wrong indentation
---
- name: Play
hosts: server  ← Missing indent
  tasks:
- name: Task  ← Wrong indent
      module:
    param: value  ← Wrong indent
```

**Key rules:**
- 2 spaces per level (not tabs!)
- Consistent spacing
- Align list items (-)
- Parameters under module indented

---

### Step 9: Save Playbook 💾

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

### Step 10: Verify Playbook Created ✅

```bash
ls -l playbook.yml
```

**Should show:** File with recent timestamp

```bash
cat playbook.yml
```

**Verify content matches exactly**

---

### Step 11: Run Playbook 🚀

```bash
ansible-playbook -i inventory playbook.yml
```

**⚠️ This is the exact validation command!**

---

**Expected output:**
```
PLAY [Create a file on App Server 2] ******************************************

TASK [Gathering Facts] *********************************************************
ok: [stapp02]

TASK [Create an empty file at /tmp/file.txt] ***********************************
changed: [stapp02]

PLAY RECAP *********************************************************************
stapp02                    : ok=2    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

---

## 🔍 Understanding the Output

### Output Breakdown

```
PLAY [Create a file on App Server 2] ******************************************
```

**What it means:**
```
Starting play execution
Name from playbook ✅
Connecting to servers
```

---

```
TASK [Gathering Facts] *********************************************************
ok: [stapp02]
```

**What it means:**
```
Gathering Facts = Automatic first task
Collects system information
CPU, memory, OS, etc.
Used for conditional logic

ok = Task succeeded ✅
stapp02 = Target server
```

---

```
TASK [Create an empty file at /tmp/file.txt] ***********************************
changed: [stapp02]
```

**What it means:**
```
changed = Made a change! ✅
File didn't exist before
Ansible created it
System state modified

If run again: "ok" (already exists)
```

---

```
PLAY RECAP *********************************************************************
stapp02                    : ok=2    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

**Statistics:**

| Stat | Value | Meaning |
|------|-------|---------|
| ok | 2 | Tasks succeeded (Gathering Facts + Create file) |
| changed | 1 | Tasks that modified system (Create file) |
| unreachable | 0 | Servers couldn't connect to ✅ |
| failed | 0 | Tasks that failed ✅ |
| skipped | 0 | Tasks skipped (when conditions) |
| rescued | 0 | Tasks recovered from errors |
| ignored | 0 | Failed but ignored tasks |

**Perfect result:**
- ✅ ok=2
- ✅ changed=1
- ✅ failed=0

---

### Step 12: Verify File Created 🔍

**Check file exists on remote server:**

```bash
ansible stapp02 -i inventory -m shell -a "ls -l /tmp/file.txt"
```

**Expected output:**
```
stapp02 | CHANGED | rc=0 >>
-rw-r--r-- 1 root root 0 Dec 20 10:30 /tmp/file.txt
```

**Verify:**
- ✅ File exists
- ✅ Size: 0 (empty file)
- ✅ Location: /tmp/file.txt
- ✅ Owner: root (because become: yes)

---

## ✅ Verification Checklist

```bash
# 1. Check inventory file
cat /home/thor/ansible/inventory
# Should contain: ansible_password=Am3ric@

# 2. Check playbook file
cat /home/thor/ansible/playbook.yml
# Should match exact YAML structure

# 3. Test connection
ansible stapp02 -i inventory -m ping
# Should show: SUCCESS and pong

# 4. Run playbook
ansible-playbook -i inventory playbook.yml
# Should show: changed=1, failed=0

# 5. Verify file created
ansible stapp02 -i inventory -a "ls -l /tmp/file.txt"
# Should show: File exists
```

---

## 📊 Complete Workflow

```
1. Navigate to /home/thor/ansible/
   ↓
2. Check existing inventory
   ↓
3. Identify missing password
   ↓
4. Edit inventory file
   ↓
5. Add ansible_password=Am3ric@
   ↓
6. Save inventory
   ↓
7. Test connection (ping)
   ↓
8. Create playbook.yml
   ↓
9. Write YAML content
   ↓
10. Verify indentation
   ↓
11. Save playbook
   ↓
12. Run playbook
   ↓
13. Check output (changed=1)
   ↓
14. Verify file created
   ↓
✅ Task complete!
```

---

## 🔗 Related Commands

```bash
# Inventory operations
cat inventory                    # View inventory
ansible-inventory -i inventory --list  # Show parsed inventory

# Connection testing
ansible stapp02 -i inventory -m ping   # Test connectivity

# Run playbook
ansible-playbook -i inventory playbook.yml           # Normal run
ansible-playbook -i inventory playbook.yml -v        # Verbose
ansible-playbook -i inventory playbook.yml -vvv      # Very verbose

# Check playbook syntax
ansible-playbook playbook.yml --syntax-check

# Dry run (don't make changes)
ansible-playbook -i inventory playbook.yml --check

# Run specific tasks
ansible stapp02 -i inventory -m shell -a "ls /tmp"  # Check directory
ansible stapp02 -i inventory -m file -a "path=/tmp/file.txt state=absent"  # Delete file
```

---

## 🛠️ Troubleshooting

### Issue: Authentication failure

**Error:** `Permission denied` or `Authentication failed`

**Check password:**
```bash
cat inventory
# Verify: ansible_password=Am3ric@
# Check spelling: capital A, lowercase m3ric@
```

---

### Issue: YAML syntax error

**Error:** `Syntax Error while loading YAML`

**Common causes:**

#### Wrong Indentation

```yaml
# ❌ Wrong
---
- name: Play
hosts: stapp02  ← Missing indent

# ✅ Correct
---
- name: Play
  hosts: stapp02  ← 2 spaces indent
```

#### Tabs Instead of Spaces

```yaml
# ❌ Wrong - contains tabs
→→tasks:  ← Tab character

# ✅ Correct - only spaces
  tasks:  ← 2 spaces
```

#### Missing Colons

```yaml
# ❌ Wrong
name Create file  ← Missing colon

# ✅ Correct
name: Create file  ← Colon after key
```

---

### Issue: Module not found

**Error:** `Could not find module 'file'`

**Cause:** Ansible not installed or old version

**Fix:**
```bash
ansible --version  # Check version
sudo yum install ansible -y  # Install if missing
```

---

### Issue: File not created

**Check:**
1. Playbook ran successfully?
2. Output showed `changed=1`?
3. No `failed=1` in recap?

**Verify manually:**
```bash
ansible stapp02 -i inventory -m shell -a "ls -la /tmp/"
```

---

## 💡 Best Practices

### 1. Always Include become

```yaml
# ✅ Good - explicit privilege
- hosts: servers
  become: yes
  
# ⚠️ May fail - no privileges
- hosts: servers
  # Missing become
```

---

### 2. Use Descriptive Names

```yaml
# ✅ Good - clear purpose
- name: Create application log file

# ❌ Bad - unclear
- name: Do stuff
```

---

### 3. Verify YAML Syntax

```bash
# ✅ Good - check before running
ansible-playbook playbook.yml --syntax-check
ansible-playbook -i inventory playbook.yml

# ❌ Bad - run without checking
ansible-playbook -i inventory playbook.yml
# Fails with cryptic errors
```

---

### 4. Test Connection First

```bash
# ✅ Good - test before playbook
ansible stapp02 -i inventory -m ping
# Confirms connectivity
ansible-playbook -i inventory playbook.yml

# ❌ Bad - run playbook blindly
ansible-playbook -i inventory playbook.yml
# Fails immediately
```

---

## 🎯 Key Takeaways

1. **Inventory** = Server contact list 📋
2. **Playbook** = Instruction manual 📖
3. **ansible_password** = Auto-login credential 🔐
4. **become: yes** = Run as root 👑
5. **YAML indentation** = 2 spaces (critical!) ⚠️
6. **state: touch** = Create empty file 📄
7. **changed=1** = Task made changes ✅
8. **failed=0** = No errors ✅
9. **Gathering Facts** = Automatic first task 🔍
10. **Idempotent** = Safe to run multiple times ♻️

---

**Day 83 Complete!** 🎉✨

**Remember:** Ansible playbooks are like recipes - write clear instructions once, execute reliably forever! YAML indentation matters - use spaces, not tabs, and be consistent!