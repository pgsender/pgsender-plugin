---
name: pgsender-social-posts
description: >-
  Publish or schedule a social post across several PgSender-connected accounts
  (Facebook, Instagram, X, LinkedIn, YouTube, TikTok, Google Business, Threads,
  Bluesky, Tumblr), post to a saved account group, check what went out and retry
  failed platforms. Use when the user asks to post, schedule, cross-post or
  re-send something through PgSender.
---

# Post and schedule across accounts

Tools come from the `pgsender` MCP server. The user's own PgSender account,
scopes and billing apply to every call.

## Steps

1. **Find the accounts.** Call `list_social_accounts` and match the user's words
   ("our Instagram", "the client's LinkedIn") to account ids. Never invent an id.
   If the user names a client or a set ("all of Acme's accounts"), call
   `list_account_groups` and use the group id as `account_group_ids`.
2. **Confirm the plan in one line** before publishing: text, accounts, and time
   (or "now"). Posting is visible to the public and cannot be unsent.
3. **Publish now** with `create_social_post`, or **later** with
   `schedule_social_post`:
   - `content`: the post text.
   - `platforms`: one entry per target network (`twitter` for X, `gmb` for Google
     Business).
   - `account_ids` and/or `account_group_ids`.
   - `media_urls`: public URLs of images or video, when there are any.
   - For scheduling, `scheduled_time` in ISO 8601 and the user's `timezone` (IANA,
     e.g. `Europe/Athens`). Send the time WITHOUT an offset so "9am tomorrow" means
     9am where the user is. A time ending in `Z` or `+hh:mm` ignores `timezone`.
4. **Check the result** with `list_social_posts` (filter `status`: `scheduled`,
   `published` or `failed`).
5. **Failed on some networks?** Call `retry_social_post` with the post id and only
   the failed platforms. Platforms that already published are never posted again.
   `RETRY_IN_PROGRESS` means a retry is still running: wait, then check again.

## Good to know

- X posts are charged per post (more when the text has a link); mention it when
  posting to X in bulk.
- An account that keeps failing may need reconnecting: `get_account_health` says
  why, and `get_account_reconnect_url` gives the user a link to fix it.
- Per-post results: `get_post_analytics` (needs the `analytics:read` scope).
- Writing the post first? `generate_caption` writes a platform-tuned caption.

## Scopes

`social:read` to list, `social:write` to post. A 403 `INSUFFICIENT_SCOPE` means the
user must reconnect and grant the scope on the PgSender consent screen.
