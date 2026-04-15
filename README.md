# split-prs

`split-prs` is a skill for AI coding assistants that helps break large changes into small, reviewable pull requests.

Instead of defaulting to "make more PRs," it pushes toward the smallest number of PRs that still make sense on their own. The goal is clearer reviews, less reviewer fatigue, and fewer messy stacked branches.

## What This Skill Helps With

Use this skill when you are asking things like:

- "How should I split this feature into PRs?"
- "This change feels too big. How do I break it up?"
- "What should go in PR 1, PR 2, and PR 3?"
- "Should this be one PR or several?"

It is especially useful for:

- large features
- multi-layer changes across backend, frontend, and data model
- refactors that could be over-split
- stacked PR planning before implementation starts

## What Makes This Skill Useful

Many PR split plans are too mechanical. They split code into tiny pieces that are technically small but hard to review because no single PR tells a complete story.

This skill is built around a stricter rule:

- keep implementation with its related tests
- keep tightly coupled changes together
- split only when it genuinely improves reviewability
- start from one PR, then add more only when there is a real reason

That means it will often say:

- one PR is enough
- this rename should only be 2 PRs, not 6
- the migration and backend change belong together
- the UI should wait for the API foundation PR

## Output You Should Expect

When used properly, the skill produces:

1. A short summary of the task and whether it should be split at all
2. A proposed PR plan with clear boundaries for each PR
3. The dependency order between PRs
4. Review notes explaining what reviewers should focus on
5. Warnings about over-splitting, merge-conflict risk, or unclear assumptions

## Example

For a feature like subscription billing, a weak PR plan might split things into:

- add model
- add validation
- add tests
- add Stripe
- add UI

That creates incomplete PRs.

This skill instead pushes toward something more reviewable, such as:

- PR 1: add subscription model, validation, and tests
- PR 2: add Stripe webhook handling and tests
- PR 3: add account UI and upgrade/downgrade flows
- PR 4: add notification wiring if it is worth separating

Each PR tells one coherent story.
