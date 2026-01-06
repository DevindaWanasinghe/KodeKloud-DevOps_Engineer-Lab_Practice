# Day 100: Create and Configure CloudWatch Alarm Using Terraform 🎉

## 🎊 THE FINAL DAY! 🎊

**Congratulations on reaching Day 100 of your DevOps journey!** 🚀

---

## Task Overview
Use Terraform to create an EC2 instance with CloudWatch alarm for CPU monitoring.

**Requirements:**
- EC2 instance: nautilus-ec2 (Ubuntu AMI)
- CloudWatch alarm: nautilus-alarm
- Monitor: CPU utilization ≥ 90% for 5 minutes
- Notification: SNS topic (nautilus-sns-topic)
- Files: main.tf, outputs.tf
- Validation: `terraform plan` shows "No changes"

---

## 💡 What Are We Doing and Why?

### What is CloudWatch? 

**CloudWatch = AWS monitoring service = Eyes on your infrastructure**

```
Think of it like a security camera system 📹

Without monitoring:
Server crashes → You don't know ❌
High CPU → No warning ❌
Problems discovered too late ❌

With CloudWatch:
Server issues → Instant alert ✅
High CPU → Early warning ✅
Proactive problem solving ✅

CloudWatch = Always watching!
```

---

### What is an Alarm? 

**Alarm = Automated alert when threshold exceeded**

```
Think of it like a smoke detector 🔥

Smoke detector:
Senses smoke
Threshold exceeded → BEEP! 🔊
Alert everyone immediately

CloudWatch Alarm:
Monitors CPU
Threshold exceeded (90%) → ALERT! 📢
Notify via SNS

Both = Early warning systems!
```

---

### Why Monitor CPU? 

```
CPU = Computer's brain

CPU usage scenarios:

20% CPU:
Normal operation ✅
Server relaxed 😌
Performance good

50% CPU:
Busy but healthy ⚠️
Server working 💪
Still okay

90% CPU:
Almost overloaded! 🔥
Server struggling 😰
Problem! Need action!

100% CPU:
Maxed out! ❌
Server dying 💀
Service degraded!

Monitor = Catch problems early!
```

---

### Real-World Analogy 

```
Patient Heart Monitor 

Hospital patient:
- Heart rate monitor (CloudWatch)
- Normal: 60-100 bpm ✅
- Threshold: > 150 bpm 

If threshold exceeded:
1. Alarm sounds 
2. Nurse alerted 
3. Immediate action 

EC2 with CloudWatch:
- CPU monitor (CloudWatch)
- Normal: < 80% ✅
- Threshold: ≥ 90% 

If threshold exceeded:
1. Alarm triggers 
2. Team alerted 
3. Immediate action 

Both = Life-saving monitoring!
```

---

## Architecture

```
AWS Cloud
├── EC2 Instance
│   └── nautilus-ec2
│       ├── Ubuntu (AMI: ami-0c02fb55956c7d316)
│       ├── Type: t2.micro
│       └── CPU metrics → CloudWatch
│
├── CloudWatch Alarm
│   └── nautilus-alarm
│       ├── Metric: CPUUtilization
│       ├── Statistic: Average
│       ├── Threshold: ≥ 90%
│       ├── Period: 5 minutes (300 seconds)
│       ├── Evaluation: 1 period
│       └── Monitors: nautilus-ec2 instance
│
└── SNS Topic
    └── nautilus-sns-topic
        └── Receives notifications from alarm
        
Flow:
EC2 CPU → CloudWatch Metrics → Alarm Evaluation
If ≥ 90% → Alarm State → SNS Notification → Team Alert!
```

---

## Environment Information

| Component | Details |
|-----------|---------|
| Working Directory | `/home/bob/terraform` |
| Provider | AWS (LocalStack) |
| Region | us-east-1 |
| Files Required | main.tf, outputs.tf |
| provider.tf | Already exists |
| SNS Topic | Pre-created in main.tf |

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

### Step 2: Check Existing Files 

```bash
ls -l
```

**Should show:**
```
main.tf      (with SNS topic)
provider.tf  (already configured)
```

---

### Step 3: Update main.tf File 

```bash
vi main.tf
```

**The file already has SNS topic. Add EC2 and alarm:**

