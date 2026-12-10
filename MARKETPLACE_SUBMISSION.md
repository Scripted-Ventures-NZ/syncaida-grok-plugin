# Marketplace submission

This file is the hand-off for listing Syncaida. It is not installed with the plugin.

Submit only after the commit you want to ship is on the default branch of [Scripted-Ventures-NZ/syncaida-grok-plugin](https://github.com/Scripted-Ventures-NZ/syncaida-grok-plugin). `git ls-remote` below reads that branch's `HEAD`. A branch name, a tag, or an abbreviated SHA fails catalog validation.

Two listings are separate:

1. A pull request to [xai-org/plugin-marketplace](https://github.com/xai-org/plugin-marketplace) for the Grok plugin catalog.
2. The form at [grok.com/marketplace/submit-a-plugin](https://grok.com/marketplace/submit-a-plugin) for Grok Bot, Cursor, and Grok.

Before either submission, publish a square SVG or PNG logo on a solid background plate (not a transparent wordmark) and prepare a demo Syncaida organisation for reviewers. Send demo sign-in details to the reviewer out of band. Do not commit a password or token to this repository, and do not put a production password in the form.

## 1. Catalog entry for `xai-org/plugin-marketplace`

Fork [xai-org/plugin-marketplace](https://github.com/xai-org/plugin-marketplace), branch from `main`, and append this single object to the `plugins` array in `.grok-plugin/marketplace.json`. Do not edit `.grok-plugin/plugin-index.json` by hand.

Replace `<40-char-lowercase-sha>` with the SHA from the command in the next section. The validator accepts only 40 lowercase hex characters.

```json
{
  "name": "syncaida",
  "description": "Connects to Syncaida, the connected business platform for CRM, projects, jobs, manufacturing, inventory, tickets, calendar, and email, through the hosted Syncaida MCP server.",
  "category": "productivity",
  "source": {
    "source": "url",
    "url": "https://github.com/Scripted-Ventures-NZ/syncaida-grok-plugin.git",
    "sha": "<40-char-lowercase-sha>"
  },
  "homepage": "https://syncaida.com",
  "keywords": [
    "syncaida",
    "syncaida crm",
    "syncaida erp",
    "syncaida jobs",
    "syncaida inventory",
    "syncaida projects",
    "syncaida tickets",
    "syncaida calendar",
    "syncaida email",
    "syncaida mcp"
  ],
  "domains": [
    "syncaida.com",
    "www.syncaida.com",
    "mcp.syncaida.com",
    "api.syncaida.com"
  ],
  "author": {
    "name": "Syncaida",
    "url": "https://syncaida.com"
  }
}
```

Keywords are brand-scoped so catalog review does not flag generic trigger words. Every keyword contains `syncaida`.

### Pin the commit, regenerate, and validate

From a checkout of your `plugin-marketplace` fork:

```bash
git ls-remote https://github.com/Scripted-Ventures-NZ/syncaida-grok-plugin.git HEAD
```

The first field of that line is the 40-character SHA. Paste it into `source.sha`, then run the same checks CI runs:

```bash
python3 scripts/generate-plugin-index.py
python3 scripts/validate-catalog.py
python3 scripts/generate-plugin-index.py --check
```

Commit both `.grok-plugin/marketplace.json` and the regenerated `.grok-plugin/plugin-index.json`.

### Pull request

Open the pull request against `main` on `xai-org/plugin-marketplace`. The repository's pull request template is the checklist below; copy it into the PR body and tick the boxes after the commands succeed.

```markdown
## What this PR does

- Plugin name: syncaida
- Type: remote source
- Source URL + pinned SHA: https://github.com/Scripted-Ventures-NZ/syncaida-grok-plugin.git @ <40-char-lowercase-sha>
- Homepage: https://syncaida.com

## Ownership

- [x] I own this plugin or have the right to distribute it.
- [x] The `source` repo is published under our official org (Scripted-Ventures-NZ).

## Checklist

- [x] Added/updated exactly one entry in `.grok-plugin/marketplace.json` (valid JSON, kebab-case `name`).
- [x] Remote source pins a full 40-char lowercase commit `sha`, and that commit is public + reachable.
- [x] Regenerated `.grok-plugin/plugin-index.json` (`python3 scripts/generate-plugin-index.py`).
- [x] `python3 scripts/validate-catalog.py` passes locally.
- [x] `python3 scripts/generate-plugin-index.py --check` passes locally.
- [x] `homepage` + clear `description` set; local plugins include `README.md` + `.grok-plugin/plugin.json`.
- [x] License is stated (MIT).

## Security

- [x] No `curl | bash`, remote-code download/exec, or `postinstall` RCE.
- [x] No reading/exfiltration of secrets, tokens, `.env`, or env vars.
- [x] Hooks and MCP scope are least-privilege. This plugin has no hooks and no scripts. It declares one remote MCP server.
- Network endpoints this plugin calls (and why): `https://mcp.syncaida.com/mcp` (Streamable HTTP MCP). OAuth discovery: `https://mcp.syncaida.com/.well-known/oauth-protected-resource` and `https://mcp.syncaida.com/.well-known/oauth-protected-resource/mcp`. Authorization server: `https://api.syncaida.com` (authorization code + PKCE S256, refresh tokens, dynamic client registration at `https://api.syncaida.com/oauth/register`).
- Credentials/permissions it requires (and why): the user signs in to their own Syncaida organisation. No API key or client secret is shipped in the plugin. MCP resource scopes: `openid`, `profile`, `email`, `syncaida.read`, `syncaida.write`, `syncaida.communications`, `syncaida.calendar.write`, `syncaida.destructive`.

## Notes for reviewers

First-party Syncaida plugin from Scripted Ventures (GitHub org Scripted-Ventures-NZ). A demo Syncaida organisation for review is provided separately. The public logo on the submission form is a square SVG or PNG on a solid background plate.

Messages, ticket replies, call logging, and calendar creates, moves, and deletes return a Syncaida approval link (about 10 minutes). The connector cannot approve purchase orders, payments, or other financial transactions, and it cannot delete emails, tasks, or accounts.
```

## 2. Ready-to-paste form copy

Form: [grok.com/marketplace/submit-a-plugin](https://grok.com/marketplace/submit-a-plugin).

These limits are the form's `maxLength` values: first and last name 40, work email 254, organization 100, organization handle 40, website, logo URL, and repository or MCP URL 200, and both text areas 600. The counts on the paste blocks below were measured against this file. Replace the angle-bracket placeholders. Tick "I've tested it locally and in the app, and it works as expected." only after that testing is done.

| Field | Paste this | Limit |
| --- | --- | --- |
| First name | `<first name>` | 40 |
| Last name | `<last name>` | 40 |
| Work email | `support@syncaida.com` | 254 |
| Organization | `Syncaida` | 100 |
| Organization handle | `syncaida` | 40 |
| Website | `https://syncaida.com` | 200 |
| Logo URL | `<public https URL of a square SVG or PNG on a solid background plate>` | 200 |
| Where should it be listed? | Grok (coming soon), Grok Bot, and Cursor | |
| MCP server URL or public GitHub repository | `https://github.com/Scripted-Ventures-NZ/syncaida-grok-plugin` | 200 |

The logo URL has to be a public square SVG or PNG on a solid background plate. A transparent wordmark is not accepted. Host it on a stable Syncaida URL before submitting.

If the handle `syncaida` is already taken, pick another lowercase handle with no spaces, such as `syncaida-hq`, and keep it. Handles identify the publisher.

### What it does

600-character limit. This block is 590 characters.

```text
Syncaida lets you ask about one organisation: unread email, calendar, tasks, CRM accounts and contacts, leads, opportunities, contracts, tickets, invoices, projects, jobs, inventory, leave, and the team directory. Read and write can create tasks and notes, log time, update accounts, contacts, and leads (25 at a time), convert leads, save LinkedIn URLs, and prepare email drafts. Sending mail or ticket replies, logging calls, and calendar creates, moves, or deletes return an approval link that expires in about 10 minutes. It cannot approve payments or delete emails, tasks, or accounts.
```

### How to test it

600-character limit. This block is 565 characters with the `<demo email>` placeholder. Replacing that placeholder with `marketplace-review@syncaida.com` brings it to 584. After you substitute the real demo address, confirm the pasted text is still 600 characters or fewer. Give the reviewer the demo password separately, not in a public pull request.

```text
Demo org only; password sent separately. Sign in as <demo email>. Install https://github.com/Scripted-Ventures-NZ/syncaida-grok-plugin or add https://mcp.syncaida.com/mcp (Streamable HTTP). Choose that org and Read and write.
1. "What's on my calendar this week?" Expect events.
2. "Summarise my open tickets." Expect status only.
3. "Draft a reply to my latest unread email. Do not send it." Expect a draft.
4. "Create a calendar hold tomorrow at 10:00." Expect an approval link until it is opened.
Refuses payment approval and deleting emails, tasks, or accounts.
```

Also give reviewers a demo Syncaida organisation whose data is safe to read and modify, with a user who can complete two-step verification if the org requires it. Read-only review is not enough to see approval links: the demo user needs Read and write, and someone available to open an approval link during review.
