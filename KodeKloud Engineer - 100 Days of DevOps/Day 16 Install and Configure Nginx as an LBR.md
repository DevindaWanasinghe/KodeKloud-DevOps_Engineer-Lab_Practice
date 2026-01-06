# Day 16: Install and Configure Nginx as Load Balancer

## Task Overview
Configure Nginx as a load balancer (LBR) to distribute traffic across three Apache web servers for high availability.

**Requirements:**
- Install Nginx on LBR server
- Configure load balancing for all app servers
- Use only `/etc/nginx/nginx.conf` (main config file)
- Don't modify Apache ports on app servers
- Ensure Apache is running on all app servers

---

## ⚖️ What is Load Balancing?

**Load Balancer = Distributes incoming traffic across multiple servers**

**Benefits:**
- **High Availability** - Service continues if one server fails
- **Scalability** - Handle more traffic by adding servers
- **Performance** - Distribute load evenly
- **Reliability** - Automatic failover

**Load Balancing Algorithms:**
- **Round Robin** - Distribute requests sequentially (default)
- **Least Connections** - Send to server with fewest connections
- **IP Hash** - Same client always goes to same server
- **Weighted** - Prioritize based on server capacity

---

## Infrastructure

| Server | IP Address | Role | Service | Port |
|--------|------------|------|---------|------|
| stlb01 | 172.16.238.14 | Load Balancer | nginx | 80 |
| stapp01 | 172.16.238.10 | App Server 1 | httpd | 8082 |
| stapp02 | 172.16.238.11 | App Server 2 | httpd | 8082 |
| stapp03 | 172.16.238.12 | App Server 3 | httpd | 8082 |

**Traffic Flow:**
```
Users → LBR (nginx:80) → App Servers (httpd:8082)
```

---

## 📝 Implementation Steps

### Step 0: Access Servers

#### Login to Load Balancer

```bash
ssh loki@172.16.238.14
# Password: Mischi3f
```

#### Login to App Servers (for verification)

```bash
# App Server 1
ssh tony@172.16.238.10
# Password: Ir0nM@n

# App Server 2
ssh steve@172.16.238.11
# Password: Am3ric@

# App Server 3
ssh banner@172.16.238.12
# Password: BigGr33n
```

---

### Step 1: Verify Apache on App Servers

**On each app server (stapp01, stapp02, stapp03):**

#### Check Apache Status

```bash
sudo systemctl status httpd
```

**Expected output:**
```
● httpd.service - The Apache HTTP Server
   Loaded: loaded
   Active: active (running)
```

✅ **Must be running on all servers**

---

#### Check Apache Port

```bash
grep -i "^Listen" /etc/httpd/conf/httpd.conf
```

**Expected output:**
```
Listen 8082
```

**Important:** 
- ❌ Do NOT change this port
- ✅ Use 8082 in Nginx upstream configuration

---

### Step 2: Install Nginx on LBR Server

**On LBR server (stlb01):**

```bash
# Install Nginx
sudo yum install nginx -y

# Enable on boot
sudo systemctl enable nginx

# Start service
sudo systemctl start nginx
```

**Verify installation:**
```bash
nginx -v
sudo systemctl status nginx
```

---

### Step 3: Configure Nginx for Load Balancing

#### Backup Original Configuration

```bash
sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup
```

#### Edit Main Configuration

```bash
sudo vi /etc/nginx/nginx.conf
```

#### Replace with Load Balancer Configuration

```nginx
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;

include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}

http {
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    access_log /var/log/nginx/access.log main;

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 4096;

    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # Upstream: Backend App Servers
    upstream nautilus_app {
        server 172.16.238.10:8082 max_fails=3 fail_timeout=30s;
        server 172.16.238.11:8082 max_fails=3 fail_timeout=30s;
        server 172.16.238.12:8082 max_fails=3 fail_timeout=30s;
    }

    # Server: Load Balancer
    server {
        listen 80;
        listen [::]:80;
        server_name _;

        location / {
            proxy_pass http://nautilus_app;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            add_header X-Upstream-Addr $upstream_addr;
        }

        error_page 404 /404.html;
        location = /404.html {
            internal;
        }

        error_page 500 502 503 504 /50x.html;
        location = /50x.html {
            internal;
        }
    }
}
```

**Save and exit:**
- Press `Esc`
- Type `:wq`
- Press `Enter`

---

### Configuration Explained

#### Upstream Block

```nginx
upstream nautilus_app {
    server 172.16.238.10:8082 max_fails=3 fail_timeout=30s;
    server 172.16.238.11:8082 max_fails=3 fail_timeout=30s;
    server 172.16.238.12:8082 max_fails=3 fail_timeout=30s;
}
```

