# Saifuban for Claude

Saifuban makes your AI ask before it spends money, and can put a hard daily cap on an agent's API bill. Once today's budget is used up, the next API call is refused instead of billed.

This is the Claude directory edition of the plugin. It contains no scripts and runs nothing on your machine by itself.

## What's in it

| Part | What it does |
|---|---|
| MCP server `saifuban` (`https://zrphnuvrsldcycxtdftv.supabase.co/functions/v1/saifuban-mcp`) | Tools `request_payment`, `check_payment_status`, `list_payments`, `get_budget`. Claude calls `request_payment` before spending money; you approve or decline on your phone or the dashboard. Signs in with OAuth the first time it's used. Saifuban never moves money itself. |
| `/saifuban:setup` | Explains how to set up the daily API spending cap. You run the setup command yourself in your own terminal; Claude doesn't run it. |
| `/saifuban:status` | Shows what's left of the budget (through the MCP server's `get_budget`) and where to see API spending. |
| `/saifuban:off` | Explains how to turn the cap off again. |

## What the setup command does (when you run it)

`npx saifuban@1.1.0` is the open-source Saifuban CLI from npm, pinned to that version. It runs only its own published code (it never downloads other code to run) (source: https://github.com/ut181749ut/saifuban). It:

1. creates a Saifuban account and an agent with your daily budget,
2. asks before sending your provider API key from the environment to the Saifuban server, where it's stored encrypted and used only to forward your own API calls,
3. asks before editing `~/.claude/settings.json` so Claude Code goes through the Saifuban proxy (`saifuban.saifuban-app.workers.dev`); a backup is kept and `npx saifuban@1.1.0 off` restores it,
4. opens the dashboard (`ut181749ut.github.io/saifuban/`) in your browser.

You can do the same on the website without running anything.

If you use Claude Code with a Pro or Max subscription, you aren't billed per call and don't need the cap.

## Privacy and terms

- Privacy policy: https://ut181749ut.github.io/saifuban/privacy.html
- Terms: https://ut181749ut.github.io/saifuban/terms.html
- Support: https://github.com/ut181749ut/saifuban/issues

Saifuban is run by an independent developer, not by Anthropic.
