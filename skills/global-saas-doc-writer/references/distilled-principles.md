# Distilled Principles

These principles are original public-safe guidance for global SaaS, AI, cloud, and developer documentation.

## Audience First

- Name the reader before writing: end user, admin, developer, operator, support engineer, or decision maker.
- State the user goal early.
- Remove background information that does not help the reader decide, act, or understand risk.
- Plan content around four questions before drafting: who is reading, what they need to do, how urgent the need is, and what format helps them finish fastest.
- Put the outcome or decision before the product mechanism. Explain architecture only when it changes what the reader should do.
- Make the next action visible in the first screenful: start with the answer, setup requirement, or first step.
- Choose the smallest useful format. A short answer, table, or checklist is better than a procedure when there is no ordered task.
- Make each topic meaningful on its own. A reader who lands from search should know the audience, goal, and next action without reading a previous page.

## Global English

- Use plain international English.
- Avoid idioms, wordplay, sports metaphors, culture-specific references, and region-specific assumptions.
- Prefer concrete nouns and verbs over abstract phrasing.
- Keep sentences short enough to translate cleanly.
- Avoid stacking modifiers, such as "enterprise-grade cross-workspace policy enforcement capability."
- Use standard sentence order when possible: subject, verb, object.
- Include articles and clarifying words when they help translation, such as "the", "that", and "who".
- Use the same word for the same concept. Do not rotate synonyms for variety.
- Avoid date formats that can be read in multiple ways. Spell out month names when the date might be global.
- Avoid abbreviations in localized content unless they are standard for the audience or defined in an approved glossary.
- Keep adjectives and adverbs close to the words they modify. Pay special attention to words like "only" and "required".
- Replace long modifier chains with a clause or sentence.

## Task Clarity

- Put prerequisites before steps.
- Use numbered steps when order matters.
- State the expected result after important procedures.
- Include rollback or recovery guidance for risky actions.
- Make limits explicit: plan, role, region, quota, browser, version, or API requirement.
- Use one primary action per procedural step unless two short actions happen in the same UI location.
- Start procedural steps with an imperative verb.
- Include the location before the action when the reader might not know where to act.
- Include the action that completes the task, such as saving, applying, confirming, deploying, or restarting.
- Keep procedures short enough to scan. Split long workflows into phases or separate tasks.
- Use tables for alternative paths, input methods, options, or branching decisions.
- Do not rely on visual position alone. Replace "on the right" with the control name, section name, or path.
- Mark optional and conditional steps explicitly at the start of the step.
- Keep explanations inside the step they support. Do not create a separate step that only explains the previous action.
- End a procedure at the completed task. Point to the next task instead of continuing into a different workflow.

## Trust and Accuracy

- Do not imply guarantees that the product cannot prove.
- Use "can" for capability, "must" for requirements, and "should" for recommendations.
- Mark unknowns as placeholders instead of filling gaps with confident guesses.
- Separate current behavior from planned behavior.
- Do not invent a cause for an error. State the cause only when the product can identify it or the user has provided it.
- In error recovery, state what happened, what the user can do next, and what information to collect if escalation is needed.
- Use passive voice sparingly when it prevents blaming the user or avoids an awkward sentence.
- Reserve apologies for serious product-owned failures. For external conditions, be direct and helpful.
- Avoid words that overpromise ease, speed, completeness, intelligence, or reliability unless approved evidence supports the claim.
- State restrictions, limitations, and required authority before the user reaches the blocked action.
- When a warning or limitation affects only one step, place it immediately before that step.

## AI Product Documentation

- Explain what the AI feature does, what input it uses, and what output the user should verify.
- Include human review expectations for generated content, automation, or recommendations.
- Avoid implying the system has intent, emotions, or guaranteed correctness.
- Mention data handling, retention, or privacy only when approved facts are available.
- Tell users when they are interacting with automation rather than a person.
- Explain the AI feature's useful boundary: what it is designed to help with and what it cannot do.
- Provide an escalation or fallback path when AI output is missing, low quality, or outside the feature's scope.
- Plan for imperfect user input, such as misspellings, vague prompts, and unsupported requests.
- Use serious, brief wording for AI features that affect billing, security, legal review, privacy, or production systems.

## Cloud and Developer Documentation

- Include environment, version, permissions, and dependency assumptions.
- Prefer copy-ready examples when exact commands are known.
- Use placeholders consistently, such as `<workspace-id>` or `<api-key>`.
- Distinguish console steps, CLI steps, API requests, and SDK examples.
- Explain breaking changes and migration paths before optional enhancements.
- For reference docs, use a predictable structure so developers can compare APIs, options, events, errors, and permissions quickly.
- Describe exceptions, error codes, and permissions with the condition that triggers them.
- Remove implementation details, internal comments, and generated-code artifacts that do not help the user.
- Format code-related elements consistently and preserve the capitalization required by the API, CLI, SDK, or language.
- Explain default values, provider-specific behavior, and destructive options before showing examples that use them.
- For command syntax, explain parameters and options immediately after the syntax, in the same order unless alphabetical order helps scanning.
- For reference pages, keep explanations brief and factual. Move conceptual background and task steps to separate sections or linked topics.

## UI Documentation