**Parameters:**

| Parameter | Value | Meaning |
|-----------|-------|---------|
| `server` | IP:PORT | Backend server address |
| `max_fails=3` | 3 attempts | Mark server down after 3 failures |
| `fail_timeout=30s` | 30 seconds | Time to mark server as unavailable |

**What it does:**
- Defines backend server pool
- Configures health checking
- Round-robin distribution (default)

---

#### Server Block

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name _;
```

**What it does:**
- Listen on port 80 (HTTP)
- Accept all hostnames (`_`)
- IPv4 and IPv6 support

---

#### Location Block

```nginx
location / {
    proxy_pass http://nautilus_app;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    add_header X-Upstream-Addr $upstream_addr;
}
```

**Headers explained:**

| Header | Purpose |
|--------|---------|
| `Host` | Original hostname from client |
| `X-Real-IP` | Client's real IP address |
| `X-Forwarded-For` | Chain of proxies |
| `X-Forwarded-Proto` | Original protocol (http/https) |
| `X-Upstream-Addr` | Which backend handled request (for testing) |

---

### Step 4: Test and Apply Configuration

#### Test Configuration Syntax

```bash
sudo nginx -t
```

**Expected output:**
```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

**If errors:**
- Check for typos
- Verify IP addresses match
- Ensure correct ports (8082)

---

#### Reload Nginx

```bash
sudo systemctl reload nginx
```

**Or restart:**
```bash
sudo systemctl restart nginx
```

---

### Step 5: Verify Load Balancing

#### Test Distribution Locally

```bash
for i in {1..50}; do curl -s -I http://127.0.0.1 | grep X-Upstream-Addr; done | sort | uniq -c
```

**Expected output:**
```
     16 X-Upstream-Addr: 172.16.238.10:8082
     17 X-Upstream-Addr: 172.16.238.11:8082
     17 X-Upstream-Addr: 172.16.238.12:8082
```

