# Docs-as-Code Workflow

Use this workflow to maintain documentation as small, reviewable, version-controlled Markdown.

## Core Principles

- Treat documentation as part of the product surface, not as a separate afterthought.
- Keep source Markdown as the system of record. Generated sites, PDFs, or exports should not become the primary editable source unless the repository explicitly uses that model.
- Keep docs close to the product change they describe: feature work, bug fixes, API changes, UI changes, support learnings, and release communication should trigger doc review.
- Prefer frequent, focused updates over large periodic rewrites.
- Keep examples fictional unless public examples are explicitly approved.

## Plan the Change

Before editing, identify:

- The reader: end user, admin, developer, support lead, product manager, operator, or decision maker.
- The content type: task, concept, reference, FAQ, troubleshooting guide, changelog, release note, or user guide.
- The source of truth for product behavior: issue, pull request, release plan, UI, API contract, support case category, or approved product notes.
- The affected surfaces: Help Center page, user guide, API reference, onboarding flow, troubleshooting page, changelog, release note, or in-product copy.
- The reviewer needed: product, engineering, support, legal, security, localization, or no special reviewer.

If the source of truth is unclear, mark the missing fact as a placeholder instead of inventing behavior.

## Edit Locally

1. Create or update Markdown files in the public repository tree.
2. Keep each file focused on one primary user problem.
3. Use plain Markdown unless a richer format is required by the publishing system.
4. Reuse existing templates and headings when they fit.
5. Update related docs in the same change when a product behavior, API field, UI label, limitation, or release status changes.
6. Link to one canonical explanation instead of duplicating the same setup, warning, or reference table across many files.
7. Remove stale details when you add replacement guidance.

## Review

Before proposing a change, review for:

- Public-safety issues
- Broken links or missing files
- Unclear headings
- Placeholder text that should be resolved before publishing
- Inconsistent terminology
- Duplicate guidance that should be replaced with a link to the canonical page
- Stale screenshots, commands, UI labels, API fields, versions, regions, or limits
- Invalid JSON in test prompts

## Collaboration and Approval

- Use version control review for public documentation changes.
- Keep changes small enough that reviewers can check product accuracy and writing quality in one pass.
- Ask focused questions when facts are missing; do not ask reviewers to re-evaluate the whole document if only one fact is unknown.
- Treat contributions as drafts until a qualified reviewer confirms accuracy, risk language, and audience fit.
- For release-related docs, confirm the publication timing, affected users, breaking changes, and required user action.

## Suggested Checks

Run these checks when available:

```powershell
git status --short
git diff --check
git diff
```

For JSON files, use a JSON parser or editor validation before committing. For generated documentation sites, run the repository's link, build, or preview command when one exists.

## Change Size

Prefer small, focused updates:

- One skill improvement
- One new template
- One terminology update
- One example set
- One methodology update
- One product behavior change plus the docs directly affected by that change

Split a change when it mixes unrelated feature docs, style cleanup, and repository restructuring.

## Maintenance

- Assign an owner or review path for docs that describe critical setup, billing, security, permissions, data retention, or production operations.
- Use support tickets, search queries, page traffic, failed tasks, and reviewer feedback as signals for stale or confusing docs.
- Review high-risk docs after product launches, UI redesigns, API version changes, pricing changes, and recurring support issues.
- Keep limitations, prerequisites, and version information near the steps they affect.
- Retire or redirect obsolete pages instead of leaving them discoverable with outdated instructions.

## AI Agent Behavior

When an AI agent edits documentation in this repository:

1. Inspect the relevant public files before writing.
2. Keep the diff limited to the requested documentation task.
3. Use placeholders for unknown product behavior, UI labels, metrics, release dates, owners, and error causes.
4. Do not create public content from private-source notes unless it has been transformed into original rules, templates, or fictional examples.
5. Report the files changed, checks run, and any remaining unknowns.

## Commit Hygiene

Before committing:

1. Confirm `private-sources/` is ignored.
2. Confirm no private files are staged.
3. Review the public diff.
4. Commit only files that belong in the public repository.
