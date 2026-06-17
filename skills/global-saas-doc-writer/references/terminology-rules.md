# Terminology Rules

Use this file to keep product documentation consistent without importing proprietary terminology.

## General Rules

- Use the official product, feature, and UI names provided by the user.
- Preserve capitalization for branded names and UI labels.
- Do not create acronyms unless the acronym is already known to the audience.
- Define a term the first time it appears if the audience may not know it.
- Use one term for one concept throughout a document.
- Avoid internal team names, project names, or implementation labels in user-facing docs.

## Preferred Generic Terms

| Use | Avoid |
| --- | --- |
| workspace | tenant, org object, container, instance, unless those are official labels |
| member | user seat, account holder, actor, unless role precision is needed |
| admin | super user, owner-type user, power user |
| sign in | log in, login as a verb |
| setup as a noun | set up as a noun |
| set up as a verb | setup as a verb |
| delete | destroy, kill, remove forever |
| turn on | enable only when the UI uses "Enable" |
| turn off | disable only when the UI uses "Disable" |

## AI Terms

- Prefer "AI-generated" when output is produced by an AI feature.
- Use "suggestion", "draft", or "recommendation" only when that matches product behavior.
- Avoid "the AI understands", "the AI knows", or "the AI decides" unless describing a user-facing conceptual model with care.
- State that users should review generated output when accuracy matters.

## Cloud Terms

- Use "region" for deployment geography and "zone" only when the platform exposes zones.
- Use "quota" for a hard allocation and "limit" for a product boundary.
- Use "resource" only when the product or platform treats the item as a managed object.
- Distinguish authentication from authorization.

## Developer Terms

- Use "API key", "access token", and "secret" precisely.
- Do not expose example credentials that look real.
- Use angle-bracket placeholders for user-specific values, such as `<project-id>`.
- Use backticks for code, CLI commands, file paths, API fields, and literal values.

## UI Label Handling

- If the exact UI label is known, use it exactly.
- If the label is unknown, use a placeholder like `[Button label]`.
- Do not translate UI labels unless the task is explicitly localization-related.
- Do not invent menu paths. Mark uncertain paths as placeholders.

## Consistency Check

Before finalizing, scan for:

- Multiple names for the same feature
- Mixed capitalization of the same label
- Acronyms that are not defined
- Internal terms that should be replaced
- Placeholders that should be filled or removed
