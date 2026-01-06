# Day 95: Create Security Group Using Terraform

##  Task Overview

**Objective:** Create a Security Group in AWS using Terraform to control network access to application servers.

**What You'll Learn:**
- Creating AWS Security Groups with Terraform
- Configuring inbound traffic rules (ingress)
- Understanding security group concepts
- Working with existing provider configurations

---

## Task Requirements

| Requirement | Details |
|------------|---------|
| **Security Group Name** | `datacenter-sg` |
| **Description** | Security group for Nautilus App Servers |
| **Region** | `us-east-1` |
| **VPC** | Default VPC |
| **Inbound Rule 1** | HTTP (Port 80) from `0.0.0.0/0` |
| **Inbound Rule 2** | SSH (Port 22) from `0.0.0.0/0` |
| **Working Directory** | `/home/bob/terraform` |
| **File to Create** | `main.tf` only |

---

## Concepts Explained

### What is a Security Group?
A **Security Group** acts as a virtual firewall for your AWS resources. It controls incoming (inbound) and outgoing (outbound) traffic.

**Think of it like:** A security guard at a building entrance who checks IDs and decides who can enter.

### What are Inbound Rules?
**Inbound rules** (ingress) define what traffic is allowed to reach your servers.

### Understanding the Rules

| Rule | Port | Purpose |
|------|------|---------|
| **HTTP** | 80 | Allows web traffic (websites, APIs) |
| **SSH** | 22 | Allows remote login to servers |

### What is 0.0.0.0/0?
This CIDR notation means **"anywhere on the internet"** - all IP addresses are allowed.

> **Security Note:** In production, you'd restrict this to specific IP ranges for better security.

---

## 📝 Step-by-Step Solution

### Step 1: Open Terminal in VS Code

1. Open VS Code on the jump host
2. Look at the **EXPLORER** panel on the left
3. Right-click in the empty space
4. Select **"Open in Integrated Terminal"**

---

### Step 2: Navigate to Terraform Directory

```bash
cd /home/bob/terraform
```

**Verify location:**
```bash
pwd
```
**Expected output:** `/home/bob/terraform`

---

### Step 3: Check Existing Files

```bash
ls -la
```

**What you should see:**
- `provider.tf` (already exists - DO NOT modify or delete)

> ✅ Since `provider.tf` exists, you only need to create `main.tf`

---

### Step 4: Create main.tf File

**Option 1 - Using terminal:**
```bash
touch main.tf
```

**Option 2 - Using VS Code:**
1. Click **File** → **New File**
2. Save as `main.tf` in `/home/bob/terraform`

---

### Step 5: Write Security Group Configuration

Open `main.tf` in VS Code and add this code:

```hcl
resource "aws_security_group" "datacenter_sg" {
  name        = "datacenter-sg"
  description = "Security group for Nautilus App Servers"

  ingress {
    description = "HTTP from anywhere"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH from anywhere"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "datacenter-sg"
  }
}
```

**Save the file:** Press `Ctrl + S` (Windows/Linux) or `Cmd + S` (Mac)

---

### Step 6: Initialize Terraform

```bash
terraform init
```

**What this does:** Downloads AWS provider plugins and prepares Terraform.

**Expected output:**
```
Terraform has been successfully initialized!
```

---

### Step 7: Validate Configuration

```bash
terraform validate
```

**What this does:** Checks for syntax errors in your code.

**Expected output:**
```
Success! The configuration is valid.
```

---

### Step 8: Preview Changes

```bash
terraform plan
```

**What this does:** Shows what will be created without actually creating it.

**Expected output:** Details about the security group, including:
- Name: `datacenter-sg`
- 2 ingress rules (HTTP and SSH)

---

### Step 9: Apply Configuration

```bash
terraform apply
```

**When prompted:** Type `yes` and press Enter

**What this does:** Creates the security group in AWS.

