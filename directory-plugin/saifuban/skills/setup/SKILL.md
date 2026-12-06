---
name: setup
description: "Explain how to set up Saifuban, a hard daily spending cap on Claude Code (or another agent's) API usage. Use when the user asks to cap, limit or budget their API spending, or runs /saifuban:setup."
---

Help the user set up Saifuban's daily spending cap. Answer in the user's language and keep it short.

1. First check it applies: Saifuban caps API-key billing. If they use Claude Code with a Pro or Max subscription, they aren't billed per call and don't need the cap. Say so in one line and stop if that's their case.

2. Tell them the cap is set up by one command that they run themselves in their own terminal (not through you):

   ```
   npx saifuban@1.1.0 --budget 7 --currency USD
   ```

   For yen, use `--budget 1000 --currency JPY`. Mention what it does before they run it:
   - creates a Saifuban account and an agent with that daily budget,
   - asks before storing their API key (encrypted) on the Saifuban server, which uses it only to forward their own calls,
   - asks before pointing Claude Code at the Saifuban proxy in `~/.claude/settings.json` (a backup is kept; `npx saifuban@1.1.0 off` puts it back),
   - opens the dashboard in their browser.

   The source is at https://github.com/ut181749ut/saifuban if they want to read it first. If they'd rather not run a command, they can do everything on the website instead: https://ut181749ut.github.io/saifuban/

3. Never ask the user to paste an API key, an agent key (sbk_…) or a passphrase into this chat, and don't run the command for them.

4. After they've run it, remind them to restart Claude Code so the cap applies, and that the budget can be changed only on the dashboard (on purpose, so an agent can't raise its own cap).

5. Also mention in one line: this plugin connects the `saifuban` MCP server, so Claude can ask for approval before buying anything. The first time it's used, Claude Code asks them to sign in (run `/mcp`, pick saifuban, then Allow).
