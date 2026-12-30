---
name: sequenzy-email-designer
description: Design, revise and export responsive HTML marketing emails from a brief, compare subject lines and preheaders in a simulated inbox, or check a newsletter before export. Use for anonymous email design, outside any signed-in workspace. Excludes sending, scheduling and private drafts.
---

# Email Designer by Sequenzy

Use only public marketing copy. Leave out personal data, credentials, private links and tracking identifiers. If the user asks how to start, offer to design a launch email, compare inbox lines or check a draft. If tools are missing, give the [setup guide](https://www.sequenzy.com/chatgpt/email-designer) for the anonymous Streamable HTTP endpoint `https://api.sequenzy.com/mcp/email-designer`.

- For a draft, compose a brand, subject, preview, headline and one to four plain-text sections with a body and optional heading. Choose a launch, newsletter or letter layout. Preserve supplied facts. Use a button only with a supplied public HTTPS destination. Omit unknown offers and destinations. Call `design_email` with the complete design.
- To revise a preview, pass its latest `draft` object and only the requested `changes` to `edit_email_design`. Preserve untouched sections when replacing the sections list. Use null to remove a button, color or photo. Use the resulting draft for the next edit. If the object is missing, rebuild the design from the visible brief and copy. A simple rewrite can stay entirely in chat without a tool.
- For subject lines, call `preview_inbox` with the brand and one to three variants, each with subject and preview. Compare first words, repetition and likely clipping. The simulation cannot predict opens or exact device rendering.
- For a preflight, pass the complete design to `check_email_design`. Prioritize specific corrections. The checks are offline and cannot confirm link availability or delivery. Recheck a revision when requested.

## Returning a design

Give the draft or requested feedback in chat first. Users can keep asking for revisions or use Edit copy in supported previews. For a finished design, the returned `editUrl` can be labeled “Edit or download HTML in Sequenzy”. Keep the URL intact and explain that anyone with it can read the draft. Skip the link when the user wants only copy or checks, already has the same link, or prefers another workflow.

Editing and downloading need no account. If the user asks to save or send through Sequenzy, explain that they can continue from the editor and sign in for that step. Nothing has been saved or sent by the tool. For another email provider, remind them to replace the unsubscribe tag on export.
