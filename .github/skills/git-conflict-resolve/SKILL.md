---
name: git-conflict-resolve
description: "Resolve Git merge conflicts with semantic intent questions instead of blind acceptance. Use when user asks: resolve merge conflicts, conflict resolution, 处理冲突, semantic conflict decision."
argument-hint: "Optional: source and target context, for example: source=feature/x target=release/y"
user-invocable: true
disable-model-invocation: false
---

# Git Conflict Resolve

Resolve merge conflicts through behavior-oriented decisions per file and per hunk.

## When to Use
- Merge has conflicts and user needs guided, semantic decisions.
- User wants to avoid blanket accept-theirs/accept-ours behavior.
- User needs traceable rationale for conflict decisions.

## Inputs
- Optional:
  - Source branch and target branch context.
  - Priority constraints (stability-first or feature-first).
- Required from repository state:
  - Existing unresolved merge conflicts.

## Required Rules
- Never auto-run blanket conflict acceptance on all files.
- Ask semantic intent questions before editing conflict markers.
- Resolve each conflict file with explicit user-approved strategy.
- Keep conflict decisions auditable in a summary table.
- If semantic intent is still unclear after focused questioning, stop and ask whether to abort merge.

## Procedure
1. Discover unresolved conflicts:
   - Run git status --short.
   - Run git diff --name-only --diff-filter=U.
   - If no unresolved files, stop and report no conflict to resolve.
2. Build conflict map:
   - For each file, inspect conflict regions and categorize:
     - Business logic
     - Configuration
     - Dependency or lockfile
     - Test code
     - Generated artifact
3. Ask semantic decision questions per file:
   - What behavior must remain unchanged in target release?
   - Which source behavior is mandatory to preserve?
   - Should this file prefer target baseline, source baseline, or mixed merge?
   - Is minimal risk or feature completeness prioritized?
   - What acceptance condition proves this file is correct?
4. Apply resolution strategy per file:
   - Keep target behavior where stability is required.
   - Adopt source behavior where feature intent is required.
   - Use mixed hunk-level merge when both are required.
   - For lockfiles and generated files, prefer regeneration when possible.
5. Stage file after explicit confirmation:
   - Run git add <file>.
6. Repeat until no unresolved files remain:
   - Verify with git diff --name-only --diff-filter=U.
7. Finalize merge state:
   - If merge commit is pending, run git commit with clear message.
8. Produce resolution report:
   - File-level decision, rationale, risk, and verification point.
9. Handoff to verification:
    - Require running /git-merge-verify before push or PR.

## Abort and Recovery
- If critical files cannot reach a clear semantic decision quickly:
   - Pause and offer `git merge --abort`.
- If user chooses abort:
   - Run `git merge --abort`.
   - Report cleanup status and unresolved areas.
- If user chooses to continue:
   - Proceed file-by-file with explicit acceptance criteria.

## Decision Logic
- If unresolved file is business-critical:
  - Require strict acceptance criteria before staging.
- If unresolved file is lockfile/generated:
  - Prefer regenerate-then-validate route.
- If user intent is unclear:
  - Pause and ask targeted semantic questions.
- If intent remains unclear for critical conflicts:
   - Offer merge abort path and do not force a resolution.
- If all conflicts resolved:
  - Move to validation handoff.

## Conflict Question Template
1. File purpose in current release
2. Expected behavior after merge
3. Preferred baseline: target, source, or mixed
4. Risk mode: conservative or feature-forward
5. File-level acceptance check

## Quality Criteria
A conflict resolution run is successful only if:
- No unresolved files remain.
- Every resolved file has a semantic decision record.
- No blanket global conflict acceptance was used.
- A clear handoff to post-merge validation is provided.
- If abort is chosen, working tree returns to pre-merge state and no partial conflict edits remain.

## Standard Output
1. Conflict inventory
2. Per-file semantic decision log
3. Resolution actions taken
4. Remaining risks
5. Validation handoff checklist

## Example Prompts
- /git-conflict-resolve resolve current merge conflicts semantically
- /git-conflict-resolve source=feature/login target=release/2026-05
- /git-conflict-resolve 帮我按语义处理当前冲突
