# Day 5: SELinux Installation and Disable

## Task Overview
Install required SELinux packages and permanently disable SELinux on App Server 2 (stapp02) for testing purposes. Changes will take effect after tonight's scheduled reboot.

**Requirements:**
- Install SELinux packages
- Permanently disable SELinux in configuration
- No immediate reboot required (scheduled for tonight)
- Final status after reboot should be "disabled"

---

## 🔐 What is SELinux?

**SELinux = Security-Enhanced Linux**

Created by the U.S. National Security Agency (NSA)

**Think of it as:**
> A super strict security guard inside the Linux system that controls what every process can and cannot access, even if an attacker gets root access.

### Traditional Linux Security vs SELinux

**Normal Linux Permissions:**
- Read (r)
- Write (w)
- Execute (x)

**SELinux Adds Extra Layers:**
- ✅ Controls every process
- ✅ Controls every file
- ✅ Controls how processes communicate
- ✅ Blocks unexpected behavior
- ✅ Logs security violations

**Analogy:**
```
"Even if someone hacks your app, they still cannot damage the system."
```

---

## 🤔 Why Disable SELinux?

### 1. Can Break Applications
Many applications fail with SELinux if not properly configured:
- Apache cannot read directories
- Nginx cannot access logs
- Docker containers cannot mount folders
- PostgreSQL cannot write data

### 2. Too Strict for Some Organizations
- Hard to configure
- Hard to troubleshoot
- Too restrictive
- Time-consuming to maintain

### 3. Performance Considerations
- Adds overhead by checking every action
- Can impact busy servers (databases, high-traffic apps)

### 4. Environment Consistency
Maintain same configuration across:
- Production
- Staging
- Testing

### 5. Scheduled Maintenance
- No immediate reboot to avoid downtime
- Changes applied during scheduled maintenance window
- Services remain available

---

## 🖥️ Terminal Session

```bash
# Step 1: Login to jump host
ssh thor@jump_host.stratos.xfusioncorp.com
thor@jump_host.stratos.xfusioncorp.com's password: mjolnir123

# Step 2: SSH to App Server 2
ssh steve@stapp02
steve@stapp02's password: Am3ric@

# Step 3: Install SELinux packages
sudo yum install -y selinux-policy selinux-policy-targeted policycoreutils

# Step 4: Verify installation
rpm -qa | grep selinux
selinux-policy-3.13.1-268.el7_9.2.noarch
selinux-policy-targeted-3.13.1-268.el7_9.2.noarch
libselinux-2.5-15.el7.x86_64
libselinux-utils-2.5-15.el7.x86_64

# Step 5: Edit SELinux configuration
sudo vi /etc/selinux/config

# Change: SELINUX=enforcing
# To:     SELINUX=disabled

# Step 6: Verify configuration change
cat /etc/selinux/config | grep SELINUX=
SELINUX=disabled

# Step 7: Check current status (before reboot)
getenforce
Enforcing
```

---

## 📝 Step-by-Step Explanation

### Step 1: Login to Jump Host

```bash
ssh thor@jump_host.stratos.xfusioncorp.com
```

**Credentials:**
- Username: `thor`
- Password: `mjolnir123`

**What it does:**
- Connect to the jump host (bastion server)
- Jump hosts provide secure access to internal servers
- Acts as a gateway to the datacenter

---

### Step 2: SSH to App Server 2

```bash
ssh steve@stapp02
```

**Credentials:**
- Username: `steve`
- Password: `Am3ric@`

**What it does:**
- From jump host, connect to App Server 2
- Now you're on the target server for SELinux configuration

---

### Step 3: Install SELinux Packages

```bash
sudo yum install -y selinux-policy selinux-policy-targeted policycoreutils
```

**Command breakdown:**
- `sudo` - Run with administrator privileges
- `yum install` - Package manager for CentOS/RHEL
- `-y` - Automatically answer "yes" to prompts
- Packages being installed:
  - `selinux-policy` - Base SELinux policy
  - `selinux-policy-targeted` - Targeted policy (standard for servers)
  - `policycoreutils` - SELinux management utilities

**What it does:**
- Downloads and installs SELinux packages
- Ensures all dependencies are met
- Prepares system for SELinux configuration

---

### Step 4: Verify Package Installation

```bash
rpm -qa | grep selinux
```

**Command breakdown:**
- `rpm` - RPM Package Manager
- `-qa` - Query all installed packages
- `|` - Pipe output to next command
- `grep selinux` - Filter for SELinux-related packages

**Expected output:**
```
selinux-policy-3.13.1-268.el7_9.2.noarch
selinux-policy-targeted-3.13.1-268.el7_9.2.noarch
libselinux-2.5-15.el7.x86_64
libselinux-utils-2.5-15.el7.x86_64
```

**What it shows:**
- SELinux packages are installed
- Package versions and architectures
- Confirms installation success

---

### Step 5: Edit SELinux Configuration

```bash
sudo vi /etc/selinux/config
```

**File location:** `/etc/selinux/config`

**Inside vi editor:**

1. **Find the SELINUX line:**
   ```
   SELINUX=enforcing
   ```

2. **Change to:**
   ```
   SELINUX=disabled
   ```

3. **Save and exit:**
   - Press `Esc`
   - Type `:wq`
   - Press `Enter`

**SELinux Modes Explained:**

