---
name: git-merge
description: "Merge a source branch into the current branch with safety checks, explicit merge-direction confirmation, semantic conflict decisions, and post-merge validation. Use when user asks: git merge, merge branch, 合并分支, merge source into current branch."
argument-hint: "Source branch to merge into current branch, for example: feature/login-refactor"
user-invocable: true
disable-model-invocation: false
---

# Git Merge

Merge one source branch into the current branch safely, non-interactively, and with explicit human confirmation on critical decisions.

## When to Use
- User asks to merge one branch into the currently checked-out branch.
- User wants a controlled merge flow with conflict review.
- User needs merge verification and test validation before completion.

## Composed Workflow
Use this sequence as the canonical path:
1. `/git-merge-check <source>` for pre-merge safety gate.
2. `/git-merge <source>` for actual merge execution.
3. `/git-conflict-resolve` only when merge conflicts exist.
4. `/git-merge-verify quick|full` before push or PR.

## Inputs
- Required from user:
  - Source branch name to merge from.
- Derived from repository:
  - Current branch (merge target).
  - Remote default (`origin` unless user requests otherwise).

## Required Rules
- Use non-interactive Git commands only.
- Never merge directly into `main` or `master`.
- Working tree must be clean before any merge operation.
- Pull latest target branch updates before merge.
- Explicitly declare and confirm merge direction before execution.
- Do not auto-accept all conflicts.
- For every conflict, ask semantic intent and decide per file/hunk.
- Run post-merge validation and tests before declaring success.

## Procedure
1. Inspect repository state:
   - Run `git status --short`.
   - Run `git rev-parse --abbrev-ref HEAD` to resolve current branch (target).
2. Enforce protected target policy:
   - If current branch is `main` or `master`, stop immediately.
   - Ask user to checkout a non-protected target branch first.
3. Validate working tree cleanliness:
   - If `git status --short` is not empty, stop and ask user to commit/stash/discard changes.
4. Validate source branch input:
   - Ensure source branch is provided.
   - Verify it exists locally or remotely:
     - `git branch --list <source>`
     - `git branch -r --list origin/<source>`
   - If only remote exists, create local tracking branch for safe inspection:
     - `git fetch origin --prune`
     - `git checkout -b <source> --track origin/<source>`
     - then checkout target branch again.
5. Sync latest code before merge:
   - `git fetch origin --prune`
   - Pull latest for target branch:
     - `git pull --ff-only origin <target>`
   - If fast-forward pull fails, stop and ask user whether to rebase/reset strategy before continuing.
6. Declare merge direction and require confirmation:
   - Present explicit statement:
     - `Source: <source>`
     - `Target (current): <target>`
     - `Operation: merge <source> into <target>`
   - Ask user to confirm this exact direction.
   - Continue only after explicit approval.
7. Optional pre-merge risk scan:
   - `git log --oneline --left-right <target>...<source>`
   - `git diff --name-status <target>...<source>`
   - Share high-risk files (lockfiles, migrations, configs, generated assets).
  - Prefer running `/git-merge-check <source>` first for full gate reporting.
8. Execute merge:
   - `git merge --no-ff <source>`
   - If no conflicts, proceed to validation.
9. Resolve conflicts semantically (never blind accept):
   - List conflict files:
     - `git diff --name-only --diff-filter=U`
   - Delegate to `/git-conflict-resolve` for per-file semantic decisions when conflicts are non-trivial.
   - For each file, ask user semantic choice using intent-oriented options:
     - Keep target behavior
     - Adopt source behavior
     - Combine both behaviors
     - Apply custom rewrite
   - Confirm expected runtime behavior after each decision.
   - Apply file-level or hunk-level resolutions accordingly.
   - Stage resolved files with `git add <file>`.
   - Complete merge with explicit message if needed:
     - `git commit -m "merge(<target>): merge <source> into <target>"`
10. Post-merge validation and tests (mandatory):
   - Structural checks:
     - `git status -sb`
     - `git log --oneline -n 5`
   - Run `/git-merge-verify quick|full` as the required validation step.
   - If verification is NOT ACCEPTED, treat merge as incomplete and do not continue to push/PR.
11. Final report:
   - Merge direction confirmed.
   - Conflict decisions and rationale.
   - Validation/test results.
   - Remaining risks or follow-up actions.

## Decision Logic
- If target branch is `main`/`master`:
  - Stop and refuse merge on protected target.
- If working tree is dirty:
  - Stop before fetch/pull/merge.
- If source branch is missing:
  - Stop and ask for valid source branch.
- If pull fails in step 5:
  - Stop and ask user for sync strategy.
- If merge conflicts occur:
  - Enter semantic conflict-resolution flow and never auto-run blanket acceptance commands.
- If validation/tests fail:
  - Mark merge as incomplete and report failures.

## Conflict Question Framework
For each conflict file, ask in this structure:
1. Intent of this file in current release
2. Expected behavior after merge
3. Preferred baseline (`target`, `source`, or mixed)
4. Risk tolerance (safe/minimal change vs feature-complete)
5. Acceptance check for this file

## Quality Criteria
A merge run is successful only if:
- Target is not `main`/`master`.
- Working tree is clean before merge.
- Latest target changes are pulled successfully before merge.
- Merge direction is explicitly confirmed by user.
- Conflicts are resolved with semantic confirmation, not blanket acceptance.
- Post-merge validations and tests have been executed and reported.

## Standard Output
1. Pre-check summary
   - target branch, source branch, cleanliness, sync status
2. Merge confirmation
   - explicit source -> target confirmation record
3. Merge execution
   - command path and conflict summary
4. Conflict resolution summary
   - per-file semantic decisions
5. Validation summary
   - build/lint/test outcomes
6. Final status
   - success/fail and next actions

## Example Prompts
- `/git-merge feature/payment-retry`
- `/git-merge merge release/2026-05 into current branch`
- `/git-merge 合并 feature/auth-audit 到当前分支`
