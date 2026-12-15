# Saifuban for Claude

Saifuban makes your AI ask before it spends money. When Claude is about to buy something, pay a bill or start a subscription, it asks Saifuban first, and you approve or decline on your phone.

This is the Claude directory edition of the plugin. It contains no scripts, runs nothing on your machine, and reads no keys or files from your machine.

## What's in it

| Part | What it does |
|---|---|
| MCP server `saifuban` (`https://zrphnuvrsldcycxtdftv.supabase.co/functions/v1/saifuban-mcp`) | Tools `request_payment`, `check_payment_status`, `list_payments`, `get_budget`. Claude calls `request_payment` before spending money; you approve or decline on your phone or the dashboard. Signs in with OAuth the first time it's used. Saifuban never moves money itself. |
| `/saifuban:setup` | Explains how to get started. |
| `/saifuban:status` | Shows what's left of the budget, through the MCP server's `get_budget`. |
| `/saifuban:off` | Explains how to stop using Saifuban. |

## What the MCP server receives

Only what Claude sends with each tool call: the merchant, amount, currency and reason of a payment request, and the request ID when checking one. Sign-in uses OAuth with Saifuban's own server; no other service's credential is involved.

## Optional: a daily cap on an API bill

Saifuban also offers a hard daily cap on an agent's API bill. That part isn't in this plugin. You set it up on the website, https://ut181749ut.github.io/saifuban/ , and it works as a proxy: you give Saifuban your API key for the provider there (for example an Anthropic API key), Saifuban stores it encrypted and uses it only to forward your own calls. You can delete it on the dashboard at any time. If you use Claude Code with a Pro or Max subscription, you aren't billed per call and don't need it.

## Privacy and terms

- Privacy policy: https://ut181749ut.github.io/saifuban/privacy.html
- Terms: https://ut181749ut.github.io/saifuban/terms.html
- Support: https://github.com/ut181749ut/saifuban/issues

Saifuban is run by an independent developer, not by Anthropic.
