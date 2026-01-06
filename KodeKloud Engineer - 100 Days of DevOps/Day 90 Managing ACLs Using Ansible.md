# Day 90: Managing ACLs Using Ansible 🔐

## Task Overview
Use Ansible to create files with specific ACL (Access Control List) permissions on different app servers.

**Requirements:**
- **App Server 1:** blog.txt → Group tony: read (r)
- **App Server 2:** story.txt → User steve: read+write (rw)  
- **App Server 3:** media.txt → Group banner: read+write (rw)
- All files in /opt/sysops/
- All files owned by root
- Use ansible.posix.acl module

---

## What Are We Doing and Why?

### What are ACLs? 

**ACL = Access Control List = Extended file permissions**

```
Think of building security 

Standard Permissions (old system):
Owner: Can enter ✅
Group: Can enter ✅
Others: Cannot enter ❌
= Only 3 categories! Limited! ❌

ACLs (modern system):
Owner: Full access ✅
Group: Full access ✅
John (specific person): Read only ✅
Marketing (specific group): Read+Write ✅
Others: No access ❌
= Unlimited specific permissions! ✅

ACLs = Fine-grained control!
```

---

### Why Use ACLs? 

```
Scenario: Root owns file
Need: App user (steve) needs access
Problem with standard permissions:
- Change owner? ❌ (breaks root ownership)
- Add to group? ❌ (too broad access)
- Give "others" permission? ❌ (everyone gets access!)

Solution with ACL:
- Owner stays: root ✅
- ACL grants: steve can read+write ✅
- Everyone else: No access ✅
= Perfect! 
```

---

### Real-World Analogy 

```
Shared House with Roommates 

Standard Permissions:
- Owner: You (full access)
- Group: Your family (full access)
- Others: Nobody (no access)

Problem: Friend needs to use kitchen?
- Make them family member? ❌ (too much access)
- Give everyone access? ❌ (strangers can enter!)

ACL Solution:
- Owner: You (full access) ✅
- Family: Full access ✅
- Friend: Kitchen only ✅
- Neighbors: No access ✅

ACLs = Guest passes with specific permissions!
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
    Connects to specific servers
        ↓
    ┌─────────────┬─────────────┬─────────────┐
    ↓             ↓             ↓
App Server 1    App Server 2    App Server 3
stapp01         stapp02         stapp03
│               │               │
blog.txt        story.txt       media.txt
Owner: root     Owner: root     Owner: root
ACL: tony:r     ACL: steve:rw   ACL: banner:rw
(group)         (user)          (group)
```

---

## Server Information

| Server | IP Address | Hostname | Username | Password | File | ACL |
|--------|-----------|----------|----------|----------|------|-----|
| Jump Host | Dynamic | jump_host | thor | mjolnir123 | - | - |
| App Server 1 | 172.16.238.10 | stapp01 | tony | Ir0nM@n | blog.txt | group tony:r |
| App Server 2 | 172.16.238.11 | stapp02 | steve | Am3ric@ | story.txt | user steve:rw |
| App Server 3 | 172.16.238.12 | stapp03 | banner | BigGr33n | media.txt | group banner:rw |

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

**Type exactly (watch indentation!):**

```yaml
---
- name: Manage ACLs on App Servers
  hosts: all
  become: yes
  tasks:
    # --- APP SERVER 1 ---
    - name: Create blog.txt on stapp01
      file:
        path: /opt/sysops/blog.txt
        state: touch
        owner: root
      when: inventory_hostname == 'stapp01'
    
    - name: Set ACL for group tony on stapp01
      ansible.posix.acl:
        path: /opt/sysops/blog.txt
        entity: tony
        etype: group
        permissions: r
        state: present
      when: inventory_hostname == 'stapp01'
    
    # --- APP SERVER 2 ---
    - name: Create story.txt on stapp02
      file:
        path: /opt/sysops/story.txt
        state: touch
        owner: root
      when: inventory_hostname == 'stapp02'
    
    - name: Set ACL for user steve on stapp02
      ansible.posix.acl:
        path: /opt/sysops/story.txt
        entity: steve
        etype: user
        permissions: rw
        state: present
      when: inventory_hostname == 'stapp02'
    
    # --- APP SERVER 3 ---
    - name: Create media.txt on stapp03
      file:
        path: /opt/sysops/media.txt
        state: touch
        owner: root
      when: inventory_hostname == 'stapp03'
    
    - name: Set ACL for group banner on stapp03
      ansible.posix.acl:
        path: /opt/sysops/media.txt
        entity: banner
        etype: group
        permissions: rw
        state: present
      when: inventory_hostname == 'stapp03'
```

