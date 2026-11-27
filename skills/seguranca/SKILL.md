---
name: seguranca
description: Checks that no token, API key, password or other secret is exposed in the user's project before it goes online or to GitHub — in the code, in files that would be published, in the front-end, in the git history, in URLs and in logs — and fixes it with the user's OK. For a deeper review, points to Cloudflare's official security-audit skill (github.com/cloudflare/security-audit-skill). Use when the user asks to check security, "revise a segurança", "meus tokens estão expostos?", before a deploy or a push to GitHub, or when the deploy skill offers a security check.
---

# Segurança: nenhum token exposto

A focused check, read-only until the user approves a fix. Talk in plain Portuguese: before starting, one sentence on
what you'll look at; at the end, what you found in plain words.

**Never print a secret's value**, not even to show where it is. Say the file, the line and the kind of secret
("uma chave da OpenAI na linha 12 de `src/api.js`"), never the value. Never paste it in a URL, an issue or a message.

## 1. Where secrets can leak

Check each one and note what you find.

1. **In the code.** Search the project (skip `node_modules/`, `.git/`, build caches) for things that look like
   secrets: `sk-`, `sk_live_`, `pk_live_`, `ghp_`, `github_pat_`, `xox`, `AKIA`, `AIza`, `-----BEGIN`, `eyJ` (JWT),
   and assignments to names like `token`, `secret`, `api_key`, `apikey`, `password`, `senha`, `auth`, `bearer`. A real
   value hardcoded is a finding; a placeholder (`SUA_CHAVE_AQUI`, `xxx`) or a read from an env var is not.
2. **In files that shouldn't be in git.** `.env`, `.env.*` (except `.env.example` with no real values), `.dev.vars`,
   `segredos.env`, `*.pem`, `*.key`, `credentials.json`, service-account JSON. Confirm each is in `.gitignore` and
   **not tracked**: `git ls-files` must not list them.
3. **In the git history.** A secret removed from the code is still in an old commit:
   `git log -p --all -S '<a distinctive prefix of the secret>'` for each one found, and
   `git log --all --diff-filter=A --name-only -- '*.env' '.dev.vars' '*.pem'` for secret files ever added. If the
   repository was ever pushed, assume anything in its history is exposed.
4. **In what gets published.** Anything in the static folder (`public/`, `dist/`, `build/`, `out/`, or the root of a
   plain site) is downloadable by anyone. Run the build if there is one and search the output too. Look at
   `.assetsignore` for a site published from the root.
5. **In the front-end.** Code that runs in the browser can't keep a secret. A key in client-side JS, or in a
   `VITE_*`, `NEXT_PUBLIC_*`, `PUBLIC_*` variable, is public. Only keys meant to be public (a Turnstile site key, a
   Supabase anon key with row-level security, a Maps key restricted by domain) belong there; everything else goes to the
   server side (a Worker) and is called from there.
6. **In URLs and logs.** Tokens in query strings (`?token=`, `?key=`) end up in logs and browser history. `console.log`
   of headers, env or request bodies with auth. Prefer the `Authorization` header.
7. **Where the online secrets live.** On Cloudflare, secrets go with `wrangler secret put` (the user types the value) and
   never in `wrangler.jsonc` `vars`, which are plain text and end up in git.

## 2. Report

A short list, most serious first. For each: where (file and line, or commit), what kind of secret, why it matters, the
smallest fix. Then what's fine ("o `.env` está fora do git", "nenhuma chave no que vai ser publicado").

## 3. Fix, one at a time, with the user's OK

- **Hardcoded in the code:** move it to an env var (`.env` / `.dev.vars` locally, `wrangler secret put` online) and read
  it from there. Add the file to `.gitignore`.
- **Secret file tracked by git:** `git rm --cached <arquivo>`, add it to `.gitignore`, commit.
- **Secret in the front-end:** move the call to the server side; the browser calls the Worker, the Worker holds the key.
- **Already pushed or published (in GitHub, even in an old commit, or in a deployed site):** the only real fix is to
  **revoke and create a new key** in the provider's dashboard; say this first and plainly, it's on the user. Rewriting
  history doesn't help once a secret was public. Then put the new key in the right place (above).

After fixing, run the project's checks and tests if it has them.

## 4. A deeper review: Cloudflare's official skill

This skill only covers exposed secrets. For a review of everything that can go wrong once a system is public (logins
and sessions, forms that write data, what an API lets through, security headers, dependencies), recommend Cloudflare's
own open skill:

**https://github.com/cloudflare/security-audit-skill** (the skill is in `skills/security-audit/`, MIT license)

If the user wants it and it isn't installed, offer to install it, with their OK: clone that repository to a temporary
folder and copy `skills/security-audit/` to their personal skills folder (`~/.claude/skills/security-audit/`; on
Windows `%USERPROFILE%\.claude\skills\security-audit\`), unchanged. It loads in a **new conversation**. Then use it as
its own README says: its focused (guidance) mode for a review before a deploy; its full audit only if the user asks,
warning first that it takes longer and uses more of their plan.

## Rules

- Read-only until the user approves each fix.
- Never print, copy, send or commit a secret's value.
- A secret that was ever public is revoked, not hidden.
