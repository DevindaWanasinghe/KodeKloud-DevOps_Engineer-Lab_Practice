# Day 7: Linux SSH Authentication (Password-less SSH)

## Task Overview
Configure password-less SSH authentication from jump host to all app servers, enabling thor to login without typing passwords.

**Goal:** Enable automated, secure SSH access from jump host to app servers without password prompts.

---

## 🔑 What is the Task Really Asking?

### Current Situation (Problem):
- Thor (on jump host) must type password every time to login:
  - `tony@stapp01` → requires password
  - `steve@stapp02` → requires password
  - `banner@stapp03` → requires password
- **Problem:** Automation scripts can't type passwords
- Manual password entry is tedious and error-prone

### Desired Outcome (Solution):
- Thor can login without typing password
- This is called **password-less SSH login**
- Automation scripts can connect automatically
- More secure than password authentication

---

## 🔐 How SSH Keys Work

### SSH Key Pair Concept

```
Jump Host (thor)                    App Server (tony)
┌─────────────────┐                ┌──────────────────────┐
│                 │                │                      │
│  id_rsa         │                │  authorized_keys     │
│  (private key)  │───connects─────▶│  (public key)        │
│  🔒 Secret      │                │  📢 Shared           │
│  Never share!   │                │  Safe to share       │
└─────────────────┘                └──────────────────────┘
```

**Two files created:**
1. **`id_rsa`** (Private Key)
   - Stays on jump host
   - Never shared with anyone
   - Like your house key 🔑

2. **`id_rsa.pub`** (Public Key)
   - Copied to app servers
   - Stored in `~/.ssh/authorized_keys`
   - Like your house lock 🔒

**Authentication flow:**
```
1. Thor tries to login: ssh tony@stapp01
2. Server asks: "Do you have the right private key?"
3. Thor's SSH client: "Yes, here's proof (cryptographic signature)"
4. Server checks against authorized_keys
5. Match? Login granted (no password needed)
```

---

## Server Information

| Server | IP Address | Username | Password |
|--------|------------|----------|----------|
| Jump Host | jump_host.stratos.xfusioncorp.com | thor | mjolnir123 |
| stapp01 | 172.16.238.10 | tony | Ir0nM@n |
| stapp02 | 172.16.238.11 | steve | Am3ric@ |
| stapp03 | 172.16.238.12 | banner | BigGr33n |

---

## 📝 Step-by-Step Instructions

### Step 1: Login to Jump Host

```bash
ssh thor@jump_host.stratos.xfusioncorp.com
```

**Credentials:**
- Username: `thor`
- Password: `mjolnir123`

**What it does:**
- Connect to jump host
- All SSH key operations performed here

---

### Step 2: Generate SSH Key Pair for Thor

```bash
ssh-keygen -t rsa
```

**Command breakdown:**
- `ssh-keygen` - SSH key generation utility
- `-t rsa` - Use RSA algorithm (most common)

**Interactive prompts:**

```bash
# Prompt 1: File location
Enter file in which to save the key (/home/thor/.ssh/id_rsa):
```
**Action:** Press `Enter` (accept default)

```bash
# Prompt 2: Passphrase
Enter passphrase (empty for no passphrase):
```
**Action:** Press `Enter` (no passphrase for automation)

```bash
# Prompt 3: Confirm passphrase
Enter same passphrase again:
```
**Action:** Press `Enter` again

**Output:**
```
Your identification has been saved in /home/thor/.ssh/id_rsa
Your public key has been saved in /home/thor/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx thor@jump_host
```

**Files created:**
- ✅ `~/.ssh/id_rsa` - Private key (keep secret!)
- ✅ `~/.ssh/id_rsa.pub` - Public key (can share)

---

### Step 3: Copy Public Key to App Servers

We need to copy thor's public key to each app server's authorized_keys file.

#### Copy to stapp01 (tony)

```bash
ssh-copy-id tony@172.16.238.10
```

**When prompted for password, enter:** `Ir0nM@n`

**What happens:**
```
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/thor/.ssh/id_rsa.pub"
tony@172.16.238.10's password: 

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'tony@172.16.238.10'"
and check to make sure that only the key(s) you wanted were added.
```

---

#### Copy to stapp02 (steve)

```bash
ssh-copy-id steve@172.16.238.11
```

**When prompted for password, enter:** `Am3ric@`

---

#### Copy to stapp03 (banner)

```bash
ssh-copy-id banner@172.16.238.12
```

**When prompted for password, enter:** `BigGr33n`

