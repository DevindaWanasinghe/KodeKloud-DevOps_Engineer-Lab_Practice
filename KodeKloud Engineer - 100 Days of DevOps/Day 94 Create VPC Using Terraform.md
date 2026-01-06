# Day 94: Create VPC Using Terraform

## Task Overview

**Objective:** Create a VPC (Virtual Private Cloud) on AWS using Terraform infrastructure as code.

**What You'll Learn:**
- Creating AWS VPC using Terraform
- Understanding Infrastructure as Code (IaC)
- Basic Terraform workflow (init, validate, plan, apply)

---

## Task Requirements

| Requirement | Details |
|------------|---------|
| **VPC Name** | `devops-vpc` |
| **Region** | `us-east-1` |
| **CIDR Block** | Any IPv4 CIDR block (we'll use `10.0.0.0/16`) |
| **Tool** | Terraform |
| **Working Directory** | `/home/bob/terraform` |
| **File to Create** | `main.tf` only |

---

## Concepts Explained

### What is a VPC?
A **Virtual Private Cloud (VPC)** is your own isolated network in AWS where you can launch resources securely.

### What is Terraform?
**Terraform** is an Infrastructure as Code (IaC) tool that lets you create cloud resources using code instead of manual clicking.

### What is CIDR Block?
**CIDR** (10.0.0.0/16) defines the IP address range for your VPC. `/16` means you can have 65,536 IP addresses.

---

## Step-by-Step Solution

### Step 1: Open Terminal in VS Code

1. Open VS Code on the jump host
2. Look at the **EXPLORER** panel on the left
3. Right-click anywhere in that section
4. Select **"Open in Integrated Terminal"**

---

### Step 2: Navigate to Terraform Directory

```bash
cd /home/bob/terraform
```

**Verify you're in the right location:**
```bash
pwd
```
**Expected output:** `/home/bob/terraform`

---

### Step 3: Check for Existing Files

```bash
ls -la
```

**If you see `provider.tf` or other `.tf` files:**
```bash
rm provider.tf
```
> The task requires ONLY `main.tf`, so remove any conflicting files.

---

### Step 4: Create main.tf File

```bash
touch main.tf
```

---

### Step 5: Write Terraform Configuration

Open `main.tf` in VS Code and add the following code:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "devops_vpc" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "devops-vpc"
  }
}
```

**Save the file:** Press `Ctrl + S` (Windows/Linux) or `Cmd + S` (Mac)

---

### Step 6: Initialize Terraform

```bash
terraform init
```

**What this does:** Downloads the AWS provider plugin that Terraform needs.

**Expected output:**
```
Terraform has been successfully initialized!
```

---

### Step 7: Validate Configuration

```bash
terraform validate
```

**What this does:** Checks your code for syntax errors.

**Expected output:**
```
Success! The configuration is valid.
```

---

### Step 8: Preview Changes

```bash
terraform plan
```

**What this does:** Shows what will be created WITHOUT actually creating it (like a preview).

**Expected output:** Details about the VPC that will be created.

---

### Step 9: Apply Configuration

```bash
terraform apply
```

**When prompted:** Type `yes` and press Enter

**What this does:** Creates the VPC in AWS.

**Expected output:**
```
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

---

### Step 10: Verify VPC Creation

```bash
terraform show
```

**What this does:** Displays details of the created VPC.

---

## 🎉 Success Criteria

- ✅ VPC named `devops-vpc` created
- ✅ Located in `us-east-1` region
- ✅ CIDR block `10.0.0.0/16` assigned
- ✅ Created using `main.tf` file only
- ✅ Terraform commands executed successfully

---

## Troubleshooting

### Error: Duplicate required providers configuration

**Problem:** Multiple `.tf` files with provider configuration exist.

**Solution:**
```bash
rm provider.tf
terraform init
```

---

### Error: command not found: terraform

**Problem:** Terraform is not installed.

**Solution:** Install Terraform or contact your administrator.

---

### Error: No valid credential sources

**Problem:** AWS credentials are not configured.

**Solution:**
```bash
aws configure
```
Then enter your AWS access key ID and secret access key.

---

## Code Explanation

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```
**Purpose:** Tells Terraform to use the AWS provider plugin (version 5.x).

---

```hcl
provider "aws" {
  region = "us-east-1"
}
```
**Purpose:** Configures AWS provider to use the `us-east-1` region.

---

```hcl
resource "aws_vpc" "devops_vpc" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "devops-vpc"
  }
}
```
**Purpose:** Creates a VPC resource with:
- **CIDR block:** `10.0.0.0/16` (IP range)
- **Name tag:** `devops-vpc` (friendly name)

---

## Key Takeaways

1. **Infrastructure as Code (IaC)** allows you to manage infrastructure using code files
2. **Terraform workflow:** `init` → `validate` → `plan` → `apply`
3. **VPC** is the foundation of your AWS network infrastructure
4. Always use `terraform plan` before `apply` to preview changes
5. One provider configuration per Terraform project

---

## Commands Reference

| Command | Purpose |
|---------|---------|
| `terraform init` | Initialize Terraform and download providers |
| `terraform validate` | Check configuration for syntax errors |
| `terraform plan` | Preview changes without applying |
| `terraform apply` | Create/update infrastructure |
| `terraform show` | Display current state |
| `terraform destroy` | Delete all resources (use with caution) |

---

## Learning Resources

- [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/)
- [Terraform Best Practices](https://www.terraform.io/docs/cloud/guides/recommended-practices/index.html)

---

**Congratulations! 🎊** You've successfully created a VPC using Terraform and learned the basics of Infrastructure as Code!