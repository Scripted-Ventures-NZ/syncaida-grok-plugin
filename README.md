# Syncaida for Grok

Syncaida is a connected business platform for CRM, projects, jobs, manufacturing, inventory, support tickets, calendar, and email. This plugin connects Grok, Grok Bot, and Cursor to one Syncaida organisation through the hosted MCP server at `https://mcp.syncaida.com/mcp`.

You sign in to Syncaida with OAuth. The assistant receives a short-lived access token, not your password. It can only see and do what your role already allows in the organisation you choose when you connect.

The plugin is a manifest, one skill, and one remote MCP server. It contains no hooks, install scripts, or credentials.

## What you can ask

With a connected account, the assistant can read records you can already see in Syncaida:

- Unread email and email details
- Calendar events and meetings
- Tasks, workboards, and cards
- CRM accounts, contacts, contact briefs, and notes
- Sales leads, including tier, tags, and activity
- Sales opportunities and contracts
- Support tickets and comments
- Invoices
- Projects and project tasks
- Jobs and job operations
- Inventory
- Leave balances, who is on leave, and the team directory
- Search across contacts, accounts, tickets, opportunities, contracts, and leads

With **Read and write** access it can also:

- Create tasks and notes, and log time
- Create and update CRM accounts, contacts, and sales leads (up to 25 leads at a time)
- Convert a lead into an opportunity
- Save a real LinkedIn page URL on a lead, account, or contact
- Prepare an email reply draft (a draft is not sent)

Sending an email draft or ticket reply, logging a phone call, and creating, moving, or deleting a calendar event stay behind a Syncaida approval link. The link expires within about 10 minutes. Open it, review the exact action, and approve it in Syncaida before anything happens.

The connector cannot approve purchase orders, payments, or other financial transactions, and it cannot delete emails, tasks, or accounts.

## Install and connect

Use the path for the product you have. Each connection is one Syncaida organisation and one access mode. A consent screen that does not offer an access mode is read only.

### Grok Bot

When Syncaida is listed:

1. Open **Connect Apps** in the sidebar. On mobile, open it from your avatar.
2. Search for **Syncaida**, choose **Add**, then **Authenticate**.
3. Sign in at Syncaida, including two-step verification if your organisation requires it.
4. Choose the organisation and the access mode, then allow access.
5. In chat, type `@` and attach Syncaida.

Before it is listed, ask the bot in chat:

```text
Add a custom MCP server named syncaida at https://mcp.syncaida.com/mcp using streamable HTTP.
```

Confirm the card only if the URL is exactly that address. Do not paste a token or password into the chat. Complete the Syncaida sign-in from the connect card.

### Cursor

When Syncaida is listed, open **Customize**, search for **Syncaida**, choose **Install**, and complete the Syncaida sign-in.

To connect before it is listed, add the server to `.cursor/mcp.json` in a project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "syncaida": {
      "url": "https://mcp.syncaida.com/mcp"
    }
  }
}
```

Cursor and Grok Build discover this server's OAuth settings and register a public client with PKCE. Leave client secrets and bearer tokens out of the file. Sign in when prompted, then pick the organisation and access mode. Hosted Cloud Agents use the servers configured for your account or team; a file only on your laptop does not sign those agents in.

### Grok

Grok on the web uses connectors. Listing inside Grok itself is still marked coming soon on the marketplace form, so connect the server directly:

1. Open [grok.com/connectors](https://grok.com/connectors).
2. Choose **New Connector**, then **Custom**.
3. Enter `https://mcp.syncaida.com/mcp`.
4. Sign in to Syncaida, choose the organisation and access mode, and allow access.

On Grok Business and Enterprise, an admin may need to provision the connector before members can use it.

### `grok` CLI

Install this plugin from GitHub:

```bash
grok plugin install Scripted-Ventures-NZ/syncaida-grok-plugin --trust
grok plugin enable syncaida
```

