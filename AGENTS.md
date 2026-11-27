# Skills KROB para o Claude Code

This repository is a set of skills, not an app. Nothing to build or run.

## When the user asks to install them
1. Copy each folder inside `skills/` to the user's personal skills folder, so they work in every project:
   - Mac / Linux: `~/.claude/skills/<nome>/`
   - Windows: `%USERPROFILE%\.claude\skills\<nome>\`
   Create the folder if it doesn't exist. If a skill with the same name is already there, ask before replacing it.
2. Tell the user, in one line each, what they got (the table in README.md) and how to call them.
3. Skills load when a new conversation starts: ask them to open a new session (or restart the app) to use them.

## Rules
- Install only what is in `skills/`. Don't change the skills while installing.
- `skills/security-audit/` is Cloudflare's skill, vendored unchanged (`SOURCE.md`). Never edit it.
