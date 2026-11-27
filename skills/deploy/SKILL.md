---
name: deploy
description: Puts any project from the user's folder on the internet, in their own free Cloudflare account, with the code saved in a private repository on their own GitHub, after offering a security review with Cloudflare's security-audit skill. Works for a plain HTML site, a built site (Vite, Astro, React, Next static export) and a Cloudflare Worker, with or without a D1 database. Covers GitHub, Cloudflare login, secrets, deploy, checking it live, updates and a custom domain. Use when the user asks to publish, deploy, "colocar no ar", "subir", "publicar", put a page or system online, save the code on GitHub, or check security before publishing.
---

# Deploy

One step at a time, in plain Portuguese. Before each step, one sentence on what it is and why; after it, a one-line
summary. Tell them at the start: GitHub and Cloudflare are free for this; the first time takes about 15 minutes; the
next updates take one sentence ("publique de novo").

## 0. What is this project

Look before asking. Read the folder and decide which case it is; tell the user in one line.

| You find | Case | What gets published |
|---|---|---|
| `wrangler.jsonc` / `wrangler.toml` / `wrangler.json` | **Worker** | the project as it is: its own `deploy` script if `package.json` has one, else `npx wrangler deploy` |
| `package.json` with a `build` script (Vite, Astro, React, Next with `output: "export"`…) | **Site com build** | the build output (`dist/`, `build/`, `out/`), as static assets of a Worker |
| only `.html`, `.css`, `.js`, images | **Site estático** | the folder (or its `public/`), as static assets of a Worker |
| a server that needs Node at runtime (Express, Next with a server, Python, PHP) | **Not this skill** | say so plainly: it doesn't run on Cloudflare as it is; offer to adapt it to a Worker, or to export it as static if it can be |

If the project has a `README` or `CLAUDE.md` with its own publishing steps, or its own `publicar`/`deploy` skill,
follow those instead of this one.

## 1. Security check (offer it, first deploy)

Offer, in one sentence: "Antes de publicar, quer que eu revise a segurança com a skill da Cloudflare? Leva alguns
minutos e nada sai do seu computador."
- If yes: use the `security-audit` skill in its **guidance mode** (a focused review, no report files). Look at what can
  hurt once it's public: secrets in the code or in files that would be published, forms and anything that writes data,
  logins and sessions, what an API lets through, security headers. Read-only.
- Explain the result in plain words: what is **confirmed**, how serious, the smallest fix. Fix only confirmed findings,
  one at a time, each with the user's OK. Never send findings anywhere (no issue, no post, no upload).
- If the `security-audit` skill isn't installed, do the same focused review yourself and say it wasn't the Cloudflare
  skill.
- If no: go on. Don't insist.

**Always, even if they skip it:** nothing secret gets published. Check that `.env`, `.dev.vars`, keys, `*.pem` and
`node_modules/` are in `.gitignore` (create it if missing), and that the folder being published as static assets has no
secret file in it.

## 2. GitHub: the private copy

Why, in one line: their code lives in a private repository of their own, as a backup and a history of every change.
1. Tools: `git --version`, `gh --version`. Missing: Mac `brew install git gh`; Windows
   `winget install Git.Git GitHub.cli`. Ask before installing.
2. `gh auth status`. Not logged in: it's interactive, so they type `! gh auth login` in the prompt (GitHub.com → HTTPS →
   Login with a web browser). No account yet: github.com → Sign up (free).
3. No `.git`: `git init -b main`, then `git add -A && git commit -m "Primeira versão"`. Before committing, show
   `git status` and confirm no secret file is in it.
4. If the folder came from someone else's repository (`git remote -v` shows an `origin` that isn't theirs): rename it,
   `git remote rename origin upstream`.
5. Create theirs, **private**, with their OK: `gh repo create <nome> --private --source . --remote origin --push`.

## 3. Cloudflare

