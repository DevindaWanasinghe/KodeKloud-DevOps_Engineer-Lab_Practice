# Day 15: Setup SSL for Nginx

## Task Overview
Install and configure Nginx with SSL/TLS on App Server 3, deploy self-signed certificate, and create a welcome page accessible via HTTPS.

**Requirements:**
1. Install and configure Nginx on App Server 3
2. Deploy SSL certificate and key
3. Create index.html with "Welcome!" message
4. Test HTTPS access from jump host

---

## 🔒 What is SSL/TLS?

**SSL/TLS = Secure Sockets Layer / Transport Layer Security**

**Purpose:**
- Encrypts data between client and server
- Verifies server identity
- Protects against man-in-the-middle attacks
- Enables HTTPS (HTTP over SSL/TLS)

**Key Components:**
- **Certificate (.crt)** - Public certificate proving identity
- **Private Key (.key)** - Secret key for encryption
- **Self-signed** - Certificate signed by owner (for testing)
- **CA-signed** - Certificate signed by trusted authority (for production)

**Why Important:**
- Data privacy and security
- Browser trust indicators
- SEO benefits (Google ranking)
- Compliance requirements (PCI DSS, HIPAA)

---

## Server Information

| Server | IP Address | Username | Password | Service |
|--------|------------|----------|----------|---------|
| App Server 3 | 172.16.238.12 | banner | BigGr33n | nginx |

**Files:**
- Certificate: `/tmp/nautilus.crt`
- Private Key: `/tmp/nautilus.key`
- Destination: `/etc/nginx/ssl/`
- Document Root: `/usr/share/nginx/html`

---

## 📝 Implementation Steps

### Step 0: SSH to App Server 3

```bash
ssh banner@172.16.238.12
# Password: BigGr33n
```

---

### Step 1: Verify System and Nginx

#### Check OS Version

```bash
cat /etc/os-release
```

**Expected output:**
```
NAME="CentOS Stream"
VERSION="9"
...
```

#### Check Nginx Installation

```bash
nginx -v
```

**Expected output:**
```
nginx version: nginx/1.20.1
```

#### Check Nginx Status

```bash
sudo systemctl status nginx
```

**If not installed:**
```bash
sudo dnf install -y nginx
```

---

### Step 2: Move SSL Files to Secure Location

#### Create SSL Directory

```bash
sudo mkdir -p /etc/nginx/ssl
```

#### Move Certificate and Key

```bash
# Move certificate
sudo mv /tmp/nautilus.crt /etc/nginx/ssl/

# Move private key
sudo mv /tmp/nautilus.key /etc/nginx/ssl/
```

**Verify files moved:**
```bash
ls -la /etc/nginx/ssl/
```

**Expected output:**
```
-rw-r--r-- 1 root root 1234 Dec 26 10:00 nautilus.crt
-rw-r--r-- 1 root root 1704 Dec 26 10:00 nautilus.key
```

---

### Step 2a: Create Self-Signed Certificate (If Files Missing)

If certificate files don't exist in `/tmp/`, create them:

```bash
sudo openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/nautilus.key \
  -out /etc/nginx/ssl/nautilus.crt \
  -subj "/C=US/ST=State/L=City/O=xFusionCorp/OU=IT/CN=stapp03.stratos.xfusioncorp.com"
```

**Command breakdown:**

| Parameter | Value | Meaning |
|-----------|-------|---------|
| `req` | Request | Certificate signing request |
| `-x509` | Self-signed | Create self-signed certificate |
| `-nodes` | No DES | Don't encrypt private key |
| `-days 365` | Validity | Certificate valid for 1 year |
| `-newkey rsa:2048` | Key type | Generate 2048-bit RSA key |
| `-keyout` | Key file | Output path for private key |
| `-out` | Cert file | Output path for certificate |
| `-subj` | Subject | Certificate identity info |

**Subject fields explained:**
- `C=US` - Country
- `ST=State` - State/Province
- `L=City` - Locality/City
- `O=xFusionCorp` - Organization
- `OU=IT` - Organizational Unit
- `CN=stapp03...` - Common Name (server FQDN)

---

### Step 3: Set Secure File Permissions

```bash
# Private key: readable only by root
sudo chmod 600 /etc/nginx/ssl/nautilus.key

# Certificate: readable by all
sudo chmod 644 /etc/nginx/ssl/nautilus.crt

# Set ownership to root
sudo chown root:root /etc/nginx/ssl/nautilus.*
```

