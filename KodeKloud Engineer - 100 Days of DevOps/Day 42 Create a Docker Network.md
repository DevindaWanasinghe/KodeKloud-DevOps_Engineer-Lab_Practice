
# Day 42: Create a Docker Network

## Task Overview
Create a Docker network with macvlan driver for advanced networking configuration.

**Requirements:**
- Network name: `beta`
- Driver: `macvlan`
- Subnet: `192.168.30.0/24`
- IP range: `192.168.30.0/24`
- Server: App Server 1

---

## 🌐 What is a Docker Network?

**Docker Network = Virtual network that allows containers to communicate**

**Purpose:**
- Enable container-to-container communication
- Isolate applications
- Control network access
- Manage IP addresses
- Connect containers across hosts

**Real-world analogy:**
```
Without network: Isolated rooms, no communication
With network:    Intercom system, rooms can talk
```

---

## Docker Network Drivers

| Driver | Description | Use Case |
|--------|-------------|----------|
| **bridge** | Default, single host | Local development |
| **host** | Uses host network | High performance |
| **macvlan** | Containers get MAC address | Legacy apps, physical network |
| **overlay** | Multi-host networking | Docker Swarm, clusters |
| **none** | No networking | Complete isolation |

---

## Why Macvlan?

**Macvlan = Containers appear as physical devices on network**

**Characteristics:**
- Each container gets own MAC address
- Directly accessible on physical network
- No NAT/port mapping needed
- Behaves like physical NIC

**Use cases:**
- Legacy applications expecting direct network access
- Monitoring tools needing promiscuous mode
- Applications requiring specific MAC addresses
- DHCP servers in containers

**Diagram:**
```
Physical Network
    ↓
Physical Interface (eth0)
    ↓
┌───────┬───────┬───────┐
│       │       │       │
Container1 Container2 Container3
(MAC1)    (MAC2)    (MAC3)
```

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| App Server 1 | stapp01.stratos.xfusioncorp.com | 172.16.238.10 | tony | Ir0nM@n |

**Network Details:**
- Name: `beta`
- Driver: `macvlan`
- Subnet: `192.168.30.0/24`
- IP Range: `192.168.30.0/24`
- Parent: `eth0` (typically)

---

## 📝 Implementation Steps

### Step 1: SSH to App Server 1

```bash
ssh tony@stapp01.stratos.xfusioncorp.com
# Password: Ir0nM@n
```

**Or using IP:**
```bash
ssh tony@172.16.238.10
# Password: Ir0nM@n
```

**Expected prompt:**
```
[tony@stapp01 ~]$
```

---

### Step 2: Switch to Root (If Needed)

```bash
sudo su -
# Password: Ir0nM@n
```

**Expected prompt:**
```
[root@stapp01 ~]#
```

**Alternative:** Use `sudo` with each command

---

### Step 3: Verify Docker Running

```bash
sudo systemctl status docker
```

**Expected output:**
```
● docker.service - Docker Application Container Engine
   Active: active (running)
```

**If not running:**
```bash
sudo systemctl start docker
sudo systemctl enable docker
```

---

### Step 4: List Existing Networks

```bash
sudo docker network ls
```

**Expected output:**
```
NETWORK ID     NAME      DRIVER    SCOPE
abc123def456   bridge    bridge    local
def456ghi789   host      host      local
ghi789jkl012   none      null      local
```

**Default networks:**
- `bridge` - Default network
- `host` - Host network
- `none` - No networking

---

### Step 5: Identify Network Interfaces

```bash
ip addr show
```

**Example output:**
```
1: lo: <LOOPBACK,UP,LOWER_UP>
    inet 127.0.0.1/8 scope host lo

2: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP>
    inet 172.12.0.1/24 scope global docker0

20: eth0@if21: <BROADCAST,MULTICAST,UP,LOWER_UP>
    inet 172.16.238.10/24 scope global eth0

26: eth1@if27: <BROADCAST,MULTICAST,UP,LOWER_UP>
    inet 172.16.239.5/24 scope global eth1

38: eth2@if39: <BROADCAST,MULTICAST,UP,LOWER_UP>
    inet 172.17.0.8/16 scope global eth2
```

---

### Understanding Network Interfaces

