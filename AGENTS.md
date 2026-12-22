# Skills KROB para o Claude Code

This repository is a set of skills, not an app. Nothing to build or run.

## When the user asks to install them
1. Copy each folder inside `skills/` to the user's personal skills folder, so they work in every project:
   - Mac / Linux: `~/.claude/skills/<nome>/`
   - Windows: `%USERPROFILE%\.claude\skills\<nome>\`
   Create the folder if it doesn't exist. If a skill with the same name is already there, ask before replacing it.
2. Tell the user, in one line each, what they got (the table in README.md) and how to call them.
3. Skills load when a new conversation starts: ask them to open a new session (or restart the app) to use them.

## The class material (`aula/`)
`aula/PEDIDOS.md` has every prompt of the class, in order. `aula/clinica/` holds the agent `bia` and the skill `responder-cliente`,
built for an invented dental clinic. They belong to a project, not to the personal skills folder: when the user asks for Bia, copy
`aula/clinica/.claude/` into the folder of their business, then interview them (one question at a time) to write its `CLAUDE.md`
and replace everything that is about the clinic. Bia never sends anything.

## Rules
- Install in the personal skills folder only what is in `skills/`. Don't change the skills while installing.
- Cloudflare's security-audit skill is not copied here: `skills/seguranca/` links to it
  (https://github.com/cloudflare/security-audit-skill) and installs it only if the user asks.
