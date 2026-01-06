# Day 87: Ansible Install Package 📦

## Task Overview

Use Ansible automation to install the samba package on all app servers simultaneously. This demonstrates package management across multiple servers using Ansible's yum module.

## Objectives

- Create Ansible inventory with all app servers
- Write playbook to install samba package
- Use yum module for package management
- Handle privilege escalation with become
- Manage resource constraints in lab environments
- Verify successful package installation

## What You'll Learn

- Ansible yum module usage
- Package installation automation
- Privilege escalation (sudo)
- Serial execution for resource management
- Error handling and troubleshooting
- Module failure debugging
- Best practices for lab environments

## What is This Task and Why?

**The Challenge**: Install software on multiple servers

**Manual Way** (Traditional):
```
1. SSH to server 1 → sudo yum install samba → wait
2. SSH to server 2 → sudo yum install samba → wait  
3. SSH to server 3 → sudo yum install samba → wait
= 30+ minutes, boring, error-prone
```

**Ansible Way** (Automated):
```
1. Write playbook once
2. Run one command
3. Ansible installs on all servers
= 2-5 minutes, accurate, repeatable
```

### Why Use Ansible for Packages?

-  **Speed** - Install on 100 servers as fast as 1
-  **Consistency** - Same package version everywhere
-  **Documentation** - Playbook shows what's installed
-  **Idempotency** - Safe to run multiple times
-  **Reporting** - See what changed where
-  **Rollback** - Easy to uninstall if needed

### What is Samba?

**Samba** = File sharing service
- Allows Linux servers to share files with Windows
- Used in mixed OS environments
- Common in enterprise networks

##  Prerequisites

- Access to Jump Host (thor/mjolnir123)
- SSH access to all app servers
- Ansible installed on Jump Host
- Sudo privileges on app servers

## Infrastructure Overview

| Server | IP | User | Password | Purpose |
|--------|----|----|----------|---------|
| Jump Host | Dynamic | thor | mjolnir123 | Ansible controller |
| App Server 1 | 172.16.238.10 | tony | Ir0nM@n | Target server |
| App Server 2 | 172.16.238.11 | steve | Am3ric@ | Target server |
| App Server 3 | 172.16.238.12 | banner | BigGr33n | Target server |

## 📝 Step-by-Step Implementation

### Step 1: Login and Prepare Directory 

```bash
# Login to Jump Host
User: thor
Password: mjolnir123

# Create project directory
mkdir -p /home/thor/playbook

# Navigate into it
cd /home/thor/playbook

# Verify location
pwd
# Should show: /home/thor/playbook
```

### Step 2: Create Inventory File 

**Create the inventory**:
```bash
vi /home/thor/playbook/inventory
```

**Press `i` for insert mode, then paste**:

```ini
[app_servers]
stapp01 ansible_host=172.16.238.10 ansible_user=tony ansible_password=Ir0nM@n
stapp02 ansible_host=172.16.238.11 ansible_user=steve ansible_password=Am3ric@
stapp03 ansible_host=172.16.238.12 ansible_user=banner ansible_password=BigGr33n
```

**Save and exit**:
- Press `Esc`
- Type `:wq`
- Press `Enter`

**Why this format?**

```ini
[app_servers]                    # Group name for organization
stapp01                          # Server alias
ansible_host=172.16.238.10       # IP address
ansible_user=tony                # SSH username
ansible_password=Ir0nM@n         # SSH password
```

**Important notes**:
- Use `ansible_password` (not `ansible_ssh_pass`) for better compatibility
- Group name `[app_servers]` will be used in playbook
- Each server has different username (tony, steve, banner)

### Step 3: Verify Inventory 

**Test connectivity**:
```bash
ansible -i inventory app_servers -m ping
```

**Expected output**:
```
stapp01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
stapp02 | SUCCESS => { ... }
stapp03 | SUCCESS => { ... }
```

**If ping fails**, check:
- IP addresses correct
- Usernames correct
- Passwords correct
- Servers accessible

### Step 4: Create Playbook (Basic Version) 

**Create the playbook**:
```bash
vi /home/thor/playbook/playbook.yml
```

**Press `i` for insert mode, then paste**:

```yaml
---
- name: Install Samba on App Servers
  hosts: app_servers
  become: yes
  tasks:
    - name: Install the samba package
      yum:
        name: samba
        state: present
```

**Save and exit**:
- Press `Esc`
- Type `:wq`
- Press `Enter`

### Breaking Down the Playbook 

```yaml
---                                    # YAML document start
- name: Install Samba on App Servers   # Play description
  hosts: app_servers                   # Target group from inventory
  become: yes                          # Use sudo privileges (CRITICAL!)
  tasks:                               # List of tasks
    - name: Install the samba package  # Task description
      yum:                             # Use yum module
        name: samba                    # Package to install
        state: present                 # Ensure installed
```

**Key elements**:

**`hosts: app_servers`**:
- Matches group name in inventory `[app_servers]`
- Runs on all servers in that group

**`become: yes`** (CRITICAL):
- Elevates to root/sudo
- Required for `yum install`
- Without this, installation fails

