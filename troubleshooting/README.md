---
description: Fix errors, solve problems, and get answers to common questions about Aurix — syncs not working, login issues, integration problems, and more.
---

# Troubleshooting

Running into an issue? This page covers the most common questions and problems you might encounter while using Aurix. If you can't find what you're looking for, reach out to our support team.

## Account and sign-in

**I didn't receive my verification email**

Check your spam or junk folder. The email comes from noreply@getaurix.ai. If it's not there, try signing up again with the same email — we'll resend the verification.

**I can't sign in**

Make sure you're using the email address you signed up with. If you signed up with Google, click "Continue with Google" instead of entering your email and password.

**I forgot my password**

Click "Forgot password" on the sign-in page. We'll send you a link to reset it.

## Invitations and team

**My team member didn't receive their invitation**

Ask them to check their spam folder for an email from noreply@getaurix.ai. If it's not there, cancel the invitation and send a new one. Make sure you're using the right email address.

**The invitation link isn't working**

Invitations expire after 7 days. If it's expired, your organization owner can cancel it and send a new one. Your team member can also try entering the 6-character code manually during onboarding.

**I can't access team settings**

Only organization owners can manage team members. If you need access, ask your store owner to change your role to Owner.

## Integrations

**My integration disconnected**

This can happen if the API key was changed or the OAuth token expired. Go to **Integrations**, remove the disconnected integration, and set it up again.

**I'm getting authentication errors with Shopify**

Try removing the Shopify integration and reconnecting it. During the OAuth flow, make sure you grant all the requested permissions.

**My Lightspeed integration isn't syncing**

Lightspeed OAuth tokens expire periodically. If you see errors, disconnect and reconnect the integration to refresh the token.

## Product sync

**My sync is stuck on "Running"**

Large catalogs can take a while to sync. If it's been more than 30 minutes, try clicking **Sync Now** to trigger a fresh run. Check the sync history for any error messages.

**Products are missing after sync**

Check your product filters. If you have filters set up, some products might be excluded. Go to the sync settings and review the filters tab.

**I see "Awaiting Approval" but I didn't set up approval**

New syncs default to requiring approval for the first run. Go to the sync detail page and click **Approve** to apply the changes. Future syncs will be automatic.

**Changes aren't appearing on my Shopify store**

Check that real-time inventory sync is enabled in your platform settings. If it's disabled, changes only appear after the next scheduled sync. Also make sure the sync status is "Active" and not paused.

## AI Studio

**I can't create a workflow**

You need at least one rule before creating a workflow. Go to **Rules** and create a rule first. You'll also need at least one active product sync.

**My workflow shows "Collision detected"**

This means another active workflow is already enhancing the same field for the same products. Pause or archive the other workflow, or change which syncs are linked to avoid overlap.

**Enhancements are "Stale"**

This means the source product data changed after the AI generated the enhancement. The suggestions might be outdated. Click **Re-run** to generate fresh enhancements based on the current data.

**I approved an enhancement but it's not on my store yet**

Check the push destination in your workflow settings. Also check the **Activity** page to see if the push completed or if there were any errors.

**How do I undo an AI change that was already pushed?**

Go to the **Review** page, find the enhancement, and click **Revert**. This will push the original values back to your store.

## Still need help?

If you couldn't find an answer here, we're happy to help. Reach out to our support team and we'll get back to you as soon as possible.

* [**Contact support**](mailto:hello@getaurix.ai) - Email us at hello@getaurix.ai.
* [**Getting started**](../getting-started/README.md) - Review the setup guides.
