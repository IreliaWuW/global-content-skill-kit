# Document the trend comparison dashboard release

Use this workflow to turn the OpenVoC Radar trend comparison dashboard release into user-facing documentation for product managers, support leads, and growth operators.

Resolve every placeholder before publishing. Do not replace placeholders with guessed UI labels, release dates, metric definitions, permissions, or product behavior.

## Product change

OpenVoC Radar is adding a trend comparison dashboard for recurring support issues. The dashboard shows:

- Current-period issue count
- Previous-period issue count
- Percentage change
- Severity level
- Representative ticket IDs

## Source of truth

Confirm these facts before the documentation is approved:

| Fact to verify | Source of truth | Status |
| --- | --- | --- |
| Release version and release date | `[release plan link]` | Placeholder |
| Dashboard UI label and navigation path | `[product UI or design link]` | Placeholder |
| Default current and previous periods | `[analytics specification link]` | Placeholder |
| Percentage change formula | `[analytics specification link]` | Placeholder |
| Severity level definitions | `[taxonomy or product note link]` | Placeholder |
| How representative ticket IDs are selected | `[product note link]` | Placeholder |
| Required role, plan, or permission | `[permissions specification link]` | Placeholder |
| Whether users need to enable the dashboard | `[release plan link]` | Placeholder |

## Documentation package

Create or update these public docs in the same pull request when the feature ships.

| Document | Purpose | Required update |
| --- | --- | --- |
| Changelog | Announce the user-facing change. | Add the release entry in this workflow. |
| Help Center article | Teach users how to compare recurring issue trends. | Create or update `Review recurring issue trends`. |
| CSV import article | Connect the new dashboard to the import workflow. | Add a next step after users import and review tickets. |
| Troubleshooting guide | Help users recover when trend data looks incomplete. | Add checks for missing ticket IDs, unresolved themes, or empty periods. |
| Glossary or terminology page | Keep metric names consistent. | Define `current period`, `previous period`, `percentage change`, `severity level`, and `representative ticket ID` if those terms are not already defined. |

## Changelog entry draft

### Added: Trend comparison dashboard for recurring support issues

OpenVoC Radar now includes `[dashboard UI label]`, which compares current-period and previous-period issue counts for recurring support issues. The dashboard shows percentage change, severity level, and representative ticket IDs so product, support, and growth teams can identify which issues need follow-up.

Affected users: Product managers, support leads, and growth operators who review imported support tickets and recurring issue themes.

Action required: `[Confirm whether users need a plan, permission, feature flag, or setup step before they can use the dashboard.]`

Before publishing, confirm the default comparison periods, severity definitions, percentage change formula, and representative ticket ID selection behavior.

## Help Center update plan

### Article: Review recurring issue trends

Goal: Help a product manager, support lead, or growth operator compare recurring issue trends after importing and reviewing support tickets.

Required sections:

1. Before you start
   - Confirm that the workspace has imported support tickets.
   - Confirm that duplicate tickets and theme classifications have been reviewed.
   - Confirm `[required role, plan, or permission]`.
2. Open the trend comparison dashboard
   - Use placeholder UI path `[OpenVoC Radar > placeholder path]` until the final label is approved.
   - Do not invent a dashboard name if the label is not final.
3. Choose the comparison period
   - Explain `[default current period]` and `[default previous period]`.
   - Add optional filter guidance only after filters are confirmed.
4. Read the trend table
   - Explain current-period issue count.
   - Explain previous-period issue count.
   - Explain percentage change.
   - Explain severity level.
   - Explain representative ticket IDs.
5. Review issues that need follow-up
   - Tell product managers to inspect issues with high severity or fast growth.
   - Tell support leads to inspect recurring issues that generate repeated tickets.
   - Tell growth operators to inspect issues that may affect activation, conversion, or retention.
6. Verify the source tickets
   - Tell users to open representative ticket IDs before making a product or customer-facing decision.
   - Remind users that theme classification can need manual review.
