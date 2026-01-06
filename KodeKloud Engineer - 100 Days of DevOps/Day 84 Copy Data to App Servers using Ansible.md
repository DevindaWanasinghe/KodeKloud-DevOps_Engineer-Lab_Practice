# Day 84: Copy Data to App Servers using Ansible 📂

## Task Overview
Use Ansible to copy a file from jump host to all application servers simultaneously.

**Requirements:**
- Create inventory: `/home/thor/ansible/inventory`
- Include: All 3 app servers
- Create playbook: `/home/thor/ansible/playbook.yml`
- Copy: `/usr/src/sysops/index.html` → `/opt/sysops/` on all app servers

---

## What Are We Doing and Why?

### The Problem Without Ansible 

```
Manual approach:
1. SSH to App Server 1 
2. Copy file 
3. Exit 
4. SSH to App Server 2 
5. Copy file 
6. Exit 
7. SSH to App Server 3 
8. Copy file 
9. Exit 

= 9 steps for 3 servers! 
For 100 servers = 300 steps! 
```

---

### The Solution with Ansible 

```
Ansible approach:
1. Write inventory once 
2. Write playbook once 
3. Run one command 
4. All 3 servers updated! 

= 3 steps total! 
For 100 servers = Still 3 steps! 

100x efficiency gain! 
```

---

### Real-World Analogy 

```
Company Memo Distribution 

Without Ansible (manual):
Walk to desk 1: Hand memo
Walk to desk 2: Hand memo
Walk to desk 3: Hand memo
...
Walk to desk 100: Hand memo
= Exhausting! Slow! ❌

With Ansible (automated):
Send email to "All Staff" 
Everyone gets memo instantly
= Fast! Efficient! ✅

Ansible = Email for servers!
```

---

## Why Copy Files with Ansible?

```
Use cases:
✅ Deploy configuration files
✅ Update website content
✅ Distribute SSL certificates
✅ Push application updates
✅ Sync documentation

Benefits:
⚡ Simultaneous deployment
✅ Consistent across servers
🔄 Repeatable process
📋 Auditable changes
⏰ Saves time
```

---

## Architecture

```
Jump Host (thor)
    ├── /home/thor/ansible/
    │   ├── inventory (all 3 app servers)
    │   └── playbook.yml (copy task)
    └── Source: /usr/src/sysops/index.html
        ↓
    Ansible reads inventory & playbook
        ↓
    Connects to all app servers simultaneously
        ↓
    ┌─────────┬─────────┬─────────┐
    ↓         ↓         ↓
App Server 1  App Server 2  App Server 3
stapp01       stapp02       stapp03
↓             ↓             ↓
Destination: /opt/sysops/index.html (all 3)
```

---

##  Server Information

| Server | IP Address | Hostname | Username | Password | Purpose |
|--------|-----------|----------|----------|----------|---------|
| Jump Host | Dynamic | jump_host | thor | mjolnir123 | Control node |
| App Server 1 | 172.16.238.10 | stapp01 | tony | Ir0nM@n | Target server |
| App Server 2 | 172.16.238.11 | stapp02 | steve | Am3ric@ | Target server |
| App Server 3 | 172.16.238.12 | stapp03 | banner | BigGr33n | Target server |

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

### Step 2: Create Inventory File

```bash
vi inventory
```

**Or:**
```bash
nano inventory
```

---

### Step 3: Write Inventory Content 

**Type exactly:**

```ini
[app_servers]
stapp01 ansible_host=172.16.238.10 ansible_user=tony ansible_ssh_pass=Ir0nM@n
stapp02 ansible_host=172.16.238.11 ansible_user=steve ansible_ssh_pass=Am3ric@
stapp03 ansible_host=172.16.238.12 ansible_user=banner ansible_ssh_pass=BigGr33n
```

---

## Understanding Inventory Structure

### Complete Inventory Breakdown

```ini
[app_servers]
stapp01 ansible_host=172.16.238.10 ansible_user=tony ansible_ssh_pass=Ir0nM@n
stapp02 ansible_host=172.16.238.11 ansible_user=steve ansible_ssh_pass=Am3ric@
stapp03 ansible_host=172.16.238.12 ansible_user=banner ansible_ssh_pass=BigGr33n
```

---

### Part 1: Group Definition

```ini
[app_servers]
```

**What it is:**
```
Group name in square brackets
Organizes servers by function
Can have multiple groups

Like: "Contacts" folder in phone 
```

