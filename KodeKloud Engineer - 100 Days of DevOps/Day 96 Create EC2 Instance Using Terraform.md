# Day 96: Create EC2 Instance Using Terraform

## Task Overview

**Objective:** Create an EC2 instance (virtual server) in AWS using Terraform.

**What You'll Learn:**
- Launching EC2 instances with Terraform
- Working with AMI (Amazon Machine Images)
- Configuring instance types and key pairs
- Attaching security groups to instances

---

## Task Requirements

| Requirement | Details |
|------------|---------|
| **Instance Name Tag** | `nautilus-ec2` |
| **AMI** | `ami-0c101f26f147fa7fd` (Amazon Linux) |
| **Instance Type** | `t2.micro` |
| **Key Pair Name** | `nautilus-kp` |
| **Security Group** | Default security group |
| **Region** | `us-east-1` |
| **Working Directory** | `/home/bob/terraform` |
| **File to Create** | `main.tf` only |

---

## Concepts Explained

### What is an EC2 Instance?
**EC2** (Elastic Compute Cloud) is a virtual server in AWS. Think of it as a computer in the cloud that you can use to run applications.

### What is an AMI?
**AMI** (Amazon Machine Image) is like a template or blueprint that contains:
- Operating system (Linux, Windows, etc.)
- Pre-installed software
- Configuration settings

**Think of it like:** A factory blueprint used to build identical cars.

### What is an Instance Type?
**Instance type** (like `t2.micro`) defines the server's specifications:
- CPU power
- RAM (memory)
- Network performance

`t2.micro` = Small, free-tier eligible instance (1 vCPU, 1 GB RAM)

### What is a Key Pair?
A **key pair** is like a special password that lets you securely connect to your server via SSH.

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
- `provider.tf` (already exists - DO NOT modify)

---

### Step 4: Create main.tf File

**Using terminal:**
```bash
touch main.tf
```

**Or using VS Code:**
1. Click **File** → **New File**
2. Save as `main.tf` in `/home/bob/terraform`

---

### Step 5: Write EC2 Instance Configuration

Open `main.tf` in VS Code and add this code:

```hcl
resource "aws_instance" "nautilus_server" {
  ami           = "ami-0c101f26f147fa7fd"
  instance_type = "t2.micro"
  key_name      = "nautilus-kp"
  
  security_groups = ["default"]

  tags = {
    Name = "nautilus-ec2"
  }
}
```

**Save the file:** Press `Ctrl + S` (Windows/Linux) or `Cmd + S` (Mac)

> ⚠️ **Important Note:** We're NOT creating the key pair in Terraform because it already exists in the lab environment. We just reference it by name.

---

### Step 6: Initialize Terraform

```bash
terraform init
```

**What this does:** Downloads AWS provider plugins needed for EC2.

**Expected output:**
```
Terraform has been successfully initialized!
```

---

### Step 7: Validate Configuration

```bash
terraform validate
```

**What this does:** Checks for syntax errors.

**Expected output:**
```
Success! The configuration is valid.
```

---

### Step 8: Preview Changes

```bash
terraform plan
```

**What this does:** Shows what will be created before creating it.

**Expected output:** Details about the EC2 instance that will be created.

---

### Step 9: Create the EC2 Instance

```bash
terraform apply
```

**When prompted:** Type `yes` and press Enter

**Or use auto-approve to skip confirmation:**
```bash
terraform apply -auto-approve
```