**Expected output:**
```
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

---

### Step 10: Verify Security Group

```bash
terraform show
```

**What this does:** Displays details of created resources.

**You should see:**
- Security group name: `datacenter-sg`
- Two ingress rules (ports 22 and 80)

---

## 🎉 Success Criteria

- ✅ Security group `datacenter-sg` created
- ✅ Description: "Security group for Nautilus App Servers"
- ✅ HTTP rule (port 80) configured
- ✅ SSH rule (port 22) configured
- ✅ Both rules allow traffic from `0.0.0.0/0`
- ✅ Created in `us-east-1` region
- ✅ Uses default VPC

---

## Troubleshooting

### Error: Duplicate provider configuration

**Problem:** You created provider configuration in `main.tf` when `provider.tf` already exists.

**Solution:** Remove provider configuration from `main.tf`, keep only the security group resource.

---

### Error: Invalid CIDR block

**Problem:** CIDR block format is incorrect.

**Solution:** Ensure it's written as `["0.0.0.0/0"]` with brackets and quotes.

---

### Error: Missing required argument

**Problem:** Required fields are missing from the configuration.

**Solution:** Verify all required fields are present:
- `name`
- `description`
- `from_port` and `to_port` in ingress blocks
- `protocol` in ingress blocks
- `cidr_blocks` in ingress blocks

---

## 📚 Code Explanation

### Resource Declaration
```hcl
resource "aws_security_group" "datacenter_sg" {
```
**Purpose:** Creates a new security group. `datacenter_sg` is the local name used to reference it in Terraform.

---

### Basic Properties
```hcl
name        = "datacenter-sg"
description = "Security group for Nautilus App Servers"
```
**Purpose:** 
- **name:** The actual name shown in AWS console
- **description:** Explains the security group's purpose

---

### HTTP Ingress Rule
```hcl
ingress {
  description = "HTTP from anywhere"
  from_port   = 80
  to_port     = 80
  protocol    = "tcp"
  cidr_blocks = ["0.0.0.0/0"]
}
```
**Purpose:** Allows incoming HTTP traffic (web traffic) on port 80 from any IP address.

**Breakdown:**
- **from_port/to_port:** Port 80 (HTTP)
- **protocol:** TCP (standard internet protocol)
- **cidr_blocks:** `0.0.0.0/0` means "from anywhere"

---

### SSH Ingress Rule
```hcl
ingress {
  description = "SSH from anywhere"
  from_port   = 22
  to_port     = 22
  protocol    = "tcp"
  cidr_blocks = ["0.0.0.0/0"]
}
```
**Purpose:** Allows SSH connections (remote terminal access) on port 22 from any IP address.

---

### Tags
```hcl
tags = {
  Name = "datacenter-sg"
}
```
**Purpose:** Adds a "Name" tag for easy identification in AWS console.

---

## 🔒 Security Best Practices

### Current Configuration (Lab Environment)
- ✅ Allows traffic from anywhere (`0.0.0.0/0`)
- ✅ Good for learning and testing

### Production Recommendations
- 🔐 Restrict SSH to specific IP addresses (your office/home)
- 🔐 Use VPN or bastion hosts for SSH access
- 🔐 Consider using Systems Manager Session Manager instead of SSH
- 🔐 Add egress (outbound) rules explicitly

**Example - Restricted SSH:**
```hcl
ingress {
  description = "SSH from office only"
  from_port   = 22
  to_port     = 22
  protocol    = "tcp"
  cidr_blocks = ["203.0.113.0/24"]  # Your office IP range
}
```

---

## 🔑 Key Takeaways

1. **Security Groups** are stateful firewalls at the instance level
2. **Ingress rules** control incoming traffic
3. **Port 80** is for HTTP (web traffic)
4. **Port 22** is for SSH (remote access)
5. **0.0.0.0/0** means "allow from anywhere"
6. Multiple ingress blocks can be added for different rules
7. `provider.tf` and `main.tf` work together - don't duplicate provider config

---

## 📖 Commands Reference

| Command | Purpose |
|---------|---------|
| `terraform init` | Initialize working directory |
| `terraform validate` | Check configuration syntax |
| `terraform plan` | Preview changes |
| `terraform apply` | Create/update resources |
| `terraform show` | Display current state |
| `terraform destroy` | Delete all resources |

---

## 🎓 Learning Resources

- [AWS Security Groups Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
- [Terraform AWS Security Group Resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group)
- [Understanding CIDR Notation](https://www.ipaddressguide.com/cidr)

---

## 🔄 What's Next?

Now that you have:
1. ✅ Created a VPC (Day 94)
2. ✅ Created a Security Group (Day 95)

**Next steps typically include:**
- Creating subnets within the VPC
- Launching EC2 instances
- Attaching security groups to instances
- Setting up load balancers

---

**Congratulations! 🎊** You've successfully created a Security Group using Terraform and learned how to control network access to your infrastructure!

---

## 💡 Pro Tips

- Always use `terraform plan` before `apply` to avoid surprises
- Use descriptive names and tags for easy resource identification
- Keep security group rules organized by purpose
- Document why each rule exists
- Regularly review and audit security group rules
- Use separate security groups for different application tiers (web, app, database)