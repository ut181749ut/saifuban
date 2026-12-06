# Saifuban plugin for Claude Code

Saifuban puts a hard daily spending cap on Claude Code's API usage. Once today's budget is used up, the next API call is refused instead of billed. It also gives Claude a tool to ask you for approval before it spends money on anything (a purchase, a subscription, an API top-up).

It only matters if Claude Code is billed per call through an API key. If you use a Pro or Max subscription, you don't need it.

Install:

```
/plugin install saifuban --marketplace ut181749ut/saifuban
```

Then run `/saifuban:setup`.

Source code for everything here: https://github.com/ut181749ut/saifuban (MIT).

## What's in this plugin

| Part | What it does |
|---|---|
| `/saifuban:setup` | Asks you first, then sets up the cap (details below). |
| `/saifuban:status` | Shows today's spending and what's left. |
| `/saifuban:off` | Puts `~/.claude/settings.json` back so Claude Code talks to Anthropic directly again. |
| MCP server `saifuban` | `request_payment`, `check_payment_status`, `list_payments`, `get_budget`. Claude calls `request_payment` before spending money, and you approve or decline on the dashboard. It's a remote HTTP server and signs in with OAuth the first time it's used. |
| `cli/saifuban.mjs` | The Saifuban CLI (one file, Node.js built-ins only). The skills run this copy. It never downloads or runs other code, because the skills always pass `--no-update`. |

There are no hooks and nothing runs in the background.

## Exactly what setup does

`/saifuban:setup` tells you all of this and waits for your OK before it runs anything.

1. Creates a Saifuban account and an "agent" with your daily budget on the Saifuban server.
2. If your provider's API key is in the environment (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `OPENROUTER_API_KEY` or `GEMINI_API_KEY`), it **sends that key to the Saifuban server**. The key is stored encrypted and is used only to forward your own API calls to the provider. You can delete it (or the whole account) on the dashboard at any time. The plugin never asks you to paste a key into the chat.
3. For Claude Code (`anthropic`), it edits `~/.claude/settings.json`:
   - `env.ANTHROPIC_BASE_URL` → the Saifuban proxy
   - `env.ANTHROPIC_AUTH_TOKEN` → your Saifuban agent key (`sbk_…`); a real `ANTHROPIC_API_KEY` in that file is removed (the backup keeps it)
   - a `statusLine` that shows the money left today (a small script saved under `~/.saifuban/`)

   The old file is backed up as `settings.json.bak-saifuban`, and `/saifuban:off` restores it.
4. Saves the agent key and the proxy address to `~/.saifuban/config.json` (readable only by you). The account passphrase isn't saved on disk, so an agent on the same machine can't raise its own budget.
5. Opens the dashboard in your browser, already signed in.
6. Sends anonymous counters ("signup", "agent_created", "key_stored", plus source and language, and nothing about you or your key) so the developer knows setup works.

## Network hosts

- `zrphnuvrsldcycxtdftv.supabase.co`: the Saifuban server (account, agents, budgets, encrypted keys, MCP server)
- `saifuban.saifuban-app.workers.dev`: the proxy Claude Code's API calls go through after setup. It forwards them to the provider (`api.anthropic.com`, `api.openai.com`, `openrouter.ai` or `generativelanguage.googleapis.com`) and counts the cost.
- `ut181749ut.github.io`: the dashboard, opened in your browser

## Privacy and terms

- Privacy policy: https://ut181749ut.github.io/saifuban/privacy.html
- Terms: https://ut181749ut.github.io/saifuban/terms.html
- Support: https://github.com/ut181749ut/saifuban/issues

Saifuban is run by an independent developer, not by Anthropic.
