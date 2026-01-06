# Day 93: Using Ansible Conditionals 🔀

## Task Overview
Use Ansible conditionals to copy different files to different servers based on server identity.

**Requirements:**
- **App Server 1 (stapp01):** blog.txt → /opt/finance/ (owner: tony, mode: 0777)
- **App Server 2 (stapp02):** story.txt → /opt/finance/ (owner: steve, mode: 0777)
- **App Server 3 (stapp03):** media.txt → /opt/finance/ (owner: banner, mode: 0777)
- Use `when` conditionals
- Use `ansible_nodename` variable
- `hosts: all` (run on all servers, but tasks filtered by conditions)

---

##  What Are We Doing and Why?

### What are Conditionals? 

**Conditionals = If-then logic in automation**

```
Think of traffic lights 

Without conditionals:
All directions: GO at once! 
Chaos! ❌

With conditionals:
IF North-South light = Green
  THEN North-South: GO ✅
  ELSE North-South: STOP 🛑
  
IF East-West light = Green
  THEN East-West: GO ✅
  ELSE East-West: STOP 🛑

Smart decisions! ✅
```

---

### Why Use Conditionals? 

```
Scenario: 3 servers need different files

Manual approach:
Playbook 1: Copy blog.txt to server1
Playbook 2: Copy story.txt to server2
Playbook 3: Copy media.txt to server3
= 3 separate playbooks! 
= Hard to maintain! ❌

Conditional approach:
One playbook with conditions:
IF server1: Copy blog.txt
IF server2: Copy story.txt
IF server3: Copy media.txt
= 1 playbook for all! ✅
= Easy to maintain! ✅

Smart automation!
```

---

### Real-World Analogy 

```
Hospital Prescription System 

Without conditionals:
Give same medicine to everyone ❌
Dangerous! ❌

With conditionals:
IF patient has headache:
  THEN prescribe aspirin ✅
IF patient has infection:
  THEN prescribe antibiotic ✅
IF patient has diabetes:
  THEN prescribe insulin ✅

Personalized treatment! ✅

Ansible conditionals = Personalized automation!
```

---

## Architecture

```
Jump Host (thor)
    ├── /home/thor/ansible/
    │   ├── inventory (all 3 servers)
    │   ├── playbook.yml (with conditionals)
    │   └── /usr/src/finance/
    │       ├── blog.txt (for stapp01)
    │       ├── story.txt (for stapp02)
    │       └── media.txt (for stapp03)
    └── Ansible evaluates conditions
        ↓
    Connects to all servers
        ↓
    ┌─────────────┬─────────────┬─────────────┐
    ↓             ↓             ↓
App Server 1    App Server 2    App Server 3
stapp01         stapp02         stapp03
│               │               │
when: stapp01   when: stapp02   when: stapp03
↓               ↓               ↓
blog.txt        story.txt       media.txt
owner: tony     owner: steve    owner: banner
mode: 0777      mode: 0777      mode: 0777
```

---

## Server Information

| Server | IP | Hostname | User | Password | File | Owner |
|--------|-------|----------|------|----------|------|-------|
| Jump Host | Dynamic | jump_host | thor | mjolnir123 | source files | - |
| App Server 1 | 172.16.238.10 | stapp01 | tony | Ir0nM@n | blog.txt | tony |
| App Server 2 | 172.16.238.11 | stapp02 | steve | Am3ric@ | story.txt | steve |
| App Server 3 | 172.16.238.12 | stapp03 | banner | BigGr33n | media.txt | banner |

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

### Step 2: Verify Source Files Exist 

```bash
ls -l /usr/src/finance/
```

**Should show:**
```
blog.txt
story.txt
media.txt
```

**If missing, create them:**
```bash
sudo touch /usr/src/finance/{blog,story,media}.txt
```

---

### Step 3: Check Inventory 

```bash
cat inventory
```

**Should show all 3 app servers**

---

### Step 4: Test Connectivity 

```bash
ansible all -i inventory -m ping
```

**All 3 should show SUCCESS** ✅

---

### Step 5: Create Playbook File 

```bash
vi playbook.yml
```

**Or:**
```bash
nano playbook.yml
```

---

