# Day 14: Linux Process Troubleshooting

## Task Overview
Identify and fix Apache service issues on app servers. Ensure Apache is running on all app servers (stapp01, stapp02, stapp03) and listening on port 6100.

**Requirements:**
- Apache service must be running
- Apache must listen on port 6100
- Service must be enabled on boot
- No code hosting needed (just service availability)

---

## What is Process Troubleshooting?

**Process troubleshooting = Identifying and fixing service failures**

**Common Issues:**
- Service not running
- Port conflicts
- Configuration errors
- Resource exhaustion
- Permission problems

**Why Important:**
- Ensures application availability
- Prevents downtime
- Maintains service reliability
- Supports monitoring systems

---

## Server Information

| Server | Username | Password | Service |
|--------|----------|----------|---------|
| stapp01 | tony | Ir0nM@n | httpd (Apache) |
| stapp02 | steve | Am3ric@ | httpd (Apache) |
| stapp03 | banner | Bl@kW | httpd (Apache) |

**Required Configuration:**
- Service: Apache (httpd)
- Port: 6100
- Status: Running and enabled

---

## 📝 Troubleshooting Steps (Per Server)

### Step 1: SSH to App Server

```bash
# For stapp01
ssh tony@stapp01
# Password: Ir0nM@n

# For stapp02
ssh steve@stapp02
# Password: Am3ric@

# For stapp03
ssh banner@stapp03
# Password: Bl@kW
```

---

### Step 2: Check Apache Service Status

```bash
sudo systemctl status httpd
```

**Possible outcomes:**

#### Status: Running ✅
```
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled)
   Active: active (running) since Thu 2024-12-26 10:00:00 UTC
```
**Action:** Verify port configuration (Step 4)

#### Status: Failed ❌
```
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled)
   Active: failed (Result: exit-code)
```
**Action:** Check logs, fix issue, restart

#### Status: Inactive ❌
```
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; disabled)
   Active: inactive (dead)
```
**Action:** Start and enable service

---

### Step 3: Check Port 6100 Availability

```bash
sudo ss -tulpn | grep 6100
```