**`yum` module**:
- Package manager for RHEL/CentOS
- `name: samba` - Package name
- `state: present` - Ensure installed

**`state` options**:
- `present` - Install if not installed
- `latest` - Install or upgrade to latest
- `absent` - Remove if installed

### Step 5: Run the Playbook (First Attempt) 

**Execute**:
```bash
cd /home/thor/playbook
ansible-playbook -i inventory playbook.yml
```

**Possible outcomes**:

**Success**:
```
PLAY RECAP
stapp01  : ok=2  changed=1  unreachable=0  failed=0
stapp02  : ok=2  changed=1  unreachable=0  failed=0
stapp03  : ok=2  changed=1  unreachable=0  failed=0
```

**Partial failure**  (memory/resource issue):
```
PLAY RECAP
stapp01  : ok=1  changed=0  unreachable=0  failed=1  ← Failed!
stapp02  : ok=1  changed=0  unreachable=0  failed=1  ← Failed!
stapp03  : ok=2  changed=1  unreachable=0  failed=0  ← Succeeded
```

### Step 6: Handle Resource Constraints 

**If you see MODULE FAILURE with rc=137**:

**What happened?**
- Error code 137 = Process killed due to memory
- Multiple servers installing simultaneously
- Lab environment has limited resources
- Servers run out of RAM during yum install

**The fix**: Install one server at a time

**Edit playbook**:
```bash
vi /home/thor/playbook/playbook.yml
```

**Add `serial: 1`**:

```yaml
---
- name: Install Samba on App Servers
  hosts: app_servers
  become: yes
  serial: 1                    # ← ADD THIS LINE!
  tasks:
    - name: Install the samba package
      yum:
        name: samba
        state: present
```

**What `serial: 1` does**:
```
Without serial (parallel):
All 3 servers install simultaneously → Memory spike → Failures

With serial: 1 (sequential):
Server 1 → finish → Server 2 → finish → Server 3 → Success!
```

**Save and run again**:
```bash
ansible-playbook -i inventory playbook.yml
```

### Step 7: Verify Installation 

**Method 1: Ansible command**:
```bash
# Check if samba is installed on all servers
ansible -i inventory app_servers -m command -a "rpm -q samba" --become
```

**Expected output**:
```
stapp01 | CHANGED | rc=0 >>
samba-4.x.x-x.el8.x86_64

stapp02 | CHANGED | rc=0 >>
samba-4.x.x-x.el8.x86_64

stapp03 | CHANGED | rc=0 >>
samba-4.x.x-x.el8.x86_64
```

**Method 2: Manual SSH check**:
```bash
# Check on stapp01
ssh tony@172.16.238.10
rpm -q samba
# Should show: samba-4.x.x...
exit

# Repeat for other servers
```

**Method 3: Run playbook again (idempotency test)**:
```bash
ansible-playbook -i inventory playbook.yml
```

**Second run should show**:
```
TASK [Install the samba package]
ok: [stapp01]     ← "ok" not "changed"
ok: [stapp02]
ok: [stapp03]
```

**This proves**:
- Package already installed
- Ansible detected this
- No changes needed
- Idempotency working!

##  Understanding Common Errors

### Error 1: MODULE FAILURE rc=137 ❌

**Full error**:
```
fatal: [stapp01]: FAILED! => {
    "changed": false,
    "module_stderr": "Shared connection to 172.16.238.10 closed.\r\n",
    "module_stdout": "",
    "msg": "MODULE FAILURE\nSee stdout/stderr for the exact error",
    "rc": 137
}
```

**What it means**:
- `rc=137` - Process was killed (signal 9)
- Usually means out of memory
- Common in resource-constrained labs

**Fixes**:

**Option 1: Add serial execution** (recommended):
```yaml
serial: 1  # Install one at a time
```

**Option 2: Add forks limit**:
```bash
ansible-playbook -i inventory playbook.yml --forks=1
```

**Option 3: Increase timeout**:
```yaml
tasks:
  - name: Install samba
    yum:
      name: samba
      state: present
    async: 300      # 5 minute timeout
    poll: 5         # Check every 5 seconds
```

### Error 2: Permission Denied ❌

**Error**: `Permission denied` during installation

**Cause**: Missing `become: yes`

**Fix**: Add to playbook:
```yaml
- name: Install Samba
  hosts: app_servers
  become: yes        # THIS IS REQUIRED!
```

### Error 3: Package Not Found ❌

**Error**: `No package samba available`

**Causes**:
- Wrong package name
- Repositories not configured
- Network issues

**Diagnosis**:
```bash
# Check what package manager to use
ansible -i inventory app_servers -m command -a "which yum" --become

# Try manual installation on one server
ssh tony@stapp01
sudo yum search samba
sudo yum install -y samba
```

### Error 4: Host Unreachable ❌

**Error**: `stapp01 | UNREACHABLE!`

**Causes**:
- Wrong IP address
- Wrong username
- Wrong password
- Network issues

**Fix**: Verify inventory and test manually:
```bash
# Test SSH connection
ssh tony@172.16.238.10
# Password: Ir0nM@n
```

### Error 5: become Method Not Working ❌

