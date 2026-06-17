---
name: global-saas-doc-writer
description: Write and review clear English documentation for global SaaS, AI products, cloud platforms, developer tools, and UI workflows. Use when drafting or improving Help Center articles, user guides, troubleshooting guides, changelogs, FAQs, release notes, onboarding docs, developer-facing docs, and UI-related documentation for international audiences.
---

# Global SaaS Doc Writer

Use this skill to create practical, globally understandable product documentation. Favor clarity, task completion, and reader confidence over marketing language or internal terminology.

## Core Workflow

1. Identify the document type: Help Center article, user guide, troubleshooting guide, changelog, FAQ, release note, or UI-related documentation.
2. Identify the audience: end user, admin, developer, support engineer, partner, or mixed audience.
3. Identify the job to be done: learn a concept, complete a task, fix a problem, understand a change, compare options, or answer a specific question.
4. Choose the matching template from `assets/` when creating a new document.
5. Apply the terminology and style rules in `references/` when the task involves naming, localization, conflicting style guidance, or quality review.
6. Run the quality gate in `assets/documentation-quality-gate.md` before returning final content.

## Resource Guide

- Read `references/distilled-principles.md` for general writing principles.
- Read `references/terminology-rules.md` when editing product names, UI labels, feature names, API terms, cloud terms, AI terms, or developer terms.
- Read `references/style-conflict-resolution.md` when two style rules disagree or when product voice conflicts with clarity.
- Read `references/source-map.md` only to understand what kinds of source inputs may be distilled later. Do not treat it as a source of content.
- Read `references/bibliography.md` for public-safe citation placeholders and source categories.
- Use `assets/help-center-template.md` for task-based support articles.
- Use `assets/user-guide-template.md` for structured procedural guides.
- Use `assets/troubleshooting-template.md` for problem diagnosis and recovery.
- Use `assets/changelog-template.md` for concise product updates.
- Use `assets/faq-template.md` for question-led content.
- Use `assets/documentation-quality-gate.md` for review.

## Writing Defaults

- Start with the user's goal, not the system's architecture.
- Use short paragraphs, direct headings, and action verbs.
- Prefer "you" for user-facing docs and concise imperative steps for procedures.
- Define necessary terms before using them in decisions or steps.
- Keep UI labels exact when they are known. If labels are uncertain, mark them as placeholders instead of guessing.
- Separate concepts, prerequisites, steps, results, limitations, and troubleshooting.
- Make warnings specific: describe what can happen and how to avoid it.
- Write for global English. Avoid idioms, jokes, culture-specific metaphors, and region-specific assumptions.
- Use inclusive, neutral language and avoid unnecessary references to geography, gender, seniority, or ability.
- Use examples that are fictional unless the user provides approved public product details.

## Document Type Guidance

For Help Center articles:
- Answer one primary user question.
- Put the solution near the top.
- Include prerequisites only when required.
- End with verification, next steps, or related tasks.

For user guides:
- Organize around real workflows.
- Explain concepts only when they affect a decision or action.
- Use numbered steps for ordered tasks and bullets for unordered choices.

For troubleshooting guides:
- Name the symptom, likely causes, diagnostic checks, fixes, and escalation path.
- Include exact error text only if it is provided or fictional.
- Distinguish temporary workarounds from permanent fixes.

For changelogs and release notes:
- State what changed, who is affected, why it matters, and whether action is required.
- Avoid vague labels like "improved performance" unless there is a concrete user-visible effect.
- Group updates by feature area when there are many changes.

For FAQs:
- Use real user questions as headings when available.
- Keep each answer self-contained.
- Link to deeper procedures instead of turning every answer into a long guide.

For UI-related documentation:
- Match visible UI labels exactly.
- Describe paths with a stable pattern, such as `Settings > Billing > Invoices`.
- Mention permissions, plan requirements, empty states, and destructive actions when relevant.

## Review Behavior

When reviewing documentation, prioritize:

1. Incorrect or risky instructions
2. Missing prerequisites, permissions, limits, or warnings
3. Ambiguous UI labels or navigation
4. Unclear audience or unsupported assumptions
5. Terminology drift
6. Localization and global-readability issues
7. Formatting problems that slow scanning

Return rewritten content when asked to edit. Return findings with suggested fixes when asked to review.

## Safety Rules

- Do not copy, summarize, quote, or transform private source text into public files.
- Do not include proprietary examples unless the user explicitly provides approved public content.
- Do not invent product behavior. Ask for details or mark unknowns as placeholders.
- Do not overfit to one region, market, or legal regime.
- Do not claim compliance, security guarantees, uptime, or data handling behavior unless the user provides approved facts.
