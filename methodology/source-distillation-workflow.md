# Source Distillation Workflow

Use this workflow to turn reference materials into public-safe, original documentation guidance.

## Purpose

The goal is to extract reusable writing patterns without copying or revealing source content.

## Two-Pass Workflow

Use two separate passes so private-source review and public writing do not blend together.

### Pass 1: Private Pattern Notes

Keep this pass outside the public repository.

1. Confirm that the source is allowed for internal review.
2. Identify the source category, such as style guide, terminology list, support article, release note, or localization guidance.
3. Record only temporary private notes needed for distillation.
4. Identify broad patterns, such as heading structure, warning placement, terminology behavior, or task flow.
5. Remove source phrasing, source examples, source ordering, file names, and private metadata from any notes that will inform public work.
6. Delete or archive raw private notes according to the local retention policy before public work begins.

### Pass 2: Public Original Artifacts

Work only from sanitized broad patterns retained from Pass 1, not from source text or raw private notes.

1. Convert each pattern into an original rule, template, checklist, or decision framework.
2. Create fictional examples to demonstrate the rule.
3. Use generic source categories in public tracking files.
4. Check that no sentence, phrase, table, example, title, or proprietary detail came from the source.
5. Add only the original rule or template to the public repository.
6. Review the public diff before committing.

## Distillation Test

A public artifact passes the distillation test when:

- It cannot be used to reconstruct the source.
- It does not preserve source wording or sequence.
- It uses fictional or approved public examples.
- It stands alone as original guidance.
- It does not reveal private file names, document titles, authors, customers, or product details.

## Public-Diff Review Checklist

Before committing a public update, inspect the diff and confirm:

- No files under `private-sources/` are staged.
- No private file names, document titles, authors, customer names, or source metadata appear.
- No copied tables, screenshots, examples, headings, or distinctive source structure appear.
- No close paraphrase follows a source sentence by sentence.
- All examples are fictional or approved public examples.
- Any citation points to an approved public source, not a private file.
- New rules are written as original guidance that can stand without the source.
- Placeholder text is either intentional or clearly marked for later replacement.

Suggested local checks:

```powershell
git status --short
git diff --check
git diff
```

## Do Not Add

- Raw excerpts
- Paraphrases that follow the source sentence by sentence
- Source-specific examples
- Proprietary terms or internal labels
- Screenshots or copied tables
- Private file names or metadata
