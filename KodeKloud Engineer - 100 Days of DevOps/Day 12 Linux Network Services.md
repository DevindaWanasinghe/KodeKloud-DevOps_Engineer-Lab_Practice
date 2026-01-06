# Day 12: Linux Network Services (Apache Troubleshooting)

## Task Overview
Fix Apache web server that's not reachable on a custom port (e.g., 8089) from the jump host.

**Goal:** Make Apache accessible from jump host: `curl http://stapp01:8089`

**Common Issues:**
- Apache not running
- Wrong port configuration
- Port conflict with another service
- Firewall blocking connections
- SELinux preventing port binding

---

## What is Apache HTTP Server?

**Apache = Most popular open-source web server**

**Key Features:**
- Serves static and dynamic web content
- Highly configurable and modular
- Cross-platform (Linux, Windows, macOS)
- Powers ~30% of all websites

**Common Uses:**
- Web hosting
- Reverse proxy
- Load balancing
- API endpoints

---

## Server Information

| Server | Username | Password | Service Name |
|--------|----------|----------|--------------|
| stapp01 | tony | Ir0nM@n | httpd (RHEL/CentOS) |
| stapp02 | steve | Am3ric@ | httpd (RHEL/CentOS) |
| stapp03 | banner | BigGr33n | httpd (RHEL/CentOS) |

**Note:** On Debian/Ubuntu systems, service name is `apache2` instead of `httpd`

---

## Troubleshooting Process

### Step 1: Confirm the Problem from Jump Host

```bash
# Test HTTP connectivity
curl -I --max-time 5 http://stapp01:8089

# Test TCP port
nc -vz stapp01 8089

# Alternative test
telnet stapp01 8089
```

**Expected if problem exists:**
```
curl: (7) Failed to connect to stapp01 port 8089: Connection refused
# or
curl: (28) Connection timed out
```

**Exit telnet:** Press `Ctrl+]`, then type `quit`

---

### Step 2: SSH to App Server

```bash
ssh tony@stapp01
# Password: Ir0nM@n
```

---

### Step 3: Identify Linux Distribution

```bash
cat /etc/os-release
```

**Important for commands:**
- **RHEL/CentOS:** Service = `httpd`, Config = `/etc/httpd/`
- **Debian/Ubuntu:** Service = `apache2`, Config = `/etc/apache2/`

---

### Step 4: Check Apache Service Status

```bash
# RHEL/CentOS
sudo systemctl status httpd -l --no-pager

# Debian/Ubuntu
sudo systemctl status apache2 -l --no-pager
```

**Check for:**

| Status | Meaning | Action |
|--------|---------|--------|
| `active (running)` |  Service is running | Check port configuration |
| `inactive (dead)` |  Service stopped | Start the service |
| `failed` |  Service crashed | Check logs, fix error, restart |

**If service is not running:**
```bash
# RHEL/CentOS
sudo systemctl restart httpd

# Debian/Ubuntu
sudo systemctl restart apache2
```

---

### Step 5: Check What's Using Port 8089

```bash
# Preferred command (ss)
sudo ss -tulnp | grep -E ':8089\b'

# Alternative (netstat)
sudo netstat -tulnp | grep -E ':8089\b'
```

**Example outputs:**

#### Scenario 1: Apache is listening (Good!)
```
tcp  0  0  0.0.0.0:8089  0.0.0.0:*  LISTEN  1234/httpd
```
✅ Apache (httpd) is bound to port 8089

#### Scenario 2: Different process is listening (Problem!)
```
tcp  0  0  0.0.0.0:8089  0.0.0.0:*  LISTEN  5678/sendmail
```
❌ Another service is using the port

#### Scenario 3: Nothing listening (Problem!)
```
(no output)
```
❌ No service is listening on port 8089

---

### Step 6: Free the Port (If Occupied by Another Service)

#### Check Process Details

```bash
sudo ps -fp <PID>
sudo ls -l /proc/<PID>/exe
```