---

## Understanding the Playbook

### Play Configuration

```yaml
---
- name: Manage ACLs on App Servers
  hosts: all
  become: yes
```

**hosts: all** = Run on all servers (but tasks filtered by `when`)

**become: yes** = Use sudo (required for /opt/ and ACLs)

---

### Understanding `when` Conditionals

```yaml
when: inventory_hostname == 'stapp01'
```

**What it does:**
```
inventory_hostname = Built-in Ansible variable
Contains current server's hostname from inventory

Flow:
Current server: stapp01
inventory_hostname: 'stapp01'
Condition: 'stapp01' == 'stapp01'
Result: True → Execute task ✅

Current server: stapp02
inventory_hostname: 'stapp02'
Condition: 'stapp02' == 'stapp01'
Result: False → Skip task ⏭
```

**Why needed:**
```
hosts: all = Connects to all 3 servers
But each server needs different files!

Without when:
- All servers get all files ❌
- Wrong files on wrong servers ❌

With when:
- stapp01 gets only blog.txt ✅
- stapp02 gets only story.txt ✅
- stapp03 gets only media.txt ✅
= Perfect! 
```

---

### Task Pattern (Server 1 Example)

```yaml
    # --- APP SERVER 1 ---
    - name: Create blog.txt on stapp01
      file:
        path: /opt/sysops/blog.txt
        state: touch
        owner: root
      when: inventory_hostname == 'stapp01'
    
    - name: Set ACL for group tony on stapp01
      ansible.posix.acl:
        path: /opt/sysops/blog.txt
        entity: tony
        etype: group
        permissions: r
        state: present
      when: inventory_hostname == 'stapp01'
```

**Two tasks:**
1. Create file
2. Set ACL

**Both have same `when`** = Both run on same server ✅

---

### Understanding file Module

```yaml
      file:
        path: /opt/sysops/blog.txt
        state: touch
        owner: root
```

---

#### path Parameter

```yaml
        path: /opt/sysops/blog.txt
```

**Full path to file** to create

---

#### state: touch

```yaml
        state: touch
```

**What it does:**
```
state: touch = Create empty file
Like Linux "touch" command

If exists: Update timestamp
If doesn't exist: Create empty file

Perfect for creating placeholder files!
```

---

#### owner Parameter

```yaml
        owner: root
```

**File owner** = root user

**Why root:**
```
Requirement: "owned by user root only"
Task specifically requires root ownership
ACLs allow other users access without changing owner ✅
```

---

### Understanding ansible.posix.acl Module

```yaml
      ansible.posix.acl:
        path: /opt/sysops/blog.txt
        entity: tony
        etype: group
        permissions: r
        state: present
```

**Module name:** `ansible.posix.acl`

**Namespace:** ansible.posix (collection)

---

#### path Parameter

```yaml
        path: /opt/sysops/blog.txt
```

**File to set ACL on** (must exist!)

---

#### entity Parameter

```yaml
        entity: tony
```

**Who gets permission:**
```
entity: tony = User or group name
Must exist on target system
Can be user or group (specified by etype)
```

---

#### etype Parameter

```yaml
        etype: group
```

**Type of entity:**
```
etype: group = Entity is a group
etype: user = Entity is a user

Server 1: etype: group (tony is group) ✅
Server 2: etype: user (steve is user) ✅
Server 3: etype: group (banner is group) ✅
```

---

#### permissions Parameter

```yaml
        permissions: r
```

**What permissions to grant:**
```
r = Read only
w = Write only
x = Execute only
rw = Read + Write ✅
rwx = Read + Write + Execute

Server 1: r (read only)
Server 2: rw (read + write)
Server 3: rw (read + write)
```

---

#### state Parameter

```yaml
        state: present
```

**Ensure ACL exists:**
```
state: present = Add/update ACL
state: absent = Remove ACL

We want to add ACLs ✅
```

---

### Complete Task Breakdown (Server 2)