**Why use groups:**
```
Target multiple servers at once
Organize by purpose/role
Easier management

Example groups:
[webservers]
[databases]
[app_servers] ← Our group
```

---

### Part 2: Server Entries

```ini
stapp01 ansible_host=172.16.238.10 ansible_user=tony ansible_ssh_pass=Ir0nM@n
```

**Each server has:**
- Hostname: `stapp01`
- IP: `172.16.238.10`
- User: `tony`
- Password: `Ir0nM@n`

---

### Password Details (Critical!)

#### App Server 1 Password

```
Ir0nM@n
│└ Zero (0), not letter O
└ Capital I, not lowercase l

Common mistakes:
IronMan ❌ (letters, not zero)
ir0nM@n ❌ (lowercase i)
Ir0nMan ❌ (no @, wrong n)
```

#### App Server 2 Password

```
Am3ric@
│ └ Number 3, not letter E
└ Capital A

Common mistakes:
Americ@ ❌ (letter e, not 3)
am3ric@ ❌ (lowercase a)
Am3rica ❌ (no @, extra a)
```

#### App Server 3 Password

```
BigGr33n
   └ Two 3s, not Es

Common mistakes:
BigGreen ❌ (letters, not 3s)
bigGr33n ❌ (lowercase b)
BigGr3n ❌ (only one 3)
```

---

### Step 4: Save Inventory File 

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

### Step 5: Verify Inventory Content 

```bash
cat inventory
```

**Should show all 3 servers** with correct details

---

### Step 6: Test Connectivity 🧪

**Ping all servers:**
```bash
ansible app_servers -i inventory -m ping
```

**Expected output:**
```
stapp01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
stapp02 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
stapp03 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

**All 3 should show SUCCESS!** ✅✅✅

---

### Step 7: Verify Source File Exists 📄

**Check if file exists on jump host:**
```bash
ls -l /usr/src/sysops/index.html
```

**Should show:**
```
-rw-r--r-- 1 root root XXX Dec 20 10:00 /usr/src/sysops/index.html
```

**If file doesn't exist:**
```bash
# File might be in different location or not created yet
# Check task requirements again
```

---

### Step 8: Create Playbook File 📝

```bash
vi playbook.yml
```

**Or:**
```bash
nano playbook.yml
```

---

### Step 9: Write Playbook Content ✍️

**Type exactly:**

```yaml
---
- name: Copy index file to App Servers
  hosts: app_servers
  become: yes
  tasks:
    - name: Copy index.html to /opt/sysops
      copy:
        src: /usr/src/sysops/index.html
        dest: /opt/sysops/index.html
        mode: '0644'
```

**⚠️ CRITICAL: Indentation must be exact!**

---

## 🔍 Understanding the Playbook

### Complete Playbook Structure

```yaml
---
- name: Copy index file to App Servers
  hosts: app_servers
  become: yes
  tasks:
    - name: Copy index.html to /opt/sysops
      copy:
        src: /usr/src/sysops/index.html
        dest: /opt/sysops/index.html
        mode: '0644'
```

---

### Line 1: YAML Start

```yaml
---
```

**YAML document marker** ✅

---

### Line 2: Play Name

```yaml
- name: Copy index file to App Servers
```

**Description of what play does**

---

### Line 3: Target Hosts

```yaml
  hosts: app_servers
```

**Points to inventory group:**
```
hosts: app_servers
      └ Group name from inventory

Will run on:
- stapp01 ✅
- stapp02 ✅
- stapp03 ✅

All servers in group!
```

---

### Line 4: Privilege Escalation

```yaml
  become: yes
```

**Why needed:**
```
become: yes = Use sudo
Becomes root user
Required for /opt directory

Without it:
- Permission denied ❌
- Can't write to /opt ❌

With it:
- Full permissions ✅
- Can create directories ✅
- Can write files ✅
```

---

### Line 5-9: Copy Task

```yaml
    - name: Copy index.html to /opt/sysops
      copy:
        src: /usr/src/sysops/index.html
        dest: /opt/sysops/index.html
        mode: '0644'
```

---

### Understanding Copy Module

#### Module Name

```yaml
      copy:
```

**What it is:**
```
copy = Ansible built-in module
Copies files from control node to targets
Can create destination directories
Sets permissions
```

---

#### Source Parameter

```yaml
        src: /usr/src/sysops/index.html
```

**What it is:**
```
src: = Source file path
/usr/src/sysops/index.html = File on jump host

