# Day 98: Launch EC2 in Private VPC Subnet Using Terraform ☁️

## Task Overview
Use Terraform to create a private VPC, subnet, and EC2 instance with restricted access.

**Requirements:**
- VPC: datacenter-priv-vpc (CIDR: 10.0.0.0/16)
- Subnet: datacenter-priv-subnet (CIDR: 10.0.1.0/24, no auto-assign IP)
- EC2: datacenter-priv-ec2 (type: t2.micro)
- Security group: Allow access only from within VPC
- Files: main.tf, variables.tf, outputs.tf
- Validation: `terraform plan` shows "No changes"

---

##  What Are We Doing and Why?

### What is a Private VPC? 

**VPC = Virtual Private Cloud = Your private network in AWS**

```
Think of it like a gated community 

Without VPC:
All houses on public street ❌
Anyone can walk up ❌
No privacy ❌

With VPC:
Gated community ✅
Private roads ✅
Security at entrance ✅
Controlled access ✅

VPC = Your private neighborhood in AWS!
```

---

### What is a Private Subnet? 

**Private Subnet = No direct internet access**

```
Think of it like a basement server room 

Public Subnet:
Has door to street 
Internet can reach it ❌
Less secure ❌

Private Subnet:
No door to street 
Only internal access ✅
Very secure ✅
Perfect for databases! ✅

Private subnet = Locked server room!
```

---

### Why Use Terraform? 

```
Manual approach (AWS Console):
1. Click create VPC
2. Enter details
3. Click create subnet
4. Enter details
5. Click create EC2
6. Configure security...
= 50+ clicks! 
= Error-prone ❌
= Can't replicate easily ❌

Terraform approach:
1. Write code once 📝
2. Run terraform apply ⚡
= Instant infrastructure! ✅
= Reproducible ✅
= Version controlled ✅

Terraform = Infrastructure as Code!
```

---

### Real-World Analogy 

```
Building a House 

Without Terraform:
Tell each worker individually:
"Plumber, put sink here"
"Electrician, wire there"
"Painter, use this color"
= Coordination nightmare ❌

With Terraform:
Give everyone blueprint:
All workers read same plan
Build simultaneously
Perfect coordination ✅

Terraform = Blueprint for cloud!
```

---

## Architecture

```
AWS Cloud
└── VPC: datacenter-priv-vpc (10.0.0.0/16)
    ├── Private Subnet: datacenter-priv-subnet (10.0.1.0/24)
    │   ├── No internet gateway ❌
    │   ├── No public IPs ❌
    │   └── EC2: datacenter-priv-ec2
    │       ├── Type: t2.micro
    │       ├── Private IP only
    │       └── Security Group:
    │           └── Allow: 10.0.0.0/16 (VPC only) ✅
    └── Security Group Rules:
        └── Ingress: Only from VPC CIDR
```

---

## Environment Information

| Component | Details |
|-----------|---------|
| Working Directory | `/home/bob/terraform` |
| Provider | AWS (LocalStack) |
| Region | us-east-1 |
| Files Required | main.tf, variables.tf, outputs.tf |
| provider.tf | Already exists |

---

## 📝 Implementation Steps

### Step 1: Open VS Code Terminal 

**In VS Code:**
1. Look at EXPLORER section (left sidebar)
2. Right-click in empty area
3. Select: "Open in Integrated Terminal"

**Or use command:**
```bash
cd /home/bob/terraform
```

---

### Step 2: Verify Existing Files 

```bash
ls -la
```

**Should see:**
```
provider.tf  (already exists)
```

---

### Step 3: Create variables.tf File 

```bash
vi variables.tf
```

**Or:**
```bash
nano variables.tf
```

**Type exactly:**

```hcl
variable "KKE_VPC_CIDR" {
  description = "CIDR block for the VPC"
  default     = "10.0.0.0/16"
}

variable "KKE_SUBNET_CIDR" {
  description = "CIDR block for the subnet"
  default     = "10.0.1.0/24"
}
```

**Save and exit**

---

## 🔍 Understanding variables.tf

### Complete Variables File

```hcl
variable "KKE_VPC_CIDR" {
  description = "CIDR block for the VPC"
  default     = "10.0.0.0/16"
}

variable "KKE_SUBNET_CIDR" {
  description = "CIDR block for the subnet"
  default     = "10.0.1.0/24"
}
```

---

### Variable Declaration

```hcl
variable "KKE_VPC_CIDR" {
```

**What it is:**
```
variable = Terraform variable declaration
"KKE_VPC_CIDR" = Variable name (task requirement)
{} = Variable configuration block
```