```yaml
    # --- APP SERVER 2 ---
    - name: Create story.txt on stapp02
      file:
        path: /opt/sysops/story.txt  ← Different file
        state: touch
        owner: root
      when: inventory_hostname == 'stapp02'  ← Different server
    
    - name: Set ACL for user steve on stapp02
      ansible.posix.acl:
        path: /opt/sysops/story.txt  ← Match file above
        entity: steve  ← Different user
        etype: user  ← Type: USER (not group)
        permissions: rw  ← Read+Write (not just r)
        state: present
      when: inventory_hostname == 'stapp02'  ← Same server
```

**Key differences:**
- File: story.txt (not blog.txt)
- Server: stapp02 (not stapp01)
- Entity: steve (not tony)
- Type: user (not group)
- Permissions: rw (not r)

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

**Expected output:**
```
PLAY [Manage ACLs on App Servers] **********************************************

TASK [Gathering Facts] *********************************************************
ok: [stapp01]
ok: [stapp02]
ok: [stapp03]

TASK [Create blog.txt on stapp01] **********************************************
changed: [stapp01]
skipping: [stapp02]
skipping: [stapp03]

TASK [Set ACL for group tony on stapp01] ***************************************
changed: [stapp01]
skipping: [stapp02]
skipping: [stapp03]

TASK [Create story.txt on stapp02] *********************************************
skipping: [stapp01]
changed: [stapp02]
skipping: [stapp03]

TASK [Set ACL for user steve on stapp02] ***************************************
skipping: [stapp01]
changed: [stapp02]
skipping: [stapp03]

TASK [Create media.txt on stapp03] *********************************************
skipping: [stapp01]
skipping: [stapp02]
changed: [stapp03]

TASK [Set ACL for group banner on stapp03] *************************************
skipping: [stapp01]
skipping: [stapp02]
changed: [stapp03]

PLAY RECAP *********************************************************************
stapp01                    : ok=3    changed=2    unreachable=0    failed=0    skipped=4
stapp02                    : ok=3    changed=2    unreachable=0    failed=0    skipped=4
stapp03                    : ok=3    changed=2    unreachable=0    failed=0    skipped=4
```

**Perfect:**
- ✅ Each server: ok=3, changed=2
- ✅ Each server: skipped=4 (correct tasks skipped)
- ✅ All servers: failed=0

---

## ✅ Verification

### Test 1: Check Files Exist 📄

```bash
ansible all -i inventory -m shell -a "ls -l /opt/sysops/" -b
```

**Expected:**
- stapp01: blog.txt
- stapp02: story.txt
- stapp03: media.txt

---

### Test 2: Check File Ownership 👤

```bash
ansible all -i inventory -m shell -a "ls -l /opt/sysops/*.txt" -b
```

**All files should show:**
```
-rw-r--r--+ 1 root root ...
```

**Note the `+`** = ACLs present!

---

### Test 3: Check ACLs (Server 1) 🔍

```bash
ansible stapp01 -i inventory -m shell -a "getfacl /opt/sysops/blog.txt" -b
```

**Expected:**
```
# file: /opt/sysops/blog.txt
# owner: root
# group: root
user::rw-
group::r--
group:tony:r--  ← ACL for tony group
mask::r--
other::r--
```

---

### Test 4: Check ACLs (Server 2) 🔍

```bash
ansible stapp02 -i inventory -m shell -a "getfacl /opt/sysops/story.txt" -b
```

**Expected:**
```
user::rw-
user:steve:rw-  ← ACL for steve user
group::r--
mask::rw-
other::r--
```

---

### Test 5: Check ACLs (Server 3) 🔍

```bash
ansible stapp03 -i inventory -m shell -a "getfacl /opt/sysops/media.txt" -b
```

**Expected:**
```
user::rw-
group::r--
group:banner:rw-  ← ACL for banner group
mask::rw-
other::r--
```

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
5. Define tasks for each server
   ↓
6. Use when: inventory_hostname conditionals
   ↓
7. Task 1: Create file (state: touch)
   ↓
8. Task 2: Set ACL (ansible.posix.acl)
   ↓
9. Repeat for all 3 servers
   ↓
10. Save playbook
   ↓
11. Check syntax
   ↓
12. Run playbook
   ↓
13. Verify skipping (4 tasks per server)
   ↓
14. Check files created
   ↓
15. Verify ACLs with getfacl
   ↓
