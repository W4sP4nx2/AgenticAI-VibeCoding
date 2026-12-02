# Practical Context Engineering Lab - Working With AI Agents on Real Problems

**📅 Date & Time:** November 30, 2026 at 15:45 (3:45 PM UTC)  
**👨‍🏫 Presenter:** Ekoko Clesh  
**🎯 Session Type:** Hands-On Lab - Live Problem Solving  
**⏱️ Duration:** 1 hour 19 minutes

---

## Overview

A live, practical session where participants work through a real coding problem using the Task Manager demo application. The session demonstrates how to investigate a bug, write clear instructions for an AI coding agent, and review the results. Participants learn to describe tasks using the four-part framework: goal, context, constraint, and completion criteria.

---

## Setup Requirements

✓ GitHub repository cloned locally  
✓ Python 3 installed  
✓ pytest module installed (`pip install pytest` or `pip3 install pytest`)  
✓ Task Manager demo folder accessible  
✓ Terminal/Command line access

---

## The Problem

**Current Behavior:** The application accepts task titles containing only whitespace (spaces)

**Expected Behavior:** Task titles must be meaningful; titles with only spaces should be rejected

**Root Cause:** The `validate_title()` function doesn't strip whitespace before validation

**Example:** A title like `"   "` (three spaces) is accepted as valid, but after storing it becomes an empty string

---

## Understanding the Code Structure

### **Three Key Files**

1. **services.py** - Business Logic
   - `create_task(title, owner_email)` - Creates new task
   - Calls `validate_title()` and validates email
   - Raises errors if validation fails

2. **validator.py** - Input Validation
   - `validate_title(title)` - Checks if title is valid
   - `validate_email(email)` - Checks email format
   - **Issue:** validate_title doesn't handle whitespace-only strings

3. **test_services.py** - Test Suite
   - Tests task creation
   - Verifies validation works
   - **Missing:** Test for whitespace-only titles

### **Data Flow**

```
Input (title, email)
    ↓
validate_title() - Checks if NOT empty string
    ↓
validate_email() - Checks email format
    ↓
strip() - Removes whitespace
    ↓
Store in task list
```

---

## The Bug: Python String Behavior

### **Key Insight: Empty vs. Whitespace Strings**

```python
empty_string = ""       # False when converted to boolean
space_string = "   "    # True when converted to boolean
                        # (space is a character)
```

### **What Happens**

```python
title = "   "           # Three spaces
if not title:           # False! (spaces = truthy string)
    raise Error()       # This doesn't execute
    
title = title.strip()   # Removes spaces → ""
# Now title is empty, but validation already passed!
```

### **The Problem**

1. Function checks: `if not title:` → Passes (spaces are truthy)
2. Function stores whitespace
3. Later, `.strip()` removes spaces → Empty title stored
4. Application has meaningless empty tasks

---

## The Four-Part Task Framework

### **Part 1: Goal - What Should Change?**

```
Reject task titles that contain only whitespace
```

Clear, specific, measurable objective

### **Part 2: Context - Which Files Matter?**

```
- services.py: create_task() function validates title
- validator.py: validate_title() function needs update
- test_services.py: Existing tests to maintain
- Current tests: Check empty title, check valid title
- Missing tests: Check whitespace-only title
```

Identifies what needs to be understood before making changes

### **Part 3: Constraint - What Must Stay Unchanged?**

```
- Keep Task model unchanged
- Keep existing error messages
- Follow current test style
- Don't make unrelated changes
- No new dependencies
```

Preserves project integrity and consistency

### **Part 4: Done When - What Evidence Shows Completion?**

```
✓ New test: create_task("   ", "test@gmail.com") 
  raises ValueError
✓ Existing tests still pass
✓ All tests in test_services.py pass
✓ Implementation uses only existing code patterns
```

Clear, verifiable success criteria

---

## Writing the Task Brief

### **Complete Example Task**

```markdown
# Task: Reject Whitespace-Only Task Titles

## Goal
Reject task titles that contain only whitespace

## Context
- services.py: create_task() calls validate_title()
- validator.py: validate_title() function (needs fixing)
- test_services.py: Contains existing tests
- Current behavior: Whitespace-only titles are accepted
- Required behavior: These should raise ValueError

## Constraint
- Keep Task model and error messages unchanged
- Follow existing test patterns
- Don't modify unrelated files
- No new dependencies
- All existing tests must pass

## Done When
- New test: create_task("   ", "test@gmail.com") raises ValueError
- All existing tests pass
- Implementation is minimal and clear
- No unrelated changes
```

---

## The AI Agent Process

### **Step 1: Explain Plan First**

**Task Brief to AI:**
```
Before modifying any files, explain:
1. How title validation currently works
2. What change is needed
3. Which functions to modify
4. How you'll test the fix
```

**Agent Response:**
```
Plan:
1. Inspect task service, validator, and existing tests
2. Add test for whitespace-only titles
3. Modify validate_title() to strip whitespace before checking
4. Run all tests to verify
```

### **Step 2: Review Plan**

✓ Does plan respect constraints?  
✓ Are changes minimal and focused?  
✓ Will tests verify the fix?  
✓ Approve or ask for revision

### **Step 3: Implement**

Agent modifies files based on approved plan

