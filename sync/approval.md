---
description: Review changes before they're applied to your store.
---

# Approval

The approval setting lets you decide whether Aurix should apply sync changes automatically or wait for your review first. This gives you a safety net — especially during your first sync when a lot of products might be changing at once.

You'll find this setting in the **Approval** tab when you open your sync's settings.

![Approval settings controlling when changes need your review](../.gitbook/assets/sync-settings-approval.png)

*Approval settings controlling when changes need your review.*

## Your options

**First sync only** (recommended) — Aurix will pause and ask for your approval before the first sync runs. After that, syncs happen automatically. This is a great balance — you get to review the initial batch of changes, but routine updates don't need your attention.

**Always** — Every sync pauses and waits for your approval before applying changes. You'll see exactly what's going to change and can approve or reject it each time.

{% hint style="warning" %}
**Approval timeout**

If you choose "Always," every sync will wait for your approval. If you don't review changes within 48 hours, the sync will time out and the changes won't be applied.
{% endhint %}

**Never** — Changes are applied automatically every time. Choose this if you fully trust your sync settings and don't need to review changes.

## How approval works

When a sync needs approval, it calculates all the changes first and then pauses. You'll see the sync status change to "Awaiting Approval" on your sync list.

To review changes, click on the sync to open its detail page. You'll see a summary of what's about to happen — how many products are new, updated, removed, or unchanged.

Click **Approve** to apply the changes, or **Reject** to cancel them.

{% hint style="info" %}
**48-hour review window**

You have 48 hours to review and approve changes. After that, the sync times out and you'll need to run it again.
{% endhint %}

## What's next?

* [**Platform settings**](platform-settings.md) - Platform-specific sync options.
* [**Monitoring**](monitoring.md) - Track sync history and review changes.