---

### description Parameter

```hcl
  description = "CIDR block for the VPC"
```

**Documentation** - explains what variable is for

---

### default Parameter

```hcl
  default     = "10.0.0.0/16"
```

**Default value** - used if not overridden

---

### Understanding CIDR Blocks

```
10.0.0.0/16:
├── 10.0 = Fixed
├── 0.0 = Variable (65,536 addresses)
└── /16 = Subnet mask

Range: 10.0.0.0 to 10.0.255.255
Total IPs: 65,536 ✅

10.0.1.0/24:
├── 10.0.1 = Fixed
├── 0 = Variable (256 addresses)
└── /24 = Subnet mask

Range: 10.0.1.0 to 10.0.1.255
Total IPs: 256 ✅

Subnet fits inside VPC! ✅
```

---

### Step 4: Create main.tf File 

```bash
vi main.tf
```

**Type exactly:**

```hcl
# Create VPC
resource "aws_vpc" "datacenter-priv-vpc" {
  cidr_block = var.KKE_VPC_CIDR
  
  tags = {
    Name = "datacenter-priv-vpc"
  }
}

# Create Subnet
resource "aws_subnet" "datacenter-priv-subnet" {
  vpc_id                  = aws_vpc.datacenter-priv-vpc.id
  cidr_block              = var.KKE_SUBNET_CIDR
  map_public_ip_on_launch = false
  
  tags = {
    Name = "datacenter-priv-subnet"
  }
}

# Create Security Group
resource "aws_security_group" "priv_sg" {
  name        = "allow_internal_only"
  description = "Allow traffic only from within VPC"
  vpc_id      = aws_vpc.datacenter-priv-vpc.id
  
  ingress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = [var.KKE_VPC_CIDR]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Create EC2 Instance
resource "aws_instance" "datacenter-priv-ec2" {
  ami                    = "ami-0c55b159cbfafe1f0"
  instance_type          = "t2.micro"
  subnet_id              = aws_subnet.datacenter-priv-subnet.id
  vpc_security_group_ids = [aws_security_group.priv_sg.id]
  
  tags = {
    Name = "datacenter-priv-ec2"
  }
}
```

**Save and exit**

---

##  Understanding main.tf

### Resource 1: VPC

```hcl
resource "aws_vpc" "datacenter-priv-vpc" {
  cidr_block = var.KKE_VPC_CIDR
  
  tags = {
    Name = "datacenter-priv-vpc"
  }
}
```

---

#### Resource Declaration

```hcl
resource "aws_vpc" "datacenter-priv-vpc" {
```

**What it means:**
```
resource = Terraform resource block
"aws_vpc" = Resource type (AWS VPC)
"datacenter-priv-vpc" = Resource name (local identifier)
```

---

#### cidr_block

```hcl
  cidr_block = var.KKE_VPC_CIDR
```

**What it does:**
```
cidr_block = IP address range for VPC
var.KKE_VPC_CIDR = Reference to variable
Expands to: "10.0.0.0/16"

Creates VPC with 65,536 IP addresses ✅
```

---

#### tags

```hcl
  tags = {
    Name = "datacenter-priv-vpc"
  }
```

**Labels the resource:**
```
tags = AWS resource labels
Name = Special tag (shows in AWS console)
"datacenter-priv-vpc" = Display name

Task requirement! ✅
```

---

### Resource 2: Subnet

```hcl
resource "aws_subnet" "datacenter-priv-subnet" {
  vpc_id                  = aws_vpc.datacenter-priv-vpc.id
  cidr_block              = var.KKE_SUBNET_CIDR
  map_public_ip_on_launch = false
  
  tags = {
    Name = "datacenter-priv-subnet"
  }
}
```

---

#### vpc_id

```hcl
  vpc_id = aws_vpc.datacenter-priv-vpc.id
```

**Links to VPC:**
```
vpc_id = Which VPC this subnet belongs to
aws_vpc.datacenter-priv-vpc.id = Reference to VPC resource
Terraform creates VPC first, then uses its ID ✅

Resource dependency! Terraform handles order!
```

---

#### map_public_ip_on_launch

```hcl
  map_public_ip_on_launch = false
```

**CRITICAL FOR PRIVATE SUBNET!**

**What it does:**
```
map_public_ip_on_launch = Auto-assign public IP?

false = NO public IPs ✅
  - Instances stay private
  - No internet access
  - Perfect for databases
  - Task requirement! ✅

true = Public IPs ❌
  - Instances get internet access
  - Less secure
  - Not what we want!
```

