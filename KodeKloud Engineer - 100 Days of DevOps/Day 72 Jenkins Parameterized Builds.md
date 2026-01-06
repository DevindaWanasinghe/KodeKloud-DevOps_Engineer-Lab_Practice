# Day 72: Jenkins Parameterized Builds 🎛️

## Task Overview
Create a Jenkins job with parameters to understand dynamic job configuration.

**Requirements:**
- Job name: `parameterized-job`
- String parameter: `Stage` (default: Build)
- Choice parameter: `env` (choices: Development, Staging, Production)
- Echo both parameter values
- Build with Development environment

---
## What Are We Doing and Why?

### What are Parameters? 

**Parameters = User inputs for jobs**

```
Think of it like a coffee machine 

Without Parameters:
Button 1: Black Coffee
Button 2: Latte
Button 3: Cappuccino
Need separate button for each! 

With Parameters:
One button with options:
- Sugar level: 0, 1, 2 spoons
- Milk: None, Regular, Soy
- Size: Small, Medium, Large
One button, infinite combinations! 
```

---

### Why Use Parameters? 

```
Real-world scenario:

Without Parameters:
❌ deploy-to-dev job
❌ deploy-to-staging job
❌ deploy-to-production job
= 3 separate jobs for same task!

With Parameters:
✅ One deploy job
✅ Parameter: environment
✅ Select at runtime
= 1 job for all environments! 

Benefit: Less maintenance, more flexibility!
```

---

### Restaurant Analogy 

```
Without Parameters = Fixed Menu:
- Burger #1: Beef, cheese, lettuce
- Burger #2: Chicken, no cheese, tomato
- Burger #3: Veggie, cheese, onion

With Parameters = Build Your Own:
- Meat: [Beef/Chicken/Veggie]
- Cheese: [Yes/No]
- Toppings: [Lettuce/Tomato/Onion]

Same kitchen, custom orders! 👨‍🍳
```

---

## Parameter Types

```
String Parameter:
- Free text input 
- User types anything
- Example: version number, branch name

Choice Parameter:
- Dropdown menu 
- Predefined options
- User selects one
- Example: environment, region

Boolean Parameter:
- Checkbox 
- True or False
- Example: deploy yes/no

Password Parameter:
- Hidden text 
- For sensitive data
- Example: API keys
```

---

## Server Information

| Server | IP Address | Username | Password |
|--------|-----------|----------|----------|
| Jenkins | 172.16.238.19 | admin | Adm!n321 |

---

## 📝 Implementation Steps

### Step 1: Login to Jenkins 

**Access Jenkins UI**

**Enter credentials:**
- Username: `admin`
- Password: `Adm!n321`

**Click:** `Sign in`

---

### Step 2: Create New Job 

**From Dashboard:**

**Click:** `New Item` (left sidebar)

**Enter name:** `parameterized-job`

**⚠️ Must be exact!**

**Select:** `Freestyle project`

**Click:** `OK`

**Expected:** Job configuration page opens

---

### Step 3: Enable Parameterized Build 

**In job configuration:**

**Find:** `General` section (top of page)

**Check box:** `This project is parameterized` 

**What happens:**
```
Without checkbox:
- "Build Now" button
- No user inputs
- Fixed behavior

With checkbox:
- "Build with Parameters" button
- User can provide inputs
- Dynamic behavior 
```

---

### Step 4: Add String Parameter 

**String Parameter = Text input field**

---

#### Add Parameter

**Click:** `Add Parameter` dropdown

**Select:** `String Parameter`

---

#### Configure String Parameter

**Name:**
```
Name: Stage
```

**Case sensitive!** Must be: `Stage` (capital S)

**Why case matters:**
```
In shell script: $Stage
Must match exactly!
$Stage ✅
$stage ❌ (won't work)
```

---

**Default Value:**
```
Default value: Build
```

**What default means:**
```
If user doesn't change it:
Stage = "Build"

If user changes it:
Stage = whatever they type

Like pre-filled form! 
```

---

**Description (Optional but helpful):**
```
Description: Build stage (e.g., Build, Test, Deploy)
```

**Helps users understand what to enter**

---

### Understanding String Parameters

```
User Interface:
┌─────────────────────────────┐
│ Stage: [Build            ] │ ← Text input
└─────────────────────────────┘

User can type:
- Build
- Test
- Deploy
- Anything!

In job: $Stage = user input
```

---

### Step 5: Add Choice Parameter 

**Choice Parameter = Dropdown menu**

---

#### Add Parameter

**Click:** `Add Parameter` dropdown again

**Select:** `Choice Parameter`

---

#### Configure Choice Parameter

**Name:**
```
Name: env
```

**⚠️ Lowercase!** Must be: `env` (not ENV)

---

**Choices:**

**Type each choice on separate line:**

```
Development
Staging
Production
```

**⚠️ CRITICAL:** One per line!

