---
description: Monitor, edit, and remove your connected platforms.
---

# Managing Integrations

Once you've connected your platforms, the **Connected Integrations** table is where you manage them. You can check connection status, update credentials, adjust settings, or remove a platform you no longer need.

## Connection status

Each integration shows a status badge that tells you how things are going:

- **Connected** — Everything is working normally. Your products are syncing as expected.
- **Pending** — The connection is being set up or is waiting for a step to complete.
- **Error** — Something went wrong. This could mean your credentials expired, API access was revoked, or there's a temporary issue with the platform.

{% hint style="warning" %}
**Seeing an error?**

If you see an Error status, try reconnecting the integration. If the issue persists, check that your credentials are still valid on the platform's side.
{% endhint %}

## Editing credentials

For platforms that use API keys (like Wix), you can update your credentials without disconnecting.

Click the **Edit** button (pencil icon) next to the integration in the Actions column. Update your API key or other details, then save.

{% hint style="info" %}
**OAuth integrations work differently**

OAuth-based integrations (Shopify and Lightspeed) don't have an edit option — if you need to reconnect, delete the integration and set it up again.
{% endhint %}

## Shopify webhook settings

Shopify integrations have an extra **Settings** option (gear icon) that lets you reconfigure your webhook setup.

This is useful if you need to switch between automatic and manual webhook management, or if you need to regenerate your webhook credentials.

## Removing an integration

**Step 1: Find the integration**

In the **Connected Integrations** table, find the platform you want to remove.

**Step 2: Click Delete**

Click the trash icon in the **Actions** column.

**Step 3: Confirm removal**

A confirmation dialog will appear. Read the warning carefully — removing an integration may affect any active product syncs that use it.

**Step 4: Click Delete to confirm**

The integration will be removed immediately.

{% hint style="warning" %}
**Deletion is permanent**

Deleting an integration cannot be undone. If you have active syncs using this platform, they'll stop working. Make sure to update or remove affected syncs first.
{% endhint %}

## Last accessed

The **Last Accessed** column shows when Aurix last communicated with each platform. This helps you spot integrations that might not be working — if the last access time seems old, it's worth checking the connection.

## What's next?

* [**Set up product sync**](../sync/README.md) - Create syncs between your connected platforms.
* [**Explore your products**](../products/README.md) - Browse your synced product catalog.