| Mode | Description |
|------|-------------|
| `enforcing` | SELinux is active and blocking violations |
| `permissive` | SELinux is active but only logging violations (not blocking) |
| `disabled` | SELinux is completely turned off |

---

### Step 6: Verify Configuration Change

```bash
cat /etc/selinux/config | grep SELINUX=
```

**Expected output:**
```
SELINUX=disabled
```

**What it does:**
- Displays SELinux configuration
- Confirms the change was saved correctly
- Ensures configuration persists after reboot

---

### Step 7: Check Current Status

```bash
getenforce
```

**Output (before reboot):**
```
Enforcing
```

**Important Notes:**
- ⚠️ Shows `Enforcing` because **no reboot yet**
- Changes in `/etc/selinux/config` only apply after reboot
- This is expected behavior!
- After tonight's reboot: `getenforce` will show `Disabled`

---

## 📊 SELinux Status Commands

```bash
# Check current enforcement mode
getenforce

# Check detailed status
sestatus

# View configuration file
cat /etc/selinux/config

# View only SELINUX setting
grep ^SELINUX= /etc/selinux/config

# Check SELinux policy
sestatus | grep "Loaded policy"
```

---

## 🔄 Understanding the Configuration File

**File:** `/etc/selinux/config`

```bash
# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
SELINUX=disabled

# SELINUXTYPE= can take one of these values:
#     targeted - Targeted processes are protected,
#     minimum - Modification of targeted policy.
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted
```

**Key Settings:**
- `SELINUX=disabled` - Disables SELinux after reboot
- `SELINUXTYPE=targeted` - Policy type (leave as is)

---

## ✅ Verification After Reboot

After tonight's scheduled reboot, verify:

```bash
# Should return: Disabled
getenforce

# Should show: SELinux status: disabled
sestatus

# Should show: SELINUX=disabled
cat /etc/selinux/config | grep SELINUX=
```

---

## 🎯 Key Takeaways

1. **Jump host access** - Use bastion servers to reach internal servers
2. **SELinux packages** - `selinux-policy`, `selinux-policy-targeted`, `policycoreutils`
3. **Configuration file** - `/etc/selinux/config` controls persistent settings
4. **Three modes** - enforcing, permissive, disabled
5. **Reboot required** - Configuration changes apply after reboot
6. **Current vs persistent** - `getenforce` shows current, config file shows post-reboot
7. **Verify installation** - Use `rpm -qa | grep selinux`

---

## 🔗 Related Commands

```bash
# Install SELinux packages
sudo yum install -y selinux-policy selinux-policy-targeted policycoreutils

# Check installed SELinux packages
rpm -qa | grep selinux

# View SELinux configuration
cat /etc/selinux/config

# Check current SELinux mode
getenforce

# Check detailed SELinux status
sestatus

# Temporarily set to permissive (until reboot)
sudo setenforce 0

# Temporarily set to enforcing (until reboot)
sudo setenforce 1

# Edit SELinux config (permanent)
sudo vi /etc/selinux/config

# Search for SELINUX setting
grep ^SELINUX= /etc/selinux/config
```

---

## 🔧 SELinux Modes Quick Reference

### Enforcing Mode
```bash
# Configuration
SELINUX=enforcing

# Result
- SELinux is active
- Policy violations are blocked
- Security is enforced
```

### Permissive Mode
```bash
# Configuration
SELINUX=permissive

# Result
- SELinux is active
- Violations logged but not blocked
- Good for troubleshooting
```

### Disabled Mode
```bash
# Configuration
SELINUX=disabled

# Result
- SELinux is completely off
- No policies loaded
- No protection or logging
```

---

## 🛠️ Troubleshooting

### Issue: getenforce still shows "Enforcing"

**Reason:** Changes only apply after reboot  
**Solution:** Wait for scheduled maintenance reboot

### Issue: Cannot edit /etc/selinux/config

**Reason:** Need root privileges  
**Solution:** Use `sudo vi /etc/selinux/config`

### Issue: Package installation fails

**Reason:** Repository issues or network problems  
**Solution:**
```bash
# Update package cache
sudo yum clean all
sudo yum makecache

# Try installation again
sudo yum install -y selinux-policy selinux-policy-targeted policycoreutils
```

---

## 💡 Best Practices

1. **Always backup** configuration before changes
   ```bash
   sudo cp /etc/selinux/config /etc/selinux/config.bak
   ```

2. **Verify before reboot** - Check configuration file
3. **Document changes** - Note why SELinux is disabled
4. **Plan re-enablement** - If testing, plan to re-enable later
5. **Use permissive mode** for troubleshooting instead of disabling
6. **Monitor logs** - Check `/var/log/audit/audit.log` for SELinux events

---

## 📚 Additional Information

### When to Use Each Mode

| Scenario | Recommended Mode |
|----------|------------------|
| Production (secured) | `enforcing` |
| Development/Testing | `permissive` or `disabled` |
| Troubleshooting | `permissive` |
| Application incompatibility | `disabled` (temporary) |
| Security audit | `enforcing` |

### Re-enabling SELinux

When ready to enable again:

```bash
# Edit configuration
sudo vi /etc/selinux/config

# Change to:
SELINUX=enforcing

# Reboot
sudo reboot

# Verify after reboot
getenforce  # Should show: Enforcing
```

---

**Day 5 Complete!** 🔒✨