`--trust` enables the bundled MCP server and skill from this repository. Confirm the source is `Scripted-Ventures-NZ/syncaida-grok-plugin` before accepting the install. After the plugin is in the [xAI plugin marketplace](https://github.com/xai-org/plugin-marketplace), you can install it by name from that catalog instead.

To add the MCP server without the skill:

```bash
grok mcp add --transport http syncaida https://mcp.syncaida.com/mcp
grok mcp doctor syncaida
```

The first tool call opens a browser for Syncaida sign-in. The CLI stores the token locally. Do not put a token on the command line.

Check what loaded with `grok plugin details syncaida` and `grok inspect`.

## OAuth

| | |
| --- | --- |
| MCP endpoint | `https://mcp.syncaida.com/mcp` (Streamable HTTP, `type: "http"`) |
| Protected resource metadata | `https://mcp.syncaida.com/.well-known/oauth-protected-resource` |
| Path metadata returned on HTTP 401 | `https://mcp.syncaida.com/.well-known/oauth-protected-resource/mcp` |
| Authorization server | `https://api.syncaida.com` |
| Grant | Authorization code with PKCE `S256`, plus refresh tokens |
| Client registration | Dynamic client registration at `https://api.syncaida.com/oauth/register` |

Scopes advertised by the MCP resource: `openid`, `profile`, `email`, `syncaida.read`, `syncaida.write`, `syncaida.communications`, `syncaida.calendar.write`, `syncaida.destructive`.

The authorization server supports additional scopes that this MCP resource does not advertise. Financial approval is not one of the connector's scopes.

### Access levels

Nothing is pre-selected. You choose **Read only** or **Read and write** when Syncaida offers the choice.

| What the assistant can do | Access needed | Approval in Syncaida |
| --- | --- | --- |
| Read records you are permitted to see | Read only | Not needed |
| Create tasks and notes, log time, create and update accounts, contacts, and leads, including LinkedIn pages | Read and write | Not needed |
| Prepare email reply drafts | Read and write | Not needed; drafts are not sent |
| Send an email draft or ticket reply, or log a call | Read and write | Required every time |
| Create or move a calendar event | Read and write | Required every time |
| Delete a calendar event | Read and write | Required every time |

Read and write allows the actions listed on the Syncaida consent screen. Messages, calendar changes, and deletions still wait for you to open that request's approval link.

## Example prompts

- "What's on my calendar this week, and which jobs are due?" — reads calendar and jobs.
- "Brief me on [contact name] before my meeting." — reads the CRM contact, notes, and recent activity.
- "Summarise the open support tickets assigned to me, urgent ones first." — reads tickets.
- "Which opportunities close this month, and what are they worth?" — reads the pipeline.
- "Show my tier A leads tagged [tag], highest score first." — reads leads.
- "Draft a reply to the unread email from [contact name] saying we can deliver next week. Do not send it." — needs Read and write. Saves a draft only.
- "Create a high-priority task to follow up with [account name] next Tuesday at 10:00." — needs Read and write.
- "Add these companies as leads, with tier and tags, and skip any we already have." — needs Read and write. At most 25 at a time.
- "Send the reply draft to [contact name]." — needs Read and write, then you open the approval link. The assistant cannot send it by itself.
- "Move tomorrow's [meeting] to 15:00." — needs Read and write and a fresh approval link.

## Security and data handling

- Syncaida applies your organisation's roles on every request and returns only the information that request asks for, from the organisation you selected.
- You sign in on Syncaida. Revoke the app at any time under **Settings → Integrations → Authorized applications**. Revoking stops new tool calls and token refreshes. Information an assistant has already received stays under that product's own terms and privacy policy.
- For each request, Syncaida records which tool ran, when, for whom, and from which app, along with the IP address and device or browser details. The connector request log stores an input hash, response size, status, and timing, not request or response content. That log is kept for 90 days, and expired entries are deleted during daily maintenance. Approval records keep the proposed action and its outcome. Changes to organisation data stay in Syncaida's audit history.
- Saving a new LinkedIn page on an account or contact starts the same profile lookup as in Syncaida and counts toward the organisation's usage.
- This repository does not contain hooks, executable installers, or secrets. The only endpoint it configures is `https://mcp.syncaida.com/mcp`.

## Troubleshooting

**Sign-in keeps returning to the start.** Allow pop-ups and cookies for syncaida.com, and finish sign-in in the window that opens. Complete two-step verification in Syncaida first if your organisation requires it. Then remove the connector and add it again.

**The assistant is looking at the wrong organisation.** The connection is fixed to the organisation you picked. Revoke it under **Settings → Integrations → Authorized applications**, connect again, and choose the other organisation.

**A tool says it needs more access.** You connected as read only. Revoke the app, connect again, and choose **Read and write**. If the consent page offers no access mode, remove the connector, add it again, and sign in. If the choice is still missing, email support@syncaida.com. If Syncaida says you do not have permission, the action is outside your role; ask a Syncaida administrator.

**An approval link expired.** Ask for the same action again and approve the new link. Links last about 10 minutes, sometimes less.

**A record you can see in Syncaida is missing.** The assistant only sees your records in the connected organisation. Check that you can open the record yourself, then ask with a more specific name or reference.

## Support

Email [support@syncaida.com](mailto:support@syncaida.com). Include which product you used (Grok Bot, Cursor, Grok, or the `grok` CLI) and what you asked it to do.

Plugin source: [Scripted-Ventures-NZ/syncaida-grok-plugin](https://github.com/Scripted-Ventures-NZ/syncaida-grok-plugin). Product site: [syncaida.com](https://syncaida.com).
