---
name: sequenzy-email-marketing
description: Operate Sequenzy email marketing through the Sequenzy connector. Use when the user wants to inspect or change subscribers, lists, tags or segments, draft, review, schedule or analyze campaigns, build or edit automated sequences, edit templates, send transactional email, check sending domains and deliverability health, triage inbox conversations, or read delivery and engagement stats in their Sequenzy account.
---

# Sequenzy email marketing

Sequenzy is an AI-native email marketing tool for SaaS. This skill works through the Sequenzy connector, which the user signs in to with their Sequenzy account. Every action runs as that user, limited to the companies and permission level they approved at sign-in.

## Ground rules

1. The connector's tool list (names, descriptions and input schemas) is the source of truth for what you can do. Do not promise a workflow that has no tool; say so and point the user to the Sequenzy dashboard instead.
2. If a tool reports that sign-in is required, ask the user to reconnect Sequenzy from their connector settings. Never ask the user to paste sign-in details into the chat.
3. Inspect before you change anything. Read the current object, show the user what will change, then write.
4. Anything that sends email, enrolls contacts, activates an automation or deletes data needs the user's explicit go-ahead in this conversation, with the recipients or scope spelled out. Every write tool is marked destructive; treat destructive and open-world tools as needing that approval.
5. Never invent IDs, email addresses, metrics or customer quotes. Look them up.
6. When copying a theme, keep both `blockSpacingMode` and `blockSpacing` in the layout so a manual gap survives a preset change.

## Choosing the company and orientation

Start with `get_account`. It lists the companies the user can reach, their role, which scopes their role blocks (`roleRestrictedScopes`) and whether any delivery workflow is available (`canSendLive`). If the account has no companies yet, call `create_company` to create one first. When there is more than one company, confirm which one the user means, then call `select_company` or pass `companyId` on each call. For a quick single-call snapshot of the selected workspace (company profile, sending readiness, counts, recent campaigns and sequences), call `get_workspace_brief`.

Marketers can manage marketing content, subscribers, campaigns and sequences, including test sends. They cannot send transactional email or manage team, billing, integrations, sending identities or workspace settings. When a tool refuses for a role reason, explain that rather than looking for a workaround.

## Common workflows

### Subscribers, lists, tags and segments

- Find people with `search_subscribers` and `get_subscriber`; `get_subscriber_activity` shows what they received and did (`analyticsUnavailable: true` means unknown, not no activity), and `list_subscriber_attributes` lists custom attribute names in use.
- Add or update one contact with `add_subscriber` / `update_subscriber`, or unsubscribe/delete with `remove_subscriber` (`hardDelete: true` permanently erases the contact and history). Adding or updating contacts can fire active automations (welcome sequences, tag triggers), so mention that before adding real contacts; call `preview_subscriber_sequences` to inspect matching sequences and pass `enrollSequenceIds` on `add_subscriber` or `create_subscriber_import` when enrolling only specific sequences. If the result has `sequenceTriggersRan: false` with `sequenceTriggersSkippedReason: "missing_scope"`, the connection lacks `automations:trigger`: the contact was saved but no sequence started, so tell the user. The same fields appear on `trigger_subscriber_event` and `trigger_subscriber_events`.
- A contact's status is active, not_subscribed, unsubscribed or bounced. A not_subscribed contact never opted in to marketing email and never unsubscribed (for example a shopper who started a checkout): campaigns skip them, and a sequence emails them only when its `sendToNotSubscribed` setting is on (`get_sequence` shows it) and never when the sequence only enrolls active subscribers. `update_subscriber` refuses `"not_subscribed"` for a contact who is unsubscribed or bounced.
- For bulk work, use `create_subscriber_import`, `add_subscribers_to_list`, `remove_subscribers_from_list`, `bulk_add_subscriber_tags` or `bulk_remove_subscriber_tags`, and report counts and failures from `get_subscriber_import` or the bulk result.
- If `get_subscriber_import` returns `listQuality` with status `"needs_cleaning"`, the list has too many addresses that don't exist or look risky and nothing was imported: relay its message and share the `cleaningUrl` field from `listQuality` so the user can clean the list and import it again.
- If the `importReview` counts from `get_sequence` show `inReview` above 0, that many contacts wait for a short Sequenzy review before a sequence email. They continue automatically once it is approved: tell the user, and do not import or enroll them again. Contacts counted as `declined` do not get the email unless it is changed.
- Manage lists and tags with `list_lists`, `create_list`, `list_tags` and `create_tag`. Inspect or create dynamic segments with `list_segments` and `create_segment` (event filters also accept optional `propertyFilters` to match properties inside the event payload); check the size with `get_segment_count` before using a segment as an audience.
- "Why did this person stop getting email?": check `get_subscriber` (status, unsubscribes), `list_recipient_suppressions` (bounces and complaints) and `get_subscriber_activity`. Suppression removal happens in the dashboard after the user confirms the address is valid again.

