# Troubleshooting

## "Missing API key" or HTTP 401 when calling a tool

The client connected but didn't send the `x-api-key` header, so the server rejected the tool call with HTTP 401 and the message "Missing API key. Configure your DirectIQ API key in your MCP client settings." Listing tools works without a key, so a client can show the tools and still fail here. Check that:

- the header name is exactly `x-api-key` (or use `Authorization: Bearer <key>`);
- your client's config uses the right key for headers (`headers` in Cursor, VS Code and Cline, `serverUrl` plus `headers` in Windsurf, `env_http_headers` in Codex);
- you restarted the client after editing its config.

## Authentication or "401/403" errors from DirectIQ

The key was sent but DirectIQ rejected it. It may be mistyped, revoked, or from another account. Generate a new key in **Settings → API Keys** and update your client.

## "405 Method not allowed"

The server only accepts `POST` on `/mcp` (stateless Streamable HTTP; no SSE stream). Make sure your client uses the **Streamable HTTP** transport, not the older SSE transport. If your client only supports stdio, use the `mcp-remote` bridge shown in the Claude Desktop setup in [clients.md](clients.md).

## "HTTP 406: … is not available on the DirectIQ API"

The DirectIQ API doesn't serve that endpoint yet. Flows, landing pages, subscription forms, surveys, and excluded domains are documented but not yet released; their tools will start working once DirectIQ releases them, with no update needed. For a passthrough call, also check the path with `directiq_list_endpoints`.

## Campaign creation fails with "From email domain must be verified"

Campaigns must be sent from a confirmed sender on a verified sending domain. Ask *"Which of my senders are on a verified domain?"*, or add and verify your domain with `directiq_add_domain` and `directiq_verify_domain`. Transactional email doesn't have this requirement.

## Listing contacts or other lists

List tools return `{ data, has_more, next_page_token }`. Pass `limit` (1–100, default 25), and while `has_more` is true call again with `pageToken` set to `next_page_token`.

## Sending email fails

- The `from` address must be a confirmed sender on your account. Ask *"Give me an overview of my DirectIQ account"* to see your confirmed senders.
- The subject (2–100 characters) and HTML body must each be at least 2 characters.
- To find out whether an email was delivered, opened, or bounced, ask for its status by ID (`directiq_get_transactional_email`).
- Sends count toward your DirectIQ plan; check your plan's sending limits.

## A tool I need is missing

Check the [tool reference](tools.md) first: there are dedicated tools for contacts, custom fields, lists, segments, tags, campaigns, templates, senders, domains, transactional email, webhooks, suppression lists, excluded domains, flows, landing pages, subscription forms, and surveys. If none fits, use `directiq_list_endpoints` to find the DirectIQ API operation, then call it with `directiq_read_request` (GET) or `directiq_write_request` (POST/PUT/PATCH/DELETE), using group `v2` where possible. Each v2 operation links its page in the [API reference](https://docs.directiq.com/reference/introduction).

You can also [open an issue](https://github.com/directiq/mcp/issues) to request a dedicated tool.

## Still stuck?

- Help center: https://help.directiq.com
- Email: support@directiq.com
