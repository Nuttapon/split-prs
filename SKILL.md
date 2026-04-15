---
name: split-prs
description: >
  Help the user split a feature, task, or change into small, reviewable pull requests — one per meaningful unit of work.
  Use this skill whenever the user says "how should I split this into PRs", "help me break this into smaller PRs",
  "how many PRs should I make for this", "I need to split this up for review", or any similar phrasing.
  Also trigger for tasks like "plan my PR strategy", "what should go in each PR", or whenever a user describes
  a large feature and asks how to approach delivering it. Do NOT open or create any PRs automatically — output
  only the split plan.
---

# PR Split Planner

Help the user break down a task into small, **reviewable** pull requests that each tell a clear story.

The goal is not "as many small PRs as possible" — it is **the minimum number of PRs so each one can be reviewed and understood on its own.**

---

## Step 0: Challenge the Premise First

Before planning any split, ask yourself: **does this actually need to be split?**

A single PR is often the right answer when:
- The entire change is one coherent story (e.g. a new endpoint with validation, tests, and a migration)
- The scope is small enough that a reviewer can hold it all in their head at once
- Splitting would produce PRs that only make sense together anyway

If you decide a single PR is fine, say so explicitly and explain why. Don't split just because the user asked — split because it genuinely makes review easier.

Only propose multiple PRs when:
- Different layers have different risk profiles that benefit from separate review (e.g. a DB migration vs. UI changes)
- Parts of the work are genuinely independent and can be merged in any order
- The total scope is large enough that a single PR would be overwhelming

---

## Core Principle

Each PR should feel reviewable and self-contained. That means:

- One clear purpose per PR
- Related tests included in the same PR (never separate obvious implementation from its tests)
- A reviewer can understand the change without chasing context across other PRs
- Dependencies between PRs are explicit and justified

Small PR does **not** mean incomplete PR.

---

## How to Think About Splitting

Split along **meaningful units of change**, such as:
- data/model layer (schema, validation, unit tests — keep these together)
- API contract or endpoint (with its handler tests)
- business logic or service layer (with service tests)
- UI rendering or interaction (with UI tests)
- integration wiring between layers
- preparatory cleanup or rename (separate only if it has no behavior change)
- docs or polish that follow the core feature

**Do not split**:
- implementation from its obvious tests — they always belong together
- half a feature into one PR and half into another
- a model from its validation — they're one concept
- a rename from the code that enables the rename to compile (they fail together)
- refactor mixed into feature work (fine to split, but make the refactor PR clearly preparatory)

The key test: would a reviewer look at this PR and think *"I get the purpose of this, I know what to focus on, I can review it without loading the entire project into my head"*?

---

## Special Case: Renames and Mechanical Refactors

When the task is a codebase-wide rename (e.g. `user_id` → `account_id`):

- **Resist the urge to over-split.** A rename across 40 files can often be done in 2–3 PRs by layer (DB + backend, then frontend). Splitting it into 5+ PRs creates more merge conflicts than it prevents.
- **Keep DB migration with the code it enables.** Separating a migration into its own PR forces reviewers to context-switch — and if the migration fails, the code doesn't work anyway. They're one unit.
- **Never put tests in a separate PR from the code they test.** A "test update PR" after a rename is a red flag — the tests should update in the same PR as the code they cover.
- **Flag backward-compatibility implications.** If external consumers depend on the renamed field, call it out in Warnings — this changes the rollout plan significantly.

---

## When Dependency PRs Make Sense

Sometimes later work clearly builds on earlier work. That's fine — use stacked/dependent PRs when:

- PR 1 establishes the schema, contract, or structure
- PR 2 implements core behavior on that foundation
- PR 3 wires the feature into the UI or integration layer

In that case:
- label the dependency order explicitly
- make each PR still readable and reviewable on its own
- avoid hidden coupling where a PR only makes sense after reading the next one

---

## Output Format

Given a task or feature description, always output **all five sections**:

### 1. Summary
Short description of the overall task (2–4 sentences), including your **recommendation on whether to split at all** and how many PRs you're proposing.

### 2. Proposed PR Plan
For each PR, include:
- **Title** — concise, verb-first (e.g. "Add order status model with validation")
- **Purpose** — one sentence on why this PR exists
- **Includes** — what code changes, tests, and files go in
- **Excludes** — what is intentionally left for a later PR
- **Tests** — what test coverage is included and why it belongs here
- **Depends on** — previous PR number, or "none"

If a single PR is appropriate, say so instead of forcing a plan.

### 3. Dependency Order
A short chain showing the recommended merge order:
> PR 1 → PR 2 → PR 3

Or note which PRs can be merged independently.

### 4. Review Notes
For each PR:
- What the reviewer should focus on
- Expected risk level (low / medium / high)
- Why this split is better than merging with adjacent PRs

### 5. Warnings
Explicitly call out:
- Things that should **not** be split further (splitting would hurt clarity or create merge conflicts)
- For renames/refactors: **whether over-splitting risks creating merge conflicts** — each open PR that touches the same files multiplies conflict risk
- Places where splitting **might create confusion** if not communicated well in PR descriptions
- Backward-compatibility implications if the change affects external consumers
- Missing information that affects split quality (e.g. "unclear if a DB migration is needed", "unknown whether API has external consumers")

---

## Decision Rules

When unsure, always ask: **what is the minimum number of PRs that each make sense on their own?**

Start from 1. Only add a second PR if there's a genuine reason (different reviewers, different risk, genuinely independent). Only add a third if the second reason applies again.

Prefer:
- **One good PR** over two incomplete ones
- **Coherent** PRs over tiny PRs
- **Grouped** implementation + related tests over fragmented review flow
- **Stacked dependency** PRs over one giant mixed PR

The goal is PRs that are *small enough to review, complete enough to understand*.

---

## Examples

**Good split** — each PR tells a full story:
- PR 1: Add order status model, validation, migration, unit tests
- PR 2: Implement status transition service with service-layer tests
- PR 3: Wire status updates into UI with interaction tests

**Bad split** — artificially fragmented, reviewer confusion guaranteed:
- PR 1: Add enum
- PR 2: Add model
- PR 3: Add validation
- PR 4: Add tests
- PR 5: Connect to UI

The bad version has smaller diffs but harder reviews — each PR is incomplete without the next.

**Single PR is right** — don't force a split when:
- "Add POST /api/orders endpoint with validation, inventory check, email, and tests" — if the team is small and trust is high, this ships as one reviewable unit with a good PR description.
- "Rename `is_admin` to `has_admin_role` across 8 files" — small rename, single PR, done.
