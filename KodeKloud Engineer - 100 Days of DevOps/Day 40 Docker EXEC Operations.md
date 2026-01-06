# Day 40: Docker EXEC Operations

## Task Overview
Configure Apache2 web server inside a running Docker container, change its listening port, and ensure the service is running.

**Requirements:**
1. Install Apache2 in `kkloud` container
2. Configure Apache to listen on port 5001
3. Keep Apache service running
4. Container must remain in running state

---

## 🐳 What is Docker Exec?

**docker exec = Execute commands in a running container**

**Purpose:**
- Run commands inside containers
- Install/configure software
- Debug running containers
- Access container shell
- Run maintenance tasks

**vs docker run:**
```
docker run    → Creates NEW container
docker exec   → Uses EXISTING container
```

**Common use cases:**
- Package installation
- Configuration changes
- Log inspection
- Process management
- Shell access

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| App Server 3 | stapp03.stratos.xfusioncorp.com | 172.16.238.12 | banner | BigGr33n |

**Container Details:**
- Container name: `kkloud`
- Software: Apache2
- Port: 5001 (custom)
- Listen: All interfaces (*)

---

## 📝 Implementation Steps

### Step 1: SSH to App Server 3

```bash
ssh banner@stapp03.stratos.xfusioncorp.com
# Password: BigGr33n
```

**Or using IP:**
```bash
ssh banner@172.16.238.12
# Password: BigGr33n
```

**Expected prompt:**
```
[banner@stapp03 ~]$
```

---

### Step 2: Verify Container Running

```bash
sudo docker ps
```

**Expected output:**
```
CONTAINER ID   IMAGE     COMMAND       CREATED       STATUS       PORTS     NAMES
abc123def456   ubuntu    "/bin/bash"   2 hours ago   Up 2 hours             kkloud
```

**Verify:**
- Container name: `kkloud`
- STATUS: `Up`
- Container running

---

### Alternative: Check All Containers

```bash
sudo docker ps -a | grep kkloud
```

**Shows running and stopped containers**

---

### Step 3: Access Container Shell

```bash
sudo docker exec -it kkloud /bin/bash
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `sudo` | Root privileges |
| `docker exec` | Execute command in container |
| `-it` | Interactive terminal |
| `kkloud` | Container name |
| `/bin/bash` | Command to run (bash shell) |

**Expected prompt change:**
```
root@abc123def456:/#
```

**You're now inside the container!**

---

### Understanding docker exec Flags

#### -i (Interactive)
```bash
-i, --interactive    Keep STDIN open
```

**Purpose:**
- Keeps input stream open
- Allows typing commands
- Receives user input

---

#### -t (TTY/Terminal)

```bash
-t, --tty           Allocate pseudo-TTY
```

**Purpose:**
- Allocates terminal
- Proper display formatting
- Colors and cursor positioning

---

#### Combined -it

```bash
docker exec -it container /bin/bash
```

**Result:**
- Interactive shell
- Full terminal features
- Just like SSH

---

### Step 4: Update Package Lists

**Inside container:**
```bash
apt update
```

**Expected output:**
```
Get:1 http://archive.ubuntu.com/ubuntu focal InRelease [265 kB]
Get:2 http://archive.ubuntu.com/ubuntu focal-updates InRelease [114 kB]
...
Fetched 24.3 MB in 5s (4,860 kB/s)
Reading package lists... Done
Building dependency tree
Reading state information... Done
All packages are up to date.
```

**Why needed:**
- Refreshes package index
- Gets latest package versions
- Required before installing software

---

### Step 5: Install Apache2

```bash
apt install apache2 -y
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `apt install` | Install package |
| `apache2` | Package name |
| `-y` | Auto-confirm (yes to prompts) |

**Expected output:**
```
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following additional packages will be installed:
  apache2-bin apache2-data apache2-utils libapr1 ...
Setting up apache2-data (2.4.41-4ubuntu3) ...
Setting up apache2-bin (2.4.41-4ubuntu3) ...
Setting up apache2 (2.4.41-4ubuntu3) ...
Processing triggers for libc-bin (2.31-0ubuntu9) ...
```

**Verify installation:**
```bash
apache2 -v
```

**Expected:**
```
Server version: Apache/2.4.41 (Ubuntu)
Server built:   2023-09-19T14:50:40
```

---

### Step 6: Configure Apache Port (Method 1)

#### Edit ports.conf