### Step 6: Write Playbook Content 

**Type exactly:**

```yaml
---
- name: Manage files using conditionals
  hosts: all
  become: yes
  tasks:
    - name: Copy blog.txt to App Server 1
      copy:
        src: /usr/src/finance/blog.txt
        dest: /opt/finance/blog.txt
        owner: tony
        group: tony
        mode: '0777'
      when: ansible_nodename == "stapp01.stratos.xfusioncorp.com"
    
    - name: Copy story.txt to App Server 2
      copy:
        src: /usr/src/finance/story.txt
        dest: /opt/finance/story.txt
        owner: steve
        group: steve
        mode: '0777'
      when: ansible_nodename == "stapp02.stratos.xfusioncorp.com"
    
    - name: Copy media.txt to App Server 3
      copy:
        src: /usr/src/finance/media.txt
        dest: /opt/finance/media.txt
        owner: banner
        group: banner
        mode: '0777'
      when: ansible_nodename == "stapp03.stratos.xfusioncorp.com"
```

**CRITICAL:**
- Exact indentation (2 spaces)
- `when` aligned with module name (`copy`)
- No tabs!

---

## Understanding the Playbook

### Play Configuration

```yaml
---
- name: Manage files using conditionals
  hosts: all
  become: yes
```

**hosts: all** = Connect to all 3 servers

**CRITICAL:** Must be `all` (task requirement!)

---

### Understanding `when` Conditionals

```yaml
      when: ansible_nodename == "stapp01.stratos.xfusioncorp.com"
```

**What it does:**
```
when: = Conditional keyword
Execute task ONLY if condition is true

ansible_nodename = Built-in Ansible fact
Contains full hostname (FQDN)

Flow on stapp01:
1. Ansible gathers facts
2. ansible_nodename = "stapp01.stratos.xfusioncorp.com"
3. Condition: "stapp01..." == "stapp01..."
4. Result: TRUE → Execute task ✅

Flow on stapp02:
1. Ansible gathers facts
2. ansible_nodename = "stapp02.stratos.xfusioncorp.com"
3. Condition: "stapp02..." == "stapp01..."
4. Result: FALSE → Skip task 
```

---

### ansible_nodename vs inventory_hostname

```
ansible_nodename:
- Full hostname (FQDN)
- Example: stapp01.stratos.xfusioncorp.com
- From system (uname -n)
- Task requires this! ✅

inventory_hostname:
- Hostname from inventory
- Example: stapp01
- From inventory file
- Previous tasks used this

Both are useful! Use correct one per task!
```

---

### Task Pattern (Server 1 Example)

```yaml
    - name: Copy blog.txt to App Server 1
      copy:
        src: /usr/src/finance/blog.txt
        dest: /opt/finance/blog.txt
        owner: tony
        group: tony
        mode: '0777'
      when: ansible_nodename == "stapp01.stratos.xfusioncorp.com"
```

**Components:**
1. **Task name:** Descriptive
2. **copy module:** File copy
3. **src:** Source on jump host
4. **dest:** Destination on target
5. **owner/group:** File ownership
6. **mode:** Permissions
7. **when:** Conditional filter 

---

### Understanding Each Server's Task

#### Server 1 (stapp01)

```yaml
      when: ansible_nodename == "stapp01.stratos.xfusioncorp.com"
```

- File: blog.txt
- Owner: tony
- Runs ONLY on stapp01 ✅

---

#### Server 2 (stapp02)

```yaml
      when: ansible_nodename == "stapp02.stratos.xfusioncorp.com"
```

- File: story.txt
- Owner: steve
- Runs ONLY on stapp02 ✅

---

#### Server 3 (stapp03)

```yaml
      when: ansible_nodename == "stapp03.stratos.xfusioncorp.com"
```

- File: media.txt
- Owner: banner
- Runs ONLY on stapp03 ✅

---

### Execution Flow

