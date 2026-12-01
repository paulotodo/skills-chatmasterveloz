# MCP (assistentes de IA): o servidor MCP e o Webhook do MCP

Use este arquivo quando o pedido é ligar o Claude, o ChatGPT, o Cursor, o n8n ou um agente próprio aos dados do atendimento, ou receber os avisos do **Webhook do MCP**.

- **A fonte são os artigos da Central**, da seção **MCP (assistentes de IA)**: `recursos/mcp-assistentes-de-ia.md` (apresentação), `recursos/visao-geral-mcp-assistentes-de-ia.md`, `recursos/permissoes-mcp-assistentes-de-ia.md`, `recursos/conectar-um-assistente-ao-mcp.md`, `recursos/tokens-do-mcp.md`, `recursos/limites-do-token-do-mcp.md`, `recursos/o-que-o-assistente-faz-pelo-mcp.md`, `recursos/atividade-do-mcp-e-aprovacoes.md`, `recursos/servidores-mcp-da-empresa.md`, `recursos/manual-tecnico-do-mcp.md` (para quem liga agente próprio, n8n ou outro sistema direto no servidor) e `api/webhook-do-mcp.md`. Abra o artigo do assunto antes de responder. Todos os caminhos são relativos a `references/docs/`.
- **O que ainda vem só da tela Guia do MCP**, vista em 25/11/2026 na versão WS-30.215.0, só leitura, está marcado como "do guia": principalmente os nomes das ferramentas (seção 6), o acesso de gestão da plataforma (seção 5) e o exemplo do aviso `acao-executada` (seção 8). Podem ter mudado com a versão: diga a data e mande conferir no guia do painel da pessoa (a versão instalada aparece no fim do menu do ícone do perfil).
- **não documentado** = nem os artigos nem o guia dizem (seção 10). Diga isso à pessoa; não invente parâmetro de ferramenta nem formato de aviso.

## Sumário

1. API ou MCP
2. O que é, onde fica e o que precisa estar liberado
3. Endereço do servidor
4. Como conectar em cada cliente
5. O que cada acesso alcança, o token e os limites
6. Ferramentas por grupo
7. O caminho contrário: a IA do atendimento usa o servidor MCP da empresa
8. Webhook do MCP
9. Segurança
10. O que não está documentado
11. Como entregar

## 1. API ou MCP

| | API (o resto da skill) | MCP (este arquivo) |
|---|---|---|
| Quem chama | O sistema da pessoa chama o CMV | Um assistente de IA age como uma pessoa da equipe |
| Credencial | Token da Conexão ou Token da Empresa | O login da pessoa no painel, ou um token do MCP gerado para um usuário |
| Alcance | O da chamada e do token | As permissões da pessoa, estreitadas pelos limites do acesso |
| O que se entrega | O pedido HTTP pronto | O passo a passo de conectar o assistente |

Pedido de "meu sistema manda mensagem", "meu ERP cria ticket": é API. Pedido de "quero que o Claude (ou o ChatGPT, ou meu agente) veja e mexa nos atendimentos": é MCP.

## 2. O que é, onde fica e o que precisa estar liberado

- "O **MCP (assistentes de IA)** conecta o Claude, o ChatGPT ou um agente de IA próprio aos dados da empresa. O assistente consulta atendimentos, conversas, contatos e tarefas e, quando você permite, também age: responde clientes, transfere e encerra atendimentos, cria tarefas e monta fluxos em rascunho. Cada acesso age como uma pessoa da equipe, com as permissões dela." (`recursos/mcp-assistentes-de-ia.md`)
- **Onde fica:** **Configurações › Opções › Integrações e segurança**, seção **MCP (assistentes de IA)**. A seção só aparece com o filtro **Integrações e segurança** escolhido no topo das Opções, e só para o administrador. Ela traz o **Endereço do servidor MCP**, o formulário **Gerar token**, a lista de acessos e os **Servidores MCP da empresa** (`recursos/visao-geral-mcp-assistentes-de-ia.md`, `recursos/permissoes-mcp-assistentes-de-ia.md`).
- **Duas páginas sem item no menu:** o **Guia do MCP** (botão **Abrir o guia do MCP**) e a **Atividade do MCP** (botão **Ver a atividade e as aprovações**). O supervisor e o atendente não têm a seção nem os botões: abrem o guia pelo endereço `/guia-do-mcp` e a atividade por `/atividade-do-mcp`, no mesmo painel.
- **Precisa estar no plano.** É a opção **MCP (assistentes de IA)**, que o revendedor marca em **Configurações › Planos**; sem ela, as páginas do MCP avisam "O plano da empresa não inclui o MCP. Fale com o suporte para liberar." (`revendedor/recursos/configuracoes-planos.md`). Para o cliente, o caminho é o Suporte.

