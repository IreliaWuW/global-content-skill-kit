# Troubleshoot Missing Smart Summaries

Use this guide when NimbusBoard does not create a Smart Summary for a project update thread.

## Symptoms

- The `Create summary` action is not available.
- A summary draft is shorter than expected.
- Recent thread activity is missing from the draft.

## Quick Checks

- Confirm that Smart Summaries is turned on at `Settings > AI features > Smart Summaries`.
- Confirm that you have access to the project update thread.
- Check whether the thread has recent activity to summarize.

## Likely Causes

| Cause | How to confirm | Fix |
| --- | --- | --- |
| Smart Summaries is turned off | The setting is off in workspace settings | Ask an admin to turn on Smart Summaries. |
| The thread has little recent activity | The thread has no recent updates | Add the missing project update, then create a new draft. |
| You do not have access to the thread | You cannot open the thread directly | Ask the thread owner to update access. |

## Fix the Problem

1. Go to `Settings > AI features > Smart Summaries`.
2. Confirm that `Smart Summaries` is turned on.
3. Open the project update thread.
4. Select `Create summary`.
5. Review the draft before sharing it.

Expected result: NimbusBoard creates a draft summary from recent thread activity.

## If the Problem Continues

Collect this information before escalating:

- Workspace name
- Project update thread link
- Time the issue started
- Steps already tried