```
Ansible connects to all 3 servers (hosts: all)

On stapp01:
├── Task 1 (blog.txt):
│   └── Check: ansible_nodename == "stapp01..."
│   └── TRUE → Execute ✅ (changed)
├── Task 2 (story.txt):
│   └── Check: ansible_nodename == "stapp02..."
│   └── FALSE → Skip  (skipping)
└── Task 3 (media.txt):
    └── Check: ansible_nodename == "stapp03..."
    └── FALSE → Skip  (skipping)

On stapp02:
├── Task 1 (blog.txt): Skip 
├── Task 2 (story.txt): Execute ✅
└── Task 3 (media.txt): Skip 

On stapp03:
├── Task 1 (blog.txt): Skip 
├── Task 2 (story.txt): Skip 
└── Task 3 (media.txt): Execute ✅

Smart filtering! 
```

---

### Step 7: Save Playbook 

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

### Step 8: Verify Playbook Syntax 

```bash
ansible-playbook playbook.yml --syntax-check
```

**Expected:**
```
playbook: playbook.yml
```

**No errors = Good!** ✅

---

### Step 9: Run Playbook 

```bash
ansible-playbook -i inventory playbook.yml
```

**Expected output:**
```
PLAY [Manage files using conditionals] *****************************************

TASK [Gathering Facts] *********************************************************
ok: [stapp01]
ok: [stapp02]
ok: [stapp03]

TASK [Copy blog.txt to App Server 1] *******************************************
changed: [stapp01]
skipping: [stapp02]
skipping: [stapp03]

TASK [Copy story.txt to App Server 2] ******************************************
skipping: [stapp01]
changed: [stapp02]
skipping: [stapp03]

TASK [Copy media.txt to App Server 3] ******************************************
skipping: [stapp01]
skipping: [stapp02]
changed: [stapp03]

PLAY RECAP *********************************************************************
stapp01                    : ok=2    changed=1    unreachable=0    failed=0    skipped=2
stapp02                    : ok=2    changed=1    unreachable=0    failed=0    skipped=2
stapp03                    : ok=2    changed=1    unreachable=0    failed=0    skipped=2
```

**Perfect:**
- ✅ Each server: changed=1 (its file copied)
- ✅ Each server: skipped=2 (other files skipped)
- ✅ All servers: failed=0

---

## ✅ Verification

### Test 1: Check Files Exist 📄

```bash
ansible stapp01 -i inventory -m shell -a "ls -l /opt/finance/blog.txt" -b
ansible stapp02 -i inventory -m shell -a "ls -l /opt/finance/story.txt" -b
ansible stapp03 -i inventory -m shell -a "ls -l /opt/finance/media.txt" -b
```

**Each should show:**
- Correct filename
- Correct owner (tony, steve, banner)
- Permissions: -rwxrwxrwx (0777)

---

### Test 2: Check Ownership 👤

```bash
ansible all -i inventory -m shell -a "stat -c '%n: %U:%G' /opt/finance/*.txt" -b
```

**Expected:**
- stapp01: tony:tony
- stapp02: steve:steve
- stapp03: banner:banner

---

### Test 3: Check Permissions 🔐

```bash
ansible all -i inventory -m shell -a "stat -c '%n: %a' /opt/finance/*.txt" -b
```

**All should show:** 777

---

### Test 4: Verify Correct Files on Each Server 📋

```bash
ansible stapp01 -i inventory -m shell -a "ls /opt/finance/" -b
ansible stapp02 -i inventory -m shell -a "ls /opt/finance/" -b
ansible stapp03 -i inventory -m shell -a "ls /opt/finance/" -b
```

**Expected:**
- stapp01: blog.txt ONLY
- stapp02: story.txt ONLY
- stapp03: media.txt ONLY

**Each server has its specific file!** ✅

---

## 📊 Complete Workflow

```
1. Navigate to ~/ansible/
   ↓
2. Verify source files exist
   ↓
3. Check inventory
   ↓
4. Test connectivity
   ↓
5. Create playbook.yml
   ↓
6. Set hosts: all
   ↓
7. Task 1: Copy blog.txt with when condition
   ↓
8. Task 2: Copy story.txt with when condition
   ↓
9. Task 3: Copy media.txt with when condition
   ↓
10. Save playbook
   ↓
11. Check syntax
   ↓
12. Run playbook
   ↓
13. Verify "changed" for each server's task
   ↓
14. Verify "skipping" for other tasks
   ↓
15. Check files exist on correct servers
   ↓
16. Verify ownership correct
   ↓
17. Verify permissions 0777
   ↓
✅ Conditionals working perfectly!
```

