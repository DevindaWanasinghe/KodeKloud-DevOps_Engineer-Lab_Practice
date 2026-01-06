# Day 13: IPtables Installation and Configuration

## Task Overview
Secure Apache web servers by installing and configuring iptables firewall to allow access only from the Load Balancer host.

**Security Requirement:**
- Block Apache port 3000 (or 8088) for everyone
- Allow access ONLY from Load Balancer (LBR) host
- Make rules persistent across reboots

---

##  What is iptables?

**iptables = Linux kernel firewall and packet filtering system**

**Key Features:**
- Controls incoming/outgoing network traffic
- Filters packets based on rules
- Network Address Translation (NAT)
- Port forwarding and redirection
- Stateful packet inspection

**Use Cases:**
- Server security (block unwanted traffic)
- Access control (allow specific IPs)
- Port protection
- DDoS mitigation
- Network segmentation

---

##  Infrastructure Information

| Server | IP Address | Username | Password | Role |
|--------|------------|----------|----------|------|
| stapp01 | 172.16.238.10 | tony | Ir0nM@n | App Server |
| stapp02 | 172.16.238.11 | steve | Am3ric@ | App Server |
| stapp03 | 172.16.238.12 | banner | BigGr33n | App Server |
| stlb01 | 172.16.238.14 | loki | Mischi3f | Load Balancer |

**Service Details:**
- Apache listens on port: **8088**
- Allow access from: **172.16.238.14** (Load Balancer)
- Block all other sources

---

## 📝 Implementation Steps (Per Server)

### Step 1: Connect to App Server

```bash
# From jump host to stapp01
ssh tony@stapp01

# For stapp02
ssh steve@stapp02

# For stapp03
ssh banner@stapp03
```

---

### Step 2: Check Apache Status

```bash
sudo systemctl status httpd
```

**Expected output:**
```
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled)
   Active: active (running) since Thu 2024-12-26 10:00:00 UTC; 1h ago
```

**If not running:**
```bash
sudo systemctl start httpd
sudo systemctl enable httpd
```

---

### Step 3: Confirm Apache Port

```bash
sudo grep -i "Listen" /etc/httpd/conf/httpd.conf
```

**Expected output:**
```
Listen 8088
```

**What it shows:**
- Apache is configured to listen on port 8088
- This is the port we need to protect

---

### Step 4: Install iptables

```bash
sudo dnf install -y iptables-services
```

**Or on older systems:**
```bash
sudo yum install -y iptables-services
```

**Command breakdown:**
- `dnf/yum install` - Package manager
- `-y` - Automatically answer yes to prompts
- `iptables-services` - Provides iptables and systemd service

**What it installs:**
- iptables command-line tool
- iptables.service for persistence
- Dependencies for firewall management

---

### Step 5: Add Firewall Rules

#### Rule 1: Allow Load Balancer

```bash
sudo iptables -A INPUT -p tcp -s 172.16.238.14 --dport 8088 -m conntrack --ctstate NEW -j ACCEPT
```

**Command breakdown:**

| Parameter | Value | Meaning |
|-----------|-------|---------|
| `-A INPUT` | Append to INPUT chain | Rule for incoming traffic |
| `-p tcp` | Protocol TCP | Match TCP packets |
| `-s 172.16.238.14` | Source IP | Traffic from Load Balancer |
| `--dport 8088` | Destination port | Traffic to port 8088 |
| `-m conntrack` | Match module | Use connection tracking |
| `--ctstate NEW` | Connection state | New connections only |
| `-j ACCEPT` | Jump target | Allow the traffic |

**What it does:**
- ✅ Allows TCP connections from LBR (172.16.238.14) to port 8088

---

#### Rule 2: Reject All Others

```bash
sudo iptables -A INPUT -p tcp --dport 8088 -j REJECT --reject-with tcp-reset
```

**Command breakdown:**

| Parameter | Value | Meaning |
|-----------|-------|---------|
| `-A INPUT` | Append to INPUT chain | Rule for incoming traffic |
| `-p tcp` | Protocol TCP | Match TCP packets |
| `--dport 8088` | Destination port | Traffic to port 8088 |
| `-j REJECT` | Jump target | Reject the traffic |
| `--reject-with tcp-reset` | Reject method | Send TCP RST packet |

**What it does:**
- Blocks all other IPs trying to access port 8088
- Sends immediate rejection (better than DROP)

**Rule Order Matters:**
```
1. ACCEPT from LBR (checked first)
2. REJECT everyone else (checked second)

If reversed, everyone would be blocked!
```

---

### Step 6: Save Rules Permanently

