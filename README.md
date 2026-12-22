# Skills KROB para o Claude Code

Três skills para você instalar no seu Claude Code, de graça. Uma skill é um manual que a IA lê na hora certa: você pede
em português e ela já sabe o passo a passo.

| Skill | O que faz | Como pedir |
|---|---|---|
| **segundo-cerebro** | Monta a base da sua empresa numa pasta: quem você é, como fala, o que vende e por quanto, quem compra, objeções, provas. Toda IA lê essa pasta antes de trabalhar, e para de escrever com cara de IA. | "Crie o segundo cérebro da minha empresa" |
| **deploy** | Publica qualquer projeto da sua pasta na internet, na **sua** conta da Cloudflare (grátis), com o código num repositório privado no **seu** GitHub. Site simples, site com build ou sistema com banco. | "Publique este projeto" |
| **seguranca** | Confere se nenhum token, chave ou senha ficou exposto: no código, no que vai ser publicado, no navegador e no histórico do GitHub. Para uma revisão completa, indica a [auditoria oficial da Cloudflare](https://github.com/cloudflare/security-audit-skill). O `deploy` oferece usar antes de publicar. | "Meus tokens estão expostos?" |

**Veio da aula?** Os pedidos, a Bia e a skill responder-cliente estão na pasta [`aula`](aula).

## Como instalar (uma frase)

1. Abra o app do Claude, na aba **Code**, em qualquer pasta.
2. Cole:

   ```
   Clone o repositório github.com/gustavokrob/skills-claude-code, leia o AGENTS.md e instale as skills na minha pasta de skills pessoais.
   ```

3. Abra uma conversa nova. Pronto: as três skills funcionam em qualquer projeto seu.

Prefere fazer na mão? Copie cada pasta de `skills/` para `~/.claude/skills/` (no Windows,
`%USERPROFILE%\.claude\skills\`).

## O que você vai precisar

| | Custo |
|---|---|
| O Claude com o Claude Code (plano Pro ou acima) | o seu plano |
| Para o `deploy`: conta no **GitHub** e na **Cloudflare** | grátis |

**Seus dados são seus.** O segundo cérebro fica numa pasta do seu computador. O `deploy` publica na sua conta, com o
código no seu repositório privado. Nenhuma senha passa pelo chat.

## Licença

MIT: use, modifique e adapte à vontade ([LICENSE](LICENSE)).

---

Feito pela [KROB](https://krob.com.br). Quer ir além (sistemas prontos para montar na sua conta, agentes de IA atendendo,
rastrear de onde vem cada venda)? Isso é o que a gente faz na Comunidade KROB.