---

## 🔗 Related Commands

```bash
# Playbook operations
ansible-playbook -i inventory playbook.yml              # Run playbook
ansible-playbook -i inventory playbook.yml -v           # Verbose (see skipped tasks)
ansible-playbook playbook.yml --syntax-check            # Check syntax

# Check facts
ansible all -i inventory -m setup -a "filter=ansible_nodename"     # See ansible_nodename
ansible all -i inventory -m setup -a "filter=ansible_hostname"     # See ansible_hostname

# File verification
ansible all -i inventory -m shell -a "ls -l /opt/finance/" -b      # List files
ansible all -i inventory -m shell -a "stat /opt/finance/*.txt" -b  # Full file info

# Debug conditionals
ansible-playbook -i inventory playbook.yml -vv                      # See condition evaluation
```

---

## 🛠️ Troubleshooting

### Issue: All tasks run on all servers

**Symptom:** No "skipping" in output

**Cause:** `when` conditions missing or wrong

**Fix:**
```yaml
# ✅ Correct - has when
- name: Task
  copy: ...
  when: ansible_nodename == "stapp01..."

# ❌ Wrong - missing when
- name: Task
  copy: ...
  # No when - runs everywhere!
```

---

### Issue: Wrong hostname in condition

**Error:** All tasks skipped on all servers

**Check hostname:**
```bash
ansible all -i inventory -m shell -a "hostname -f" -b
```

**Must match exactly:**
```
stapp01.stratos.xfusioncorp.com  ← Full FQDN
Not: stapp01  ← Short name
```

---

### Issue: Indentation error

**Error:** `did not find expected '-' indicator`

**Cause:** `when` not aligned with module

**Fix:**
```yaml
# ✅ Correct - aligned
    - name: Task
      copy:
        src: ...
      when: condition  ← Same level as "copy"

# ❌ Wrong - not aligned
    - name: Task
      copy:
        src: ...
   when: condition  ← Too far left
```

---

### Issue: Source file not found

**Error:** `Could not find or access '/usr/src/finance/blog.txt'`

**Check files exist:**
```bash
ls -l /usr/src/finance/
```

**Create if missing:**
```bash
sudo touch /usr/src/finance/{blog,story,media}.txt
```

---

## 💡 Best Practices

### 1. Use Correct Variable

```yaml
# ✅ Good - task specifies ansible_nodename
when: ansible_nodename == "stapp01.stratos.xfusioncorp.com"

# ⚠️ Different - inventory_hostname
when: inventory_hostname == "stapp01"
# Works but different variable
```

---

### 2. hosts: all with Conditions

```yaml
# ✅ Good - connect to all, filter with when
- hosts: all
  tasks:
    - copy: ...
      when: ansible_nodename == "..."

# ⚠️ Less flexible - one server only
- hosts: stapp01
  tasks:
    - copy: ...
```

---

### 3. Descriptive Task Names

```yaml
# ✅ Good - clear which server
- name: Copy blog.txt to App Server 1

# ❌ Bad - unclear
- name: Copy file
```

---

### 4. Match Ownership to Server

```yaml
# ✅ Good - correct owner per server
stapp01: owner: tony
stapp02: owner: steve
stapp03: owner: banner

# ❌ Wrong - all same owner
All servers: owner: root
```

---

## 🎯 Key Takeaways

1. **Conditionals** = If-then logic 🔀
2. **when** keyword evaluates conditions 🎯
3. **ansible_nodename** = Full hostname (FQDN) 🏷️
4. **hosts: all** + when = Smart filtering ✅
5. **Skipping** = Normal (condition false) ⏭️
6. **One playbook** for multiple behaviors 📋
7. **Aligned with module** (indentation!) 📏
8. **Different files** per server 📄
9. **Different owners** per server 👤
10. **Efficient automation** 🚀

---

**Day 93 Complete!** 🎉✨

**Remember:** Ansible conditionals let you write ONE playbook that behaves differently on each server - check the server's identity with `ansible_nodename` and use `when` to execute tasks only where appropriate. Smart automation!