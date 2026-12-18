# - Manual Técnico do MCP

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/manual-tecnico-do-mcp
- **Categoria:** Recursos
- **Menu:** Configurações › Integrações e segurança em Configurações › - Manual Técnico do MCP

---

🧩 Quer ligar um agente de IA próprio, o n8n ou outro sistema direto no servidor MCP, sem o Claude ou o ChatGPT no meio? O **Guia do MCP** traz um manual técnico para isso, na seção **Para quem integra (manual técnico)**: como chamar o servidor, como o sistema se identifica, os métodos, o limite de chamadas e os erros.

Ideal para:

☑️ **Agente próprio:** um agente feito com SDK que consulta e age nos atendimentos pelo MCP.

☑️ **Automação:** o n8n ou outro sistema que pede ao MCP, por exemplo, a lista dos atendimentos aguardando.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Copie o **Endereço do servidor MCP** no menu **Configurações  ›  Opções  ›  Integrações e segurança**, seção **MCP (assistentes de IA)**, ou no **Guia do MCP**.
>
> ➡️ Peça ao administrador um token para o usuário em nome de quem o sistema vai agir.
>
> ➡️ Chame o servidor com `initialize` e depois com `tools/list`, para ver as ferramentas desse acesso.

## Endereço e transporte do MCP

🔘 **Chamada:** POST no **Endereço do servidor MCP**, com o corpo em JSON-RPC 2.0, uma mensagem ou uma lista delas.

🔘 **Sem sessão:** o servidor não guarda sessão. Cada chamada traz o token e se resolve sozinha.

🔘 **Cabeçalhos:** `Content-Type: application/json` e `Accept: application/json, text/event-stream`.

🔘 **Resposta:** sempre em JSON. A chamada só com notificações, sem nada para responder, recebe HTTP 202.

## Como o sistema se identifica no MCP

🔘 **Por token:** o cabeçalho `Authorization: Bearer mcp_…`. O administrador gera o token para um usuário no menu **Configurações  ›  Opções  ›  Integrações e segurança**, e o sistema age como esse usuário, com as permissões dele e com os limites do token: Setores, Conexões, horário, teto de mensagens, aprovação e endereços de rede.

🔘 **Por login (OAuth 2.1):** para clientes que fazem o login sozinhos. A descoberta fica em `/.well-known/oauth-protected-resource` e `/.well-known/oauth-authorization-server`, com registro dinâmico de cliente, PKCE e revogação. A pessoa entra com o login do painel e autoriza na tela.

## Versões e métodos do MCP

🔘 **Versões do protocolo:** `2025-06-18`, `2025-03-26` e `2024-11-05`. No `initialize`, o servidor usa a versão pedida, se conhecer; senão, a mais nova.

🔘 **Métodos:** `initialize`, `ping`, `tools/list`, `tools/call`, `prompts/list` e `prompts/get`. O `prompts/list` e o `prompts/get` trazem os atalhos prontos, como o `resumo_do_dia`.

🔘 **Limite:** até 120 chamadas por minuto por token. Passou disso, a resposta é HTTP 429: espere o minuto virar e tente de novo.

## Os erros do MCP                                                   

| HTTP | Código | Quando acontece |
|---|---|---|
| 401 | -32001 | Sem token, ou token inválido, revogado ou de usuário desativado, ou a empresa só aceita o MCP conectado com login. O cabeçalho `WWW-Authenticate` aponta a descoberta do login (OAuth). |
| 403 | -32001 | O token não vale a partir deste endereço de rede: a chamada veio de fora dos **Endereços de rede permitidos** do token. |
| 403 | -32002 | O MCP não está no plano da empresa. |
| 429 | -32003 | Chamadas demais no minuto, para o mesmo token. |
| 400 | -32700 | O corpo não é um JSON válido (*Parse error*): o pedido nem chegou à ferramenta. |
| 200 | -32601 | Método que o servidor não atende. |
| 200 | -32602 | Ferramenta ou atalho que não existe para o acesso, ou argumento que falta num atalho (`prompts/get`). |
| 200 | `isError: true` | A ferramenta respondeu com erro e o motivo no texto, inclusive o argumento obrigatório que falta e o valor fora do que ela aceita (*"Pedido inválido — …"*): o agente lê, corrige e tenta de novo. |

O **Pedido inválido** diz o campo e o que vale, como *"Pedido inválido — filtros.status: open, pending, closed ou ativos."* ou *"Pedido inválido — limite: no máximo 500."* Valor fora da lista, campo desconhecido, número acima do máximo, data que não existe (como `2026-02-30`) e `arguments` enviado como texto em vez de objeto são recusados assim.

## Exemplos de chamada ao MCP

O **Guia do MCP** mostra quatro exemplos prontos para copiar. O primeiro, *Começar (initialize)*, completo:

```
curl -s https://api2.chatmasterveloz.com/mcp \
  -H "Authorization: Bearer SEU_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"meu-agente","version":"1.0"}}}'
```

Os outros três mudam só o corpo enviado em `-d`:

➡️ **Listar as ferramentas deste acesso:**

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}
```

➡️ **Chamar uma ferramenta** (aqui, os atendimentos aguardando, até 5):

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "buscar_atendimentos",
    "arguments": {
      "filtros": {
        "status": "pending"
      },
      "limite": 5
    }
  }
}
```

➡️ **Pegar um atalho pronto:**

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "prompts/get",
  "params": {
    "name": "resumo_do_dia",
    "arguments": {}
  }
}
```

Troque `SEU_TOKEN` pelo token gerado para o usuário. O endereço é o **Endereço do servidor MCP** da sua empresa.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Preciso abrir uma sessão antes de chamar o MCP?** Não. O servidor não guarda sessão: cada chamada traz o token no cabeçalho `Authorization` e se resolve sozinha.
>
> **O meu sistema recebeu o erro -32602 do MCP. O que é?** A ferramenta ou o atalho pedido não existe para esse acesso, ou falta um argumento num atalho (`prompts/get`). Confira com `tools/list` as ferramentas que o token tem. O argumento que falta numa ferramenta não volta como -32602: volta na resposta com `isError: true` e o texto *"Pedido inválido — …"*.
>
> **O MCP respondeu HTTP 400 com o código -32700. O que houve?** O corpo enviado não é um JSON válido, como um JSON cortado no meio: o servidor responde *Parse error* e o pedido nem chega à ferramenta. Confira o corpo antes de enviar de novo.
>
> **O MCP respondeu HTTP 403 com o código -32001. O que é?** O token tem **Endereços de rede permitidos**, e a chamada veio de um endereço fora da lista: a resposta diz *"Não autorizado: este token não vale a partir deste endereço de rede."* Peça ao administrador para acrescentar o endereço do seu sistema nos limites do token.
>
> **O n8n consegue usar o MCP?** Sim, pelo token: o manual técnico do **Guia do MCP** é para ligar um agente próprio, o n8n ou outro sistema direto no servidor.