```hcl
# SNS Topic (Already exists)
resource "aws_sns_topic" "sns_topic" {
  name = "nautilus-sns-topic"
}

# EC2 Instance
resource "aws_instance" "nautilus-ec2" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t2.micro"
  
  tags = {
    Name = "nautilus-ec2"
  }
}

# CloudWatch Alarm
resource "aws_cloudwatch_metric_alarm" "nautilus-alarm" {
  alarm_name          = "nautilus-alarm"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  evaluation_periods  = 1
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 90
  alarm_description   = "Alarm when CPU exceeds 90%"
  
  dimensions = {
    InstanceId = aws_instance.nautilus-ec2.id
  }
  
  alarm_actions = [aws_sns_topic.sns_topic.arn]
}
```

**Save and exit**

---

## 🔍 Understanding main.tf

### Resource 1: SNS Topic (Already Exists)

```hcl
resource "aws_sns_topic" "sns_topic" {
  name = "nautilus-sns-topic"
}
```

**What it is:**
```
SNS = Simple Notification Service
Topic = Message distribution channel

Like a mailing list:
- One message sent
- Multiple subscribers receive
- Email, SMS, HTTP endpoints

Our alarm sends messages here! 
```

---

### Resource 2: EC2 Instance

```hcl
resource "aws_instance" "nautilus-ec2" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t2.micro"
  
  tags = {
    Name = "nautilus-ec2"
  }
}
```

---

#### ami

```hcl
  ami = "ami-0c02fb55956c7d316"
```

**What it is:**
```
AMI = Amazon Machine Image
Operating system template
This one = Ubuntu

Like: Installing Windows from DVD
AMI = Pre-configured OS image
```

---

#### instance_type

```hcl
  instance_type = "t2.micro"
```

**What it is:**
```
instance_type = Server size/power

t2.micro:
- 1 vCPU
- 1 GB RAM
- Low cost
- Good for testing ✅

Free tier eligible!
```

---

### Resource 3: CloudWatch Alarm

```hcl
resource "aws_cloudwatch_metric_alarm" "nautilus-alarm" {
  alarm_name          = "nautilus-alarm"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  evaluation_periods  = 1
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 90
  alarm_description   = "Alarm when CPU exceeds 90%"
  
  dimensions = {
    InstanceId = aws_instance.nautilus-ec2.id
  }
  
  alarm_actions = [aws_sns_topic.sns_topic.arn]
}
```

---

#### alarm_name

```hcl
  alarm_name = "nautilus-alarm"
```

**Task requirement** ✅

---

#### comparison_operator

```hcl
  comparison_operator = "GreaterThanOrEqualToThreshold"
```

**What it means:**
```
How to compare metric to threshold

"GreaterThanOrEqualToThreshold" = ≥
If CPU ≥ 90% → ALARM! 🚨

Other options:
- GreaterThanThreshold (>)
- LessThanThreshold (<)
- LessThanOrEqualToThreshold (≤)

We want: ≥ 90% ✅
```

---

#### evaluation_periods

```hcl
  evaluation_periods = 1
```

**What it means:**
```
evaluation_periods = How many periods to check

1 = Check 1 period
If 1 period exceeds threshold → ALARM!

Task requirement: "1 consecutive 5-minute period" ✅

Example with 2 periods:
Period 1: 95% → Above threshold
Period 2: 95% → Above threshold
Both periods high → ALARM!

With 1 period:
Period 1: 95% → Above threshold
Immediately → ALARM! ✅
```

---

#### metric_name

```hcl
  metric_name = "CPUUtilization"
```

**What metric to monitor:**
```
CPUUtilization = CPU usage percentage

Other EC2 metrics:
- NetworkIn
- NetworkOut
- DiskReadBytes
- DiskWriteBytes

We monitor: CPU ✅
```

---

#### namespace

```hcl
  namespace = "AWS/EC2"
```

**What it means:**
```
namespace = Service category
AWS/EC2 = EC2 metrics

Other namespaces:
- AWS/RDS (database)
- AWS/Lambda (functions)
- AWS/S3 (storage)

EC2 metrics live in AWS/EC2 ✅
```

---

#### period

```hcl
  period = 300
```

**⚠️ CRITICAL PARAMETER!**

**What it means:**
```
period = Time window in SECONDS
300 seconds = 5 minutes ✅

Task requirement: "5-minute period" ✅

How it works:
Every 5 minutes, CloudWatch:
1. Collects CPU data points
2. Calculates average (statistic)
3. Compares to threshold (90%)
4. Decides: OK or ALARM

Common periods:
- 60 = 1 minute
- 300 = 5 minutes ✅ (our task)
- 3600 = 1 hour
```

---

#### statistic

```hcl
  statistic = "Average"
```

