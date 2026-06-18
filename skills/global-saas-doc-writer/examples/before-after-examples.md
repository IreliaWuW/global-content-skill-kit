# Before and After Examples

These examples use fictional products and original text.

## Example 1: Make a Step Actionable

Before:

> Configure the workspace appropriately before continuing.

After:

1. Go to `Settings > Members`.
2. Confirm that each project lead has the Admin or Manager role.

Why it works: The revision replaces vague guidance with visible actions and expected checks.

## Example 2: Remove Overclaiming

Before:

> Smart Review guarantees that every generated answer is accurate.

After:

> Smart Review creates a draft answer that users should review before sharing.

Why it works: The revision avoids an unsupported guarantee and sets the right review expectation.

## Example 3: Improve Global Readability

Before:

> Kick off the workflow and sanity-check the output before it goes live.

After:

> Start the workflow and review the output before publishing it.

Why it works: The revision removes idiomatic phrasing and uses direct verbs.

## Example 4: Clarify a Changelog Entry

Before:

> Better exports.

After:

> CSV exports now include the `Last updated` column. This helps admins audit recent workspace changes without opening each record.

Why it works: The revision states what changed and why it matters.

## Example 5: Put the Goal Before the Mechanism

Before:

> DeltaDesk uses a background classification pipeline to process shared inbox messages.

After:

> Use message categories to route shared inbox messages to the right team automatically.

Why it works: The revision starts with what the user can accomplish before explaining how the product works.

## Example 6: Use One Primary Action Per Step

Before:

> Open Settings, find notifications, turn on weekly digests, update the recipient list, and save.

After:

1. Go to `Settings > Notifications`.
2. Turn on `Weekly digests`.
3. In `Recipients`, enter the team email addresses.
4. Select `Save`.

Why it works: Each step has a clear action, location, and completion point.

## Example 7: Avoid Guessing an Error Cause

Before:

> The sync failed because your connector is misconfigured.

After:

> AtlasSync could not finish the sync job. Check the connector status, project permissions, and job quota before you run the job again.

Why it works: The revision does not invent a cause. It gives concrete checks that help the user recover.

## Example 8: Make UI Instructions Input-Neutral

Before:

> Click the blue button on the right side of the page.

After:

> In `Import history`, select `Retry import`.

Why it works: The revision uses the visible UI label and section name instead of relying on mouse input, color, or position.

## Example 9: Improve Acronym Handling

Before:

> Configure RLS before adding members.

After:

> Configure row-level security (RLS) before adding members. Later in this guide, RLS refers to row-level security.

Why it works: The revision defines the acronym before relying on it.

## Example 10: Make Dates Global-Ready

Before:

> The legacy endpoint stops working on 07/09/2026.

After:

> The legacy endpoint stops working on July 9, 2026.

Why it works: The revision avoids a numeric date that readers in different regions could interpret differently.

## Example 11: Keep AI Boundaries Honest

Before:

> InsightBot knows which incidents matter and automatically writes the correct postmortem.

After:

> InsightBot drafts a postmortem from selected incident data. Review the draft for missing events, incorrect impact, and action items before you publish it.

Why it works: The revision avoids human traits and unsupported accuracy claims, then tells the user what to verify.

## Example 12: Turn a Vague Release Note Into a User-Facing One

Before:

> Improved API reliability.

After:

> ForgeCLI now retries deployment status requests after temporary network timeouts. No configuration change is required.

Why it works: The revision names the changed behavior and whether users need to act.

## Example 13: Mark a Conditional Step

Before:

> Add a webhook secret. Enter the callback URL.

After:

1. Optional: Enter a webhook secret if your endpoint validates signed requests.
2. Enter the callback URL.

Why it works: The revision tells the reader when the step applies.

## Example 14: Put a Restriction Before the Action

Before:

> Select `Delete workspace`. You cannot restore a deleted workspace.

After:

> Restriction: You cannot restore a deleted workspace.

1. Select `Delete workspace`.

Why it works: The reader sees the consequence before taking the risky action.

## Example 15: Explain Command Variables

Before:

```bash
forge deploy --project alpha --env prod
```

After:

```bash
forge deploy --project <project-id> --env <environment>
```

Where:

- `<project-id>` is the project to deploy.
- `<environment>` is the target environment, such as `staging` or `production`.

Why it works: The revision separates reusable syntax from user-specific values.

## Example 16: Use Descriptive Link Text

Before:

> For setup instructions, click here.

After:

> For setup instructions, see `Connect a support inbox`.

Why it works: The revision tells the reader where the link goes.

## Example 17: Avoid a Generic Error Message

Before:

> An error occurred.

After:

> AtlasSync could not create the export because the destination folder is read-only.

Why it works: The revision names the problem and gives the user a concrete condition to fix.

## Example 18: Keep List Items Parallel

Before:

> The import checks:
>
> - Missing ticket IDs
> - It finds duplicate rows
> - Whether dates are valid

After:

> The import checks for:
>
> - Missing ticket IDs
> - Duplicate rows
> - Invalid dates

Why it works: The revision makes each list item use the same grammatical pattern.

## Example 19: Keep Docs Close to Product Changes

Before:

> The new import validator shipped. No doc update needed.

After:

> Update the CSV import article, troubleshooting guide, and release note to include the new required `Ticket ID` validation rule.

Why it works: The revision treats the product behavior change as a documentation change and names the affected surfaces.