#### Stop Conflicting Service

```bash
# If it's a systemd service
sudo systemctl stop <service-name>
sudo systemctl disable <service-name>  # Prevent auto-start

# Verify port is free
sudo ss -tulnp | grep -E ':8089\b'
```

#### Kill Process (Last Resort)

```bash
sudo kill <PID>
sleep 1

# Check if still running
sudo ss -tulnp | grep -E ':8089\b'

# Force kill if necessary
sudo kill -9 <PID>
```

---

### Step 7: Configure Apache to Listen on Port 8089

#### Check Current Listen Configuration

```bash
# RHEL/CentOS
sudo grep -R --line-number '^Listen' /etc/httpd

# Debian/Ubuntu
sudo grep -R --line-number '^Listen' /etc/apache2
```

**Example output:**
```
/etc/httpd/conf/httpd.conf:52:Listen 80
```

#### Add Listen Directive (If Missing)

**RHEL/CentOS:**
```bash
echo "Listen 8089" | sudo tee /etc/httpd/conf.d/listen-8089.conf
```

**Debian/Ubuntu:**
```bash
sudo mkdir -p /etc/apache2/ports.d
echo "Listen 8089" | sudo tee /etc/apache2/ports.d/8089.conf
```

#### Test Configuration Syntax

```bash
# RHEL/CentOS
sudo apachectl -t

# Debian/Ubuntu
sudo apache2ctl -t
```

**Expected output:**
```
Syntax OK
```

---

### Step 8: Restart Apache and Verify

```bash
sudo systemctl daemon-reload

# RHEL/CentOS
sudo systemctl restart httpd
sudo systemctl status httpd -l --no-pager

# Debian/Ubuntu
sudo systemctl restart apache2
sudo systemctl status apache2 -l --no-pager
```

**Verify listening socket:**
```bash
sudo ss -tulnp | grep -E ':8089\b'
```

**Expected output:**
```
tcp  0  0  0.0.0.0:8089  0.0.0.0:*  LISTEN  1234/httpd
tcp6 0  0  :::8089       :::*       LISTEN  1234/httpd
```

✅ Apache is now listening on port 8089

---

### Step 9: Configure Firewall

Linux systems may have different firewall solutions. Check in order:

#### A) nftables (CentOS Stream 9+ Default)

```bash
# Check if nftables is active
sudo systemctl status nftables

# View current rules
sudo nft list ruleset

# Allow port 8089
sudo nft add rule inet filter input tcp dport 8089 accept

# Persist rules
sudo sh -c 'nft list ruleset > /etc/sysconfig/nftables.conf'
sudo systemctl reload nftables
```

#### B) firewalld (Common on RHEL/CentOS)

```bash
# Check if firewalld is active
sudo systemctl status firewalld

# Add port permanently
sudo firewall-cmd --permanent --add-port=8089/tcp

# Reload firewall
sudo firewall-cmd --reload

# Verify
sudo firewall-cmd --list-ports
```

#### C) iptables (Legacy)

```bash
# Add rule
sudo iptables -I INPUT -p tcp --dport 8089 -j ACCEPT

# Save rules (RHEL/CentOS)
sudo iptables-save | sudo tee /etc/sysconfig/iptables

# Verify
sudo iptables -L -n | grep 8089
```

---

### Step 10: Configure SELinux (RHEL/CentOS Only)

SELinux may prevent Apache from binding to non-standard ports.

#### Check SELinux Status

```bash
getenforce
```

**If output is `Enforcing`:**

#### Check Allowed HTTP Ports

```bash
sudo semanage port -l | grep http_port_t
```

**Example output:**
```
http_port_t                    tcp      80, 81, 443, 488, 8008, 8009, 8443, 9000
```

**If 8089 is NOT in the list:**

#### Install Required Tool (if needed)

```bash
sudo yum install -y policycoreutils-python-utils
```