```bash
sed -i 's/Listen 80/Listen 5001/g' /etc/apache2/ports.conf
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `sed` | Stream editor (text manipulation) |
| `-i` | Edit in-place (modify file directly) |
| `'s/.../.../g'` | Substitute pattern |
| `Listen 80` | Search pattern |
| `Listen 5001` | Replacement |
| `g` | Global (all occurrences) |
| `/etc/apache2/ports.conf` | File to edit |

---

### Understanding sed Command

#### sed Structure

```
sed -i 's/SEARCH/REPLACE/FLAGS' FILE
       │  │   │      │       │
       │  │   │      │       └─ Flags (g, i, etc.)
       │  │   │      └─ Replacement text
       │  │   └─ Search pattern
       │  └─ Substitute command
       └─ Edit in-place
```

---

#### sed Flags

| Flag | Meaning | Effect |
|------|---------|--------|
| `g` | Global | Replace all occurrences on line |
| `i` | Case-insensitive | Ignore case in search |
| `2` | Second | Replace only 2nd occurrence |
| `p` | Print | Print if substitution made |

**Without g:**
```
Listen 80 Listen 80 → Listen 5001 Listen 80
```

**With g:**
```
Listen 80 Listen 80 → Listen 5001 Listen 5001
```

---

#### -i Flag (In-Place Editing)

**Without -i:**
```bash
sed 's/Listen 80/Listen 5001/g' /etc/apache2/ports.conf
# Output to screen only
# File unchanged
```

**With -i:**
```bash
sed -i 's/Listen 80/Listen 5001/g' /etc/apache2/ports.conf
# Modifies file directly
# Changes permanent
```

**Safety with backup:**
```bash
sed -i.bak 's/Listen 80/Listen 5001/g' /etc/apache2/ports.conf
# Creates ports.conf.bak backup
```

---

### Verify ports.conf Change

```bash
cat /etc/apache2/ports.conf | grep Listen
```

**Expected output:**
```
Listen 5001
```

**Or view entire file:**
```bash
cat /etc/apache2/ports.conf
```

---

### Step 7: Configure VirtualHost Port

```bash
sed -i 's/<VirtualHost \*:80>/<VirtualHost *:5001>/g' /etc/apache2/sites-available/000-default.conf
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `<VirtualHost \*:80>` | Search pattern (note: \* escaped) |
| `<VirtualHost *:5001>` | Replacement (no escape needed) |
| `000-default.conf` | Default site configuration |

---

### Understanding the Backslash

#### In Search Pattern (Need Escape)

```bash
's/<VirtualHost \*:80>/...'
              ↑
        Backslash needed!
```

**Why:** `*` is special in regex (means "repeat")  
**Solution:** `\*` means literal asterisk

---

#### In Replace Pattern (No Escape)

```bash
'.../<VirtualHost *:5001>/g'
              ↑
        No backslash!
```

**Why:** Replacement text is literal  
**No special meaning:** Can use `*` directly

---

### Understanding VirtualHost *

**What does `*` mean in `<VirtualHost *:5001>`?**

| Directive | Meaning |
|-----------|---------|
| `<VirtualHost *:5001>` | Listen on **all** IP addresses, port 5001 |
| `<VirtualHost 127.0.0.1:5001>` | Listen only on **localhost** |
| `<VirtualHost 192.168.1.10:5001>` | Listen only on **specific IP** |

**Task requirement:** "Do not bind to specific IP" → Use `*`

---

### Verify VirtualHost Change

```bash
cat /etc/apache2/sites-available/000-default.conf | grep VirtualHost
```

**Expected output:**
```
<VirtualHost *:5001>
</VirtualHost>
```

**Alternative verification:**
```bash
# Method 1: Direct grep (simpler)
grep VirtualHost /etc/apache2/sites-available/000-default.conf

# Method 2: With line numbers
grep -n VirtualHost /etc/apache2/sites-available/000-default.conf

# Method 3: View entire file
cat /etc/apache2/sites-available/000-default.conf
```

---

### Understanding the Pipe |

```bash
cat /etc/apache2/sites-available/000-default.conf | grep VirtualHost
│                                                   │
└─ Output (file contents)                          └─ Filter (search)
```

**Flow:**
```
cat command → Outputs file contents
    ↓
Pipe (|) → Passes output to next command
    ↓
grep → Filters for "VirtualHost" lines
    ↓
Display → Shows only matching lines
```

---

### Why Both Changes Needed?

**Apache requires TWO configurations:**

1. **ports.conf** - Which ports to listen on
```apache
Listen 5001
```

2. **VirtualHost** - Which port for each site
```apache
<VirtualHost *:5001>
```

**Both must match or Apache won't work!**

---

### Step 8: Start Apache Service

```bash
service apache2 start
```

**Or alternative:**
```bash
/etc/init.d/apache2 start
```

**Expected output:**
```
 * Starting Apache httpd web server apache2
```