Ansible reads this file
Then sends to all targets
```

---

#### Destination Parameter

```yaml
        dest: /opt/sysops/index.html
```

**What it is:**
```
dest: = Destination path
/opt/sysops/index.html = Where to save on targets

Creates /opt/sysops/ if doesn't exist
Saves file as index.html
```

---

#### Mode Parameter

```yaml
        mode: '0644'
```

**What it is:**
```
mode: = File permissions
'0644' = Read/write for owner, read for others

Permission breakdown:
0644
│││└ Others: read (4)
││└─ Group: read (4)
│└── Owner: read+write (6 = 4+2)
└─── Special: none (0)

Common modes:
0644 = Regular file (readable by all)
0755 = Executable (scripts)
0600 = Private (only owner)
```

**Why quotes:**
```
'0644' ← With quotes (correct) ✅
0644  ← Without quotes (treated as number) ⚠️

Always use quotes for file modes!
```

---

### Step 10: Save Playbook 💾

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

### Step 11: Verify Playbook Syntax 🔍

**Check for errors:**
```bash
ansible-playbook playbook.yml --syntax-check
```

**Expected output:**
```
playbook: playbook.yml
```

**No errors = Good to go!** ✅

---

### Step 12: Run Playbook 🚀

```bash
ansible-playbook -i inventory playbook.yml
```

**⚠️ This is the exact validation command!**

---

**Expected output:**
```
PLAY [Copy index file to App Servers] ******************************************

TASK [Gathering Facts] *********************************************************
ok: [stapp01]
ok: [stapp02]
ok: [stapp03]

TASK [Copy index.html to /opt/sysops] ******************************************
changed: [stapp01]
changed: [stapp02]
changed: [stapp03]

PLAY RECAP *********************************************************************
stapp01                    : ok=2    changed=1    unreachable=0    failed=0
stapp02                    : ok=2    changed=1    unreachable=0    failed=0
stapp03                    : ok=2    changed=1    unreachable=0    failed=0
```

---

## 🔍 Understanding the Output

### Output Breakdown

```
PLAY [Copy index file to App Servers] ******************************************
```

**Starting play execution** 🎬

---

```
TASK [Gathering Facts] *********************************************************
ok: [stapp01]
ok: [stapp02]
ok: [stapp03]
```

**Collecting system info from all 3 servers** 📊

---

```
TASK [Copy index.html to /opt/sysops] ******************************************
changed: [stapp01]
changed: [stapp02]
changed: [stapp03]
```

**File copied to all 3 servers!** ✅✅✅

**changed = Made modifications**

---

```
PLAY RECAP *********************************************************************
stapp01                    : ok=2    changed=1    unreachable=0    failed=0
stapp02                    : ok=2    changed=1    unreachable=0    failed=0
stapp03                    : ok=2    changed=1    unreachable=0    failed=0
```

**Perfect results:**
- ✅ All 3 servers: ok=2
- ✅ All 3 servers: changed=1
- ✅ All 3 servers: failed=0

---

### Step 13: Verify File Copied 🔍

**Check on App Server 1:**
```bash
ansible stapp01 -i inventory -m shell -a "ls -l /opt/sysops/index.html"
```

**Expected:**
```
stapp01 | CHANGED | rc=0 >>
-rw-r--r-- 1 root root XXX Dec 20 10:30 /opt/sysops/index.html
```

**Repeat for all servers:**
```bash
ansible app_servers -i inventory -m shell -a "ls -l /opt/sysops/index.html"
```

**All 3 should show file exists!** ✅

---

## ✅ Verification Checklist

```bash
# 1. Check inventory file
cat /home/thor/ansible/inventory
# Should have all 3 servers with passwords

# 2. Test connectivity
ansible app_servers -i inventory -m ping
# All 3 should show SUCCESS

# 3. Verify source file exists
ls -l /usr/src/sysops/index.html
# File should exist on jump host

# 4. Check playbook syntax
ansible-playbook playbook.yml --syntax-check
# Should show no errors

# 5. Run playbook
ansible-playbook -i inventory playbook.yml
# All 3 servers: changed=1, failed=0

# 6. Verify files copied
ansible app_servers -i inventory -a "ls -l /opt/sysops/index.html"
# All 3 should show file exists
```

---

## 📊 Complete Workflow

```
1. Navigate to /home/thor/ansible/
   ↓
2. Create inventory file
   ↓