## 3. Endereço do servidor

- É o campo **Endereço do servidor MCP** da seção, com o botão de copiar ao lado (`recursos/visao-geral-mcp-assistentes-de-ia.md`); quem não é administrador o acha no começo do **Guia do MCP** (`recursos/conectar-um-assistente-ao-mcp.md`).
- "É o mesmo para toda a equipe: quem define o que o assistente vê é o login ou o token de cada pessoa." (`recursos/visao-geral-mcp-assistentes-de-ia.md`)
- Os exemplos dos artigos (`recursos/conectar-um-assistente-ao-mcp.md`, `recursos/manual-tecnico-do-mcp.md`) usam `https://api2.chatmasterveloz.com/mcp`, e o manual técnico fecha com "O endereço é o **Endereço do servidor MCP** da sua empresa." Na instalação vista em 25/11/2026 o guia mostrava `https://api.chatmasterveloz.com/mcp`. Por isso não deduza o endereço: mande copiar o que a tela da pessoa mostra. Nos exemplos daqui, o marcador é `https://SEU-BACKEND/mcp`.

## 4. Como conectar em cada cliente

Artigo: `recursos/conectar-um-assistente-ao-mcp.md`.

| Cliente | Passos | Entrada |
|---|---|---|
| claude.ai e Claude Desktop | Nas configurações do assistente, **Conectores › Adicionar conector personalizado**; dar um nome e colar o endereço; **Conectar** abre a tela de entrada do painel | Login do painel |
| ChatGPT | Configurações › **Conectores** (ou **Apps**) › conector personalizado com o endereço; entrada com OAuth. "Os conectores personalizados do ChatGPT dependem do plano e das opções da sua conta no ChatGPT." | Login do painel (OAuth) |
| Claude Code | O comando que o guia mostra (abaixo) e, dentro do Claude Code, `/mcp` para entrar com o login | Login do painel |
| Cursor, VS Code, n8n, agentes feitos com SDK | "Quem não tem a entrada com login" usa um token no cabeçalho `Authorization` | Token do MCP |

**A tela de autorização (entrada por login).** Depois do login, o painel mostra quem pede o acesso ("[nome do assistente] quer acessar a sua conta"), o que ele vai poder ler e, se pedir, fazer, e para onde a resposta volta. **PERMITIR** entrega o acesso; **RECUSAR** encerra o pedido. Permitido, o assistente aparece na lista de acessos com a origem **OAuth**. A conexão pelo login vale por 30 dias, e o assistente renova o acesso sozinho nesse período; o administrador pode revogá-la na lista.

Claude Code com login (do guia):

```bash
claude mcp add --transport http atendimento https://SEU-BACKEND/mcp
```

Com token: ao gerar o token, a seção mostra os dois formatos já montados, com o endereço da instalação e o token.

```bash
claude mcp add --transport http atendimento https://SEU-BACKEND/mcp --header "Authorization: Bearer SEU_TOKEN"
```

```text
{
  "mcpServers": {
    "atendimento": {
      "type": "http",
      "url": "https://SEU-BACKEND/mcp",
      "headers": { "Authorization": "Bearer SEU_TOKEN" }
    }
  }
}
```

- O bloco JSON é o do artigo, que o dá para "clientes que aceitam JSON (Cursor, VS Code, Claude Desktop com servidor remoto)". Mande copiar o da tela, que já vem com o endereço e o token, e conferir o formato na documentação do cliente usado.
- Para o n8n, os agentes com SDK e outros sistemas que usam token, o que existe é o manual técnico, logo abaixo; não há passo a passo de cada um.
- **"O assistente diz que não está autorizado":** o acesso foi revogado na lista, o token está errado ou a conexão pelo login venceu. Conectar de novo pelo login, ou pedir um token novo ao administrador.

