---
name: setup
description: "Explain how to set up Saifuban: Claude asks before buying anything, and an optional daily cap on an API bill. Use when the user asks to cap or budget AI spending, or runs /saifuban:setup."
---

Help the user get started with Saifuban. Answer in the user's language and keep it short. Don't run any commands for this.

1. **Approval before purchases** (what this plugin adds): the `saifuban` MCP server is already part of the plugin. The first time Claude uses it, Claude Code asks the user to sign in (run `/mcp`, pick saifuban, then Allow). After that, Claude calls `request_payment` before spending money, and the user approves or declines on their phone. Budgets and limits are set on the dashboard: https://ut181749ut.github.io/saifuban/

2. **A daily cap on an API bill** (optional, set up on the website, not through this plugin): point the user to https://ut181749ut.github.io/saifuban/ and its setup guide. Say plainly that this part works as a proxy: on the website they give Saifuban their API key for the provider, and Saifuban stores it encrypted and uses it only to forward their own calls. If they use Claude Code with a Pro or Max subscription, they aren't billed per call and don't need this part.

3. Never ask the user to paste an API key, an agent key (sbk_…) or a passphrase into this chat.

4. Budgets can be changed only on the dashboard, on purpose, so an agent can't raise its own budget.
