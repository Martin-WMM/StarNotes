---
name: git-pr-issue-comment
description: "Add high-quality Markdown comments to GitHub pull requests or issues with targeted evidence from code diffs and relevant resources, including optional Jira and Confluence links. Use when user asks: comment on pr, comment on issue, add PR comment, add issue comment, PR评论, Issue评论."
argument-hint: "Comment target and intent, for example: pr 128 review feedback with diff evidence"
user-invocable: true
disable-model-invocation: false
---

# Git PR/Issue Comment

Create and post high-signal comments for GitHub pull requests and issues.

## When to Use
- User asks to add a comment on a PR or issue.
- User wants review comments backed by code diff evidence.
- User needs comments that reference Jira or Confluence context.

## Inputs
- Required:
  - Target type: `pr` or `issue`
  - Target number: for example `128`
  - Comment intent: review feedback, clarification, blocker, update, or decision record
- Optional:
  - File paths, commit hashes, or diff ranges to cite
   - Tone preference: strict, neutral, collaborative (default: collaborative)

## Required Rules
- Skill slash name is `/git-pr-issue-comment`.
- Comment body must be Markdown.
- Comment must be specific, actionable, and evidence-based.
- Prefer quoting relevant code diff snippets and related resources.
- Include at least one Jira or Confluence link in `References`.
- Use non-interactive GitHub CLI commands only.

## Markdown Comment Structure
Use this section order when writing comments:
1. Summary
2. Evidence
3. Risk or Impact
4. Recommendation or Next Action
5. References

Minimum quality requirements:
- Include at least one concrete evidence item from Git diff, file change, commit, or logs.
- If requesting changes, include explicit acceptance criteria.
- Include at least one Jira or Confluence link, with a one-line reason for each link.

## Preset Templates
Use one of these templates as the starting point and then fill with specific evidence.

### Review Feedback (collaborative default)
```markdown
## Summary
Thanks for the update. I reviewed this change and found one area that needs refinement.

## Evidence
- Diff focus: `<file/path>`
- Observation: `<what changed and why it matters>`

```diff
- <old behavior>
+ <new behavior>
```

## Risk or Impact
- `<runtime, maintainability, or compatibility risk>`

## Recommendation or Next Action
- `<specific change request>`
- Acceptance criteria: `<testable condition>`

## References
- Jira: `<https://...>` - `<reason this ticket is relevant>`
```

### Blocker Comment
```markdown
## Summary
I am marking this as a blocker before merge.

## Evidence
- Blocking file/diff: `<file/path or commit>`
- Problem statement: `<specific incorrect behavior>`

## Risk or Impact
- `<production, data, security, or integration impact>`

## Recommendation or Next Action
- Required fix: `<explicit fix>`
- Acceptance criteria: `<must-pass checks>`

## References
- Confluence: `<https://...>` - `<design or policy that defines expected behavior>`
```

### Status Update Comment
```markdown
## Summary
Posting a progress update on the implementation/review status.

## Evidence
- Completed changes: `<files/commits>`
- Remaining items: `<open tasks>`

## Risk or Impact
- `<known risk and mitigation>`

## Recommendation or Next Action
- Next step owner: `<name or role>`
- Next checkpoint: `<date or trigger>`

## References
- Jira: `<https://...>` - `<tracking scope/progress>`
- Confluence: `<https://...>` - `<decision or implementation note>`
```

## Procedure
1. Validate repository and auth:
   - Run `git rev-parse --is-inside-work-tree`.
   - Run `gh auth status`.
2. Resolve target and existence:
   - For PR: `gh pr view <number> --json number,title,url,author`.
   - For issue: `gh issue view <number> --json number,title,url,author`.
3. Collect evidence for targeted comments:
   - For PR diff context: `gh pr diff <number>`.
   - Optional file-level context: `git diff -- <path>` or `git show <commit>`.
   - Optional discussion context: `gh pr view <number> --comments` or `gh issue view <number> --comments`.
4. Draft Markdown body:
   - Build with required section order.
   - Cite concrete changed files and behavior implications.
   - Include concise diff excerpts in fenced code blocks where helpful.
5. Add Jira/Confluence references when relevant:
   - Jira: link issue IDs or tickets related to requirement, blocker, or acceptance.
   - Confluence: link design notes, runbooks, ADRs, or meeting decisions.
   - At least one Jira or Confluence link is required before posting.
6. Post comment non-interactively:
   - Write body to a temp markdown file.
   - PR: `gh pr comment <number> --body-file <tmp-file>`.
   - Issue: `gh issue comment <number> --body-file <tmp-file>`.
7. Verify result:
   - Re-read comments to confirm posted content:
     - `gh pr view <number> --comments`
     - `gh issue view <number> --comments`

## Decision Logic
- If target type is missing:
  - Ask user to choose `pr` or `issue`.
- If target number is missing:
  - Ask for number before drafting content.
- If evidence is insufficient:
  - Ask user for additional context or run extra diff inspection.
- If Jira/Confluence links are unavailable:
   - Pause and ask user to provide at least one valid link before posting.
- If comment is broad or generic:
  - Rewrite into file- or behavior-specific recommendations.

## Quality Criteria
A comment run is successful only if:
- Comment is posted to the correct PR/issue.
- Comment uses Markdown and follows the required structure.
- Comment includes targeted evidence, ideally from diffs or related artifacts.
- At least one Jira or Confluence link is included, relevant, and explained.
- Next action is explicit and testable.

## Standard Output
1. Target confirmation
   - type, number, URL
2. Evidence summary
   - main diff/files/commits referenced
3. Posted comment summary
   - key recommendation and acceptance condition
4. References used
   - Jira/Confluence and rationale

## Example Prompts
- `/git-pr-issue-comment pr 128 request changes with diff-based evidence`
- `/git-pr-issue-comment issue 245 add implementation update with Jira and Confluence links`
- `/git-pr-issue-comment PR评论 128，使用Markdown并引用关键diff`