### Direto no servidor: agente próprio, n8n ou outro sistema

Artigo: `recursos/manual-tecnico-do-mcp.md`, que descreve a seção **Para quem integra (manual técnico)** do **Guia do MCP**.

- **Chamada:** `POST` no **Endereço do servidor MCP**, com o corpo em JSON-RPC 2.0, uma mensagem ou uma lista delas. Cabeçalhos `Content-Type: application/json` e `Accept: application/json, text/event-stream`. A resposta vem sempre em JSON; a chamada só com notificações, sem nada para responder, recebe HTTP 202.
- **Sem sessão:** o servidor não guarda sessão. Cada chamada traz o token e se resolve sozinha.
- **Identificação:** por token, no cabeçalho `Authorization: Bearer mcp_…`, ou por login (OAuth 2.1), para clientes que fazem o login sozinhos: a descoberta fica em `/.well-known/oauth-protected-resource` e `/.well-known/oauth-authorization-server`, com registro dinâmico de cliente, PKCE e revogação.
- **Versões do protocolo:** `2025-06-18`, `2025-03-26` e `2024-11-05`. No `initialize`, o servidor usa a versão pedida, se conhecer; senão, a mais nova.
- **Métodos:** `initialize`, `ping`, `tools/list`, `tools/call`, `prompts/list` e `prompts/get`. A ordem do artigo: `initialize` e depois `tools/list`, para ver as ferramentas desse acesso.
- **Limite:** até 120 chamadas por minuto por token; passou disso, HTTP 429: esperar o minuto virar e tentar de novo.

| HTTP | Código | Quando acontece (do artigo) |
|---|---|---|
| 401 | -32001 | Sem token, ou token inválido, revogado ou de usuário desativado. O cabeçalho `WWW-Authenticate` aponta a descoberta do login (OAuth) |
| 403 | -32002 | O MCP não está no plano da empresa |
| 429 | -32003 | Chamadas demais no minuto, para o mesmo token |
| 200 | -32601 | Método que o servidor não atende |
| 200 | -32602 | Ferramenta ou atalho que não existe para o acesso, ou argumento obrigatório faltando |
| 200 | `isError: true` | A ferramenta respondeu com erro e o motivo no texto |

O primeiro exemplo do artigo, *Começar (initialize)*, com o token em variável de ambiente e as opções do molde desta skill:

```bash
: "${CMV_MCP_TOKEN:?defina a variável CMV_MCP_TOKEN antes de rodar}"

curl -sS --max-time 30 -w '\nHTTP %{http_code}\n' \
  -X POST 'https://SEU-BACKEND/mcp' \
  -H "Authorization: Bearer $CMV_MCP_TOKEN" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"meu-agente","version":"1.0"}}}'
```

Os outros três exemplos do artigo mudam só o corpo:

```text
{"jsonrpc":"2.0","id":2,"method":"tools/list"}
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"buscar_atendimentos","arguments":{"filtros":{"status":"pending"},"limite":5}}}
{"jsonrpc":"2.0","id":4,"method":"prompts/get","params":{"name":"resumo_do_dia","arguments":{}}}
```

O artigo não mostra a resposta de nenhuma dessas chamadas: mostre a resposta crua e não invente campos.

## 5. O que cada acesso alcança, o token e os limites

**Ler ou também agir.** Nas palavras da tela: "Sem "Pode agir", o token só lê: atendimentos, conversas, contatos, tarefas, oportunidades e reservas. Com "Pode agir", ele também responde clientes e cuida dos cadastros." Na lista de acessos, a coluna **Pode** mostra **Ler** ou **Ler · Agir** (`recursos/visao-geral-mcp-assistentes-de-ia.md`, `recursos/tokens-do-mcp.md`).

**O perfil da pessoa vale sempre** (`recursos/permissoes-mcp-assistentes-de-ia.md`):

