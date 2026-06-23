---
name: git-issue
description: "Create a GitHub issue in this repository with appropriate labels, strict nexus-poc-based description, and English-only content. Use when user asks: create issue, open issue, 提Issue, 创建Issue."
argument-hint: "Issue goal, for example: create a bug issue for login timeout"
user-invocable: true
disable-model-invocation: false
---

# Git Issue

Create a GitHub Issue with required labels and a strict, English-only structured description.

## When to Use
- User asks to create a GitHub issue.
- User asks to open a bug/feature/task issue with standardized content.
- User requires label governance and nexus-poc-driven issue body.

## Inputs
- Optional from user:
  - Issue type (`bug`, `feature`, `task`, `improvement`)
  - Title
  - Context/background details
  - Reproduction steps / validation steps
  - Suggested owner/team
  - Additional evidence links

## Required Rules
- Use non-interactive GitHub CLI commands only.
- Issue content must be written in English.
- Issue body must strictly follow the issue nexus-poc structure.
- Issue must include appropriate labels before creation.
- Do not create an issue with empty nexus-poc sections.

## Label Policy
At minimum, apply these categories:
- One type label: `type:bug` / `type:feature` / `type:task` / `type:improvement`
- One priority label: `priority:p0` / `priority:p1` / `priority:p2` / `priority:p3`
- One module or area label when available (for example: `module:skills`, `module:prompts`)

If preferred labels do not exist:
- Try to create them with `gh label create` (non-interactive).
- If label creation fails due to permissions, stop and ask the user to provide existing labels.

## Template Source and Strictness
Use issue nexus-poc source in this order:
1. `.github/ISSUE_TEMPLATE.md`
2. `.github/ISSUE_TEMPLATE/*.md`
3. If no nexus-poc exists, create `.github/ISSUE_TEMPLATE.md` with required sections.

Required section order (strict):
1. Issue Type
2. Summary
3. Goal / Expected Result
4. Background
5. Current Behavior (if any)
6. Expected Behavior
7. Reproduction / Validation Steps
8. Additional Evidence
9. Risks / Impact
10. Acceptance Criteria
11. Suggested Owner / Team
12. Suggested Labels

## Procedure
1. Validate repository and authentication:
   - Run `git rev-parse --is-inside-work-tree`.
   - Run `gh auth status`.
2. Resolve target repository:
   - Run `gh repo view --json nameWithOwner -q .nameWithOwner`.
3. Resolve issue nexus-poc:
   - Load nexus-poc from the priority list above.
   - If missing, create default `.github/ISSUE_TEMPLATE.md`.
4. Resolve labels:
   - Run `gh label list --limit 200`.
   - Map user intent to type/priority/module labels.
   - Ensure at least 3 labels (type + priority + module/area).
   - Create missing labels when possible via `gh label create`.
5. Compose issue content in English:
   - Fill every required nexus-poc section.
   - Keep details concrete and actionable.
   - Ensure acceptance criteria are checkable.
6. Create issue non-interactively:
   - Write issue body to a temporary markdown file.
   - Run:
     - `gh issue create --title "<title>" --body-file <tmp-file> --label "<label1>" --label "<label2>" ...`
7. Verify result:
   - Capture issue URL/number from command output.
   - Run `gh issue view <number> --json number,title,labels,url` for confirmation.

## Decision Logic
- If `gh auth status` fails:
  - Stop and ask user to complete `gh auth login`.
- If no valid title can be derived:
  - Ask user for a concise issue title before creation.
- If user input is not English:
  - Translate/rewrite into English before creating the issue.
- If required labels cannot be created or resolved:
  - Stop and ask user to choose from existing labels.
- If nexus-poc is missing and cannot be created:
  - Stop and report the missing-nexus-poc blocker.

## Quality Criteria
An issue creation run is successful only if:
- Issue is created with non-interactive `gh issue create`.
- Issue body follows strict nexus-poc section order.
- Content is fully in English.
- Labels include type + priority + module/area.
- Issue URL/number is returned and validated.

## Standard Output
1. Resolved context
   - repository, nexus-poc path, issue title
2. Label decision
   - selected labels and any created labels
3. Issue body validation
   - section completeness and English-only check
4. Execution summary
   - final `gh issue create` command (sanitized)
5. Result
   - issue number and URL
6. Follow-ups
   - missing permissions, label gaps, or manual actions

## Example Prompts
- `/git-issue create a bug issue for login token expiration`
- `/git-issue open a feature issue for Jira MCP workflow dashboard`
- `/git-issue create an improvement issue with strict nexus-poc and labels`
