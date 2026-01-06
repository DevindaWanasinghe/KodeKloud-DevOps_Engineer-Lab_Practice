# Day 89: Ansible Manage Services 🔧

## Task Overview
Create an Ansible playbook to install httpd and manage its service on all app servers.

**Requirements:**
- Location: `/home/thor/ansible/playbook.yml`
- Install: httpd package
- Start: httpd service
- Enable: httpd service (auto-start)
- Use existing inventory
- Must work with: `ansible-playbook -i inventory playbook.yml`

---

## What Are We Doing and Why?

### What is Service Management? 

**Service = Background program running on server**

```
Think of services like appliances 

Air Conditioner (Service):
- Installed (but not running yet)
- Started  (now cooling)
- Enabled (auto-starts when house powers on)

Without start:
- Installed but not running ❌
- Can't use it ❌

Without enable:
- Starts now ✅
- But won't start after reboot ❌
- Must manually start each time 

With start + enable:
- Running now 
- Auto-starts after reboot 
- Perfect! 
```

---

### Why Manage Services? 

```
Manual approach:
Server 1: Install httpd, start httpd, enable httpd
Server 2: Install httpd, start httpd, enable httpd
Server 3: Install httpd, start httpd, enable httpd
= 9 commands! 
If forget enable → Won't survive reboot! ❌

Ansible approach:
Write playbook once 
Run one command 
All 3 servers: installed + started + enabled 
= 1 command! 

Consistency guaranteed!
```

---

### Real-World Analogy 

```
Car Starting System

Install (yum):
= Putting engine in car 
Car exists but won't run

Start (state: started):
= Turning ignition key 
Engine running now!

Enable (enabled: yes):
= Setting auto-start 
Next time you enter car → Engine starts automatically

Without enable:
Every time enter car → Must turn key manually
Annoying! ❌

With enable:
Enter car → Engine auto-starts
Convenient! ✅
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

Each server gets:
1. httpd installed 
2. httpd started 
3. httpd enabled 
   (auto-start on boot)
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

### Step 1: Verify Current User 

```bash
whoami
# Output: thor
```

**Must be thor!**

---

### Step 2: Navigate to Ansible Directory 

```bash
cd /home/thor/ansible/
```

**Verify location:**
```bash
pwd
# Output: /home/thor/ansible
```

---

### Step 3: Check Existing Inventory 

```bash
cat inventory
```

**Should show all 3 app servers**

**If empty, create:**
```ini
stapp01 ansible_host=172.16.238.10 ansible_user=tony ansible_ssh_pass=Ir0nM@n
stapp02 ansible_host=172.16.238.11 ansible_user=steve ansible_ssh_pass=Am3ric@
stapp03 ansible_host=172.16.238.12 ansible_user=banner ansible_ssh_pass=BigGr33n
```

---

### Step 4: Test Connectivity 

```bash
ansible all -i inventory -m ping
```

**All 3 should show SUCCESS** 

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
- name: Install and Start Apache on App Servers
  hosts: all
  become: yes
  tasks:
    - name: Install httpd package
      yum:
        name: httpd
        state: present
    
    - name: Start and Enable httpd service
      service:
        name: httpd
        state: started
        enabled: yes
```

**CRITICAL: Exact indentation (2 spaces)!**

---

## Understanding the Playbook

### Complete Playbook Structure

```yaml
---
- name: Install and Start Apache on App Servers
  hosts: all
  become: yes
  tasks:
    - name: Install httpd package
      yum:
        name: httpd
        state: present
    
    - name: Start and Enable httpd service
      service:
        name: httpd
        state: started
        enabled: yes
```

---

### Play Configuration

#### Line 1: YAML Document Start

```yaml
---
```

**YAML marker** 

---

#### Line 2: Play Name

```yaml
- name: Install and Start Apache on App Servers
```

**Descriptive name** for what play does

---

#### Line 3: Target Hosts

```yaml
  hosts: all
```

**What it means:**
```
hosts: all = All servers in inventory
Targets all 3 app servers

Alternatives:
- hosts: stapp01,stapp02,stapp03
- hosts: app_servers (if group defined)
```

---

#### Line 4: Privilege Escalation

```yaml
  become: yes
```

**Why critical:**
```
become: yes = Use sudo (become root)

Required for:
✅ Installing packages (yum)
✅ Starting services (systemctl)
✅ Enabling services (systemctl)

Without it:
❌ Permission denied
❌ Can't install packages
❌ Can't manage services
```

---

### Task 1: Install httpd Package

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
Installs software from repositories
Like:
- apt (Ubuntu/Debian)
- brew (macOS)
- chocolatey (Windows)
```

---

#### name Parameter

```yaml
        name: httpd
```

**What it is:**
```
name: httpd = Apache web server package
httpd = HTTP Daemon (web server)

Why "httpd" not "apache":
- Package name in RHEL/CentOS
- Same software, different name
- Ubuntu calls it "apache2"
```

---

#### state: present

```yaml
        state: present
