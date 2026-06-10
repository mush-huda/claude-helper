---
name: tickets-from-plan
description: >-
  Decompose a plan file into discrete, agent-consumable ticket files.
  Use after /plan-with-me produces a plan, or whenever a plan.md exists and needs
  to be broken into implementation tasks. Trigger on "create tickets from plan",
  "break plan into tickets", "tickets from plan", "generate tickets", or any request
  to turn a plan into actionable tasks for agents.
argument-hint: "[path to plan.md — omit to auto-detect most recent]"
---

# tickets-from-plan

Decompose a `plan.md` into vertically sliced, agent-consumable ticket files written alongside the plan.

## Step 1: Resolve the plan file

If an argument was provided, use that path as the plan file.

If no argument was provided, find the most recently modified `plan.md` under `./plans/*/plan.md` and use that. Tell the user which file you found before proceeding.

## Step 2: Read and understand the plan

Read the plan file in full. Focus on:
- **Approach** — the ordered implementation steps
- **Files to Change** — the file paths and what changes are needed
- **Verification** — how the overall solution is tested
- **Out of Scope** — do not create tickets for excluded items

## Step 3: Decompose into vertically sliced tickets

Apply **vertical slicing**: each ticket must deliver one thin, testable end-to-end path — not a horizontal layer (e.g. not "all DB changes", not "all service changes"). A ticket is complete when a user can run or test the slice it introduces without waiting for a later ticket.

Rules:
- Each ticket is self-contained: an agent picking it up must be able to act on it without reading other tickets
- Tickets are ordered by dependency — no ticket should appear before a ticket it depends on
- Prefer fewer, meatier tickets over many tiny ones; but never bundle unrelated concerns into one ticket
- Assign sequential zero-padded IDs: `ticket-01`, `ticket-02`, etc.

## Step 4: Determine dependencies and metadata per ticket

For each ticket, determine:

- **`dependentOn`**: list of ticket IDs that must be completed before this one. Empty list if none.
- **`size`**: `S` (a few focused changes), `M` (moderate scope, multiple files), `L` (large or uncertain scope)
- **`humanInTheLoop`**: `true` if the ticket involves any of:
  - Destructive operations (DB migrations, deletes, drops)
  - External side effects (emails, push notifications, production deploys)
  - Ambiguous requirements that need a human decision
  - Secrets, credentials, or access configuration
  Otherwise `false`.

## Step 5: Propose breakdown for approval

Before writing any files, present the proposed ticket breakdown as a table:

| Ticket    | Title | Size | HIL    | Depends on |
|-----------|-------|------|--------|------------|
| ticket-01 | ...   | S    | No     | —          |
| ticket-02 | ...   | M    | Yes    | ticket-01  |

Then ask:

> "Does this breakdown look right? You can ask me to merge, split, reorder, or rename tickets before I write any files."

Wait for explicit approval ("looks good", "yes", "go ahead") or adjustments. Apply any requested changes to the proposed breakdown and re-show the table. Repeat until the user approves. Only then proceed to Step 6.

## Step 6: Write ticket files

Write each ticket to the **same directory as the plan file**, named `ticket-<NN>-<short-slug>.md`.

Example: if the plan is at `./plans/my-feature/plan.md`, tickets go to `./plans/my-feature/ticket-01-<slug>.md`.

Each ticket uses this format:

```markdown
---
id: ticket-<NN>
title: <short imperative title>
size: S | M | L
humanInTheLoop: true | false
dependentOn: []  # list ticket IDs this depends on, e.g. [ticket-01, ticket-02]
---

## Context
[Why this ticket exists — which part of the plan it covers and what problem it solves]

## Task
[What to do — written imperatively and concretely, enough for an agent to act without reading the plan]

## Acceptance Criteria
- [ ] [concrete, checkable outcome]
- [ ] [concrete, checkable outcome]

## Files (hints — verify paths still exist before acting)
- `path/to/file.java` — what changes are needed here

## Verification
[How to test that this slice works end-to-end]
```

## Step 7: Confirm

After writing all tickets, print a summary table:

| Ticket    | Title | Size | HIL    | Depends on |
|-----------|-------|------|--------|------------|
| ticket-01 | ...   | S    | No     | —          |
| ticket-02 | ...   | M    | Yes    | ticket-01  |


Tell the user the directory where tickets were written and confirm they are ready for agent pick-up.
