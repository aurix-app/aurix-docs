---
description: Fix sync errors and control what happens when individual products fail to sync — skip, stop, or retry failed items.
---

# Error Handling

Sometimes individual products run into issues during a sync — maybe a field is in an unexpected format, or there's a temporary connection problem. The **Error Handling** setting lets you decide how Aurix should respond when this happens.

You'll find this setting in the **Error Handling** tab when you open your sync's settings.

![Error handling settings with three strategy options](../.gitbook/assets/sync-settings-error-handling.png)

*Error handling settings with three strategy options.*

## Your options

**Continue syncing** (recommended) — If a product fails, Aurix skips it and keeps going with the rest of your catalog. This is the best choice for most stores because one problem product doesn't hold up everything else. You'll see which products had issues in the sync results so you can address them later.

**Stop immediately** — If any product fails, the entire sync stops right away. Choose this if it's critical that every single product syncs successfully — but keep in mind that one issue can block your whole catalog from updating.

**Stop if too many fail** — The sync keeps going as long as failures stay below a threshold you set. If too many products fail, the sync stops. This is a middle ground — it tolerates a few hiccups but catches widespread problems.

When you choose this option, you'll see a field where you can set the maximum number of failures allowed before the sync stops. The default is 10.

## Which option should I choose?

{% hint style="info" %}
**For most stores, 'Continue syncing' is the way to go**

It keeps your catalog updating even when individual products have issues, and you can review any problems afterward in the sync history.
{% endhint %}

Choose **Stop immediately** if you have strict data requirements and would rather halt everything than risk partial updates. For example, if your business needs every single product to be perfectly in sync before any changes go live.

Choose **Stop if too many fail** if you want to catch large-scale issues (like a broken connection) without stopping for minor one-off problems. It's a safety net that lets small hiccups pass through while flagging bigger issues that need your attention.

## What's next?

* [**Approval**](approval.md) - Review changes before they're applied.
* [**Monitoring**](monitoring.md) - Track sync history and results.
