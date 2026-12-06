---
name: status
description: "Show how much budget is left in Saifuban. Use when the user asks things like how much they spent today, how much is left, 残りいくら, or wants to change the Saifuban budget."
---

Answer in the user's language, in one or two short lines.

1. If the `saifuban` MCP server is connected, call its `get_budget` tool and report what's left today (and this week and month if set), the per-payment limit and the auto-approve amount.

2. For API spending through the Saifuban proxy (the daily cap on Claude Code's API bill), the numbers are on the dashboard: https://ut181749ut.github.io/saifuban/ . They can also run `npx saifuban status` in their own terminal.

3. If they want a different budget: it can only be changed on the dashboard, not from here. That's on purpose, so an agent can't raise its own cap.

4. If Saifuban isn't set up yet, offer `/saifuban:setup`.