#### Add Port to SELinux Policy

```bash
# Add new port
sudo semanage port -a -t http_port_t -p tcp 8089

# Or modify if exists
sudo semanage port -m -t http_port_t -p tcp 8089
```

#### Verify

```bash
sudo semanage port -l | grep http_port_t | grep 8089
```

---

### Step 11: Check Apache Logs (If Issues Persist)

```bash
# View systemd journal
sudo journalctl -u httpd --no-pager -n 80

# View error log
sudo tail -n 50 /var/log/httpd/error_log

# Debian/Ubuntu path
sudo tail -n 50 /var/log/apache2/error.log
```

**Common errors:**

| Error | Meaning | Solution |
|-------|---------|----------|
| `(98)Address already in use` | Port occupied | Free the port (Step 6) |
| `Permission denied` | SELinux/permissions | Fix SELinux (Step 10) |
| `Unable to open logs` | Log directory issue | Check permissions on log dir |

---

### Step 12: Verification

#### Test Locally on App Server

```bash
# Test with curl
curl -I http://localhost:8089
curl http://localhost:8089
```

**Expected output:**
```
HTTP/1.1 200 OK
Date: Thu, 26 Dec 2024 10:30:00 GMT
Server: Apache/2.4.6 (CentOS)
Content-Type: text/html; charset=UTF-8
```

#### Test from Jump Host

```bash
# From jump host
curl -I http://stapp01:8089
curl http://stapp01:8089
nc -vz stapp01 8089
telnet stapp01 8089
```

**Success indicators:**
- ✅ `HTTP/1.1 200 OK`
- ✅ HTML content returned
- ✅ Connection successful in nc/telnet

---

### Step 13: Network Connectivity Check (If Still Failing)

```bash
# From jump host
ping -c 3 stapp01

# Trace route
traceroute -n stapp01
# Or
tracepath stapp01
```

**If ping fails:**
- ❌ Network routing problem
- Contact network/infrastructure team
- Check routers, VLANs, network ACLs

**If ping works but port blocked:**
- Check intermediate firewalls
- Check network ACLs
- May require infrastructure team assistance

---

## 📊 Complete Troubleshooting Workflow

```
1. Confirm problem from jump host (curl/nc)
   ↓
2. SSH to app server
   ↓
3. Check Apache service status
   ↓
4. Check what's using port 8089
   ↓
5. Free port if occupied
   ↓
6. Verify Listen directive in config
   ↓
7. Add Listen 8089 if missing
   ↓
8. Restart Apache
   ↓
9. Configure firewall (allow 8089)
   ↓
10. Configure SELinux (if enforcing)
   ↓
11. Test locally (curl localhost:8089)
   ↓
12. Test from jump host
   ↓
✅ Apache accessible on port 8089
```

---

## 🎯 Quick Troubleshooting Checklist

- [ ] SSH to app server: `ssh tony@stapp01`
- [ ] Check service: `sudo systemctl status httpd`
- [ ] Check port: `sudo ss -tulnp | grep 8089`
- [ ] Free port if occupied by another service
- [ ] Verify Listen directive: `sudo grep -i listen /etc/httpd/conf*`
- [ ] Add `Listen 8089` if missing
- [ ] Restart Apache: `sudo systemctl restart httpd`
- [ ] Check firewall: `sudo firewall-cmd --list-ports`
- [ ] Open port: `sudo firewall-cmd --permanent --add-port=8089/tcp`
- [ ] Check SELinux: `getenforce` + `semanage port`
- [ ] Test locally: `curl http://localhost:8089`
- [ ] Test remotely: `curl http://stapp01:8089`

---

## 🔗 Related Commands

