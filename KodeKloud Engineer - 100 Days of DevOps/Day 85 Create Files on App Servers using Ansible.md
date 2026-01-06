# Day 85: Create Files on App Servers using Ansible 🤖

## Task Overview

Use Ansible automation to create files on multiple remote servers simultaneously. This introduces Infrastructure as Code (IaC) concepts where you define desired server states in configuration files.

## Objectives

- Create Ansible inventory file with all app servers
- Write Ansible playbook to create `/opt/app.txt` on all servers
- Set file permissions to 0777
- Set different owners per server (tony, steve, banner)
- Run playbook to automate file creation

## What You'll Learn

- Ansible basics and concepts
- Inventory file structure
- Playbook YAML syntax
- File module usage
- Variable substitution
- Privilege escalation (become)
- Multi-server automation

## What is Ansible and Why Use It?

**Ansible** is like a **remote control for servers** 🎮

**The Traditional Way** (Manual):
```
1. SSH to server 1 → create file → set permissions
2. SSH to server 2 → create file → set permissions
3. SSH to server 3 → create file → set permissions
= 30+ minutes, prone to mistakes
```

**The Ansible Way** (Automated):
```
1. Write instructions once
2. Run one command
3. Ansible does everything on all servers
= 2 minutes, zero mistakes
```

### Why Ansible?

-  **Speed** - Manage 100 servers as easily as 1
-  **Consistency** - Same exact result on every server
-  **Documentation** - Playbook shows what you did
-  **Repeatable** - Run multiple times safely
-  **Safety** - Test before applying
-  **Tracking** - See what changed where

### Key Ansible Concepts

**Inventory**  = Address book (list of servers)
**Playbook**  = Instruction manual (what to do)
**Task**  = Single action (create file, install package)
**Module**  = Ansible's built-in tools (file, copy, yum)
**Host**  = Target server

##  Prerequisites

- Access to Jump Host (thor/mjolnir123)
- SSH access to all app servers
- Ansible installed (usually pre-installed on Jump Host)
- Basic understanding of YAML

##  Infrastructure Overview

| Server | IP | Hostname | User | Password | Purpose |
|--------|----|----|----------|---------|---------|
| App Server 1 | 172.16.238.10 | stapp01 | tony | Ir0nM@n | Target server |
| App Server 2 | 172.16.238.11 | stapp02 | steve | Am3ric@ | Target server |
| App Server 3 | 172.16.238.12 | stapp03 | banner | BigGr33n | Target server |
| Jump Host | Dynamic | jump_host | thor | mjolnir123 | Ansible control node |

## 📝 Step-by-Step Implementation

### Step 1: Login to Jump Host 

```bash
# Login credentials
User: thor
Password: mjolnir123
```

**Why Jump Host?**
- Central control point for all servers
- Ansible installed and configured
- Can reach all app servers

### Step 2: Create Project Directory 

```bash
# Create the playbook directory
mkdir -p ~/playbook

# Navigate into it
cd ~/playbook

# Verify you're in the right place
pwd
# Should show: /home/thor/playbook
```

**Why organize in a directory?**
- Keeps related files together
- Easy to find and manage
- Professional practice

### Step 3: Create Inventory File 

**What is an inventory?**
- List of servers Ansible will manage
- Contains connection details
- Groups servers for organization

**Create the file**:
```bash
vi ~/playbook/inventory
```

**Press `i` for insert mode, then paste**:

```ini
stapp01 ansible_host=172.16.238.10 ansible_user=tony ansible_ssh_pass=Ir0nM@n
stapp02 ansible_host=172.16.238.11 ansible_user=steve ansible_ssh_pass=Am3ric@
stapp03 ansible_host=172.16.238.12 ansible_user=banner ansible_ssh_pass=BigGr33n
```

**Save and exit**:
- Press `Esc`
- Type `:wq`
- Press `Enter`

**Breaking down the inventory format**:
```ini
stapp01                          # Server alias (nickname)
ansible_host=172.16.238.10       # IP address
ansible_user=tony                # SSH username
ansible_ssh_pass=Ir0nM@n         # SSH password
```

**Alternative format with groups** (also valid):
```ini
[app_servers]
stapp01 ansible_host=172.16.238.10 ansible_user=tony ansible_ssh_pass=Ir0nM@n
stapp02 ansible_host=172.16.238.11 ansible_user=steve ansible_ssh_pass=Am3ric@
stapp03 ansible_host=172.16.238.12 ansible_user=banner ansible_ssh_pass=BigGr33n
```

### Step 4: Verify Inventory 