7. Troubleshoot missing or unexpected trend data
   - Link to the troubleshooting guide instead of duplicating the full recovery procedure.

### Existing article updates

- In the CSV import article, add a next step: review recurring issue trends after the import finishes and theme classifications are checked.
- In the troubleshooting guide, add a section for empty or incomplete trend comparison results.
- In terminology references, use one term for each metric and avoid synonyms such as `trend delta`, `change rate`, and `ticket examples` unless the product UI uses those labels.

## Review checklist

### Product accuracy

- Dashboard UI label and navigation path are exact.
- Release version and release date are confirmed.
- Required role, plan, permission, or feature flag is confirmed.
- Default comparison periods are confirmed.
- Percentage change formula is confirmed.
- Severity level definitions are confirmed.
- Representative ticket ID selection behavior is confirmed.
- The docs state when users should manually review theme classifications.
- The docs do not claim that trend comparison proves root cause, revenue impact, churn risk, or product priority.

### Writing quality

- The changelog states what changed, who is affected, why it matters, and whether action is required.
- The Help Center article starts with the user goal and the first useful action.
- Steps use exact UI labels or visible placeholders.
- Each procedural step has one primary action.
- Metric names are consistent across the changelog, Help Center article, troubleshooting guide, and glossary.
- The text uses plain global English and avoids idioms.

### Source safety

- No private source content, private file names, proprietary examples, screenshots, or copied tables appear.
- All examples are fictional or product-provided public examples.
- Missing facts are placeholders, not guesses.

### Docs-as-code readiness

- The pull request changes only the affected documentation files.
- Shared setup guidance links to the CSV import article instead of being repeated.
- Stale metric names, UI paths, screenshots, or release notes are updated or marked for review.
- Required reviewers are assigned before publishing.
- Repository checks are run or listed as not run with a reason.

## Docs-as-code pull request plan

Branch: `docs/trend-comparison-dashboard-release`

Suggested files:

- `CHANGELOG.md`
- `docs/help-center/review-recurring-issue-trends.md`
- `docs/help-center/import-csv-support-tickets.md`
- `docs/troubleshooting/trend-comparison-results.md`
- `docs/reference/terminology.md`

Pull request steps:

1. Inspect the existing import, troubleshooting, changelog, and terminology docs.
2. Add the changelog entry with placeholders for unconfirmed release facts.
3. Create or update the Help Center article with the approved dashboard UI label and navigation path.
4. Add a next-step link from the CSV import article to the trend comparison article.
5. Add troubleshooting guidance for empty periods, missing representative ticket IDs, and unreviewed theme classifications.
6. Update the terminology reference only if the metric names are not already defined.
7. Remove duplicated setup instructions and link to the canonical CSV import article.
8. Resolve placeholders with product, engineering, support, or growth reviewers.
9. Run repository checks.
10. Request review and publish only after product accuracy and release timing are confirmed.

Pull request description template:

```markdown
## Summary

- Documents the OpenVoC Radar trend comparison dashboard release.
- Adds or updates the changelog, Help Center guidance, troubleshooting guidance, and terminology references.

## Source of truth

- Release plan: `[link]`
- Product UI or design: `[link]`
- Analytics specification: `[link]`
- Support taxonomy: `[link]`

## Open placeholders

- `[List unresolved release facts or write "None".]`

## Reviewers

- Product: `[name]`
- Engineering or analytics: `[name]`
- Support: `[name]`
- Growth: `[name]`

## Checks

- `git diff --check`
- `[link or build check command]`
- `[JSON, link, or Markdown validation command if available]`
```

## Definition of done

- All placeholders are resolved or explicitly approved to remain.
- Changelog, Help Center, troubleshooting, and terminology updates use the same metric names.
- The Help Center article explains how to verify representative ticket IDs before making decisions.
- The troubleshooting guide separates missing data symptoms from possible checks.
- Reviewers confirm product behavior, release timing, and user impact.
- Repository checks pass or unresolved checks are documented in the pull request.