### Campaigns

1. Inspect existing campaigns with `list_campaigns` and `get_campaign`. Draft with `create_campaign` (or clone one with `duplicate_campaign`). `generate_email` and `generate_subject_lines` write copy in the company's brand style. Read `get_design_md` before writing blocks yourself: blocks start on the saved AI style's theme and font with the logo and footer added, so leave those out and do not pass `emailPreset` unless asked. To match a past email exactly, pass its `emailId` as `templateId`. Write lists as a `list` block, never `<ul>`/`<ol>` in a text block. Use `upload_image_asset` and `crop_image_asset` for hosted images.
2. Review with `render_email` and run `check_email`. Fix every `error` issue, especially broken-link errors; `restricted` links only refused an automated check and need a manual look.
3. Where available, check `get_workspace_brief` for sender readiness and test permissions. Confirm the audience with `get_campaign_audience`. After approval, send one test to the confirmed address with `send_test_email`. Check the returned `emailSendId` with `get_email_send` before any retry.
4. Schedule with `schedule_campaign` only after the user approves the content, audience and time. There is no "send now": schedule a time a few minutes ahead. `unschedule_campaign`, `pause_campaign` and `cancel_campaign` stop it. To fix a mistake in a campaign that is already sending, call `pause_campaign`, then `update_campaign` with only content fields (`subject`, `previewText`, `html`, `blocks`, `emailPreset`), then `resume_campaign`: recipients not yet sent it get the fix, and emails already sent do not change. Translations are sent as saved, so update them too when the response warns about them.
5. Report results with `get_campaign_stats`. Campaign A/B test configuration and winner selection are handled in the dashboard.

If a campaign is rejected, check `rejectionComment`, `rejectionCategory` and `rejectedAt` with `get_campaign`. Only suggest a revised draft for fixable content, or when we got no reply, once the user answered our question in the dashboard chat. For questions about consent, ask where the contacts came from and how they opted in. Never retry a rejection automatically.

### Sequences (automations)

- In **Sequence settings → Advanced**, enable the sequence unsubscribe link and set an optional HTTPS thank-you page. In the email footer choose **Position → Above links** for its own line. Keep the regular unsubscribe link.

- To add another way to enter a sequence, review the existing triggers with `get_sequence`, then open the sequence builder in the dashboard. Keep the primary trigger and any alternatives you still need. You can have up to ten triggers in total. Any one can start the sequence.
- In the dashboard, choose **Sequence settings → Stop when → Goal met** to stop before the next step when an email in this enrollment earns credit for a conversion. Choose **Any goal**, **Revenue**, or one active goal on this sequence. Choose an event stop if the event alone should end the sequence.
- In the dashboard sequence builder, choose **Branch** and **Trigger data**. Use `subscription[0].event` for the first subscription or `subscription[].event` for any subscription. Check the first matching path in **Webhook sample**. Give each recognized value its own tag actions and leave unknown values on Else.
- Inspect existing sequences with `list_sequences` and `get_sequence`. Build a new inactive draft by describing the goal to `generate_sequence` (up to 10 emails) or cloning a gallery sequence with `create_sequence_from_example` (up to 12 emails).
- Revise step copy and layout with `edit_sequence_emails`. Show the interactive flow diagram with `preview_sequence`; while a preview is open, call `get_view_state` to see what the user is looking at and `reload_view` after you edit it. Structural graph edits, trigger changes and sequence draft/version approvals are best done in the dashboard.
- Before activating, run `simulate_sequence` and read its `warnings`, and run `check_email` on each email. Use the same sample contact across steps when you render or test.
- Activate with `enable_sequence` or pause with `disable_sequence` only when the user asks. Leave new sequences inactive for review by default. Enrolling existing contacts (`enroll_subscribers_in_sequence`) is a separate decision that sends real email; past events are never replayed.

### Templates and transactional email

- Templates: `list_templates`, `get_template`, `create_template`, `create_template_from_example` and `update_template`. Conditional content needs block JSON (`get_email_block_schema`), not raw HTML. Preview unsaved block JSON or HTML without creating or updating a template by passing `blocks` or `html` to `render_email`.
- Product grids: a repeat block's children are one product's layout. Choose which products show with its `productSource` (`excludePurchased: true` hides what the recipient bought, hand-picked lists included), never with one conditional copy of the card per product inside the children.
- Transactional email: `list_transactional_emails`, `get_transactional_email` and `send_email`. Pass one stable idempotency key per logical email and keep the returned `emailSendId`. Queued does not mean delivered; check with `get_email_send`. For non-delivered test runs, pass `deliver: false` to `send_email`, then inspect rendered `emailBody` and `emailText` with `get_email_send` or filter with `list_email_sends` (`captured: true`).