---

### Resource 3: Security Group

```hcl
resource "aws_security_group" "priv_sg" {
  name        = "allow_internal_only"
  description = "Allow traffic only from within VPC"
  vpc_id      = aws_vpc.datacenter-priv-vpc.id
  
  ingress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = [var.KKE_VPC_CIDR]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

---

#### ingress Block

```hcl
  ingress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = [var.KKE_VPC_CIDR]
  }
```

**Incoming traffic rules:**
```
ingress = Incoming connections

from_port: 0 = All ports (start)
to_port: 0 = All ports (end)
protocol: "-1" = All protocols (TCP, UDP, ICMP, etc.)
cidr_blocks: [var.KKE_VPC_CIDR] = Only from VPC (10.0.0.0/16)

Allows:
- Any traffic FROM within VPC ✅

Blocks:
- Any traffic FROM internet ❌

Task requirement! ✅
```

---

#### egress Block

```hcl
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
```

**Outgoing traffic rules:**
```
egress = Outgoing connections

cidr_blocks: ["0.0.0.0/0"] = To anywhere

Allows:
- EC2 can initiate connections outward ✅
- Can download updates ✅
- Can connect to services ✅
```

---

### Resource 4: EC2 Instance

```hcl
resource "aws_instance" "datacenter-priv-ec2" {
  ami                    = "ami-0c55b159cbfafe1f0"
  instance_type          = "t2.micro"
  subnet_id              = aws_subnet.datacenter-priv-subnet.id
  vpc_security_group_ids = [aws_security_group.priv_sg.id]
  
  tags = {
    Name = "datacenter-priv-ec2"
  }
}
```

---

#### ami

```hcl
  ami = "ami-0c55b159cbfafe1f0"
```

**Machine image** (operating system template)

---

#### instance_type

```hcl
  instance_type = "t2.micro"
```

**Task requirement:** Must be t2.micro ✅

---

#### subnet_id

```hcl
  subnet_id = aws_subnet.datacenter-priv-subnet.id
```

**Places EC2 in our private subnet** ✅

---

#### vpc_security_group_ids

```hcl
  vpc_security_group_ids = [aws_security_group.priv_sg.id]
```

**Attaches our security group** (VPC-only access) ✅

---

### Step 5: Create outputs.tf File 

```bash
vi outputs.tf
```

**Type exactly:**

```hcl
output "KKE_vpc_name" {
  value = aws_vpc.datacenter-priv-vpc.tags["Name"]
}

output "KKE_subnet_name" {
  value = aws_subnet.datacenter-priv-subnet.tags["Name"]
}

output "KKE_ec2_private" {
  value = aws_instance.datacenter-priv-ec2.tags["Name"]
}
```

**Save and exit**

---

## 🔍 Understanding outputs.tf

### Output Declaration

```hcl
output "KKE_vpc_name" {
  value = aws_vpc.datacenter-priv-vpc.tags["Name"]
}
```

**What it does:**
```
output = Display after terraform apply
"KKE_vpc_name" = Output name (task requirement)
value = What to display
aws_vpc.datacenter-priv-vpc.tags["Name"] = Reference to VPC name tag

Shows: "datacenter-priv-vpc" ✅
```

---

### Step 6: Initialize Terraform 🎬

```bash
terraform init
```

**What it does:**
```
Downloads AWS provider plugin
Sets up working directory
Prepares for infrastructure creation