**Or:**
```
[ ok ] Starting apache2 (via systemctl): apache2.service.
```

---

### Step 9: Verify Apache Running

```bash
service apache2 status
```

**Expected output:**
```
 * apache2 is running
```

---

### Check Port Listening

```bash
netstat -tulpn | grep 5001
```

**Expected output:**
```
tcp6  0  0  :::5001  :::*  LISTEN  1234/apache2
```

**Or using ss:**
```bash
ss -tulpn | grep 5001
```

---

### Understanding netstat Output

```
tcp6  0  0  :::5001  :::*  LISTEN  1234/apache2
│     │  │    │       │      │       └─ Process
│     │  │    │       │      └─ State
│     │  │    │       └─ Remote address
│     │  │    └─ Local address/port
│     │  └─ Receive queue
│     └─ Send queue
└─ Protocol
```

**Key fields:**
- `:::5001` - Listening on all IPv6 addresses, port 5001
- `LISTEN` - Accepting connections
- `apache2` - Process name

---

### Step 10: Test Apache

```bash
curl http://localhost:5001
```

**Expected output:**
```html
<!DOCTYPE html>
<html>
<head>
<title>Apache2 Ubuntu Default Page</title>
...
</head>
<body>
<h1>It works!</h1>
...
</body>
</html>
```

**Or simplified output:**
```
<html>
...
It works!
...
</html>
```

---

### Alternative Tests

```bash
# Test with headers
curl -I http://localhost:5001

# Expected:
# HTTP/1.1 200 OK
# Server: Apache/2.4.41 (Ubuntu)
```

```bash
# Test with wget
wget -O- http://localhost:5001
```

---

### Step 11: Exit Container

```bash
exit
```

**Expected:**
- Return to host prompt
- Container continues running

**Prompt changes back:**
```
[banner@stapp03 ~]$
```

---

### Step 12: Verify Container Still Running

```bash
sudo docker ps
```

**Expected output:**
```
CONTAINER ID   IMAGE     COMMAND       CREATED       STATUS       PORTS     NAMES
abc123def456   ubuntu    "/bin/bash"   3 hours ago   Up 3 hours             kkloud
```

**Verify:**
- kkloud container present
- STATUS: Up
- Container still running

---

## 📊 Complete Workflow

```
1. SSH to App Server 3
   ↓
2. Check container running
   ↓
3. Access container shell (docker exec)
   ↓
4. Update package lists (apt update)
   ↓
5. Install Apache2 (apt install)
   ↓
6. Configure ports.conf (sed)
   ↓
7. Configure VirtualHost (sed)
   ↓
8. Start Apache service
   ↓
9. Verify Apache running
   ↓
10. Test Apache (curl)
   ↓
11. Exit container
   ↓
12. Verify container still running
   ↓
Apache configured and running on port 5001
```

---

## Verification Checklist

- [ ] SSH access to App Server 3
- [ ] kkloud container running
- [ ] Accessed container with docker exec
- [ ] Package lists updated
- [ ] Apache2 installed
- [ ] ports.conf shows Listen 5001
- [ ] VirtualHost shows *:5001
- [ ] Apache service started
- [ ] Apache status shows running
- [ ] Port 5001 listening (netstat/ss)
- [ ] curl test successful
- [ ] Exited container
- [ ] Container still running on host

---

## 🔗 Related Commands

```bash
# Docker exec variations
docker exec container command              # Run single command
docker exec -it container /bin/bash       # Interactive shell
docker exec -it container sh              # Minimal shell
docker exec -d container command          # Detached (background)
docker exec -u user container command     # As specific user
docker exec -w /path container command    # Set working directory

# Apache management
service apache2 start                     # Start service
service apache2 stop                      # Stop service
service apache2 restart                   # Restart service
service apache2 status                    # Check status
apache2 -v                                # Version
apache2 -t                                # Test config syntax
apache2ctl configtest                     # Alternative syntax test

# Port checking
netstat -tulpn | grep port                # Check port
ss -tulpn | grep port                     # Modern alternative
lsof -i :port                             # List processes
curl http://localhost:port                # Test connection

# Configuration
sed -i 's/old/new/g' file                 # Replace text
grep pattern file                         # Search in file
cat file | grep pattern                   # Display and filter
```

---

## 🛠️ Troubleshooting

### Issue: Container not found

**Error:**
```
Error: No such container: kkloud
```

**Solution:**
```bash
# List all containers
sudo docker ps -a

# Use correct container name/ID
sudo docker exec -it <actual_name> /bin/bash
```

---

### Issue: Cannot access container

**Error:**
```
Error: Cannot connect to the Docker daemon socket
```

