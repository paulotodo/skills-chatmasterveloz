# - Tokens do MCP

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/tokens-do-mcp
- **Categoria:** Recursos
- **Menu:** Configurações › Integrações e segurança em Configurações › - Tokens do MCP

---

🧩 O token é a credencial de um assistente que não entra com login: um agente próprio, uma automação ou um cliente como o Cursor e o VS Code. Quem gera é o administrador, sempre para um usuário da equipe, e o token age com as permissões desse usuário.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Integrações e segurança** e desça até a seção **MCP (assistentes de IA)**.
>
> ➡️ Preencha **Nome do token**, escolha o **Usuário** e marque **Pode agir** se o assistente também for responder clientes.
>
> ➡️ Clique em **Gerar token**, copie o token e clique em **Já copiei**.

## Como gerar um token

🔘 **Nome do token:** o nome que identifica quem usa o token, por exemplo *"Claude do João"*. É por ele que você reconhece o acesso na lista e na **Atividade do MCP**.

🔘 **Usuário:** a pessoa da equipe em nome de quem o assistente age. Nas palavras da tela: *"O assistente terá exatamente as permissões deste usuário. Usuário desativado: o token para de valer na hora."*

🔘 **Pode agir:** sem ela, o token só lê: atendimentos, conversas, contatos, tarefas, oportunidades e reservas. Marcada, *"além de ler, o assistente responde clientes, transfere e encerra atendimentos, cria contatos, tarefas, oportunidades e reservas — sempre com as permissões deste usuário, e tudo fica na Auditoria."*

🔘 **Definir limites para este token:** abre os limites do acesso — Setores, Conexões, mensagens por dia, horário, aprovação antes de enviar e endereços de rede. Sob **Só nestes setores** e **Só nestas conexões**, a tela explica: *"Com setores ou conexões escolhidos, o assistente só vê e age nos atendimentos deles. Com conexões escolhidas, também só cria, muda e liga automações do Instagram nessas contas."* Os mesmos limites podem ser mudados depois, pelo botão **Limites** da lista.

🔘 **Validade:** **Sem validade**, **30 dias**, **60 dias**, **90 dias**, **180 dias** ou **365 dias**. Quando a empresa definiu uma **Validade máxima dos tokens novos**, a primeira opção vira **Padrão da empresa**, com o número de dias, como *"Padrão da empresa (30 dias)"*: é a que vale quando nada é escolhido, e a lista só oferece até o máximo. Sem máximo na empresa e sem nada escolhido, o campo mostra **Sem validade**.

🔘 **Gerar token:** fica desligado enquanto falta o nome ou o usuário, ou enquanto um limite ou um endereço de rede está inválido.

## O token aparece uma vez só

Gerado o token, a seção mostra o card *"Token «nome» criado"*, com o aviso *"Copie agora: por segurança, o token não aparece de novo. Se perder, revogue e gere outro."* No card estão:

➡️ **Token:** o token inteiro, para copiar.

➡️ **No Claude Code (terminal):** o comando `claude mcp add` já montado com o endereço e o token.

➡️ **Em clientes que aceitam JSON (Cursor, VS Code, Claude Desktop com servidor remoto):** o bloco `mcpServers` já montado.

Ao clicar em **Já copiei**, o card some. Depois disso, a lista mostra só o começo do token.

## A lista de acessos

Cada token e cada assistente conectado pelo login tem uma linha:

🔘 **Nome** e **Usuário:** o nome do acesso e a pessoa em nome de quem ele age.

🔘 **Origem:** **Token**, para o que foi gerado aqui, ou **OAuth**, para o assistente conectado pelo login.

🔘 **Pode:** **Ler**, ou **Ler · Agir**.

🔘 **Limites:** o resumo dos limites, como *"1 setor(es) · 1 conexão(ões) · 5 msg/dia · com aprovação"*, ou **Sem limites**.

🔘 **Token:** só o começo dele, para reconhecer.