- Cada acesso age como o usuário dono dele: o do administrador alcança os atendimentos da empresa; o do atendente, só os dele. Fora disso, o assistente recebe "Atendimento não encontrado, ou fora do que o usuário deste token enxerga."
- O perfil também decide as ferramentas. O assistente do administrador tem todas. O do supervisor não cria nem mexe em Conexões, não monta fluxos e não altera Setores, tags, respostas rápidas, os usuários nem as permissões da equipe. O do atendente, além disso, não consulta Conexões, fluxos, Setores, tags nem webhooks; com **Acesso Limitado**, fica com menos ferramentas de consulta ainda.
- O acesso que só lê não envia nem altera nada, qualquer que seja o perfil.
- Ao conectar, o assistente recebe instruções que seguem o acesso: o que só lê é avisado de que só consulta, e as ações não aparecem para ele; o que pode agir é avisado de que também responde clientes e cuida dos cadastros.

**Gestão da plataforma (do guia).** "Só para o operador da plataforma: gere as empresas (plano, vencimento, bloqueio), os planos (com a liberação dos módulos) e os usuários de todas as empresas desta instalação." O guia fala em "operador da plataforma"; não usa os nomes revendedor nem Super Admin, que são os desta skill para quem administra a instância. Nos artigos, só o aviso `plataforma-alterada` do webhook cita essa gestão.

**Token** (`recursos/tokens-do-mcp.md`):

- Só o administrador gera, sempre para um usuário da equipe, no formulário **Gerar token**: **Nome do token**, **Usuário**, **Pode agir** e **Definir limites para este token**.
- Aparece uma vez só: "Copie agora: por segurança, o token não aparece de novo. Se perder, revogue e gere outro." Depois do **Já copiei**, a lista mostra só o começo dele.
- **Revogar** corta o acesso na hora e não tem volta; o mesmo botão revoga o assistente conectado pelo login. Usuário desativado: o token para de valer na hora.
- A empresa pode ter até 50 tokens ativos.
- Vai no cabeçalho `Authorization`, como `Bearer` e o token. O manual técnico escreve `Authorization: Bearer mcp_…`; os exemplos, `Bearer SEU_TOKEN` (`recursos/manual-tecnico-do-mcp.md`, `recursos/conectar-um-assistente-ao-mcp.md`).
- **Não é token de API.** O token do MCP não é o Token da Conexão nem o Token da Empresa, e nenhum artigo diz que um sirva no lugar do outro.

**Limites do acesso** (`recursos/limites-do-token-do-mcp.md`), no botão **Limites** da lista ou ao gerar o token; valem também para quem conectou pelo login:

| Limite | O que faz |
|---|---|
| **Só nestes setores** e **Só nestas conexões** | O assistente só vê e age nos atendimentos escolhidos. Com os dois preenchidos, valem juntos: o atendimento precisa estar num dos Setores e numa das Conexões. Atendimento sem Setor fica de fora sempre que houver Setor escolhido |
| **Mensagens ao cliente por dia** | Teto de 1 a 100.000; conta mensagens, templates e agendamentos. A nota interna não conta. Atingido o teto, o pedido seguinte é recusado |
| **Só funciona em dias e horários definidos** | No fuso da empresa. Fora da janela, o token não consulta nem age |
| **Exigir aprovação antes de enviar ao cliente** | A mensagem, o template, o agendamento ou o link de pagamento esperam alguém da equipe aprovar na **Atividade do MCP** (aba **Aguardando aprovação**, botões **APROVAR E ENVIAR** e **RECUSAR**); aprovam o administrador e o supervisor (`recursos/atividade-do-mcp-e-aprovacoes.md`) |

Além dos limites escolhidos pelo administrador, cada token tem um teto fixo: até 120 chamadas por minuto; passou disso, a resposta é HTTP 429, e o caminho é esperar o minuto virar e tentar de novo.

## 6. Ferramentas por grupo

Os nomes são os do guia, visto em 25/11/2026 (WS-30.215.0); os artigos descrevem o que o assistente faz em texto corrido (`recursos/o-que-o-assistente-faz-pelo-mcp.md`) e não trazem a lista de nomes. Nenhum dos dois traz os parâmetros. A única chamada com argumentos é o exemplo do manual técnico (`buscar_atendimentos`, seção 4); para as outras, não escreva os argumentos à mão: o manual manda conferir com `tools/list` as ferramentas que o token tem (`recursos/manual-tecnico-do-mcp.md`).

