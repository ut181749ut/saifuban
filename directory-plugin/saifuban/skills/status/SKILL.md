---
name: status
description: "Show what's left of the user's Saifuban budgets. Use when the user asks how much they spent today, how much is left, 残りいくら, or wants to change a Saifuban budget."
---

Saifuban has two separate budgets. Keep them apart, and answer in the user's language in a few short lines.

1. **Purchases Claude asks to make** (the `saifuban` MCP server): if that server is connected, call its `get_budget` tool and report what's left today (and this week and month if set), the per-payment limit and the amount Claude may spend without asking. Say clearly that this is the budget for purchases, not the API bill.

2. **The API bill** (the daily cap on Claude Code's own API usage, through the Saifuban proxy): `get_budget` doesn't cover this. The numbers are on the dashboard, https://ut181749ut.github.io/saifuban/ , or the user can run `npx saifuban@1.1.0 status` in their own terminal. If they only asked about API spending, skip step 1.

3. If they want to change either budget: it can only be changed on the dashboard, not from here. That's on purpose, so an agent can't raise its own budget.

4. If Saifuban isn't set up yet, offer `/saifuban:setup`.
