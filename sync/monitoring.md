---
description: Track sync history, check sync status, review changes, debug problems, and monitor webhook events.
---

# Monitoring

Every sync keeps a detailed history so you can see exactly what happened — when it ran, what changed, and whether anything went wrong. The sync detail page is where you go to monitor everything.

## Opening the sync detail page

Click on any sync name in your sync list to open its detail page. At the top, you'll see the sync name, which platforms it connects, and a **Sync Now** button to trigger an immediate sync.

## Configuration summary

Below the header, you'll see a quick summary of your sync settings — your removed products policy, error handling strategy, whether product filters are active, and your sync schedule. Click **Edit Settings** to make changes.

## Reviewing changes (approval)

When a sync is waiting for your approval, you'll see a review card at the top of the page. It shows:

- A **countdown timer** showing how much time you have left to review (48 hours from when the sync ran).
- A **summary of changes**: how many products are new, updated, removed, or unchanged.
- Two buttons: **Approve** to apply the changes to your store, or **Reject** to cancel them.

{% hint style="info" %}
**When does the review card appear?**

This review card only appears when a sync needs your approval. If your approval setting is "Never," you won't see this.
{% endhint %}

## Sync history

The **Sync Jobs** tab shows every sync run with the following details:

**When it ran** — The date and time the sync started.

**How it was triggered** — Whether you clicked "Sync Now" (Manual), it ran on schedule (Scheduled), it was triggered by a sale on your store (Webhook), or it was the very first sync (Initial).

**Status** — How the sync ended — Completed, Failed, Awaiting Approval, and so on.

**Duration** — How long the sync took. If it's still running, you'll see a live timer.

**Products** — How many products were included out of the total. If filters excluded some products, you'll see the breakdown.

**Changes** — A summary of what changed — new products added, existing ones updated, products removed, and any that were skipped.

**Result** — How many products synced successfully and how many had errors.

## Webhook events

The **Webhook Events** tab shows real-time events from your connected platforms — like when a customer places an order on Shopify.

Each event shows when it happened, what type of event it was (like an order), its status, and the result.

{% hint style="info" %}
**When do webhook events appear?**

Webhook events only appear if you have real-time inventory sync enabled in your platform settings.
{% endhint %}

## What's next?

* [**Creating a sync**](creating-a-sync.md) - Set up a new product sync.
* [**Enhance with AI**](../ai-studio/README.md) - Use AI to improve product descriptions and titles.
* [**Explore your products**](../products/README.md) - Browse your synced product catalog.
