# Docs-as-Code Workflow

Use this workflow to maintain the skill as a small, reviewable documentation project.

## Local Editing

1. Create or update Markdown files in the public repository tree.
2. Keep each file focused on one purpose.
3. Use plain Markdown unless a richer format is necessary.
4. Keep examples fictional unless public examples are explicitly approved.

## Review

Before proposing a change, review for:

- Public-safety issues
- Broken links or missing files
- Unclear headings
- Placeholder text that should be resolved
- Inconsistent terminology
- Invalid JSON in test prompts

## Suggested Checks

Run these checks when available:

```powershell
git status --short
git diff --check
```

For JSON files, use a JSON parser or editor validation before committing.

## Change Size

Prefer small, focused updates:

- One skill improvement
- One new template
- One terminology update
- One example set
- One methodology update

## Commit Hygiene

Before committing:

1. Confirm `private-sources/` is ignored.
2. Confirm no private files are staged.
3. Review the public diff.
4. Commit only files that belong in the public repository.
