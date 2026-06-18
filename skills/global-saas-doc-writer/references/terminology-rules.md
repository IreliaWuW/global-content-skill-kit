# Terminology Rules

Use this file to keep product documentation consistent without importing proprietary terminology.

## General Rules

- Use the official product, feature, and UI names provided by the user.
- Preserve capitalization for branded names and UI labels.
- Do not create acronyms unless the acronym is already known to the audience.
- Define a term the first time it appears if the audience may not know it.
- Use one term for one concept throughout a document.
- Avoid internal team names, project names, or implementation labels in user-facing docs.
- Do not give a familiar word a special technical meaning unless the product already does and the document defines it.
- Do not create a new term when a common term already works.
- Research emerging technical terms before inventing names for new AI, cloud, or developer concepts.
- Avoid filler and vague catchalls such as "etc." Use a specific category, such as "device drivers, firmware, and other code."
- Do not use "please" in procedural steps. The imperative verb is enough.
- Avoid turning nouns into verbs when a clear verb exists, such as using "solve" instead of "solution" as a verb.

## Term Decision Flow

1. Use the exact product or UI term if the term appears in the product.
2. Use the audience's common term if it is accurate and not misleading.
3. Use a precise technical term if precision changes the user's action or risk.
4. Define the term in context if the audience may not know it.
5. Replace the term if it is internal-only, ambiguous, overloaded, or hard to translate.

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
| problem | issue as a synonym for problem |
| stopped responding | crashed, died, failed, unless the technical condition is truly a failure |
| keyboard shortcut | hot key, accelerator key, speed key |
| start or turn on | boot as a verb for general audiences |

## AI Terms

- Prefer "AI-generated" when output is produced by an AI feature.
- Use "suggestion", "draft", or "recommendation" only when that matches product behavior.
- Avoid "the AI understands", "the AI knows", or "the AI decides" unless describing a user-facing conceptual model with care.
- State that users should review generated output when accuracy matters.
- Identify automation honestly. Do not imply the user is interacting with a person.
- Use "prompt" for the user input sent to an AI feature when the product uses that concept.
- Avoid human traits for AI, bots, devices, or services. Describe observable behavior instead.
- Do not use broad labels like "intelligent" or "smart" unless the product uses them and the value is concrete.

## Cloud Terms

- Use "region" for deployment geography and "zone" only when the platform exposes zones.
- Use "quota" for a hard allocation and "limit" for a product boundary.
- Use "resource" only when the product or platform treats the item as a managed object.
- Distinguish authentication from authorization.
- Avoid inventing new `-aaS` acronyms. Describe what the service provides instead.
- Use "cloud services", "cloud platform", or the specific service name when "the cloud" is too vague.
- Define specialized cloud terms on first use for mixed or admin audiences.

## Developer Terms

- Use "API key", "access token", and "secret" precisely.
- Do not expose example credentials that look real.
- Use angle-bracket placeholders for user-specific values, such as `<project-id>`.
- Use backticks for code, CLI commands, file paths, API fields, and literal values.
- Preserve required capitalization for code, API fields, environment variables, command options, and language keywords.
- Format command-line options and flags as code.
- Name exceptions and error codes exactly when known, then describe the condition that triggers them.
- Include data type, default value, and permission requirements when they change how the user implements the feature.
- In running text, identify code-like names by type when needed: command, option, parameter, method, class, field, or environment variable.
- In command instructions, show the command exactly as the user must enter it and explain variables, parameters, and options immediately after the example.
- Preserve case for case-sensitive commands. Use lowercase only when the command language is not case-sensitive and local convention supports it.

## UI Label Handling

- If the exact UI label is known, use it exactly.
- If the label is unknown, use a placeholder like `[Button label]`.
- Do not translate UI labels unless the task is explicitly localization-related.
- Do not invent menu paths. Mark uncertain paths as placeholders.
- Use `>` only for a simple, sequential UI path where each item is selected in order.
- Put spaces around `>` in UI paths: `Settings > Billing > Invoices`.
- Do not mix different interaction types in one compressed path if the user must open, enter, choose, or confirm along the way.
- Do not include label punctuation such as a trailing colon or ellipsis unless it is needed to identify the label.
- Refer to the named UI area when possible, such as a field, pane, table, view, page, dialog, or menu.
- Avoid generic wording like "in the UI" when a specific control or location is known.

## UI Action Verbs