---

### What `ssh-copy-id` Does

**Behind the scenes:**
1. Reads thor's public key (`~/.ssh/id_rsa.pub`)
2. Connects to target server (requires password this one time)
3. Appends public key to `~/.ssh/authorized_keys` on target
4. Sets correct permissions (600 for authorized_keys)

**Manual equivalent (if ssh-copy-id not available):**
```bash
cat ~/.ssh/id_rsa.pub | ssh tony@172.16.238.10 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

---

### Step 4: Test Password-less Login

From jump host (as thor), test each connection:

#### Test stapp01

```bash
ssh tony@172.16.238.10
```

**Expected behavior:**
- ✅ Logs in immediately (no password prompt)
- ❌ If password prompt appears, key setup failed

**Exit:**
```bash
exit
```

---

#### Test stapp02

```bash
ssh steve@172.16.238.11
```

**Expected behavior:**
- ✅ Logs in immediately (no password prompt)

**Exit:**
```bash
exit
```

---

#### Test stapp03

```bash
ssh banner@172.16.238.12
```

**Expected behavior:**
- ✅ Logs in immediately (no password prompt)

**Exit:**
```bash
exit
```

---

## 🔄 Complete Process Summary

```bash
# Step 1: Login to jump host
ssh thor@jump_host.stratos.xfusioncorp.com
# Password: mjolnir123

# Step 2: Generate SSH key pair
ssh-keygen -t rsa
# Press Enter for all prompts (accept defaults, no passphrase)

# Step 3: Copy public key to all servers
ssh-copy-id tony@172.16.238.10      # Password: Ir0nM@n
ssh-copy-id steve@172.16.238.11     # Password: Am3ric@
ssh-copy-id banner@172.16.238.12    # Password: BigGr33n

# Step 4: Test password-less login
ssh tony@172.16.238.10
exit

ssh steve@172.16.238.11
exit

ssh banner@172.16.238.12
exit
```

---

## Verification

### Check if Keys are Generated

```bash
# On jump host as thor
ls -la ~/.ssh/

# Should see:
# -rw------- 1 thor thor 1679 Dec 26 10:00 id_rsa
# -rw-r--r-- 1 thor thor  398 Dec 26 10:00 id_rsa.pub
```

### Check Public Key Content

```bash
cat ~/.ssh/id_rsa.pub
```

**Expected format:**
```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC... thor@jump_host
```

### Check Authorized Keys on App Server

```bash
# Login to app server
ssh tony@172.16.238.10

# Check authorized_keys
cat ~/.ssh/authorized_keys

# Should contain thor's public key
```

---

## 🎯 Why This Task is Important

### 1. Automation
- Scripts on jump host can connect automatically
- No human intervention needed
- Backup scripts, deployment scripts run seamlessly

**Example automation:**
```bash
#!/bin/bash
# Deploy script
ssh tony@172.16.238.10 "sudo systemctl restart nginx"
ssh steve@172.16.238.11 "sudo systemctl restart nginx"
ssh banner@172.16.238.12 "sudo systemctl restart nginx"
```

### 2. Security
- **SSH keys are more secure** than passwords
- Harder to brute force
- No password transmission over network
- Can be revoked individually

### 3. Convenience
- Admins don't type passwords 100 times a day
- Faster workflow
- Less password fatigue

### 4. Real-World Examples
- **Backup scripts** - Automated nightly backups
- **Deployment pipelines** - CI/CD automation
- **Monitoring agents** - Health checks across servers
- **Configuration management** - Ansible, Puppet, Chef

---

## 🔐 Security Best Practices

### 1. Protect Private Key

```bash
# Ensure correct permissions
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
```

### 2. Use Passphrase for Production

For production systems, consider adding a passphrase:
```bash
ssh-keygen -t rsa
# Enter a strong passphrase when prompted
```

Use `ssh-agent` to avoid typing passphrase repeatedly:
```bash
eval $(ssh-agent)
ssh-add ~/.ssh/id_rsa
```

### 3. Use Different Keys for Different Purposes

```bash
# Generate separate keys
ssh-keygen -t rsa -f ~/.ssh/id_rsa_production
ssh-keygen -t rsa -f ~/.ssh/id_rsa_development

# Specify key when connecting
ssh -i ~/.ssh/id_rsa_production user@server
```

### 4. Regularly Rotate Keys

- Change keys periodically
- Remove old keys from authorized_keys
- Audit key usage

---

## 🔗 Related Commands

```bash
# Generate SSH key pair
ssh-keygen -t rsa
ssh-keygen -t ed25519  # More modern, smaller key

