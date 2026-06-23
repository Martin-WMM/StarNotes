---
name: git-pull-request
description: "Create a GitHub Pull Request for this repository with a required PR nexus-poc body, explicit reviewer/label/assignee/milestone collection, and non-interactive gh CLI execution. Use when user asks: create pr, open pull request, 发起PR, 创建PR."
argument-hint: "PR goal, for example: create PR from current branch to develop"
user-invocable: true
disable-model-invocation: false
---

# Git Create PR

Create a Pull Request for this repository using `gh pr create` in non-interactive mode.

## When to Use
- User asks to create a PR for current branch.
- User asks to open a PR to a specific target branch.
- User requires required reviewers, labels, assignee, and optional milestone.

## Inputs
- Optional from user:
  - Source branch (`head`)
  - Target branch (`base`)
  - PR title
  - Reviewers
  - Labels
  - Assignee
  - Milestone (optional)

## Required Rules
- PR description must follow the nexus-poc file:
   - Prefer project `.github` PR nexus-poc in this order:
      - `.github/pull_request_nexus-poc.md`
      - `.github/PULL_REQUEST_TEMPLATE.md`
      - Any markdown file under `.github/PULL_REQUEST_TEMPLATE/`
- If no project `.github` PR nexus-poc exists, create a generic emoji nexus-poc at:
   - `.github/pull_request_nexus-poc.md`
- If base branch is not specified, ask the user to select or input one.
- Block creating PRs that target `main` or `master` unless user explicitly confirms policy override.
- Always ask user to provide reviewer(s).
- Always ask user to provide label(s).
- Always ask user to provide assignee.
- Always ask user whether milestone is needed.
- Use non-interactive gh execution only.

## `gh pr create` Non-Interactive Constraints
Based on `gh pr create --help`:
- Use `--base` to set target branch explicitly.
- Use `--head` to avoid push/fork interactive prompts when needed.
- Use `--title` and `--body-file` (or `--body`) to avoid title/body prompts.
- Use `--reviewer`, `--label`, `--assignee`, and optional `--milestone` for metadata.
- Do not use `--web` or `--editor`.

## Procedure
1. Validate repository state:
   - Run `git status --short`.
   - Run `git rev-parse --abbrev-ref HEAD` to get current branch.
2. Resolve source branch:
   - If user did not specify source, use current branch as `head`.
3. Resolve target branch:
   - If user specified base, use it.
   - If not specified, ask the user to select/input base branch before continuing.
   - If base is `main` or `master`, pause and request explicit override confirmation.
4. Collect required PR metadata:
   - Ask for reviewer(s).
   - Ask for label(s).
   - Ask for assignee.
   - Ask whether milestone is needed; if yes, ask milestone name.
5. Prepare PR body from nexus-poc:
   - Find project PR nexus-poc under `.github` using the defined priority.
   - If none exists, create `.github/pull_request_nexus-poc.md` using a generic emoji nexus-poc.
   - Read the resolved nexus-poc file.
   - Fill all sections with concrete content.
   - Write populated body to a temporary markdown file.
6. Execute non-interactive PR creation:
   - Build command with explicit flags:
     - `gh pr create --base <base> --head <head> --title "<title>" --body-file <tmp-file>`
   - Add metadata flags:
     - `--reviewer <reviewer>` for each reviewer (or comma-separated)
     - `--label <label>` for each label (or comma-separated)
     - `--assignee <assignee>`
     - Optional `--milestone "<milestone>"`
7. Verify output:
   - Capture returned PR URL/number.
   - Share the final command summary and created PR link.

## Decision Logic
- If base branch is missing:
  - Pause and ask user to choose or input a branch.
- If base is `main` or `master`:
   - Block by default and require explicit override confirmation.
- If reviewer/label/assignee is missing:
  - Pause and ask user before `gh pr create`.
- If user does not need milestone:
  - Skip `--milestone`.
- If metadata values are multiple:
  - Accept comma-separated values or repeat flags.

## Quality Criteria
A run is successful only if:
- PR is created through `gh pr create` without interactive modes.
- PR body follows project `.github` PR nexus-poc sections.
- Base branch is explicitly set.
- Reviewer(s), label(s), and assignee are explicitly set.
- Milestone handling matches user choice.

## Standard Output
1. Resolved inputs
   - head, base, title, reviewer(s), label(s), assignee, milestone decision
2. Execution summary
   - Final non-interactive command (sanitized)
3. Result
   - PR number and URL
4. Follow-ups
   - Any unresolved metadata or policy constraints

## Resource Files
- PR description nexus-poc sources:
   - `.github/pull_request_nexus-poc.md`
   - `.github/PULL_REQUEST_TEMPLATE.md`
   - `.github/PULL_REQUEST_TEMPLATE/*.md`

## Example Prompts
- `/git-pull-request create a PR from current branch to develop`
- `/git-pull-request open PR and ask me for reviewers, labels, assignee, and milestone`
- `/git-pull-request create PR with nexus-poc body and non-interactive gh command`