Expected output:
"Terraform has been successfully initialized!" ✅
```

---

### Step 7: Plan Infrastructure 📋

```bash
terraform plan
```

**What it does:**
```
Shows what will be created
Dry run (doesn't create anything)
Lets you review before applying

Expected output:
Plan: 4 to add, 0 to change, 0 to destroy
- 1 VPC
- 1 Subnet
- 1 Security Group
- 1 EC2 Instance
```

---

### Step 8: Apply Configuration 🚀

```bash
terraform apply -auto-approve
```

**What it does:**
```
Creates actual infrastructure
-auto-approve = Skip confirmation prompt
Builds VPC, subnet, security group, EC2

Expected output:
Apply complete! Resources: 4 added, 0 changed, 0 destroyed
Outputs displayed ✅
```

---

### Step 9: Verify "No Changes" ✅

```bash
terraform plan
```

**Expected output:**
```
No changes. Your infrastructure matches the configuration.
```

**This confirms:**
- ✅ All resources created
- ✅ Configuration matches reality
- ✅ Task validation will pass!

---

## ✅ Verification

### Test 1: Check Files Exist 📄

```bash
ls -l
```

**Should show:**
```
main.tf
variables.tf
outputs.tf
provider.tf
```

---

### Test 2: View Outputs 📊

```bash
terraform output
```

**Expected:**
```
KKE_ec2_private = "datacenter-priv-ec2"
KKE_subnet_name = "datacenter-priv-subnet"
KKE_vpc_name = "datacenter-priv-vpc"
```

---

### Test 3: Verify Resources Created 🔍

```bash
terraform show
```

**Should display:**
- VPC with CIDR 10.0.0.0/16
- Subnet with CIDR 10.0.1.0/24
- Security group with VPC-only ingress
- EC2 instance type t2.micro

---

## 📊 Complete Workflow

```
1. Open VS Code terminal
   ↓
2. Navigate to /home/bob/terraform
   ↓
3. Create variables.tf
   ↓
4. Define KKE_VPC_CIDR (10.0.0.0/16)
   ↓
5. Define KKE_SUBNET_CIDR (10.0.1.0/24)
   ↓
6. Create main.tf
   ↓
7. Define VPC resource
   ↓
8. Define subnet resource (map_public_ip_on_launch = false)
   ↓
9. Define security group (VPC CIDR only)
   ↓
10. Define EC2 instance (t2.micro)
   ↓
11. Create outputs.tf
   ↓
12. Define 3 outputs
   ↓
13. terraform init
   ↓
14. terraform plan (review)
   ↓
15. terraform apply -auto-approve
   ↓
16. terraform plan (verify "No changes")
   ↓
✅ Private VPC infrastructure complete!
```

---

## 🔗 Related Commands

```bash
# Terraform operations
terraform init                  # Initialize working directory
terraform plan                  # Preview changes
terraform apply                 # Create infrastructure
terraform apply -auto-approve   # Create without confirmation
terraform destroy               # Delete infrastructure
terraform show                  # Show current state
terraform output                # Display outputs
terraform validate              # Check syntax

# File operations
cat main.tf                     # View file
cat variables.tf                # View file
cat outputs.tf                  # View file
ls -l                          # List files
```

---

## 🛠️ Troubleshooting

### Issue: Syntax error in HCL

**Error:** `Invalid block definition`

**Cause:** Missing braces or wrong syntax

**Check:**
```hcl
# ✅ Correct
resource "aws_vpc" "name" {
  cidr_block = "10.0.0.0/16"
}

# ❌ Wrong - missing brace
resource "aws_vpc" "name" {
  cidr_block = "10.0.0.0/16"
```

---

### Issue: CIDR blocks don't match

**Error:** Subnet CIDR not within VPC CIDR

**Fix:**
```
VPC: 10.0.0.0/16
Subnet: 10.0.1.0/24 ✅ (inside VPC)

VPC: 10.0.0.0/16
Subnet: 192.168.1.0/24 ❌ (outside VPC)
```

---

### Issue: terraform plan shows changes

**After apply, plan still shows changes**

**Cause:** Missing required attributes

**Fix:** Ensure all required fields present in resources

---

## 💡 Best Practices

### 1. Use Variables for Reusability

```hcl
# ✅ Good - variable
cidr_block = var.KKE_VPC_CIDR

# ❌ Bad - hardcoded
cidr_block = "10.0.0.0/16"
```

---

### 2. Always Set map_public_ip_on_launch

```hcl
# ✅ Explicit - clear intent
map_public_ip_on_launch = false

# ⚠️ Implicit - unclear
# Missing parameter
```

---

### 3. Restrict Security Groups

```hcl
# ✅ Good - VPC only
cidr_blocks = [var.KKE_VPC_CIDR]

# ❌ Bad - entire internet
cidr_blocks = ["0.0.0.0/0"]
```

---

## 🎯 Key Takeaways

1. **VPC** = Private network in AWS ☁️
2. **Private subnet** = No public IPs 🔒
3. **Terraform** = Infrastructure as code 📝
4. **variables.tf** = Configuration values 🎛️
5. **main.tf** = Resource definitions 🏗️
6. **outputs.tf** = Display results 📊
7. **CIDR blocks** = IP address ranges 🔢
8. **Security groups** = Firewall rules 🛡️
9. **map_public_ip_on_launch** = false for private ✅
10. **"No changes"** = Success! 🎯

---

**Day 98 Complete!** 🎉✨

**Remember:** Private subnets with `map_public_ip_on_launch = false` and security groups restricted to VPC CIDR create secure, isolated environments perfect for databases and internal services. Terraform makes this reproducible and version-controlled!