```bash
# Save current rules
sudo iptables-save | sudo tee /etc/sysconfig/iptables

# Enable iptables service
sudo systemctl enable iptables

# Restart to apply saved rules
sudo systemctl restart iptables
```

**Command breakdown:**

| Command | Purpose |
|---------|---------|
| `iptables-save` | Export current rules |
| `tee /etc/sysconfig/iptables` | Save to config file |
| `systemctl enable` | Start on boot |
| `systemctl restart` | Apply rules now |

**Why persistence matters:**
- Without saving: Rules lost on reboot
- With saving: Rules survive system restart
- Service enabled: Automatically applied at boot

---

### Step 7: Verify Firewall Rules

```bash
sudo iptables -L -n -v
```

**Command breakdown:**
- `-L` - List all rules
- `-n` - Show numeric IPs/ports (don't resolve names)
- `-v` - Verbose (show packet/byte counts)

**Expected output:**
```
Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination
    0     0 ACCEPT     tcp  --  *      *       172.16.238.14        0.0.0.0/0            tcp dpt:8088 ctstate NEW
    0     0 REJECT     tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            tcp dpt:8088 reject-with tcp-reset
```

**What to verify:**
- First rule: ACCEPT from 172.16.238.14 on port 8088
- Second rule: REJECT from 0.0.0.0/0 on port 8088
- Rules in correct order

---

### Step 8: Test Access

#### Test from Jump Host (Should Fail)

```bash
# From jump host
curl http://stapp01:8088
```

**Expected output:**
```
curl: (7) Failed to connect to stapp01 port 8088: Connection refused
```

 **Good!** Jump host is blocked (as intended)

---

#### Test from Load Balancer (Should Succeed)

**SSH to Load Balancer:**
```bash
ssh loki@stlb01
# Password: Mischi3f
```

**Test access to all app servers:**
```bash
curl http://stapp01:8088
curl http://stapp02:8088
curl http://stapp03:8088
```

**Expected output:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Welcome</title>
</head>
...
```

✅ **Good!** Load Balancer can access Apache (as intended)

---

### Step 9: Repeat for All App Servers

Apply Steps 1-8 for each app server:

#### stapp01
```bash
ssh tony@stapp01
# Execute Steps 2-7
```

#### stapp02
```bash
ssh steve@stapp02
# Execute Steps 2-7
```

#### stapp03
```bash
ssh banner@stapp03
# Execute Steps 2-7
```

**Important:** Use identical rules on all servers!

---

## 📊 Complete Configuration Summary

### Rules Applied on Each App Server

```bash
# Allow LBR host
sudo iptables -A INPUT -p tcp -s 172.16.238.14 --dport 8088 -m conntrack --ctstate NEW -j ACCEPT

# Reject everyone else
sudo iptables -A INPUT -p tcp --dport 8088 -j REJECT --reject-with tcp-reset

# Save and persist
sudo iptables-save | sudo tee /etc/sysconfig/iptables
sudo systemctl enable iptables
sudo systemctl restart iptables
```

---

## 🎯 Traffic Flow Diagram

```
Load Balancer (172.16.238.14)
        ↓
        ↓ [ALLOWED by iptables]
        ↓
App Servers (port 8088)
        ↑
        ↑ [REJECTED by iptables]
        ↑
Jump Host / Other IPs
```

---

## 🔍 Verification Checklist

- [ ] Apache installed and running on all app servers
- [ ] Apache listening on port 8088
- [ ] iptables-services package installed
- [ ] Allow rule added for LBR (172.16.238.14)
- [ ] Reject rule added for all others
- [ ] Rules saved to `/etc/sysconfig/iptables`
- [ ] iptables service enabled
- [ ] Rules verified with `iptables -L -n`
- [ ] Access from jump host blocked (tested)
- [ ] Access from LBR allowed (tested)
- [ ] Rules applied on all 3 app servers

---

## 🔗 Related Commands

```bash
# List all rules
sudo iptables -L -n -v
sudo iptables -L INPUT -n -v --line-numbers

# Save rules
sudo iptables-save > /etc/sysconfig/iptables
sudo iptables-save | sudo tee /etc/sysconfig/iptables

# Restore rules
sudo iptables-restore < /etc/sysconfig/iptables

# Delete rule by number
sudo iptables -D INPUT <line-number>

# Delete rule by specification
sudo iptables -D INPUT -p tcp --dport 8088 -j REJECT

# Flush all rules (careful!)
sudo iptables -F

# Service management
sudo systemctl status iptables
sudo systemctl start iptables
sudo systemctl stop iptables
sudo systemctl restart iptables
sudo systemctl enable iptables
sudo systemctl disable iptables

# Test connectivity
curl http://stapp01:8088
nc -vz stapp01 8088
telnet stapp01 8088
```

---

## 🛠️ Troubleshooting

### Issue: Rules not persisting after reboot

**Check:**
```bash
sudo systemctl status iptables
```

**Solution:**
```bash
sudo iptables-save | sudo tee /etc/sysconfig/iptables
sudo systemctl enable iptables
```

---

### Issue: LBR cannot access Apache

**Check rule order:**
```bash
sudo iptables -L INPUT -n --line-numbers
```

**Solution:** ACCEPT rule must come before REJECT
```bash
# Delete wrong rules
sudo iptables -F INPUT

# Add in correct order
sudo iptables -A INPUT -p tcp -s 172.16.238.14 --dport 8088 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 8088 -j REJECT --reject-with tcp-reset
```

---

### Issue: Everyone can still access

**Check if rules are active:**
```bash
sudo iptables -L -n
```

**Check if service is running:**
```bash
sudo systemctl status iptables
```

**Restart service:**
```bash
sudo systemctl restart iptables
```

---

### Issue: Wrong IP in rules

**Check current rules:**
```bash
sudo iptables -L -n -v
```

**Delete wrong rule:**
```bash
sudo iptables -D INPUT -p tcp -s <wrong-ip> --dport 8088 -j ACCEPT
```

**Add correct rule:**
```bash
sudo iptables -A INPUT -p tcp -s 172.16.238.14 --dport 8088 -m conntrack --ctstate NEW -j ACCEPT
```

**Save:**
```bash
sudo iptables-save | sudo tee /etc/sysconfig/iptables
```

---

## 💡 Best Practices

### 1. Always Test Before Locking Down

```bash
# Add ACCEPT rule first
sudo iptables -A INPUT -p tcp -s 172.16.238.14 --dport 8088 -j ACCEPT

# Test access works
curl http://localhost:8088

# Then add REJECT rule
sudo iptables -A INPUT -p tcp --dport 8088 -j REJECT
```

### 2. Use Specific Rules

```bash
# Good: Specific source
-s 172.16.238.14

# Bad: Too broad
-s 0.0.0.0/0
```

### 3. Log Blocked Connections

```bash
# Add logging before REJECT
sudo iptables -A INPUT -p tcp --dport 8088 -j LOG --log-prefix "BLOCKED-8088: "
sudo iptables -A INPUT -p tcp --dport 8088 -j REJECT --reject-with tcp-reset
```

### 4. Document Your Rules

```bash
# Add comments in config
cat >> /etc/sysconfig/iptables << 'EOF'
# Allow LBR access to Apache port 8088
-A INPUT -p tcp -s 172.16.238.14 --dport 8088 -m conntrack --ctstate NEW -j ACCEPT
# Block all other access to Apache
-A INPUT -p tcp --dport 8088 -j REJECT --reject-with tcp-reset
EOF
```

### 5. Regular Backups

```bash
# Backup current rules
sudo iptables-save > /root/iptables-backup-$(date +%Y%m%d).rules
```

---

## 📚 iptables Concepts

### Chains

| Chain | Purpose |
|-------|---------|
| **INPUT** | Traffic destined for the server |
| **OUTPUT** | Traffic originating from the server |
| **FORWARD** | Traffic routed through the server |

### Targets

| Target | Action |
|--------|--------|
| **ACCEPT** | Allow the packet |
| **DROP** | Silently discard the packet |
| **REJECT** | Discard and send error back |
| **LOG** | Log the packet |

### Rule Matching

Rules are evaluated **top to bottom**:
```
Rule 1: ACCEPT from LBR     ← Checked first
Rule 2: REJECT all others    ← Checked if Rule 1 doesn't match
Default policy              ← Applied if no rules match
```

### Connection States

| State | Meaning |
|-------|---------|
| **NEW** | First packet of new connection |
| **ESTABLISHED** | Part of existing connection |
| **RELATED** | Related to existing connection |
| **INVALID** | Doesn't fit any category |

---

## 🔄 Alternative: Use firewalld

If your system uses firewalld instead:

```bash
# Check if firewalld is active
sudo systemctl status firewalld

# Add rich rule for LBR
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="172.16.238.14" port port="8088" protocol="tcp" accept'

# Block all others
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" port port="8088" protocol="tcp" reject'

# Reload
sudo firewall-cmd --reload

# Verify
sudo firewall-cmd --list-all
```

---

**Day 13 Complete!** 🔒✨