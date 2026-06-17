# Copyright and Reference Policy

This repository must remain public-safe.

## Core Rule

Do not copy, move, summarize, quote, or commit raw content from `private-sources/` into public files.

## Allowed Content

- Original rules written from scratch
- Original templates and checklists
- Fictional examples
- Approved public-source citations
- High-level source categories that do not identify private materials

## Disallowed Content

- Private source excerpts
- Close paraphrases of private text
- Proprietary examples, customer names, screenshots, tables, or diagrams
- Private file names, document titles, authors, or metadata
- Long excerpts from any copyrighted source
- Claims derived from sources that cannot be publicly cited or safely generalized

## Temporary Private Notes

Temporary notes from private-source review must stay outside the public repository.

Rules for temporary notes:

- Store them only in an approved private location.
- Keep them short and pattern-focused.
- Do not copy long passages, tables, screenshots, or examples into notes.
- Do not move notes into `skills/`, `methodology/`, or any other public folder.
- Do not commit notes, even if the notes are rough or incomplete.
- Delete or archive notes according to the local retention policy after distillation.

If a useful idea cannot be rewritten without relying on private wording, do not publish it yet.

## Approved Public Citations

Add citations only when the source is public, stable, and approved for use.

Approved citation entries may include:

- Source name
- Public URL
- Access date
- Short use category, such as "plain-language guidance" or "API style guidance"

Do not cite:

- Private files
- Unpublished drafts
- Internal wiki pages
- Customer documents
- Sources that require private access
- Public pages that include terms you are not allowed to reuse

Keep citations short. Do not add long excerpts from cited sources.

## Public Examples

Use fictional products by default. Fictional examples should avoid names that could be confused with real companies, customers, or products.

Acceptable fictional names:

- NimbusBoard
- AtlasSync
- ForgeCLI
- HelioDesk

## Review Before Commit

Before committing, check:

- `git diff --stat`
- `git diff`
- `git status`

Confirm that no private files were added and no public file contains private source content.