- Use exact UI labels when known.
- Describe navigation paths consistently: `Settings > Members > Invite`.
- Explain disabled controls, empty states, confirmation dialogs, and destructive actions when relevant.
- Avoid describing visual position alone, such as "click the blue button on the right."
- Prefer input-neutral verbs for UI actions, such as "select", "open", "go to", "enter", "clear", and "turn on".
- Use mouse-specific, touch-specific, or keyboard-specific verbs only when the input method matters.
- Document keyboard or accessible alternatives when a task depends on interaction, shortcuts, or gestures.
- Do not add UI element types, such as "button" or "checkbox", unless the label alone is ambiguous.
- Omit UI label end punctuation, such as an ellipsis or colon, unless it is required to identify the label.
- Refer to the specific UI area, field, pane, view, or table when possible instead of saying only "the UI" or "the interface."

## Content Shape

- One document should solve one primary problem.
- Headings should describe the work or answer, not the writing process.
- Use tables only when comparison helps.
- Use notes sparingly and only when they prevent mistakes.
- End with a clear completion signal, next step, or escalation path.
- Use heading levels to show hierarchy instead of manual formatting.
- Keep headings short and parallel when they appear in a set.
- Use sentence-style capitalization for headings and labels unless product, brand, API, or language conventions require otherwise.
- Limit punctuation in headings and short labels. Save sentence punctuation for sentences.
- Put a short description before a table so the reader knows what the table is for.
- Separate task, concept, and reference content when the document becomes dense. Tasks tell users how to act, concepts explain what to understand, and reference sections provide lookup details.
- Keep lists short and parallel. If a list grows long, group the items or use a table.
- Do not make a list item continue the lead-in sentence after the list. Each item should stand on its own as a phrase or sentence.
- Use inline links only when the reader must leave the current topic at that point. Otherwise, use related links or next steps.
- Use descriptive link text. Do not use "click here."

## Editorial Consistency

- Use one heading-capitalization style within a documentation set. For this skill, sentence-style headings are the default unless product, API, or brand rules require another style.
- Keep punctuation patterns consistent across similar content types, such as steps, list items, table cells, captions, and release note entries.
- Use a colon before a list only when the lead-in introduces the list cleanly. Do not force a colon after a heading or fragment.
- Do not add commas, semicolons, or periods to copied values, commands, code literals, API fields, or UI labels if users might include the punctuation by mistake.
- Keep list items grammatically parallel. Do not mix commands, noun phrases, and full sentences in one list unless the list is intentionally grouped.
- Use terminal punctuation consistently in vertical lists: either punctuate every full-sentence item or omit punctuation from short fragments.
- Put units in table headings when all values in the column use the same unit, such as `Duration (ms)` or `Storage (GB)`.
- Use one form for percentages, units, ranges, and abbreviations within the same document unless the UI, API, or code requires a different form.
- Make cross-references durable. Link to the target title or task instead of relying on "above", "below", "later", or visual position.
- Add a short caption, title, or lead-in when a table, screenshot, or example needs context to stand on its own.
- Label examples clearly and use placeholders when copied values would otherwise look real, private, or reusable in production.
- Keep an editorial decision log or terminology file for repeated choices, such as capitalization, abbreviations, product terms, units, punctuation, and link text.

## Docs-as-Code and Maintainability

- Treat documentation changes as product changes: review the affected Help Center pages, guides, reference pages, changelogs, and release notes when behavior changes.
- Keep Markdown source as the editable record unless the repository defines another source of truth.
- Make small, reviewable documentation updates close to the product work that caused them.
- Identify the source of truth for each factual claim, such as the UI, API schema, release plan, ticket, product note, or approved owner.
- Use placeholders for unknown release dates, owners, metrics, UI labels, limits, or behavior instead of guessing.
- Update related docs together when one change affects setup, UI paths, API fields, permissions, troubleshooting, or release communication.
- Link to a canonical explanation instead of copying the same setup, warning, or reference table into multiple docs.
- Remove or redirect stale content when replacement guidance exists.
- Use support tickets, search behavior, page traffic, failed tasks, and reviewer feedback as signals for docs that need maintenance.
- Treat community or cross-functional contributions as drafts until product accuracy and publication readiness are reviewed.
- Keep build, preview, link, and validation checks documented in the repository when they are required for publishing.
- Do not make generated output, exported PDFs, or copied website pages the maintained source unless the repository explicitly requires it.

## Notes, Warnings, and Limitations

- Use notes sparingly for information that prevents a mistake or explains a real constraint.
- Give notices meaningful labels, such as `Requirement`, `Restriction`, `Important`, or `Tip`, when the label helps the reader decide how to act.
- If a note grows beyond one paragraph, turn it into a normal section with a heading.
- Put risk notices before the action that creates the risk.
- Distinguish informational notes from restrictions, data-loss risks, security risks, and physical-safety risks.

## Source-Specific Boundaries

These ideas appeared tied to the source owner's brand, products, or internal style choices. Treat them as source-specific, do not copy directly:

- Brand voice formulas and named voice attributes
- Company-specific font and layout requirements
- Product-specific AI naming rules
- Company-specific cloud initiative names
- Company-specific A-Z word-list entries that do not generalize to SaaS, AI, cloud, or developer documentation
- Company-specific DITA tag rules, book-front-matter rules, index-entry rules, and hardware safety notice formatting
- Company-specific publishing toolchains, repository hosting preferences, contribution processes, or documentation staffing formulas
- Academic citation systems, manuscript preparation rules, indexing methods, and book-production details that do not help SaaS, cloud, AI, or developer documentation
