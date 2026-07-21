---
title: "Sift — Documentation"
permalink: /docs/
---

# Sift — Documentation

**Sift** is an AI assistant for Jira Service Management (JSM). It flags likely duplicate tickets and drafts first replies to vague, low-information requests — right in the issue view. Every outward action requires an agent's explicit click; Sift never changes anything customer-visible on its own.

## Installation

1. Install Sift from the Atlassian Marketplace onto your Jira Cloud site (requires site admin).
2. Grant the requested permissions when prompted. Sift uses:
   - `read:jira-work` / `write:jira-work` — to read requests and, on an agent's click, link duplicates or post replies.
   - `storage:app` — to store settings and analysis results inside your Atlassian site.
3. That's it. Sift starts analyzing newly created requests in your JSM projects automatically.

## Using Sift

### The Sift panel

Open any JSM request and find the **Sift** panel in the issue view.

- **Duplicate detection** — when a new request looks like an existing ticket in the same project, the panel shows the likely duplicate with a confidence score. Review it, then either click **Link as duplicate** (creates a standard Jira "duplicates" link) or **Dismiss**.
- **Noise triage** — when a request is too vague to action (e.g. "nothing works"), the panel shows a drafted reply asking the customer for the missing details. Review or edit the draft, then click **Send reply** to post it as a comment — or dismiss it.

Nothing is sent or linked until an agent clicks. Dismissed suggestions stay dismissed.

### Admin settings

Site admins can open **Jira Settings → Apps → Sift settings** to:

- Toggle duplicate detection and noise triage independently.
- Choose the language Sift drafts replies in.

Settings apply site-wide and take effect immediately.

## How it works

When a request is created, Sift sends the request text and candidate ticket summaries to Google's Gemini API (paid tier — submitted content is not used to train Google's models) and stores the result in your site's Forge storage. If the AI is unavailable, Sift falls back to a local text-similarity check for duplicates. Details in the [Privacy Policy](/sift-legal/) and [Terms of Service](/sift-legal/terms/).

## Pricing

Sift is **free**. Billed through the Atlassian Marketplace at no cost; no separate vendor invoice.

## Troubleshooting

- **Panel shows no suggestion** — Sift only analyzes requests created after installation, and only shows the panel when it found something worth flagging.
- **Replies drafted in the wrong language** — change the reply language in **Sift settings**.
- **Uninstalling** — removing the app deletes its Forge storage. Existing issue links and comments remain, as they are ordinary Jira objects owned by your site.

## Support

Email **alenkomras@gmail.com**. Include your site URL and a link to an example request when reporting an issue.