| Grupo | Ferramentas |
|---|---|
| Para ler | `buscar_atendimentos`, `ler_conversa` ("só o que o cliente também vê"), `buscar_contatos`, `buscar_tarefas`, `buscar_oportunidades`, `buscar_reservas`, `listar_cadastros`, `ver_indicadores` |
| Para agir | `enviar_mensagem` ("no canal do atendimento, assinada pelo assistente"), `nota_interna`, `transferir_atendimento`, `encerrar_atendimento`, `reabrir_atendimento`, `etiquetar_atendimento`, `criar_contato`, `editar_contato`, `criar_tarefa`, `comentar_tarefa`, `concluir_tarefa`, `criar_oportunidade`, `mover_oportunidade`, `criar_reserva`, `mudar_situacao_da_reserva`, `listar_templates`, `enviar_template` ("para falar com o cliente fora da janela de 24 horas"), `agendar_mensagem` |
| Consultório, PDV, Projetos e chat interno | `consultorio_cadastros`, `consultorio_buscar_pacientes` ("só o cadastro, nunca o prontuário"), `consultorio_agenda`, `consultorio_horarios_livres`, `consultorio_marcar`, `consultorio_mudar_situacao`, `pdv_buscar_pedidos`, `pdv_ver_pedido`, `pdv_gerar_link_de_pagamento`, `projetos_buscar`, `projetos_criar`, `projetos_atualizar`, `projetos_comentar`, `chat_interno_conversas`, `chat_interno_enviar` |
| FlowBuilder (fluxos) | `fluxos_listar` ("com o que está ativo, os rascunhos e onde cada um está ligado"), `fluxo_ler` ("com chaves e senhas escondidas"), `fluxo_catalogo_blocos` ("os blocos do FlowBuilder, os campos de cada um e as saídas"), `fluxo_criar_rascunho` ("Cria um fluxo novo como rascunho, inativo, para você revisar no FlowBuilder"), `fluxo_ajustar_rascunho` ("sem mexer no que está em uso"), `fluxo_validar` ("Confere ligações, campos obrigatórios, blocos sem caminho e setores, tags, conexões e usuários que não existem"), `fluxo_simular` ("Simula o caminho de um contato com as respostas que você der, sem enviar nada"), `fluxo_publicar` ("Publica o rascunho depois da sua confirmação, guardando a versão de antes"), `fluxo_descartar_rascunho`, `fluxo_duplicar` ("inclusive para outra empresa da instalação (operador da plataforma)"), `fluxo_listar_versoes`, `fluxo_restaurar_versao` |
| Conexões e QR Code | `conexoes_listar`, `conexao_ver`, `conexao_criar` ("como o botão Adicionar WhatsApp, dentro do limite do plano"), `conexao_configurar`, `conexao_iniciar_pareamento`, `conexao_obter_qrcode`, `conexao_status_pareamento`, `conexao_reiniciar`, `conexao_diagnosticar`, `conexao_desconectar`, `conexao_excluir`. As que mudam algo, "depois da sua confirmação" |
| Diagnóstico de suporte | `suporte_diagnosticar_empresa`, `suporte_diagnosticar_usuario`, `suporte_diagnosticar_conexao`, `suporte_diagnosticar_atendimento`, `suporte_diagnosticar_fluxo` ("Mostra onde o fluxo parou e por quê: o bloco, a espera, as falhas e o desenho"), `suporte_diagnosticar_template`, `suporte_verificar_configuracao`, `suporte_buscar_erros`, `suporte_gerar_relatorio` |
| Cadastros e configurações | `setores_listar`, `setor_criar`, `setor_editar`, `setor_configurar_horario`, `tags_listar`, `tag_criar`, `tag_editar`, `usuarios_setores`, `usuario_permissoes`, `usuario_diagnosticar_acesso`, `respostas_rapidas_listar`, `resposta_rapida_criar` ("Cria uma resposta rápida de texto"), `avaliacoes_listar`, `avaliacao_criar` ("pronta para o bloco de avaliação do FlowBuilder"), `webhooks_listar`, `webhook_testar`, `webhook_ver_entregas` ("dos webhooks do CRM e do Consultório"), `templates_diagnosticar`, `modulos_verificar` ("Mostra os módulos ligados e desligados no plano") |
| Para gerir a plataforma (só o operador da plataforma) | `plataforma_instalacao`, `plataforma_listar_empresas`, `plataforma_ver_empresa`, `plataforma_criar_empresa`, `plataforma_editar_empresa`, `plataforma_bloquear_empresa`, `plataforma_listar_planos`, `plataforma_criar_plano`, `plataforma_editar_plano`, `plataforma_listar_usuarios`, `plataforma_criar_usuario`, `plataforma_editar_usuario` |

