# Day 99: Attach IAM Policy for DynamoDB Access Using Terraform 🔐

## Task Overview
Use Terraform to create a DynamoDB table with IAM role and read-only policy for secure access control.

**Requirements:**
- DynamoDB table: datacenter-table
- IAM role: datacenter-role
- IAM policy: datacenter-readonly-policy (read-only: GetItem, Scan, Query)
- Policy attached to role
- Files: main.tf, variables.tf, terraform.tfvars, outputs.tf
- Validation: `terraform plan` shows "No changes"

---

## What Are We Doing and Why?

### What is IAM? 

**IAM = Identity and Access Management = Who can do what**

```
Think of it like a company badge system 

Without IAM:
Everyone has master key ❌
Anyone can do anything ❌
No security ❌

With IAM:
Different badges for different access:
- CEO badge: All doors ✅
- Employee badge: Office only ✅
- Visitor badge: Lobby only ✅
= Controlled access! ✅

IAM = Digital badge system!
```

---

### What is DynamoDB? 

**DynamoDB = AWS NoSQL database**

```
Think of it like a digital filing cabinet 

Traditional database:
Fixed structure (rigid tables) 
Schema required upfront 

DynamoDB:
Flexible structure 
No fixed schema 
Fast and scalable 

DynamoDB = Modern cloud database!
```

---

### Why Read-Only Access? 

```
Security principle: Least Privilege

Bad approach:
Give full access to everyone ❌
- Can read data ✓
- Can modify data ❌ (risky!)
- Can delete data ❌ (dangerous!)

Good approach:
Give only what's needed ✅
- Can read data ✓
- Cannot modify ❌
- Cannot delete ❌
= Secure! ✅

Read-only = Look but don't touch!
```

---

### Real-World Analogy 

```
Bank Vault System 

Vault = DynamoDB table
Security clearance = IAM role
Rules = IAM policy

Customer Service Rep:
- Can VIEW account balances ✅
- Cannot TRANSFER money ❌
- Cannot DELETE accounts ❌

Manager:
- Can VIEW balances ✅
- Can TRANSFER money ✅
- Can CLOSE accounts ✅

Each role has exact permissions needed!
IAM = Permission management!
```

---

## Architecture

```
AWS Cloud
├── DynamoDB Table
│   └── datacenter-table
│       ├── Stores data 
│       └── ARN: Resource identifier
│
├── IAM Role
│   └── datacenter-role
│       ├── Virtual identity 
│       ├── Can be assumed by EC2
│       └── Has policies attached
│
├── IAM Policy
│   └── datacenter-readonly-policy
│       ├── Permissions rulebook 
│       ├── Actions: GetItem, Scan, Query
│       ├── Resource: Specific table ARN
│       └── Effect: Allow (read-only)
│
└── Policy Attachment
    └── Links policy to role 
        └── Role gets read permissions
```

---

##  Environment Information

| Component | Details |
|-----------|---------|
| Working Directory | `/home/bob/terraform` |
| Provider | AWS (LocalStack) |
| Region | us-east-1 |
| Files Required | main.tf, variables.tf, terraform.tfvars, outputs.tf |
| provider.tf | Already exists |

---

## 📝 Implementation Steps

### Step 1: Open VS Code Terminal 

**In VS Code:**
1. Right-click in EXPLORER
2. Select "Open in Integrated Terminal"

**Or:**
```bash
cd /home/bob/terraform
```

---

### Step 2: Create variables.tf File 

```bash
vi variables.tf
```

**Type exactly:**

```hcl
variable "KKE_TABLE_NAME" {
  description = "Name of the DynamoDB table"
  type        = string
}

variable "KKE_ROLE_NAME" {
  description = "Name of the IAM role"
  type        = string
}

variable "KKE_POLICY_NAME" {
  description = "Name of the IAM policy"
  type        = string
}
```

**Save and exit**

---

## Understanding variables.tf

### Variable Structure

```hcl
variable "KKE_TABLE_NAME" {
  description = "Name of the DynamoDB table"
  type        = string
}
```

**Components:**
- `variable` - Terraform variable declaration
- `"KKE_TABLE_NAME"` - Variable name (task requirement)
- `description` - What it's for (documentation)
- `type = string` - Data type (text)