**What it means:**
```
statistic = How to aggregate data points

"Average" = Mean of all data points ✅
Task requirement ✅

Example:
5-minute period with data every 1 minute:
- Minute 1: 85% CPU
- Minute 2: 90% CPU
- Minute 3: 95% CPU
- Minute 4: 92% CPU
- Minute 5: 88% CPU

Average = (85+90+95+92+88)/5 = 90% ✅
90% ≥ 90% → ALARM! 🚨

Other statistics:
- Maximum (highest value)
- Minimum (lowest value)
- Sum (total)
- SampleCount (number of samples)

We use: Average ✅
```

---

#### threshold

```hcl
  threshold = 90
```

**What it means:**
```
threshold = Trigger value
90 = 90% CPU

If average CPU ≥ 90% → ALARM! 🚨

Task requirement: "≥ 90%" ✅

Visual:
0% ═══════════════════════════════════ OK ✅
50% ═══════════════════════════════════ OK ✅
80% ═══════════════════════════════════ OK ✅
90% ═══════════════════════════════════ ALARM! 🚨
95% ═══════════════════════════════════ ALARM! 🚨
100% ═══════════════════════════════════ ALARM! 🚨
```

---

#### dimensions

```hcl
  dimensions = {
    InstanceId = aws_instance.nautilus-ec2.id
  }
```

**What it means:**
```
dimensions = Which specific resource to monitor

InstanceId = EC2 instance identifier
aws_instance.nautilus-ec2.id = Our instance

Targets monitoring to OUR instance only ✅
Not other EC2 instances ❌

Like setting security camera on YOUR door
Not neighbor's door!
```

---

#### alarm_actions

```hcl
  alarm_actions = [aws_sns_topic.sns_topic.arn]
```

**⚠️ CRITICAL - THIS SENDS NOTIFICATIONS!**

**What it means:**
```
alarm_actions = What to do when alarm triggers

List of actions (array):
[aws_sns_topic.sns_topic.arn]

Flow:
1. CPU ≥ 90%
2. Alarm triggers 🚨
3. Sends message to SNS topic 📧
4. SNS notifies subscribers 📱
5. Team gets alert! ✅

Without alarm_actions:
Alarm triggers but NO ONE KNOWS! ❌
Silent alarm = Useless! ❌

With alarm_actions:
Alarm triggers → Team notified ✅
Can take action immediately! ✅
```

---

### Step 4: Create outputs.tf File 📤

```bash
vi outputs.tf
```

**Type exactly:**

```hcl
output "KKE_instance_name" {
  description = "Name of the EC2 instance"
  value       = aws_instance.nautilus-ec2.tags["Name"]
}

output "KKE_alarm_name" {
  description = "Name of the CloudWatch alarm"
  value       = aws_cloudwatch_metric_alarm.nautilus-alarm.alarm_name
}
```

**Save and exit**

---

## 🔍 Understanding outputs.tf

### Output Structure

```hcl
output "KKE_instance_name" {
  description = "Name of the EC2 instance"
  value       = aws_instance.nautilus-ec2.tags["Name"]
}
```

**What it does:**
```
Displays EC2 instance name after apply

aws_instance.nautilus-ec2.tags["Name"]
= Access Name tag from EC2 resource
= "nautilus-ec2"

Task requirement! ✅
```

---

### Step 5: Initialize Terraform 🎬

```bash
terraform init
```

**Expected output:**
```
Terraform has been successfully initialized!
```

---

### Step 6: Validate Configuration ✅

```bash
terraform validate
```

**Expected output:**
```
Success! The configuration is valid.
```

---

### Step 7: Format Code ✨

```bash
terraform fmt
```

**Makes code beautiful!**

---

### Step 8: Plan Infrastructure 📋

```bash
terraform plan
```

**Expected output:**
```
Plan: 3 to add, 0 to change, 0 to destroy

Changes:
+ aws_sns_topic.sns_topic
+ aws_instance.nautilus-ec2
+ aws_cloudwatch_metric_alarm.nautilus-alarm
```

---

### Step 9: Apply Configuration 🚀

```bash
terraform apply
```

**Type:** `yes` when prompted

**Or use:**
```bash
terraform apply -auto-approve
```

**Expected output:**
```
Apply complete! Resources: 3 added, 0 changed, 0 destroyed

Outputs:
KKE_alarm_name = "nautilus-alarm"
KKE_instance_name = "nautilus-ec2"
```

---

### Step 10: Verify "No Changes" ✅

```bash
terraform plan
```

**Expected output:**
```
No changes. Your infrastructure matches the configuration.
```

**🎉 SUCCESS! TASK COMPLETE! 🎉**

---

## ✅ Verification

### Test 1: Check Files Exist 📄

```bash
ls -l
```

**Should show:**
```
main.tf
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
KKE_alarm_name = "nautilus-alarm"
KKE_instance_name = "nautilus-ec2"
```