# Generate with specific file name
ssh-keygen -t rsa -f ~/.ssh/custom_key

# Copy public key to server
ssh-copy-id user@server

# Copy with specific key
ssh-copy-id -i ~/.ssh/custom_key.pub user@server

# View public key
cat ~/.ssh/id_rsa.pub

# View private key (be careful!)
cat ~/.ssh/id_rsa

# Test SSH connection with verbose output
ssh -v user@server

# Use specific key for connection
ssh -i ~/.ssh/custom_key user@server

# Remove host from known_hosts
ssh-keygen -R hostname

# Check authorized keys on remote server
ssh user@server "cat ~/.ssh/authorized_keys"

# Set correct permissions
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
chmod 600 ~/.ssh/authorized_keys
```

---

## 🛠️ Troubleshooting

### Issue: Still asking for password

**Check 1: Permissions on jump host**
```bash
ls -la ~/.ssh/
# id_rsa should be 600 (-rw-------)
# id_rsa.pub should be 644 (-rw-r--r--)

# Fix if needed:
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
```

**Check 2: Permissions on app server**
```bash
ssh tony@172.16.238.10
ls -la ~/.ssh/
# authorized_keys should be 600

# Fix if needed:
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

**Check 3: Public key in authorized_keys?**
```bash
ssh tony@172.16.238.10
cat ~/.ssh/authorized_keys
# Should contain thor's public key
```

**Check 4: SSH verbose output**
```bash
ssh -v tony@172.16.238.10
# Look for errors in authentication process
```

### Issue: Permission denied (publickey)

**Reason:** SSH key authentication failed

**Solutions:**
1. Re-run `ssh-copy-id`
2. Check file permissions
3. Verify SSH server config allows key authentication

### Issue: ssh-copy-id command not found

**Manual method:**
```bash
cat ~/.ssh/id_rsa.pub | ssh tony@172.16.238.10 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

---

## 📊 SSH Key Types Comparison

| Algorithm | Key Size | Speed | Security | Use Case |
|-----------|----------|-------|----------|----------|
| RSA | 2048-4096 bits | Moderate | Good | Most compatible |
| Ed25519 | 256 bits | Fast | Excellent | Modern systems |
| ECDSA | 256-521 bits | Fast | Good | Alternative to RSA |
| DSA | 1024 bits | Fast | Weak (deprecated) | Legacy only |

**Recommendation:**
- **New systems:** Use Ed25519 (`ssh-keygen -t ed25519`)
- **Legacy systems:** Use RSA 4096 (`ssh-keygen -t rsa -b 4096`)

---

## 💡 Advanced Tips

### 1. SSH Config File for Easy Access

Create `~/.ssh/config` on jump host:

```bash
# stapp01
Host stapp01
    HostName 172.16.238.10
    User tony
    IdentityFile ~/.ssh/id_rsa

# stapp02
Host stapp02
    HostName 172.16.238.11
    User steve
    IdentityFile ~/.ssh/id_rsa

# stapp03
Host stapp03
    HostName 172.16.238.12
    User banner
    IdentityFile ~/.ssh/id_rsa
```

**Now you can simply use:**
```bash
ssh stapp01  # Instead of ssh tony@172.16.238.10
ssh stapp02  # Instead of ssh steve@172.16.238.11
ssh stapp03  # Instead of ssh banner@172.16.238.12
```

### 2. Copy Files Without Password

Once SSH keys are set up:
```bash
# Copy file to server
scp file.txt tony@172.16.238.10:/tmp/

# Copy directory to server
scp -r directory/ tony@172.16.238.10:/tmp/

# Copy file from server
scp tony@172.16.238.10:/tmp/file.txt ./
```

### 3. Run Remote Commands

```bash
# Single command
ssh tony@172.16.238.10 "uptime"

# Multiple commands
ssh tony@172.16.238.10 "uptime && df -h && free -m"

# Run script
ssh tony@172.16.238.10 "bash -s" < local_script.sh
```

---

## 📚 Key Concepts Summary

| Concept | Description |
|---------|-------------|
| **Private Key** | Secret key kept on jump host, never shared |
| **Public Key** | Can be shared, added to authorized_keys |
| **ssh-keygen** | Generates SSH key pair |
| **ssh-copy-id** | Copies public key to remote server |
| **authorized_keys** | File containing allowed public keys |
| **Password-less** | Login without typing password |

---

**Day 7 Complete!** 🔑✨