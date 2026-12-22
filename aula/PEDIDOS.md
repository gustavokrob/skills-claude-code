# Os pedidos da aula, na ordem

Abra o app do Claude, na aba **Code**, numa pasta vazia. Cole um pedido por vez e siga na **mesma conversa**, trocando a clínica do exemplo pelo seu negócio.

## 1. A planilha da pasta Downloads

```
Olhe a minha pasta Downloads e crie, nesta pasta de trabalho, uma planilha com todos os arquivos que estão lá: nome, tipo, tamanho e data. Não mova nem apague nada.
```

## 2. Perguntar sobre a planilha

```
Olhando essa planilha: quais arquivos estão repetidos e quais ocupam mais espaço? Não apague nada, só me mostre.
```

## 3. Virar uma página com gráfico

```
Transforme essa planilha numa página bonita, com um gráfico do que mais ocupa espaço, e abra no navegador.
```

## 4. O CLAUDE.md, a base do seu negócio

```
Crie o CLAUDE.md desta pasta com o briefing do meu negócio. Nome: Clínica Vila Nova. O que faz: odontologia para a família. Quem compra: mães que marcam para a casa inteira. Como a gente fala: próximo, frase curta, sem termo técnico. Regra: preço de tratamento só depois da avaliação.
```

## 5. Testar a base numa conversa nova

```
O que você sabe sobre o meu negócio? E uma novidade: agora abrimos aos sábados, das 8h ao meio-dia. Guarde isso no CLAUDE.md e escreva um aviso para os clientes.
```

## 6. Transformar um erro em regra

```
Guarde esta regra no CLAUDE.md: nunca prometa horário sem eu confirmar. Depois responda este cliente: "Consegue me encaixar amanhã às 9h?"
```

## 7. A skill responder-cliente

```
Crie uma skill chamada responder-cliente. Ela recebe a mensagem de um cliente e devolve a resposta pronta para o WhatsApp: no tom do meu negócio, até 3 frases, com uma pergunta no final.
```

## 8. Usar a skill

```
/responder-cliente "Oi, aqui é a Renata. Quanto custa o aparelho da minha filha? Ela tem 11 anos."
```

## 9. Corrigir a skill conversando

```
Ficou bom. Só faltou oferecer o sábado de manhã, menos quando for urgente. Atualize a skill e responda de novo.
```

## 10. A Bia: primeiro o plano

```
Quero criar um agente chamado Bia, a minha atendente. Ela lê o contatos.csv, separa quem é urgente, quem está quente e quem esfriou, e escreve a resposta de cada um com a skill responder-cliente. Ela nunca envia nada, só me mostra. Antes de criar, me mostre o plano.
```

## 11. A Bia: criar

```
Pode criar. E faça um contatos.csv com 5 clientes de exemplo.
```

## 12. O primeiro dia da Bia

```
Bia, organize os meus contatos.
```

## 13. Falar com ela como gente

```
Bia, me mostre só quem é urgente e deixe a resposta mais curta.
```

## 14. Rodar o sistema no computador

```
Clone o repositório github.com/gustavokrob/pagina-pipe-dash nesta pasta, leia o README e rode o sistema no meu computador. Quando estiver rodando, abra no navegador para eu testar a página, o funil e o painel.
```

## 15. Deixar com a cara do negócio

```
Deixe a página com a cara deste negócio, sem me fazer perguntas. Nome: Clínica Vila Nova. O que faz: odontologia para a família. O que a pessoa pede: avaliação. Cor: verde. Botão: Quero minha avaliação.
```

## 16. A Bia lendo os contatos do sistema

```
Busque no sistema que está rodando os contatos que acabaram de entrar, no horário de Brasília, e peça para a Bia escrever a resposta de cada um.
```

## 17. Revisar a segurança e publicar

```
Use a skill security-audit, que já está neste projeto, para revisar a segurança: o login, o formulário, o painel e onde ficam as senhas. Mostre o que encontrou e corrija o que for real. Depois publique na minha conta da Cloudflare, com o código num repositório privado no meu GitHub. Use o nome clinica-vila-nova nos dois.
```
