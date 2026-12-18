# - Permissões MCP (assistentes de IA)

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/permissoes-mcp-assistentes-de-ia
- **Categoria:** Recursos
- **Menu:** Configurações › Integrações e segurança em Configurações › - Permissões MCP (assistentes de IA)

---

🧩 O MCP não é igual para toda a equipe. O **perfil** decide quem gera os acessos e acompanha os assistentes, e o assistente de cada pessoa alcança só o que ela alcança no painel.

## O que cada perfil vê na tela                                                

|  | Administrador | Supervisor | Atendente |
|---|---|---|---|
| Seção **MCP (assistentes de IA)** nas Opções: gerar e revogar tokens, a **Segurança**, servidores MCP da empresa | sim | não | não |
| Campo **Webhook do MCP** | sim | não | não |
| **Guia do MCP** | sim | sim, pelo endereço `/guia-do-mcp` do painel | sim, pelo endereço `/guia-do-mcp` do painel |
| **Atividade do MCP** | as ações da empresa | as ações da empresa | não vê as ações feitas com os acessos dos outros |
| Aprovar ou recusar em **Aguardando aprovação** | sim | sim | — |
| Conectar o próprio assistente pelo login | sim | sim | sim |

O supervisor e o atendente não têm a seção nas Opções nem os botões que abrem as páginas: o **Guia do MCP** abre pelo endereço `/guia-do-mcp` e a **Atividade do MCP** pelo endereço `/atividade-do-mcp`, no mesmo painel.

## O que o assistente alcança

➡️ **Cada acesso age como o usuário dono dele.** O assistente vê e faz o que essa pessoa vê e faz no painel. O acesso do administrador alcança os atendimentos da empresa; o do atendente, só os dele. Num atendimento de outra pessoa, o assistente do atendente recebe *"Atendimento não encontrado, ou fora do que o usuário deste token enxerga."*

➡️ **O perfil também decide as ferramentas.** O assistente do administrador tem todas. O do supervisor não cria nem mexe em Conexões, não monta nem desativa fluxos e não altera Setores, tags, respostas rápidas, os usuários nem as permissões da equipe. O do atendente, além disso, não consulta Conexões, fluxos, Setores, tags nem webhooks. Pedida pelo assistente do supervisor, uma mudança de cadastro, como criar um Setor, é recusada com *"Só o administrador muda os cadastros."*

➡️ **Automações do Instagram.** Na empresa com uma Conexão do Instagram, o assistente do administrador e o do supervisor cuidam das **Automações do Instagram**. O do atendente não recebe essas ferramentas, e a chamada a uma delas pelo nome é recusada com *"As Automações do Instagram são do administrador e do supervisor (como na tela)."*

➡️ **Mail Marketing.** Com o **Mail Marketing** no plano da empresa, o assistente do administrador e o do supervisor consultam as campanhas, as listas, os retornos e a configuração do envio, sem a senha do SMTP nem a chave do provedor. O do atendente não recebe essas ferramentas, e a chamada a uma delas pelo nome é recusada, com o aviso de que o **Mail Marketing** é da gestão: do administrador e do supervisor.

➡️ **Acesso Limitado.** O atendente com **Acesso Limitado** no cadastro fica com ainda menos ferramentas de consulta.

➡️ **Só ler vale por cima do perfil.** O acesso que só lê não envia nem altera nada, qualquer que seja o perfil da pessoa. A ação pedida com ele é recusada com *"Este token só lê. Para agir, o administrador gera um token com a opção "Pode agir"."*

➡️ **O assistente sabe o que o acesso permite.** Ao conectar, o assistente recebe instruções que seguem o acesso. O que só lê é avisado de que só consulta (*"Este token só lê (não tem o "Pode agir")…"*), e as ações não aparecem para ele; o que pode agir é avisado de que também responde clientes e cuida dos cadastros (*"Este token lê e também age (tem o "Pode agir")…"*).

➡️ **Usuário desativado.** A tela avisa que, com o usuário desativado, o token dele para de valer na hora.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O atendente pode gerar um token do MCP?** Não. Só o administrador gera tokens, e ele escolhe para qual usuário. Cada pessoa da equipe pode conectar o próprio assistente pelo login.
>
> **O supervisor vê o que os assistentes fizeram na Atividade do MCP?** Sim. A **Atividade do MCP** mostra ao supervisor as ações da empresa, e ele pode aprovar ou recusar o que espera aprovação.
>
> **Por que o assistente do atendente não acha um atendimento que eu, administrador, vejo?** Porque o acesso age como o atendente: ele alcança os atendimentos do atendente, como no painel dele.
>
> **O assistente do supervisor não consegue criar uma Conexão. Falta configurar algo?** Não. Criar e mexer em Conexões, montar e desativar fluxos, e mudar Setores, tags, usuários e permissões são ferramentas só do acesso do administrador, assim como excluir um Setor.
>
> **O assistente do atendente consulta o Mail Marketing pelo MCP?** Não. As ferramentas do **Mail Marketing** são do assistente do administrador e do supervisor, e só leem: campanhas, listas, retornos e a configuração do envio. Chamada pelo nome, a ferramenta é recusada ao atendente.
>
> **O assistente do MCP sabe que o token dele só lê?** Sim. Ao conectar, as instruções que o assistente recebe dizem se o token só lê ou se também pode agir, e o token que só lê não recebe as ferramentas de ação.
