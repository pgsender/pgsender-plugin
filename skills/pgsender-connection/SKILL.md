---
name: pgsender-connection
description: >-
  Explain and fix PgSender connection problems: signing in, missing
  permissions (INSUFFICIENT_SCOPE), no active subscription, a paused account, reaching an API feature
  that has no dedicated tool, and disconnecting. Use when a PgSender tool
  returns an auth, scope or billing error, or the user asks how to connect,
  reconnect or disconnect PgSender.
---

# PgSender connection and errors

## Connecting

The `pgsender` MCP server signs the user in with their PgSender account
(OAuth). On first use the client opens a PgSender page where the user picks a
workspace and the permissions (scopes) to grant. No API key is pasted anywhere.

The account needs an active subscription to a plan that includes API access. A
workspace without one cannot be connected; the page says why.

## When a tool returns an error

| Error | Meaning | What to tell the user |
|---|---|---|
| HTTP 401 / authorization required | Not signed in, or the session ended | Reconnect PgSender in the client's MCP settings. |
| 403 `INSUFFICIENT_SCOPE` | The permission for this action was not granted | Reconnect and tick the named scope on the consent screen. |
| 403 `SUBSCRIPTION_REQUIRED` | The account has no active subscription | Choose or renew a plan in PgSender. If another company manages the account, ask them. Stop calling tools until then - every call is refused, and reconnecting does not help. |
| 403 `PLAN_NO_API_ACCESS` | The plan does not include API access | Move to a plan that includes it. Stop calling tools until then. |
| Account paused (`BILLING_PAUSED`) | An invoice is unpaid | Pay it in PgSender; access returns once it clears. Stop calling tools until then - every call is refused. |
| 429 | Rate limit | Wait, then try again with fewer calls. |

Show the error text as the server gives it; it already says what to fix.

## Anything without a dedicated tool

The server covers the whole PgSender API through three tools: `search_operations`
(find an operation by intent, e.g. "shorten a url"), `describe_operation` (its
parameters), then `execute_operation`. Operations that change data need
`confirm=true` - only set it once the user clearly asked for that change.

## Disconnecting

In PgSender: **Settings > Developer API > Connections**, then **Disconnect** next
to the client. Access stops immediately.

Help: support@pgsndr.com - docs: https://docs.pgsndr.com/apps/grok
