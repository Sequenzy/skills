# Email Marketing Toolkit by Sequenzy

Research a welcome email, write an original draft and see how it looks on a phone. This plugin brings two read-only connectors and three skills into Claude. It works without a Sequenzy account. It cannot access a private mailbox or workspace, save a campaign, schedule messages or send email.

## Get started

Install the plugin in Claude and enable Email Designer and Email Examples when prompted. Both connectors use a fixed HTTPS address and require no sign-in. Use public marketing copy and public search terms only.

| Skill | What to try |
| --- | --- |
| Design email | “Draft a two-section newsletter for Pine Press. Show me two subject lines in a narrow inbox, then check the HTML draft.” |
| Explore emails | “Find three public welcome emails from software companies. Compare the first action each brand asks for and cite the originals.” |
| Plan onboarding | “Compare two public onboarding timelines, then outline three welcome emails for a reading club. Render the first one.” |

Ask Claude to change one detail by naming the draft and the field, for example “In the Pine Press newsletter, change only the headline to Read more.” When an interactive preview is available, use Edit copy or Copy HTML. You can also continue in chat. An optional Sequenzy editor link carries the draft. Anyone with the link can read it.

## Connectors

- **Email Designer** renders and revises HTML emails, simulates inbox previews and checks copy, accessibility and size. Checks cannot predict delivery or confirm that a link works.
- **Email Examples** searches a public collection, browses a brand by domain, inspects an email or sequence and renders original copy inspired by one message. A missing result says nothing about what a brand sends outside the collection.

## Privacy and data handling

The plugin has no local store. Claude sends tool inputs to Sequenzy, including public search terms, gallery references or draft content needed for the requested action. The tools do not create saved drafts. Sequenzy rate limits requests by IP address. Public email search terms may be processed by Google’s embedding model through OpenRouter. Previews can load Sequenzy gallery thumbnails and optional stock images from Unsplash. Keep customer data, confidential copy, private links and credentials out of requests.

## Troubleshooting

If tools are missing, check that the corresponding connector is enabled in Claude. If no public examples match, broaden the topic or check the brand domain. If a rendered draft fails, remove markup and placeholders and use up to four short sections. If a preview cannot be displayed, ask for the copy in chat. Before exporting for another provider, replace the unsubscribe tag with the one that provider supports.

[Setup and usage](https://docs.sequenzy.com/concepts/mcp) · [Support](https://www.sequenzy.com/contact) · [Privacy policy](https://www.sequenzy.com/privacy) · [Terms](https://www.sequenzy.com/terms) · [MIT license](LICENSE)