🔘 **Último uso** e **Usos:** quando o acesso foi usado pela última vez e quantas vezes.

🔘 **Situação:** **Ativo**; **Ativo até** a data e a hora, quando o token tem validade; **Revogado em**, com a data e a hora; ou *"Sem efeito: a empresa só aceita o MCP com login"*, quando a empresa ligou **Só aceitar o MCP conectado com login**. Depois do primeiro uso, a **Situação** mostra também o **Último endereço** de onde o token foi usado.

## Revogar um token

Clique em **Revogar** na linha do token. A janela pergunta *"Revogar o token «nome»?"* e avisa: *"O assistente que usa este token perde o acesso na hora. Não dá para desfazer: para voltar, gere um token novo."* Com **OK**, a tela confirma *"Token revogado."* e a linha passa a mostrar **Revogado em**. O mesmo botão revoga um assistente conectado pelo login.

⚠️ Revogar não tem volta. Para o assistente voltar a funcionar, gere outro token e troque no assistente.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Perdi o token do MCP logo depois de gerar. Consigo ver de novo?** Não. O token aparece uma vez só. Revogue o antigo na lista e gere outro.
>
> **Posso gerar um token do MCP em nome de um atendente?** Pode. O token age com as permissões do atendente escolhido em **Usuário**: o assistente alcança só os atendimentos dele.
>
> **O token do MCP sem Pode agir consegue responder um cliente?** Não. Sem **Pode agir**, o token só lê: atendimentos, conversas, contatos, tarefas, oportunidades e reservas. Com **Pode agir**, ele também responde clientes e cuida dos cadastros, sempre com as permissões do usuário escolhido.
>
> **O que acontece com o token quando o usuário é desativado?** Pela própria tela, o token para de valer na hora.
>
> **Escolhi uma Conexão nos limites do token do MCP. O assistente ainda mexe nas automações do Instagram de outra conta?** Não. Numa conta do Instagram fora das Conexões escolhidas, o assistente não vê os detalhes de uma automação, não simula e não cria, edita, liga, desliga ou exclui automações. Ele recebe *"Esta conta do Instagram está fora das conexões que este token pode usar."* Só os Setores escolhidos, sem Conexão, não limitam as automações.
>
> **Qual a diferença entre Token e OAuth na coluna Origem?** **Token** é o acesso gerado nesta seção pelo administrador. **OAuth** é o assistente que a própria pessoa conectou pelo login, no claude.ai, no ChatGPT ou no Claude Code.
>
> **Recebi no sino "MCP: token usado de um endereço novo". O que faço?** O aviso diz que um token do MCP foi usado de um endereço de rede que ele nunca tinha usado, com o nome do token, o começo dele e o endereço. Se não foi você nem a sua integração, revogue o token na lista. O aviso chega aos administradores quando a empresa liga **Avisar quando um token for usado de um endereço novo**, e o primeiro uso de um token não gera aviso.
>
> **O token do MCP parou de valer sem ninguém revogar. Por quê?** Confira a **Situação** dele na lista. *"Sem efeito: a empresa só aceita o MCP com login"* quer dizer que a empresa ligou **Só aceitar o MCP conectado com login**: conecte o assistente pelo login. Se o token foi gerado com **Validade**, ele vale até a data que a **Situação** mostra em **Ativo até**; passada a data, gere outro.

> **[ERROS]**
>
> #### Erros Comuns
>
> **O botão Gerar token não liga:** falta o **Nome do token**, falta o **Usuário**, um limite está inválido ou um endereço de rede está errado. **Solução:** preencha os dois campos e confira os limites. Com um endereço errado, a tela avisa *"Confira os endereços: um IP ou faixa por linha (ex.: 203.0.113.0/24), até 20."*
>
> **"A empresa já tem 50 tokens ativos":** a tela recusa um token novo com *"A empresa já tem 50 tokens ativos. Revogue os que não usa mais antes de gerar outro."* **Solução:** revogue na lista os acessos que ninguém usa mais.