---

### Step 3: Create terraform.tfvars File 

```bash
vi terraform.tfvars
```

**Type exactly:**

```hcl
KKE_TABLE_NAME  = "datacenter-table"
KKE_ROLE_NAME   = "datacenter-role"
KKE_POLICY_NAME = "datacenter-readonly-policy"
```

**Save and exit**

---

##  Understanding terraform.tfvars

### Variable Values

```hcl
KKE_TABLE_NAME  = "datacenter-table"
```

**What it does:**
```
terraform.tfvars = Variable values file
Sets actual values for variables
No "variable" keyword needed
Just: name = value

Terraform automatically loads this file ✅
```

**Why separate file:**
```
variables.tf = Declarations (what variables exist)
terraform.tfvars = Values (what they equal)

Benefits:
- Different values per environment ✅
- Keep secrets separate ✅
- Easy to change ✅
```

---

### Step 4: Create main.tf File 

```bash
vi main.tf
```

**Type exactly:**

```hcl
# Create DynamoDB Table
resource "aws_dynamodb_table" "datacenter_table" {
  name         = var.KKE_TABLE_NAME
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"
  
  attribute {
    name = "LockID"
    type = "S"
  }
  
  tags = {
    Name = var.KKE_TABLE_NAME
  }
}

# Create IAM Role
resource "aws_iam_role" "datacenter_role" {
  name = var.KKE_ROLE_NAME
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "ec2.amazonaws.com"
        }
      }
    ]
  })
  
  tags = {
    Name = var.KKE_ROLE_NAME
  }
}

# Create IAM Policy
resource "aws_iam_policy" "datacenter_policy" {
  name        = var.KKE_POLICY_NAME
  description = "Read-only access to DynamoDB table"
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = [
          "dynamodb:GetItem",
          "dynamodb:Scan",
          "dynamodb:Query"
        ]
        Effect   = "Allow"
        Resource = aws_dynamodb_table.datacenter_table.arn
      }
    ]
  })
  
  tags = {
    Name = var.KKE_POLICY_NAME
  }
}

# Attach Policy to Role
resource "aws_iam_role_policy_attachment" "role_attach" {
  role       = aws_iam_role.datacenter_role.name
  policy_arn = aws_iam_policy.datacenter_policy.arn
}
```

**Save and exit**

---

##  Understanding main.tf

### Resource 1: DynamoDB Table

```hcl
resource "aws_dynamodb_table" "datacenter_table" {
  name         = var.KKE_TABLE_NAME
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"
  
  attribute {
    name = "LockID"
    type = "S"
  }
}
```

---

#### billing_mode

```hcl
  billing_mode = "PAY_PER_REQUEST"
```

**What it means:**
```
billing_mode = How you pay for DynamoDB

"PAY_PER_REQUEST" = On-demand pricing ✅
  - Pay per read/write
  - No capacity planning
  - Good for variable workloads

vs "PROVISIONED":
  - Fixed capacity
  - Must predict usage
  - More complex
```

---

#### hash_key

```hcl
  hash_key     = "LockID"
```

**What it is:**
```
hash_key = Primary key (partition key)
Required for DynamoDB
Used to uniquely identify items

"LockID" = Our primary key name
Common for state locking (Terraform backend)
```

---

#### attribute Block

```hcl
  attribute {
    name = "LockID"
    type = "S"
  }
```

**What it defines:**
```
attribute = Column definition

name: "LockID" = Attribute name
type: "S" = String type

DynamoDB types:
- S = String
- N = Number
- B = Binary
```

---

### Resource 2: IAM Role

```hcl
resource "aws_iam_role" "datacenter_role" {
  name = var.KKE_ROLE_NAME
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "ec2.amazonaws.com"
        }
      }
    ]
  })
}
```

---

#### assume_role_policy

```hcl
  assume_role_policy = jsonencode({...})
```

**What it is:**
```
assume_role_policy = Trust policy
Defines WHO can use this role

jsonencode() = Convert Terraform object to JSON
AWS requires JSON format ✅
```

---