**Test connectivity to all servers**:
```bash
# Ping all servers
ansible -i inventory all -m ping

# Expected output (green = success):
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

**If ping fails**:
- Check IP addresses
- Verify passwords
- Ensure SSH access works

**Manual SSH test** (if needed):
```bash
ssh tony@172.16.238.10
# Password: Ir0nM@n
# If this works, Ansible should work
```

### Step 5: Create Ansible Playbook 

**What is a playbook?**
- YAML file with instructions
- Describes desired state
- Runs tasks in order
- Idempotent (safe to run multiple times)

**Create the file**:
```bash
vi ~/playbook/playbook.yml
```

**Press `i` for insert mode, then paste**:

```yaml
---
- name: Create a file on App Servers
  hosts: all
  become: yes
  tasks:
    - name: Create an empty file at /opt/app.txt
      ansible.builtin.file:
        path: /opt/app.txt
        state: touch
        mode: '0777'
        owner: "{{ ansible_user }}"
        group: "{{ ansible_user }}"
```

**Save and exit**:
- Press `Esc`
- Type `:wq`
- Press `Enter`

### Breaking Down the Playbook 🔍

**Line-by-line explanation**:

```yaml
---                                    # YAML document start
- name: Create a file on App Servers   # Play description
  hosts: all                           # Run on all inventory hosts
  become: yes                          # Use sudo/root privileges
  tasks:                               # List of tasks to execute
    - name: Create an empty file...   # Task description
      ansible.builtin.file:            # Use the 'file' module
        path: /opt/app.txt             # File location
        state: touch                   # Create if doesn't exist
        mode: '0777'                   # Permissions (rwxrwxrwx)
        owner: "{{ ansible_user }}"    # Set owner (variable)
        group: "{{ ansible_user }}"    # Set group (variable)
```

**Key elements explained**:

**`hosts: all`**:
- Targets all servers in inventory
- Could also use: `app_servers` (if you used groups)
- Or specific server: `stapp01`

**`become: yes`**:
- Elevates privileges to root/sudo
- Required to write to `/opt` directory
- Like using `sudo` in commands

**`state: touch`**:
- Creates file if it doesn't exist
- Updates timestamp if it does exist
- Idempotent (safe to run multiple times)

**`mode: '0777'`**:
- `0` = octal notation
- `7` (owner) = read(4) + write(2) + execute(1)
- `7` (group) = read(4) + write(2) + execute(1)
- `7` (others) = read(4) + write(2) + execute(1)
- Result: Everyone can read, write, execute

**`owner: "{{ ansible_user }}"`**:
- `{{ }}` = Variable placeholder
- `ansible_user` = User from inventory
- On stapp01: becomes `tony`
- On stapp02: becomes `steve`
- On stapp03: becomes `banner`
- Smart automation!

### Step 6: Validate YAML Syntax 

**Check for syntax errors** (optional but recommended):
```bash
# Install yamllint if available
sudo yum install -y yamllint

# Check syntax
yamllint playbook.yml

# Or use Ansible's syntax check
ansible-playbook --syntax-check -i inventory playbook.yml
```

**Common YAML mistakes to avoid**:
- ❌ Using tabs (use spaces only)
- ❌ Inconsistent indentation
- ❌ Missing colons after keys
- ❌ Wrong number of spaces (use 2 or 4 consistently)

### Step 7: Run the Playbook 

**Execute the playbook**:
```bash
cd ~/playbook
ansible-playbook -i inventory playbook.yml
```

**Expected output**:
```
PLAY [Create a file on App Servers] ******************************************

TASK [Gathering Facts] *******************************************************
ok: [stapp01]
ok: [stapp02]
ok: [stapp03]

TASK [Create an empty file at /opt/app.txt] **********************************
changed: [stapp01]
changed: [stapp02]
changed: [stapp03]

PLAY RECAP *******************************************************************
stapp01          : ok=2    changed=1    unreachable=0    failed=0    skipped=0
stapp02          : ok=2    changed=1    unreachable=0    failed=0    skipped=0
stapp03          : ok=2    changed=1    unreachable=0    failed=0    skipped=0
```

**Understanding the output**:

**Colors mean**:
- 🟢 **Green** = Task completed successfully, no changes
- 🟡 **Yellow** = Task completed successfully, made changes
- 🔴 **Red** = Task failed

**PLAY RECAP shows**:
- `ok=2` - Two tasks succeeded (Gathering Facts + Create file)
- `changed=1` - One task made changes
- `unreachable=0` - All servers accessible
- `failed=0` - No failures

### Step 8: Verify File Creation 🔍

**Method 1: Ansible ad-hoc command**:
```bash
# Check if file exists on all servers
ansible -i inventory all -m shell -a "ls -la /opt/app.txt" --become