```

**What it means:**
```
state: present = Ensure installed

Behavior:
- Not installed → Install it 
- Already installed → Do nothing 
- Idempotent (safe to rerun) 

Other states:
- state: latest (install + update to newest)
- state: absent (uninstall)
```

---

### Task 2: Start and Enable Service

```yaml
    - name: Start and Enable httpd service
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
Uses systemctl under the hood
Controls:
- Start/stop services
- Enable/disable auto-start
- Check status
```

---

#### name Parameter

```yaml
        name: httpd
```

**Service name** (same as package name)

---

#### state: started

```yaml
        state: started
```

**⚠️ CRITICAL PARAMETER!**

**What it means:**
```
state: started = Ensure service running

Behavior:
- Service stopped → Start it 
- Service running → Do nothing 
- Service crashed → Restart it 

Without this:
- Package installed 
- But service NOT running ❌
- Web server doesn't work ❌

With this:
- Package installed ✅
- Service running ✅
- Web server works! ✅
```

---

#### enabled: yes

```yaml
        enabled: yes
```

**⚠️ CRITICAL PARAMETER!**

**What it means:**
```
enabled: yes = Auto-start on boot

Behavior:
- Server restarts → Service starts automatically ✅
- Survives reboots ✅
- No manual intervention needed ✅

Without this:
- Service runs now ✅
- Server restarts → Service stopped ❌
- Must manually start after each reboot ❌
- Production problem! ❌

With this:
- Service runs now ✅
- Server restarts → Service auto-starts ✅
- Production ready! ✅
```

---

### Why Both started AND enabled?

```
Scenario 1: Only state: started
- Service running now ✅
- Server reboots (power outage, updates)
- Service NOT running ❌
- Website down! ❌
- Must SSH and manually start ❌

Scenario 2: Only enabled: yes
- Service configured to auto-start ✅
- But NOT running right now ❌
- Must wait for reboot ❌
- Or manually start ❌

Scenario 3: Both started + enabled (CORRECT!)
- Service running now ✅
- Service auto-starts on boot ✅
- Immediate and persistent! ✅
- Production best practice! 🎯
```

---

### Step 7: Save Playbook 💾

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

### Step 8: Verify Playbook Created ✅

```bash
ls -l playbook.yml
```

**Should show recent file**

---

### Step 9: Check Playbook Syntax 🔍

```bash
ansible-playbook playbook.yml --syntax-check
```

**Expected:**
```
playbook: playbook.yml
```

**No errors = Good!** ✅

---

### Step 10: Run Playbook 🚀

```bash
ansible-playbook -i inventory playbook.yml
```

**⚠️ This is the exact validation command!**

---

**Expected output:**
```
PLAY [Install and Start Apache on App Servers] *********************************

TASK [Gathering Facts] *********************************************************
ok: [stapp01]
ok: [stapp02]
ok: [stapp03]

TASK [Install httpd package] ***************************************************
changed: [stapp01]
changed: [stapp02]
changed: [stapp03]

TASK [Start and Enable httpd service] ******************************************
changed: [stapp01]
changed: [stapp02]
changed: [stapp03]

PLAY RECAP *********************************************************************
stapp01                    : ok=3    changed=2    unreachable=0    failed=0
stapp02                    : ok=3    changed=2    unreachable=0    failed=0
stapp03                    : ok=3    changed=2    unreachable=0    failed=0
```

**Perfect results:**
- ✅ All 3 servers: ok=3
- ✅ All 3 servers: changed=2
- ✅ All 3 servers: failed=0

---

## ✅ Verification

### Test 1: Check httpd Installed 📦

```bash
ansible all -i inventory -m shell -a "rpm -q httpd" -b
```

**Expected for all 3:**
```
httpd-X.X.X-X.el7.x86_64
```

**Package installed!** ✅

---

### Test 2: Check httpd Running 🚀

```bash
ansible all -i inventory -m shell -a "systemctl status httpd" -b
```

**Look for:**
```
Active: active (running)
```

**All 3 should show running!** ✅

---

### Test 3: Check httpd Enabled 🔄

```bash
ansible all -i inventory -m shell -a "systemctl is-enabled httpd" -b
```

**Expected for all 3:**
```
enabled
```

**Auto-start configured!** ✅

---

### Test 4: Test Web Server Response 🌐

```bash
ansible all -i inventory -m shell -a "curl -I localhost" -b
```

**Expected for all 3:**
```
HTTP/1.1 403 Forbidden
```

**Web server responding!** ✅

**403 is OK** (no index.html yet, but server works)

---

## 📊 Complete Workflow

```
1. Verify logged in as thor
   ↓
2. Navigate to /home/thor/ansible/
   ↓
3. Check inventory exists
   ↓
4. Test connectivity (ping)
   ↓
5. Create playbook.yml
   ↓