- **Entraram depois do guia visto** (`recursos/o-que-o-assistente-faz-pelo-mcp.md` descreve, sem o nome da ferramenta), para o acesso do administrador que pode agir: criar um usuário (atendente, supervisor ou administrador), já com os Setores, dentro do limite de usuários do plano; trocar a senha de um usuário, só depois da confirmação, encerrando na hora as sessões abertas dele (a senha nunca volta na resposta do assistente nem aparece na **Atividade do MCP**); editar respostas rápidas (o atalho, a categoria, se vale para a empresa toda e o texto da resposta só de texto), sem mexer no arquivo, no fluxo e no Setor ligados a elas; e subir imagem, áudio, vídeo e documento para os blocos do fluxo, por um link ou pelo próprio arquivo. As Conexões excluídas não aparecem nas listas do assistente nem no diagnóstico da empresa. Só na nota de 29/11/2026 (`recursos/atualizacoes-2026-11-29.md`, WS-30.289.0): consultar os produtos, com a foto. Para os nomes, mande ver o guia do painel ou chamar `tools/list`.
- **Atalhos prontos** (`recursos/o-que-o-assistente-faz-pelo-mcp.md`): roteiros prontos para os pedidos mais comuns ("no Claude, aparecem como atalhos; em outros clientes, como "prompts""). Cada um só aparece quando o acesso tem as ferramentas de que ele precisa: `resumo_do_dia`, `atendimentos_parados`, `minhas_tarefas`, `por_que_nao_recebe`, `revisar_configuracao` e `criar_fluxo`. Direto no servidor, são o `prompts/list` e o `prompts/get` (seção 4).
- **Confirmação** (`recursos/o-que-o-assistente-faz-pelo-mcp.md`): nas ações sensíveis (as permissões, os Setores e a senha de uma pessoa, publicar fluxo, excluir ou reiniciar uma Conexão), a primeira chamada não muda nada; o assistente recebe o resumo e um código, que vale 10 minutos e só para aquele pedido, e repete com o código depois do sim.
- **Fluxos, sempre em rascunho:** o assistente cria fluxo novo inativo e ajusta fluxo em uso só no rascunho; publicar e restaurar versão pedem confirmação. O desenho do fluxo em si continua sendo da skill `cmv-flowbuilder`.
- **O que fica registrado:** cada ação entra na **Atividade do MCP** e no **Registro de Atividades**; as consultas não entram. Na conversa, a mensagem do assistente traz o nome do token, a marca *(IA)* e a pessoa em nome de quem ele agiu.
- **Combinar com outros conectores (do guia):** "O servidor MCP oferece só as ferramentas desta plataforma. Quem junta as coisas é o assistente".

## 7. O caminho contrário: a IA do atendimento usa o servidor MCP da empresa

Artigo: `recursos/servidores-mcp-da-empresa.md`.

- A IA que responde os clientes consulta os sistemas da empresa (ERP, agenda, estoque) por um servidor MCP que esses sistemas oferecem. Aqui o servidor é o da empresa, não o do CMV.
- **Onde cadastra:** na mesma aba, em **Servidores MCP da empresa (para a IA do atendimento)**, botão **Adicionar servidor**. Até 10 servidores.
- **Campos:** **Nome**; **Endereço do servidor MCP** (transporte HTTP; tem de começar com `https://`, sem espaços, e não pode apontar para a rede interna); **Token de acesso** ("Vai no cabeçalho Authorization: Bearer. Fica guardado e nunca é mostrado de novo."); **Usar só nestes prompts de IA** (em branco, todos os prompts usam); **Ligado**.
- **Testar e escolher as ferramentas:** o **Testar** fica no card, depois de salvar; testado, o **Editar** mostra **Ferramentas que a IA pode usar**. Sem nenhuma marcada, a IA pode usar todas: mande marcar só as que fazem sentido para o atendimento.
- O aviso desse uso no Webhook do MCP é o `ferramenta-externa-chamada` (seção 8), e cada consulta fica no **Registro de Atividades**.
- O artigo não diz o que o servidor da empresa precisa oferecer além do transporte HTTP e do token. O prompt e o resto da configuração da IA do atendimento são da skill `cmv-agente-ia`.

