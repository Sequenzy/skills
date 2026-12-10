# Sequenzy for Claude

[Sequenzy](https://sequenzy.com) is an email marketing platform for SaaS and ecommerce teams. This plugin lets Claude work in your Sequenzy account: look up and update subscribers, build segments, draft and schedule campaigns, edit automated sequences and templates, send transactional email, and read delivery and engagement stats.

## What is included

- **Sequenzy MCP connector**: connects to the hosted Sequenzy server. You sign in with your Sequenzy account through OAuth the first time Claude uses it, and choose the permission level it gets. Every tool is annotated as read-only or as changing data so Claude can ask for your approval before anything that writes, sends or deletes.
- **Email marketing skill**: instructions that guide Claude through Sequenzy workflows, which connector tool to use for each task, and the checks to run before sending or deleting anything.

## Example requests

- "Show me last week's campaigns and which one had the best click rate."
- "Create a segment of subscribers who opened an email in the last 30 days but never purchased."
- "Draft a three-email welcome sequence for new trial users and leave it inactive for me to review."
- "Why did this subscriber stop receiving emails?"

## Data handling

The plugin sends requests only to the hosted Sequenzy server using the account you signed in with through OAuth. What Claude reads or changes is limited to the account and permission level you granted during sign-in. Sequenzy stores and processes that data under its [privacy policy](https://sequenzy.com/privacy) and [terms of service](https://sequenzy.com/terms). The skill itself stores nothing.

## Requirements

A Sequenzy account. You can create one for free at [Sequenzy](https://sequenzy.com).

## Documentation and support

- [MCP documentation](https://docs.sequenzy.com/concepts/mcp)
- [API reference](https://docs.sequenzy.com/api-reference)
- [Contact support](https://sequenzy.com/contact)

## Privacy policy and terms

- [Privacy policy](https://sequenzy.com/privacy)
- [Terms of service](https://sequenzy.com/terms)

## License

MIT. See [LICENSE](LICENSE).
