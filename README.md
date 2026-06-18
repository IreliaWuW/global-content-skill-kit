# Global Content Skill Kit

Public-safe, docs-as-code materials for an AI documentation-writing skill.

## What this is

This repository contains the `global-saas-doc-writer` skill: a reusable instruction set that helps an AI agent draft, revise, and review English product documentation for global SaaS, AI products, cloud platforms, and developer tools.

The repo is organized like a small documentation system, not a single prompt. It includes the skill file, templates, examples, reference rules, methodology notes, and a documentation quality gate.

Start here:

- [Skill instructions](skills/global-saas-doc-writer/SKILL.md)
- [Documentation quality gate](skills/global-saas-doc-writer/assets/documentation-quality-gate.md)
- [Before and after examples](skills/global-saas-doc-writer/examples/before-after-examples.md)

## Who this is for

This repo is for people who want AI-assisted documentation that is structured, reviewable, and safe for public product docs:

- Documentation writers
- Product managers
- Support leads
- Developer relations teams
- Founders and operators at SaaS companies
- AI agents working in a docs-as-code workflow

## What the current skill can do

The current `global-saas-doc-writer` skill can help produce or review:

- Help Center articles
- User guides
- Troubleshooting guides
- Changelogs
- Release notes
- FAQs
- UI-related documentation
- Developer-facing documentation
- Docs-as-code update plans
- Editorial consistency reviews

It focuses on global readability, accurate product behavior, terminology consistency, UI label handling, troubleshooting language, changelog clarity, release communication, and source-safe documentation workflows.

## Quick start

1. Open [skills/global-saas-doc-writer/SKILL.md](skills/global-saas-doc-writer/SKILL.md).
2. Choose the document type you want to create or review.
3. Start from a template in [assets](skills/global-saas-doc-writer/assets/) when useful.
4. Compare your output with the demos in [examples](skills/global-saas-doc-writer/examples/).
5. Review the result with the [documentation quality gate](skills/global-saas-doc-writer/assets/documentation-quality-gate.md).

For a fast trial, ask an AI agent to use the skill to draft a Help Center article from a fictional product scenario, then review the draft against the quality gate.

## Demos

- [Demo input](skills/global-saas-doc-writer/examples/demo-input.md)
- [Help Center article demo](skills/global-saas-doc-writer/examples/demo-output-help-center.md)
- [Troubleshooting guide demo](skills/global-saas-doc-writer/examples/demo-output-troubleshooting.md)
- [Docs-as-code workflow demo](skills/global-saas-doc-writer/examples/demo-docs-as-code-workflow.md)
- [Before and after examples](skills/global-saas-doc-writer/examples/before-after-examples.md)

## Project structure

```text
skills/global-saas-doc-writer/
  SKILL.md                  Core agent skill instructions
  assets/                   Templates and quality gate
  examples/                 Public-safe demo inputs and outputs
  references/               Distilled rules and decision frameworks
  test-prompts/             Prompt tests for skill behavior

methodology/                Public-safe workflows and source policy
README.md                   Repo overview and navigation
```

Useful methodology files:

- [Docs-as-code workflow](methodology/docs-as-code-workflow.md)
- [Source distillation workflow](methodology/source-distillation-workflow.md)
- [Copyright and reference policy](methodology/copyright-and-reference-policy.md)

## Why this is different from a normal prompt

A normal prompt can produce a useful draft, but it often mixes task instructions, style rules, examples, and review criteria in one place.

This repo separates those parts:

- `SKILL.md` tells the agent when and how to act.
- `assets/` provides reusable templates and checks.
- `references/` stores deeper terminology, style, and decision rules.
- `examples/` shows the expected shape of outputs.
- `methodology/` documents the public-safe workflow for maintaining the repo.

That structure makes the writing process easier to review, improve, and reuse without depending on one long prompt.

## Safety and source policy

This repository is public-safe by design.

Do not copy, move, summarize, quote, or commit raw content from `private-sources/`. Public files must contain only original rules, decision frameworks, templates, quality gates, placeholder notes, and fictional or approved public examples.

When product facts are unknown, use clear placeholders instead of inventing UI labels, metrics, permissions, error causes, release dates, or product behavior.
