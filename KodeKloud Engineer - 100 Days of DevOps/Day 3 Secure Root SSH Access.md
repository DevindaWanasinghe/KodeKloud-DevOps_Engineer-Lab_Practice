# Day 3: Disable Root SSH Login on All App Servers

## Task Overview
Following a security audit, disable direct root SSH login on all app servers (stapp01, stapp02, stapp03).

**Security Goal:** Prevent direct root access via SSH while maintaining regular user access.

---

## Server Information

| Server | Username | Password |
|--------|----------|----------|
| stapp01 | tony | Ir0nM@n |
| stapp02 | steve | Am3ric@ |
| stapp03 | banner | BigGr33n |

---

## 📝 Step-by-Step Configuration (Repeat for Each Server)

### Step 1: Connect to App Server

```bash
# For stapp01
ssh tony@stapp01

# For stapp02
ssh steve@stapp02

# For stapp03
ssh banner@stapp03
```

---

### Step 2: Backup SSH Configuration

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

**Command breakdown:**
- `cp` - Copy command
- `/etc/ssh/sshd_config` - Source file (original SSH config)
- `/etc/ssh/sshd_config.bak` - Destination file (backup copy)

**Why backup?**
- SSH configuration is very sensitive
- A mistake can lock you out of the server
- SSH might stop working entirely
- **Best Practice:** Always backup before editing critical configs ✨

**Think of it like:**
```
Original file → duplicates → Backup file
```

---

### Step 3: Edit SSH Configuration

```bash
sudo vi /etc/ssh/sshd_config
```

**Inside vi editor:**

1. **Search for the line:**
   - Press `/` (forward slash)
   - Type `PermitRootLogin`
   - Press `Enter`

2. **Edit the line:**
   - Move cursor to the line
   - Press `i` (enter insert mode)
   - Change the line to:
   ```
   PermitRootLogin no
   ```

3. **Save and exit:**
   - Press `Esc` (exit insert mode)
   - Type `:wq` (write and quit)
   - Press `Enter`

**What this does:**
- Disables direct root login via SSH
- Root user cannot SSH into the server
- Regular users (tony, steve, banner) can still login

---

### Step 4: Test Configuration Syntax

```bash
sudo sshd -t
```

**Command breakdown:**
- `sshd` - SSH server daemon
- `-t` - Test mode (check configuration for errors)

**Expected output:**
- **No output** = Configuration is correct ✅
- **Error message** = Syntax problem, fix before proceeding ❌

**What this does:**
- Tests if your `sshd_config` file is correct
- Does NOT start or restart SSH
- Prevents breaking SSH service with bad config

**Think of it like:**
```
"Test my SSH settings before I break the server!"
```

---

### Step 5: Restart SSH Service

```bash
sudo systemctl restart sshd
```

**What this does:**
- Applies the new SSH configuration
- Restarts the SSH daemon with updated settings
- Changes take effect immediately

---

### Step 6: Verify the Setting

```bash
sudo sshd -T | grep -i permitrootlogin
```

**Command breakdown:**
- `sshd -T` - Test mode + show final processed configuration
- `|` - Pipe (send output to next command)
- `grep` - Search for text
- `-i` - Case-insensitive search
- `permitrootlogin` - Search term

**Expected output:**
```bash
permitrootlogin no
```

**What this shows:**
- Current SSH setting for root login
- Confirms the configuration is active
- Security verification step

---

### Step 7: Test Root Login Denial

**From jumphost (open a NEW terminal):**

```bash
ssh root@stapp01
```

**Expected result:**
```
Permission denied
```

**Why test this?**
- Confirms root login is actually blocked
- Validates security configuration works
- Ensures changes are applied correctly

---

### Step 8: Verify Regular User Access

```bash
ssh tony@stapp01
```

**Expected result:**
- Should login successfully
- Regular users must still have access
- Only root is blocked

---

## 🔄 Complete Process for All Servers

Repeat Steps 1-8 for each server:

### Server 1: stapp01
```bash
ssh tony@stapp01
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo vi /etc/ssh/sshd_config  # Set PermitRootLogin no
sudo sshd -t
sudo systemctl restart sshd
sudo sshd -T | grep -i permitrootlogin
# Test: ssh root@stapp01 (should fail)
# Test: ssh tony@stapp01 (should work)
```

### Server 2: stapp02
```bash
ssh steve@stapp02
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo vi /etc/ssh/sshd_config  # Set PermitRootLogin no
sudo sshd -t
sudo systemctl restart sshd
sudo sshd -T | grep -i permitrootlogin
# Test: ssh root@stapp02 (should fail)
# Test: ssh steve@stapp02 (should work)
```

### Server 3: stapp03
```bash
ssh banner@stapp03
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo vi /etc/ssh/sshd_config  # Set PermitRootLogin no
sudo sshd -t
sudo systemctl restart sshd
sudo sshd -T | grep -i permitrootlogin
# Test: ssh root@stapp03 (should fail)
# Test: ssh banner@stapp03 (should work)
```

---

## Success Checklist

For each server, verify:

- [ ] SSH config backed up (`sshd_config.bak` exists)
- [ ] `PermitRootLogin no` is set in config
- [ ] Config test passed (`sudo sshd -t` shows no errors)
- [ ] SSH service restarted successfully
- [ ] Setting verified with `sshd -T`
- [ ] Root login blocked (`ssh root@server` fails)
- [ ] Normal users still working (`ssh user@server` succeeds)

---

## Troubleshooting

### If you get locked out:

**Option 1: Restore from backup**
```bash
sudo cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
sudo systemctl restart sshd
```

**Option 2: Check SSH service status**
```bash
sudo systemctl status sshd
```

**Option 3: View SSH logs**
```bash
sudo journalctl -u sshd -n 50
```

### Common Issues:

**Problem:** SSH won't restart
- **Solution:** Check syntax with `sudo sshd -t`
- Look for typos in `/etc/ssh/sshd_config`

**Problem:** Can't connect at all
- **Solution:** Use console access or restore backup
- Verify firewall rules allow SSH (port 22)

---

## 🎯 Key Takeaways

1. **Always backup** configuration files before editing
2. **Test configuration** with `sshd -t` before restarting
3. **PermitRootLogin no** blocks root SSH access (security best practice)
4. **Regular users** should still be able to login
5. **Verify changes** with `sshd -T` after applying
6. **Test both scenarios:** root blocked, regular users working

---

## 🔗 Related Commands

```bash
# Backup SSH config
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak

# Edit SSH config
sudo vi /etc/ssh/sshd_config

# Test SSH config syntax
sudo sshd -t

# Restart SSH service
sudo systemctl restart sshd

# Check SSH service status
sudo systemctl status sshd

# View current SSH settings
sudo sshd -T

# Search specific setting
sudo sshd -T | grep -i permitrootlogin

# Restore from backup
sudo cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config

# View SSH logs
sudo journalctl -u sshd -n 50
```

---

## 🔐 Security Best Practices

1. **Disable root login** - Use regular users with sudo instead
2. **Use SSH keys** - More secure than passwords
3. **Change default SSH port** - Reduces automated attacks
4. **Enable firewall** - Limit SSH access to specific IPs
5. **Use fail2ban** - Block brute force attempts
6. **Regular audits** - Review SSH logs periodically

---

**Day 3 Complete!** 🔒✨