**Permission breakdown:**

| File | Permission | Meaning |
|------|------------|---------|
| Private key | 600 | Only root can read/write |
| Certificate | 644 | Everyone can read, only root can write |

**Why this matters:**
- Private key must be protected (contains encryption key)
- Certificate can be public (contains only identity info)
- Root ownership prevents tampering

---

### Step 4: Configure SELinux (If Enforcing)

#### Check SELinux Status

```bash
getenforce
```

**If output is `Enforcing`:**

#### Install SELinux Management Tools

```bash
sudo dnf install -y policycoreutils-python-utils
```

#### Set SELinux Context for SSL Files

```bash
# Add file context rules
sudo semanage fcontext -a -t cert_t '/etc/nginx/ssl/nautilus.crt'
sudo semanage fcontext -a -t cert_t '/etc/nginx/ssl/nautilus.key'

# Apply the context
sudo restorecon -v /etc/nginx/ssl/nautilus.crt /etc/nginx/ssl/nautilus.key
```

**What it does:**
- Labels files with `cert_t` type
- Allows Nginx to read certificate files
- Prevents SELinux from blocking SSL

---

### Step 5: Configure Nginx for SSL

#### Create Nginx Configuration File

```bash
sudo tee /etc/nginx/conf.d/nautilus.conf > /dev/null <<'EOF'
# Redirect HTTP to HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name stapp03.stratos.xfusioncorp.com 172.16.238.12;
    return 301 https://$host$request_uri;
}

# HTTPS server
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name stapp03.stratos.xfusioncorp.com 172.16.238.12;

    ssl_certificate     /etc/nginx/ssl/nautilus.crt;
    ssl_certificate_key /etc/nginx/ssl/nautilus.key;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
```

**Configuration explained:**

#### HTTP Server Block (Port 80)
```nginx
listen 80;                      # Listen on HTTP port
return 301 https://$host$request_uri;  # Redirect to HTTPS
```
**Purpose:** Force all traffic to use HTTPS

#### HTTPS Server Block (Port 443)
```nginx
listen 443 ssl http2;           # Listen on HTTPS with HTTP/2
ssl_certificate     /etc/nginx/ssl/nautilus.crt;      # Public cert
ssl_certificate_key /etc/nginx/ssl/nautilus.key;      # Private key
ssl_protocols TLSv1.2 TLSv1.3;  # Only secure protocols
root /usr/share/nginx/html;     # Document root
```

**Why this approach:**
- Keeps main `nginx.conf` untouched
- Uses standard `/etc/nginx/conf.d/` for custom configs
- Enables HTTP/2 for better performance
- Uses secure TLS protocols only

---

### Step 6: Create Welcome Page

```bash
# Create document root directory
sudo mkdir -p /usr/share/nginx/html

# Create index.html
echo "Welcome!" | sudo tee /usr/share/nginx/html/index.html

# Set proper permissions
sudo chmod 644 /usr/share/nginx/html/index.html
sudo chown root:root /usr/share/nginx/html/index.html
```

**Verify content:**
```bash
cat /usr/share/nginx/html/index.html
```

**Expected output:**
```
Welcome!
```

---

### Step 7: Test Nginx Configuration

```bash
sudo nginx -t
```

**Expected output:**
```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

**If errors:**
- Check file paths in configuration
- Verify certificate files exist
- Look for typos in config file

---

### Step 8: Start and Enable Nginx

```bash
# Start nginx and enable on boot
sudo systemctl enable --now nginx

# Check status
sudo systemctl status nginx
```

**Expected output:**
```
● nginx.service - The nginx HTTP and reverse proxy server
   Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled)
   Active: active (running) since Thu 2024-12-26 10:00:00 UTC
```

**Look for:**
- ✅ `enabled` - Starts on boot
- ✅ `active (running)` - Currently running

---

### Step 9: Configure Firewall

#### Check Firewall Status

```bash
sudo systemctl is-active firewalld
```

**If active:**

```bash
# Allow HTTP
sudo firewall-cmd --permanent --add-service=http

# Allow HTTPS
sudo firewall-cmd --permanent --add-service=https

# Reload firewall
sudo firewall-cmd --reload

