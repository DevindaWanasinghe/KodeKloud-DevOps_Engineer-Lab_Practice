# Day 92: Managing Jinja2 Templates Using Ansible 🎨

## 📋 Task Overview
Create a Jinja2 template for index.html that dynamically displays the server name using Ansible variables.

**Requirements:**
- Update playbook to target App Server 2 (stapp02)
- Create Jinja2 template: `index.html.j2`
- Use `{{ inventory_hostname }}` variable (no hardcoding!)
- Deploy to `/var/www/html/index.html`
- Permissions: 0777
- Owner: sudo user of server (steve for stapp02)

---

##  What Are We Doing and Why?

### What are Jinja2 Templates? 

**Jinja2 = Template engine with variables**

```
Think of Mail Merge in Word 

Without templates:
Letter 1: Dear John, ...
Letter 2: Dear Sarah, ...
Letter 3: Dear Mike, ...
= 100 different letters! 

With templates:
Dear {{ name }}, ...
Data: John, Sarah, Mike...
= One template, 100 personalized letters! 

Jinja2 = Mail Merge for configuration files!
```

---

### Why Use Templates? 

```
Scenario: 100 servers need config files

Manual approach:
Server 1: hostname=server1 (manual edit)
Server 2: hostname=server2 (manual edit)
Server 3: hostname=server3 (manual edit)
...
= 100 different files! ❌
= Typos! ❌
= Nightmare to maintain! ❌

Template approach:
One template: hostname={{ inventory_hostname }}
Ansible fills in: server1, server2, server3...
= One file for all servers! ✅
= No typos! ✅
= Easy to maintain! ✅

Automation magic!
```

---

### Real-World Analogy 

```
Name Tags at Conference 

Without templates:
Pre-print 1000 name tags
Hope people's names match ❌
Waste if someone doesn't show ❌

With templates:
Blank name tag template
"Hello, my name is ________"
Fill in at registration ✅
Print only what needed ✅

Jinja2 = Fill-in-the-blank for servers!
```

---

## Architecture

```
Jump Host (thor)
    ├── ~/ansible/
    │   ├── playbook.yml (update to target stapp02)
    │   ├── inventory (exists)
    │   └── role/httpd/
    │       ├── templates/
    │       │   └── index.html.j2 (create template)
    │       └── tasks/
    │           └── main.yml (add template task)
    └── Runs Ansible
        ↓
    Processes template with variables
        ↓
    Deploys to App Server 2 (stapp02)
        ↓
App Server 2 (stapp02)
    └── /var/www/html/index.html
        Content: "This file was created using Ansible on stapp02"
        Owner: steve:steve
        Mode: 0777
```

---

## Server Information

| Server | IP Address | Hostname | Username | Password | Sudo User |
|--------|-----------|----------|----------|----------|-----------|
| Jump Host | Dynamic | jump_host | thor | mjolnir123 | thor |
| App Server 2 | 172.16.238.11 | stapp02 | steve | Am3ric@ | steve |

---

## Implementation Steps

### Step 1: Navigate to Ansible Directory 

```bash
cd ~/ansible/
```

**Verify location:**
```bash
pwd
# Output: /home/thor/ansible
```

---

### Step 2: Check Existing Structure 

```bash
ls -la role/httpd/
```

**Should show:**
```
templates/  (directory)
tasks/      (directory)
```

---

### Step 3: Update Playbook 

```bash
vi ~/ansible/playbook.yml
```

**Replace content with:**

```yaml
---
- hosts: stapp02
  become: yes
  roles:
    - httpd
```

---

## Understanding the Playbook

### Complete Playbook Structure

```yaml
---
- hosts: stapp02
  become: yes
  roles:
    - httpd
```

---

#### hosts: stapp02

```yaml
- hosts: stapp02
```

**What it means:**
```
hosts: stapp02 = Target only App Server 2
Only this server will be configured

Why specific server:
Task says: "run on App Server 2"
Not all servers, just stapp02 ✅

Alternatives:
- hosts: all (all servers)
- hosts: stapp01,stapp02,stapp03 (multiple)
- hosts: stapp02 (single) ✅ Our task!
```

---

#### become: yes

```yaml
  become: yes
```

**Sudo privileges** for installing/configuring

---

#### roles: - httpd

```yaml
  roles:
    - httpd
```

