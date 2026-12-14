# DirectIQ MCP Server

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.directiq.mcp%2Fdirectiq-blue)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.directiq.mcp/directiq)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![DirectIQ MCP connector](https://glama.ai/mcp/connectors/com.directiq.mcp/directiq/badges/score.svg)](https://glama.ai/mcp/connectors/com.directiq.mcp/directiq)
[![mcptry](https://mcptry.com/badge/com.directiq.mcp/directiq)](https://mcptry.com/servers/com.directiq.mcp/directiq)

Connect Claude, ChatGPT, Cursor, VS Code, Windsurf, and any other [Model Context Protocol](https://modelcontextprotocol.io) client to your **DirectIQ** account. Manage contacts, lists, segments, and tags; create, schedule, test, and analyze campaigns; build automation flows, landing pages, sign-up forms, and surveys; set up senders, domains, and webhooks; and send transactional email, all in plain language.

DirectIQ is an email marketing and transactional email platform for small businesses, with fast human support and pay-as-you-go pricing. → [directiq.com](https://www.directiq.com)

- **Endpoint:** `https://mcp.directiq.com/mcp`
- **Transport:** Streamable HTTP (remote, hosted by DirectIQ, nothing to install)
- **Auth:** DirectIQ API key in the `x-api-key` header, or `Authorization: Bearer <key>` (OAuth coming soon)
- **Server card:** `https://mcp.directiq.com/.well-known/mcp/server-card.json`
- **Registry name:** `com.directiq.mcp/directiq`

> This repository holds the public documentation, registry metadata, and client configuration for the hosted DirectIQ MCP server at `mcp.directiq.com`, operated by DirectIQ. There is nothing to install or build.

## Quick start

1. **Get an API key:** log in to the [DirectIQ dashboard](https://app.directiq.com), then go to **Settings → API Keys** and copy or generate a key. No account yet? [Sign up free](https://app.directiq.com/identity/signup/start).
2. **Add the server to your client:** see the snippets below.
3. **Try a prompt:** *"Give me an overview of my DirectIQ account."*

## Client setup

### Cursor
[Add to Cursor](https://www.directiq.com/mcp/cursor/). This link opens Cursor with the config filled in. Replace `YOUR_DIRECTIQ_API_KEY` with your key.

Or add it manually to `~/.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "directiq": {
      "url": "https://mcp.directiq.com/mcp",
      "headers": { "x-api-key": "YOUR_DIRECTIQ_API_KEY" }
    }
  }
}
```

### VS Code (GitHub Copilot)
Add to `.vscode/mcp.json`. VS Code prompts for the key and stores it securely:
```json
{
  "inputs": [
    { "type": "promptString", "id": "directiq_api_key", "description": "DirectIQ API key", "password": true }
  ],
  "servers": {
    "directiq": {
      "type": "http",
      "url": "https://mcp.directiq.com/mcp",
      "headers": { "x-api-key": "${input:directiq_api_key}" }
    }
  }
}
```

### Claude Code
```bash
claude mcp add --transport http directiq https://mcp.directiq.com/mcp --header "x-api-key: YOUR_DIRECTIQ_API_KEY"
```

### Claude Desktop
Until OAuth ships, use the `mcp-remote` bridge in `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "directiq": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.directiq.com/mcp", "--header", "x-api-key:${DIRECTIQ_API_KEY}"],
      "env": { "DIRECTIQ_API_KEY": "YOUR_DIRECTIQ_API_KEY" }
    }
  }
}
```

### Windsurf
`~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "directiq": {
      "serverUrl": "https://mcp.directiq.com/mcp",
      "headers": { "x-api-key": "YOUR_DIRECTIQ_API_KEY" }
    }
  }
}
```

### OpenAI Codex
`~/.codex/config.toml`, after setting `export DIRECTIQ_API_KEY=...`:
```toml
[mcp_servers.directiq]
url = "https://mcp.directiq.com/mcp"
env_http_headers = { "x-api-key" = "DIRECTIQ_API_KEY" }
```

### Any other MCP client
| Setting | Value |
|---|---|
| Transport | Streamable HTTP |
| URL | `https://mcp.directiq.com/mcp` |
| Header | `x-api-key: <your DirectIQ API key>` |

## Tools

96 tools, grouped by what they work on. Every tool uses the [DirectIQ API v2](https://docs.directiq.com/reference/introduction); the legacy v1 API is only a fallback for listing all contacts if the v2 listing fails. Full inputs for each tool are in the [tool reference](docs/tools.md).

List tools return a page at a time as `{ data, has_more, next_page_token }`. Pass `limit` (1–100) and, for the next page, `pageToken`.

| Tool | What it does | Behavior |
|---|---|---|
| **Account** | | |
| `directiq_account_overview` | Summarize the account: contacts by status, list and tag counts, confirmed senders, and sending domains. | read-only |
| **Contacts** | | |
| `directiq_list_contacts` | List contacts, optionally for one list, segment, or tag, by status, or by email address. | read-only |
| `directiq_get_contact` | Get one contact by ID with its status, tags, lists, and property values. | read-only |
| `directiq_contact_count` | Count contacts in total and by status, optionally only those created in a date range. | read-only |
| `directiq_upsert_contact` | Add one contact to a list, creating it or updating its name and properties. | **destructive**, idempotent |
| `directiq_import_contacts` | Import 1 to 1,000 contacts into a list in one call, with tags. | **destructive**, idempotent |
| `directiq_update_contact` | Change a contact's email, name, status (e.g. unsubscribe), or property values. | **destructive**, idempotent |
| `directiq_delete_contact` | Permanently delete a contact. | **destructive**, idempotent |
| `directiq_contact_activity` | List what happened to a contact: emails sent, opened, clicked, bounces, list, tag, and status changes. | read-only |
| `directiq_contact_segments` | List the segments a contact matches now. | read-only |
| `directiq_add_contact_note` | Add a note to a contact. | write |
| **Contact properties (custom fields)** | | |
| `directiq_list_contact_properties` | List custom fields with their type and merge tag. | read-only |
| `directiq_create_contact_property` | Create a text, number, or date custom field. | write |
| `directiq_delete_contact_property` | Delete a custom field and every contact's value for it. | **destructive**, idempotent |
| **Lists** | | |
| `directiq_list_lists` | List contact lists with their contact counts. | read-only |
| `directiq_get_list` | Get one list with its contact counts and estimated bounce rate. | read-only |
| `directiq_create_list` | Create a list (returns the existing one if the name is taken). | write, idempotent |
| `directiq_rename_list` | Rename a list. | **destructive**, idempotent |
| `directiq_delete_list` | Delete a list and the contacts that are on no other list. | **destructive**, idempotent |
| `directiq_add_contact_to_list` | Add an existing contact to a list. | write, idempotent |
| `directiq_remove_contact_from_list` | Take a contact off one list (deletes it if it is on no other list). | **destructive**, idempotent |
| **Segments** | | |
| `directiq_list_segments` | List segments with their rules. | read-only |
| `directiq_get_segment` | Get one segment with how many contacts match it now. | read-only |
| `directiq_create_segment` | Create a segment from rules (email, name, property, list, tag, status). | write |
| `directiq_update_segment` | Rename a segment or replace its rules. | **destructive**, idempotent |
| `directiq_duplicate_segment` | Copy a segment's rules into a new segment. | write |
| `directiq_delete_segment` | Delete a segment. | **destructive**, idempotent |
| **Contact tags** | | |
| `directiq_list_tags` | List contact tags with their contact counts. | read-only |
| `directiq_get_tag` | Get one contact tag with its contact counts. | read-only |
| `directiq_create_tag` | Create a contact tag (returns the existing one if the name is taken). | write, idempotent |
| `directiq_rename_tag` | Rename a contact tag. | **destructive**, idempotent |
| `directiq_delete_tag` | Delete a contact tag and remove it from every contact. | **destructive**, idempotent |
| `directiq_tag_contact` | Tag 1 to 1,000 contacts by tag ID or name, creating the tag if missing. | write, idempotent |
| `directiq_untag_contact` | Remove a tag from a contact. | **destructive**, idempotent |
| **Excluded domains** | | |
| `directiq_list_excluded_domains` | List email domains campaigns can exclude. | read-only |
| `directiq_add_excluded_domain` | Add a domain campaigns can exclude, e.g. a competitor's. | write, idempotent |
| **Campaigns** | | |
| `directiq_list_campaigns` | List campaigns with status, recipients, content, and totals. | read-only |
| `directiq_get_campaign` | Get one campaign with its settings and totals. | read-only |
| `directiq_campaign_stats` | Summarize how a campaign performed: deliveries, opens, clicks, bounces, unsubscribes, complaints, and rates. | read-only |
| `directiq_campaign_report` | List who received, opened, clicked, bounced, unsubscribed, or complained, with filters. | read-only |
| `directiq_campaign_breakdown` | Count opens or clicks by email domain, link, mail client, device, or country. | read-only |
| `directiq_create_campaign` | Create and schedule (or send now) a campaign to lists, segments, or tags. | write, open-world |
| `directiq_update_campaign` | Change a scheduled or paused campaign; only what you pass changes. | **destructive**, idempotent, open-world |
| `directiq_pause_campaign` | Stop a scheduled campaign from sending, keeping it editable. | write, idempotent |
| `directiq_schedule_campaign` | Schedule a paused campaign. | write, idempotent, open-world |
| `directiq_cancel_campaign` | Cancel a scheduled or paused campaign for good. | **destructive**, idempotent |
| `directiq_duplicate_campaign` | Copy a campaign as a paused draft. | write |
| `directiq_archive_campaign` | Archive or unarchive a campaign. | **destructive**, idempotent |
| `directiq_send_test` | Send a test of a campaign or template to up to 10 addresses. | write, open-world |
| **Templates** | | |
| `directiq_list_templates` | List email templates. | read-only |
| `directiq_get_template` | Get one template with its HTML. | read-only |
| `directiq_create_template` | Create an HTML template. | write |
| `directiq_update_template` | Change a template's name, subject, HTML, favorite, or archived flag. | **destructive**, idempotent |
| `directiq_duplicate_template` | Copy a template. | write |
| `directiq_delete_template` | Delete a template that no campaign uses. | **destructive**, idempotent |
| **Senders and domains** | | |
| `directiq_list_senders` | List sender addresses and whether each is confirmed. | read-only |
| `directiq_add_sender` | Add a sender address; DirectIQ emails it a confirmation code. | write, idempotent, open-world |
| `directiq_confirm_sender` | Confirm a sender with the emailed code. | write, idempotent |
| `directiq_list_domains` | List sending domains with the DNS records each needs. | read-only |
| `directiq_add_domain` | Add a sending domain and get its DNS records. | write, idempotent |
| `directiq_verify_domain` | Check a domain's DNS records now. | write, idempotent |
| **Transactional email** | | |
| `directiq_send_email` | Send a transactional email, with attachments and an optional idempotency key. | write, open-world |
| `directiq_list_transactional_emails` | List sent transactional emails by recipient or status. | read-only |
| `directiq_get_transactional_email` | Get a sent email's delivery status, opens, clicks, bounce, or complaint. | read-only |
| **Webhooks** | | |
| `directiq_list_webhooks` | List webhooks. | read-only |
| `directiq_list_webhook_topics` | List the events a webhook can subscribe to. | read-only |
| `directiq_create_webhook` | Create a signed webhook for email and domain events. | write, open-world |
| `directiq_update_webhook` | Change a webhook's URL, topics, secret, or pause it. | **destructive**, idempotent, open-world |
| `directiq_delete_webhook` | Delete a webhook. | **destructive**, idempotent |
| **Suppression lists** | | |
| `directiq_list_suppression_lists` | List suppression lists with their address counts. | read-only |
| `directiq_create_suppression_list` | Create a suppression list. | write |
| `directiq_list_suppressed_emails` | List or look up addresses on a suppression list. | read-only |
| `directiq_add_suppressed_emails` | Add 1 to 1,000 addresses to a suppression list. | write, idempotent |
| `directiq_remove_suppressed_email` | Remove an address from a suppression list. | **destructive**, idempotent |
| **Automation flows** | | |
| `directiq_list_flows` | List flows (welcome series, birthday emails, follow-ups) with status and trigger. | read-only |
| `directiq_get_flow` | Get one flow with its trigger and steps. | read-only |
| `directiq_create_flow` | Create a flow from a trigger and email and delay steps, as a draft or live. | write, open-world |
| `directiq_set_flow_status` | Publish a flow or disable it. | **destructive**, idempotent, open-world |
| **Landing pages** | | |
| `directiq_list_landing_pages` | List landing pages with status and URL. | read-only |
| `directiq_get_landing_page` | Get one landing page with its HTML. | read-only |
| `directiq_create_landing_page` | Create a landing page from HTML, as a draft or published. | write, open-world |
| `directiq_update_landing_page` | Change a landing page's name, domain, or content. | **destructive**, idempotent, open-world |
| `directiq_set_landing_page_published` | Publish or unpublish a landing page. | **destructive**, idempotent, open-world |
| **Subscription forms** | | |
| `directiq_list_subscription_forms` | List website sign-up forms. | read-only |
| `directiq_get_subscription_form` | Get a form with its fields and embed code. | read-only |
| `directiq_create_subscription_form` | Create a sign-up form for a list and get its embed code. | write |
| `directiq_submit_subscription_form` | Sign one person up through a form (double opt-in emails them). | write, idempotent, open-world |
| **Surveys** | | |
| `directiq_list_surveys` | List surveys with status. | read-only |
| `directiq_get_survey` | Get a survey with its questions. | read-only |
| `directiq_create_survey` | Create a survey with its questions, as a draft or live. | write |
| `directiq_set_survey_status` | Publish, disable, or re-enable a survey. | **destructive**, idempotent |
| `directiq_survey_results` | Get a survey's totals per question. | read-only |
| `directiq_survey_responses` | List respondents, or one contact's answers. | read-only |
| **Any other endpoint** | | |
| `directiq_list_endpoints` | List every known API operation, v2 first, with a docs link for each v2 operation. | read-only |
| `directiq_read_request` | Send a GET request to any DirectIQ endpoint (v2 or v1). | read-only |
| `directiq_write_request` | Send a POST, PUT, PATCH, or DELETE request to any DirectIQ endpoint (v2 or v1). | **destructive** |

Every tool declares MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) so your client can ask for confirmation before changes. API reference: [docs.directiq.com](https://docs.directiq.com/reference/introduction) (v2); legacy v1 schemas are at `https://rest.directiq.com/{core|contacts|subscription}/swagger/index.html`.

## Documentation

- [Client setup](docs/clients.md)
- [Tool reference](docs/tools.md): every tool with its inputs and annotations
- [Authentication and security](docs/security.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Instructions for AI installers (Cline)](llms-install.md)

## Example prompts

- "Give me an overview of my DirectIQ account: contacts, lists, tags, and confirmed senders."
- "How did my last campaign do? Show open, click, and unsubscribe rates, and which mail clients opened it."
- "Who clicked in the 'Fall Promo' campaign?"
- "Add jamie@example.com to my Newsletter list as Jamie Lee and tag them 'vip'."
- "Create a segment of Gmail contacts on my Newsletter list and tell me how many there are."
- "Schedule my 'Holiday Sale' template to the Newsletter list for Monday at 9am Eastern, from hello@mybusiness.com."
- "What has jamie@example.com opened and clicked this year?"
- "Add mail.mybusiness.com as a sending domain and tell me which DNS records to create."
- "Send a transactional email from hello@mybusiness.com to me@mybusiness.com with the subject 'Order confirmed' and a short thank-you message."
- "Pause my scheduled 'Holiday Sale' campaign, change the subject to 'Last chance', send me a test, then schedule it for Friday 8am."
- "Build a welcome flow for my Newsletter list: the 'Welcome' template right away, then 'Tips' two days later."
- "Create an NPS survey asking how likely people are to recommend us, 0 to 10, and publish it."

## Security and data handling

- Your API key is sent only as the `x-api-key` header over HTTPS to `mcp.directiq.com`. Never paste it into chat or commit it to a repository.
- The server acts with the permissions of the API key's DirectIQ account. Revoke or rotate keys anytime in **Settings → API Keys**.
- Emails can only be sent from confirmed sender addresses on your account.
- Tools marked **destructive** above can overwrite or permanently delete data (for example `directiq_delete_contact`, `directiq_delete_list`, and `directiq_write_request`). Keep your client's tool-approval prompts on, and only auto-approve read-only tools.
- Tool calls without an API key are rejected with HTTP 401; listing the tools works without one.
- Privacy policy: https://www.directiq.com/privacy-policy · Terms: https://www.directiq.com/terms-of-service

## Pricing

The MCP server is free to use. Emails sent through it count toward your normal DirectIQ plan, including pay-as-you-go. See [directiq.com/pricing](https://www.directiq.com/pricing).

## Support

- Help center: https://help.directiq.com
- Email: support@directiq.com
- Setup guide: https://www.directiq.com/mcp-setup/
- Issues with this repo or listing: [GitHub Issues](https://github.com/directiq/mcp/issues)

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

The documentation and configuration in this repository are licensed under the [MIT License](LICENSE). The DirectIQ service itself is governed by the [DirectIQ Terms of Service](https://www.directiq.com/terms-of-service).
