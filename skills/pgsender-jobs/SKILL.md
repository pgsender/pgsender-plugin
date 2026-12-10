---
name: pgsender-jobs
description: >-
  Wait for a PgSender background job to finish and read its result: articles,
  images, videos, speech, slide decks, short clips, video edits and long SEO
  lookups. Use after any PgSender generate_* tool, seo_site_audit,
  seo_rank_history, generate_shorts or create_video_edit, or when the user asks
  "is it done yet" about PgSender work.
---

# Poll a job until it is done

Most PgSender tools answer in one call. Heavy work runs in the background: the
`pgsender` MCP server already waits a while for you and returns the finished
result when it can. When its wait budget runs out it returns an id instead - then
you poll.

## Which tool to poll

| Started with | Poll with | Done when |
|---|---|---|
| `generate_article`, `generate_image`, `generate_video`, `text_to_speech`, `generate_presentation`, `seo_site_audit`, `seo_rank_history`, `seo_brand_lookup`, `seo_prompt_explorer` | `get_job` with `job_id` | `status` is `completed` (or `failed`) |
| `generate_shorts` | `get_shorts` with the job uid (NOT `get_job`) | `status` is `completed` |
| `create_video_edit` | `get_video_edit` | `status` is `ready`; after `export_video_edit`, `completed` with an `output_url` |

## How to poll

1. Read the id from the response (`job_id`, `job_uid` or `uid`).
2. Call the matching tool above. If the job is `queued` or `processing`, tell the
   user it is still running and check again after a short pause - not in a tight
   loop. Videos and site audits can take several minutes.
3. On `completed`, give the user the result (text, hosted URL, file link).
4. On `failed` or `cancelled`, show the error message as given. Do not start the
   same job again without asking: generation is billed per run.

## Lost the id?

`list_jobs` lists recent jobs; filter by `status` (`queued`, `processing`,
`completed`, `failed`) or `type` (`video`, `article`, `image`...).

## Scopes

`jobs:read` to poll, plus the write scope of the tool that started the job (for
example `articles:write`, `images:write`, `videos:write`).
