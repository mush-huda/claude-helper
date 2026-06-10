---
name: debug
description: >-
  Debug a build failure, test failure, or runtime error. Trigger on "debug this",
  "fix this error", "why is this failing", or when the user pastes a
  stack trace or error message.
---

## Step 1: Get the error
- Ask for the exact error message or stack trace if not already provided.
- Do NOT guess root causes before seeing the actual error.

## Step 2: Explore
- Read project files to determine: language, build tool, and framework version. 
- Ask the user if you cannot find in the project files.

## Step 3: Diagnose
- Identify the root cause.
- Use existing mcp if needed.

### Step 4: Propose fix
- State your diagnosis and which file(s) need to change.
- Wait for the user to confirm before making any edits.

## Step 5: Fix and verify
- Apply the fix. Run the build or relevant tests to confirm the error is gone.
- If new errors appear, repeat from Step 3.