| Interface | Purpose | Example |
|-----------|---------|---------|
| `lo` | Loopback (localhost) | 127.0.0.1 |
| `docker0` | Docker bridge | 172.12.0.1 |
| `eth0` | Primary network | 172.16.238.10 ⭐ |
| `eth1` | Secondary network | 172.16.239.5 |
| `eth2` | Additional network | 172.17.0.8 |

**Choose eth0 (most common)**

---

### Interface Status Breakdown

```
20: eth0@if21: <BROADCAST,MULTICAST,UP,LOWER_UP>
│   │     │    │
│   │     │    └─ Flags (UP = active)
│   │     └─ Linked to interface 21
│   └─ Interface name
└─ Interface index

    inet 172.16.238.10/24 scope global eth0
    │    │                │      │       │
    │    │                │      │       └─ Interface name
    │    │                │      └─ Scope (global/local)
    │    │                └─ Subnet mask (/24 = 255.255.255.0)
    │    └─ IP address
    └─ IPv4 address
```

---

### Step 6: Create Docker Network

```bash
sudo docker network create \
  --driver macvlan \
  --subnet=192.168.30.0/24 \
  --ip-range=192.168.30.0/24 \
  -o parent=eth0 \
  beta
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `docker network create` | Create new network |
| `--driver macvlan` | Use macvlan driver |
| `--subnet=192.168.30.0/24` | Network range (256 addresses) |
| `--ip-range=192.168.30.0/24` | IPs Docker can assign |
| `-o parent=eth0` | Physical interface to use |
| `beta` | Network name |

**Expected output:**
```
abc123def456789012345678901234567890123456789012345678901234
```

**This is the network ID**

---

### Understanding Network Parameters

#### --subnet

```
--subnet=192.168.30.0/24
         │           │
         │           └─ CIDR notation
         └─ Network address

Breakdown:
192.168.30.0/24 = 192.168.30.0 to 192.168.30.255
                  (256 total addresses)
```

---

#### --ip-range

```
--ip-range=192.168.30.0/24
           │
           └─ Range Docker can use

Same as subnet here = Docker can use all IPs
Subset example: 192.168.30.128/25 (only .128 to .255)
```

---

#### -o parent

```
-o parent=eth0
│  │      │
│  │      └─ Interface name
│  └─ Option name
└─ Option flag

