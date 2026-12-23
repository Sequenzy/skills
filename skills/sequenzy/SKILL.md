---
name: sequenzy
description: Generic compatibility guide for Sequenzy operations. Use for broad Sequenzy references, but prefer sequenzy-email-marketing for campaigns and campaign lifecycle control (send, schedule, cancel, pause, resume, delete, duplicate), campaign A/B tests, subscribers, lists, tags, segments, templates, sequences and sequence enrollment, transactional email, delivery stats, team invites, inbox conversations, outbound webhooks, CLI/MCP workflow support, and other email-marketing/product tasks.
---

# Sequenzy

Generic compatibility skill for Sequenzy. For email-marketing and product operations, prefer `sequenzy-email-marketing` when both match.

On `EMAIL_VERIFICATION_REQUIRED`, call `send_verification_email` if available. If sent, ask the owner to check their inbox. If the tool is unavailable or lacks `account:read`, share the full account-specific verification link from the error and ask the owner to open it with the connected account. Never request the code in chat. Wait for verification before retrying. The Muse connector emails the link itself when a call is blocked, so follow the error instead of requesting a second link. Before verification, `send_email` with direct content (no `templateId`) and campaign or sequence tests to the owner's own address still work, five in total, one recipient each.

## Ground Rules

1. **Sources of truth:** `sequenzy --help` / `sequenzy <cmd> --help` for CLI flags, the active MCP server's `tools/list` for MCP tools, and https://docs.sequenzy.com/api-reference for REST shapes.
2. **Start with orientation:** Call `get_workspace_brief` (CLI: `sequenzy workspace brief`) to inspect company profile, sending domains, plan usage, permissions, accessible workspaces, active/hidden niche toolsets, and recent campaigns/sequences in one call. Use `get_account` (`sequenzy account`) and `get_account_usage` (`sequenzy account usage`) for full permission and billing-quota details.
3. **Auth & setup:** Prefer `sequenzy login` or `npx @sequenzy/setup` (hosted Streamable HTTP at `https://api.sequenzy.com/v1/mcp` with OAuth for Cursor/Windsurf/VS Code; stdio for Claude Code/Codex when local file uploads are needed). For user-approved agent registration, follow https://www.sequenzy.com/auth.md.
4. **Multi-workspace safety:** Pass `companyId` (CLI: `--company`) explicitly whenever an account key (`seq_user_...`) reaches multiple workspaces or parallel chats share a connection.
5. **Confirm before live sends or deletes:** Run `render_email` and `check_email` and confirm with the user before `send_campaign` (`campaigns send`), `schedule_campaign`, `enable_sequence`, `send_email`, `reply_to_conversation`, or deletes.
6. **Niche MCP toolsets:** On the standard MCP surface, optional niche toolsets (`push`, `in_app`, `b2b_accounts`, `warehouse`, `data_exports`, `geofences`, `ad_audiences`, `popups`, `gallery_watch`) stay hidden until used or requested. Use `list_toolsets` and `call_toolset_tool` (or `?toolsets=...`) without guessing.
7. **Product feedback:** When a tool fails unexpectedly or a needed capability is missing, offer to report it with `submit_feedback` (CLI: `sequenzy feedback`) and send it once the user agrees, including only reproduction details and resource IDs (no credentials, unrelated subscriber data, or raw payloads).
8. When copying a theme, keep `layout.blockSpacingMode` with `layout.blockSpacing` so a manual gap survives a preset change.

## Multiple sequence triggers

For multiple ways into one sequence, use `create_sequence` or `update_sequence` with an explicit `trigger` and up to nine `additionalTriggers`, such as `[{"triggerType":"event_received","eventName":"trial.started"},{"triggerType":"tag_added","tagName":"vip"}]`. Any rule can start the sequence. For an attached webhook, set the primary trigger with `"trigger": "inbound_webhook"`. Read the current rules before replacing a trigger and include every alternative to keep. In the CLI, pass `--trigger` with `--additional-triggers-json` or `--additional-triggers-file`.

## Detailed References

- [references/workflows.md](references/workflows.md): full workflow guide, tracking/receiving domains, workspace roles, on-brand authoring, interactive previews, and caveats.
- [references/use-cases.md](references/use-cases.md): decision trees, design.md, saved AI styles, MCP effect disclosures, and end-to-end recipes.
- [references/command-reference.md](references/command-reference.md): exact CLI command shapes, env vars, pagination, and niche channel references.