# Expected output for each server:
-rwxrwxrwx 1 tony tony 0 Jan 05 10:30 /opt/app.txt
-rwxrwxrwx 1 steve steve 0 Jan 05 10:30 /opt/app.txt
-rwxrwxrwx 1 banner banner 0 Jan 05 10:30 /opt/app.txt
```

**Method 2: Manual SSH verification**:
```bash
# Check on stapp01
ssh tony@172.16.238.10 "ls -la /opt/app.txt"
# Should show: -rwxrwxrwx 1 tony tony 0 ... /opt/app.txt

# Check on stapp02
ssh steve@172.16.238.11 "ls -la /opt/app.txt"
# Should show: -rwxrwxrwx 1 steve steve 0 ... /opt/app.txt

# Check on stapp03
ssh banner@172.16.238.12 "ls -la /opt/app.txt"
# Should show: -rwxrwxrwx 1 banner banner 0 ... /opt/app.txt
```

**Method 3: Using Ansible facts**:
```bash
# Get file stats
ansible -i inventory all -m stat -a "path=/opt/app.txt" --become
```

### Step 9: Test Idempotency 🔄

**Run playbook again**:
```bash
ansible-playbook -i inventory playbook.yml
```

**Expected output** (second run):
```
TASK [Create an empty file at /opt/app.txt] **********************************
ok: [stapp01]
ok: [stapp02]
ok: [stapp03]
```

**Notice**: Changed from "changed" to "ok"
- File already exists with correct settings
- Ansible detects this and skips changes
- This is **idempotency** - safe to run multiple times

## 🎓 Understanding Ansible Concepts

### Idempotency 🔄

**Definition**: Running the same operation multiple times produces the same result.

**Example**:
```
Run 1: File doesn't exist → Created (changed)
Run 2: File exists → Nothing to do (ok)
Run 3: File exists → Nothing to do (ok)
```

**Why this matters**:
- Safe to run playbooks repeatedly
- Won't break existing configurations
- Only changes what needs changing

### Variables in Ansible 🔢

**Built-in variables used**:
- `{{ ansible_user }}` - Username from inventory
- `{{ ansible_host }}` - IP address from inventory

**Other useful variables**:
- `{{ ansible_hostname }}` - Server hostname
- `{{ ansible_distribution }}` - OS type (CentOS, Ubuntu)
- `{{ ansible_os_family }}` - OS family (RedHat, Debian)

**Custom variables example**:
```yaml
- name: Example with custom variables
  hosts: all
  vars:
    file_path: /opt/app.txt
    file_mode: '0777'
  tasks:
    - name: Create file
      ansible.builtin.file:
        path: "{{ file_path }}"
        mode: "{{ file_mode }}"
```

### Ansible Modules 🔧

**File module options**:
```yaml
ansible.builtin.file:
  path: /path/to/file        # Required: file location
  state: touch               # Action: touch, directory, absent, link
  mode: '0755'               # Permissions
  owner: username            # File owner
  group: groupname           # File group
  recurse: yes               # For directories
```

**Common modules**:
- `file` - Manage files/directories
- `copy` - Copy files to remote hosts
- `template` - Copy templates with variables
- `yum`/`apt` - Install packages
- `service` - Manage services
- `user` - Manage users
- `shell` - Run shell commands

## 🔍 Complete Architecture

```
Jump Host (Control Node)
    ↓
Ansible Playbook (playbook.yml)
    ↓
Reads Inventory (inventory)
    ↓
Connects to servers via SSH
    ↓
┌─────────┬─────────┬─────────┐
↓         ↓         ↓         ↓
stapp01   stapp02   stapp03
(tony)    (steve)   (banner)
    ↓         ↓         ↓
Creates /opt/app.txt with:
- Permissions: 0777
- Owner: respective user
- Group: respective user
```

## ⚠️ Troubleshooting Guide

### Error 1: Could not match supplied host pattern

**Error**: `[WARNING]: Could not match supplied host pattern`

**Cause**: Inventory file issues

**Fixes**:
```bash
# Check inventory syntax
cat inventory

# Test with ping
ansible -i inventory all -m ping

# Verify file location
ls -la ~/playbook/inventory
```

### Error 2: Permission denied (SSH)

**Error**: `Permission denied (publickey,password)`

**Causes**:
- Wrong password
- Wrong username
- SSH not allowing password auth

**Fixes**:
```bash
# Test SSH manually
ssh tony@172.16.238.10

# Check inventory passwords
cat inventory

# Verify credentials from infrastructure table
```

### Error 3: Permission denied (file creation)

**Error**: `Permission denied` when creating file

**Cause**: Not using `become: yes`

**Fix**: Ensure playbook has:
```yaml
- name: Create a file on App Servers
  hosts: all
  become: yes              # THIS IS REQUIRED