**Error**: `sudo: a password is required`

**Cause**: User doesn't have passwordless sudo

**Fix**: Add sudo password to inventory:
```ini
stapp01 ansible_host=172.16.238.10 ansible_user=tony ansible_password=Ir0nM@n ansible_become_password=Ir0nM@n
```

Or in playbook:
```yaml
- name: Install Samba
  hosts: app_servers
  become: yes
  become_method: sudo
  vars:
    ansible_become_password: "{{ ansible_password }}"
```

## 🎓 Understanding the Yum Module

### Basic Syntax

```yaml
- name: Install package
  yum:
    name: package_name
    state: present
```

### Common Parameters

```yaml
yum:
  name: samba              # Package name
  state: present           # present, latest, absent
  enablerepo: repo_name    # Enable specific repo
  disablerepo: repo_name   # Disable specific repo
  update_cache: yes        # Refresh repo metadata
  disable_gpg_check: yes   # Skip signature check (not recommended)
```

### Multiple Packages

```yaml
- name: Install multiple packages
  yum:
    name:
      - samba
      - httpd
      - git
    state: present
```

### Install Specific Version

```yaml
- name: Install specific version
  yum:
    name: samba-4.10.0
    state: present
```

### Remove Package

```yaml
- name: Remove samba
  yum:
    name: samba
    state: absent
```

## 💡 Best Practices

### Playbook Design 📖

**Good playbook structure**:
```yaml
---
- name: Descriptive play name
  hosts: app_servers
  become: yes
  serial: 1                    # For resource-constrained environments
  tasks:
    - name: Descriptive task name
      yum:
        name: samba
        state: present
      register: result           # Capture result for debugging
      
    - name: Display result
      debug:
        var: result
      when: result.changed       # Only show if changes made
```

### Error Handling 🛡️

```yaml
- name: Install with error handling
  yum:
    name: samba
    state: present
  register: install_result
  ignore_errors: yes             # Continue even if fails
  
- name: Report failure
  debug:
    msg: "Installation failed on {{ inventory_hostname }}"
  when: install_result.failed
```

### Conditional Installation 🔀

```yaml
- name: Install only if not present
  yum:
    name: samba
    state: present
  when: ansible_os_family == "RedHat"
```

## 📊 Complete Workflow

```
1. Create /home/thor/playbook directory
        ↓
2. Create inventory file
   - List all app servers
   - Include credentials
   - Group under [app_servers]
        ↓
3. Create playbook.yml
   - Target app_servers group
   - Use become: yes for sudo
   - Use yum module for samba
   - Add serial: 1 for stability
        ↓
4. Run playbook
   ansible-playbook -i inventory playbook.yml
        ↓
5. Ansible process:
   - Connect to stapp01 via SSH
   - Elevate to sudo
   - Run: yum install samba
   - Repeat for stapp02, stapp03
        ↓
6. Verify installation
   - Check package with rpm -q
   - Run playbook again (idempotency)
        ↓
7. SUCCESS! Samba installed on all servers ✅
```

## ✅ Validation Checklist

- [ ] Directory `/home/thor/playbook` created
- [ ] Inventory at `/home/thor/playbook/inventory`
- [ ] Group `[app_servers]` in inventory
- [ ] All 3 servers listed with correct details
- [ ] Use `ansible_password` not `ansible_ssh_pass`
- [ ] Playbook at `/home/thor/playbook/playbook.yml`
- [ ] `hosts: app_servers` in playbook
- [ ] `become: yes` included (CRITICAL)
- [ ] `serial: 1` added if resource issues
- [ ] YAML syntax valid (no tabs, proper spacing)
- [ ] Package name is `samba`
- [ ] State is `present`
- [ ] Playbook runs without errors
- [ ] Command works: `ansible-playbook -i inventory playbook.yml`
- [ ] All servers show `changed=1` or `ok=2`
- [ ] Package installed on all servers
- [ ] Second run shows idempotency (ok, not changed)

## 🎉 Success Criteria

- Inventory file created at `/home/thor/playbook/inventory`
- Playbook created at `/home/thor/playbook/playbook.yml`
- Samba package installed on all 3 app servers
- Command runs successfully:
  `ansible-playbook -i inventory playbook.yml`
- No failed tasks in PLAY RECAP
- Package verification confirms installation

## 📌 Important Notes

- **become: yes is mandatory** - Without it, yum install fails
- **serial: 1 for labs** - Prevents memory issues
- **ansible_password vs ansible_ssh_pass** - Use ansible_password
- **Group name matters** - Must match in inventory and playbook
- **Idempotency** - Safe to run multiple times
- **No extra arguments** - Validation uses basic command
- **Directory location** - Must be `/home/thor/playbook`

## 🔗 Additional Resources

- [Ansible Yum Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/yum_module.html)
- [Ansible Privilege Escalation](https://docs.ansible.com/ansible/latest/user_guide/become.html)
- [Ansible Serial Execution](https://docs.ansible.com/ansible/latest/user_guide/playbooks_delegation.html#rolling-update-batch-size)
- [Package Management Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)

---

**Day 87 Complete! You've successfully automated package installation across multiple servers! 🎊**