```bash
# Service management
sudo systemctl status httpd
sudo systemctl start httpd
sudo systemctl stop httpd
sudo systemctl restart httpd
sudo systemctl enable httpd

# Port checking
sudo ss -tulnp | grep 8089
sudo netstat -tulnp | grep 8089
sudo lsof -i :8089

# Configuration testing
sudo apachectl -t
sudo apachectl -S         # Show virtual hosts
sudo apache2ctl -t
sudo apache2ctl -S

# Process management
ps -ef | grep httpd
ps aux | grep apache
sudo kill <PID>
sudo kill -9 <PID>

# Firewall (firewalld)
sudo firewall-cmd --list-all
sudo firewall-cmd --list-ports
sudo firewall-cmd --permanent --add-port=8089/tcp
sudo firewall-cmd --reload

# Firewall (iptables)
sudo iptables -L -n
sudo iptables -I INPUT -p tcp --dport 8089 -j ACCEPT
sudo iptables-save

# SELinux
getenforce
sudo semanage port -l | grep http_port_t
sudo semanage port -a -t http_port_t -p tcp 8089

# Logs
sudo journalctl -u httpd -f
sudo tail -f /var/log/httpd/error_log
sudo tail -f /var/log/httpd/access_log

# Testing
curl -I http://localhost:8089
curl http://localhost:8089
nc -vz stapp01 8089
telnet stapp01 8089
```

---

##  Common Error Messages

### Error: Address already in use (98)

**Meaning:** Another process is using port 8089

**Solution:**
```bash
# Find the process
sudo ss -tulnp | grep 8089

# Stop the conflicting service
sudo systemctl stop <service-name>
```

---

### Error: No route to host

**Meaning:** Network routing issue or firewall blocking

**Solution:**
```bash
# Test network connectivity
ping stapp01

# Check firewall
sudo firewall-cmd --list-ports

# Open port
sudo firewall-cmd --permanent --add-port=8089/tcp
sudo firewall-cmd --reload
```

---

### Error: Permission denied / SELinux denial

**Meaning:** SELinux preventing Apache from binding to port

**Solution:**
```bash
# Check SELinux status
getenforce

# Add port to policy
sudo semanage port -a -t http_port_t -p tcp 8089
```

---

### Error: Unable to open logs on startup

**Meaning:** Apache cannot write to log directory

**Solution:**
```bash
# Check log directory permissions
ls -la /var/log/httpd/

# Fix permissions
sudo chown -R apache:apache /var/log/httpd/
sudo chmod 755 /var/log/httpd/
```

---

## 💡 Best Practices

### 1. Always Test Configuration Before Restart

```bash
sudo apachectl -t
```

### 2. Check Logs After Changes

```bash
sudo tail -f /var/log/httpd/error_log
```

### 3. Use Specific Port Configurations

```bash
# Separate file for each custom port
/etc/httpd/conf.d/listen-8089.conf
```

### 4. Document Firewall Changes

```bash
# Add comment when adding rules
sudo firewall-cmd --permanent --add-port=8089/tcp --info-text="Custom Apache port"
```

### 5. Monitor Apache Status

```bash
# Set up monitoring
watch -n 5 'sudo systemctl status httpd'
```

---

## 📚 Additional Information

### Apache Configuration Files

**RHEL/CentOS:**
```
/etc/httpd/
├── conf/
│   └── httpd.conf         # Main config
├── conf.d/                # Additional configs
│   ├── listen-8089.conf   # Custom port
│   └── ssl.conf           # SSL config
└── conf.modules.d/        # Module configs
```

**Debian/Ubuntu:**
```
/etc/apache2/
├── apache2.conf           # Main config
├── ports.conf             # Port configuration
├── sites-available/       # Available sites
├── sites-enabled/         # Enabled sites
└── mods-available/        # Available modules
```

### Virtual Host Example

```apache
<VirtualHost *:8089>
    ServerName example.com
    DocumentRoot /var/www/html
    
    <Directory /var/www/html>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    
    ErrorLog /var/log/httpd/example-error.log
    CustomLog /var/log/httpd/example-access.log combined
</VirtualHost>
```

---

**Day 12 Complete!** 🌐✨