**Solution:**
```bash
# Check Docker running
sudo systemctl status docker

# Start Docker
sudo systemctl start docker

# Try again
sudo docker exec -it kkloud /bin/bash
```

---

### Issue: apt update fails

**Error:**
```
E: Unable to locate package
```

**Solution:**
```bash
# Run apt update first
apt update

# Then install
apt install apache2 -y

# If still fails, check internet
ping 8.8.8.8
```

---

### Issue: Apache won't start

**Error:**
```
apache2: Could not reliably determine the server's fully qualified domain name
```

**Solution:**
```bash
# Add ServerName to config
echo "ServerName localhost" >> /etc/apache2/apache2.conf

# Restart Apache
service apache2 restart
```

---

### Issue: Port already in use

**Error:**
```
(98)Address already in use: AH00072: make_sock: could not bind to address
```

**Solution:**
```bash
# Check what's using port
netstat -tulpn | grep 5001

# Kill process if needed
kill <PID>

# Or use different port
sed -i 's/5001/5002/g' /etc/apache2/ports.conf
```

---

### Issue: Permission denied in sed

**Error:**
```
sed: cannot rename /etc/apache2/ports.conf: Permission denied
```

**Solution:**
```bash
# Ensure you're inside container as root
whoami
# Should show: root

# If not root in container
docker exec -u root -it kkloud /bin/bash
```

---

## 💡 Best Practices

### 1. Always Update Before Installing

```bash
# ✅ Good
apt update
apt install apache2 -y

# ❌ Bad
apt install apache2 -y
# May install old versions or fail
```

---

### 2. Verify After Each Step

```bash
# Install
apt install apache2 -y

# Verify immediately
apache2 -v

# Edit config
sed -i 's/80/5001/g' /etc/apache2/ports.conf

# Verify immediately
grep Listen /etc/apache2/ports.conf
```

---

### 3. Test Configuration Before Starting

```bash
# Test Apache config syntax
apache2ctl configtest

# Or
apache2 -t

# Should show: Syntax OK
```

---

### 4. Use Backup When Editing

```bash
# Create backup
cp /etc/apache2/ports.conf /etc/apache2/ports.conf.bak

# Or use sed with backup
sed -i.bak 's/80/5001/g' /etc/apache2/ports.conf

# If needed, restore
cp /etc/apache2/ports.conf.bak /etc/apache2/ports.conf
```

---

### 5. Clean Up After Installation

```bash
# Clean package cache
apt clean

# Remove unnecessary packages
apt autoremove -y

# Reduces image size if committing
```

---

## 📚 sed Command Reference

### Basic Substitution

```bash
sed 's/old/new/' file              # Replace first occurrence
sed 's/old/new/g' file             # Replace all occurrences
sed 's/old/new/2' file             # Replace 2nd occurrence
```

---

### In-Place Editing

```bash
sed -i 's/old/new/g' file          # Modify file directly
sed -i.bak 's/old/new/g' file      # Create backup
sed -i'' 's/old/new/g' file        # No backup (GNU sed)
```

---

### Special Characters

```bash
sed 's/\*/star/g' file             # Escape * in search
sed 's|/path|/new|g' file          # Use | as delimiter
sed 's#http#https#g' file          # Use # as delimiter
```

---

### Multiple Substitutions

```bash
sed 's/old/new/g; s/foo/bar/g' file    # Two substitutions
sed -e 's/old/new/g' -e 's/foo/bar/g'  # Alternative syntax
```

---

## 🎯 Apache Configuration Files

### Main Files

```
/etc/apache2/
├── apache2.conf          # Main configuration
├── ports.conf            # Port definitions
├── sites-available/      # Available sites
│   └── 000-default.conf  # Default site
├── sites-enabled/        # Enabled sites (symlinks)
├── mods-available/       # Available modules
└── mods-enabled/         # Enabled modules
```

---

### ports.conf Structure

```apache
# Before
Listen 80

<IfModule ssl_module>
    Listen 443
</IfModule>

# After our change
Listen 5001

<IfModule ssl_module>
    Listen 443
</IfModule>
```

---

### VirtualHost Structure

```apache
<VirtualHost *:5001>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

---

## 🎯 Key Takeaways

1. **docker exec** runs commands in running containers
2. **-it flags** needed for interactive shell
3. **apt update** before installing packages
4. **sed -i** edits files in-place
5. **Two configs needed** for Apache port change
6. **ports.conf** defines listening ports
7. **VirtualHost** defines site-specific ports
8. **Both must match** for Apache to work
9. **Always verify** after changes
10. **Container stays running** after exit

---

**Day 40 Complete!** 🐳✨

**Remember:** docker exec lets you run commands in containers without stopping them - perfect for configuration and maintenance!