6. Task 1: Install httpd (yum)
   ↓
7. Task 2: Start + enable httpd (service)
   ↓
8. Save playbook
   ↓
9. Check syntax
   ↓
10. Run playbook
   ↓
11. Verify all 3: ok=3, changed=2
   ↓
12. Verify httpd installed
   ↓
13. Verify httpd running
   ↓
14. Verify httpd enabled
   ↓
15. Test web server response
   ↓
✅ Service management complete!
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
ansible all -i inventory -m shell -a "systemctl status httpd" -b         # Check status
ansible all -i inventory -m shell -a "systemctl start httpd" -b          # Start
ansible all -i inventory -m shell -a "systemctl stop httpd" -b           # Stop
ansible all -i inventory -m shell -a "systemctl restart httpd" -b        # Restart
ansible all -i inventory -m shell -a "systemctl is-enabled httpd" -b     # Check enabled
ansible all -i inventory -m shell -a "systemctl enable httpd" -b         # Enable
ansible all -i inventory -m shell -a "systemctl disable httpd" -b        # Disable

# Package operations
ansible all -i inventory -m shell -a "rpm -q httpd" -b                   # Check installed
ansible all -i inventory -m shell -a "yum list installed httpd" -b       # List package
ansible all -i inventory -m shell -a "yum info httpd" -b                 # Package info

# Web server testing
ansible all -i inventory -m shell -a "curl localhost" -b                 # Test response
ansible all -i inventory -m shell -a "curl -I localhost" -b              # Headers only
ansible all -i inventory -m shell -a "netstat -tlnp | grep :80" -b       # Check port 80
```

---

## 🛠️ Troubleshooting

### Issue: Service won't start

**Error:** `Failed to start httpd.service`

**Check logs:**
```bash
ansible all -i inventory -m shell -a "journalctl -u httpd -n 20" -b
```

**Common causes:**
- Port 80 already in use
- Configuration error
- Missing dependencies

---

### Issue: Service not enabled

**Symptom:** `systemctl is-enabled httpd` shows `disabled`

**Fix:**
```bash
# Check playbook has enabled: yes
ansible all -i inventory -m shell -a "systemctl enable httpd" -b
```

---

### Issue: Package already installed

**Output:** Shows "ok" instead of "changed"

**This is normal!** ✅
```
state: present = Ensure present
Already present → No change needed
Idempotent behavior ✅
```

---

### Issue: Permission denied

**Error:** `Permission denied` or `Access denied`

**Ensure become: yes:**
```yaml
# ✅ Correct
- hosts: all
  become: yes  ← Must have!
  
# ❌ Wrong
- hosts: all
  # Missing become
```

---

## 💡 Best Practices

### 1. Always Start AND Enable Services

```yaml
# ✅ Best practice
service:
  name: httpd
  state: started    ← Running now
  enabled: yes      ← Auto-start on boot

# ⚠️ Incomplete - won't survive reboot
service:
  name: httpd
  state: started
  # Missing enabled

# ⚠️ Incomplete - not running now
service:
  name: httpd
  enabled: yes
  # Missing started
```

---

### 2. Use state: present Not latest

```yaml
# ✅ Good - installs if missing
yum:
  name: httpd
  state: present

# ⚠️ Can cause issues - always updates
yum:
  name: httpd
  state: latest
# Might break compatibility
```

---

### 3. Test Service Status After

```bash
# ✅ Good workflow
ansible-playbook -i inventory playbook.yml
ansible all -i inventory -m shell -a "systemctl status httpd" -b

# ⚠️ Assume it worked
ansible-playbook -i inventory playbook.yml
# Don't verify
```

---

### 4. Use Descriptive Task Names

```yaml
# ✅ Good - clear purpose
- name: Start and Enable httpd service

# ❌ Bad - unclear
- name: Do httpd stuff
```

---

## 🎯 Service States Reference

| state | Meaning | Use Case |
|-------|---------|----------|
| started | Ensure running | Start service now |
| stopped | Ensure not running | Stop service |
| restarted | Force restart | Apply config changes |
| reloaded | Reload config | Update without downtime |

| enabled | Meaning | Use Case |
|---------|---------|----------|
| yes | Auto-start on boot | Production services |
| no | Don't auto-start | Testing/development |

---

## 🎯 Key Takeaways

1. **Service management** = Start + Enable 🔧
2. **yum module** installs packages 📦
3. **service module** manages services 🚀
4. **state: started** runs service now ⚡
5. **enabled: yes** auto-starts on boot 🔄
6. **Both required** for production! 🎯
7. **become: yes** needed for system tasks 👑
8. **Idempotent** safe to rerun ♻️
9. **Test after** verify it works ✅
10. **Consistency** across all servers! 🌟

---

**Day 89 Complete!** 🎉✨

**Remember:** Service management requires both state: started (running now) and enabled: yes (auto-start on boot). Together they ensure services are immediately available and survive reboots - essential for production environments!