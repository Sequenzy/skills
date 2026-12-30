---
name: design-email
description: Render or revise an HTML marketing email from a brief, compare inbox previews, or audit a newsletter before export. Use for public drafts without sending or account access.
---

# Design an email

Write requested copy in chat. For a rendered preview, use only public marketing content and facts supplied for the draft. Leave out private data, recipient information and unknown offers.

- Use `design_email` with brand, subject, preview, headline, layout and one to four plain-text sections. Each section has a body of up to 500 characters and an optional heading. Use a letter for personal notes, a launch for a single announcement or a newsletter for several items. Only add a button for a public HTTPS destination the user provided.
- Before an edit, match the brand, subject and version to the requested draft. A recent widget update can refer to a different email. If the target is ambiguous, ask which version to revise. Pass the matching draft and only the changed fields to `edit_email_design`. Preserve unchanged sections when replacing the list. Use null to remove a button, photo or color. Check the result against the requested change.
- For subject line comparisons, call `preview_inbox` with a brand and one to three subject and preview pairs. Explain any clipping or repetition without predicting open rates.
- For an audit, call `check_email_design` on the complete draft. Report concrete fixes in order of importance. This is an offline check, so it cannot confirm delivery or verify destinations.

Users can continue revising in chat. If they want a visual editor or HTML download, offer the returned Sequenzy editor link unchanged and explain that anyone with it can read the draft. For exports to a different provider, flag the unsubscribe tag for replacement. The tools cannot save, schedule or send campaigns.