# Verify
sudo firewall-cmd --list-services
```

**Expected services:**
```
dhcpv6-client http https ssh
```

---

### Step 10: Verify Nginx is Listening

```bash
sudo ss -tulpn | grep nginx
```

**Expected output:**
```
tcp   LISTEN 0   511   0.0.0.0:80      0.0.0.0:*   users:(("nginx",pid=1234))
tcp   LISTEN 0   511   0.0.0.0:443     0.0.0.0:*   users:(("nginx",pid=1234))
tcp   LISTEN 0   511      [::]:80         [::]:*   users:(("nginx",pid=1234))
tcp   LISTEN 0   511      [::]:443        [::]:*   users:(("nginx",pid=1234))
```

✅ **Indicators:**
- Listening on port 80 (HTTP)
- Listening on port 443 (HTTPS)
- Both IPv4 and IPv6

---

### Step 11: Test SSL Locally

```bash
openssl s_client -connect 127.0.0.1:443 -servername stapp03.stratos.xfusioncorp.com < /dev/null
```

**Look for in output:**
```
Certificate chain
 0 s:C = US, ST = State, L = City, O = xFusionCorp, OU = IT, CN = stapp03.stratos.xfusioncorp.com
   i:C = US, ST = State, L = City, O = xFusionCorp, OU = IT, CN = stapp03.stratos.xfusioncorp.com
---
Verify return code: 18 (self signed certificate)
```

✅ **Success indicators:**
- Certificate details shown
- Connection successful
- Self-signed noted (expected)

---

### Step 12: Final Test from Jump Host

**From jump host (as thor):**

#### Test HTTPS Headers

```bash
curl -Ik https://172.16.238.12/
```

**Command breakdown:**
- `-I` - Fetch headers only
- `-k` - Allow insecure (accept self-signed cert)

**Expected output:**
```
HTTP/2 200
server: nginx/1.20.1
date: Thu, 26 Dec 2024 10:30:00 GMT
content-type: text/html
content-length: 9
```

✅ **Success indicators:**
- `HTTP/2 200` - HTTPS working with HTTP/2
- `server: nginx` - Nginx is responding
- No connection errors

---

#### Test Page Content

```bash
curl -k https://172.16.238.12/
```

**Expected output:**
```
Welcome!
```

---

#### Test HTTP to HTTPS Redirect

```bash
curl -I http://172.16.238.12/
```

**Expected output:**
```
HTTP/1.1 301 Moved Permanently
Server: nginx/1.20.1
Location: https://172.16.238.12/
```

✅ **HTTP redirects to HTTPS as configured**

---

## 📊 Complete Setup Workflow

```
1. SSH to App Server 3
   ↓
2. Verify OS and Nginx
   ↓
3. Create /etc/nginx/ssl directory
   ↓
4. Move certificate and key files
   ↓
5. Set secure permissions (600/644)
   ↓
6. Configure SELinux (if enforcing)
   ↓
7. Create Nginx SSL configuration
   ↓
8. Create index.html with "Welcome!"
   ↓
9. Test configuration (nginx -t)
   ↓
10. Start and enable Nginx
   ↓
11. Configure firewall (open 80, 443)
   ↓
12. Verify ports listening
   ↓
13. Test SSL locally
   ↓
14. Test from jump host
   ↓
✅ HTTPS website operational
```

---

## 🎯 Verification Checklist

- [ ] SSH access to App Server 3
- [ ] Nginx installed and version checked
- [ ] SSL directory created (`/etc/nginx/ssl/`)
- [ ] Certificate file in place
- [ ] Private key file in place
- [ ] File permissions set (600 for key, 644 for cert)
- [ ] SELinux configured (if enforcing)
- [ ] Nginx SSL configuration created
- [ ] index.html created with "Welcome!"
- [ ] Configuration syntax tested (`nginx -t`)
- [ ] Nginx service started and enabled
- [ ] Firewall configured (HTTP + HTTPS)
- [ ] Nginx listening on ports 80 and 443
- [ ] SSL test locally successful
- [ ] HTTPS test from jump host successful (200 OK)
- [ ] Page content shows "Welcome!"
- [ ] HTTP redirects to HTTPS

---

## 🔗 Related Commands

```bash
# SSL/TLS
openssl version
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout key.key -out cert.crt
openssl s_client -connect host:443
openssl x509 -in cert.crt -text -noout

