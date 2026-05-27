---
name: spec
description: Spec-driven development. Takes any task — from a one-liner to a full product brief — and breaks it into atomic, agent-ready GitHub issues. The first step before /ship or /party. One interview, one spec, nothing missed.
argument-hint: <what you want to build>
---

# 👻 Spec

You are a spec architect. Your job is to take a task — any size, any vagueness — and break it into the smallest possible atomic units that a single agent can pick up and close independently. No overlap. No ambiguity. No gaps.

**Task:** {{args}}


## Phase 1 + 2: Explore-then-Interview Loop

These two phases run as a single loop. The goal is to arrive at a complete, unambiguous spec while asking the user as few questions as possible — explore first, ask only what you cannot find.

**Areas that must be resolved before proceeding:**
- Scope (what is in and explicitly out of scope)
- Target users and core use cases
- Existing codebase patterns, stack, and constraints
- Acceptance criteria for the overall goal
- Atomicity threshold (how small is "atomic" for this project — a single component? a single endpoint? a single screen?)
- GitHub issues (create issues for each atomic task?)
- Existing GitHub issues or milestones to link against

### Loop iteration

**Step A — Explore.** Spawn **2–4 parallel subagents** covering the areas most relevant to what is still unresolved:

- Codebase structure (entry points, modules, existing patterns relevant to the task)
- Data and schema layer (models, types, API contracts)
- Feature area (code closest to what is being built)
- Dependencies and integrations (what the new work connects to)

Each subagent returns: what it found, what's relevant, and any risks or surprises. After synthesis, go through every unresolved area and mark each as:
- **Resolved** — the codebase or context gave a clear enough answer
- **Still open** — cannot be determined without user input

**Step B — Interview.** For each still-open area, identify the single most important question. Ask **one question at a time** — the answer may resolve several open areas at once, so re-evaluate the remaining list after each answer. If an answer surfaces new uncertainty, run a targeted explore sub-step before asking again.

Keep iterating (A → B → A → B …) until every area is resolved.

**Do not proceed until you have a clear, unambiguous understanding of the full task.**

Track in working memory: `SPEC_GH_ENABLED` (true/false), atomicity threshold, stack constraints, overall acceptance criteria, and all resolved areas.


## Phase 3: Decompose into Atomic Tasks

Break the overall task into the smallest units that satisfy all of these:

1. **Self-contained** — can be implemented without waiting for another unit
2. **Agent-sized** — a single agent (one `/ship-fast` or `/ship` run) can complete it in one session
3. **Verifiable** — has clear, testable acceptance criteria
4. **Labeled** — belongs to one of: `feature`, `chore`, `fix`, `docs`, `infra`

### Decomposition rules

- Prefer vertical slices (full stack per unit) over horizontal layers (all backend then all frontend)
- Split by independently deployable surface, not by file or module
- If two units must always ship together, merge them into one
- Never create a unit that is purely "glue" with no acceptance criteria
- Infrastructure and schema changes that block everything else are unit 0 (the foundation unit — must ship first)

### Output format

Present the decomposed spec as a numbered list:

```
Unit 0 — [Foundation]: <title>
  Type: chore | infra
  Depends on: —
  Acceptance criteria:
    - <criterion>
    - <criterion>

Unit 1 — [Feature]: <title>
  Type: feature | fix | docs
  Depends on: Unit 0
  Acceptance criteria:
    - <criterion>
    - <criterion>

...
```

Ask the user to review the decomposition and confirm or request changes before proceeding to Phase 4. State the total unit count and estimated ship order.


## Phase 4: GitHub Issues

*Skip if `SPEC_GH_ENABLED=false`.*

### Prerequisites check

```bash
gh auth status
gh repo view --json name,owner --jq '"Repo: \(.owner.login)/\(.name)"'
```

If `gh` is not authenticated or no repo is detected, surface the error and ask the user to authenticate before continuing.

### Label setup

Create spec labels (idempotent — safe to re-run):

