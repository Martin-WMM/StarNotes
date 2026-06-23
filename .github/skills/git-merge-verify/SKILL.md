---
name: git-merge-verify
description: "Run mandatory post-merge verification and testing before accepting a merge result. Use when user asks: verify merge, post-merge test, merge validation, 合并后验证."
argument-hint: "Optional verification scope, for example: quick or full"
user-invocable: true
disable-model-invocation: false
---

# Git Merge Verify

Validate merge results with mandatory structural checks plus project-relevant build, lint, and test execution.

## When to Use
- Immediately after a merge completes.
- After conflict resolution before push.
- When user requests confidence checks on merged state.

## Inputs
- Optional:
  - Verification depth: quick or full.
- Derived:
  - Current repository toolchain and test commands.

## Required Rules
- Post-merge verification is mandatory before declaring success.
- Run structural Git checks plus at least one relevant test command.
- Prefer project-native commands discovered from repository config files.
- If tests fail, merge status must be reported as not accepted.
- If verification is not accepted, do not proceed to push or PR merge.

## Procedure
1. Confirm merge state:
   - Run git status -sb.
   - Run git log --oneline -n 5.
2. Detect project validation commands:
   - If package.json exists, inspect scripts for build, lint, test.
   - If pyproject.toml or requirements files exist, detect Python test/lint commands.
   - If Makefile exists, prefer make targets such as test, lint, build.
3. Execute minimum mandatory validation:
   - Build or type check command if available.
   - Lint command if available.
   - Test command required.
4. Scope policy:
   - Quick mode: fastest representative checks.
   - Full mode: full build plus full test suite.
5. Capture failures with actionable details:
   - Failed command
   - Key error excerpt
   - Impacted module or file area
6. Final verdict:
   - ACCEPTED only if mandatory checks pass.
   - NOT ACCEPTED if any mandatory check fails.
7. Optional readiness checks before push:
   - Run git branch -vv.
   - Confirm target branch divergence with origin.

## Failure Recovery
- When verdict is NOT ACCEPTED, provide one recovery path:
   - Fix forward on current branch, then rerun verification.
   - Revert merge commit if the merged state is unsuitable for quick repair.
- Required failure output:
   - blocked action list (for example no push, no PR merge)
   - top failing command and root cause summary
   - next verification command sequence

## Decision Logic
- If no test command can be discovered:
  - Ask user for explicit test command and do not mark accepted yet.
- If build/lint unavailable but tests exist:
  - Run tests and report skipped checks.
- If any mandatory command fails:
  - NOT ACCEPTED with remediation suggestions.
- If merge commit exists and failures are critical:
   - Offer explicit revert guidance before any distribution step.
- If all mandatory checks pass:
  - ACCEPTED.

## Quality Criteria
A verification run is successful only if:
- Merge state is inspected.
- At least one relevant test command is executed.
- Available build/lint checks are executed or explicitly reported as unavailable.
- Final verdict is explicit and evidence-based.
- NOT ACCEPTED runs include concrete remediation and rerun steps.

## Standard Output
1. Merge snapshot summary
2. Commands executed and outcomes
3. Failures or warnings
4. Final verdict: ACCEPTED or NOT ACCEPTED
5. Recommended next action

## Example Prompts
- /git-merge-verify quick
- /git-merge-verify full
- /git-merge-verify 合并后完整验证