### Sending setup and deliverability

- `list_websites` and `check_website` show sending-domain status; `verify_sending_domain` runs a fresh DNS check. DNS verification and readiness to send are separate outcomes.
- Relay DNS records exactly as returned. Do not suggest removing records unless the tool result says they are no longer needed.
- `get_account_health` reviews deliverability health (DNS, DMARC, bounce/complaint rates, sunsetting and frequency cap); `get_sending_status` explains a paused or suspended account; `list_sender_profiles` and `update_sender_profile` inspect or rename sender and reply-to profiles.

### Stats

`get_stats` gives an overview; `get_stats_breakdown`, `get_campaign_stats`, `get_sequence_stats`, `get_sequence_path_stats` and `get_conditional_block_stats` go deeper. Say which date range you used. Opens and clicks are unique per email send, and rates divide by delivered email. For sequence branch splits, rule-based if/else paths are observational (`causal: false`); compare mature cohorts (`matureConverted / matureEntrants`) so recent enrollments still inside the window do not skew rates.

### Inbox

Check the company's inbound address with `get_inbox_address`. When the user wants an address that receives email, check `list_inboxes`, then call `create_inbox` and give them the returned address. To delete one, point them to the Inbox page. Read threads with `list_conversations` and `get_conversation`. Draft outbound replies for the user to approve before calling `reply_to_conversation`, since the reply goes to a real person.

## Signup blocklist

For one-click confirmation, direct the user to Settings → Tracking → Double opt-in. The default second click helps prevent scanner confirmations. Changing this option affects existing valid links too.

For workspace-wide restrictions, direct the user to Settings → Tracking → Signup blocklist. The dashboard can block public signups and skip marketing emails by domain (including subdomains) or known country. These settings are unavailable through this connector.

## Adobe Marketo Engage migration

Direct the owner to Home → Start migration → Adobe Marketo Engage in Sequenzy. Never request credentials in chat. Ask them to include an all-people static list with opt-outs, review supported groups and skipped items, and explicitly approve the import. Keep campaigns and sequences in drafts. Review unmapped logic against an expanded Engagement Map before cutover.

## Errors and retries

On `EMAIL_VERIFICATION_REQUIRED`, call `send_verification_email` if available. If sent, ask the owner to check their inbox. If the tool is unavailable or lacks `account:read`, share the verification link from the error and ask the owner to open it with the connected account. Never request the code in chat. Wait for verification before retrying.

Failed tools return an error envelope with a reason and often a fix. Read it before retrying. Reads are safe to retry. Writes are never retried automatically: check whether the first attempt took effect, then repeat with the same input and idempotency key. Honor `retryAfterSeconds` when present.

## Dashboard links

When you create, change or schedule something the user may want to review, share the dashboard link returned by the tool (`previewUrl` or `appUrls`), or call `get_app_urls` to build links to the campaign editor, review page, sequence editor, email editor or settings tabs (`domain`, `tracking`, `integrations`, `goals` and `team`).

Campaign A/B tests, sequence graph edits, integrations, team invitations, billing and other account administration are best done in the dashboard; point the user there.

## Workspace single sign-on

Use `get_app_urls` for the workspace's Team settings. Have the administrator enter provider credentials and test sign-in there. Keep secrets and assertions out of chat. Have the owner stage and test a replacement credential before switching. Only the owner can rotate credentials, require SSO, make it optional or remove a provider. Requiring SSO blocks member personal keys for that workspace.

## Waffo Pancake

Have an owner or admin connect the store ID under Settings → Integrations. Add the endpoint in Waffo Settings → Webhooks. Test events appear in Activity. Live events can start payment, renewal and refund sequences. After disconnecting, remove the webhook in Waffo.

## Salesforce CRM

Direct an owner or admin to Settings → Integrations → Salesforce to authorize the connection and configure sync. Confirm the Campaign scope, mappings, automations and sales tasks before they enable sync. The first import applies opt-outs and mapped field writes. Only select an opt-in checkbox if the user confirms it records marketing permission for new contacts. Opt-outs win.

## Lead scoring

Use `create_segment` with a `leadScore` filter, for example `gte` with `"40"`, to group contacts by score. Check the matching contacts before using the segment in a sequence. For scoring rules and qualification actions, direct an owner or admin to Settings → Lead scoring to review the suggested preset. Confirm each destination before enabling messages.