## Example 20: Avoid Duplicating Setup Instructions

Before:

> Every export article repeats the full workspace setup procedure.

After:

> Each export article links to `Set up a workspace` and includes only the export-specific requirements.

Why it works: The revision reduces stale duplicated instructions and keeps one canonical setup path.

## Example 21: Mark Unknown Product Facts

Before:

> Team reports refresh every 15 minutes.

After:

> Team reports refresh every `[refresh interval]`. Confirm the interval with the product owner before publishing.

Why it works: The revision avoids inventing a metric and leaves a visible placeholder for review.

## Example 22: Make Review Ownership Explicit

Before:

> Publish the billing permissions guide after editing.

After:

> Ask the billing product owner to verify roles, plan limits, and invoice terminology before publishing the guide.

Why it works: The revision identifies the reviewer needed for high-risk product facts.

## Example 23: Replace Stale Content Instead of Adding Around It

Before:

> Add the new API endpoint to the page, but leave the retired endpoint section unchanged.

After:

> Move the retired endpoint to `Deprecated endpoints`, add the replacement endpoint, and include the migration action.

Why it works: The revision prevents conflicting guidance and gives users a clear path forward.

## Example 24: Keep Generated Output Secondary

Before:

> Edit the exported HTML page to fix the setup step.

After:

> Edit the Markdown source for the setup step, then rebuild or preview the published output.

Why it works: The revision keeps the maintained source in version control and avoids hidden edits in generated files.

## Example 25: Keep Heading Capitalization Consistent

Before:

```markdown
## Import Support Tickets
## Review recurring issue trends
## Fix CSV Errors
```

After:

```markdown
## Import support tickets
## Review recurring issue trends
## Fix CSV errors
```

Why it works: The revision uses sentence-style headings consistently and preserves no special product or API capitalization.

## Example 26: Keep Punctuation Out of Copyable Values

Before:

> Enter `OPENVOC-IMPORT,` in `Import prefix`.

After:

> In `Import prefix`, enter `OPENVOC-IMPORT`.

Why it works: The revision removes punctuation that a user might copy into the field by mistake.

## Example 27: Put Units in Table Headings

Before:

| Theme | Current period | Previous period |
| --- | --- | --- |
| Billing confusion | 42 tickets | 30 tickets |

After:

| Theme | Current period (tickets) | Previous period (tickets) |
| --- | --- | --- |
| Billing confusion | 42 | 30 |

Why it works: The revision makes the unit clear once and keeps table values easy to scan.

## Example 28: Replace Weak Cross-References

Before:

> See the section below for duplicate-ticket cleanup.

After:

> For duplicate-ticket cleanup, see `Review duplicate tickets`.

Why it works: The revision uses a durable target title instead of depending on page position.

## Example 29: Use Plain English Instead of Latin Abbreviations

Before:

> Review recurring issues, e.g., billing confusion and login failures.

After:

> Review recurring issues, such as billing confusion and login failures.

Why it works: The revision is easier for global readers and machine translation.

## Example 30: Label Fictional Example Values

Before:

> Use ticket ID `TCK-984211` to test representative-ticket links.

After:

> Example ticket ID: `TCK-000001`.

Why it works: The revision labels the value as an example and avoids making it look like a real production ticket.

## Example 31: Polish a Help Center Draft Without Over-Editing

Before:

```markdown
# Using OpenVoC Radar's Trend Dashboard

OpenVoC Radar lets PMs and support leads check VOC trends after importing tickets.

## BEFORE YOU BEGIN

- CSV imported
- Dedupes reviewed
- You should look at AI classification
- Ask an admin for access, etc.

## Find Trends

Go to the new dashboard and review:

- Current period issue count.
- previous period issue count
- % change
- Severity
- representative tickets, e.g., TCK-49218

NOTE: AI can make mistakes.

WARNING - don't make roadmap decisions from the chart alone.
```

After:

```markdown
# Review recurring issue trends

Use OpenVoC Radar to compare recurring support issues after you import tickets and review theme classifications.

## Before you start

- Import the support ticket CSV file.
- Review duplicate tickets.
- Review AI-generated theme classifications.
- Confirm that your role can open `[trend dashboard label]`.

## Review the trend comparison

Go to `[navigation path to trend dashboard]`, then review these columns:

| Column | What to check |
| --- | --- |
| Current period (tickets) | The number of matching tickets in the selected period. |
| Previous period (tickets) | The number of matching tickets in the comparison period. |
| Percentage change | Whether the recurring issue increased or decreased. |
| Severity level | The product-approved severity assigned to the issue. |
| Representative ticket ID | An example source ticket to inspect before follow-up. |

Important: Review AI-generated theme classifications before you share trend findings.

Restriction: Do not use trend data alone to make roadmap, customer, or revenue decisions. Open the representative ticket IDs and confirm the context first.
```

Why it works: The revision keeps the tone practical while applying editorial consistency rules:

- Uses sentence-style headings consistently.
- Defines `product manager` by avoiding the one-time acronym `PM`.
- Replaces the vague acronym `VOC` with the product context already present in the title.
- Makes list items parallel and action-led.
- Uses placeholders for unknown UI labels and navigation paths.
- Puts units in table headings and keeps table entries parallel.
- Replaces `e.g.` with plain English.
- Labels the note and restriction by the action they affect.
- Avoids a real-looking ticket ID by describing the field instead of inventing a value.