✅ ACLs managed successfully!
```

---

## 🔗 Related Commands

```bash
# Playbook operations
ansible-playbook -i inventory playbook.yml              # Run playbook
ansible-playbook -i inventory playbook.yml -v           # Verbose
ansible-playbook playbook.yml --syntax-check            # Check syntax

# File operations
ansible all -i inventory -m shell -a "ls -l /opt/sysops/" -b              # List files
ansible all -i inventory -m shell -a "stat /opt/sysops/*.txt" -b          # File details

# ACL operations
ansible all -i inventory -m shell -a "getfacl /opt/sysops/*.txt" -b      # View ACLs
ansible all -i inventory -m shell -a "setfacl -m u:user:rw file" -b      # Set ACL manually
ansible all -i inventory -m shell -a "setfacl -x u:user file" -b         # Remove ACL

# Permission checking
ansible stapp01 -i inventory -m shell -a "su - tony -c 'cat /opt/sysops/blog.txt'" -b      # Test as tony
ansible stapp02 -i inventory -m shell -a "su - steve -c 'echo test >> /opt/sysops/story.txt'" -b  # Test write
```

---

## 🛠️ Troubleshooting

### Issue: inventory_hostname undefined

**Error:** `'iventory_hostname' is undefined`

**Cause:** Typo in variable name

**Fix:**
```yaml
# ❌ Wrong - typo
when: iventory_hostname == 'stapp01'

# ✅ Correct
when: inventory_hostname == 'stapp01'
```

---

### Issue: Path not found

**Error:** `Path not found or not accessible`

**Cause:** ACL task runs on wrong server (file doesn't exist there)

**Fix:** Both tasks must have same `when` condition

```yaml
# ✅ Correct - matching conditions
- name: Create file
  when: inventory_hostname == 'stapp01'

- name: Set ACL
  when: inventory_hostname == 'stapp01'  ← Same server!

# ❌ Wrong - missing when on ACL task
- name: Create file
  when: inventory_hostname == 'stapp01'

- name: Set ACL
  # Missing when - runs on all servers!
```

---

### Issue: All tasks run on all servers

**Cause:** Missing `when` conditionals

**Verify:** Check playbook output shows "skipping"

```
Correct output:
stapp01: changed (blog.txt tasks)
stapp01: skipping (story.txt tasks) ✅
stapp01: skipping (media.txt tasks) ✅
```

---

### Issue: ansible.posix.acl not found

**Error:** `module ansible.posix.acl not found`

**Fix:** Install collection

```bash
ansible-galaxy collection install ansible.posix
```

---

## 💡 Best Practices

### 1. Match when Conditions

```yaml
# ✅ Good - both tasks same server
- name: Create file
  when: inventory_hostname == 'stapp01'
- name: Set ACL
  when: inventory_hostname == 'stapp01'

# ❌ Bad - ACL on wrong server
- name: Create file
  when: inventory_hostname == 'stapp01'
- name: Set ACL
  when: inventory_hostname == 'stapp02'
```

---

### 2. Create File Before ACL

```yaml
# ✅ Good - create then ACL
- name: Create file
- name: Set ACL

# ❌ Bad - ACL before file exists
- name: Set ACL  ← File doesn't exist yet!
- name: Create file
```

---

### 3. Specify etype Clearly

```yaml
# ✅ Good - explicit type
etype: user   # steve is user
etype: group  # tony is group

# ❌ Confusing - wrong type
etype: group  # But steve is user!
```

---

### 4. Use Descriptive Task Names

```yaml
# ✅ Good - clear what and where
- name: Create blog.txt on stapp01

# ❌ Bad - unclear
- name: Create file
```

---

## 🎯 Key Takeaways

1. **ACLs** = Fine-grained permissions 🔐
2. **ansible.posix.acl** module manages ACLs 🔧
3. **when** conditionals filter by server 🎯
4. **inventory_hostname** = Current server name 🏷️
5. **etype: user** vs **etype: group** 👥
6. **permissions: r** vs **rw** vs **rwx** 📝
7. **state: touch** creates empty files 📄
8. **Each server** gets different file ✅
9. **Matching when** prevents errors 🎯
10. **getfacl** verifies ACLs work 🔍

---

**Day 90 Complete!** 🎉✨

**Remember:** ACLs provide fine-grained permissions beyond standard user/group/others. Use `when` conditionals to ensure each server gets only its specific tasks - create file and set ACL on the same server!