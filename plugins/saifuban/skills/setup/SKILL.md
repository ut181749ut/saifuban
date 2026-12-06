---
name: setup
description: Set up Saifuban so this machine's Claude Code (or another agent) goes through a proxy with a hard daily spending cap. Use when the user asks to cap, limit or budget their Claude Code / API spending, or runs /saifuban:setup.
argument-hint: "[daily budget, e.g. 10 or 1500yen] [anthropic|openai|openrouter|google]"
allowed-tools: Bash(node:*)
---

Set up Saifuban (an open-source proxy that stops API calls once a daily budget is used up) for the user.

1. Work out the daily budget and the provider from the arguments: $ARGUMENTS
   - A plain number is the budget in the user's currency. "yen" or "円" means JPY, "$" or "usd" means USD.
   - Provider defaults to `anthropic` (Claude Code). Use `google` if the user wants to try it for free with a Gemini key.
   - If no budget was given, use the default ($7, or ¥1,000 for Japanese) and mention it can be changed on the dashboard.

2. Before running anything, tell the user in a few short lines, in their language, exactly what setup will do, and ask for a clear yes:
   - It creates a Saifuban account and an agent on the Saifuban server (https://zrphnuvrsldcycxtdftv.supabase.co), with the daily budget.
   - If an API key for the provider is in the environment (ANTHROPIC_API_KEY, OPENAI_API_KEY, OPENROUTER_API_KEY or GEMINI_API_KEY), it sends that key to the Saifuban server, where it's stored encrypted and used only to forward their own API calls.
   - For `anthropic`, it changes `~/.claude/settings.json` so Claude Code sends API calls through the Saifuban proxy (a backup is kept, and `/saifuban:off` puts it back), and adds a status line showing the money left today.
   - It saves the agent key to `~/.saifuban/config.json` and opens the dashboard in their browser.
   If they don't say yes, stop and don't run the command. Never ask the user to paste an API key into this chat; if no key is in the environment, they can add it on the dashboard later.

3. Once they've agreed, run this one command. It uses the copy of the Saifuban CLI that ships inside this plugin (nothing is downloaded):

   ```
   node "${CLAUDE_PLUGIN_ROOT}/cli/saifuban.mjs" --no-update --yes --open --budget <BUDGET> --provider <PROVIDER> --currency <CURRENCY>
   ```

   `<CURRENCY>` is `JPY` if the user said yen/円 or is writing in Japanese, otherwise `USD`. `--yes` is there only because this command can't ask questions itself; the user already agreed in step 2.

4. Report back in two or three short lines, in the user's language:
   - the daily budget and when it resets,
   - whether the key check passed (the output says "✓ Checked" or "✗ Check failed"),
   - for `anthropic`: that the cap applies from the next Claude Code session, so they should restart Claude Code; after that, the bottom of the screen shows the money left today (if the output says the status line was set up).
   Don't repeat the agent key (sbk_…), the dashboard link or the passphrase in chat; they're secrets and are already saved on this machine and opened in the browser.
   If the output says no Anthropic API key was stored, explain that Saifuban caps API-key usage, so Claude Code's settings were left alone. If they use Claude Code with a Pro/Max subscription, they aren't billed per call and don't need this; if they do use an API key, they can add it on the dashboard and run `/saifuban:setup` again.
   Also mention, in one line: the plugin also lets Claude ask Saifuban before buying anything; the first time that's used, Claude Code asks them to sign in to the `saifuban` server (run `/mcp`, pick saifuban, then Allow).

5. If the command fails, show the error line and suggest the manual route: https://github.com/ut181749ut/saifuban#readme
