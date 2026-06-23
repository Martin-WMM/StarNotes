---
name: git-merge-check
description: "Run pre-merge safety checks before merging a source branch into the current branch. Use when user asks: pre-merge check, merge readiness check, 合并前检查, merge dry run check."
argument-hint: "Source branch for pre-merge check, for example: feature/login-refactor"
user-invocable: true
disable-model-invocation: false
---

# Git Merge Check

Check whether the current branch is ready to receive a merge from a source branch. This skill performs checks only and does not execute the merge.

## When to Use
- User wants a safe pre-merge readiness report.
- User wants to detect likely conflicts and risky files before merge.
- User wants to confirm merge direction before actual merge.

## Inputs
- Required:
  - Source branch name.
- Derived:
  - Current branch as merge target.
  - Remote default as origin unless user provides another.

## Required Rules
- Use non-interactive Git commands only.
- Never proceed if current branch is main or master.
- Working tree must be clean.
- Pull latest target branch state before declaring ready.
- Explicitly print merge direction as source -> target and ask user to confirm.

## Procedure
1. Resolve target branch:
   - Run git rev-parse --abbrev-ref HEAD.
2. Block protected targets:
   - If target is main or master, stop with blocked status.
3. Check working tree cleanliness:
   - Run git status --short.
   - If not clean, stop with blocked status and list changed files.
4. Verify source branch exists:
   - Run git branch --list <source>.
   - Run git branch -r --list origin/<source>.
   - If missing, stop and ask for a valid source branch.
5. Sync latest code:
   - Run git fetch origin --prune.
   - Run git pull --ff-only origin <target>.
   - If pull fails, stop and request user strategy.
6. Direction confirmation (mandatory):
   - Report Source: <source>, Target: <target>, Operation: merge <source> into <target>.
   - Ask user to confirm exact direction.
7. Risk scan:
   - Run git log --oneline --left-right <target>...<source>.
   - Run git diff --name-status <target>...<source>.
   - Run git merge-tree $(git merge-base <target> <source>) <target> <source> when available to preview potential overlaps.
8. Output readiness result:
   - READY only when all gates pass.
   - Otherwise BLOCKED with actionable reasons.

## Decision Logic
- Protected target branch:
  - BLOCKED.
- Dirty working tree:
  - BLOCKED.
- Source branch not found:
  - BLOCKED.
- Sync failed:
  - BLOCKED.
- All checks pass:
  - READY for merge.

## Quality Criteria
A check run is complete only if:
- Merge direction is clearly declared.
- Protected branch and cleanliness checks are enforced.
- Latest target updates are pulled.
- Risk summary includes likely overlap files.
- Final status is READY or BLOCKED with reasons.

## Standard Output
1. Merge direction summary
2. Gate results (protected target, cleanliness, source existence, sync)
3. Risk scan summary
4. Final status with next steps

## Example Prompts
- /git-merge-check feature/payment-retry
- /git-merge-check check merge readiness for release/2026-05
- /git-merge-check 合并前检查 feature/auth-audit
