---
description: Set up Discord webhook notifications to get alerts when products sync, change, or need attention.
---

# Discord

Discord integration lets Aurix send notifications to a Discord channel — like alerts when products sync or when AI enhancements are ready. It's the simplest integration to set up: just paste a webhook URL.

{% hint style="info" %}
**Notifications only**

Discord is used for notifications only — it's not a product source like Shopify or Lightspeed. You'll still need at least one other platform connected to sync products.
{% endhint %}

## Getting your webhook URL

A webhook URL is a special link that lets Aurix send messages to your Discord channel. Here's how to create one:

**Step 1: Open Discord**

Go to your Discord server and find the channel where you want to receive Aurix notifications.

**Step 2: Open channel settings**

Click the gear icon next to the channel name to open **Channel Settings**.

**Step 3: Go to Integrations**

Click **Integrations** in the left sidebar, then click **Webhooks**.

**Step 4: Create a webhook**

Click **New Webhook**. Give it a name like "Aurix Notifications" and click **Copy Webhook URL**.

{% hint style="warning" %}
**Keep your webhook URL private**

Anyone with this URL can send messages to your Discord channel. Treat it like a password and don't share it publicly.
{% endhint %}

## Connecting Discord to Aurix

**Step 1: Go to Integrations**

From your Aurix dashboard, click **Products** in the sidebar, then click **Integrations**.

**Step 2: Click Connect on Discord**

Find the **Discord** card in the **Available Integrations** section and click **Connect**.

**Step 3: Paste your webhook URL**

In the dialog that appears, paste the webhook URL you copied from Discord.

**Step 4: Click Connect**

Aurix will verify the URL and link your Discord channel. You'll see Discord appear in the **Connected Integrations** table with a **Connected** status badge.

## After connecting

Once connected, Aurix will send notifications to your Discord channel when important events happen — like completed syncs or AI enhancement updates.

You can disconnect Discord at any time from the **Connected Integrations** table without affecting your product syncs.

## What's next?

* [**Connect a sales channel**](README.md) - Link Shopify, Lightspeed, or Wix to sync products.
* [**Manage integrations**](managing.md) - Monitor and manage your connected platforms.
