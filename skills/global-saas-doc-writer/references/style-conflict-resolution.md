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

### Brevity vs. Completeness

Keep the main path short, but include prerequisites, permissions, limits, and expected results. Move edge cases into notes or troubleshooting sections.

### Exact UI Labels vs. Plain English

Use exact labels for actions and navigation. Explain unfamiliar labels in plain English nearby when needed.

Example:

1. Select `Create rule`.
2. In `Condition`, choose when the rule should run.

### Global English vs. Local Market Terms

Use global English by default. Keep local legal, billing, or tax terms only when they are required for accuracy.

### Technical Precision vs. User Comprehension

Use the precise term, then define it. Do not replace important technical terms with vague language.

Example:

Use "authentication token" if token behavior matters. Add a short definition for non-developer audiences.

### Consistency vs. Fixing a Bad Term

Follow official terminology when documenting a live UI. If the official term is confusing, use a short explanation instead of silently replacing it.

## Escalation Questions

Ask the user or mark a placeholder when:

- Product behavior is uncertain.
- A statement could imply a legal, security, privacy, or compliance guarantee.
- UI labels are missing or inconsistent.
- The document requires region-specific policy information.
- A change may be breaking or require migration.
