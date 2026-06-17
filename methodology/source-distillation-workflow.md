# Source Distillation Workflow

Use this workflow to turn reference materials into public-safe, original documentation guidance.

## Purpose

The goal is to extract reusable writing patterns without copying or revealing source content.

## Workflow

1. Confirm that the source is allowed for internal review.
2. Identify the source category, such as style guide, terminology list, support article, release note, or localization guidance.
3. Record only the source category and review purpose in a private working note.
4. Identify broad patterns, such as heading structure, warning placement, terminology behavior, or task flow.
5. Convert each pattern into an original rule.
6. Create fictional examples to demonstrate the rule.
7. Check that no sentence, phrase, table, example, title, or proprietary detail came from the source.
8. Add only the original rule or template to the public repository.
9. Review the public diff before committing.

## Distillation Test

A public artifact passes the distillation test when:

- It cannot be used to reconstruct the source.
- It does not preserve source wording or sequence.
- It uses fictional or approved public examples.
- It stands alone as original guidance.
- It does not reveal private file names, document titles, authors, customers, or product details.

## Do Not Add

- Raw excerpts
- Paraphrases that follow the source sentence by sentence
- Source-specific examples
- Proprietary terms or internal labels
- Screenshots or copied tables
- Private file names or metadata
