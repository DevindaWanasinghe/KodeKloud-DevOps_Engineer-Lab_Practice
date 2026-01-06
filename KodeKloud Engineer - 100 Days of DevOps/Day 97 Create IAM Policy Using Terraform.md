# Day 97: Create IAM Policy Using Terraform

##  Task Overview

**Objective:** Create an IAM Policy in AWS using Terraform to grant read-only access to EC2 resources.

**What You'll Learn:**
- Creating IAM policies with Terraform
- Understanding AWS permissions and access control
- Working with JSON policy documents
- Implementing least-privilege access principles

---

## Task Requirements

| Requirement | Details |
|------------|---------|
| **Policy Name** | `iampolicy_ravi` |
| **Region** | `us-east-1` |
| **Access Level** | Read-only access to EC2 console |
| **Permissions** | View all instances, AMIs, and snapshots |
| **Working Directory** | `/home/bob/terraform` |
| **File to Create** | `main.tf` only |

---

## Concepts Explained

### What is IAM?
**IAM** (Identity and Access Management) is AWS's security service that controls:
- **Who** can access your AWS resources (authentication)
- **What** they can do with those resources (authorization)

**Think of it like:** A building security system with ID badges and access cards.

### What is an IAM Policy?
An **IAM Policy** is a document that defines permissions. It's like a "permission slip" that says:
- ✅ "You CAN view EC2 instances"
- ❌ "You CANNOT delete EC2 instances"

### What is Read-Only Access?
**Read-only** means users can:
- ✅ View and list resources
- ✅ See configurations and details
- ❌ Cannot create, modify, or delete anything

### Why is IAM Important?
- 🔒 **Security**: Prevents unauthorized access
- 🎯 **Least Privilege**: Give users only the access they need
- 📝 **Audit Trail**: Track who did what
- 🛡️ **Risk Mitigation**: Limit damage from compromised accounts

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

```bash
touch main.tf
```

**Or using VS Code:**
1. Click **File** → **New File**
2. Save as `main.tf` in `/home/bob/terraform`

---

### Step 5: Write IAM Policy Configuration

Open `main.tf` in VS Code and add this code:

```hcl
resource "aws_iam_policy" "ravi_policy" {
  name        = "iampolicy_ravi"
  path        = "/"
  description = "Allows read-only access to EC2 console"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = [
          "ec2:Describe*",
        ]
        Effect   = "Allow"
        Resource = "*"
      },
    ]
  })
}
```

**Save the file:** Press `Ctrl + S` (Windows/Linux) or `Cmd + S` (Mac)

---

### Step 6: Initialize Terraform

```bash
terraform init
```

**What this does:** Downloads the AWS provider plugin needed for IAM operations.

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

**What this does:** Shows what will be created.

**Expected output:**
```
Plan: 1 to add, 0 to change, 0 to destroy.
```

You should see details about the IAM policy that will be created.

---

### Step 9: Create the IAM Policy

```bash
terraform apply
```

**When prompted:** Type `yes` and press Enter

**Or use auto-approve:**
```bash
terraform apply -auto-approve
```