1. No account: they create one at dash.cloudflare.com (free). New account: they open **Workers & Pages** once so the
   account gets its free `*.workers.dev` address.
2. `npx wrangler login`: it opens the browser and they click **Allow**. If no browser opens, ask them to type
   `! npx wrangler login`. Check with `npx wrangler whoami`; if it lists more than one account, ask which one.

## 4. Prepare

**Site estático / site com build:** create `wrangler.jsonc` at the project root (only if there isn't one):

```jsonc
{
  "name": "<nome-do-site>",            // lowercase, hyphens; becomes <nome>.<conta>.workers.dev
  "compatibility_date": "<today, YYYY-MM-DD>",
  "assets": {
    "directory": "./dist",             // the build output, or "./" / "./public" for a plain site
    "not_found_handling": "404-page"   // "single-page-application" for a React/Vite app with client routes
  }
}
```

For a plain site published from the root, add a `.assetsignore` with `.git`, `node_modules`, `.env*`, `.dev.vars`,
`wrangler.jsonc` and `*.md` so none of them are served. For a build, run it first (`npm install`, `npm run build`).

**Worker with a D1 database:** if `wrangler.jsonc` has a `d1_databases` binding without a real `database_id`, create it
with their OK (`npx wrangler d1 create <nome>`), put the id in the file, and apply migrations if there's a
`migrations/` folder (`npx wrangler d1 migrations apply <binding> --remote`).

**Secrets** (API keys, passwords the system uses): never in chat, never in the code, never in GitHub. For each one, the
user types it themselves: `! npx wrangler secret put <NOME>` (it asks for the value without showing it). Plain settings
that aren't secret go in `vars` in `wrangler.jsonc`.

**Name collision:** before the first deploy, `npx wrangler deployments list --name <nome>`. If a Worker with that name
already exists in the account and isn't this project, choose another name. Never publish over something that exists
without asking.

## 5. Publish

With their OK: the project's deploy script, or `npx wrangler deploy`. It prints the address
(`https://<nome>.<conta>.workers.dev`).

## 6. Check it live

1. Fetch the address and confirm it answers 200 and shows the real page (not an error, not a blank page). Check one
   inner page and an image too.
2. Open it for the user and ask them to look on their phone.
3. If something is wrong, read the error with `npx wrangler tail <nome>` while they reload, fix, publish again.
4. Commit what this skill created (`wrangler.jsonc`, `.assetsignore`, `.gitignore`) to **their** repository, with their
   OK: `git add -A && git commit -m "Publicado na Cloudflare" && git push`.

## Next times

"Publique de novo" = build if there is one, deploy, check live, commit and push. Under a minute.

## Own domain (only if they ask)

Their domain must be on Cloudflare (Websites → Add a domain; the registrar's nameservers change to Cloudflare's, and
that can take some hours). Then, with their OK, add to `wrangler.jsonc`:
`"routes": [{ "pattern": "<sub.dominio.com.br>", "custom_domain": true }]` and publish again. Or, in the dashboard:
the Worker → Settings → Domains & Routes → Add → Custom domain.

## Problems

| What you see | Fix |
|---|---|
| "workers.dev" or "subdomain" in the deploy error | The account has no workers.dev address yet: Workers & Pages once in the dashboard, then deploy again. |
| "Authentication error" / not logged in | `npx wrangler login` again (step 3). |
| Blank page or 404 on every page | `assets.directory` points to the wrong folder, or the build didn't run. |
| A React/Vite app shows 404 on refresh | `"not_found_handling": "single-page-application"`. |
| It worked locally, not online | A secret or setting missing online: step 4, `wrangler secret put`. |

## Rules

- Ask before: installing a tool, creating a repository, creating a database, the first deploy, and anything that
  replaces something already online.
- Never print, paste or commit a secret. Never put one in a URL.
- The repository is always **private** unless the user explicitly asks for public.
- Everything goes to **their** accounts. Never to someone else's repository or account.
