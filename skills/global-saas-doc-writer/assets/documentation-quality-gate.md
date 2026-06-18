# Documentation Quality Gate

Use this checklist before publishing or returning documentation.

## Source Safety

- No content was copied, quoted, summarized, or closely paraphrased from `private-sources/`.
- No private file names, document titles, authors, customers, screenshots, tables, or metadata appear.
- Examples are fictional or approved public examples.
- Public tracking files use broad source categories, not private source identifiers.
- Any citation points to an approved public source.
- Temporary private notes were not moved into the public repository.

## Docs-as-Code Maintainability

- The change updates every affected public doc type, such as Help Center article, user guide, troubleshooting guide, reference page, changelog, or release note.
- The factual source of truth is known or the missing fact is marked as a placeholder.
- The diff is focused enough for a reviewer to verify product accuracy and writing quality.
- Repeated setup, warning, reference, or policy content links to a canonical page instead of duplicating guidance.
- Stale UI labels, commands, API fields, screenshots, versions, regions, limits, or release dates were removed or marked for review.
- Release-related content states affected users, behavior change, required action, and publication timing when known.
- Required product, engineering, support, legal, security, or localization review is identified for high-risk content.
- Available repository checks, such as formatting, link validation, build preview, or JSON validation, were run or listed as not run.

## Accuracy

- The document does not invent product behavior.
- UI labels, paths, commands, API fields, and configuration names are exact or clearly marked as placeholders.
- Prerequisites, permissions, limits, plans, regions, and versions are included when relevant.
- Risky or destructive actions include consequences and recovery guidance.
- Error causes are stated only when known.
- Claims about reliability, accuracy, security, compliance, availability, and automation are supported by approved facts.
- AI-generated outputs, suggestions, or automations include review expectations when accuracy matters.

## Usefulness

- The reader's goal is clear in the title or opening.
- The main answer or procedure appears early.
- Steps are ordered and testable.
- Expected results are included after important actions.
- Troubleshooting or escalation guidance exists when failure is likely.
- The document uses the smallest useful format for the task.
- The first screenful contains the answer, required setup, or first action.
- Tables are used for comparisons, options, diagnostics, or branching paths rather than decorative layout.
- Each topic or article can stand alone for a reader who arrives from search.
- Conceptual and reference details support the task instead of burying it.

## Procedures and UI

- Each step has one primary action unless two short actions happen in the same UI location.
- Steps start with imperative verbs.
- The location comes before the action when the reader could be unsure where to act.
- Completion actions such as save, apply, confirm, deploy, restart, or verify are included.
- UI paths use exact labels and consistent separators, such as `Settings > Billing > Invoices`.
- Instructions use input-neutral verbs unless a mouse, touch, keyboard, or voice action is required.
- Keyboard or accessible alternatives are included when interaction details matter.
- Visual position is not the only locator for an action or control.
- Optional and conditional steps are clearly marked.
- The procedure ends at the completed task and does not drift into another workflow.
- Specific UI areas, fields, panes, views, or tables are named when known.

## Global Readability

- Sentences are direct and easy to translate.
- The text avoids idioms, cultural references, jokes, and unnecessary metaphors.
- Terms are defined before they are used in decisions.
- Examples are fictional or approved public examples.
- Sentences use standard word order where possible.
- Articles and clarifying words are included when they prevent ambiguity.
- Dates, numbers, and abbreviations are safe for a global audience.
- Modifier stacks are rewritten as clauses or shorter sentences.
- The same word is used for the same concept.
- Date, time, number, and currency formats are consistent and unambiguous.
- Values that users must enter literally do not include punctuation that would cause errors.

## Structure

- Headings describe tasks, decisions, or answers.
- Paragraphs are short.
- Lists are parallel and easy to scan.
- Tables are used only when comparison helps.
- Notes and warnings are specific and limited.
- Heading levels, not manual formatting, show hierarchy.
- Heading capitalization is sentence-style unless a product, API, or language convention requires otherwise.
- A table is introduced by a sentence that explains what the table contains.
- Long procedures are split into phases or separate tasks.
- List items are parallel and do not rely on the lead-in sentence continuing after the list.
- Long notes are converted into normal sections.
- Inline links are necessary at that point in the task, and link text describes the destination.

## Editorial Consistency

- Heading capitalization is consistent across the document and follows sentence style unless an approved surface requires another style.
- Similar list items use the same grammatical pattern and punctuation style.
- Colons, commas, semicolons, hyphens, dashes, and sentence punctuation are used consistently.
- Punctuation is not attached to copied values, commands, placeholders, UI labels, API fields, or code literals in a way that users could copy by mistake.
- Percentages, units, ranges, dates, and abbreviations use one style unless the UI, API, or code requires an exact form.
- Tables have clear column headings, units where needed, and a lead-in or caption when the table needs context.
- Empty table cells, missing values, and placeholder values are explained or marked for review.
- Cross-references use descriptive link text or target titles instead of only "above", "below", "earlier", "later", or "this section".
- Examples are labeled, fictional or approved, and do not look like real credentials, customer data, ticket IDs, or production values.

## Terminology

- Product names, feature names, and UI labels are consistent.
- Acronyms are defined or removed.
- Internal names and implementation labels are removed.
- Placeholders are consistent and easy to replace.
- Acronyms are not introduced for one-time use unless search requirements justify them.
- Code, commands, API fields, flags, environment variables, and literals use code formatting.
- Developer reference content includes required types, defaults, exceptions, errors, and permissions when relevant.
- AI, bot, device, or service descriptions avoid unsupported human traits.
- Command examples explain variables, parameters, and options immediately after the syntax.
- Code-like terms in running text are identified by type when the name alone could be unclear.
- Vague catchalls such as "etc." are replaced with a specific category or removed.

## Error and Troubleshooting Language

- The symptom is separated from the likely cause and fix.
- The text does not blame the user.
- Apologies are reserved for serious product-owned failures.
- Recovery steps are concrete and ordered.
- Escalation guidance lists the information support needs.
- Temporary workarounds are labeled as temporary.
- Error messages describe the specific problem instead of saying only that an error occurred.
- Message explanations do not repeat the message text without adding cause, consequence, or recovery guidance.
- Restrictions and requirements appear before the blocked or risky action.

## Final Review

- No raw private source content appears in the document.
- No long excerpts from any source appear in the document.
- No proprietary examples appear unless explicitly approved.
- Claims about security, privacy, compliance, uptime, or legal behavior are supported by approved facts.
- Source-specific rules are either excluded or marked as source-specific, do not copy directly.
