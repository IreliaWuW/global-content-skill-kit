# Distilled Principles

These principles are original public-safe guidance for global SaaS, AI, cloud, and developer documentation.

## Audience First

- Name the reader before writing: end user, admin, developer, operator, support engineer, or decision maker.
- State the user goal early.
- Remove background information that does not help the reader decide, act, or understand risk.

## Global English

- Use plain international English.
- Avoid idioms, wordplay, sports metaphors, culture-specific references, and region-specific assumptions.
- Prefer concrete nouns and verbs over abstract phrasing.
- Keep sentences short enough to translate cleanly.
- Avoid stacking modifiers, such as "enterprise-grade cross-workspace policy enforcement capability."

## Task Clarity

- Put prerequisites before steps.
- Use numbered steps when order matters.
- State the expected result after important procedures.
- Include rollback or recovery guidance for risky actions.
- Make limits explicit: plan, role, region, quota, browser, version, or API requirement.

## Trust and Accuracy

- Do not imply guarantees that the product cannot prove.
- Use "can" for capability, "must" for requirements, and "should" for recommendations.
- Mark unknowns as placeholders instead of filling gaps with confident guesses.
- Separate current behavior from planned behavior.

## AI Product Documentation

- Explain what the AI feature does, what input it uses, and what output the user should verify.
- Include human review expectations for generated content, automation, or recommendations.
- Avoid implying the system has intent, emotions, or guaranteed correctness.
- Mention data handling, retention, or privacy only when approved facts are available.

## Cloud and Developer Documentation

- Include environment, version, permissions, and dependency assumptions.
- Prefer copy-ready examples when exact commands are known.
- Use placeholders consistently, such as `<workspace-id>` or `<api-key>`.
- Distinguish console steps, CLI steps, API requests, and SDK examples.
- Explain breaking changes and migration paths before optional enhancements.

## UI Documentation

- Use exact UI labels when known.
- Describe navigation paths consistently: `Settings > Members > Invite`.
- Explain disabled controls, empty states, confirmation dialogs, and destructive actions when relevant.
- Avoid describing visual position alone, such as "click the blue button on the right."

## Content Shape

- One document should solve one primary problem.
- Headings should describe the work or answer, not the writing process.
- Use tables only when comparison helps.
- Use notes sparingly and only when they prevent mistakes.
- End with a clear completion signal, next step, or escalation path.