| Use | For |
| --- | --- |
| open | Apps, files, folders, panes, dialogs, menus, and links that open something |
| close | Apps, files, folders, panes, dialogs, and windows |
| go to | A location in the UI, documentation, console, or product area |
| select | UI options, values, links, menu items, and buttons |
| enter | Text, values, commands, prompts, or other user-provided input |
| clear | Removing a selection from a checkbox or field |
| choose | A user preference or option set |
| turn on / turn off | Toggles and binary settings |

Avoid "click", "right-click", "tap", "swipe", and similar input-specific verbs unless the input method is the point of the instruction.

## Acronyms and Abbreviations

- Spell out an unfamiliar acronym on first use, then use the acronym consistently.
- Do not introduce an acronym that appears only once unless search requirements justify it.
- Avoid first-use acronyms in headings unless the acronym is the user's expected search term.
- Use "a" or "an" based on pronunciation, not spelling.
- Make acronym plurals with a lowercase `s` when needed.
- Avoid possessive acronym forms unless the acronym names a person, company, or organization.
- In machine-translated content, be careful with acronyms that are also common English words.
- Use one form for each abbreviation within a document. Do not switch between versions with periods and versions without periods.
- Replace Latin abbreviations with plain English in global user docs when clarity improves, such as "for example" instead of "e.g." and "that is" instead of "i.e."
- Do not abbreviate product features, roles, or workflow names only to save space. Use an abbreviation only when the audience already searches for it or the product UI uses it.

## Capitalization and Punctuation

- Use sentence-style capitalization by default.
- Capitalize proper nouns, product names, API names, and UI labels as approved or as shown in the product.
- Do not use all uppercase for emphasis.
- Do not use all lowercase as a style choice unless the code, brand, or product requires it.
- Use one space after sentence punctuation.
- Prefer short sentences over semicolons and heavily punctuated clauses.
- Use a serial comma in lists of three or more items.
- Avoid slashes to mean "or"; write the choice clearly.
- Use question marks sparingly in documentation headings. Prefer answer-led headings when the reader needs a fix.
- Use symbols in running text only when the symbol itself matters, such as a wildcard, operator, key, or literal value.
- For global money amounts, prefer ISO currency codes when a local symbol could be ambiguous.
- Do not add thousands separators to values that users must enter literally if the separator would cause an error.
- Keep punctuation outside placeholders unless the punctuation is part of the value.
- Avoid punctuation after standalone headings, short labels, table headings, and UI labels.
- Use colons to introduce examples, tables, and lists when the lead-in points forward to the content.
- Avoid semicolon-heavy sentences. In product docs, split the sentence or use a list when the relationship is complex.
- Use hyphens, dashes, and minus signs consistently. Do not use a hyphen as a substitute for a minus sign or a range if precision matters.

## Contractions

- Common contractions can make user-facing content sound natural.
- Do not mix a contraction and its spelled-out form in the same short UI flow.
- Avoid awkward or ambiguous contractions.
- Do not use contractions when they could reduce clarity for legal, security, compliance, or high-risk instructions.

## Dates, Times, and Numbers

- Use one date style within a document.
- Spell out month names when a numeric date could be ambiguous.
- Do not mix 12-hour and 24-hour time formats in the same document.
- Put a leading zero before a decimal value less than 1.
- Use numerals for exact values, percentages, ratios, versions, slots, labels, and data entry values.
- Rewrite a sentence that starts with a numeral unless spelling out the number is clearer.
- Use one percentage style in a document: match the product UI in UI docs, prefer `%` in tables and metric labels, and use words in prose only when that is the local convention.
- Put the unit in the column heading when every table value uses the same unit.
- Define whether a range is inclusive or exclusive when the distinction changes product behavior.
- Keep units and symbols attached to the number they modify. Do not make users infer whether a unit applies to every value in a list or table.
- Preserve exact version numbers, model names, API versions, and metric labels even when they break the general number style.

## Consistency Check

Before finalizing, scan for:

- Multiple names for the same feature
- Mixed capitalization of the same label
- Acronyms that are not defined
- Internal terms that should be replaced
- Placeholders that should be filled or removed
- UI action verbs that assume a mouse, touch, or keyboard when the instruction should be input-neutral
- Words used with multiple meanings in the same document
- Command, parameter, or option names that are not identified by type
- Generic UI references that should name a specific field, pane, table, view, or control
- Mixed styles for percentages, units, ranges, dates, and abbreviations
- Punctuation that could be copied into a command, value, placeholder, UI label, or API field by mistake
- Table headings that omit units or use a different grammatical pattern from related headings
- Cross-references that say only "above", "below", "earlier", "later", or "this section"
