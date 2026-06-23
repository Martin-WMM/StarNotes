# Git Commit Message Template

Use this template for every non-trivial commit.

## Subject Format (Required)

```text
🦩 <type-emoji> <type>(<scope>): <short summary>
```

Type examples:
- `✨ feat`
- `🐛 fix`
- `♻️ refactor`
- `📝 docs`
- `✅ test`
- `🔧 chore`

Subject example:

```text
🦩 🐛 fix(auth): prevent token refresh loop on 401
```

## Body Template (Required)

```text
Why:
- <business or technical reason for this change>
- <why now>

What:
- <specific change 1>
- <specific change 2>

How:
- <implementation approach or key technical path>
- <validation method, test command, or manual verification>
```

## Commit Scope Rules
- One commit must cover one focused function-level concern.
- Default line limit per commit: added + deleted must be < 200.
- If line count reaches or exceeds 200, split into multiple commits.
- Do not mix unrelated feature/fix/refactor/docs/test changes in one commit.