**What it shows:**
- ✅ All three servers receiving requests
- ✅ Traffic distributed fairly (numbers don't need to be exactly equal)
- ✅ Round-robin working

---

#### Test from Jump Host

```bash
# From jump host
curl http://172.16.238.14
```

**Or check headers:**
```bash
curl -I http://172.16.238.14
```

**Expected:**
- HTTP 200 OK
- Website content displayed
- No errors

---

### Step 6: Ensure Services Start on Boot

#### On LBR Server

```bash
sudo systemctl enable nginx
sudo systemctl is-enabled nginx
```

**Expected output:**
```
enabled
```

---

#### On App Servers (Verify Apache)

```bash
sudo systemctl is-enabled httpd
sudo systemctl is-active httpd
```

**Expected output:**
```
enabled
active
```

---

## 📊 Complete Workflow

```
1. Verify Apache running on all app servers
   ↓
2. Check Apache ports (8082)
   ↓
3. Install Nginx on LBR
   ↓
4. Backup original nginx.conf
   ↓
5. Configure upstream block (3 servers)
   ↓
6. Configure server block (listen 80)
   ↓
7. Add proxy settings and headers
   ↓
8. Test configuration (nginx -t)
   ↓
9. Reload Nginx
   ↓
10. Test load distribution
   ↓
11. Enable services on boot
   ↓
✅ Load balancer operational
```

---

## ✅ Verification Checklist

- [ ] Apache running on stapp01
- [ ] Apache running on stapp02
- [ ] Apache running on stapp03
- [ ] Apache port 8082 on all servers
- [ ] Nginx installed on LBR
- [ ] Upstream block configured with all 3 servers
- [ ] Server block configured (listen 80)
- [ ] Proxy headers configured
- [ ] Configuration syntax valid (nginx -t)
- [ ] Nginx reloaded/restarted
- [ ] Load distribution test shows all servers
- [ ] Website accessible via LBR IP
- [ ] Nginx enabled on boot
- [ ] Apache enabled on boot (all servers)

---

## 🔗 Related Commands

```bash
# Nginx management
sudo systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable nginx

# Configuration testing
sudo nginx -t
sudo nginx -T    # Test and dump config

# View upstream status
curl -I http://127.0.0.1

# Test load distribution
for i in {1..50}; do curl -s -I http://127.0.0.1 | grep X-Upstream-Addr; done | sort | uniq -c

# Check which backend responded
curl -I http://172.16.238.14 2>&1 | grep X-Upstream-Addr

# Logs
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log

# Apache status (on app servers)
sudo systemctl status httpd
sudo ss -tulpn | grep 8082
```

---

## 🛠️ Troubleshooting

### Issue: nginx -t fails

**Check syntax errors:**
```bash
sudo nginx -t
```

**Common mistakes:**
- Missing semicolons
- Wrong IP addresses
- Incorrect port numbers
- Unclosed brackets

---

### Issue: Load distribution shows only one server

**Check upstream configuration:**
```bash
sudo grep -A 5 "upstream nautilus_app" /etc/nginx/nginx.conf
```

**Verify all servers listed:**
- 172.16.238.10:8082
- 172.16.238.11:8082
- 172.16.238.12:8082

---

### Issue: 502 Bad Gateway

**Meaning:** Nginx can't reach backend servers

**Check 1: Apache running?**
```bash
# On each app server
sudo systemctl status httpd
```

**Check 2: Apache listening on 8082?**
```bash
# On each app server
sudo ss -tulpn | grep 8082
```

**Check 3: Firewall blocking?**
```bash
# On LBR
telnet 172.16.238.10 8082
telnet 172.16.238.11 8082
telnet 172.16.238.12 8082
```

---

### Issue: Only some servers showing in distribution

**Check logs:**
```bash
sudo tail -f /var/log/nginx/error.log
```

**Look for:**
- Connection refused
- Timeout errors
- Upstream server errors

**Fix failed server:**
```bash
# On problematic app server
sudo systemctl restart httpd
sudo systemctl status httpd
```

---

## 💡 Best Practices

### 1. Health Checks

```nginx
upstream nautilus_app {
    server 172.16.238.10:8082 max_fails=3 fail_timeout=30s;
    server 172.16.238.11:8082 max_fails=3 fail_timeout=30s;
    server 172.16.238.12:8082 max_fails=3 fail_timeout=30s;
    
    keepalive 32;  # Keep connections alive
}
```

### 2. Weighted Load Balancing

```nginx
upstream nautilus_app {
    server 172.16.238.10:8082 weight=3;  # More powerful server
    server 172.16.238.11:8082 weight=2;
    server 172.16.238.12:8082 weight=1;
}
```

### 3. Least Connections Method

```nginx
upstream nautilus_app {
    least_conn;  # Send to server with fewest connections
    server 172.16.238.10:8082;
    server 172.16.238.11:8082;
    server 172.16.238.12:8082;
}
```

### 4. IP Hash for Session Persistence

```nginx
upstream nautilus_app {
    ip_hash;  # Same client always goes to same server
    server 172.16.238.10:8082;
    server 172.16.238.11:8082;
    server 172.16.238.12:8082;
}
```

### 5. Backup Server

```nginx
upstream nautilus_app {
    server 172.16.238.10:8082;
    server 172.16.238.11:8082;
    server 172.16.238.12:8082;
    server 172.16.238.13:8082 backup;  # Only used if others fail
}
```

---

## 📚 Load Balancing Concepts

### Round Robin (Default)

```
Request 1 → Server 1
Request 2 → Server 2
Request 3 → Server 3
Request 4 → Server 1 (cycle repeats)
```

**Pros:** Simple, fair distribution  
**Cons:** Doesn't consider server load

### Least Connections

```
Server 1: 5 connections  → Skip
Server 2: 3 connections  → Choose ✓
Server 3: 4 connections  → Skip
```

**Pros:** Better for varying request times  
**Cons:** More complex

### IP Hash

```
Client IP: 192.168.1.100
Hash result → Always Server 2
```

**Pros:** Session persistence  
**Cons:** Uneven distribution possible

---

## 🔍 Monitoring Load Balancer

### Check Active Connections

```bash
# View Nginx status
sudo ss -s

# Count active connections per backend
sudo ss -tan | grep -E ':(8082)' | wc -l
```

### Monitor Access Patterns

```bash
# Most requested URLs
sudo awk '{print $7}' /var/log/nginx/access.log | sort | uniq -c | sort -nr | head

# Response codes
sudo awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c
```

### Real-time Traffic

```bash
sudo tail -f /var/log/nginx/access.log | grep --line-buffered X-Upstream-Addr
```

---

## 🎯 Testing Scenarios

### Scenario 1: Server Failure

```bash
# Stop Apache on one server
sudo systemctl stop httpd

# Test from LBR - should still work
curl http://127.0.0.1

# Check distribution - failed server should be absent
for i in {1..20}; do curl -s -I http://127.0.0.1 | grep X-Upstream-Addr; done | sort | uniq -c
```

### Scenario 2: High Load

```bash
# Generate load
for i in {1..1000}; do curl -s http://127.0.0.1 > /dev/null & done

# Monitor distribution
watch 'sudo ss -tan | grep :8082 | wc -l'
```

---

**Day 16 Complete!** ⚖️✨