3. Add all 3 app servers with credentials
   ↓
4. Save inventory
   ↓
5. Test connectivity (ping all)
   ↓
6. Verify source file exists
   ↓
7. Create playbook.yml
   ↓
8. Write copy task
   ↓
9. Save playbook
   ↓
10. Check syntax
   ↓
11. Run playbook
   ↓
12. Verify output (changed=1 for all)
   ↓
13. Confirm files on all servers
   ↓
✅ File distributed to all 3 servers!
```

---

## 🔗 Related Commands

```bash
# Inventory operations
ansible-inventory -i inventory --list         # Show all hosts
ansible-inventory -i inventory --graph        # Tree view

# Testing
ansible app_servers -i inventory -m ping      # Test all
ansible stapp01 -i inventory -m ping          # Test one

# File operations
ansible app_servers -i inventory -m shell -a "cat /opt/sysops/index.html"  # View content
ansible app_servers -i inventory -m shell -a "ls -la /opt/sysops/"         # List directory

# Playbook operations
ansible-playbook -i inventory playbook.yml              # Normal run
ansible-playbook -i inventory playbook.yml -v           # Verbose
ansible-playbook -i inventory playbook.yml --check      # Dry run
ansible-playbook -i inventory playbook.yml --diff       # Show changes

# Run on specific servers
ansible-playbook -i inventory playbook.yml --limit stapp01  # Only server 1
```

---

## 🛠️ Troubleshooting

### Issue: Authentication failure

**Error:** `Permission denied` on one or more servers

**Check passwords:**
```bash
cat inventory
# Verify each password:
# stapp01: Ir0nM@n (zero, not O)
# stapp02: Am3ric@ (3, not e)
# stapp03: BigGr33n (two 3s)
```

---

### Issue: Source file not found

**Error:** `Could not find or access '/usr/src/sysops/index.html'`

**Check source:**
```bash
ls -l /usr/src/sysops/index.html
# File must exist on jump host
```

**If missing:**
```bash
# Check different location
find /usr/src -name "index.html"
```

---

### Issue: Permission denied on destination

**Error:** `Permission denied` when writing to `/opt/sysops/`

**Fix:** Ensure `become: yes` in playbook

```yaml
# ✅ Correct
- hosts: app_servers
  become: yes  ← Must have this!
  
# ❌ Wrong
- hosts: app_servers
  # Missing become
```

---

### Issue: Group not found

**Error:** `Could not match supplied host pattern`

**Check inventory:**
```bash
cat inventory
# Must have: [app_servers]
# Playbook must use: hosts: app_servers
# Names must match!
```

---

## 💡 Best Practices

### 1. Use Groups for Organization

```ini
# ✅ Good - organized by role
[app_servers]
stapp01 ...
stapp02 ...
stapp03 ...

[database_servers]
db01 ...

# ❌ Bad - no organization
server1 ...
server2 ...
server3 ...
```

---

### 2. Always Test Connectivity First

```bash
# ✅ Good workflow
ansible app_servers -i inventory -m ping
# Confirm all SUCCESS
ansible-playbook -i inventory playbook.yml

# ❌ Bad workflow
ansible-playbook -i inventory playbook.yml
# May fail immediately
```

---

### 3. Use Descriptive Task Names

```yaml
# ✅ Good - clear purpose
- name: Copy index.html to /opt/sysops

# ❌ Bad - unclear
- name: Copy file
```

---

### 4. Specify File Permissions

```yaml
# ✅ Good - explicit mode
copy:
  src: /path/to/file
  dest: /path/to/dest
  mode: '0644'

# ⚠️ Okay but less clear
copy:
  src: /path/to/file
  dest: /path/to/dest
  # Uses default permissions
```

---

## 🎯 Key Takeaways

1. **Groups** organize multiple servers 📋
2. **[group_name]** defines inventory groups 🏷️
3. **hosts: group_name** targets group 🎯
4. **Copy module** transfers files 📂
5. **src** = source on control node 📥
6. **dest** = destination on targets 📤
7. **mode** = file permissions 🔐
8. **become: yes** = run as root 👑
9. **changed=1** = file copied successfully ✅
10. **Scale effortlessly** = 3 or 300 servers, same effort! 🚀

---

**Day 84 Complete!** 🎉✨

**Remember:** Ansible's copy module distributes files to multiple servers simultaneously - write once, deploy everywhere! The same playbook works for 3 servers or 3,000 servers!