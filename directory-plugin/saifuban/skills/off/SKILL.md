---
name: off
description: "Explain how to stop routing Claude Code through Saifuban. Use when the user says things like turn off Saifuban, uninstall saifuban, 財布番やめたい, 元に戻して."
---

Answer in the user's language, in a few short lines.

1. Tell them to run this in their own terminal:

   ```
   npx saifuban@1.1.0 off
   ```

   It removes the Saifuban proxy settings from `~/.claude/settings.json` (restoring the backup made at setup). A new Claude Code session then talks to Anthropic directly.

2. Their agent and budget are kept on the dashboard (https://ut181749ut.github.io/saifuban/), where they can also delete the stored API key or the whole account.

3. If they also want the plugin itself gone: `/plugin uninstall saifuban`.