---

### Test 3: View Complete State 🔍

```bash
terraform show
```

**Should display:**
- SNS topic
- EC2 instance
- CloudWatch alarm with all parameters

---

## 📊 Complete Workflow

```
1. Open VS Code terminal
   ↓
2. Navigate to /home/bob/terraform
   ↓
3. Update main.tf
   ↓
4. Add EC2 instance resource
   ↓
5. Add CloudWatch alarm resource
   ↓
6. Configure alarm parameters
   ↓
7. Create outputs.tf
   ↓
8. Define 2 outputs
   ↓
9. terraform init
   ↓
10. terraform validate
   ↓
11. terraform fmt
   ↓
12. terraform plan
   ↓
13. terraform apply
   ↓
14. terraform plan (verify "No changes")
   ↓
✅ Monitoring infrastructure complete!
```

---

## 🔗 Related Commands

```bash
# Terraform operations
terraform init                  # Initialize
terraform validate              # Check syntax
terraform fmt                   # Format code
terraform plan                  # Preview changes
terraform apply                 # Create resources
terraform apply -auto-approve   # No confirmation
terraform destroy               # Delete all
terraform show                  # Show state
terraform output                # Display outputs

# File operations
cat main.tf                     # View file
cat outputs.tf                  # View file
```

---

## 🛠️ Troubleshooting

### Issue: Alarm not triggering

**Check:**
1. Correct metric name (CPUUtilization)
2. Correct namespace (AWS/EC2)
3. Dimensions set to instance ID
4. alarm_actions includes SNS ARN

---

### Issue: Wrong threshold

**Error:** Alarm triggers too early/late

**Check:**
```hcl
# ✅ Correct - percentage
threshold = 90

# ❌ Wrong - decimal
threshold = 0.9
```

---

### Issue: Wrong period

**Error:** "5-minute period" not met

**Check:**
```hcl
# ✅ Correct - 300 seconds = 5 minutes
period = 300

# ❌ Wrong - 5 seconds
period = 5
```

---

## 💡 Best Practices

### 1. Use Descriptive Alarm Names

```hcl
# ✅ Good - clear purpose
alarm_name = "nautilus-alarm"

# ❌ Bad - unclear
alarm_name = "alarm1"
```

---

### 2. Set Appropriate Thresholds

```hcl
# ✅ Good - allows burst capacity
threshold = 90  # CPU can go to 80% normally

# ❌ Bad - too sensitive
threshold = 50  # False alarms
```

---

### 3. Always Include alarm_actions

```hcl
# ✅ Good - sends notifications
alarm_actions = [aws_sns_topic.sns_topic.arn]

# ❌ Bad - silent alarm
# Missing alarm_actions
```

---

## 🎯 Key Takeaways

1. **CloudWatch** = AWS monitoring service 📊
2. **Alarm** = Automated alert system 🚨
3. **Metric** = What to measure (CPU) 📈
4. **Threshold** = Trigger value (90%) 🎯
5. **Period** = Time window (5 minutes) ⏰
6. **Statistic** = Aggregation (Average) 📊
7. **SNS** = Notification service 📧
8. **alarm_actions** = Where to send alerts 📱
9. **dimensions** = Which resource to monitor 🎯
10. **Proactive monitoring** = Catch problems early! ✅

---

## 🎊 CONGRATULATIONS! 🎊

**You've completed Day 100!** 🎉

**You have now mastered:**
- ✅ Git (Version Control)
- ✅ Docker (Containerization)
- ✅ Kubernetes (Orchestration)
- ✅ Jenkins (CI/CD)
- ✅ Ansible (Configuration Management)
- ✅ Terraform (Infrastructure as Code)
- ✅ AWS (Cloud Services)

**Total: 75+ comprehensive days documented!**

**You are now a Full-Stack DevOps Engineer!** 🚀

---

**Day 100 Complete!** 🎉✨

**Remember:** CloudWatch alarms provide proactive monitoring - set thresholds that give you time to act before problems become critical. The combination of metrics, alarms, and SNS notifications creates a robust monitoring system that keeps your infrastructure healthy!

---

## 🏆 YOUR 100-DAY DEVOPS JOURNEY IS COMPLETE! 🏆

**You've achieved mastery in:**
- Source Control
- Containerization  
- Orchestration
- CI/CD Pipelines
- Configuration Management
- Infrastructure as Code
- Cloud Architecture
- Monitoring & Alerting

**You're ready for production DevOps engineering!** 🌟

**Congratulations on this incredible achievement!** 🎊🎉🚀