**Expected output:**
```
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

---

### Step 10: Verify Policy Creation

**Method 1 - Using Terraform:**
```bash
terraform show
```

**Look for:**
- `name = "iampolicy_ravi"`
- Policy document with `ec2:Describe*` action

---

**Method 2 - Using AWS CLI:**
```bash
aws iam get-policy --policy-arn $(aws iam list-policies --query "Policies[?PolicyName=='iampolicy_ravi'].Arn" --output text)
```

---

**Method 3 - List All Policies:**
```bash
aws iam list-policies --scope Local --query "Policies[?PolicyName=='iampolicy_ravi']" --output table
```

---

## 🎉 Success Criteria

- ✅ IAM policy named `iampolicy_ravi` created
- ✅ Policy allows read-only access to EC2
- ✅ Uses `ec2:Describe*` action
- ✅ Policy is in `us-east-1` region
- ✅ Created using only `main.tf` file
- ✅ Terraform apply completed successfully

---

## 🐛 Troubleshooting

### Error: Invalid JSON syntax

**Problem:** JSON formatting error in the policy document.

**Solution:** Ensure proper JSON structure:
```hcl
policy = jsonencode({
  Version = "2012-10-17"
  Statement = [
    {
      Action   = ["ec2:Describe*"]
      Effect   = "Allow"
      Resource = "*"
    }
  ]
})
```

---

### Error: Duplicate provider configuration

**Problem:** Provider configuration exists in both `provider.tf` and `main.tf`.

**Solution:** Keep only the resource block in `main.tf`, don't add provider configuration.

---

### Error: Policy already exists

**Problem:** A policy with the same name already exists.

**Solution:** 
1. Delete existing policy:
```bash
terraform destroy
```

2. Or rename the policy in your code

---

### Validation Shows Empty Plan

**Problem:** Terraform thinks nothing needs to be created.

**Solution:** Check if policy already exists:
```bash
terraform show
```

If it shows the policy, it's already created (this is good!).

---

## 📚 Code Explanation

### Resource Declaration
```hcl
resource "aws_iam_policy" "ravi_policy" {
```
**Purpose:** Creates an IAM policy. `ravi_policy` is the Terraform local reference name.

---

### Policy Name
```hcl
name = "iampolicy_ravi"
```
**Purpose:** The actual name that appears in AWS IAM console.

---

### Path
```hcl
path = "/"
```
**Purpose:** Organizational path for the policy. `/` is the root path (default location).

---

### Description
```hcl
description = "Allows read-only access to EC2 console"
```
**Purpose:** Human-readable explanation of what the policy does.

---

### Policy Document
```hcl
policy = jsonencode({
  Version = "2012-10-17"
  Statement = [
    {
      Action   = ["ec2:Describe*"]
      Effect   = "Allow"
      Resource = "*"
    }
  ]
})
```

**Breaking it down:**

#### Version
```json
"Version": "2012-10-17"
```
**Purpose:** IAM policy language version (always use this).

#### Statement
```json
"Statement": [ ... ]
```
**Purpose:** Array of permission rules (can have multiple).

#### Action
```json
"Action": ["ec2:Describe*"]
```
**Purpose:** What operations are allowed. `ec2:Describe*` means all EC2 read operations:
- `ec2:DescribeInstances` (view instances)
- `ec2:DescribeImages` (view AMIs)
- `ec2:DescribeSnapshots` (view snapshots)
- And all other `Describe*` operations

The `*` is a wildcard matching all Describe actions.

#### Effect
```json
"Effect": "Allow"
```
**Purpose:** Whether to allow or deny the action. Can be:
- `"Allow"` - Permit the action
- `"Deny"` - Explicitly block the action

#### Resource
```json
"Resource": "*"
```
**Purpose:** Which resources the policy applies to. `"*"` means all EC2 resources.

---

## Understanding EC2 Read-Only Access

### What Can Users Do with This Policy?

| Action | Allowed? | Examples |
|--------|----------|----------|
| **View instances** | ✅ Yes | List all EC2 instances, see their status |
| **View AMIs** | ✅ Yes | List available machine images |
| **View snapshots** | ✅ Yes | List EBS volume snapshots |
| **View security groups** | ✅ Yes | See firewall rules |
| **View key pairs** | ✅ Yes | List SSH keys |
| **Start/Stop instances** | ❌ No | Requires `ec2:StartInstances` |
| **Create instances** | ❌ No | Requires `ec2:RunInstances` |
| **Delete instances** | ❌ No | Requires `ec2:TerminateInstances` |
| **Modify instances** | ❌ No | Requires `ec2:ModifyInstance*` |

---

## Key Takeaways

1. **IAM policies** control who can access what in AWS
2. **Read-only access** is safer for viewing without risk of changes
3. **`ec2:Describe*`** grants all EC2 read permissions
4. **`jsonencode()`** converts HCL map to JSON format
5. **Least privilege** principle: only grant needed permissions
6. **Policy documents** use JSON format with specific structure
7. Policies can be attached to users, groups, or roles

---

## Commands Reference

| Command | Purpose |
|---------|---------|
| `terraform init` | Initialize Terraform directory |
| `terraform validate` | Check configuration syntax |
| `terraform plan` | Preview changes |
| `terraform apply` | Create IAM policy |
| `terraform show` | Display current state |
| `terraform destroy` | Delete IAM policy |
| `aws iam list-policies` | List IAM policies via CLI |
| `aws iam get-policy` | Get policy details via CLI |

---

## Advanced Concepts

### Policy Structure Components

```json
{
  "Version": "2012-10-17",       // Policy language version
  "Statement": [                  // Array of permissions
    {
      "Sid": "ReadOnlyEC2",      // Statement ID (optional)
      "Effect": "Allow",         // Allow or Deny
      "Action": [                // What operations
        "ec2:Describe*"
      ],
      "Resource": "*",           // Which resources
      "Condition": {             // When it applies (optional)
        "IpAddress": {
          "aws:SourceIp": "203.0.113.0/24"
        }
      }
    }
  ]
}
```

---

### Common EC2 Actions

| Action Pattern | What It Allows |
|---------------|----------------|
| `ec2:Describe*` | All read operations |
| `ec2:*` | All EC2 operations (full access) |
| `ec2:Start*` | Start instances |
| `ec2:Stop*` | Stop instances |
| `ec2:Terminate*` | Delete instances |
| `ec2:RunInstances` | Create instances |
| `ec2:CreateSnapshot` | Create snapshots |

---

### More Specific Read-Only Policy

If you want more granular control:

```hcl
policy = jsonencode({
  Version = "2012-10-17"
  Statement = [
    {
      Action = [
        "ec2:DescribeInstances",
        "ec2:DescribeImages",
        "ec2:DescribeSnapshots",
        "ec2:DescribeVolumes",
        "ec2:DescribeSecurityGroups"
      ]
      Effect   = "Allow"
      Resource = "*"
    }
  ]
})
```

---

## 🔐 Security Best Practices

### Lab Environment (Current)
- ✅ Read-only access is safe for learning
- ✅ Applies to all resources (`"*"`)

### Production Recommendations
- 🔐 Add conditions to restrict by IP address or MFA
- 🔐 Use specific resource ARNs instead of `"*"` when possible
- 🔐 Implement policy versioning
- 🔐 Regularly audit and review policies
- 🔐 Use AWS managed policies when available
- 🔐 Enable CloudTrail for audit logging
- 🔐 Set up policy expiration dates if temporary access needed

**Example with MFA condition:**
```hcl
policy = jsonencode({
  Version = "2012-10-17"
  Statement = [
    {
      Action   = ["ec2:Describe*"]
      Effect   = "Allow"
      Resource = "*"
      Condition = {
        Bool = {
          "aws:MultiFactorAuthPresent" = "true"
        }
      }
    }
  ]
})
```

---

## 💡 Pro Tips

1. **Test policies thoroughly** before production use
2. **Use AWS Policy Simulator** to test permissions
3. **Document why each permission is needed**
4. **Start restrictive, expand as needed** (easier than removing access)
5. **Use meaningful policy names** for easy identification
6. **Version control your policies** through Terraform
7. **Regular policy audits** to remove unused permissions
8. **Use tags** to organize policies by purpose or team

---

## 🔄 What's Next?

After creating IAM policies, typical next steps:

1. **Create IAM users** to assign the policy to
2. **Create IAM groups** to organize users
3. **Attach policies to users/groups**
4. **Create IAM roles** for EC2 instances
5. **Set up cross-account access**
6. **Implement MFA requirements**

---

## 📝 Quick Reference - Policy Attachment

### How to Attach This Policy to a User

```hcl
resource "aws_iam_user" "ravi" {
  name = "ravi"
}

resource "aws_iam_user_policy_attachment" "ravi_ec2_readonly" {
  user       = aws_iam_user.ravi.name
  policy_arn = aws_iam_policy.ravi_policy.arn
}
```

### How to Attach to a Group

```hcl
resource "aws_iam_group" "developers" {
  name = "developers"
}

resource "aws_iam_group_policy_attachment" "dev_ec2_readonly" {
  group      = aws_iam_group.developers.name
  policy_arn = aws_iam_policy.ravi_policy.arn
}
```

---

## 🎓 Learning Resources

- [AWS IAM Policies Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)
- [Terraform AWS IAM Policy Resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy)
- [IAM Policy Simulator](https://policysim.aws.amazon.com/)
- [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [EC2 Actions Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonec2.html)

---

**Congratulations! 🎊** You've successfully created an IAM Policy using Terraform! You now understand how to control access to AWS resources using Infrastructure as Code!

---

## 📝 Verification Checklist

Before submitting, verify:

- [ ] File named exactly `main.tf` exists
- [ ] Policy name is `iampolicy_ravi`
- [ ] Policy includes `ec2:Describe*` action
- [ ] Effect is set to `"Allow"`
- [ ] Resource is `"*"`
- [ ] `terraform apply` completed successfully
- [ ] `terraform show` displays your policy
- [ ] No syntax errors in JSON policy document
- [ ] Only `provider.tf` and `main.tf` exist in directory