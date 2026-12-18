# - Conectar um Assistente ao MCP

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/conectar-um-assistente-ao-mcp
- **Categoria:** Recursos
- **Menu:** Configurações › Integrações e segurança em Configurações › - Conectar um Assistente ao MCP

---

🧩 Para trabalhar com os dados da empresa, o assistente precisa de duas coisas: o **Endereço do servidor MCP**, que é o mesmo para toda a equipe, e a identidade de quem ele representa. Essa identidade chega de dois jeitos: pelo login da pessoa, nos assistentes que aceitam entrar com login, ou por um token que o administrador gera.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Copie o **Endereço do servidor MCP** no menu **Configurações  ›  Opções  ›  Integrações e segurança**, seção **MCP (assistentes de IA)**, ou no **Guia do MCP**.
>
> ➡️ No assistente, adicione um conector personalizado com esse endereço e conecte.
>
> ➡️ Entre com o seu login no painel, confira o que o assistente vai poder fazer e clique em **PERMITIR**.

## Pelo login: claude.ai, ChatGPT e Claude Code

O **Guia do MCP** traz os passos de cada assistente:

➡️ **No claude.ai e no Claude Desktop:** nas configurações do assistente, em **Conectores**, a opção **Adicionar conector personalizado**, com um nome e o endereço do servidor MCP; ao clicar em **Conectar**, abre a tela de entrada do painel.

➡️ **No ChatGPT:** nas configurações, **Conectores** (ou **Apps**), um conector personalizado com o endereço e a entrada com OAuth. O guia avisa: *"Os conectores personalizados do ChatGPT dependem do plano e das opções da sua conta no ChatGPT."*

➡️ **No Claude Code (terminal):** o comando que o guia mostra e, dentro do Claude Code, `/mcp` para entrar com o seu login.

## A tela de autorização

Depois de entrar com o login, o painel mostra quem pede o acesso e o que ele vai poder fazer:

🔘 ***"[nome do assistente] quer acessar a sua conta"*** e ***"Conta: [seu nome]"***.

🔘 ***"O assistente poderá ler os seus atendimentos, conversas, contatos, tarefas, oportunidades e reservas — só o que você já vê no painel."***

🔘 Quando o assistente pede também para agir: ***"E também agir por você: responder clientes, transferir e encerrar atendimentos, criar contatos, tarefas, oportunidades e reservas."***

🔘 ***"A resposta volta para [endereço]."*** — o endereço do assistente que vai receber o acesso.

🔘 **PERMITIR** entrega o acesso ao assistente. **RECUSAR** encerra o pedido, e o assistente fica sem acesso.

Permitido, o assistente aparece na lista de acessos da seção com a origem **OAuth**, o nome dele e o seu nome em **Usuário**. A conexão pelo login vale por 30 dias, e o assistente renova o acesso sozinho nesse período. O administrador pode revogar a conexão na lista, e o acesso acaba na hora.

## Por token: outros clientes e agentes próprios

Quem não tem a entrada com login — Cursor, VS Code, n8n, agentes feitos com SDK — usa um token no cabeçalho `Authorization`. O token é gerado pelo administrador, para um usuário, e aparece uma vez só. Ao gerar, a seção mostra o token já montado em dois formatos:

➡️ **No Claude Code (terminal):**

```
claude mcp add --transport http atendimento https://api2.chatmasterveloz.com/mcp --header "Authorization: Bearer SEU_TOKEN"
```

➡️ **Em clientes que aceitam JSON (Cursor, VS Code, Claude Desktop com servidor remoto):**

```json
{
  "mcpServers": {
    "atendimento": {
      "type": "http",
      "url": "https://api2.chatmasterveloz.com/mcp",
      "headers": {
        "Authorization": "Bearer SEU_TOKEN"
      }
    }
  }
}
```

O endereço é o **Endereço do servidor MCP** da seção, e `SEU_TOKEN` é o token gerado para o usuário.

Se a empresa ligar **Só aceitar o MCP conectado com login**, no bloco **Segurança** da seção, os tokens param de valer na hora, e o caminho passa a ser o login. O token também pode valer só de alguns endereços de rede, escolhidos nos limites dele.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Cada pessoa da equipe precisa de um Endereço do servidor MCP diferente?** Não. O endereço é um só; o login de cada pessoa, ou o token de cada usuário, é que decide o que o assistente vê e faz.
>
> **Conectei pelo claude.ai e o assistente não vê os atendimentos de um colega.** É o esperado: o acesso pelo login age como você, e o assistente alcança o que você alcança no painel.
>
> **Cliquei em RECUSAR na tela de autorização sem querer. E agora?** Conecte de novo pelo assistente: a tela de entrada e a de autorização voltam.
>
> **Não sou administrador. Onde acho o Endereço do servidor MCP?** No **Guia do MCP**, logo no começo, ou com o administrador da sua empresa. O endereço é o mesmo para toda a equipe.

> **[ERROS]**
>
> #### Erros Comuns
>
> **O assistente diz que não está autorizado:** o acesso foi revogado na lista, o token está errado ou a conexão pelo login venceu. Com token, também quando a empresa ligou **Só aceitar o MCP conectado com login** (o assistente recebe *"Não autorizado: esta empresa só aceita o MCP conectado com login…"*) ou quando o token não vale do endereço de onde o assistente chama (*"Não autorizado: este token não vale a partir deste endereço de rede."*). **Solução:** conecte de novo pelo login, peça ao administrador um token novo ou peça para ele acrescentar o endereço nos **Limites** do token.
