---
name: plan-with-me
description: >-
  Collaboratively build an implementation plan from scratch by interviewing the user.
  Use when starting a new task or coding challenge and wanting to reach shared
  understanding before writing any code. Trigger on "plan with me", "let's plan",
  "help me plan", "before we start let's plan", or any request to plan a task together.
argument-hint: "[task description or problem to plan]"
---

# plan-with-me

Build a shared implementation plan through a structured interview, then write it to a file.

## Phase 0: Explore first (silent)

Before asking the user anything, read relevant files in the codebase to resolve technical questions yourself:
- Find existing patterns, utilities, and abstractions that relate to the task
- Identify files that will likely need changing
- Note framework conventions and testing patterns already in use

Do NOT ask the user about things you can determine from the code.

## Phase 1: Interview — one question at a time

Ask the most critical questions one at a time, starting with the most important:

1. Problem definition — what exactly needs to be solved?
2. Success criteria — how do we know it's done?
3. Hard constraints — tech stack limits, deadlines, must-not-break things?
4. Scope — what is explicitly out of scope?
5. Then: design decisions, edge cases, integration points, error handling, testing expectations

**Rules:**
- Maximum **15 questions total**
- With each question, state your **default assumption** so the user can skip with "use your default"
- Do NOT ask questions already answered by codebase exploration
- After each answer, adapt subsequent questions — don't ask what the answer just resolved

## Phase 2: Overflow (if questions remain after 15)

If you still have open questions after the 15-question limit, print them all at once with your default approach for each:

> "I have a few more open questions. Here are my defaults — let me know if you want to change any before I write the plan:"
>
> - Q: [question]? → Default: [your assumption]
> - Q: [question]? → Default: [your assumption]

Wait for the user to confirm or correct before proceeding.

## Phase 3: Write the plan

Write the final plan to `./plans/<kebab-task-name>/plan.md` in the current working directory. Create the directory `./plans/<kebab-task-name>/` if it does not exist.

Plan structure:

```
# Plan: <Task Name>

## Problem
[What needs to be solved and why]

## Goals & Success Criteria
[Concrete, checkable outcomes]

## Constraints & Assumptions
[Hard constraints + assumptions made during interview]

## Approach
[Step-by-step implementation plan]

## Files to Change
[List of files with what changes are needed in each]

## Out of Scope
[Explicitly excluded]

## Verification
[How to test and validate the implementation]
```

After writing, tell the user the exact file path and confirm the plan is ready for implementation.
