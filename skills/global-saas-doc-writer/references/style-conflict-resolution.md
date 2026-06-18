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

### Conversational Tone vs. Localization Safety

Use conversational language only when it stays grammatically clear. For content likely to be translated, favor complete sentences, standard word order, and explicit subjects.

Keep contractions if they improve naturalness and do not create ambiguity. Remove them in legal, compliance, security, or high-risk instructions if clarity improves.

### SEO Terms vs. Reader Clarity

Use search terms in headings when they match what readers look for, but define or explain unfamiliar acronyms in the body. Do not introduce a one-time acronym only to make the text look technical.

### Error Empathy vs. Blame

Use empathy without assigning fault. If the system cannot identify the cause, describe the symptom and recovery path instead of guessing.

Decision rule:

- If the product caused a serious failure, acknowledge the impact and give the next step.
- If the condition is external or unknown, state what happened and how to proceed.
- If the user action is required, describe the action without blaming the user.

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
