# Tool reference

The DirectIQ MCP server exposes 63 tools. This page is generated from the server card at `https://mcp.directiq.com/.well-known/mcp/server-card.json` (copy: [`.well-known/mcp/server-card.json`](../.well-known/mcp/server-card.json)).

Each tool declares MCP annotations: `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint`. Clients use them to auto-approve reads and ask before changes.

Tools use the [DirectIQ API v2](https://docs.directiq.com/reference/introduction). List tools return `{ data, has_more, next_page_token }`; pass `pageToken` set to `next_page_token` for the next page.

## `directiq_account_overview`

**Account Overview** · read-only

Summarize the account in one call: contact totals by status, list count, contact tag count, confirmed sender addresses (with the default), and sending domains with their verification status. A good first call in a conversation, and the way to find a valid "from" address for directiq_send_email or directiq_create_campaign. Each section that fails to load is returned as { error } without failing the rest.

No arguments.

## `directiq_list_contacts`

**List Contacts** · read-only

List contacts one page at a time, oldest first, with each contact's ID, email, name, status, tags, lists, and contact property values. Pass listId or segmentId for the contacts of one list or segment, status="active" for the contacts campaigns are sent to, or email to look up one contact by address. Returns { data, has_more, next_page_token }; while has_more is true, call again with pageToken set to next_page_token. For counts only, use directiq_contact_count.

| Argument | Type | Required | Description |
|---|---|---|---|
| `listId` | integer | no | Only contacts on this list (from directiq_list_lists) |
| `segmentId` | integer | no | Only contacts matching this segment now |
| `status` | string: `active`, `awaiting_activation`, `passive`, `manually_disabled`, `unsubscribed`, `spam_complaint`, `bounced` | no | Only contacts with this status |
| `email` | string (email) | no | Only the contact with this address (letter case aside); ignored with listId or segmentId |
| `limit` | integer (min 1, max 100) | no | Results per page, 1–100 (default 25) |
| `pageToken` | string | no | next_page_token from the previous page; keep the other arguments the same |

## `directiq_get_contact`

**Get Contact** · read-only

Get one contact by numeric ID with its email, name, status, dates, tags, lists, and notes (with note IDs). To find a contact by email address, use directiq_list_contacts with email. Returns an error if no contact has that ID.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric contact ID (from directiq_list_contacts) |

## `directiq_contact_count`

**Contact Count** · read-only

Count the account's contacts: { total, by_status } with active, awaiting_activation, passive, manually_disabled, unsubscribed, spam_complaint, and bounced. Pass createdFrom and/or createdTo (both included) to count only contacts created in that period, e.g. sign-ups last month.

| Argument | Type | Required | Description |
|---|---|---|---|
| `createdFrom` | string | no | Only contacts created on or after this day, YYYY-MM-DD |
| `createdTo` | string | no | Only contacts created on or before this day, YYYY-MM-DD |

## `directiq_upsert_contact`

**Add or Update Contact** · **destructive**, idempotent

Add one contact to a list, creating it as an active contact if the email is new, or updating its name and contact property values if it already exists. Optionally applies tags (created if missing). Use this to create a contact; for many at once use directiq_import_contacts. Returns import counts (created, already_existing, added_to_list, excluded, found_in_suppression_list); addresses that unsubscribed, complained, or bounced are excluded.

| Argument | Type | Required | Description |
|---|---|---|---|
| `listId` | integer | yes | Numeric list ID (from directiq_list_lists) |
| `email` | string (email) | yes | Contact email address |
| `firstName` | string | no | First name; overwrites the existing value |
| `lastName` | string | no | Last name; overwrites the existing value |
| `properties` | array of objects | no | Contact property values to set (see directiq_list_contact_properties); properties not listed keep their value |
| `tags` | array of strings | no | Tag names to apply; missing tags are created |

## `directiq_import_contacts`

**Import Contacts** · **destructive**, idempotent

Import 1 to 1,000 contacts into a list in one call. New addresses become active contacts; existing ones are added to the list and, with updateExisting, get the names and property values sent. Every contact gets the tags. The whole request is rejected when any contact is invalid, so nothing is imported half way. Returns counts (received, duplicates, excluded, created, already_existing, added_to_list) and a batch_id.

| Argument | Type | Required | Description |
|---|---|---|---|
| `listId` | integer | yes | Numeric list ID (from directiq_list_lists) |
| `contacts` | array of objects (max 1000 items) | yes | 1 to 1,000 contacts; the same email more than once is imported once |
| `tags` | array of strings | no | Tag names added to every imported contact; missing tags are created |
| `updateExisting` | boolean | no | Overwrite names and property values of contacts that already exist (default false: only add them to the list) |

## `directiq_update_contact`

**Update Contact** · **destructive**, idempotent

Change an existing contact by ID: email, first or last name, status (e.g. "unsubscribed" or "manually_disabled" to stop sending to it, "active" to resume), or contact property values. Only the fields you pass change. Returns the updated contact. To create a contact use directiq_upsert_contact; for list or tag membership use the list and tag tools.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric contact ID (from directiq_list_contacts) |
| `email` | string (email) | no | New email address |
| `firstName` | string | no | New first name |
| `lastName` | string | no | New last name |
| `status` | string: `active`, `awaiting_activation`, `passive`, `manually_disabled`, `unsubscribed`, `spam_complaint`, `bounced` | no | New status |
| `properties` | array of objects | no | Contact property values to set (see directiq_list_contact_properties); properties not listed keep their value |

## `directiq_delete_contact`

**Delete Contact** · **destructive**, idempotent

Permanently delete a contact by ID, removing it from every list and tag. Unsubscribed, complained, and bounced addresses stay suppressed, so they are not sent campaigns if imported again. A contact that received a campaign in the current billing period can only be deleted once the next period starts (HTTP 409). This cannot be undone; confirm with the user first. To only take a contact off one list, use directiq_remove_contact_from_list.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric contact ID (from directiq_list_contacts) |

## `directiq_contact_activity`

**Contact Activity** · read-only

List what happened to one contact, most recent first: emails sent, opened, and clicked (with the campaign or flow email), list and tag changes, bounces, and status changes. Covers the last 365 days unless occurredFrom says otherwise. Returns { data, has_more, next_page_token }; while has_more is true, call again with pageToken set to next_page_token.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric contact ID (from directiq_list_contacts) |
| `type` | string: `created`, `updated`, `deleted`, `added_to_list`, `removed_from_list`, `added_to_tag`, `removed_from_tag`, `sent_email`, `opened_email`, `clicked_link`, `soft_bounced`, `hard_bounced`, `activated`, `passive`, `awaiting_activation`, `manually_disabled`, `unsubscribed`, `spam_complaint` | no | Only activity of this type |
| `occurredFrom` | string | no | Only activity on or after this day, YYYY-MM-DD (default 365 days ago) |
| `occurredTo` | string | no | Only activity on or before this day, YYYY-MM-DD |
| `limit` | integer (min 1, max 100) | no | Results per page, 1–100 (default 25) |
| `pageToken` | string | no | next_page_token from the previous page; keep the other arguments the same |

## `directiq_contact_segments`

**Contact Segments** · read-only

List every segment one contact matches right now, as { data: [{ id, name }] }. Each segment is evaluated, so this is slower on accounts with many segments.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric contact ID (from directiq_list_contacts) |

## `directiq_add_contact_note`

**Add Contact Note** · write

Add a private note (up to 500 characters) to a contact, e.g. a call summary, and return it with its ID. Existing notes are shown by directiq_get_contact; edit or delete one with directiq_write_request (PATCH or DELETE /contacts/{id}/notes/{note_id} in group v2).

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric contact ID (from directiq_list_contacts) |
| `note` | string | yes | Note text, up to 500 characters |

## `directiq_list_contact_properties`

**List Contact Properties** · read-only

List the account's contact properties (custom fields such as company or birthday) with ID, name, type (text, number, date), short_code (the merge tag name), and date_format. Use the IDs to set values with directiq_update_contact or directiq_upsert_contact, or in segment rules. Returns { data, has_more, next_page_token }; while has_more is true, call again with pageToken set to next_page_token.

| Argument | Type | Required | Description |
|---|---|---|---|
| `type` | string: `text`, `number`, `date` | no | Only properties of this type |
| `limit` | integer (min 1, max 100) | no | Results per page, 1–100 (default 25) |
| `pageToken` | string | no | next_page_token from the previous page; keep the other arguments the same |

## `directiq_create_contact_property`

**Create Contact Property** · write

Create a contact property (custom field) and return it with its ID and short_code. Names are unique in the account, letter case aside. Date properties need a dateFormat as offered in the Dashboard, e.g. "MM/dd/yyyy"; the API itself always takes and returns ISO dates.

| Argument | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Property name, e.g. "Company" |
| `type` | string: `text`, `number`, `date` | yes | Value type |
| `dateFormat` | string | no | Required for date properties only, e.g. "MM/dd/yyyy" |
| `isPublic` | boolean | no | The Dashboard's "Make this field public" setting |

## `directiq_delete_contact_property`

**Delete Contact Property** · **destructive**, idempotent

Permanently delete a contact property together with every contact's value for it. This cannot be undone; confirm with the user first.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric contact property ID (from directiq_list_contact_properties) |

## `directiq_list_lists`

**List Contact Lists** · read-only

List the account's contact lists, oldest first, with ID, name, and contact counts (total, active, inactive). Use to find a list ID before importing contacts, creating a campaign, or calling directiq_get_list. Returns { data, has_more, next_page_token }; while has_more is true, call again with pageToken set to next_page_token.

| Argument | Type | Required | Description |
|---|---|---|---|
| `limit` | integer (min 1, max 100) | no | Results per page, 1–100 (default 25) |
| `pageToken` | string | no | next_page_token from the previous page; keep the other arguments the same |

## `directiq_get_list`

**Get Contact List** · read-only

Get one contact list by ID: name, contact counts (total, active, inactive) with when they were counted, estimated bounce rate, and created and updated dates. To see its contacts, use directiq_list_contacts with listId. Returns an error if no list has that ID.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric list ID (from directiq_list_lists) |

## `directiq_create_list`

**Create Contact List** · write, idempotent

Create an empty contact list and return it with its ID. If the account already has a list with this name, that list is returned instead, so it is safe to retry. Free-plan accounts can have up to 5 lists. Add contacts afterwards with directiq_upsert_contact or directiq_import_contacts.

| Argument | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | List name, 1–200 characters |

## `directiq_rename_list`

**Rename Contact List** · **destructive**, idempotent

Rename a contact list by ID. Its contacts are unchanged; the previous name is overwritten.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric list ID (from directiq_list_lists) |
| `name` | string | yes | New name, 1–200 characters |

## `directiq_delete_list`

**Delete Contact List** · **destructive**, idempotent

Delete a contact list by ID. Deletion runs in the background. Contacts that are on no other list are deleted with it; contacts also on other lists are kept. Contacts that received a campaign in the current billing period stay until the next period, and the list is removed once it is empty. This cannot be undone; confirm with the user first. To only take one contact off the list, use directiq_remove_contact_from_list.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric list ID (from directiq_list_lists) |

## `directiq_add_contact_to_list`

**Add Contact to List** · write, idempotent

Add an existing contact (by contact ID) to a list. Adding a contact that is already on the list has no effect. To add someone by email who may not exist yet, use directiq_upsert_contact.

| Argument | Type | Required | Description |
|---|---|---|---|
| `listId` | integer | yes | Numeric list ID (from directiq_list_lists) |
| `contactId` | integer | yes | Numeric contact ID (from directiq_list_contacts) |

## `directiq_remove_contact_from_list`

**Remove Contact from List** · **destructive**, idempotent

Remove a contact from one list. The contact stays in the account and on its other lists; to delete the contact entirely, use directiq_delete_contact.

| Argument | Type | Required | Description |
|---|---|---|---|
| `listId` | integer | yes | Numeric list ID (from directiq_list_lists) |
| `contactId` | integer | yes | Numeric contact ID (from directiq_list_contacts) |

## `directiq_list_segments`

**List Segments** · read-only

List saved segments (rule-based groups of contacts) with ID, name, and rules. Contacts are not counted here; use directiq_get_segment for a segment's contact count, or directiq_list_contacts with segmentId for its contacts. Returns { data, has_more, next_page_token }; while has_more is true, call again with pageToken set to next_page_token.

| Argument | Type | Required | Description |
|---|---|---|---|
| `limit` | integer (min 1, max 100) | no | Results per page, 1–100 (default 25) |
| `pageToken` | string | no | next_page_token from the previous page; keep the other arguments the same |

## `directiq_get_segment`

**Get Segment** · read-only

Get one segment by ID with its rules and how many contacts match it now (contact_count; null on very large accounts). Returns an error if no segment has that ID.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric segment ID (from directiq_list_segments) |

## `directiq_create_segment`

**Create Segment** · write

Create a segment from rules, e.g. contacts whose email contains "gmail.com" and who are on list 12, and return it with its ID. Names are unique in the account, letter case aside. Rules that refer to a property, list, or tag the account lacks are rejected. Campaigns can then target the segment.

| Argument | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Segment name |
| `rules` | array of objects | yes | Segment rules, evaluated in order. Properties, lists, and tags are checked against the account |

## `directiq_update_segment`

**Update Segment** · **destructive**, idempotent

Rename a segment and/or replace all of its rules, and return it. Passing rules replaces every existing rule. Campaigns sending to the segment use the new rules from then on.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric segment ID (from directiq_list_segments) |
| `name` | string | no | New name |
| `rules` | array of objects | no | Segment rules, evaluated in order. Properties, lists, and tags are checked against the account |

## `directiq_delete_segment`

**Delete Segment** · **destructive**, idempotent

Delete a segment. Contacts are not affected, but campaigns set to send to or exclude it lose it. This cannot be undone; confirm with the user first.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric segment ID (from directiq_list_segments) |

## `directiq_list_tags`

**List Tags** · read-only

List every contact tag in the account with its ID and name. Use to check whether a tag exists or to find its ID before renaming or deleting it, or to target a campaign at tagged contacts.

No arguments.

## `directiq_get_tag`

**Get Tag** · read-only

Get one contact tag by ID with its name and details. Use directiq_list_tags to find the ID. Returns an error if no tag has that ID.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric tag ID (from directiq_list_tags) |

## `directiq_create_tag`

**Create Tag** · write

Create a new contact tag and return it with its ID. Check directiq_list_tags first to avoid duplicates. To tag a contact, use directiq_tag_contact, which also creates missing tags.

| Argument | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Tag name |

## `directiq_rename_tag`

**Rename Tag** · **destructive**, idempotent

Rename a contact tag by ID. Contacts keep the tag under its new name; the previous name is overwritten.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric tag ID (from directiq_list_tags) |
| `name` | string | yes | New tag name |

## `directiq_delete_tag`

**Delete Tag** · **destructive**, idempotent

Permanently delete a contact tag by ID and remove it from every contact. Contacts are kept. This cannot be undone; confirm with the user first.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric tag ID (from directiq_list_tags) |

## `directiq_tag_contact`

**Tag Contact** · write, idempotent

Apply one or more tags to a contact by contact ID. Tags that do not exist yet are created. Applying a tag the contact already has has no effect.

| Argument | Type | Required | Description |
|---|---|---|---|
| `contactId` | integer | yes | Numeric contact ID (from directiq_list_contacts) |
| `tags` | array of strings | yes | Tag names to apply |

## `directiq_untag_contact`

**Untag Contact** · **destructive**, idempotent

Remove a tag from a contact, identified by the contact email and the tag name. The tag itself and the contact are kept; to delete the tag everywhere, use directiq_delete_tag.

| Argument | Type | Required | Description |
|---|---|---|---|
| `email` | string (email) | yes | Contact email address |
| `tag` | string | yes | Tag name to remove |

## `directiq_list_campaigns`

**List Campaigns** · read-only

List the account's campaigns, oldest first, with ID, name, type, status, sender, recipients (list, segment, and tag IDs), subject, template, send time, and, once sending has started, totals in stats. A/B test sends and automation flow emails are not listed. Returns { data, has_more, next_page_token }; while has_more is true, call again with pageToken set to next_page_token. Use the IDs with directiq_campaign_stats or directiq_campaign_report.

| Argument | Type | Required | Description |
|---|---|---|---|
| `limit` | integer (min 1, max 100) | no | Results per page, 1–100 (default 25) |
| `pageToken` | string | no | next_page_token from the previous page; keep the other arguments the same |

## `directiq_get_campaign`

**Get Campaign** · read-only

Get one campaign by ID: name, type, status, archived flag, tags, sender, recipients (included and excluded lists, segments, and tags), subject, preheader, template ID, language, send time and time zone, settings, and, once it has started sending, totals in stats.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric campaign ID (from directiq_list_campaigns) |

## `directiq_campaign_stats`

**Campaign Stats** · read-only

Summarize how a campaign performed: recipients, delivered, unique and total opens and clicks, hard and soft bounces, unsubscribes, complaints, and forwards, plus open, click, bounce, unsubscribe, and complaint rates. stats is null until the campaign starts sending. Use directiq_campaign_report to see which contacts did what, and directiq_campaign_breakdown for opens or clicks by domain, link, client, device, or country.

| Argument | Type | Required | Description |
|---|---|---|---|
| `campaignId` | integer | yes | Numeric campaign ID (from directiq_list_campaigns) |

## `directiq_campaign_report`

**Campaign Report** · read-only

List the rows behind one campaign result, in the order they were recorded: who received it (recipients), opened it (with device, mail client, and location), clicked (one row per recipient and link), bounced (with the reason), unsubscribed, or reported it as spam (spam_complaints). Optionally filter to one email address, and for clicks to one link, for opens to one email domain, or for bounces to hard or soft. Returns { data, has_more, next_page_token }; while has_more is true, call again with pageToken set to next_page_token. For totals only, use directiq_campaign_stats.

| Argument | Type | Required | Description |
|---|---|---|---|
| `campaignId` | integer | yes | Numeric campaign ID (from directiq_list_campaigns) |
| `type` | string: `recipients`, `opens`, `clicks`, `bounces`, `unsubscribes`, `spam_complaints` | yes | Which result to list |
| `email` | string (email) | no | Only rows for this email address |
| `link` | string | no | For type "clicks" only: only clicks on this exact URL |
| `domain` | string | no | For type "opens" only: only opens by addresses of this domain, e.g. "gmail.com" |
| `bounceType` | string: `hard`, `soft` | no | For type "bounces" only: only hard or only soft bounces |
| `limit` | integer (min 1, max 100) | no | Results per page, 1–100 (default 25) |
| `pageToken` | string | no | next_page_token from the previous page; keep the other arguments the same |

## `directiq_campaign_breakdown`

**Campaign Breakdown** · read-only

Count a campaign's opens or clicks grouped by one detail, most first: by email domain (opens only), link (clicks only), mail client, device, or country. Returns { data: [{ value, count }], has_more }; has_more means more values exist beyond limit (there are no further pages).

| Argument | Type | Required | Description |
|---|---|---|---|
| `campaignId` | integer | yes | Numeric campaign ID (from directiq_list_campaigns) |
| `by` | string: `domain`, `link`, `mail_client`, `device`, `country` | yes | The detail to group by |
| `type` | string: `opens`, `clicks` | no | Count opens or clicks (default: clicks when by is "link", otherwise opens) |
| `limit` | integer (min 1, max 100) | no | How many values to return, 1–100 (default 25) |

## `directiq_create_campaign`

**Create Campaign** · write, open-world

Create a regular email campaign from a template and schedule it to real recipients: at sendAt, or right away when sendNow is true. Recipients are lists, segments, and contact tags, minus any excluded ones. The sender must be confirmed (see directiq_list_senders) and every list, segment, tag, and template must belong to the account. Emails real people and uses sending credits; show the user the name, sender, subject, recipients, and send time and get their confirmation before calling. Returns the campaign.

| Argument | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Internal campaign name |
| `fromName` | string | yes | Sender name recipients see, e.g. "Acme Store" |
| `fromEmail` | string (email) | yes | Sender address; must be a confirmed sender |
| `templateId` | integer | yes | Numeric template ID (from directiq_list_templates) |
| `subject` | string | yes | Subject line |
| `preheader` | string | no | Preview text shown after the subject in most inboxes |
| `listIds` | array of integers | no | Send to the contacts on these lists (from directiq_list_lists) |
| `segmentIds` | array of integers | no | Send to the contacts matching these segments (from directiq_list_segments) |
| `contactTagIds` | array of integers | no | Send to the contacts with these tags (from directiq_list_tags) |
| `excludedListIds` | array of integers | no | Skip the contacts on these lists |
| `excludedSegmentIds` | array of integers | no | Skip the contacts matching these segments |
| `excludedContactTagIds` | array of integers | no | Skip the contacts with these tags |
| `language` | string | yes | Language of the unsubscribe footer, e.g. "en" (default) |
| `sendAt` | string (date-time) | no | When to send, ISO 8601 with offset, e.g. "2026-11-03T09:00:00+01:00"; the offset sets the time zone |
| `sendNow` | boolean | no | Set true to send immediately; required when sendAt is omitted |
| `tags` | array of strings | no | Campaign tag names for organizing campaigns; missing ones are created |
| `gradualSend` | boolean | no | Spread the send out over time |
| `googleAnalytics` | boolean | no | Add Google Analytics tracking parameters to links |

## `directiq_list_templates`

**List Templates** · read-only

List the account's email templates, oldest first, with ID, name, subject, favorite flag, and tags (no HTML). Use a template ID with directiq_create_campaign, or directiq_get_template for its HTML. Returns { data, has_more, next_page_token }; while has_more is true, call again with pageToken set to next_page_token.

| Argument | Type | Required | Description |
|---|---|---|---|
| `limit` | integer (min 1, max 100) | no | Results per page, 1–100 (default 25) |
| `pageToken` | string | no | next_page_token from the previous page; keep the other arguments the same |

## `directiq_get_template`

**Get Template** · read-only

Get one template by ID with its name, subject, tags, and full HTML. The drag-and-drop editor design (design_json, often very large) is left out unless includeDesign is true.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric template ID (from directiq_list_templates) |
| `includeDesign` | boolean | no | Include the drag-and-drop editor design JSON (default false) |

## `directiq_create_template`

**Create Template** · write

Create an HTML email template and return it with its ID, ready to use with directiq_create_campaign. The HTML is stored as in the Dashboard's HTML editor.

| Argument | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Template name |
| `subject` | string | yes | Default subject line |
| `html` | string | yes | The full HTML body |

## `directiq_list_senders`

**List Senders** · read-only

List the account's sender addresses with ID, name, email, reply_to, is_default, and status (confirmed or pending). Only confirmed senders can be used as the "from" of campaigns and transactional email. Returns { data, has_more, next_page_token }; while has_more is true, call again with pageToken set to next_page_token.

| Argument | Type | Required | Description |
|---|---|---|---|
| `status` | string: `confirmed`, `pending` | no | Only senders with this status |
| `limit` | integer (min 1, max 100) | no | Results per page, 1–100 (default 25) |
| `pageToken` | string | no | next_page_token from the previous page; keep the other arguments the same |

## `directiq_add_sender`

**Add Sender** · write, idempotent, open-world

Add a sender address. DirectIQ emails a confirmation code to that address and returns the sender as pending; ask the user for the code and pass it to directiq_confirm_sender before sending from it. If the account already has the address, it is returned unchanged and nothing is emailed.

| Argument | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | The name recipients see, e.g. "Acme Store" |
| `email` | string (email) | yes | The sender address |
| `replyTo` | string (email) | no | Where replies go: the address itself (default) or another confirmed sender |

## `directiq_confirm_sender`

**Confirm Sender** · write, idempotent

Confirm a pending sender with the code DirectIQ emailed to its address, and return the sender. Confirming an already confirmed sender succeeds too. To email a new code, use directiq_write_request with POST /senders/{id}/confirmation_code in group v2.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric sender ID (from directiq_list_senders) |
| `code` | string | yes | The code from the confirmation email |

## `directiq_list_domains`

**List Sending Domains** · read-only

List the account's sending domains with status (verified or pending), the DNS records each needs (with whether the last check found them), and when they were last checked. Returns { data, has_more, next_page_token }; while has_more is true, call again with pageToken set to next_page_token.

| Argument | Type | Required | Description |
|---|---|---|---|
| `status` | string: `verified`, `pending` | no | Only domains with this status |
| `limit` | integer (min 1, max 100) | no | Results per page, 1–100 (default 25) |
| `pageToken` | string | no | next_page_token from the previous page; keep the other arguments the same |

## `directiq_add_domain`

**Add Sending Domain** · write, idempotent

Add a sending domain and return it with the DNS records to create at the domain's DNS provider. If the account already has the domain, it is returned unchanged. The domain stays pending until the records are added and checked with directiq_verify_domain.

| Argument | Type | Required | Description |
|---|---|---|---|
| `domain` | string | yes | The domain name only, e.g. "example.com" |

## `directiq_verify_domain`

**Verify Sending Domain** · write, idempotent

Check a sending domain's DNS records now and return what was found: each record says whether it was found, and the domain becomes verified once all are. DNS changes can take a while to appear, so retry later if records are still missing. Domains are also re-checked in the background.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric domain ID (from directiq_list_domains) |

## `directiq_send_email`

**Send Transactional Email** · write, open-world

Send one transactional email (a receipt, confirmation, or one-to-one message) from a confirmed sender (see directiq_list_senders). It is queued at once, delivered to real recipients, cannot be recalled, and uses one credit. Returns the email with its id and status; follow delivery with directiq_get_transactional_email. Pass an idempotencyKey (e.g. a UUID) so a retry never sends twice. Not for bulk marketing: use directiq_create_campaign.

| Argument | Type | Required | Description |
|---|---|---|---|
| `from` | string (email) | yes | Sender address; must be a confirmed sender on the account |
| `fromName` | string | no | Sender display name, e.g. "Acme Support" |
| `to` | string (email) | yes | Recipient email address |
| `subject` | string | yes | Subject line, 2–100 characters |
| `html` | string | yes | Message body as HTML (plain text is sent as-is) |
| `cc` | array of strings | no | CC recipient addresses |
| `bcc` | array of strings | no | BCC recipient addresses |
| `attachments` | array of objects | no | Files to attach |
| `idempotencyKey` | string | no | Makes retries safe: repeating a send with the same key returns the original email without sending again |

## `directiq_get_transactional_email`

**Get Transactional Email** · read-only

Get a sent transactional email by ID with its status (queued, sent, failed, or blocked), when it was sent, its HTML, and what happened after: opens, clicks, and any bounce (with type and reason) or spam complaint. For each individual open or click, use directiq_read_request with /transactionals/{id}/events in group v2.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | string (uuid) | yes | Transactional email ID (a UUID, from directiq_send_email) |

## `directiq_list_webhooks`

**List Webhooks** · read-only

List the account's webhooks with ID, URL, status (active or inactive), and topics. Signing secrets are not included. Returns { data, has_more, next_page_token }; while has_more is true, call again with pageToken set to next_page_token.

| Argument | Type | Required | Description |
|---|---|---|---|
| `status` | string: `active`, `inactive` | no | Only webhooks with this status |
| `limit` | integer (min 1, max 100) | no | Results per page, 1–100 (default 25) |
| `pageToken` | string | no | next_page_token from the previous page; keep the other arguments the same |

## `directiq_list_webhook_topics`

**List Webhook Topics** · read-only

List the event topics a webhook can subscribe to, with category and description, e.g. email.sent, email.opened, email.clicked, email.bounced, email.complaint (transactional email only) and domain.verified, domain.unverified.

No arguments.

## `directiq_create_webhook`

**Create Webhook** · write, open-world

Create a webhook that POSTs events to your URL as they happen, signed with HMAC-SHA256 in the X-DirectIQ-Signature header. Subscribe to topics (see directiq_list_webhook_topics) or allTopics. The response is the only one that includes the signing secret, so tell the user to store it. Account data such as recipient addresses and email bodies is sent to that URL.

| Argument | Type | Required | Description |
|---|---|---|---|
| `url` | string | yes | Public https:// URL that receives the events as POST requests |
| `topics` | array of strings | no | Topics to receive, e.g. ["email.opened", "email.clicked"] |
| `allTopics` | boolean | no | Receive every topic, including topics added later |
| `secret` | string | no | Signing secret, 16–100 characters; one is generated when left out on create |
| `active` | boolean | no | Start receiving events right away (default true) |

## `directiq_update_webhook`

**Update Webhook** · **destructive**, idempotent, open-world

Change a webhook's URL, topics, signing secret, or status, and return it. Only the fields you pass change. Passing topics replaces them and turns allTopics off. Set active false to pause deliveries without deleting it. Deliveries already in progress finish with the previous URL and secret.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric webhook ID (from directiq_list_webhooks) |
| `url` | string | no | Public https:// URL that receives the events as POST requests |
| `topics` | array of strings | no | Replaces the subscribed topics |
| `allTopics` | boolean | no | true receives every topic and clears topics |
| `secret` | string | no | Signing secret, 16–100 characters; one is generated when left out on create |
| `active` | boolean | no | false pauses deliveries; true resumes them |

## `directiq_delete_webhook`

**Delete Webhook** · **destructive**, idempotent

Delete a webhook. New events stop at once; deliveries already in progress may still arrive.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric webhook ID (from directiq_list_webhooks) |

## `directiq_list_suppression_lists`

**List Suppression Lists** · read-only

List the account's suppression lists (addresses that must never be emailed) with ID, name, and how many addresses each has. Returns { data, has_more, next_page_token }; while has_more is true, call again with pageToken set to next_page_token.

| Argument | Type | Required | Description |
|---|---|---|---|
| `limit` | integer (min 1, max 100) | no | Results per page, 1–100 (default 25) |
| `pageToken` | string | no | next_page_token from the previous page; keep the other arguments the same |

## `directiq_create_suppression_list`

**Create Suppression List** · write

Create an empty suppression list and return it with its ID. Add addresses with directiq_add_suppressed_emails.

| Argument | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | List name, 1–50 characters |

## `directiq_list_suppressed_emails`

**List Suppressed Emails** · read-only

List the addresses on a suppression list, oldest first, with their IDs. Pass email to check whether one address is on the list and get the ID to remove it by. Returns { data, has_more, next_page_token }; while has_more is true, call again with pageToken set to next_page_token.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric suppression list ID (from directiq_list_suppression_lists) |
| `email` | string | no | Only this address, letter case aside |
| `limit` | integer (min 1, max 100) | no | Results per page, 1–100 (default 25) |
| `pageToken` | string | no | next_page_token from the previous page; keep the other arguments the same |

## `directiq_add_suppressed_emails`

**Add Suppressed Emails** · write, idempotent

Add 1 to 1,000 addresses to a suppression list so they are never emailed. Addresses already on the list are left as they are, so it is safe to retry; the whole request is rejected if any address is invalid. Returns counts (received, duplicates, added, already_on_list).

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric suppression list ID (from directiq_list_suppression_lists) |
| `emails` | array of strings (max 1000 items) | yes | 1 to 1,000 addresses |

## `directiq_remove_suppressed_email`

**Remove Suppressed Email** · **destructive**, idempotent

Remove one address from a suppression list by its address ID (find it with directiq_list_suppressed_emails and email). It stays suppressed if it is also on another suppression list.

| Argument | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Numeric suppression list ID (from directiq_list_suppression_lists) |
| `emailId` | integer | yes | Numeric suppressed address ID (from directiq_list_suppressed_emails) |

## `directiq_list_endpoints`

**List DirectIQ Endpoints** · read-only

List known DirectIQ API operations (HTTP method, API group, path, summary, and for v2 a docs link with the full request and response schema). Optionally filter by a search term or group. v2 operations (group "v2", https://api.directiq.com/v2) are listed first and are preferred; the legacy v1 groups (core, contacts, subscription) cover what v2 lacks, such as contact tags. Call GET operations with directiq_read_request and POST/PUT/PATCH/DELETE operations with directiq_write_request.

| Argument | Type | Required | Description |
|---|---|---|---|
| `search` | string | no | Optional case-insensitive filter matched against each operation path or summary, e.g. "webhook" |
| `group` | string: `v2`, `core`, `contacts`, `subscription` | no | Only operations in this API group: v2 (current API) or core, contacts, subscription (legacy v1) |

## `directiq_read_request`

**DirectIQ Read Request** · read-only

Issue an authenticated GET request to any DirectIQ endpoint and return the JSON response. Prefer a dedicated directiq_* tool when one exists; use this for read operations without one, found with directiq_list_endpoints (e.g. one suppression list, a sender, or a webhook by ID). v2 request and response schemas are documented at https://docs.directiq.com/reference/introduction (each v2 endpoint from directiq_list_endpoints links its page). v2 uses snake_case fields and pages with limit (1–100) and page_token; v1 schemas are at https://rest.directiq.com/{group}/swagger/index.html.

| Argument | Type | Required | Description |
|---|---|---|---|
| `group` | string: `v2`, `core`, `contacts`, `subscription` | yes | DirectIQ API group: "v2" for the current API at https://api.directiq.com/v2 (preferred), or a legacy v1 group: core, contacts, or subscription |
| `path` | string | yes | Endpoint path within the group as listed by directiq_list_endpoints, e.g. '/senders' or '/contacts/{id}/activity' for v2 (a leading '/v2' is optional), or '/contact/list' for v1 contacts |
| `query` | object | no | Optional query parameters |

## `directiq_write_request`

**DirectIQ Write Request** · **destructive**

Issue an authenticated POST, PUT, PATCH, or DELETE request to any DirectIQ endpoint. May create, modify, or permanently delete account data, including bulk operations. Prefer a dedicated directiq_* tool when one exists; use this only for operations without one, found with directiq_list_endpoints, and confirm destructive calls with the user first. v2 request and response schemas are documented at https://docs.directiq.com/reference/introduction (each v2 endpoint from directiq_list_endpoints links its page). v2 uses snake_case fields and pages with limit (1–100) and page_token; v1 schemas are at https://rest.directiq.com/{group}/swagger/index.html.

| Argument | Type | Required | Description |
|---|---|---|---|
| `group` | string: `v2`, `core`, `contacts`, `subscription` | yes | DirectIQ API group: "v2" for the current API at https://api.directiq.com/v2 (preferred), or a legacy v1 group: core, contacts, or subscription |
| `method` | string: `POST`, `PUT`, `PATCH`, `DELETE` | yes | HTTP method |
| `path` | string | yes | Endpoint path within the group as listed by directiq_list_endpoints, e.g. '/senders' or '/contacts/{id}/activity' for v2 (a leading '/v2' is optional), or '/contact/list' for v1 contacts |
| `query` | object | no | Optional query parameters |
| `body` | object or array of anys | no | Optional JSON request body: an object, or an array for bulk operations |
