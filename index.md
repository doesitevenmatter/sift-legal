---
title: "Sift — Privacy Policy"
---


# Sift — Privacy Policy

**Last updated:** 2026-07-20

Sift ("the app") is an Atlassian Forge app for Jira Service Management (JSM) that uses AI to help agents triage incoming requests — flagging likely duplicate tickets and drafting replies to low-information ("noise") requests. This policy describes exactly what data the app handles, where it is stored, what leaves your Atlassian site, and what the app never does.

## 1. Summary

- The app runs on Atlassian's Forge platform and has no servers of its own.
- To generate its suggestions, the app sends the **text of an incoming request** (its summary and description) and the **summaries of candidate duplicate tickets from the same project** to **Google's Gemini API** for AI analysis. This is the app's only transmission of data outside Atlassian, and it is essential to the app's core function. See §2.1 and §5.
- The app's own persistent storage (Forge's built-in key-value store) holds only: your feature/language settings, a per-project index of prior tickets' issue key + summary used to find duplicates, and a monthly usage counter. It is scoped to your Atlassian site.
- The app's AI suggestions are stored as issue properties and, when an agent chooses to act on them, as ordinary Jira issue links and comments — all inside your own Atlassian site.
- The app has no analytics, no advertising SDKs, and no tracking. It makes no network calls other than to Atlassian's own Jira REST APIs and the Google Gemini API described below.

## 2. What data the app processes

### 2.1 Request text sent to Google Gemini (the AI provider)

When a new request is created in a JSM project where the app is enabled, the app sends the following to Google's Gemini API (`generativelanguage.googleapis.com`) over HTTPS to obtain its suggestions:

- The new request's **summary** and **description** (truncated to at most 2,000 characters).
- For duplicate detection: the **issue key and summary of up to a handful of candidate tickets** from the same project (each summary truncated to at most 500 characters), selected by a local text-similarity pre-filter.

The app does **not** send attachments, comment history, reporter identities, email addresses, account IDs, or any other field beyond the request text described above. The request is sent with an API key held by the app operator; the app uses a **paid Google Gemini tier**, under which Google does not use the submitted content to train its models. Google processes the request to return the AI suggestion and does not retain it for model training. See Google's API terms for details.

If AI analysis is unavailable, the app falls back to a purely local text-similarity check that involves no external transmission.

### 2.2 AI suggestions stored on the issue

The app stores its suggestion for each analyzed request as a Forge **issue property** on that issue (whether a duplicate is suspected and against which ticket, and whether the request looks like noise plus a drafted reply). This lives inside your Atlassian site. When — and only when — an agent clicks to act on a suggestion, the app performs the corresponding standard Jira action: creating an issue **link** between duplicates, or posting a **comment** (a customer-visible reply for a noise request, or otherwise as described in the app's UI). The app never posts a comment, link, or reply automatically; every outward action requires an agent's explicit click.

### 2.3 Duplicate-detection index

To find candidate duplicates without re-scanning every issue, the app keeps a lightweight per-project index in Forge's built-in storage containing each prior ticket's **issue key and summary text**. This index is stored inside your Atlassian site, scoped to your site, and is used solely to shortlist candidate duplicates for the AI step in §2.1. It is not transmitted anywhere except as the truncated candidate summaries described in §2.1.

### 2.4 Configuration and usage data

Site administrators configure the app (which features are on, reply language) through a settings page in Jira. This configuration, plus a monthly count of AI calls made (for the app's own rate limiting), is stored in Forge's built-in application storage, scoped to your Atlassian site. It contains no customer personal data.

### 2.5 What the app does not collect

- No analytics or usage-tracking data about your agents or customers.
- No cookies, fingerprinting, or cross-site tracking of any kind.
- No reporter identities, email addresses, or account IDs are sent to the AI provider.
- No data is sold, shared with advertisers, or used to build profiles of any kind.

## 3. Where data is stored

- **Google Gemini API** — receives the request text described in §2.1 transiently to compute a suggestion, on a paid tier under which submitted content is not used for model training. This is the only data that leaves your Atlassian site.
- **Jira issues** (properties, links, comments) — the app's suggestions and any agent-approved actions, stored on issues inside your own Atlassian site, subject to your site's own data residency, retention, and access-control settings.
- **Forge application storage (KVS)** — the duplicate-detection index (§2.3), configuration, and usage counter (§2.4), scoped to your Atlassian site.

The app has no database, file store, or server infrastructure of its own.

## 4. Who can access the data

- **AI suggestions and any resulting links/comments** follow your existing Jira permission scheme — the app does not change or bypass it. Customer-visible replies are visible to the reporter; internal suggestions and properties are visible to agents.
- **Configuration data** is visible only to users with access to the app's admin settings page (Jira administrators).
- **Data sent to Google Gemini** is accessible to Google solely as the processor computing the suggestion, per Google's API terms, and is not used for training on the paid tier.

## 5. Third parties

Sift uses one third-party subprocessor: **Google LLC**, via the Google Gemini API, to perform the AI analysis at the core of the app's function. The data sent is limited to the request text described in §2.1. The app uses a paid Gemini tier under which submitted content is not used to train Google's models. Aside from Google Gemini, the app's only other network calls are to Atlassian's own Jira Cloud REST APIs, made using the Forge platform's built-in authentication. No other vendor processes any data.

## 6. Data retention and deletion

- **Data sent to Google Gemini** is processed transiently to return a suggestion and is not retained by Google for model training on the paid tier used by the app.
- **AI suggestions, links, and comments** persist on their Jira issues for as long as those issues exist, governed by your site's own retention settings.
- **The duplicate-detection index, configuration, and usage counter** persist in Forge storage until changed or until the app is uninstalled. Uninstalling the app removes its Forge storage. It does not retroactively delete links or comments already placed on issues, since those are ordinary Jira objects owned by your site.

## 7. Children's privacy

The app is intended for use by businesses in a support context and is not directed at children. It does not knowingly collect data from children.

## 8. Changes to this policy

If this policy changes, the updated version will be published at the same URL with a revised "Last updated" date.

## 9. Contact

Questions about this policy or how Sift handles data can be sent to:

**alenkomras@gmail.com**
