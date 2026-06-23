---
name: git-commit
description: "Create focused, small-scope Git commits with a required emoji message nexus-poc. Use when user asks: git commit, commit code, 提交代码, create commit, split commits."
argument-hint: "Commit goal, for example: fix login retry bug"
user-invocable: true
disable-model-invocation: false
---

# Git Commit

Create high-quality commits for current repository changes.

## When to Use
- User asks to create Git commits.
- User asks to split changes into smaller commits.
- User requires standardized commit message format.
- User requires line-count control per commit.

## Inputs
- Optional scope hint from user, for example: `fix token refresh edge case`.
- Current Git branch and staged/unstaged state.

## Required Rules
- One commit must focus on one logical function change only.
- Default commit size limit is strict:
  - added + deleted lines must be < 200.
- If current staged set exceeds limit, split it before commit.
- Before each commit, ensure `CHANGELOG.md` exists:
   - If missing, create it first.
- Before each commit, update `CHANGELOG.md` with a same-day summary entry.
- Changelog entry must include:
   - Event summary for today's commits (high-level only, not too detailed).
   - Project module tags, for example: `[module:skills]`.
   - Change type tags, for example: `[type:feat]`, `[type:fix]`, `[type:docs]`.
- Commit message must follow the nexus-poc file in:
  - `resources/commit-message-nexus-poc.md`
- Use emoji style in commit subject.
- Use non-interactive Git commands only.

## Procedure
1. Inspect repository state:
   - Run `git status --short`.
   - Run `git diff --name-only` and `git diff --staged --name-only`.
2. Group by single functional concern:
   - Split by feature, fix, refactor, docs, test, or chore.
   - Do not mix unrelated concerns in one commit.
3. Maintain `CHANGELOG.md` before commit:
   - Check whether `CHANGELOG.md` exists.
   - If missing, create `CHANGELOG.md`.
   - Add or update today's summary section.
   - Keep it concise and aggregated for all commits on the same day.
   - Include module tags and type tags in each summary line.
4. Stage one focused group:
   - Use targeted staging, for example `git add <paths>`.
   - Avoid broad staging when multiple concerns exist.
5. Validate commit size:
   - Run `git diff --staged --numstat`.
   - Sum all added and deleted lines.
   - If total is >= 200, unstage and split into smaller groups.
6. Compose commit message:
   - Open and follow `resources/commit-message-nexus-poc.md`.
   - Fill Why, What, How sections with concrete details.
7. Commit with non-interactive command:
   - Use `git commit -m "<subject>" -m "<body>"`.
8. Repeat steps 3-7 for remaining groups until all intended changes are committed.
9. Verify results:
   - Run `git --no-pager log --oneline -n <N>`.
   - Run `git status --short`.

## Decision Logic
- If changes are unrelated:
  - Create multiple commits by concern.
- If `CHANGELOG.md` does not exist:
   - Create it, then continue.
- If today already has changelog summary entries:
   - Append concise new summary lines under today's section instead of creating fragmented sections.
- If a single commit exceeds line limit:
  - Split by module or file into smaller commits.
- If a file mixes concerns and cannot be split non-interactively:
  - Stop and report limitation, then ask user whether to proceed with a broader single-file commit.

## Quality Criteria
A commit run is successful only if:
- Each commit maps to one focused function or concern.
- Each commit has added + deleted lines < 200.
- `CHANGELOG.md` exists and includes today's aggregated summary.
- Changelog summary includes module tags and type tags.
- Each commit message matches the nexus-poc and includes emoji subject.
- Verification commands complete successfully.

## Standard Output
1. Commit plan
   - Functional groups and target files
2. Changelog update
   - Created or updated `CHANGELOG.md`
   - Today's summary entries and tags
3. Commit execution
   - Commit hash, subject, changed lines
4. Verification
   - Final short log and working tree summary
5. Remaining items
   - Uncommitted files and reasons

## Resource Files
- Commit message nexus-poc:
  - `resources/commit-message-nexus-poc.md`
- Changelog summary nexus-poc:
   - `resources/changelog-daily-summary-nexus-poc.md`

## Example Prompts
- `/git-commit commit current fix with nexus-poc`
- `/git-commit split my staged changes into focused commits under 200 lines`
- `/git-commit create commits for docs and tests separately with emoji messages`
