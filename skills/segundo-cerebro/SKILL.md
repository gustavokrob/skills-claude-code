---
name: segundo-cerebro
description: Builds and keeps the user's "segundo cérebro" — a folder of short Markdown files about their business (who they are, how they talk, what they sell and for how much, who the clients are, objections, proofs, how the company runs) that every AI agent reads before working, so what it writes stops sounding like generic AI. Interviews the user one question at a time, reads the sources they point to, and writes every fact with its source. Use when the user asks for a "segundo cérebro", "second brain", "base da empresa", "contexto da empresa para a IA", "empresa.md", to update it ("atualize o segundo cérebro com…"), or before writing anything in the company's name when such a folder exists.
---

# Segundo cérebro

Talk to the user in plain Portuguese, one step at a time. Before each step, one sentence on what it is and why; after
it, one line on what was saved. Never ask more than one question per message.

**Why it exists, to say once at the start:** "A IA escreve com cara de IA porque não conhece a sua empresa. O segundo
cérebro é uma pasta com tudo o que ela precisa saber, em arquivos curtos. Toda IA que você usar lê essa pasta antes de
trabalhar: o Claude, o Codex, o ChatGPT, qualquer uma."

## Three modes

| The user says | Mode |
|---|---|
| "crie", "monte", "comece", or there is no `segundo-cerebro/` yet | **Criar** (below, steps 1–6) |
| "atualize com…", "adicione…", "mudou o preço…", a new file or link | **Atualizar**: step 4 for just that fact, then step 5 |
| any task that writes in the company's name (a page, an e-mail, a post, a proposal) and the folder exists | **Usar**: read `INDEX.md`, then only the files that matter for the task, before writing |

## 1. Where it lives

Ask where to create it. Default: a folder `segundo-cerebro/` in the folder the user works in. If they run more than
one company: one folder per company, never mixed.

If an `empresa.md` already exists (for example, from the class), say so and use it as the starting point: its facts go
into the right files in step 4, and `empresa.md` stays as it is.

## 2. The structure

Create this, empty files only where step 3 or 4 will fill them:

```
segundo-cerebro/
├── AGENTS.md          rules for any model (template below)
├── CLAUDE.md          one line: "Leia AGENTS.md."
├── INDEX.md           the map: every file, one line on what it has
├── 00-identidade/     quem-somos.md · voz.md (how the company talks) · nao-fazer.md
├── 10-negocio/        oferta-e-precos.md (every price with its date) · produtos/ (one file per product or service)
├── 20-clientes/       quem-compra.md · dores-e-desejos.md · objecoes.md · voz-do-cliente.md (their literal words)
├── 30-provas/         resultados.md (numbers, each with its source) · depoimentos/
├── 40-operacao/       how the company runs: vendas.md · atendimento.md · ferramentas.md (what each one is for)
└── 50-fontes/         the raw material: transcripts, the site, e-mails, exports. Read from here, never edited
```

`AGENTS.md` template (adapt the company name):

```markdown
# <Empresa> — segundo cérebro

Before writing anything for <Empresa>, read INDEX.md and the files that matter for the task.

- Every fact here has a source. Never invent a number, a client, a price or a promise that isn't written here.
- If something you need is missing, say what is missing and ask. Don't fill the gap with a guess.
- Prices and offers change: use the date next to each one, and warn if it looks old.
- Write in the voice in 00-identidade/voz.md and avoid everything in 00-identidade/nao-fazer.md.
- The same rules hold for every model: Claude, Codex, ChatGPT, Gemini or any other.
```

## 3. The interview

One question per message, in this order, and accept short answers. After each answer, save it to its file before the
next question, so nothing is lost if the conversation stops.

1. O que a sua empresa vende, em uma frase? → `00-identidade/quem-somos.md`
2. Para quem? Descreva o seu melhor cliente. → `20-clientes/quem-compra.md`
3. Quais são os produtos ou serviços, e quanto custa cada um? → `10-negocio/` (with today's date on every price)
4. Por que o cliente compra? Qual problema ele quer resolver? → `20-clientes/dores-e-desejos.md`
5. O que faz ele hesitar antes de comprar? E o que você responde? → `20-clientes/objecoes.md`
6. Qual o melhor resultado que um cliente já teve com você? Tem número? → `30-provas/resultados.md`
7. Como você fala com o cliente? Formal, próximo, direto? Cole uma mensagem sua de verdade, se tiver. → `00-identidade/voz.md`
8. O que você nunca diria, ou não quer que a IA diga? → `00-identidade/nao-fazer.md`
9. Como uma venda acontece hoje, do primeiro contato ao pagamento? → `40-operacao/vendas.md`
10. Quais ferramentas a empresa usa, e para quê? → `40-operacao/ferramentas.md`

At the end, offer: "Quer me passar materiais que já existem? O endereço do site, uma transcrição de reunião ou de aula,
e-mails que você já mandou, depoimentos de clientes, uma conversa de WhatsApp exportada." Each one goes to step 4.

## 4. Reading sources

- Save the original in `50-fontes/` (a link becomes a `.md` with the URL, the date and the text read from it).
- Extract only facts, each into its file, with the source next to it: `(fonte: 50-fontes/site-2026-11.md)` or
  `(fonte: entrevista, <data>)`.
- The voice comes from real samples (their messages, their transcripts), never from adjectives. In `voz.md`, write
  the patterns you see and quote short real examples.
- The clients' literal phrases go to `20-clientes/voz-do-cliente.md`, without names or contacts.
- What you couldn't confirm is written with **(a confirmar)** and listed at the end of `INDEX.md`.

## 5. Close and connect

1. Update `INDEX.md`: every file, one line on what it has, and the "a confirmar" list.
2. Show the user the map and three facts you wrote, and ask what's wrong. Fix it.
3. Connect it to their work, with their OK: in each project folder where they use AI, add to its `CLAUDE.md` (or
   `AGENTS.md`) the line `Antes de escrever pela <Empresa>, leia <caminho>/segundo-cerebro/INDEX.md.`
4. Offer a backup: a **private** GitHub repository with `gh repo create <nome> --private --source segundo-cerebro --push`,
   only with their OK, and only if `gh auth status` shows they're logged in (otherwise they run `! gh auth login`).

## 6. Keep it alive

Tell them, once: "Sempre que algo mudar (preço, produto, um resultado novo, uma objeção nova), me diga 'atualize o
segundo cérebro com…'. Cinco minutos por semana e a IA continua falando como a sua empresa."

## Rules

- Short files, one subject each. A file over ~150 lines splits in two.
- Never save passwords, API keys, tokens, card or bank data, nor clients' personal data (names with phone or e-mail,
  documents). Results and testimonials go without contacts; a name only if the user says it can be public.
- Never invent. A gap is a question to the user, not a guess.
- Everything is Markdown, readable by any model and any editor. No database, no app, no account needed.
