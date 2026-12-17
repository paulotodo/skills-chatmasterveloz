# Webhook do GPT Actions

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/webhook-do-gpt-actions
- **Categoria:** APIs
- **Menu:** Webhooks › Webhook do GPT Actions

---

🧩 Quer que a sugestão do cliente ou o pedido de retorno que a IA resumiu chegue sozinho ao sistema da sua empresa? O **Webhook do GPT Actions** avisa o seu sistema a cada disparo do **GPT Actions**. Nas palavras da tela, ele *"Recebe cada disparo do GPT Actions: a mensagem, o que a IA respondeu e o que cada ação fez."*

O **Webhook do GPT Actions** recebe os disparos de todas as ações da empresa. Para enviar ao seu sistema os disparos de uma ação só, use nela a opção **Enviar para um sistema externo (POST)**.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Integrações e segurança**.
>
> ➡️ Em **Webhooks e integrações**, preencha **Webhook do GPT Actions** com o endereço do seu sistema.
>
> ➡️ Clique em **Salvar**.

## Onde ligar

Acesse o menu **Configurações  ›  Opções  ›  Integrações e segurança** e procure o grupo **Webhooks e integrações**. O campo é do administrador.

🔘 **Webhook do GPT Actions:** o endereço que recebe os disparos. Ele precisa começar com **http://** ou **https://**, sem espaços; outro endereço deixa o **Salvar** desativado e mostra *"Use um endereço http:// ou https:// sem espaços."* Ao salvar, a tela avisa *"Webhook do GPT Actions salvo."* Para parar de receber, apague o endereço e salve.

## Quando o aviso chega

Cada disparo do **GPT Actions** gera um aviso só, por **POST**, com o corpo em JSON. Ele é enviado poucos segundos depois da mensagem, quando todas as ações já rodaram, e traz o resultado de cada uma.

➡️ O aviso chega no disparo que deu certo, no que deu certo em parte e no que falhou.

➡️ O **Refazer**, no registro dos disparos, gera um aviso novo.

➡️ O **Testar sem efeito** não gera aviso.

## Exemplo de payload de um disparo

O cliente escreveu *"#SUGESTÃO podiam ter entrega aos domingos"*, e a ação criou uma tarefa e gravou uma nota interna:

```json
{
  "acao": "gpt-action-executada",
  "gptAction": {
    "id": 18,
    "nome": "Sugestão do cliente",
    "palavra": "#SUGESTÃO"
  },
  "companyId": 8,
  "execucao": {
    "id": 24,
    "acaoId": 18,
    "ticketId": 1207,
    "contactId": 399,
    "messageId": 78440,
    "origem": "mensagem",
    "situacao": "ok",
    "quem": "cliente",
    "mensagem": "#SUGESTÃO podiam ter entrega aos domingos",
    "resultadoDaIa": "Cliente sugere entrega aos domingos.",
    "camposDaIa": {
      "area": "entrega"
    },
    "resultados": [
      {
        "tipo": "tarefa",
        "ok": true,
        "detalhe": "tarefa #882 \"Sugestão do cliente: Maria\""
      },
      {
        "tipo": "nota",
        "ok": true,
        "detalhe": "nota interna no atendimento"
      }
    ],
    "erro": null,
    "createdAt": "2026-12-14T14:36:03.475Z"
  },
  "mensagem": {
    "id": 78440,
    "texto": "#SUGESTÃO podiam ter entrega aos domingos",
    "conteudo": "podiam ter entrega aos domingos",
    "quem": "cliente",
    "data": "14/12/2026 11:36"
  },
  "contato": {
    "id": 399,
    "nome": "Maria Cliente",
    "numero": "5511999990000",
    "email": ""
  },
  "atendimento": {
    "id": 1207,
    "uuid": "3f2a9c1e-5b7d-4e8a-9c0f-1a2b3c4d5e6f",
    "protocolo": "2860",
    "link": "https://painel.exemplo.com.br/tickets/3f2a9c1e-5b7d-4e8a-9c0f-1a2b3c4d5e6f"
  },
  "origem": "sistema",
  "enviadoEm": "2026-12-14T14:36:05.878Z",
  "backendURL": "https://api.exemplo.com.br"
}
```

◽ `acao`: o nome do evento, `gpt-action-executada`, no mesmo campo em que os outros webhooks da empresa trazem o evento deles.

◽ `gptAction`: a ação que disparou, com o `id`, o `nome` e a `palavra`.

◽ `execucao.situacao`: `ok` quando todas as ações foram feitas, `parcial` quando uma parte falhou e `falhou` quando nenhuma foi feita.

◽ `execucao.origem`: `mensagem` no disparo pela conversa e `refeita` no **Refazer**. No refeito, o `execucao.id` é novo, e `execucao.messageId` vem `null`; a mensagem original continua em `mensagem`.

◽ `execucao.resultadoDaIa`: o texto que a IA respondeu.

◽ `execucao.camposDaIa`: os **Campos que a IA devolve**, pelo nome de cada um. Sem campos na ação, vem vazio (`{}`); o campo que a IA não achou na mensagem vem como `""`.

◽ `execucao.resultados`: o que cada ação fez, com o `tipo` (`tarefa`, `nota`, `chatInterno` para o aviso no chat interno ou `webhook` para o sistema externo), `ok` (`true` ou `false`) e o `detalhe` em texto. Na ação que falhou, o motivo está no `detalhe`.

◽ `mensagem.texto` e `mensagem.conteudo`: a mensagem inteira e a mensagem sem a palavra que dispara.

◽ `mensagem.quem`: `cliente`, `equipe` ou `nota`, conforme quem escreveu.

◽ `contato` e `atendimento`: de quem é a conversa e em qual atendimento ela está, com o `protocolo` e o `link` para abrir.

◽ `execucao.createdAt` e `enviadoEm`: a hora do disparo e a do envio, em UTC. `mensagem.data` vem em texto, no horário do Brasil.

◽ `backendURL`: o endereço da plataforma.

⚠️ Na ação **Enviar para um sistema externo (POST)**, o `detalhe` traz o endereço completo da chamada. Se o seu sistema exige uma chave, coloque-a num cabeçalho da ação, e não no endereço.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Qual a diferença entre o Webhook do GPT Actions e a ação Enviar para um sistema externo (POST)?** O **Webhook do GPT Actions** recebe os disparos de todas as ações da empresa, com o resultado de cada uma. **Enviar para um sistema externo (POST)** fica dentro de uma ação, envia só os disparos dela e aceita cabeçalhos e um corpo escrito por você.
>
> **O Webhook do GPT Actions diz o Setor, a Conexão e o atendente da conversa?** Não. Ele traz o contato e o atendimento, com o `id`, o `protocolo` e o `link`. Esses três dados vão no corpo da ação **Enviar para um sistema externo (POST)**, quando o **Corpo (opcional)** fica em branco.
>
> **Como meu sistema sabe que o aviso veio do GPT Actions?** Pelo `acao`, que vem como `gpt-action-executada`, no mesmo campo em que os outros webhooks da empresa trazem o nome do evento. A ação que disparou vem em `gptAction`.
>
> **Como meu sistema sabe que uma ação do GPT Actions falhou?** Pelo `execucao.situacao`, que vem como `parcial` ou `falhou`, e pelo `ok` em `false` dentro de `execucao.resultados`, com o motivo no `detalhe`.