### **Step 4: Review Changes**

**What Changed:**
- `validator.py`: Updated `validate_title()` to use `.strip()`
- `test_services.py`: Added test for whitespace-only title
- No other files modified
- Error messages unchanged

**Before:**
```python
def validate_title(title):
    return bool(title)  # Only checks if non-empty
```

**After:**
```python
def validate_title(title):
    return bool(title.strip())  # Strip whitespace before checking
```

### **Step 5: Verify Tests Pass**

```
✓ New test for whitespace-only title: PASS
✓ Existing test for empty title: PASS
✓ Existing test for valid title: PASS
✓ All tests: PASS
```

---

## Why This Process Matters

### **Without Clear Context**

```
Vague Task: "Fix title validation"
↓
Agent guesses what's broken
↓
May change unrelated files
↓
May break existing functionality
↓
May introduce new bugs
```

### **With Clear Context**

```
Clear Task Brief (goal, context, constraint, done when)
↓
Agent understands exactly what's needed
↓
Agent plans first (you approve)
↓
Changes are minimal and focused
↓
Tests verify the fix
↓
Human reviews actual changes
```

---

## Key Lessons from Lab

### **1. Understand Code First**

- Read the files before writing task brief
- Know how validation works
- Understand data flow
- Identify where changes belong

### **2. Test to Understand**

- Remove code and see what breaks
- Change parameters and observe behavior
- Run tests to verify assumptions
- Experiment safely

### **3. Write Clear Instructions**

- Goal: What should change
- Context: Which files and why
- Constraint: What must stay the same
- Done When: How to verify success

### **4. Trust But Verify**

- Let agent propose plan first
- Review before implementation
- Check that changes are minimal
- Verify tests pass
- Inspect actual code changed

### **5. Test Coverage Matters**

- Original tests: Empty title, valid title
- Missing test: Whitespace-only title
- Good test suites catch edge cases
- Write tests first, then implementation

---

## Practical Workflow (Demonstrated)

**Phase 1: Setup** (5 minutes)
- Clone repository
- Navigate to Task Manager demo
- Run pytest to verify everything works

**Phase 2: Understand** (20 minutes)
- Read services.py, validator.py, test_services.py
- Modify code and re-run tests
- Understand what breaks when
- Know how the system works

**Phase 3: Plan** (5 minutes)
- Write task brief with 4 parts
- Include goal, context, constraint, done when
- Be specific and measurable

**Phase 4: Execute** (5 minutes)
- Provide task brief to AI agent
- Get plan explanation first
- Approve before implementation
- Review actual changes

**Phase 5: Verify** (5 minutes)
- Run tests
- Confirm all tests pass
- Check only necessary files changed
- Review code quality

---

## Common Mistakes to Avoid

❌ **Too Vague:** "Fix validation"  
✓ **Specific:** "Make validate_title() reject whitespace-only strings"

❌ **Unclear Context:** "It doesn't work"  
✓ **Clear Context:** "Current code at line X, calls function Y, needs to strip whitespace"

❌ **No Constraints:** Let agent do anything  
✓ **Clear Constraints:** "Keep error messages unchanged, follow test patterns"

❌ **Vague Success:** "Make it better"  
✓ **Clear Done When:** "New test passes, existing tests pass, only validate_title() changes"

❌ **Skip Planning:** Ask for implementation immediately  
✓ **Plan First:** Get explanation before code changes

---

## Real-World Application

This same process applies to:
- **Adding features** - Clear goal, identify files, define constraints
- **Fixing bugs** - Explain current behavior, desired behavior, success criteria
- **Refactoring** - Define what must stay the same, what improves
- **Optimization** - Specify performance goal, constraints, verification method

---

## Tools Used

- **Git:** Version control, see what changed
- **pytest:** Run tests, verify behavior
- **Terminal:** Navigate, run commands
- **Text Editor/IDE:** Read and understand code
- **AI Agent (Copilot/Codex):** Generate code based on instructions

---

## Session Outcomes

By end of lab, participants can:

✓ Read and understand existing code  
✓ Identify where bugs exist  
✓ Write clear task briefs with 4 parts  
✓ Provide context to AI agents  
✓ Review AI-generated code  
✓ Verify tests pass  
✓ Understand practical AI-assisted workflow

---

## Summary Workflow

**Remember This Order:**

```
Understand Code
    ↓
Write Task Brief (goal, context, constraint, done when)
    ↓
Get Plan from AI Agent
    ↓
Review and Approve Plan
    ↓
AI Agent Implements
    ↓
Review Actual Changes
    ↓
Run Tests
    ↓
Deploy
```

---

## Next Steps

1. **For Your Own Code:**
   - Identify a bug or feature
   - Understand how it works
   - Write a 4-part task brief
   - Give to AI agent with plan-first request

2. **For Your Team:**
   - Share this framework
   - Use for all AI-assisted work
   - Document your project structure
   - Create reusable task templates

3. **For Continuous Learning:**
   - Try different types of tasks
   - Note what works well
   - Refine instructions over time
   - Build task brief templates for your domain

---

**Session Closing:**

The key to working effectively with AI coding agents is understanding your code first, then communicating clearly what needs to change, with constraints, and how to verify success. The clearer your instructions, the better the results.