#### Trust Policy Structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Action": "sts:AssumeRole",
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      }
    }
  ]
}
```

**Breakdown:**
- **Action:** `sts:AssumeRole` = Can take on this role
- **Effect:** `Allow` = Permission granted
- **Principal:** `ec2.amazonaws.com` = EC2 service can use role

**Analogy:**
```
Role = Security badge
Trust policy = Who can pick up badge
EC2 service = Allowed to pick up badge ✅
Other services = Not allowed ❌
```

---

### Resource 3: IAM Policy

```hcl
resource "aws_iam_policy" "datacenter_policy" {
  name        = var.KKE_POLICY_NAME
  description = "Read-only access to DynamoDB table"
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = [
          "dynamodb:GetItem",
          "dynamodb:Scan",
          "dynamodb:Query"
        ]
        Effect   = "Allow"
        Resource = aws_dynamodb_table.datacenter_table.arn
      }
    ]
  })
}
```

---

#### Policy Structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Action": ["dynamodb:GetItem", "dynamodb:Scan", "dynamodb:Query"],
      "Effect": "Allow",
      "Resource": "arn:aws:dynamodb:region:account:table/datacenter-table"
    }
  ]
}
```

---

#### Action List

```json
"Action": [
  "dynamodb:GetItem",
  "dynamodb:Scan",
  "dynamodb:Query"
]
```

**What each does:**
```
GetItem:
- Get single item by key
- Like: "Give me record #123"

Scan:
- Read all items in table
- Like: "Show me everything"

Query:
- Search with conditions
- Like: "Show me all items where status=active"

All READ-ONLY! ✅
No write/delete permissions! ✅
```

---

#### Resource ARN

```hcl
        Resource = aws_dynamodb_table.datacenter_table.arn
```

**What it means:**
```
Resource = Which AWS resource this applies to
arn = Amazon Resource Name (unique identifier)

aws_dynamodb_table.datacenter_table.arn
= Reference to our table's ARN

Policy only works on THIS specific table! ✅
Not other tables ❌

Principle of least privilege! 
```

---

### Resource 4: Policy Attachment

```hcl
resource "aws_iam_role_policy_attachment" "role_attach" {
  role       = aws_iam_role.datacenter_role.name
  policy_arn = aws_iam_policy.datacenter_policy.arn
}
```

**What it does:**
```
Connects policy to role
Like attaching permissions badge to ID card

role = Which role
policy_arn = Which policy

Result: Role gains policy permissions! ✅
```

---

### Step 5: Create outputs.tf File 

```bash
vi outputs.tf
```

**Type exactly:**

```hcl
output "kke_dynamodb_table" {
  description = "Name of the DynamoDB table"
  value       = aws_dynamodb_table.datacenter_table.name
}

output "kke_iam_role_name" {
  description = "Name of the IAM role"
  value       = aws_iam_role.datacenter_role.name
}

output "kke_iam_policy_name" {
  description = "Name of the IAM policy"
  value       = aws_iam_policy.datacenter_policy.name
}
```

**Save and exit**

---

### Step 6: Initialize Terraform 

```bash
terraform init
```

**Expected output:**
```
Terraform has been successfully initialized!
```

---

### Step 7: Format Code 

```bash
terraform fmt
```

**What it does:**
```
Formats Terraform files
Fixes indentation
Makes code readable
Best practice! ✅
```

---

### Step 8: Validate Configuration ✅

```bash
terraform validate
```

**Expected output:**
```
Success! The configuration is valid.
```

---

### Step 9: Plan Infrastructure 

```bash
terraform plan
```

**Expected output:**
```
Plan: 4 to add, 0 to change, 0 to destroy

Changes:
+ aws_dynamodb_table.datacenter_table
+ aws_iam_role.datacenter_role
+ aws_iam_policy.datacenter_policy
+ aws_iam_role_policy_attachment.role_attach
```

---

### Step 10: Apply Configuration 

```bash
terraform apply -auto-approve
```

**Expected output:**
```
Apply complete! Resources: 4 added, 0 changed, 0 destroyed

Outputs:
kke_dynamodb_table = "datacenter-table"
kke_iam_policy_name = "datacenter-readonly-policy"
kke_iam_role_name = "datacenter-role"
```

---

### Step 11: Verify "No Changes" ✅

```bash
terraform plan
```

**Expected output:**
```
No changes. Your infrastructure matches the configuration.
```

**This confirms success!** 