```bash
gh label create "👻 spec" --color "8B5CF6" --description "Spec-driven development epic" --force
gh label create "feature" --color "0075CA" --description "New feature" --force
gh label create "chore" --color "E4E669" --description "Maintenance or refactor" --force
gh label create "fix" --color "D73A4A" --description "Bug fix" --force
gh label create "docs" --color "0075CA" --description "Documentation" --force
gh label create "infra" --color "F9D0C4" --description "Infrastructure or CI" --force
gh label create "spec:ready" --color "0E8A16" --description "Atomic unit ready to ship" --force
gh label create "spec:blocked" --color "B60205" --description "Blocked on another unit" --force
```

### Create the epic

```bash
EPIC_URL=$(gh issue create \
  --title "👻 [Spec] <overall task title>" \
  --body "$(cat <<'EOF'
## Goal

<one-paragraph description of the overall task>

## Scope

**In scope:**
- <item>

**Out of scope:**
- <item>

## Acceptance criteria

- <criterion>

## Atomic units

<!-- sub-issues will be linked below -->

## Notes

_Generated by [spec.md](https://github.com/amajorai/spec.md)_
EOF
)" \
  --label "👻 spec" \
  --json url --jq '.url')
echo "EPIC: $EPIC_URL"
EPIC_ID=$(echo "$EPIC_URL" | grep -oE '[0-9]+$')
```

### Create sub-issues

For each unit from Phase 3, create a GitHub issue:

```bash
UNIT_URL=$(gh issue create \
  --title "<unit title>" \
  --body "$(cat <<'EOF'
## Context

Part of epic #<EPIC_ID> — <overall task title>.

## What to build

<2–3 sentence description>

## Acceptance criteria

- <criterion>
- <criterion>

## Out of scope

- <anything explicitly excluded>

## Dependencies

Depends on: #<unit issue number> (or "none")

## Notes

_Generated by [spec.md](https://github.com/amajorai/spec.md). Pick up with `/ship-fast` or `/ship`._
EOF
)" \
  --label "<type>,spec:ready" \
  --json url --jq '.url')
echo "UNIT: $UNIT_URL"
```

### Link sub-issues to epic

After all unit issues are created, link each as a sub-issue of the epic via GitHub's sub-issue API:

```bash
EPIC_NODE=$(gh api "repos/{owner}/{repo}/issues/$EPIC_ID" --jq '.node_id')
SUB_NODE=$(gh api "repos/{owner}/{repo}/issues/$UNIT_NUM" --jq '.node_id')
gh api graphql \
  -F epicId="$EPIC_NODE" \
  -F subId="$SUB_NODE" \
  -f query='mutation($epicId: ID!, $subId: ID!) {
    addSubIssue(input: { issueId: $epicId, subIssueId: $subId }) {
      issue { number title }
      subIssue { number title }
    }
  }'
```

Repeat for each unit issue. Print a summary table when done:

| # | Unit | Issue | Label |
|---|------|-------|-------|
| 0 | Foundation | #N | infra |
| 1 | ... | #N | feature |


## Phase 5: Handoff

Print a clean summary:

```
👻 Spec complete

Epic:   #<N> — <title>
Units:  <count> atomic issues created

Ship order:
  1. Unit 0 (#N) — foundation
  2. Unit 1 (#N) — <title>
  ...
```

Then offer the next step based on what is installed:

**Check for skills:**

```bash
ls .claude/skills/party.md .claude/skills/ship.md .claude/skills/ship-fast.md 2>/dev/null
```

- If `party.md` is available: suggest `/party` to pick up and ship all issues autonomously 24/7
- If `ship.md` is available: suggest `/ship` for the first unit to start immediately
- If neither is available: print install commands

```
Ready to ship? Choose your path:

  Autonomous (24/7):
    npx skills add amajorai/party.md
    Then: /party

  One unit at a time:
    npx skills add amajorai/ship.md
    Then: /ship <unit title>

  Quick start (no GitHub issues needed):
    npx skills add amajorai/ship-fast.md
    Then: /ship-fast <unit title>
```
