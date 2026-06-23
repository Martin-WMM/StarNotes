---
name: git-push
description: "Push the current Git branch to a remote branch with non-interactive commands and clear pre-checks. Use when user asks: git push, push current branch, 推送当前分支, publish branch."
argument-hint: "Optional push target, for example: push current branch to origin"
user-invocable: true
disable-model-invocation: false
---

# Git Push

Push the current branch to a remote branch safely and non-interactively.

## When to Use
- User asks to push current branch.
- User asks to publish a local branch to remote.
- User asks to set upstream and push in one step.

## Inputs
- Optional from user:
  - Remote name (default: `origin`)
  - Branch name (default: current local branch)
  - Whether to use force mode (`--force-with-lease`) when non-fast-forward occurs

## Required Rules
- Use non-interactive Git commands only.
- Never use plain `--force` by default.
- Prefer `--force-with-lease` only when user explicitly agrees.
- Resolve and show current branch before push.
- Validate working tree state before push and warn if there are uncommitted changes, then continue.
- Confirm remote exists before push.
- Block direct push to `main` or `master` by default unless user explicitly confirms policy override.

## Procedure
1. Inspect repository and branch state:
   - Run `git status --short`.
   - Run `git rev-parse --abbrev-ref HEAD`.
2. Resolve target:
   - If user specifies remote, use it; otherwise use `origin`.
   - Use current branch as push branch unless user specifies another.
   - If push branch is `main` or `master`, pause and require explicit override confirmation.
3. Validate remote:
   - Run `git remote -v`.
   - If target remote does not exist, stop and ask user for a valid remote.
4. Check upstream tracking:
   - Run `git rev-parse --abbrev-ref --symbolic-full-name @{u}`.
   - If upstream does not exist, push with:
     - `git push -u <remote> <branch>`
   - If upstream exists, push with:
     - `git push <remote> <branch>`
5. Handle non-fast-forward rejection:
   - If push is rejected, run `git fetch <remote>` and `git status -sb` for context.
   - Default to rebase-first flow:
     - `git pull --rebase <remote> <branch>`
     - `git push <remote> <branch>`
   - If rebase fails with conflicts, stop and report conflict resolution is required.
   - If user explicitly requests force push, use `git push --force-with-lease <remote> <branch>` with a clear warning and explicit confirmation.
6. Verify result:
   - Run `git status -sb`.
   - Run `git branch -vv`.

## Decision Logic
- If branch is `HEAD` detached:
  - Stop and ask user to checkout a branch first.
- If no remote configured:
  - Stop and ask user to add/select remote.
- If upstream is missing:
  - Use `git push -u <remote> <branch>`.
- If working tree has uncommitted changes:
   - Warn user, then continue push flow.
- If branch is `main` or `master`:
  - Block by default and require explicit override confirmation.
- If push is rejected:
   - Attempt `git pull --rebase <remote> <branch>` first, then push again.
- If rebase conflict occurs:
   - Stop and report conflict files and next actions.

## Quality Criteria
A push run is successful only if:
- Current branch is identified and valid.
- Target remote is valid.
- Push command executes without interactive prompts.
- Upstream tracking is set when missing.
- Non-fast-forward path uses rebase-first by default.
- Final verification commands confirm branch tracking status.

## Standard Output
1. Resolved push target
   - current branch, remote, and target branch
2. Pre-check summary
   - working tree status and upstream status
3. Push execution
   - exact non-interactive command used
4. Verification
   - final `git status -sb` and `git branch -vv` summary
5. Follow-ups
   - any required sync actions if push was rejected

## Example Prompts
- `/git-push push current branch to remote`
- `/git-push push current branch to origin and set upstream`
- `/git-push publish this branch`
