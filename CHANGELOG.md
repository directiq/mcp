# Changelog

All notable changes to the DirectIQ MCP server (`https://mcp.directiq.com/mcp`) are documented here. This project follows [Semantic Versioning](https://semver.org).

## [0.4.0] - 2026-12-14
Follows the December 2026 update of the [DirectIQ API v2 docs](https://docs.directiq.com/reference/introduction) (65 → 133 operations). 96 tools; every tool now uses v2.

### Added
- Campaigns: `directiq_update_campaign`, `directiq_pause_campaign`, `directiq_schedule_campaign`, `directiq_cancel_campaign`, `directiq_duplicate_campaign`, `directiq_archive_campaign` (also unarchives), and `directiq_send_test` (a campaign or template to up to 10 addresses). `directiq_create_campaign` takes `excludedDomainIds`.
- Templates: `directiq_update_template`, `directiq_duplicate_template`, and `directiq_delete_template`.
- `directiq_duplicate_segment`, `directiq_list_excluded_domains`, `directiq_add_excluded_domain`, and `directiq_list_transactional_emails`. `directiq_list_contacts` filters by `tagId`.
- Automation flows, landing pages, subscription forms, and surveys: list, get, create, publish/disable, plus form submissions and survey results and responses. These endpoints are documented but not yet live on the DirectIQ API; until they are, the tools say so.

### Changed (breaking)
- Contact tags use v2: `directiq_tag_contact` takes `contactIds` and `tagId` or `tag` (a name, created if missing); `directiq_untag_contact` takes `tagId` and `contactId`; `directiq_list_tags` is paged with contact counts.
- `directiq_get_contact` returns property values and no longer returns notes.
- Removing a contact from its only list deletes the contact.

### Fixed
- `directiq_write_request` returned an invalid result for responses with no body, such as any `DELETE`.

## [0.3.0] - 2026-12-12
Moves to the new [DirectIQ API v2](https://docs.directiq.com/reference/introduction) (`https://api.directiq.com/v2`). The legacy v1 API is still used where v2 has no equivalent: contact tags, a contact by ID, renaming a list, and list membership by contact ID.

### Added
- Contacts: `directiq_import_contacts` (1 to 1,000 at once), `directiq_contact_activity`, `directiq_contact_segments`, and `directiq_add_contact_note`.
- Contact properties (custom fields): `directiq_list_contact_properties`, `directiq_create_contact_property`, and `directiq_delete_contact_property`. Property values can be set when importing or updating contacts.
- Segments: `directiq_get_segment` (with its contact count), `directiq_create_segment`, `directiq_update_segment`, and `directiq_delete_segment`.
- Campaigns: `directiq_create_campaign`, which schedules a campaign or, with `sendNow: true`, sends it right away, and `directiq_campaign_breakdown` for opens or clicks by domain, link, mail client, device, or country.
- Templates: `directiq_list_templates`, `directiq_get_template`, and `directiq_create_template`.
- Senders and domains: `directiq_list_senders`, `directiq_add_sender`, `directiq_confirm_sender`, `directiq_list_domains`, `directiq_add_domain`, and `directiq_verify_domain`.
- Transactional email: `directiq_get_transactional_email` (delivery status, opens, clicks, bounce, complaint). `directiq_send_email` adds attachments and an `idempotencyKey` that makes retries safe.
- Webhooks: `directiq_list_webhooks`, `directiq_list_webhook_topics`, `directiq_create_webhook`, `directiq_update_webhook`, and `directiq_delete_webhook`.
- Suppression lists: `directiq_list_suppression_lists`, `directiq_create_suppression_list`, `directiq_list_suppressed_emails`, `directiq_add_suppressed_emails`, and `directiq_remove_suppressed_email`.
- `directiq_list_endpoints` lists every v2 operation first, each with a link to its reference page, and can filter by `group`. The passthrough tools accept group `v2`.
- Error messages include the API's error `code`, field validation errors, `request_id`, and `Retry-After`.

### Changed (breaking)
- List tools page with `limit` (1–100) and `pageToken` and return `{ data, has_more, next_page_token }`: `directiq_list_contacts`, `directiq_list_lists`, `directiq_list_segments`, `directiq_list_campaigns`, and `directiq_campaign_report`. Results use the v2 field names (snake_case).
- `directiq_list_contacts` can filter by `listId`, `segmentId`, `status`, or `email`.
- `directiq_update_contact` takes `email`, `firstName`, `lastName`, `status`, and `properties` instead of a free-form `fields` object.
- `directiq_campaign_report` uses `spam_complaints` instead of `complaints` and adds `domain` and `bounceType` filters.
- `directiq_campaign_stats` returns the campaign's v2 statistics (deliveries, unique and total opens and clicks, hard and soft bounces, forwards, and rates) in one request.
- `directiq_send_email` takes `html` instead of `content`.
- `directiq_list_campaigns` no longer lists A/B test sends or automation flow emails.
- `directiq_delete_list` runs in the background and also deletes contacts that are on no other list.
- `directiq_create_list` returns the existing list when the name is already taken.
- A `403` whose response explains why the account can't do something (for example the free plan's list limit) is reported with that reason instead of as a rejected API key.

## [0.2.0] - 2026-10-29
### Added
- Campaign tools: `directiq_list_campaigns`, `directiq_get_campaign`, `directiq_campaign_stats` (recipients, opens, clicks, bounces, unsubscribes, complaints, and rates), and `directiq_campaign_report` (the contacts behind each result).
- Contact tools: `directiq_upsert_contact` (create or update a contact on a list) and `directiq_delete_contact`.
- List tools: `directiq_rename_list`, `directiq_delete_list`, `directiq_add_contact_to_list`, `directiq_remove_contact_from_list`, and `directiq_list_segments`.
- Tag tools: `directiq_rename_tag`, `directiq_delete_tag`, `directiq_tag_contact`, and `directiq_untag_contact`.
- Server card at `/.well-known/mcp/server-card.json`.

### Changed
- Every tool description now says what the tool returns, when to use it instead of related tools, and its side effects.
- A `tools/call` without an API key now returns HTTP 401 with `WWW-Authenticate: ApiKey header="x-api-key"`. `initialize` and `tools/list` still work without a key.
- Upgraded to zod 4 and the latest MCP SDK; resolved all known dependency vulnerabilities.

### Fixed
- `directiq_list_contacts` always failed because it sent `page` instead of `pageNumber`. It now takes `pageNumber` and `pageSize` (50–500, default 50).

## [0.1.0] - 2026-10-12
### Added
- Hosted remote MCP server over Streamable HTTP at `https://mcp.directiq.com/mcp` (MCP protocol 2025-06-18).
- API-key authentication through the `x-api-key` header.
- 15 tools with MCP annotations: account overview; contact count, list, get, and update; list list, get, and create; tag list, get, and create; transactional email send; API endpoint discovery; generic read and write requests.
