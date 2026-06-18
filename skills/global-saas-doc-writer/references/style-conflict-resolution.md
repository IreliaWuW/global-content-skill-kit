# Style Conflict Resolution

Use this decision framework when style rules, product voice, localization needs, and reader safety point in different directions.

## Priority Order

1. Correctness and user safety
2. Legal, security, privacy, and compliance requirements supplied by the user
3. Product behavior and UI truth
4. Accessibility and global readability
5. Task completion
6. Brand voice
7. Local preference or writer preference

## Common Conflicts

### Brand Voice vs. Clarity

Choose clarity when expressive language makes the instruction harder to follow. Keep personality in introductions and summaries, not in warnings, error recovery, or ordered steps.

For serious contexts such as billing, security, privacy, data loss, account access, or production incidents, use a calm and direct tone. Do not use humor or celebratory language.

### Brevity vs. Completeness

Keep the main path short, but include prerequisites, permissions, limits, and expected results. Move edge cases into notes or troubleshooting sections.

Do not remove articles, clarifying words, or verbs if the shorter version becomes harder to translate or easier to misread.

### Exact UI Labels vs. Plain English

Use exact labels for actions and navigation. Explain unfamiliar labels in plain English nearby when needed.

Example:

1. Select `Create rule`.
2. In `Condition`, choose when the rule should run.

If the UI label is unclear but live, keep the label and explain its effect. Do not silently rename the UI in the docs.

### Global English vs. Local Market Terms

Use global English by default. Keep local legal, billing, or tax terms only when they are required for accuracy.

Use local terms only with approved region-specific context. If availability, law, pricing, or product behavior differs by region, mark the statement as a placeholder or ask for facts.

### Technical Precision vs. User Comprehension

Use the precise term, then define it. Do not replace important technical terms with vague language.

Example:

Use "authentication token" if token behavior matters. Add a short definition for non-developer audiences.

### Consistency vs. Fixing a Bad Term

Follow official terminology when documenting a live UI. If the official term is confusing, use a short explanation instead of silently replacing it.

### Input-Neutral Instructions vs. Platform Accuracy

Use input-neutral verbs when the same task works with mouse, touch, keyboard, voice, or assistive technology. Use input-specific verbs only when the input method changes the action.

Decision rule:

- Use `select` for general UI actions.
- Use `click`, `tap`, `press`, or keyboard names only when the product requires that method.
- Add keyboard or accessible alternatives when interaction details matter.

Source conflict to resolve: some enterprise GUI guidance uses mouse-specific verbs for particular controls. In this skill, keep input-neutral verbs as the default for global SaaS docs. Use mouse-specific verbs only when the product interaction is truly mouse-only, when documenting a hardware or desktop-specific action, or when exact UI behavior would be misleading without the input method.

### Conversational Tone vs. Localization Safety

Use conversational language only when it stays grammatically clear. For content likely to be translated, favor complete sentences, standard word order, and explicit subjects.

Keep contractions if they improve naturalness and do not create ambiguity. Remove them in legal, compliance, security, or high-risk instructions if clarity improves.

### Sentence-Style vs. Headline-Style Headings

Use sentence-style headings by default because they are easier to apply consistently across Help Center articles, release notes, FAQs, and troubleshooting guides.

Use headline-style headings only when an existing documentation set, brand system, or publishing surface already requires them. Do not mix heading styles in one article or in a repeated set of release notes.

Decision rule:

- Product documentation default: sentence-style headings.
- Existing branded surface: follow the surface if it is already consistent.
- API, command, model, UI label, or product name in a heading: preserve required capitalization.

### SEO Terms vs. Reader Clarity

Use search terms in headings when they match what readers look for, but define or explain unfamiliar acronyms in the body. Do not introduce a one-time acronym only to make the text look technical.

### Error Empathy vs. Blame

Use empathy without assigning fault. If the system cannot identify the cause, describe the symptom and recovery path instead of guessing.

Decision rule:

- If the product caused a serious failure, acknowledge the impact and give the next step.
- If the condition is external or unknown, state what happened and how to proceed.
- If the user action is required, describe the action without blaming the user.

### Note or Warning vs. Normal Section

Use a labeled note, requirement, restriction, or warning only when the label changes how the reader should act. If the content is longer than one paragraph or contains multiple ideas, make it a normal section with a clear heading.

Place risk guidance before the risky step. Do not bury restrictions after the user has already completed the action.

### Link vs. Repeat

Link to related material when it is long, reusable, or maintained elsewhere. Repeat a short prerequisite, restriction, or parameter detail only when leaving the page would interrupt the task.

If content is repeated in multiple places, keep a maintenance plan or prefer linking.

### Editorial Correctness vs. Copyable Accuracy

In commands, code, API fields, UI labels, placeholders, file paths, and data-entry values, copyable accuracy wins over general punctuation style.

Decision rule:

- Do not add punctuation that users might copy into a command or value unless it is part of the literal value.
- If a sentence needs punctuation after a code literal, rewrite the sentence when the punctuation could be mistaken for part of the value.
- Keep exact capitalization and symbols for UI labels, API fields, model names, versions, and metrics.

### Percent Symbol vs. Percent Word

Use the form that best preserves product truth and scanability.

Decision rule:

- Match the product UI, API, or metric label when documenting a visible value.
- Use `%` in tables, dashboards, metric labels, and release notes when compact comparison matters.
- Use a word form in prose only when the documentation set has chosen that convention and it does not conflict with the product UI.

### Topic Purity vs. Help Center Convenience

Enterprise topic guidance often separates task, concept, and reference content. Help Center articles can combine them when that helps the reader finish one job.

Decision rule:

- Keep the main article task-led.
- Add only the concept or reference details needed to complete the task.
- Move deeper explanations, API details, and option lists into separate sections or related articles.

### Source-Specific Rule vs. General Skill Rule

If a source rule depends on a specific company's brand voice, product names, font family, UI system, or word list, mark it as source-specific, do not copy directly. Convert only the portable decision behind it.

Examples of portable decisions:

- Prefer scannable content over dense paragraphs.
- Use exact UI labels.
- Define audience-specific technical terms.
- Avoid overclaiming.

Examples of non-portable rules:

- A named brand voice formula
- A company font requirement
- A proprietary AI or cloud naming rule

## Escalation Questions

Ask the user or mark a placeholder when:

- Product behavior is uncertain.
- A statement could imply a legal, security, privacy, or compliance guarantee.
- UI labels are missing or inconsistent.
- The document requires region-specific policy information.
- A change may be breaking or require migration.
- A source rule appears tied to a specific brand, product, legal requirement, or internal word list.
- A claim uses words like "always", "never", "guaranteed", "secure", "compliant", "best", or "automatic" without approved support.
- A warning, limitation, or prerequisite changes whether the user can safely complete the task.
- A command, option, API field, or data-entry value might be case-sensitive or entered literally.