---

## ✅ Verification

### Test 1: Check Files Exist 

```bash
ls -l
```

**Should show:**
```
main.tf
variables.tf
terraform.tfvars
outputs.tf
provider.tf
```

---

### Test 2: View Outputs 

```bash
terraform output
```

**Expected:**
```
kke_dynamodb_table = "datacenter-table"
kke_iam_policy_name = "datacenter-readonly-policy"
kke_iam_role_name = "datacenter-role"
```

---

### Test 3: View State 

```bash
terraform show
```

**Should display all 4 resources:**
- DynamoDB table
- IAM role
- IAM policy
- Policy attachment

---

## Complete Workflow

```
1. Open VS Code terminal
   ↓
2. Navigate to /home/bob/terraform
   ↓
3. Create variables.tf
   ↓
4. Define 3 variables (TABLE, ROLE, POLICY)
   ↓
5. Create terraform.tfvars
   ↓
6. Set actual values
   ↓
7. Create main.tf
   ↓
8. Define DynamoDB table
   ↓
9. Define IAM role (with trust policy)
   ↓
10. Define IAM policy (read-only actions)
   ↓
11. Define policy attachment
   ↓
12. Create outputs.tf
   ↓
13. terraform init
   ↓
14. terraform fmt
   ↓
15. terraform validate
   ↓
16. terraform plan
   ↓
17. terraform apply -auto-approve
   ↓
18. terraform plan (verify "No changes")
   ↓
✅ Secure DynamoDB access configured!
```

---

## 🔗 Related Commands

```bash
# Terraform operations
terraform init                  # Initialize
terraform fmt                   # Format code
terraform validate              # Check syntax
terraform plan                  # Preview changes
terraform apply                 # Create resources
terraform apply -auto-approve   # No confirmation
terraform destroy               # Delete all
terraform show                  # Show state
terraform output                # Display outputs

# File operations
cat main.tf                     # View file
cat variables.tf                # View file
cat terraform.tfvars            # View file
cat outputs.tf                  # View file
```

---

## 🛠️ Troubleshooting

### Issue: Variable not found

**Error:** `Reference to undeclared input variable`

**Cause:** Variable used but not declared

**Fix:** Ensure variable declared in variables.tf

---

### Issue: Policy JSON error

**Error:** `Invalid JSON`

**Cause:** Syntax error in policy

**Check:**
```hcl
# ✅ Correct - jsonencode
policy = jsonencode({...})

# ❌ Wrong - raw JSON
policy = "{...}"
```

---

### Issue: Circular dependency

**Error:** `Cycle in resource graph`

**Cause:** Resources reference each other incorrectly

**Our setup:** Correct order (Table → Role → Policy → Attachment) ✅

---

## 💡 Best Practices

### 1. Use Variables for Names

```hcl
# ✅ Good - variable
name = var.KKE_TABLE_NAME

# ❌ Bad - hardcoded
name = "datacenter-table"
```

---

### 2. Use jsonencode for Policies

```hcl
# ✅ Good - Terraform object
policy = jsonencode({
  Version = "2012-10-17"
  ...
})

# ❌ Bad - String JSON
policy = <<EOF
{"Version": "2012-10-17"...}
EOF
```

---

### 3. Specific Resource ARNs

```hcl
# ✅ Good - specific table
Resource = aws_dynamodb_table.datacenter_table.arn

# ❌ Bad - all tables
Resource = "*"
```

---

## 🎯 Key Takeaways

1. **IAM** = Identity and Access Management 🔑
2. **Role** = Virtual identity 🎭
3. **Policy** = Permission rules 📜
4. **Read-only** = GetItem, Scan, Query 👀
5. **Trust policy** = Who can assume role 🤝
6. **Policy attachment** = Links policy to role 🔗
7. **ARN** = Unique resource identifier 🏷️
8. **Least privilege** = Minimum permissions needed 🎯
9. **jsonencode** = Convert to JSON format ✅
10. **"No changes"** = Success! 🎉

---

**Day 99 Complete!** 🎉✨

**Remember:** IAM policies enforce least privilege - grant only the minimum permissions needed (read-only in this case) to specific resources (our DynamoDB table). Attach policies to roles, and roles can be assumed by trusted services!