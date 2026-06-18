# Troubleshoot CSV rows that fail to import

Use this guide when OpenVoC Radar imports a CSV file but skips some rows because required columns are missing or column names do not match the expected schema.

## Symptoms

- The import finishes with skipped or failed rows.
- The import preview shows unmapped required fields.
- Some tickets do not appear in the VoC dashboard after import.
- A CSV column that contains ticket data is not matched to an OpenVoC Radar field.

## Quick checks

- Confirm that the CSV includes a ticket identifier, created date, ticket text, and source reference when available.
- Check that column names are spelled consistently across the file.
- Check that required columns are not blank for the rows that failed.
- Confirm that the created date column uses one date format.
- Review the import preview before you start the import.

## Required and recommended fields

OpenVoC Radar needs required fields to import rows, classify ticket themes, and track trends. A source reference is recommended so insights can link back to the original ticket.

| Field | Status | What to check | Example column names |
| --- | --- | --- | --- |
| Ticket identifier | Required | Each row has a stable ticket ID | `ticket_id`, `case_id`, `source_id` |
| Created date | Required | Each row has a valid date in one format | `created_at`, `date`, `submitted_at` |
| Ticket text | Required | Each row includes the customer problem text | `subject`, `description`, `message` |
| Source reference | Recommended | Each row includes a link or external ID when available | `ticket_url`, `source_url`, `external_id` |

## Likely causes

| Cause | How to confirm | Fix |
| --- | --- | --- |
| A required column is missing | The import preview does not show a required field | Add the missing column to the CSV, then import the file again. |
| A column name does not match the expected schema | The preview shows the column as unmapped | Map the column manually or rename it to a supported column name. |
| Required values are blank in some rows | Failed rows have empty cells in a required column | Add the missing values or remove the incomplete rows before importing. |
| Date values use multiple formats | Some rows use different date patterns | Convert the date column to one format before importing. |
| Ticket text is split across multiple columns | The mapped text field does not contain the full customer problem | Combine the clearest subject, description, or message text into one mapped field. |

## Fix the CSV and import it again

1. Open the CSV file in a spreadsheet editor or text editor.
2. Confirm that the file has columns for ticket identifier, created date, and ticket text.
3. Rename unclear column headers so they match the expected field names.
4. Fill blank required values or remove rows that cannot be completed.
5. Convert the created date column to one date format.
6. Save the file as CSV.
7. Go to `[Imports]`.
8. Select `[Import CSV]`.
9. Select the updated CSV file.
10. In the import preview, map each CSV column to the matching OpenVoC Radar field.
11. Select `[Start import]`.

Expected result: OpenVoC Radar imports the rows that include the required data and shows those tickets in the dashboard.

## Review rows that still fail

If rows still fail, download or open the failed-row report if OpenVoC Radar provides one.

For each failed row, check:

- Which required field is missing or unmapped
- Whether the ticket identifier is unique
- Whether the created date is valid
- Whether the ticket text contains the customer problem
- Whether any value includes extra punctuation that should not be part of the value

After you fix the rows, import the updated CSV file again.

## If the problem continues

Collect this information before escalating:

- Workspace name
- CSV file name
- Number of imported rows
- Number of failed rows
- Column names in the CSV
- Field mapping used in the import preview
- Error message, if shown
- Steps already tried

## Temporary workaround

If only a few rows fail, remove the failed rows from the CSV and import the rows that have the required data. Then fix the failed rows in a separate CSV file and import them again.

## Related tasks

- Import support tickets from a CSV file
- Review possible duplicate tickets
- Review theme classification after import