**Command breakdown:**
- `ss` - Socket statistics (network connections)
- `-t` - TCP sockets
- `-u` - UDP sockets
- `-l` - Listening sockets
- `-p` - Show process using socket
- `-n` - Numeric ports (don't resolve names)

**Possible scenarios:**

#### Scenario 1: Port Free (Good)
```
(no output)
```
✅ Port 6100 is available for Apache

#### Scenario 2: Apache Using Port (Good)
```
tcp   LISTEN  0   128   *:6100   *:*   users:(("httpd",pid=1234,fd=4))
```
✅ Apache is already on port 6100

#### Scenario 3: Another Service Using Port (Problem!)
```
tcp   LISTEN  0   128   *:6100   *:*   users:(("sendmail",pid=5678,fd=4))
```
❌ sendmail (or other service) is blocking the port

**Solution: Stop conflicting service**
```bash
# Stop the service
sudo systemctl stop sendmail

# Disable to prevent auto-start
sudo systemctl disable sendmail

# Verify port is now free
sudo ss -tulpn | grep 6100
```

---

### Step 4: Configure Apache to Listen on Port 6100

#### Option 1: Edit Main Configuration

```bash
sudo vi /etc/httpd/conf/httpd.conf
```

**Find this line:**
```apache
Listen 80
```

**Change to:**
```apache
Listen 6100
```

**Save and exit:**
- Press `Esc`
- Type `:wq`
- Press `Enter`

---

#### Option 2: Create Separate Configuration File (Recommended)

```bash
sudo vi /etc/httpd/conf.d/listen_6100.conf
```

**Add this content:**
```apache
Listen 6100
```

**Save and exit:**
- Press `Esc`
- Type `:wq`
- Press `Enter`

**Why this is better:**
- Keeps main config clean
- Easier to track custom changes
- Less risk of breaking main config

---

### Step 5: Test Configuration Syntax

```bash
sudo apachectl configtest
```

**Or:**
```bash
sudo httpd -t
```

**Expected output:**
```
Syntax OK
```

**If syntax error:**
- Review configuration file
- Fix typos or mistakes
- Test again

---

### Step 6: Restart Apache Service

```bash
sudo systemctl restart httpd
```

**What it does:**
- Stops Apache
- Reloads configuration
- Starts Apache with new settings

---

### Step 7: Verify Apache is Running

#### Check Service Status

```bash
sudo systemctl status httpd
```

**Look for:**
```
Active: active (running) since Thu 2024-12-26 10:30:00 UTC
```

#### Check Listening Port

```bash
sudo ss -tulpn | grep httpd
```

**Expected output:**
```
tcp   LISTEN  0   128   *:6100   *:*   users:(("httpd",pid=1234,fd=4))
```

**Or more detailed:**
```bash
sudo ss -tulpn | grep 6100
```

**Should show:**
```
tcp   LISTEN  0   128   *:6100   *:*   users:(("httpd",pid=1234))
tcp   LISTEN  0   128  :::6100  :::*   users:(("httpd",pid=1234))
```

✅ **Indicators of success:**
- `*:6100` - Listening on port 6100 (IPv4)
- `:::6100` - Listening on port 6100 (IPv6)
- `httpd` - Process is Apache

---

### Step 8: Enable Apache on Boot

```bash
sudo systemctl enable httpd
```

**What it does:**
- Creates systemd symlink
- Ensures Apache starts automatically after reboot
- Prevents service from staying down after restart

**Verify:**
```bash
sudo systemctl is-enabled httpd
```

**Expected output:**
```
enabled
```

---

### Step 9: Test Locally

```bash
curl http://localhost:6100
```

**Or just check connectivity:**
```bash
curl -I http://localhost:6100
```

**Expected response:**
```
HTTP/1.1 200 OK
Date: Thu, 26 Dec 2024 10:30:00 GMT
Server: Apache/2.4.6 (CentOS)
```

**Or Apache default page HTML:**
```html
<!DOCTYPE html>
<html>
...
```

---

### Step 10: Repeat for All Servers

Apply Steps 1-9 to each app server:

```bash
# Server 1: stapp01
ssh tony@stapp01
# [Execute Steps 2-9]

# Server 2: stapp02
ssh steve@stapp02
# [Execute Steps 2-9]

# Server 3: stapp03
ssh banner@stapp03
# [Execute Steps 2-9]
```

**Ensure all three servers:**
- ✅ Apache running
- ✅ Listening on port 6100
- ✅ Enabled on boot

---

## Optional: Verify from Load Balancer

### SSH to Load Balancer

```bash
ssh loki@stlb01
# Password: Mischi3f
```

### Test All App Servers

```bash
curl http://stapp01:6100
curl http://stapp02:6100
curl http://stapp03:6100
```

**Or check connectivity only:**
```bash
curl -I http://stapp01:6100
curl -I http://stapp02:6100
curl -I http://stapp03:6100
```

**Expected result:**
- ✅ HTTP 200 OK response
- ✅ No connection refused errors
- ✅ Apache header visible

---

## 📊 Complete Troubleshooting Workflow

```
1. SSH to app server
   ↓
2. Check Apache status (systemctl status)
   ↓
3. Check port 6100 availability (ss -tulpn)
   ↓
4. Stop conflicting service (if any)
   ↓
5. Configure Apache to listen on 6100
   ↓
6. Test configuration syntax
   ↓
7. Restart Apache
   ↓
8. Verify service running and port listening
   ↓
9. Enable Apache on boot
   ↓
10. Test locally (curl localhost:6100)
   ↓
11. Repeat for all servers
   ↓
12. Test from load balancer
   ↓
✅ All servers operational on port 6100
```

---

## 🎯 Verification Checklist

**For each server (stapp01, stapp02, stapp03):**

- [ ] SSH access successful
- [ ] Apache service installed
- [ ] No port conflicts on 6100
- [ ] Configuration updated (Listen 6100)
- [ ] Configuration syntax valid
- [ ] Apache service restarted
- [ ] Service status: active (running)
- [ ] Port 6100 listening (ss shows httpd)
- [ ] Service enabled on boot
- [ ] Local test successful (curl localhost:6100)
- [ ] Remote test successful (from LBR)

---

## 🔗 Related Commands

```bash
# Service management
sudo systemctl status httpd
sudo systemctl start httpd
sudo systemctl stop httpd
sudo systemctl restart httpd
sudo systemctl reload httpd
sudo systemctl enable httpd
sudo systemctl disable httpd
sudo systemctl is-enabled httpd
sudo systemctl is-active httpd

# Port checking
sudo ss -tulpn | grep 6100
sudo netstat -tulpn | grep 6100
sudo lsof -i :6100

# Process checking
ps aux | grep httpd
ps -ef | grep httpd
pgrep -a httpd

# Configuration testing
sudo apachectl configtest
sudo httpd -t
sudo apachectl -S    # Show virtual hosts

# Log viewing
sudo journalctl -u httpd -f
sudo tail -f /var/log/httpd/error_log
sudo tail -f /var/log/httpd/access_log

# Testing
curl http://localhost:6100
curl -I http://localhost:6100
nc -vz localhost 6100
telnet localhost 6100

# Configuration files
sudo vi /etc/httpd/conf/httpd.conf
sudo vi /etc/httpd/conf.d/listen_6100.conf
sudo grep -r "Listen" /etc/httpd/
```

---

##  Troubleshooting Common Issues

### Issue: Apache won't start

**Check logs:**
```bash
sudo journalctl -u httpd -n 50
sudo tail -n 50 /var/log/httpd/error_log
```

**Common causes:**
- Port already in use
- Configuration syntax error
- Missing files/directories
- Permission issues

---

### Issue: Port conflict

**Find what's using the port:**
```bash
sudo ss -tulpn | grep 6100
```

**Stop conflicting service:**
```bash
# Check process details
sudo ps -fp <PID>

# Stop service
sudo systemctl stop <service-name>
sudo systemctl disable <service-name>
```

---

### Issue: Configuration syntax error

**Test configuration:**
```bash
sudo apachectl configtest
```

**Common errors:**
- Typo in directive name
- Missing quotes or brackets
- Invalid port number
- Duplicate Listen directive

**Fix:**
```bash
# Edit config
sudo vi /etc/httpd/conf/httpd.conf

# Test again
sudo apachectl configtest
```

---

### Issue: Apache starts but stops immediately

**Check logs:**
```bash
sudo journalctl -u httpd --no-pager -n 100
```

**Common causes:**
- SELinux blocking non-standard port
- Insufficient permissions
- Resource limits
- Corrupt configuration

**SELinux solution:**
```bash
# Check SELinux status
getenforce

# Allow Apache on port 6100
sudo semanage port -a -t http_port_t -p tcp 6100
```

---

### Issue: Can't connect remotely but local works

**Check firewall:**
```bash
sudo firewall-cmd --list-ports
```

**Open port:**
```bash
sudo firewall-cmd --permanent --add-port=6100/tcp
sudo firewall-cmd --reload
```

**Test from remote:**
```bash
curl http://stapp01:6100
nc -vz stapp01 6100
```

---

## 💡 Best Practices

### 1. Always Check Before Changing

```bash
# Check current status
sudo systemctl status httpd

# Check current configuration
sudo grep -i "Listen" /etc/httpd/conf/httpd.conf

# Check port usage
sudo ss -tulpn | grep 6100
```

### 2. Test Configuration Before Restart

```bash
sudo apachectl configtest
```

### 3. Use Separate Config Files

```bash
# Instead of editing main config
sudo vi /etc/httpd/conf.d/custom_port.conf
```

### 4. Monitor Logs During Changes

```bash
# In one terminal
sudo tail -f /var/log/httpd/error_log

# In another terminal
sudo systemctl restart httpd
```

### 5. Document Changes

```bash
# Add comment in config
cat >> /etc/httpd/conf.d/listen_6100.conf << 'EOF'
# Custom port for monitoring system
# Changed on 2024-12-26 for production deployment
Listen 6100
EOF
```

---

## 📚 Understanding Apache Configuration

### Main Configuration Structure

```
/etc/httpd/
├── conf/
│   └── httpd.conf              # Main configuration
├── conf.d/                     # Additional configs
│   ├── welcome.conf
│   ├── ssl.conf
│   └── listen_6100.conf        # Custom port config
├── conf.modules.d/             # Module configs
└── logs/                       # Log files
    ├── access_log
    └── error_log
```

### Important Directives

```apache
# Port configuration
Listen 6100

# Server identification
ServerName www.example.com:6100

# Document root
DocumentRoot "/var/www/html"

# Directory permissions
<Directory "/var/www/html">
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>

# Logging
ErrorLog "logs/error_log"
CustomLog "logs/access_log" combined
```

---

##  Quick Diagnostic Commands

```bash
# One-liner to check all critical items
sudo systemctl is-active httpd && sudo systemctl is-enabled httpd && sudo ss -tulpn | grep 6100

# Full health check
echo "=== Service Status ===" && \
sudo systemctl status httpd && \
echo "=== Port Check ===" && \
sudo ss -tulpn | grep 6100 && \
echo "=== Config Test ===" && \
sudo apachectl configtest && \
echo "=== Local Test ===" && \
curl -I http://localhost:6100
```

---

**Day 14 Complete!** 🔧✨