Tells Docker: Use eth0 as physical interface
```

---

### Alternative: One-Line Command

```bash
sudo docker network create --driver macvlan --subnet=192.168.30.0/24 --ip-range=192.168.30.0/24 -o parent=eth0 beta
```

---

### Step 7: Verify Network Created

```bash
sudo docker network ls
```

**Expected output:**
```
NETWORK ID     NAME      DRIVER     SCOPE
abc123def456   bridge    bridge     local
def456ghi789   host      host       local
ghi789jkl012   none      null       local
jkl012mno345   beta      macvlan    local
```

**Verify:**
- Network name: `beta`
- Driver: `macvlan`
- Scope: `local`

---

### Step 8: Inspect Network Details

```bash
sudo docker network inspect beta
```

**Expected output:**
```json
[
    {
        "Name": "beta",
        "Id": "abc123def456...",
        "Created": "2023-12-26T12:00:00.123456789Z",
        "Scope": "local",
        "Driver": "macvlan",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": {},
            "Config": [
                {
                    "Subnet": "192.168.30.0/24",
                    "IPRange": "192.168.30.0/24"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Containers": {},
        "Options": {
            "parent": "eth0"
        },
        "Labels": {}
    }
]
```

---

### Verify Configuration Checklist

**Check these fields:**

| Field | Expected Value | ✓ |
|-------|----------------|---|
| Name | beta | ☐ |
| Driver | macvlan | ☐ |
| Subnet | 192.168.30.0/24 | ☐ |
| IPRange | 192.168.30.0/24 | ☐ |
| Options → parent | eth0 | ☐ |

---

### Step 9: Test Network (Optional)

```bash
# Create test container using beta network
sudo docker run -d --network=beta --name test-container alpine sleep 3600

# Check container IP
sudo docker inspect test-container | grep IPAddress

# Expected: IP in 192.168.30.0/24 range
```

**Cleanup:**
```bash
sudo docker stop test-container
sudo docker rm test-container
```

---

## 📊 Complete Workflow

```
1. SSH to App Server 1
   ↓
2. Switch to root (optional)
   ↓
3. Verify Docker running
   ↓
4. List existing networks
   ↓
5. Identify network interfaces (ip addr show)
   ↓
6. Note parent interface (eth0)
   ↓
7. Create macvlan network (beta)
   ↓
8. Verify network in list
   ↓
9. Inspect network details
   ↓
10. Validate configuration
   ↓
Docker network created successfully
```

---

## Verification Checklist

- [ ] SSH access to App Server 1
- [ ] Docker service running
- [ ] Listed existing networks
- [ ] Identified parent interface (eth0)
- [ ] Network created successfully
- [ ] Network ID returned
- [ ] beta appears in docker network ls
- [ ] Driver shows macvlan
- [ ] Inspect shows correct subnet
- [ ] Inspect shows correct IP range
- [ ] Parent interface is eth0
- [ ] Optional: Test container works

---

## 🔗 Related Commands

```bash
# Network creation
docker network create name                           # Basic bridge network
docker network create --driver bridge name           # Explicit bridge
docker network create --driver host name             # Host network
docker network create --driver macvlan name          # Macvlan network
docker network create --subnet 192.168.1.0/24 name   # With subnet

# Network management
docker network ls                                    # List networks
docker network inspect network                       # Network details
docker network rm network                            # Remove network
docker network prune                                 # Remove unused networks

# Container network
docker run --network=network container               # Use specific network
docker network connect network container             # Connect running container
docker network disconnect network container          # Disconnect container

# Inspection
ip addr show                                         # Show interfaces
ifconfig                                             # Alternative (older)
docker network ls --filter driver=macvlan           # Filter by driver
```

---

## 🛠️ Troubleshooting

### Issue: Parent interface not found

**Error:**
```
Error response from daemon: invalid parent interface specified
```

**Solution:**
```bash
# List available interfaces
ip addr show

# Use correct interface name
# Common names: eth0, eth1, ens33, ens160
sudo docker network create ... -o parent=eth1 beta
```

---

### Issue: Subnet conflict

**Error:**
```
Error response from daemon: Pool overlaps with other one on this address space
```

**Solution:**
```bash
# List existing networks
docker network ls

# Inspect existing networks
docker network inspect bridge
docker network inspect network_name

# Use different subnet
sudo docker network create --subnet=192.168.31.0/24 ... beta
```

---

### Issue: Network name already exists

**Error:**
```
Error response from daemon: network with name beta already exists
```

**Solution:**
```bash
# Remove existing network
sudo docker network rm beta

# Or use different name
sudo docker network create ... beta2
```

---

### Issue: Permission denied

**Error:**
```
Got permission denied while trying to connect to Docker daemon
```

**Solution:**
```bash
# Use sudo
sudo docker network create ...

# Or add user to docker group
sudo usermod -aG docker tony
# Logout and login
```

---

### Issue: Cannot connect containers

**Problem:**
Containers on macvlan can't reach each other

**Cause:**
Host kernel security

**Solution:**
```bash
# Create macvlan on host too
sudo ip link add macvlan-shim link eth0 type macvlan mode bridge
sudo ip addr add 192.168.30.254/32 dev macvlan-shim
sudo ip link set macvlan-shim up
```

---

## 💡 Best Practices

### 1. Choose Correct Parent Interface

```bash
# ✅ Good - verify interface first
ip addr show
# Then use: -o parent=eth0

# ❌ Bad - guess interface
-o parent=eth0  # May not exist
```

---

### 2. Use Specific Subnets

```bash
# ✅ Good - non-conflicting subnet
--subnet=192.168.30.0/24

# ⚠️ Avoid - common subnets
--subnet=192.168.1.0/24  # Often used
--subnet=10.0.0.0/8      # Too broad
```

---

### 3. Document Network Configuration

```bash
# Create documentation
cat > /opt/docker-networks.txt <<EOF
Network: beta
Driver: macvlan
Subnet: 192.168.30.0/24
Parent: eth0
Purpose: Application isolation
Created: $(date)
EOF
```

---

### 4. Test Before Production

```bash
# Test with simple container
docker run --rm --network=beta alpine ping -c 3 192.168.30.1

# Verify connectivity
docker run --rm --network=beta alpine ip addr show
```

---

### 5. Clean Up Unused Networks

```bash
# List networks
docker network ls

# Remove unused
docker network prune

# Or specific network
docker network rm old-network
```

---

## 📚 Network Driver Comparison

### Bridge (Default)

```bash
docker network create my-bridge
```

**Characteristics:**
- ✅ Easy to use
- ✅ Port mapping required
- ✅ Single host
- ⚠️ NAT overhead

**Use:** Local development

---

### Host

```bash
docker network create --driver host my-host
```

**Characteristics:**
- ✅ No NAT overhead
- ✅ Maximum performance
- ⚠️ No isolation
- ⚠️ Port conflicts

**Use:** High-performance apps

---

### Macvlan

```bash
docker network create --driver macvlan \
  --subnet=192.168.1.0/24 \
  -o parent=eth0 my-macvlan
```

**Characteristics:**
- ✅ Own MAC address
- ✅ Direct network access
- ✅ No port mapping
- ⚠️ Complex setup

**Use:** Legacy apps, physical network integration

---

### Overlay

```bash
docker network create --driver overlay my-overlay
```

**Characteristics:**
- ✅ Multi-host networking
- ✅ Swarm integration
- ✅ Encrypted option
- ⚠️ Requires Swarm

**Use:** Clustered applications

---

## 🎯 Subnet and IP Range Explained

### CIDR Notation

```
192.168.30.0/24
│          │
│          └─ Subnet mask (24 bits)
└─ Network address

/24 = 255.255.255.0 = 256 addresses
/25 = 255.255.255.128 = 128 addresses
/26 = 255.255.255.192 = 64 addresses
```

---

### Common Subnets

| CIDR | Subnet Mask | Addresses | Range |
|------|-------------|-----------|-------|
| /24 | 255.255.255.0 | 256 | x.x.x.0-255 |
| /25 | 255.255.255.128 | 128 | x.x.x.0-127 or 128-255 |
| /26 | 255.255.255.192 | 64 | x.x.x.0-63 |
| /27 | 255.255.255.224 | 32 | x.x.x.0-31 |

---

### IP Range vs Subnet

```
--subnet=192.168.30.0/24
Total network range: .0 to .255

--ip-range=192.168.30.0/24
Docker can use: All of subnet

--ip-range=192.168.30.128/25
Docker can use: Only .128 to .255
(Reserve .0 to .127 for other uses)
```

---

## 🎯 Real-World Scenarios

### Scenario 1: Multi-Network Setup

```bash
# Frontend network
docker network create \
  --driver macvlan \
  --subnet=192.168.10.0/24 \
  -o parent=eth0 frontend

# Backend network
docker network create \
  --driver macvlan \
  --subnet=192.168.20.0/24 \
  -o parent=eth0 backend

# Database network
docker network create \
  --driver macvlan \
  --subnet=192.168.30.0/24 \
  -o parent=eth0 database
```

---

### Scenario 2: VLAN Integration

```bash
# VLAN 100
docker network create \
  --driver macvlan \
  --subnet=192.168.100.0/24 \
  -o parent=eth0.100 \
  vlan100

# VLAN 200
docker network create \
  --driver macvlan \
  --subnet=192.168.200.0/24 \
  -o parent=eth0.200 \
  vlan200
```

---

### Scenario 3: Limited IP Range

```bash
# Reserve .1-.99 for infrastructure
# Docker uses .100-.199
docker network create \
  --driver macvlan \
  --subnet=192.168.1.0/24 \
  --ip-range=192.168.1.100/25 \
  -o parent=eth0 limited
```

---

## 🎯 Key Takeaways

1. **Docker networks** enable container communication
2. **Macvlan driver** gives containers physical presence
3. **Parent interface** must exist and be accessible
4. **Subnet defines** total network range
5. **IP range** limits Docker's usable IPs
6. **ip addr show** identifies available interfaces
7. **docker network inspect** verifies configuration
8. **Macvlan** best for legacy apps and direct network access
9. **Test networks** before production use
10. **Document** network configurations

---

**Day 42 Complete!** 🌐✨

**Remember:** Docker networks are essential for container communication - choose the right driver for your use case!