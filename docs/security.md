# Authentication and security

## Authentication

The server uses your DirectIQ API key. OAuth is planned.

1. Log in to the [DirectIQ dashboard](https://app.directiq.com).
2. Go to **Settings → API Keys** and copy a key, or generate a new one.
3. Send it with every request in the `x-api-key` header. `Authorization: Bearer <key>` also works.

`initialize` and `tools/list` work without a key, so clients and directories can see which tools exist. A `tools/call` without a key is rejected with HTTP 401 and `WWW-Authenticate: ApiKey header="x-api-key"`.

## What the key can do

The server acts with the full permissions of the DirectIQ account the key belongs to. It does not store your key: each request is handled on its own (stateless Streamable HTTP), and the key is forwarded to the DirectIQ API over HTTPS only for that request. Keys are redacted from server logs and error messages.

## Keeping your key safe

- Never paste your key into a chat or commit it to a repository.
- Prefer client features that store secrets securely, such as VS Code `inputs` with `"password": true` or environment variables in Codex.
- Use a separate key for each client so you can revoke one without affecting the others.
- Revoke or rotate keys at any time in **Settings → API Keys**. Revoked keys stop working right away.

## Tools that change data

| Tool | Effect |
|---|---|
| `directiq_send_email` | Sends a real email from a confirmed sender on your account; can't be recalled |
| `directiq_create_campaign`, `directiq_schedule_campaign`, `directiq_update_campaign` | Schedule or immediately send a campaign to real recipients |
| `directiq_send_test` | Emails a test of a campaign or template to up to 10 addresses |
| `directiq_create_flow`, `directiq_set_flow_status` | Publishing a flow starts emailing contacts as they meet its trigger |
| `directiq_create_landing_page`, `directiq_update_landing_page`, `directiq_set_landing_page_published` | Publish a public web page |
| `directiq_submit_subscription_form` | Signs a person up; double opt-in forms email them |
| `directiq_cancel_campaign`, `directiq_archive_campaign` | Cancel a campaign for good (archiving an unsent campaign cancels it) |
| `directiq_add_sender` | Emails a confirmation code to the new sender address |
| `directiq_create_webhook`, `directiq_update_webhook` | Send account events, including recipient addresses and email bodies, to the webhook URL |
| `directiq_delete_contact`, `directiq_delete_list`, `directiq_delete_tag`, `directiq_delete_segment`, `directiq_delete_template`, `directiq_delete_contact_property`, `directiq_delete_webhook` | Permanently delete data. Deleting a list also deletes contacts that are on no other list |
| `directiq_upsert_contact`, `directiq_import_contacts`, `directiq_update_contact` | Create contacts or overwrite contact fields and status |
| `directiq_rename_list`, `directiq_rename_tag`, `directiq_update_segment`, `directiq_update_template`, `directiq_set_survey_status` | Overwrite a name, rules, content, or status |
| `directiq_remove_contact_from_list`, `directiq_untag_contact`, `directiq_remove_suppressed_email` | Remove a membership, a tag, or a suppression. Removing a contact from its only list deletes the contact |
| `directiq_pause_campaign`, `directiq_duplicate_campaign`, `directiq_duplicate_template`, `directiq_duplicate_segment`, `directiq_add_excluded_domain`, `directiq_create_subscription_form`, `directiq_create_survey` | Add or pause data without sending email |
| `directiq_create_list`, `directiq_create_tag`, `directiq_create_segment`, `directiq_create_template`, `directiq_create_contact_property`, `directiq_create_suppression_list`, `directiq_add_contact_to_list`, `directiq_tag_contact`, `directiq_add_contact_note`, `directiq_add_suppressed_emails`, `directiq_add_domain`, `directiq_verify_domain`, `directiq_confirm_sender` | Add data or settings |
| `directiq_write_request` | Any POST/PUT/PATCH/DELETE on the DirectIQ API, including bulk deletes |

Every tool declares MCP annotations so clients can ask before running these. Keep your client's tool-approval prompts on, and only auto-approve read-only tools.

Email can only be sent from sender addresses you have confirmed in DirectIQ.

## Policies

- Privacy policy: https://www.directiq.com/privacy-policy
- Terms of service: https://www.directiq.com/terms-of-service

## Reporting a security issue

Email support@directiq.com with "Security" in the subject. Please don't open a public issue for a vulnerability.