```
✅ Correct:
Development
Staging
Production

❌ Wrong:
Development, Staging, Production
```

---

**Description (Optional):**
```
Description: Target environment for deployment
```

---

### Understanding Choice Parameters

```
User Interface:
┌─────────────────────────────┐
│ env: [Development      ▼]  │ ← Dropdown
└─────────────────────────────┘

Options when clicked:
- Development
- Staging
- Production

User selects one
First option is default (Development)
```

---

### Why Choice vs String?

```
Use String when:
✅ Open-ended input
✅ Unique each time
Example: Version number "1.2.3"

Use Choice when:
✅ Fixed options
✅ No typos allowed
Example: Environment selection

Choice = Less error-prone! ✅
```

---

### Step 6: Add Build Step 

**Build Steps = What job does**

---

#### Add Shell Command

**Scroll down to:** `Build Steps` section

**Click:** `Add build step` dropdown

**Select:** `Execute shell`

**Why Execute shell:**
```
Runs bash commands
Can use parameters
Simple for testing
Perfect for this task! ✅
```

---

#### Write Shell Script

**In the command box, type:**

```bash
echo "The current stage is: $Stage"
echo "The environment is: $env"
```

**⚠️ Copy exactly!**

---

### Understanding the Script 🔍

```bash
echo "The current stage is: $Stage"
echo "The environment is: $env"
```

**Line by line:**

---

#### Line 1: Echo Stage

```bash
echo "The current stage is: $Stage"
```

**What it does:**
```
echo = Print to console
$Stage = Value of Stage parameter

If Stage = "Build":
Prints: "The current stage is: Build"
```

---

#### Line 2: Echo Environment

```bash
echo "The environment is: $env"
```

**What it does:**
```
echo = Print to console
$env = Value of env parameter

If env = "Development":
Prints: "The environment is: Development"
```

---

### Variable Usage

```
In Parameters:
Name: Stage  → Defines variable

In Shell Script:
$Stage       → Uses variable value

Flow:
User enters: "Build"
    ↓
Parameter: Stage = "Build"
    ↓
Script: $Stage
    ↓
Output: "Build"
```

---

### Step 7: Save Job Configuration 💾

**Scroll to bottom**

**Click:** `Save`

**Expected:** Returns to job page

**Notice:**
```
Instead of "Build Now"
Shows: "Build with Parameters" ✅

This confirms parameters configured!
```

---

## 🚀 Running the Job

### Step 8: Build with Parameters ▶️

**On job page:**

**Click:** `Build with Parameters` (left sidebar)

**Expected:** Form with parameter inputs

---

### Step 9: Set Parameter Values 📝

**You'll see two inputs:**

---

#### Stage Parameter

```
Stage: [Build            ]
```

**Leave as:** `Build` (default value)

**Or change to:** Test, Deploy, etc.

---

#### env Parameter

```
env: [Development      ▼]
```

**Select:** `Development`

**⚠️ Task requires Development!**

---

### Step 10: Start Build 🎬

**Click:** `Build` button (bottom of form)

**What happens:**
```
1. Jenkins reads parameters
2. Stage = "Build"
3. env = "Development"
4. Runs shell script with these values
5. Displays output
```

---

### Step 11: Monitor Build Progress 👀

**Build appears in Build History**

**Shows:**
```
#1 (build number)
[Running] then [Success/Failure]
```

**Wait for:**
- Running → Success (green) ✅
- Usually takes 1-2 seconds

---

### Step 12: View Console Output 📊

