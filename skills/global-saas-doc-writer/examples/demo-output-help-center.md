# Import support tickets from a CSV file

Use CSV import to add support tickets to OpenVoC Radar, group recurring customer problems, and review the top issues in your voice of customer (VoC) dashboard.

## Before you start

- Required role: A workspace role that can import ticket data
- File type: CSV
- Required setup: A CSV export from your support tool
- Time needed: 10-20 minutes, depending on file size and review time

Your CSV should include enough data for OpenVoC Radar to identify each ticket, classify the ticket text, track trends over time, and link insights back to the source ticket.

| Required data | Why OpenVoC Radar uses it | Example column names |
| --- | --- | --- |
| Ticket identifier | Links each insight back to the source ticket and helps detect duplicates | `ticket_id`, `case_id`, `source_id` |
| Created date | Tracks when themes increase or decrease | `created_at`, `date`, `submitted_at` |
| Ticket text | Classifies themes and recurring issues | `subject`, `description`, `message` |
| Source link or source reference | Lets you open the original ticket from an insight | `ticket_url`, `source_url`, `external_id` |

Optional columns, such as priority, status, plan, customer segment, owner, or product area, can make filtering and trend review more useful.

## Import the CSV file

1. Go to `[Imports]`.
2. Select `[Import CSV]`.
3. Select the CSV file that contains your support tickets.
4. Map each CSV column to the matching OpenVoC Radar field.
5. Review the import preview.
6. Select `[Start import]`.

OpenVoC Radar imports the tickets, checks for duplicates, classifies ticket themes, and links imported insights back to source tickets when a source reference is available.

## Review column mapping

Before you start the import, check that the preview shows the right data in each field.

| Check | What to look for | What to do |
| --- | --- | --- |
| Ticket identifier | Each row has a stable ticket ID or source reference | Map the identifier column before importing. |
| Created date | Dates use a consistent format | Fix the CSV if dates are split across multiple formats. |
| Ticket text | The subject, description, or message field contains the customer problem | Map the field with the clearest customer text. |
| Source reference | Each row has a link or external ID when available | Map the source reference so insights can link back to tickets. |

If the preview is missing required data, cancel the import, update the CSV, and import the file again.

## Review possible duplicates

Some support exports include repeated tickets, merged conversations, or multiple tickets about the same problem.

1. After the import finishes, go to `[Duplicate review]`.
2. Review groups marked as possible duplicates.
3. Keep tickets grouped when they describe the same customer problem.
4. Split a group when the tickets describe different problems.
5. Select `[Confirm duplicates]`.

Duplicate review helps prevent one recurring issue from being counted multiple times.

## Review the top recurring issues

1. Go to `[Top issues]`.
2. Set the date range for the period you want to review.
3. Sort by `[Ticket count]` or `[Trend change]`.
4. Select an issue to open its detail view.
5. Review the linked source tickets to confirm that the grouped tickets describe the same issue.

Use the top issues list to decide which customer problems need product, support, or documentation follow-up.

## Review theme classification

Theme classification gives you a starting point. Review the results before you share insights with your team.

For each high-impact issue, check that:

- The theme describes the customer problem, not only the feature name
- The grouped tickets describe the same problem
- Duplicates are not inflating the ticket count
- The trend matches the selected date range
- The linked source tickets support the insight

If a theme is too broad, split it into more specific themes. If two themes describe the same problem, merge them before reporting the issue.

## Check the result

After you finish, OpenVoC Radar shows a ranked list of recurring issues with ticket counts, trend changes, themes, and links back to source tickets.

## Troubleshooting

| Problem | What to check | What to do |
| --- | --- | --- |
| The import preview is missing key data | Required CSV columns | Add a ticket identifier, created date, ticket text, and source reference when available. |
| Tickets appear more than once | Duplicate review results | Confirm duplicate groups before using ticket counts for reporting. |
| A theme looks wrong | Theme classification | Open the issue, review the linked tickets, and rename, split, or merge the theme. |
| Trend data looks incomplete | Created date mapping | Confirm that the date column is mapped and uses a consistent format. |

## Related tasks

- Review source tickets for a recurring issue
- Merge or split ticket themes
- Export top VoC issues for a product review