**What it means:**
```
roles: = Use Ansible role
httpd = Role name

Ansible looks for:
~/ansible/role/httpd/

Inside role:
- tasks/main.yml (tasks to run)
- templates/ (Jinja2 templates)
- files/ (static files)
- handlers/ (event handlers)
- vars/ (variables)
```

---

### Step 4: Create Jinja2 Template 🎨

```bash
vi /home/thor/ansible/role/httpd/templates/index.html.j2
```

**Type exactly:**

```jinja2
This file was created using Ansible on {{ inventory_hostname }}
```

**⚠️ CRITICAL: Use {{ }}** double curly braces!

---

## 🔍 Understanding Jinja2 Template

### Template Content

```jinja2
This file was created using Ansible on {{ inventory_hostname }}
```

---

### Jinja2 Syntax

```jinja2
{{ variable_name }}
```

**What it is:**
```
{{ }} = Jinja2 variable syntax
Double curly braces required
Ansible replaces with actual value

Flow:
Template: {{ inventory_hostname }}
Ansible processes on stapp02
Ansible reads: inventory_hostname = "stapp02"
Replaces: {{ inventory_hostname }} → stapp02
Final: "This file was created using Ansible on stapp02"
```

---

### inventory_hostname Variable

```jinja2
{{ inventory_hostname }}
```

**What it is:**
```
inventory_hostname = Built-in Ansible variable
Contains hostname from inventory file

For stapp02:
inventory_hostname = "stapp02"

For stapp01:
inventory_hostname = "stapp01"

Automatically set by Ansible! ✅
No manual configuration needed!
```

---

### Why Not Hardcode?

```jinja2
# ❌ Wrong - hardcoded
This file was created using Ansible on stapp02

Problem:
- Doesn't work on other servers ❌
- Must create separate file for each server ❌
- Defeats purpose of templates ❌

# ✅ Correct - dynamic
This file was created using Ansible on {{ inventory_hostname }}

Benefits:
- Works on any server ✅
- One template for all ✅
- True automation! ✅
```

---

### Template Processing Flow

```
1. Template file (index.html.j2):
   "This file was created using Ansible on {{ inventory_hostname }}"
   
2. Ansible processes template:
   Current server: stapp02
   inventory_hostname = "stapp02"
   
3. Variable replacement:
   {{ inventory_hostname }} → stapp02
   
4. Final file (index.html):
   "This file was created using Ansible on stapp02"
   
5. Deployed to server ✅
```

---

### Step 5: Add Template Task to Role 📋

```bash
vi /home/thor/ansible/role/httpd/tasks/main.yml
```

**Add at the end:**

```yaml
- name: Create index.html from template
  template:
    src: index.html.j2
    dest: /var/www/html/index.html
    mode: '0777'
    owner: "{{ ansible_user }}"
    group: "{{ ansible_user }}"
```

---

## 🔍 Understanding the Template Task

### Complete Task Structure

```yaml
- name: Create index.html from template
  template:
    src: index.html.j2
    dest: /var/www/html/index.html
    mode: '0777'
    owner: "{{ ansible_user }}"
    group: "{{ ansible_user }}"
```

---

### template Module

```yaml
  template:
```

**What it is:**
```
template = Ansible module for Jinja2 templates
Processes .j2 files
Replaces variables
Deploys to destination

vs copy module:
- copy: Copies file as-is
- template: Processes variables first ✅
```

---

### src Parameter

```yaml
    src: index.html.j2
```

**Source template:**
```
src: index.html.j2 = Template filename
Ansible looks in: role/httpd/templates/
Full path: ~/ansible/role/httpd/templates/index.html.j2

Must be .j2 extension! ✅
```

---

### dest Parameter

```yaml
    dest: /var/www/html/index.html
```

**Destination on target server:**
```
dest: /var/www/html/index.html
Apache's default document root
Web server serves this file

No .j2 extension in destination! ✅
Final file: index.html (not index.html.j2)
```

---

### mode: '0777'

```yaml
    mode: '0777'
```

**File permissions:**
```
0777
│││└ Others: read+write+execute (7 = 4+2+1)
││└─ Group: read+write+execute (7 = 4+2+1)
│└── Owner: read+write+execute (7 = 4+2+1)
└─── Special: none (0)

All permissions for everyone!
rwxrwxrwx

Note: Very permissive!
Usually 0644 or 0755 in production
But task requires 0777 ✅
```

