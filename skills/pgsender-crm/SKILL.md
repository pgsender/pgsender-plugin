---
name: pgsender-crm
description: >-
  Look up, create and update contacts in the PgSender CRM: find a person by
  name, email or phone, add tags and notes, change status, and see their deals.
  Use when the user asks about a lead, customer or contact in PgSender, or
  wants to log something against one.
---

# Find and update a CRM contact

Tools come from the `pgsender` MCP server and act inside the workspace the user
chose when connecting.

## Find the contact first

1. Call `list_contacts` with `search` (matches name, email, company or phone).
   Narrow with `tag` or `status` (`active`, `prospect`, `inactive`) when the list
   is long; it is paginated (`page`, `per_page`).
2. More than one match? Show the candidates (name, email, company) and ask which
   one. Never update a contact you guessed.
3. `get_contact` with the id returns the full record with tags and custom
   attributes.

## Change it

- **Fields** (name, email, phone, company, role, status, custom `attributes`):
  `update_contact` with the id and only the fields that change.
- **Tags:** `add_contact_tags` / `remove_contact_tags` with a list of tags. Tag
  changes can start the user's automations (tag added / tag removed), so say which
  tags you are changing before you do it.
- **Notes:** `add_contact_note` with the text in `body`; `list_contact_notes` reads
  the timeline.
- **New person:** `create_contact`. Sending an `email` that already exists updates
  that contact instead of creating a duplicate.
- **Custom fields:** `list_custom_fields` gives the valid attribute keys.

## Related records

- Deals: `list_opportunities`, `get_opportunity`, `update_opportunity_status`
  (pipelines from `list_pipelines`).
- Companies: `list_companies`, `link_contact_to_company`.
- Follow-ups: `create_task`, `list_tasks`.

## Scopes

`contacts:read` / `contacts:write` (and `opportunities:*`, `companies:*`,
`tasks:*` for the related tools).
