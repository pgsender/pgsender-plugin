---
name: pgsender-seo
description: >-
  Run live SEO research with PgSender: keyword ideas with search volume, keyword
  difficulty, who ranks for a query, a domain's rankings and competitors, and
  backlinks. Use when the user asks for keyword research, a content plan, a
  competitor or ranking check, or an SEO audit through PgSender.
---

# SEO research

The `pgsender` MCP server returns live search data. Each lookup is billed, so
pick the smallest set of calls that answers the question and reuse results.

## Keyword research for a topic

1. `seo_keyword_research` with a seed `keyword` (plus `location`, e.g.
   `United Kingdom`, and `language`, e.g. `en`, when the user's market is not the
   US). Returns ideas with monthly volume, CPC and competition.
2. `seo_keyword_difficulty` with the shortlist (`keywords` array) to see which are
   winnable (0-100).
3. `seo_serp` for the one or two best keywords to see who ranks today and which
   SERP features (People Also Ask etc.) appear.
4. Summarise as a table: keyword, volume, difficulty, intent, suggested page.

## A domain's position

- `seo_domain_overview` with `target` (e.g. `example.com`): keyword count, traffic
  value and position buckets.
- `seo_ranked_keywords`: the keywords it ranks for (`limit` up to 200).
- `seo_competitors`: domains competing on the same keywords.
- Links: `seo_backlinks_summary`, `seo_referring_domains`, `seo_backlink_anchors`,
  `seo_spam_score`, `seo_backlink_prospects`.

## Longer lookups

`seo_site_audit`, `seo_rank_history`, `seo_brand_lookup` and
`seo_prompt_explorer` run in the background; the server waits for them (30
seconds to about 2 minutes). If you get a job id back instead of a result, follow
the `pgsender-jobs` skill. `seo_rank_history` costs about ten times a normal
lookup - say so before running it.

## From research to content

`generate_article` with the chosen `topic` and `keywords` drafts the page; it may
return a job to poll.

## Scope

`seo:read`.
