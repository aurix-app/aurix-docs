---
description: Set up a new product sync between two connected platforms — run your first sync, choose source and destination, and start syncing.
---

# Creating a Sync

Creating a sync tells Aurix to keep products updated between two of your connected platforms — for example, pulling products from your Lightspeed POS and pushing them to your Shopify store. The setup takes about a minute.

{% hint style="info" %}
**Before you start**

Make sure you've connected at least two platforms — one as the source (where products come from, usually your POS) and one as the destination (where products go, usually your online store). See [Integrations](../integrations/README.md) to connect your platforms.
{% endhint %}

## Creating your first sync

**Step 1: Choose your source**

Click **New Sync** on the Product Sync page. First, you'll choose where your products come from — this is usually your POS system like Lightspeed. Select it from the list and click **Next**.

![Step 1: Choose where your products are coming from](../.gitbook/assets/create-sync-step-1.png)

*Step 1: Choose where your products are coming from.*

**Step 2: Choose your destination**

Next, choose where products should be synced to — this is usually your online store like Shopify. If a destination already has a sync from your chosen source, it'll be greyed out. Select your destination and click **Next**.

![Step 2: Choose where products should be synced to](../.gitbook/assets/create-sync-step-2.png)

*Step 2: Choose where products should be synced to.*

**Step 3: Name your sync**

Give your sync a name you'll recognize, like "Lightspeed to Shopify." If you leave it blank, Aurix will generate a name for you automatically.

**Step 4: Configure settings**

Review the default settings for your sync. You can adjust things like which fields to sync, how to handle deleted products, and whether to require approval before changes are applied. Don't worry — you can change all of these later.

**Step 5: Your sync starts!**

Click **Create Sync** and Aurix will immediately start your first sync. You'll see a confirmation message, and your new sync will appear on the Product Sync page.

{% hint style="info" %}
**Defaults work great**

The default settings work well for most stores. You can always fine-tune them later from the sync settings.
{% endhint %}

## Understanding your sync list

After creating a sync, it appears on the **Product Sync** page. Here's what you'll see:

- **Sync name** — Shows your source and destination (e.g., "Lightspeed → Shopify"). Click it to see detailed sync history.
- **Status** — A color-coded badge showing how your sync is doing — "Synced" means everything's up to date.
- **Products** — How many products are being tracked by this sync.
- **Last Sync** — When the most recent sync ran.

On the right side of each sync, you'll find three buttons:

- **Sync Now** — Run the sync immediately instead of waiting for the next scheduled run.
- **Settings** (gear icon) — Open the sync settings to adjust how it works.
- **Delete** (trash icon) — Remove this sync. Products already synced will stay in your store but won't receive future updates.

## Sync statuses

Each sync on your list shows a status badge so you can see how things are going at a glance:

- **Synced** (green) — Everything is up to date.
- **Syncing...** (blue) — A sync is running right now.
- **Awaiting Approval** (amber) — Changes have been calculated and are waiting for your review.
- **Partial sync** (yellow) — The sync completed but some products had issues.
- **Failed** (red) — Something went wrong during the sync.
- **Paused** (gray) — The sync is turned off.
- **Pending** (gray) — The sync hasn't run yet.

{% hint style="info" %}
**Live updates**

The page refreshes automatically when syncs are running, so you'll see status updates in real time.
{% endhint %}

## What's next?

* [**Configure product filters**](product-filters.md) - Choose which products to include in your sync.
* [**Set up field rules**](field-rules.md) - Control which product fields stay in sync.
* [**Monitor your syncs**](monitoring.md) - Track sync history and review changes.