---

### owner and group

```yaml
    owner: "{{ ansible_user }}"
    group: "{{ ansible_user }}"
```

**Dynamic ownership:**
```
ansible_user = Current SSH user
For stapp02: ansible_user = "steve"

Becomes:
owner: steve
group: steve

Why use variable:
- Works on any server ✅
- No hardcoding ✅
- Correct user automatically ✅

Task requirement:
"respective sudo user of the server"
stapp02 sudo user = steve ✅
```

---

### ansible_user Variable

```yaml
"{{ ansible_user }}"
```

**What it is:**
```
ansible_user = Ansible built-in variable
Contains SSH username for connection

From inventory:
stapp02 ansible_user=steve
Therefore: ansible_user = "steve"

Automatic! No manual configuration! ✅
```

---

### Step 6: Save All Files 💾

**Save playbook:**
```
vi ~/ansible/playbook.yml
Press Esc, type :wq, Enter
```

**Save template:**
```
vi /home/thor/ansible/role/httpd/templates/index.html.j2
Press Esc, type :wq, Enter
```

**Save task:**
```
vi /home/thor/ansible/role/httpd/tasks/main.yml
Press Esc, type :wq, Enter
```

---

### Step 7: Verify File Structure 🔍

```bash
tree ~/ansible/role/httpd/
```

**Expected structure:**
```
~/ansible/role/httpd/
├── tasks/
│   └── main.yml (contains template task)
└── templates/
    └── index.html.j2 (contains Jinja2 template)
```

---

### Step 8: Check Inventory 👀

```bash
cat ~/ansible/inventory
```

**Should contain stapp02** with credentials

---

### Step 9: Test Connectivity 🧪

```bash
ansible stapp02 -i ~/ansible/inventory -m ping
```

**Should show SUCCESS** ✅

---

### Step 10: Run Playbook 🚀

```bash
cd ~/ansible/
ansible-playbook -i inventory playbook.yml
```

**Expected output:**
```
PLAY [stapp02] *****************************************************************

TASK [Gathering Facts] *********************************************************
ok: [stapp02]

TASK [httpd : Create index.html from template] *********************************
changed: [stapp02]

PLAY RECAP *********************************************************************
stapp02                    : ok=2    changed=1    unreachable=0    failed=0
```

**Success!** ✅

---

## ✅ Verification

### Test 1: Check File Exists 📄

```bash
ansible stapp02 -i inventory -m shell -a "ls -l /var/www/html/index.html" -b
```

**Expected:**
```
-rwxrwxrwx 1 steve steve XXX Dec 20 10:30 /var/www/html/index.html
```

**Verify:**
- ✅ Permissions: -rwxrwxrwx (0777)
- ✅ Owner: steve
- ✅ Group: steve

---

### Test 2: Check File Content 📝

```bash
ansible stapp02 -i inventory -m shell -a "cat /var/www/html/index.html" -b
```

**Expected:**
```
This file was created using Ansible on stapp02
```

**⚠️ Must say "stapp02"** not {{ inventory_hostname }}!

---

### Test 3: Verify Variable Replacement ✅

**Content should be:**
```
This file was created using Ansible on stapp02
                                         ↑
                               Server name filled in!
```

**NOT:**
```
This file was created using Ansible on {{ inventory_hostname }}
                                         ↑
                                    Variable not replaced! ❌
```

---

### Test 4: Test via Web Server 🌐

```bash
ansible stapp02 -i inventory -m shell -a "curl http://localhost" -b
```

**Expected:**
```
This file was created using Ansible on stapp02
```

**Web server serving templated content!** ✅

---

## 📊 Complete Workflow

```
1. Navigate to ~/ansible/
   ↓
2. Update playbook.yml (target stapp02)
   ↓
3. Create template: index.html.j2
   ↓
4. Add variable: {{ inventory_hostname }}
   ↓
5. Add task to role/httpd/tasks/main.yml
   ↓
6. Use template module
   ↓
7. Set src: index.html.j2
   ↓
8. Set dest: /var/www/html/index.html
   ↓
9. Set mode: '0777'
   ↓
10. Set owner/group: {{ ansible_user }}
   ↓
11. Save all files
   ↓
12. Verify file structure
   ↓
13. Test connectivity
   ↓
14. Run playbook
   ↓
15. Verify file deployed
   ↓
16. Verify content has "stapp02" (not variable)
   ↓
✅ Jinja2 template working!
```

