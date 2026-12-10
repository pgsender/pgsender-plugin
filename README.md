<p align="center"><img src="assets/logo.svg" width="96" alt="PgSender logo"></p>

# PgSender plugin

Run your social media, CRM and content work from Grok, Cursor and other
AI agents. This plugin connects your agent to the hosted **PgSender MCP server**
and adds skills that teach it the right order of calls.

- **Social:** publish or schedule posts across connected accounts and account
  groups, answer comments and DMs, read per-post analytics, retry failed posts.
- **CRM:** contacts, tags, notes, companies, opportunities, pipelines, tasks.
- **AI content:** articles, images, video, speech, slide decks, short clips.
- **SEO:** keyword research, difficulty, live SERPs, domain rankings, competitors,
  backlinks, site audits.
- **Everything else** in the PgSender API through `search_operations` ->
  `describe_operation` -> `execute_operation`.

## Connect

You need a PgSender account with an active subscription to a plan that includes
API access. There is no API key to paste.

1. Install the plugin in your client (below).
2. On first use the client opens a PgSender sign-in page. Sign in, pick the
   workspace, choose the permissions to grant, and click **Allow**.
3. Ask the agent, for example:
   - "Schedule this announcement on all of Acme's accounts for 9am tomorrow my time."
   - "Find the contact Maria at Northwind and add the tag `vip`."
   - "Keyword ideas for 'vegan meal prep' in the UK, with difficulty."
   - "Write a blog post on our spring offer and tell me when it is ready."

Server URL (for clients that add MCP servers by hand):

```
https://mcp.pgsndrhq.com/mcp
```

Transport: Streamable HTTP. Auth: OAuth 2.1 (discovery via
`/.well-known/oauth-protected-resource`, dynamic client registration, PKCE).

### Install

- **Cursor and Cursor-format marketplaces:** install **PgSender** from the marketplace. Manifest:
  `.cursor-plugin/plugin.json`.
- **Grok Build:** install from the xAI plugin marketplace. Manifest:
  `.grok-plugin/plugin.json` + `.mcp.json`.
- **Agent Plugins clients:** root `plugin.json` + `mcp.json`
  ([Agent Plugins 1.0.0](https://agent-plugins.org)).
- **Local test (Cursor):** clone this repo into `~/.cursor/plugins/local/pgsender`
  and reload.

## Skills

| Skill | Use it for |
|---|---|
| `pgsender-social-posts` | Post now or schedule across accounts and groups, check and retry |
| `pgsender-jobs` | Wait for generated content, clips, video edits and long SEO lookups |
| `pgsender-crm` | Find, update, tag and annotate contacts; related deals and tasks |
| `pgsender-seo` | Keyword research, rankings, competitors, backlinks |
| `pgsender-connection` | Sign-in, permission and billing errors; disconnecting |

## Permissions

You choose the scopes on the Allow page (for example `social:read`,
`social:write`, `contacts:read`, `seo:read`). A tool that needs a scope you did not
grant answers `INSUFFICIENT_SCOPE`; reconnect and grant it. Billing, plan limits
and rate limits are the same as in the PgSender app.

## Disconnect

In PgSender go to **Settings > Developer API > Connections** and click
**Disconnect** next to the client. Access stops at once. You can also remove the
plugin from your client.

## What this plugin contains

Configuration and Markdown only: no scripts, hooks or local code. It talks to one
network endpoint, `https://mcp.pgsndrhq.com/mcp`, which signs you in through
`https://api.pgsndrhq.com` and `https://app.pgsndrhq.com`. It stores no credentials;
your client keeps the OAuth token.

## Support

- Email: support@pgsndr.com
- Website: https://pgsndr.com
- Docs: https://docs.pgsndr.com/apps/grok
- Privacy: https://pgsndr.com/legal/privacy - Terms: https://pgsndr.com/legal/terms

## License

MIT - see [LICENSE](LICENSE).
