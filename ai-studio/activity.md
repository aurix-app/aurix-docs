---
description: Monitor workflow runs, token usage, and enhancement results.
---

# Activity

The Activity page gives you a bird's-eye view of everything your workflows are doing. You can see when runs started, how many products were enhanced, how many tokens were used, and whether anything went wrong.

![The Activity page showing workflow run history and performance](../.gitbook/assets/activity.png)

*The Activity page showing workflow run history and performance.*

## What you'll see

Each row in the activity table represents one workflow run. Here's what the columns mean:

**Workflow** — Which workflow ran.

**Status** — Whether the run is still going (Running), finished successfully (Completed), or hit an error (Failed).

**Trigger** — How the run started — "Sync" means it ran automatically after a product sync, "Manual" means someone triggered it by hand.

**Products** — How many products were enhanced out of the total in scope. For example, "8/10" means 8 products were successfully enhanced out of 10.

**Tokens** — How many AI tokens were used. This helps you track usage — shown in abbreviated format like "2.3K" for 2,300 tokens.

**Push** — The status of pushing changes to your systems. Shows how many enhancements were applied, and if any failed.

**Duration** — How long the run took. If it's still running, you'll see a "Running" indicator instead.

**Started** — When the run began, shown as relative time like "5 minutes ago" or "Yesterday."

## Filtering by workflow

Use the workflow dropdown at the top to see runs for a specific workflow. Select **All workflows** to see everything.

## Live updates

While a workflow is running, the page updates automatically every few seconds so you can watch progress in real time. Once all runs finish, updates slow down to every 30 seconds to save resources.

## When something goes wrong

If a run fails, you'll see a red "Failed" badge in the status column. Below the table, an error message explains what went wrong.

Common reasons for failures include network issues, API rate limits, or problems with your connected platforms. If a run fails, try running the workflow again — most issues are temporary.

## What's next?

* [**Review enhancements**](review.md) - Approve changes before they go live.
* [**Create a workflow**](creating-a-workflow.md) - Set up a new enhancement workflow.