---

## 🔗 Related Commands

```bash
# Playbook operations
ansible-playbook -i inventory playbook.yml              # Run playbook
ansible-playbook -i inventory playbook.yml -v           # Verbose
ansible-playbook playbook.yml --syntax-check            # Check syntax

# File verification
ansible stapp02 -i inventory -m shell -a "cat /var/www/html/index.html" -b      # View content
ansible stapp02 -i inventory -m shell -a "ls -l /var/www/html/index.html" -b    # Check permissions
ansible stapp02 -i inventory -m shell -a "stat /var/www/html/index.html" -b     # Full file info

# Template testing
ansible stapp02 -i inventory -m debug -a "var=inventory_hostname"               # Check variable
ansible stapp02 -i inventory -m debug -a "var=ansible_user"                     # Check user
```

---

## 🛠️ Troubleshooting

### Issue: Variable not replaced

**Symptom:** File contains `{{ inventory_hostname }}` literally

**Causes:**

#### Used copy instead of template

```yaml
# ❌ Wrong - copy doesn't process variables
copy:
  src: index.html.j2
  dest: /var/www/html/index.html

# ✅ Correct - template processes variables
template:
  src: index.html.j2
  dest: /var/www/html/index.html
```

#### Wrong brackets

```jinja2
# ❌ Wrong - single brackets
This file was created on { inventory_hostname }

# ✅ Correct - double brackets
This file was created on {{ inventory_hostname }}
```

---

### Issue: Template file not found

**Error:** `Could not find or access 'index.html.j2'`

**Cause:** Template not in templates/ directory

**Fix:**
```bash
# Check location
ls -la ~/ansible/role/httpd/templates/index.html.j2

# Must be in templates/ directory!
# Not in tasks/ or files/
```

---

### Issue: Wrong ownership

**Symptom:** File owned by root, not steve

**Cause:** Missing or wrong owner/group parameters

**Fix:**
```yaml
# ✅ Correct - dynamic ownership
template:
  owner: "{{ ansible_user }}"
  group: "{{ ansible_user }}"

# ❌ Wrong - hardcoded or missing
template:
  # Missing owner/group
```

---

### Issue: Role not found

**Error:** `the role 'httpd' was not found`

**Check structure:**
```bash
ls -la ~/ansible/role/httpd/
# Must have tasks/ and templates/ directories
```

---

## 💡 Best Practices

### 1. Use Variables Not Hardcoding

```jinja2
# ✅ Good - dynamic
on {{ inventory_hostname }}

# ❌ Bad - hardcoded
on stapp02
```

---

### 2. Always Use template Module for .j2 Files

```yaml
# ✅ Correct - processes variables
template:
  src: file.j2

# ❌ Wrong - doesn't process variables
copy:
  src: file.j2
```

---

### 3. Set All File Attributes

```yaml
# ✅ Complete - all attributes
template:
  src: file.j2
  dest: /path/to/file
  mode: '0777'
  owner: "{{ ansible_user }}"
  group: "{{ ansible_user }}"

# ⚠️ Incomplete - defaults used
template:
  src: file.j2
  dest: /path/to/file
```

---

### 4. Use Quotes for Modes

```yaml
# ✅ Correct - quoted
mode: '0777'

# ⚠️ May cause issues - unquoted
mode: 0777  # Treated as octal number
```

---

## 🎯 Key Takeaways

1. **Jinja2** = Template engine with variables 🎨
2. **{{ variable }}** = Variable syntax (double braces!) 🔄
3. **inventory_hostname** = Current server name 🏷️
4. **ansible_user** = SSH username 👤
5. **template module** processes .j2 files 🔧
6. **.j2 extension** for templates only 📝
7. **src** from templates/ directory 📁
8. **dest** without .j2 extension ✅
9. **Variables replaced** at deployment time ⚡
10. **One template** for many servers! 🚀

---

**Day 92 Complete!** 🎉✨

**Remember:** Jinja2 templates let you create one file that works for all servers by using variables like {{ inventory_hostname }} and {{ ansible_user }}. Ansible replaces these variables with actual values when deploying - true infrastructure as code!