**Expected output:**
```
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

---

### Step 10: Verify Instance Creation

**Method 1 - Using Terraform:**
```bash
terraform show
```

**Look for:**
- `ami = "ami-0c101f26f147fa7fd"`
- `instance_type = "t2.micro"`
- `key_name = "nautilus-kp"`
- Tag: `Name = "nautilus-ec2"`

---

**Method 2 - Using AWS CLI:**
```bash
aws ec2 describe-instances --query "Reservations[].Instances[].{Name:Tags[?Key=='Name']|[0].Value,State:State.Name,Key:KeyName,Type:InstanceType}" --output table
```

**Expected output:**
```
------------------------------------------------------------
|                    DescribeInstances                     |
+-----------------+-------------+---------------+----------+
|      Key        |    Name     |     State     |   Type   |
+-----------------+-------------+---------------+----------+
|  nautilus-kp    | nautilus-ec2|   running     | t2.micro |
+-----------------+-------------+---------------+----------+
```

---

**Method 3 - Simple Grep Check:**
```bash
terraform show | grep -E "tags_all|key_name|instance_type"
```

---

## 🎉 Success Criteria

- ✅ EC2 instance created with name `nautilus-ec2`
- ✅ Uses AMI `ami-0c101f26f147fa7fd`
- ✅ Instance type is `t2.micro`
- ✅ Key pair `nautilus-kp` is attached
- ✅ Default security group is attached
- ✅ Instance is in `running` state
- ✅ Created in `us-east-1` region

---


## 📚 Code Explanation

### EC2 Instance Resource
```hcl
resource "aws_instance" "nautilus_server" {
```
**Purpose:** Declares an EC2 instance resource. `nautilus_server` is the local Terraform name.

---

### AMI Selection
```hcl
ami = "ami-0c101f26f147fa7fd"
```
**Purpose:** Specifies which AMI (operating system image) to use. This is Amazon Linux.

---

### Instance Type
```hcl
instance_type = "t2.micro"
```
**Purpose:** Defines the server size (CPU, RAM). `t2.micro` is free-tier eligible.

---

### Key Pair
```hcl
key_name = "nautilus-kp"
```
**Purpose:** Attaches the SSH key pair for secure access. The key already exists in the lab.

---

### Security Group
```hcl
security_groups = ["default"]
```
**Purpose:** Attaches the default security group (firewall rules) to the instance.

> 📝 **Note:** We use `security_groups` (by name) for default VPC, not `vpc_security_group_ids`.

---

### Tags
```hcl
tags = {
  Name = "nautilus-ec2"
}
```
**Purpose:** Adds a friendly name tag to identify the instance in AWS console.

---

## Understanding Your Instance

### What Happens When You Create an EC2 Instance?

1. **AMI is copied** → AWS creates a disk image from the AMI
2. **Instance launches** → Virtual server starts running
3. **Network configured** → Gets private/public IP addresses
4. **Security groups applied** → Firewall rules take effect
5. **Key pair assigned** → SSH access is enabled

### Instance States

| State | Description |
|-------|-------------|
| `pending` | Instance is launching |
| `running` | Instance is active and usable |
| `stopping` | Instance is shutting down |
| `stopped` | Instance is off (not charged for compute) |
| `terminated` | Instance is deleted (cannot be recovered) |

---

## Key Takeaways

1. **EC2 instances** are virtual servers in AWS
2. **AMI** is the operating system template
3. **Instance type** defines CPU/RAM specifications
4. **Key pairs** enable secure SSH access
5. **Security groups** control network traffic
6. **Tags** help identify and organize resources
7. Always verify with `terraform show` or AWS CLI

---

##  Commands Reference

| Command | Purpose |
|---------|---------|
| `terraform init` | Initialize Terraform directory |
| `terraform validate` | Check configuration syntax |
| `terraform plan` | Preview changes |
| `terraform apply` | Create/update resources |
| `terraform apply -auto-approve` | Apply without confirmation |
| `terraform show` | Display current state |
| `terraform destroy` | Delete all resources |
| `aws ec2 describe-instances` | List EC2 instances via CLI |

---

## 🎓 Advanced Concepts

### Why Not Create the Key Pair in Terraform?

In production, you would create key pairs like this:

```hcl
resource "tls_private_key" "example" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

resource "aws_key_pair" "generated_key" {
  key_name   = "nautilus-kp"
  public_key = tls_private_key.example.public_key_openssh
}
```

**But in this lab:**
- The key already exists in the environment
- Creating it would cause conflicts
- We just reference the existing one

---

## 🔐 Security Best Practices

### Lab Environment (Current)
- ✅ Using default security group
- ✅ Simple configuration for learning

### Production Recommendations
- 🔐 Create custom security groups with minimal permissions
- 🔐 Use Systems Manager Session Manager instead of SSH
- 🔐 Enable CloudWatch monitoring
- 🔐 Use IAM roles instead of key pairs when possible
- 🔐 Enable termination protection
- 🔐 Use encrypted EBS volumes
- 🔐 Implement regular backups (snapshots)

---

## 💡 Pro Tips

1. **Always run `terraform plan` first** to preview changes
2. **Use meaningful names** for resources and tags
3. **Keep key pairs secure** - never share private keys
4. **Tag everything** - makes resource management easier
5. **Use `terraform fmt`** to format your code nicely
6. **Version your AMIs** in comments for tracking
7. **Document why you chose specific instance types**

---

## 🔄 What's Next?

Now that you have:
1. ✅ Created a VPC (Day 94)
2. ✅ Created a Security Group (Day 95)
3. ✅ Created an EC2 Instance (Day 96)

**Next typical steps:**
- Connect to the instance via SSH
- Install applications on the instance
- Create an Elastic IP (static IP address)
- Set up auto-scaling groups
- Configure load balancers

---

## 🧹 Cleanup (Optional)

To delete the instance and free resources:

```bash
terraform destroy
```

Type `yes` when prompted.

> ⚠️ **Warning:** This permanently deletes your instance!

---

## 🎓 Learning Resources

- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [Terraform AWS Instance Resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance)
- [AWS Instance Types](https://aws.amazon.com/ec2/instance-types/)
- [AWS AMI Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)

---

**Congratulations! 🎊** You've successfully created an EC2 instance using Terraform! You now know how to provision virtual servers using Infrastructure as Code!

---

## 📝 Quick Reference Checklist

Before submitting your task, verify:

- [ ] File named exactly `main.tf` exists
- [ ] AMI is `ami-0c101f26f147fa7fd`
- [ ] Instance type is `t2.micro`
- [ ] Key name is `nautilus-kp` (all lowercase)
- [ ] Security group is `["default"]`
- [ ] Name tag is `nautilus-ec2`
- [ ] `terraform apply` completed successfully
- [ ] `terraform show` displays your instance
- [ ] No other `.tf` files except `provider.tf` and `main.tf`