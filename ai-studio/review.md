---
description: Review, approve, reject, or revert AI-generated product enhancements before they go live on your store.
---

# Review

Before any AI-generated changes reach your store, you get to review them. The Review page shows you exactly what the AI created — side by side with the original — so you can approve, reject, or re-run enhancements one field at a time.

![The Review page showing AI-generated enhancements and their statuses](../.gitbook/assets/review.png)

*The Review page showing AI-generated enhancements and their statuses.*

## Finding enhancements

When you open the Review page, you'll see all enhancements that are waiting for your approval. You can filter by:

**Status** — Show only enhancements with a specific status — Pending Review, Approved, Stale, Rejected, or Superseded.

**Workflow** — Show enhancements from a specific workflow.

**Search** — Search by product name to find a specific product's enhancements.

Click **Clear filters** to reset and see everything.

## Enhancement statuses

Every enhancement has a status that tells you where it is in the process:

**Pending Review** (blue) — Waiting for you to review. This is what you'll see most often — the AI has generated changes but they haven't been approved yet.

**Approved** (green) — You've approved all the fields. The enhancement is ready to be pushed to your store (or has already been pushed).

**Stale** (yellow) — The source product data has changed since the enhancement was generated. The AI's suggestions might be outdated. You'll see a warning explaining what changed, and you can re-run the enhancement to get updated results.

**Rejected** (red) — You've rejected all the fields. The enhancement won't be pushed. You can re-run it if you'd like the AI to try again.

**Superseded** (gray) — A newer enhancement has been generated for this product. This older version is kept for reference but can't be acted on.

## Reviewing an enhancement

Click on any enhancement in the list to see its details. You'll see a side-by-side comparison for each field:

- On the left is the **original** value — what's currently in your product data.
- On the right is the **generated** value — what the AI created.

Each field also shows which workflow step produced it (like "Step 1: Professional Description").

**Approving and rejecting fields**

You can approve or reject each field individually. For example, you might love the new description but want to reject the title and have the AI try again.

Once all fields are either approved or rejected, the enhancement's overall status updates automatically.

## Bulk actions

If you have many enhancements to review, you don't have to go through them one by one:

**Select multiple** — Check the boxes next to several enhancements, then click **Approve All** or **Reject All** to process them at once.

**Approve everything** — When viewing pending enhancements, you'll see an **Approve All** button at the top right. This approves all pending enhancements matching your current filters — even across multiple pages — and pushes the changes automatically.

{% hint style="warning" %}
The "Approve All" button processes every pending enhancement that matches your filters, not just the ones on the current page. Double-check your filters before using it.
{% endhint %}

## Re-running an enhancement

If an enhancement is stale or you rejected it, you can ask the AI to try again. Click **Re-run** and choose which steps you'd like to regenerate.

By default, the steps that produced rejected or stale fields are pre-selected. You can adjust the selection before confirming.

{% hint style="info" %}
The workflow must be active to re-run an enhancement. If it's paused or archived, you'll need to activate it first.
{% endhint %}

## Reverting a pushed enhancement

If you've already approved and pushed an enhancement but want to undo it, you can revert it. This restores the original values and pushes them back to your store.

Click on the enhancement, find the push history section, and click **Revert**. You'll see exactly which values will be restored before confirming.

{% hint style="warning" %}
Reverting pushes the original values back to your external system. This can't be undone, so make sure you want to go back to the original content.
{% endhint %}

## What's next?

* [**Monitor activity**](activity.md) - Track workflow runs and performance.
* [**Create a rule**](creating-a-rule.md) - Set up a new enhancement rule.