**Click:** Build number (#1)

**Click:** `Console Output`

**Expected output:**
```
Started by user admin
Building in workspace /var/lib/jenkins/workspace/parameterized-job
[parameterized-job] $ /bin/sh -xe /tmp/jenkins...

+ echo 'The current stage is: Build'
The current stage is: Build

+ echo 'The environment is: Development'
The environment is: Development

Finished: SUCCESS
```

---

### Understanding Console Output

**Look for:**

✅ **Your echo statements:**
```
The current stage is: Build
The environment is: Development
```

✅ **Finished: SUCCESS**

❌ **If you see errors:**
```
$Stage: command not found
→ Wrong parameter name
→ Check spelling
```

---

## ✅ Verification

### Test 1: Parameters Visible 🧪

**Checklist:**
- [ ] Job page shows "Build with Parameters"
- [ ] Not "Build Now"
- [ ] Form shows Stage input field
- [ ] Form shows env dropdown

---

### Test 2: Build Succeeds ✅

**Check:**
- [ ] Build completes
- [ ] Green checkmark in history
- [ ] Console shows "SUCCESS"

---

### Test 3: Correct Output 📝

**Console must show:**
- [ ] "The current stage is: Build"
- [ ] "The environment is: Development"
- [ ] Both lines match parameters entered

---

### Test 4: Try Different Values 🔄

**Build again with:**

**Stage:** `Test`

**env:** `Staging`

**Expected console output:**
```
The current stage is: Test
The environment is: Staging
```

**Shows parameters working dynamically!** ✅

---

## 📊 Complete Workflow

```
1. Login to Jenkins
   ↓
2. Create New Item
   ↓
3. Name: parameterized-job
   ↓
4. Select Freestyle project
   ↓
5. Enable "This project is parameterized"
   ↓
6. Add String Parameter
   ↓
7. Name: Stage, Default: Build
   ↓
8. Add Choice Parameter
   ↓
9. Name: env
   ↓
10. Choices: Development, Staging, Production
   ↓
11. Add Execute shell build step
   ↓
12. Echo both parameters
   ↓
13. Save job
   ↓
14. Build with Parameters
   ↓
15. Stage: Build, env: Development
   ↓
16. Click Build
   ↓
17. View Console Output
   ↓
18. Verify output correct
   ↓
✅ Parameterized job working!
```

---

## 🔗 Common Parameter Patterns

### Pattern 1: Version Deployment

```
String: VERSION (e.g., "1.2.3")
Choice: ENVIRONMENT (Dev/Stage/Prod)

Use: Deploy version X to environment Y
```

---

### Pattern 2: Branch Selection

```
String: BRANCH (e.g., "main", "develop")
Boolean: RUN_TESTS (true/false)

Use: Build branch with optional testing
```

---

### Pattern 3: Server Operations

```
Choice: SERVER (web01/web02/web03)
Choice: ACTION (start/stop/restart)

Use: Control specific servers
```

---

## 🛠️ Troubleshooting

### Issue: Don't see "Build with Parameters"

**Still shows "Build Now"**

**Cause:** Parameters not configured

**Fix:**
1. Click "Configure"
2. Check "This project is parameterized"
3. Add at least one parameter
4. Save

---

### Issue: $Stage shows as literal text

**Console shows:**
```
The current stage is: $Stage
```

**Cause:** Wrong quotes or escaping

**Fix:**
```bash
# ✅ Use double quotes
echo "The current stage is: $Stage"

# ❌ Single quotes don't expand variables
echo 'The current stage is: $Stage'
```

---

### Issue: Choice parameter shows wrong options

**Missing options in dropdown**

**Cause:** Choices not on separate lines

**Fix:**
```
✅ Correct format:
Development
Staging
Production

❌ Wrong format:
Development, Staging, Production
```

---

### Issue: Variable not found

**Error:** `$Stage: command not found`

**Cause:** Parameter name mismatch

**Check:**
```
Parameter name: Stage  ← Must match
Script usage: $Stage   ← Exactly!

Case sensitive!
```

---

## 💡 Best Practices

### 1. Use Descriptive Parameter Names

```
✅ Good - clear purpose:
BRANCH_NAME
ENVIRONMENT
VERSION_NUMBER

❌ Bad - unclear:
var1
input
x
```

---

### 2. Provide Default Values

```
✅ Good - has default:
Stage = "Build"
User can use as-is or change

❌ Bad - empty default:
Stage = ""
User must always fill in
```

---

### 3. Add Descriptions

```
✅ Good - explains purpose:
Description: "Target environment (Dev/Stage/Prod)"

❌ Bad - no description:
(empty)
Users guess what to enter
```

---

### 4. Use Choice for Fixed Options

```
✅ Good - prevent typos:
Choice: [Development, Staging, Production]

❌ Bad - allow typos:
String: (user types "Developement" ← typo!)
```

---

## 🎯 Real-World Use Cases

### Use Case 1: Multi-Environment Deployment

```
Parameters:
- VERSION (String)
- ENVIRONMENT (Choice: dev/staging/prod)
- ROLLBACK (Boolean)

Job:
Deploy version X to environment Y
Optionally rollback if issues
```

---

### Use Case 2: Automated Testing

```
Parameters:
- TEST_SUITE (Choice: smoke/regression/full)
- BROWSER (Choice: chrome/firefox/safari)
- PARALLEL (Boolean)

Job:
Run test suite in browser
Parallel or sequential
```

---

### Use Case 3: Database Operations

```
Parameters:
- DATABASE (Choice: users/orders/products)
- ACTION (Choice: backup/restore/migrate)
- TARGET_ENV (Choice: dev/staging)

Job:
Perform action on database
In specified environment
```

---

## 🎯 Key Takeaways

1. **Parameters** = User inputs 📝
2. **String** = Free text ✍️
3. **Choice** = Dropdown menu 📋
4. **Default values** help users 💡
5. **$ParameterName** accesses value 🔄
6. **Build with Parameters** vs Build Now 🎛️
7. **One job** for multiple scenarios ✅
8. **Console output** shows values 📊
9. **Less jobs** = easier maintenance 🎯
10. **More flexible** than hard-coding 🚀

---

**Day 72 Complete!** 🎉✨

**Remember:** Parameters make jobs flexible - instead of creating separate jobs for dev, staging, and production, create one parameterized job and select the environment at build time!