# Nginx
nginx -v
nginx -V    # Show compile options
nginx -t    # Test configuration
nginx -T    # Test and dump configuration
sudo systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx

# File permissions
ls -la /etc/nginx/ssl/
chmod 600 file
chmod 644 file
chown user:group file

# SELinux
getenforce
setenforce 0    # Temporary permissive
sudo semanage fcontext -l | grep nginx
sudo restorecon -Rv /etc/nginx/
sudo ausearch -m avc -ts recent

# Firewall
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload

# Testing
curl -Ik https://localhost/
curl -k https://localhost/
curl -I http://localhost/    # Test redirect
ss -tulpn | grep nginx
netstat -tulpn | grep nginx

# Logs
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
sudo journalctl -u nginx -f
```

---

## 🛠️ Troubleshooting

### Issue: nginx -t fails with certificate error

**Error:**
```
nginx: [emerg] cannot load certificate "/etc/nginx/ssl/nautilus.crt"
```

**Solution:**
```bash
# Check file exists
ls -la /etc/nginx/ssl/nautilus.crt

# Check permissions
sudo chmod 644 /etc/nginx/ssl/nautilus.crt

# Check SELinux context
ls -Z /etc/nginx/ssl/nautilus.crt
sudo restorecon -v /etc/nginx/ssl/nautilus.crt
```

---

### Issue: Connection refused from jump host

**Check 1: Nginx running?**
```bash
sudo systemctl status nginx
```

**Check 2: Ports listening?**
```bash
sudo ss -tulpn | grep nginx
```

**Check 3: Firewall open?**
```bash
sudo firewall-cmd --list-services
```

---

### Issue: SSL certificate warning

**Expected for self-signed certificate:**
```
curl: (60) SSL certificate problem: self signed certificate
```

**Solution:** Use `-k` flag
```bash
curl -k https://172.16.238.12/
```

---

### Issue: Permission denied

**Error in logs:**
```
[crit] 1234#0: *1 open() "/usr/share/nginx/html/index.html" failed (13: Permission denied)
```

**Solution:**
```bash
sudo chmod 644 /usr/share/nginx/html/index.html
sudo chown root:root /usr/share/nginx/html/index.html
```

---

### Issue: SELinux blocking Nginx

**Check for denials:**
```bash
sudo ausearch -m avc -ts recent | grep nginx
```

**Solution:**
```bash
sudo setsebool -P httpd_read_user_content 1
sudo restorecon -Rv /etc/nginx/
sudo restorecon -Rv /usr/share/nginx/html/
```

---

## 💡 Best Practices

### 1. Strong SSL Configuration

```nginx
# Modern SSL configuration
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256';
ssl_prefer_server_ciphers off;

# Enable HSTS (HTTP Strict Transport Security)
add_header Strict-Transport-Security "max-age=31536000" always;
```

### 2. Certificate Management

```bash
# Check certificate expiration
openssl x509 -in /etc/nginx/ssl/nautilus.crt -noout -dates

# View certificate details
openssl x509 -in /etc/nginx/ssl/nautilus.crt -text -noout
```

### 3. Security Headers

```nginx
# Add security headers
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
```

### 4. Performance Optimization

```nginx
# Enable gzip compression
gzip on;
gzip_vary on;
gzip_types text/plain text/css application/json application/javascript;

# Enable SSL session caching
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
```

### 5. Regular Maintenance

```bash
# Monitor logs
sudo tail -f /var/log/nginx/error.log

# Rotate certificates before expiry
# Test configuration after any changes
sudo nginx -t && sudo systemctl reload nginx
```

---

## 📚 SSL/TLS Concepts

### Certificate Chain

```
Root CA (Trust Anchor)
    ↓
Intermediate CA
    ↓
Server Certificate (nautilus.crt)
```

### Self-Signed vs CA-Signed

| Type | Use Case | Trust | Cost |
|------|----------|-------|------|
| **Self-signed** | Testing, internal | Manual trust required | Free |
| **CA-signed** | Production, public | Automatic browser trust | Paid/Free (Let's Encrypt) |

### TLS Handshake Process

```
1. Client Hello → Server
2. Server Hello + Certificate ← Server
3. Client verifies certificate
4. Key exchange
5. Encrypted communication begins
```

---

**Day 15 Complete!** 🔒✨