```

### Error 4: YAML syntax error

**Error**: `YAML syntax error`

**Causes**:
- Tabs instead of spaces
- Wrong indentation
- Missing colons

**Fixes**:
```bash
# Check syntax
ansible-playbook --syntax-check -i inventory playbook.yml

# Common issues:
# ❌ Using tabs
# ✅ Use spaces only

# ❌ Wrong indentation
  tasks:
 - name: Task           # Wrong: 1 space
# ✅ Correct indentation
  tasks:
    - name: Task        # Correct: 4 spaces or 2 spaces consistent
```

### Error 5: Module not found

**Error**: `module ... not found`

**Cause**: Wrong module name or Ansible version

**Fix**: Use full module name:
```yaml
# Old style (deprecated)
- file:

# New style (recommended)
- ansible.builtin.file:
```

## 🎓 Key Concepts Learned

1. **Ansible Basics** - Automation tool for managing servers
2. **Inventory Files** - Organizing and connecting to servers
3. **Playbooks** - YAML files with automation instructions
4. **Modules** - Built-in Ansible functions (file, copy, yum)
5. **Variables** - Dynamic values (ansible_user)
6. **Privilege Escalation** - Using become for sudo
7. **Idempotency** - Safe repeated execution
8. **YAML Syntax** - Structured configuration format

## 💡 Best Practices

### Inventory Management 📋
- ✅ Use meaningful server names
- ✅ Group related servers
- ✅ Use variables for common settings
- ✅ Keep passwords in vault (production)
- ✅ Document server purposes

### Playbook Design 📖
- ✅ Use descriptive task names
- ✅ Add comments for complex logic
- ✅ Keep playbooks focused and simple
- ✅ Test before running on production
- ✅ Use variables for reusability

### Security 🔒
- ✅ Use Ansible Vault for passwords (production)
- ✅ Use SSH keys instead of passwords
- ✅ Limit sudo permissions
- ✅ Run with least privilege
- ✅ Audit playbook execution

## 📊 File Permissions Guide

**Understanding 0777**:
```
0    7         7         7
│    │         │         │
│    │         │         └─ Others: rwx (4+2+1=7)
│    │         └───────── Group: rwx (4+2+1=7)
│    └─────────────────── Owner: rwx (4+2+1=7)
└──────────────────────── Special bits

r (read)    = 4
w (write)   = 2
x (execute) = 1
```

**Common permission values**:
- `0644` - Owner: rw, Others: r (typical file)
- `0755` - Owner: rwx, Others: rx (typical directory/script)
- `0777` - Everyone: rwx (open permissions)
- `0600` - Owner: rw, Others: none (private file)

## ✅ Validation Checklist

- [ ] Jump Host access confirmed
- [ ] Directory `~/playbook` created
- [ ] Inventory file created at `~/playbook/inventory`
- [ ] All 3 app servers in inventory
- [ ] Correct IPs, usernames, passwords
- [ ] Playbook created at `~/playbook/playbook.yml`
- [ ] YAML syntax valid
- [ ] File path is `/opt/app.txt`
- [ ] Permissions set to `0777`
- [ ] Owner uses `ansible_user` variable
- [ ] `become: yes` included
- [ ] Ansible ping test successful
- [ ] Playbook runs without errors
- [ ] Files created on all servers
- [ ] Correct owners (tony, steve, banner)
- [ ] Correct permissions (0777)
- [ ] Second run shows idempotency

## 🎉 Success Criteria

- Inventory file at `~/playbook/inventory` with all 3 servers
- Playbook at `~/playbook/playbook.yml`
- File `/opt/app.txt` created on all app servers
- Permissions: `0777` (rwxrwxrwx)
- Owner on stapp01: `tony`
- Owner on stapp02: `steve`
- Owner on stapp03: `banner`
- Playbook runs successfully with command:
  `ansible-playbook -i inventory playbook.yml`

## 📌 Important Notes

- **YAML is space-sensitive** - Use consistent indentation
- **No tabs allowed** - Only spaces in YAML files
- **become: yes required** - For writing to /opt
- **Quotes on mode** - Use '0777' not 0777
- **Variable syntax** - `"{{ ansible_user }}"` with quotes
- **Idempotency** - Playbook safe to run multiple times
- **Inventory location** - Must match command (-i inventory)

## 🔗 Additional Resources

- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible File Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/file_module.html)
- [YAML Syntax Guide](https://yaml.org/spec/1.2/spec.html)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)

---

**Day 85 Complete! You've successfully automated file creation across multiple servers with Ansible! 🎊**