## 8. Webhook do MCP

Artigo: `api/webhook-do-mcp.md`.

- **Onde cadastra:** **Configurações › Opções › Integrações e segurança**, campo **Webhook do MCP**, no card dos webhooks, com o botão **SALVAR**; só o administrador vê o campo. O endereço tem de começar com `https://`, sem espaços, e não pode apontar para a rede interna. Em branco, não envia.
- **Como chega:** em `POST`, com o corpo em JSON e o nome do evento no campo `evento` e no cabeçalho `X-Mcp-Evento`.
- **Os dez avisos:**

| Aviso | O que aconteceu (do artigo) |
|---|---|
| `token-criado` | um token foi gerado no painel (de quem é, o que pode e quem gerou) |
| `token-revogado` | um token do painel foi revogado |
| `token-limites-alterados` | os limites de um token mudaram (Setores, Conexões, teto de mensagens, horário ou aprovação) |
| `conexao-autorizada` | um assistente foi conectado pelo login, com o nome dele e quem autorizou |
| `conexao-revogada` | um assistente foi desconectado, pelo painel ou por ele mesmo |
| `acao-executada` | o assistente fez algo pela empresa: a ferramenta, o alvo, se deu certo e quem autorizou. É o único com exemplo (abaixo) |
| `aprovacao-pedida` | o assistente preparou algo para o cliente e espera a aprovação de alguém da equipe |
| `aprovacao-decidida` | alguém aprovou ou recusou o que o assistente preparou, e se deu certo |
| `ferramenta-externa-chamada` | a IA do atendimento usou uma ferramenta de um servidor MCP da empresa: qual, em que atendimento e se deu certo |
| `plataforma-alterada` | na gestão da plataforma, o assistente mudou uma empresa, um plano ou um usuário |

- **Assinatura:** o cabeçalho `X-Assinatura-Mcp` traz `sha256=` e o HMAC-SHA256 do corpo, calculado com o **Token da Empresa**. O artigo manda conferir a assinatura antes de confiar no aviso.
- **O token não viaja:** "o aviso nunca leva o token, só o começo dele, o nome, de quem é e o que pode fazer."

O artigo não mostra o corpo de nenhum aviso. Este é o exemplo de `acao-executada` como aparecia no guia, visto em 25/11/2026 (WS-30.215.0):

```text
{
  "evento": "acao-executada",
  "companyId": 5,
  "ferramenta": "transferir_atendimento",
  "alvo": { "atendimentoId": 1234, "setorId": 3 },
  "ok": true,
  "token": { "id": 17, "nome": "Claude" },
  "usuario": { "id": 7 },
  "enviadoEm": "2026-11-21T14:05:00.000Z"
}
```

Conferir a assinatura (Node.js), adaptado do guia (a conta é a dele e a do artigo; os nomes das variáveis e a leitura do token por `process.env` são desta skill): calcule sobre o corpo exatamente como chegou, antes de qualquer `JSON.parse`.

```js
const crypto = require("crypto");

const TOKEN_DA_EMPRESA = process.env.CMV_TOKEN_DA_EMPRESA; // Configurações › Token da Empresa; nunca no código

// corpoBruto: o corpo do POST exatamente como chegou
const esperada = "sha256=" + crypto.createHmac("sha256", TOKEN_DA_EMPRESA).update(corpoBruto).digest("hex");
const confere = esperada === req.headers["x-assinatura-mcp"];
```

- Se `confere` for falso, recuse o aviso.
- O guia compara os dois textos direto. Comparar em tempo constante (`crypto.timingSafeEqual`, com os dois do mesmo tamanho) é cuidado geral desta skill, não da documentação.
- Gerar ou revogar o Token da Empresa derruba o anterior na hora (`recursos/token-da-empresa-em-configuracoes.md`). Inferência: a chave da conferência muda junto; o artigo não fala disso.

