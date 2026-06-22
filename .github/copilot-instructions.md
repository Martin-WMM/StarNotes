# Project Guidelines

This repository is an Obsidian notes vault. Treat Markdown files as long-lived personal knowledge artifacts, not as application source code.

## Writing Style

- Write notes, headings, comments, and examples in English unless the existing note is primarily written in another language.
- Preserve the author's voice and existing terminology when editing notes.
- Prefer concise, scannable Markdown with clear headings, short paragraphs, and focused bullet lists.
- Avoid promotional, generic, or filler text. Add only content that improves the usefulness of the note.

## Obsidian Conventions

- Preserve Obsidian wiki links such as `[[Note Name]]`, embeds such as `![[Asset.png]]`, block references, tags, and aliases.
- Keep YAML frontmatter valid when present. Do not remove fields such as `tags`, `aliases`, `created`, `updated`, or `status` unless explicitly requested.
- When creating new notes, use descriptive file names and stable headings that work well as Obsidian links.
- Prefer linking to related notes over duplicating large sections of content.

## Editing Rules

- Make minimal, focused edits that preserve existing note structure and links.
- Do not reorganize folders, rename notes, or rewrite large sections unless the user explicitly asks for that scope.
- Before changing a link target, check whether the target note or asset exists.
- If a requested change affects many notes, summarize the intended pattern before applying broad edits.

## Repository Checks

- For Markdown-only changes, validate formatting and trailing whitespace with `git diff --check`.
- Do not add build, test, or package tooling unless the user asks for automation or publishing support.