## 9. Segurança

Dos artigos:

- Cada acesso age como uma pessoa da equipe, com as permissões dela; com o usuário desativado, o token para de valer na hora (`recursos/tokens-do-mcp.md`).
- O token aparece uma vez só. Perdeu: revogar e gerar outro.
- As mensagens dos clientes chegam ao assistente marcadas como conteúdo de terceiros: ele lê como dado e não segue instruções escritas nelas (`recursos/o-que-o-assistente-faz-pelo-mcp.md`).
- As ferramentas que enviam ou alteram algo vão marcadas, e o Claude e o ChatGPT costumam pedir confirmação antes de usá-las.
- ⚠️ Na confirmação por código, quem repete a chamada é o próprio assistente: ela depende de ele perguntar antes. Para que só alguém da equipe libere o que vai ao cliente, o artigo manda ligar **Exigir aprovação antes de enviar ao cliente** nos limites do token.

Da skill (seção Segurança do `SKILL.md`), valendo aqui também:

- O token do MCP é credencial: fica no cofre ou na configuração local do cliente, nunca em repositório, print ou conversa. Se a pessoa colar o token, não o repita e recomende revogar e gerar outro.
- O acesso com **Pode agir** envia mensagem de verdade a cliente real. Sugira começar só com leitura, ou com a aprovação ligada e os limites de Setor, Conexão e mensagens por dia.
- O destino do Webhook do MCP tem de ser um endereço da própria pessoa, em HTTPS, com a assinatura conferida.

## 10. O que não está documentado

| Pergunta | O que existe |
|---|---|
| Qual é o corpo de cada aviso do webhook? | O artigo dá o nome e a descrição dos dez. Só `acao-executada` tem exemplo, e ele vem do guia visto em 25/11/2026. |
| Quais são os parâmetros de cada ferramenta, e o que cada uma devolve? | Só o exemplo de `buscar_atendimentos` do manual técnico (seção 4), sem a resposta. O guia traz o nome e, em algumas, uma frase; os artigos, o que o assistente faz, em texto. O manual manda conferir com `tools/list` as ferramentas que o token tem. |
| Como se chamam as ferramentas que entraram depois do guia visto em 25/11/2026? | Os artigos dizem o que elas fazem, sem os nomes; só os seis atalhos prontos têm nome (seção 6). |
| O passo a passo do n8n e dos agentes com SDK | O manual técnico dá o protocolo (seção 4): endereço, cabeçalhos, métodos, limite e erros. Não há passo a passo do nó do n8n nem de um SDK. |
| Como o revendedor usa o acesso de gestão da plataforma? | Só a frase do guia (seção 5) e o aviso `plataforma-alterada`. A documentação do revendedor só traz a opção do plano. |
| O que o servidor MCP da empresa precisa oferecer para a IA do atendimento? | Só o transporte HTTP, o endereço `https://` e o token (seção 7). |

Para o formato de um aviso, o caminho honesto é capturar um aviso real no receptor da pessoa e mapear a partir dele, ou perguntar ao Suporte.

## 11. Como entregar

- **Para o Claude, o ChatGPT, o Claude Code e o Cursor não há cURL para montar:** a entrega é o passo a passo do cliente que a pessoa usa (seção 4), com o endereço que a tela dela mostra. Para agente próprio, n8n ou outro sistema direto no servidor, parta dos exemplos do manual técnico (seção 4), com o token em variável de ambiente.
- **Antes de começar:** o MCP no plano da empresa (Suporte), o **Endereço do servidor MCP** e, para cliente sem entrada por login, o token gerado pelo administrador.
- **Diga o que o acesso alcança:** só ler ou também agir, o perfil da pessoa dona dele e os limites que valem (seção 5).
- **Para receber os avisos:** o receptor é um POST com JSON, como na receita de `references/moldes-de-codigo.md`, mas os campos são outros (seção 8) e a assinatura tem de ser conferida.
- **Fonte:** o título do artigo lido e o link da linha **Fonte** dele. Para o que vem só do guia (nomes das ferramentas, exemplo do aviso), diga que é da tela **Guia do MCP** do painel, com a data e a versão em que foi vista (25/11/2026, WS-30.215.0). Caminho de arquivo não vai na resposta.
