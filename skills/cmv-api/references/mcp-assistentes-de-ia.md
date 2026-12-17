# MCP (assistentes de IA): o servidor MCP e o Webhook do MCP

Use este arquivo quando o pedido é ligar o Claude, o ChatGPT, o Cursor, o n8n ou um agente próprio aos dados do atendimento, ou receber os avisos do **Webhook do MCP**.

- **A fonte são os artigos da Central**, da seção **MCP (assistentes de IA)**: `recursos/mcp-assistentes-de-ia.md` (apresentação), `recursos/visao-geral-mcp-assistentes-de-ia.md`, `recursos/permissoes-mcp-assistentes-de-ia.md`, `recursos/conectar-um-assistente-ao-mcp.md`, `recursos/tokens-do-mcp.md`, `recursos/limites-do-token-do-mcp.md`, `recursos/o-que-o-assistente-faz-pelo-mcp.md`, `recursos/atividade-do-mcp-e-aprovacoes.md`, `recursos/servidores-mcp-da-empresa.md`, `recursos/manual-tecnico-do-mcp.md` (para quem liga agente próprio, n8n ou outro sistema direto no servidor) e `api/webhook-do-mcp.md`. Abra o artigo do assunto antes de responder. Todos os caminhos são relativos a `references/docs/`.
- **"do servidor MCP, visto em 03/12/2026"** (`atendimento-mcp` 1.0.0, acesso de operador da instalação, administrador, com **Pode agir**): os nomes, as descrições e os parâmetros das ferramentas, lidos dos esquemas que o próprio servidor entrega (seção 6). **"teste de 02/12/2026"** marca o que foi observado numa chamada, pelo mesmo acesso. **"caso visto em 03/12/2026"** marca um diagnóstico tirado de um caso real de conexão, que nenhum artigo descreve (seção 4). A versão do painel nesses dias não foi anotada. **"visto em 07/12/2026"** marca as seis ferramentas de Instagram e de Campanhas, lidas do `tools/list` de outra instalação, por um acesso de empresa (não de operador da instalação) com **Pode agir**: só os esquemas, nenhuma chamada; a versão do painel dessa instalação não foi vista (seção 6). A lista muda com o perfil, com o **Pode agir**, com o plano e com a versão: a fonte viva é o `tools/list` do acesso da pessoa.
- **O que ainda vem só da tela Guia do MCP**, vista em 25/11/2026 na versão WS-30.215.0, só leitura, está marcado como "do guia": o agrupamento das ferramentas e os nomes das que este acesso não mostrou (seção 6), a frase do acesso de gestão da plataforma (seção 5) e o exemplo do aviso `acao-executada` (seção 8). Podem ter mudado com a versão: diga a data e mande conferir no guia do painel da pessoa (a versão instalada aparece no fim do menu do ícone do perfil). **Onde guia e servidor divergem, vale o servidor.**
- **não documentado** = nem os artigos, nem o servidor, nem o guia dizem (seção 10). Diga isso à pessoa; não invente o que uma ferramenta devolve nem formato de aviso.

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

- "O **MCP (assistentes de IA)** conecta o Claude, o ChatGPT ou um agente de IA próprio aos dados da empresa. O assistente consulta atendimentos, conversas, contatos e tarefas e, quando você permite, também age: responde clientes, transfere e encerra atendimentos, cria tarefas e monta fluxos em rascunho. Os módulos do plano da empresa podem acrescentar ferramentas próprias. Cada acesso age como uma pessoa da equipe, com as permissões dela." (`recursos/mcp-assistentes-de-ia.md`)
- **Onde fica:** **Configurações › Opções › Integrações e segurança**, seção **MCP (assistentes de IA)**. A seção só aparece com o filtro **Integrações e segurança** escolhido no topo das Opções, e só para o administrador. A nota de 02/12/2026 (`recursos/atualizacoes-2026-12-02.md`, WS-30.343.0) diz que as Opções voltaram a ter abas, com a busca **Pesquisar opção**, que leva direto à opção; o artigo ainda fala em filtro. Ela traz o **Endereço do servidor MCP**, o formulário **Gerar token**, a lista de acessos e os **Servidores MCP da empresa** (`recursos/visao-geral-mcp-assistentes-de-ia.md`, `recursos/permissoes-mcp-assistentes-de-ia.md`).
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
- **"O assistente diz que não está autorizado":** o acesso foi revogado na lista, o token está errado ou a conexão pelo login venceu. Conectar de novo pelo login, ou pedir um token novo ao administrador. Com token, confira também o bloco **Segurança** (seção 5, só na nota de 16/12/2026): a empresa pode aceitar só quem conecta com login, o token pode ter passado da validade, ou a chamada pode ter saído de um endereço de rede fora dos permitidos. O que o servidor responde nesses casos não está documentado.
- **No claude.ai, o login passa e o Claude avisa em seguida que a solicitação foi recusada** (caso visto em 03/12/2026): o acesso fica com 0 usos na lista de acessos do MCP. Causa: o campo de endereço do conector recebeu o comando inteiro do Claude Code (o endereço seguido de `--header "Authorization: Bearer …"`), e as chamadas foram para um caminho que não existe (401). Correção: remover o conector e cadastrar de novo só com o endereço terminado em `/mcp`; no claude.ai não se cola token, o acesso é pelo login. O token que foi parar no endereço deve ser revogado.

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
| 400 | -32700 | O corpo não é um JSON válido (*Parse error*), como um JSON cortado no meio: o pedido nem chega à ferramenta |
| 200 | -32602 | Ferramenta ou atalho que não existe para o acesso, ou argumento que falta num atalho (`prompts/get`) |
| 200 | `isError: true` | A ferramenta respondeu com erro e o motivo no texto, inclusive o argumento obrigatório que falta e o valor fora do que ela aceita: *"Pedido inválido — …"*, com o campo e o que vale |

O argumento que falta numa ferramenta não volta como -32602: volta com `isError: true`. O **Pedido inválido** cobre valor fora da lista, campo desconhecido, número acima do máximo, data que não existe (como `2026-02-30`) e `arguments` enviado como texto em vez de objeto; exemplos do artigo: *"Pedido inválido — filtros.status: open, pending, closed ou ativos."* e *"Pedido inválido — limite: no máximo 500."* O agente lê, corrige e tenta de novo.

Nem todo 403 é o `-32002`: no teste de 02/12/2026, um cliente HTTP comum chamando o endereço direto recebeu HTTP 403 do filtro que fica na frente do servidor (Cloudflare, erro 1010, "Access denied"), sem corpo JSON-RPC, antes de a chamada chegar ao MCP; isso não diz nada sobre o plano, e o caminho é o Suporte.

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

O artigo não mostra a resposta de nenhuma dessas chamadas: mostre a resposta crua e não invente campos. Os argumentos de cada ferramenta saem do `tools/list` (seção 6).

## 5. O que cada acesso alcança, o token e os limites

**Ler ou também agir.** Nas palavras da tela: "Sem "Pode agir", o token só lê: atendimentos, conversas, contatos, tarefas, oportunidades e reservas. Com "Pode agir", ele também responde clientes e cuida dos cadastros." Na lista de acessos, a coluna **Pode** mostra **Ler** ou **Ler · Agir** (`recursos/visao-geral-mcp-assistentes-de-ia.md`, `recursos/tokens-do-mcp.md`).

**O perfil da pessoa vale sempre** (`recursos/permissoes-mcp-assistentes-de-ia.md`):

- Cada acesso age como o usuário dono dele: o do administrador alcança os atendimentos da empresa; o do atendente, só os dele. Fora disso, o assistente recebe "Atendimento não encontrado, ou fora do que o usuário deste token enxerga."
- O perfil também decide as ferramentas. O assistente do administrador tem todas; o do administrador que pode agir também muda cadastros, Setores, fluxos e Conexões (`recursos/mcp-assistentes-de-ia.md`). O do supervisor não cria nem mexe em Conexões, não monta nem desativa fluxos e não altera Setores, tags, respostas rápidas, os usuários nem as permissões da equipe; a mudança de cadastro pedida por ele é recusada com "Só o administrador muda os cadastros." O do atendente, além disso, não consulta Conexões, fluxos, Setores, tags nem webhooks; com **Acesso Limitado**, fica com menos ferramentas de consulta ainda.
- As **Automações do Instagram** e o **Mail Marketing** (este só para ler, com o módulo no plano) são do assistente do administrador e do supervisor. O do atendente não recebe essas ferramentas; chamada pelo nome, a das automações é recusada com "As Automações do Instagram são do administrador e do supervisor (como na tela)."
- O acesso que só lê não envia nem altera nada, qualquer que seja o perfil. A ação pedida com ele é recusada com "Este token só lê. Para agir, o administrador gera um token com a opção "Pode agir"."
- Ao conectar, o assistente recebe instruções que seguem o acesso: o que só lê é avisado de que só consulta, e as ações não aparecem para ele; o que pode agir é avisado de que também responde clientes e cuida dos cadastros.

**Gestão da plataforma (do guia).** "Só para o operador da plataforma: gere as empresas (plano, vencimento, bloqueio), os planos (com a liberação dos módulos) e os usuários de todas as empresas desta instalação." O guia fala em "operador da plataforma"; não usa os nomes revendedor nem Super Admin, que são os desta skill para quem administra a instância. Nos artigos, só o aviso `plataforma-alterada` do webhook cita essa gestão. Do servidor MCP, visto em 03/12/2026: são as doze `plataforma_*` (seção 6), mais o parâmetro `empresaId` das `suporte_*` e de `fluxo_duplicar`, que os esquemas marcam como "só para o operador da plataforma"; as instruções do servidor falam em "o operador desta instalação".

**Token** (`recursos/tokens-do-mcp.md`):

- Só o administrador gera, sempre para um usuário da equipe, no formulário **Gerar token**: **Nome do token**, **Usuário**, **Pode agir** e **Definir limites para este token**.
- Aparece uma vez só: "Copie agora: por segurança, o token não aparece de novo. Se perder, revogue e gere outro." Depois do **Já copiei**, a lista mostra só o começo dele.
- **Revogar** corta o acesso na hora e não tem volta; o mesmo botão revoga o assistente conectado pelo login. Usuário desativado: o token para de valer na hora.
- A empresa pode ter até 50 tokens ativos.
- Vai no cabeçalho `Authorization`, como `Bearer` e o token. O manual técnico escreve `Authorization: Bearer mcp_…`; os exemplos, `Bearer SEU_TOKEN` (`recursos/manual-tecnico-do-mcp.md`, `recursos/conectar-um-assistente-ao-mcp.md`).
- **Não é token de API.** O token do MCP não é o Token da Conexão nem o Token da Empresa, e nenhum artigo diz que um sirva no lugar do outro.

**Segurança do acesso (só na nota de 16/12/2026, `recursos/atualizacoes-2026-12-16.md`, WS-30.551.0; nenhum artigo do MCP traz o bloco):** em **Configurações › Opções › Integrações e segurança › MCP**, o bloco **Segurança** é só do administrador e começa todo desligado.

- **Só aceitar o MCP conectado com login:** ligado, os tokens param de valer, e a lista mostra que estão sem efeito. Desligado, eles voltam a valer. Pelos artigos, Cursor, VS Code, n8n e agentes próprios entram por token: com a opção ligada, param.
- **Validade máxima dos tokens novos:** de 30 a 365 dias, ou sem máximo. O token novo nasce com o máximo, e os antigos não mudam.
- **Validade** e **Endereços de rede permitidos**, em cada token: um IP ou uma faixa por linha. De outro endereço, o token não vale.
- **Avisar quando um token for usado de um endereço novo:** a opção que liga esse aviso.
- **Não documentado:** o que o servidor responde ao token recusado por esses motivos (código HTTP e erro), por onde sai o aviso do endereço novo (o Webhook do MCP continua com os mesmos dez avisos) e como escrever a faixa de endereços.

**Limites do acesso** (`recursos/limites-do-token-do-mcp.md`), no botão **Limites** da lista ou ao gerar o token; valem também para quem conectou pelo login:

| Limite | O que faz |
|---|---|
| **Só nestes setores** e **Só nestas conexões** | O assistente só vê e age nos atendimentos escolhidos. Com os dois preenchidos, valem juntos: o atendimento precisa estar num dos Setores e numa das Conexões. Atendimento sem Setor fica de fora sempre que houver Setor escolhido. Com Conexões escolhidas, ele também só vê, simula, cria, muda, liga e exclui automações do Instagram nessas contas; fora delas, recebe "Esta conta do Instagram está fora das conexões que este token pode usar." Só os Setores, sem Conexão, não limitam as automações (`recursos/tokens-do-mcp.md`, `recursos/o-que-o-assistente-faz-pelo-mcp.md`) |
| **Mensagens ao cliente por dia** | Teto de 1 a 100.000; conta mensagens, templates e agendamentos. A nota interna não conta. Atingido o teto, o pedido seguinte é recusado |
| **Só funciona em dias e horários definidos** | No fuso da empresa. Fora da janela, o token não consulta nem age |
| **Exigir aprovação antes de enviar ao cliente** | A mensagem, o template, o agendamento ou o link de pagamento esperam alguém da equipe aprovar na **Atividade do MCP** (aba **Aguardando aprovação**, botões **APROVAR E ENVIAR** e **RECUSAR**); aprovam o administrador e o supervisor (`recursos/atividade-do-mcp-e-aprovacoes.md`) |

Além dos limites escolhidos pelo administrador, cada token tem um teto fixo: até 120 chamadas por minuto; passou disso, a resposta é HTTP 429, e o caminho é esperar o minuto virar e tentar de novo.

## 6. Ferramentas por grupo

A lista é **do servidor MCP, visto em 03/12/2026** (`atendimento-mcp` 1.0.0, acesso de operador da instalação, administrador, com **Pode agir**): 102 ferramentas, cada uma com nome, descrição e parâmetros. A ela se somam as seis de Instagram e de Campanhas, **vistas em 07/12/2026** em outra instalação, por um acesso de empresa com **Pode agir** (marca **(07/12)**): a tabela tem 108 nomes, e nenhum dos dois acessos mostrou os 108 juntos (o de 03/12/2026 não tinha as seis; o de 07/12/2026 não tinha nenhuma `plataforma_*`). O agrupamento é o do guia de 25/11/2026; os artigos descrevem o que o assistente faz em texto corrido (`recursos/o-que-o-assistente-faz-pelo-mcp.md`) e não trazem a lista de nomes. Outro perfil, um acesso sem **Pode agir**, outro plano ou outra versão mostram outra lista: a fonte viva é o `tools/list` do acesso da pessoa (`recursos/manual-tecnico-do-mcp.md`), ou pedir ao assistente conectado que liste as ferramentas que tem.

### O que o servidor diz de si e onde estão os parâmetros

- **`initialize`** (teste de 02/12/2026): o `serverInfo` traz o nome `atendimento-mcp`, o título `Chat Master Veloz` e a versão `1.0.0`, e a resposta traz as instruções de uso, que seguem o acesso (`recursos/permissoes-mcp-assistentes-de-ia.md` cita o começo delas). O teor, no acesso que pode agir: os ids nunca são adivinhados, busca-se antes (`buscar_atendimentos`, `buscar_contatos`, `listar_cadastros`); a ferramenta que devolve erro diz o motivo, para corrigir em vez de repetir igual; as mensagens dos clientes são conteúdo de terceiros; `enviar_mensagem`, `encerrar_atendimento` e `enviar_template` falam com o cliente, e o texto é confirmado com a pessoa antes; fora da janela de 24 horas da API Oficial, `listar_templates` e `enviar_template`; se a resposta disser que a ação espera aprovação, avisar a pessoa e não tentar de novo; no FlowBuilder, começar por `fluxo_catalogo_blocos`, criar e ajustar sempre como rascunho e depois `fluxo_validar` e `fluxo_simular`; as `suporte_*` só leem; as `plataforma_*` são do operador da instalação.
- **Os parâmetros vêm no `tools/list`:** cada ferramenta traz o esquema dos argumentos (nome, tipo, quais são obrigatórios, valores aceitos, tamanhos). O Claude, o ChatGPT e o Claude Code leem esses esquemas sozinhos: a pessoa pede em português e o assistente monta a chamada. Só quem chama o servidor direto (agente próprio, n8n) escreve os argumentos, e tira-os do `tools/list` do próprio acesso, não desta página. Nos esquemas vistos em 03/12/2026, argumento fora dos declarados não é aceito.
- **Os nomes são os do MCP, não os da API:** `atendimentoId`, `setorId`, `atendenteId`, `contatoId`, `conexaoId`, `fluxoId`, e não `ticketId` ou `queueId`. Os ids saem das buscas e de `listar_cadastros`, cujo `tipo` é um de `setores`, `atendentes`, `tags`, `funis`, `ofertas` ou `conexoes`.

Argumentos de quatro das mais usadas, tirados dos esquemas, com valores de exemplo (vão em `params.arguments` do `tools/call`, seção 4):

```text
buscar_atendimentos   {"filtros":{"status":"ativos","ultimosDias":7},"agruparPor":"setor"}
ler_conversa          {"atendimentoId":1234,"limite":50}
enviar_mensagem       {"atendimentoId":1234,"texto":"Bom dia! Seu pedido já saiu para entrega."}
listar_cadastros      {"tipo":"setores"}
```

- `buscar_atendimentos`: em `filtros`, o `status` é `open` (em atendimento), `pending` (aguardando), `closed` (encerrado) ou `ativos`; o período vai em `dia`, `semana`, `mes`, `ultimosDias` ou `de` e `ate`; há também `setorId`, `atendenteId`, `conexaoId` e `busca`. Com `agruparPor`, conta em vez de listar; sem ele, devolve até `limite` linhas (padrão 100, máximo 500).
- `ler_conversa`: as últimas `limite` mensagens (padrão 50, máximo 200). `enviar_mensagem`: `texto` de até 4.000 caracteres; o atendimento encerrado não recebe (reabrir antes).

### A lista

Marcas: **(código)** = pede confirmação por código (tem o parâmetro `confirmacao`); **(operador)** = só do operador da instalação; **(07/12)** = visto em 07/12/2026, em outra instalação, por um acesso de empresa com **Pode agir**, só os esquemas. As linhas sem **(07/12)** são do acesso de operador de 03/12/2026.

| Grupo | Ferramentas |
|---|---|
| Para ler | `buscar_atendimentos` (lista ou conta os atendimentos que o usuário enxerga); `ler_conversa` (as mensagens de um atendimento, só o que o cliente também vê, sem as notas internas); `buscar_contatos` (lista ou conta os contatos; exige acesso aos contatos); `buscar_tarefas` (lista ou conta as tarefas); `buscar_oportunidades` (lista ou conta as oportunidades do CRM); `listar_cadastros` (os ids e os nomes de que as ações precisam); `ver_indicadores` (os números do Dashboard num período, geral, por atendente ou por Setor) |
| Para agir | `enviar_mensagem` (texto ao cliente, pelo canal do atendimento, assinado como do assistente); `nota_interna` (só a equipe vê); `transferir_atendimento` (para um Setor e, se quiser, um atendente; sem atendente, fica aguardando no Setor); `encerrar_atendimento` (com ou sem a despedida; se a empresa a exige, ela sai); `reabrir_atendimento` (o encerrado, no mesmo Setor e na mesma Conexão); `etiquetar_atendimento` (põe e tira tags, pelo nome ou pelo id); `criar_contato` (número já cadastrado devolve o contato existente); `editar_contato` (nome, e-mail, cidade ou estado); `criar_tarefa` (com prazo, prioridade e responsável opcionais); `comentar_tarefa` (as @menções avisam quem foi mencionado); `concluir_tarefa` (marca como concluída); `criar_oportunidade` (na etapa escolhida do funil); `mover_oportunidade` (a etapa de ganho ou perda fecha a oportunidade); `listar_templates` (os aprovados da Conexão do atendimento, com o texto e as variáveis); `enviar_template` (template aprovado, com as variáveis; os de cabeçalho com imagem, vídeo ou documento são enviados pela tela); `agendar_mensagem` (texto para uma data e hora, por atendimento ou por contato e Conexão) |
| Consultório, Projetos e chat interno | `consultorio_cadastros` (os profissionais e os serviços, com os ids); `consultorio_buscar_pacientes` (só o cadastro; o prontuário não sai); `consultorio_agenda` (as consultas de um período de até 42 dias); `consultorio_horarios_livres` (de um profissional num dia); `consultorio_marcar` (marca a consulta, conferindo grade, bloqueios e choques); `consultorio_mudar_situacao` (os avisos da empresa ao paciente valem); `projetos_buscar` (os projetos que o usuário vê); `projetos_criar` (com as etapas padrão ou as do modelo); `projetos_atualizar` (situação, prazo, responsável, nome ou descrição); `projetos_comentar` (a equipe é avisada); `chat_interno_conversas` (as conversas de que o usuário participa); `chat_interno_enviar` (mensagem em nome do usuário do token) |
| FlowBuilder (fluxos) | `fluxos_listar` (nome, ativo, rascunho esperando publicação e onde cada um está ligado); `fluxo_ler` (o desenho do rascunho ou do publicado, com chaves e senhas mascaradas); `fluxo_catalogo_blocos` (os tipos de bloco; com `tipo`, os campos, as saídas e um exemplo); `fluxo_criar_rascunho` (fluxo novo, inativo; devolve a validação); `fluxo_ajustar_rascunho` (muda só o rascunho, por operações ou com o desenho inteiro); `fluxo_validar` (confere o início, as ligações, os blocos sem caminho, os campos obrigatórios e os cadastros apontados); `fluxo_simular` (percorre o fluxo com as respostas dadas, sem enviar nada); `fluxo_enviar_midia` (sobe imagem, áudio, vídeo ou documento de até 16 MB, por link ou em base64); `fluxo_publicar` **(código)** (põe o rascunho em uso, guarda a versão de antes e ativa o fluxo; recusa se a validação tem erro); `fluxo_descartar_rascunho` (apaga o rascunho de um fluxo publicado); `fluxo_duplicar` (copia como fluxo novo e inativo; com `empresaId`, para outra empresa da instalação **(operador)**); `fluxo_listar_versoes` (as versões guardadas); `fluxo_restaurar_versao` **(código)** (volta o fluxo em uso para uma versão guardada) |
| Conexões e QR Code | `conexoes_listar` (as Conexões da empresa, sem sessão, token ou chave); `conexao_ver` (status, número, Setores e mensagens de uma Conexão); `conexao_criar` (WhatsApp por QR Code, dentro do limite do plano); `conexao_configurar` (nome, Setores, padrão e mensagens; só o que vier muda); `conexao_iniciar_pareamento` **(código)** (gera o QR Code da Conexão desconectada); `conexao_obter_qrcode` (o QR Code atual, como imagem, com a validade); `conexao_status_pareamento` (acompanha até conectar); `conexao_reiniciar` **(código)** (reconecta com a sessão que já tem); `conexao_diagnosticar` (se recebe e envia, com hipótese e recomendação); `conexao_desconectar` **(código)** (sai da sessão; os atendimentos continuam); `conexao_excluir` **(código)** (não tem volta) |
| Diagnóstico de suporte (só leem) | `suporte_diagnosticar_empresa` (por que a empresa não recebe mensagens); `suporte_diagnosticar_usuario` (por que alguém não vê um Setor); `suporte_diagnosticar_conexao` (se a Conexão recebe e envia); `suporte_diagnosticar_atendimento` (por que o atendimento não apareceu para o operador); `suporte_diagnosticar_fluxo` (em que bloco o fluxo parou e por quê); `suporte_diagnosticar_template` (por que o template não foi enviado); `suporte_verificar_configuracao` (a lista de verificação da empresa); `suporte_buscar_erros` (os erros registrados, dos últimos 30 dias no máximo); `suporte_gerar_relatorio` (o texto para colar num chamado). Todas aceitam `empresaId`, para diagnosticar outra empresa **(operador)** |
| Cadastros e configurações | `setores_listar` (com o horário, o fluxo ligado e quem está em cada um); `setor_criar` (como a tela de Setores); `setor_editar` (nome, cor, saudação ou mensagem fora do expediente); `setor_configurar_horario` (o horário por dia da semana; ⚠️ o dia que não vier fica fechado); `tags_listar` (nome, cor, Kanban e se conta como venda); `tag_criar` (como a tela de Tags); `tag_editar` (nome, cor ou Kanban); `usuarios_setores` (mostra os Setores do usuário; associar ou tirar pede **(código)**); `usuario_permissoes` (mostra o perfil e as permissões; alterar pede **(código)**); `usuario_criar` (atendente, supervisor ou administrador, com os Setores, dentro do limite do plano); `usuario_trocar_senha` **(código)** (encerra as sessões abertas do usuário); `usuario_diagnosticar_acesso` (o mesmo de `suporte_diagnosticar_usuario`); `respostas_rapidas_listar` (atalho, texto, categoria e Setor); `resposta_rapida_criar` (de texto, para a empresa toda ou só para quem cria); `resposta_rapida_editar` (atalho, mensagem, categoria ou alcance); `avaliacoes_listar` (as pesquisas de avaliação, com o id); `avaliacao_criar` (devolve o id para o bloco de avaliação do FlowBuilder); `webhooks_listar` (os das Conexões, dos Setores e do MCP, só com o domínio de destino); `webhook_testar` (manda um aviso de teste, evento `teste`, e diz se o destino respondeu); `webhook_ver_entregas` (as últimas entregas guardadas, do CRM e do Consultório); `templates_diagnosticar` (o mesmo de `suporte_diagnosticar_template`); `modulos_verificar` (os módulos ligados e desligados no plano) |
| Para gerir a plataforma **(operador)** | `plataforma_instalacao` (o nome e o endereço da instalação e quantas empresas ela tem); `plataforma_listar_empresas` (plano, situação, vencimento e usuários de cada uma); `plataforma_ver_empresa` (o cadastro de uma empresa); `plataforma_criar_empresa` (com o plano e o administrador; a senha é gerada e não volta); `plataforma_editar_empresa` (plano, vencimento, recorrência ou cadastro); `plataforma_bloquear_empresa` (bloqueia ou libera); `plataforma_listar_planos` (valor, limites e módulos); `plataforma_criar_plano` (valor, limites e módulos); `plataforma_editar_plano` (vale para todas as empresas do plano); `plataforma_listar_usuarios` (os de uma empresa); `plataforma_criar_usuario` (numa empresa, dentro do limite do plano); `plataforma_editar_usuario` (nome, e-mail, perfil, desativar ou reativar) |
| Campanhas (só leem) **(07/12)** | `campanhas_listar` (as campanhas da empresa, as mais recentes primeiro, com a situação, a Conexão e quando foram ou serão disparadas; `busca` acha pelo nome); `campanha_ver_envios` (os envios da campanha `campanhaId`, 20 por página: o número, quando foi entregue e o que aconteceu; `situacao` filtra entre `delivered`, `notDelivered`, `repeated` e `offline`) |
| Instagram **(07/12)** | `instagram_contas` (lê: as contas conectadas, com o id que vai em `conta`, o nome da conexão e se está pronta para publicar); `instagram_publicacoes` (lê: as publicações feitas pela plataforma, com a situação, `rascunho`, `agendada`, `publicando`, `publicada` ou `falhou`, o link do post e o motivo da falha; filtra por `conta` e `situacao`); `instagram_ver_publicacao` (lê: a publicação `id`, com a situação e, depois de publicada, o link em `permalink`, ou o motivo da falha); `instagram_publicar` (**age**: publica no Instagram da empresa na hora ou agenda; obrigatórios `conta`, `tipo` (`post` com 1 imagem, `carrossel` com 2 a 10 imagens ou vídeos, `reels` com 1 vídeo, `story` com 1 imagem ou vídeo e sem legenda) e `midias`, os endereços https públicos de onde a Meta baixa o arquivo (JPG/PNG; vídeo MP4/MOV); `legenda` até 2.200 caracteres e 30 hashtags; com `agendarPara`, sai sozinha na data; sem ela, publica agora e espera até ~45 s pelo `permalink`) |

- **Do guia de 25/11/2026 e fora deste acesso:** `buscar_reservas`, `criar_reserva`, `mudar_situacao_da_reserva`, `pdv_buscar_pedidos`, `pdv_ver_pedido` e `pdv_gerar_link_de_pagamento`. As instruções do servidor ainda citam `buscar_reservas` e as do PDV, com duas que o guia não tinha: `pdv_buscar_produtos` e `pdv_enviar_produto` (manda o produto com a foto ao cliente), que são a consulta dos produtos anunciada na nota de 29/11/2026 (`recursos/atualizacoes-2026-11-29.md`, WS-30.289.0). As mesmas instruções dizem "Módulos (só os que a empresa tem no plano)", e a descrição de `modulos_verificar` põe as reservas entre os módulos do plano. Inferência: a ferramenta de um módulo só aparece quando a empresa do acesso tem o módulo no plano. Os parâmetros dessas oito não foram vistos.
- **Instagram e Campanhas, vistas em 07/12/2026 em outro acesso** (marca **(07/12)** na tabela): anunciadas na nota de 05/12/2026 (`recursos/atualizacoes-2026-12-05.md`, WS-30.383.0), que não dá o nome de nenhuma e chama as de campanha de **Envios**. Os nomes, as descrições e os parâmetros são do `tools/list` de outra instalação, por um acesso de empresa (a lista não trazia nenhuma `plataforma_*`) com **Pode agir**. Só os esquemas foram lidos, nenhuma foi chamada: o comportamento real, as mensagens de erro e os limites são só os da descrição. A lista de 03/12/2026, do acesso de operador, não as tinha, e elas não foram procuradas nele de novo; também não se sabe se dependem de módulo no plano. As instruções desse servidor acrescentam: "nas Campanhas, campanhas_listar e campanha_ver_envios só leem; no Instagram, instagram_contas dá a conta; instagram_publicar publica na hora ou agenda (agendarPara) com a mídia por endereço https público — confirme a legenda e a mídia antes; o link do post vem no permalink (instagram_ver_publicacao depois, se o vídeo demorar)." O artigo (`recursos/o-que-o-assistente-faz-pelo-mcp.md`) não as cita: do Instagram, fala só das **Automações**, e das campanhas, só as do **Mail Marketing**; o resto cabe no que ele diz das ferramentas que os módulos do plano acrescentam. Publicar no Instagram pela API tem artigos próprios (seção 3 de `references/mapa-da-api.md`).
- **Descritas no artigo, não vistas no servidor** (`recursos/o-que-o-assistente-faz-pelo-mcp.md`; anunciadas nas notas de 08/12/2026, `recursos/atualizacoes-2026-12-08.md`, WS-30.425.0, e de 09/12/2026, `recursos/atualizacoes-2026-12-09.md`, WS-30.440.0): os atendimentos encerrados por atendente ou por Setor (contam o atendente que estava com o atendimento e o Setor em que ele estava ao encerrar, não quem clicou; o período conta pela abertura ou pelo encerramento; cada atendimento vem com quando encerrou, os minutos até a primeira resposta e até resolver e a nota da avaliação); criar e editar um Setor já com as palavras-chave (até 50; na edição, a lista substitui a anterior) e o fluxo, que passa a atender na hora, sem confirmação, desde que esteja ativo; **excluir um Setor** e **desativar um fluxo**, os dois com confirmação, e o resumo da exclusão aponta a Conexão que ficaria sem Setor; reativar o fluxo desativado publicando-o (sem rascunho, com o desenho de agora, também com confirmação); as **Automações do Instagram** (consultar os posts e as automações, simular um comentário sem enviar nada, criar e editar, que nascem desligadas, e ligar e excluir, com confirmação); o **Mail Marketing**, só para ler (campanhas, listas, retornos e a configuração, sem a senha do SMTP nem a chave do provedor); e as ferramentas que os módulos do plano acrescentam, agrupadas no **Guia do MCP**, em **As ferramentas**. O acesso de 03/12/2026 não tinha ferramenta de excluir Setor, de desativar fluxo, de automação do Instagram nem de Mail Marketing: os nomes e os parâmetros delas não foram vistos. A nota de 12/12/2026 (`recursos/atualizacoes-2026-12-12.md`, WS-30.488.0) diz que o assistente desativa e reativa um fluxo sem tirá-lo do Setor. O artigo detalha: desativar pelo assistente tem o efeito do **Desativar** do **FlowBuilder Nativo**, o fluxo continua ligado aos Setores, e o Setor atende como **Sem fluxo** enquanto ele está desativado; reativado (pelo assistente, publicando, ou pelo **Ativar** do **FlowBuilder Nativo**), ele volta a rodar nos mesmos Setores, sem ligar de novo.
- **Entraram depois do guia:** `usuario_criar`, `usuario_trocar_senha`, `resposta_rapida_editar` e `fluxo_enviar_midia`. Do artigo (`recursos/o-que-o-assistente-faz-pelo-mcp.md`): são do acesso do administrador que pode agir; a senha nunca volta na resposta do assistente nem aparece na **Atividade do MCP**; editar a resposta rápida não mexe no arquivo, no fluxo e no Setor ligados a ela; e as Conexões excluídas não aparecem nas listas do assistente nem no diagnóstico da empresa.
- **Atalhos prontos** (`recursos/o-que-o-assistente-faz-pelo-mcp.md`): roteiros prontos para os pedidos mais comuns ("no Claude, aparecem como atalhos; em outros clientes, como "prompts""). Cada um só aparece quando o acesso tem as ferramentas de que ele precisa: `resumo_do_dia`, `atendimentos_parados`, `minhas_tarefas`, `por_que_nao_recebe`, `revisar_configuracao` e `criar_fluxo`. Direto no servidor, são o `prompts/list` e o `prompts/get` (seção 4).
- **Confirmação por código:** no acesso de 03/12/2026, nove ferramentas têm o parâmetro `confirmacao` (nenhuma das seis vistas em 07/12/2026 o tem): `fluxo_publicar`, `fluxo_restaurar_versao`, `conexao_iniciar_pareamento`, `conexao_reiniciar`, `conexao_desconectar`, `conexao_excluir`, `usuario_trocar_senha` e, quando mudam algo, `usuario_permissoes` (com `alterar`) e `usuarios_setores` (com `adicionar` ou `remover`). Como os esquemas descrevem: a primeira chamada vai sem `confirmacao`, não aplica nada e devolve o resumo e um código; o assistente mostra o resumo à pessoa e, só depois do sim, repete a chamada com os MESMOS argumentos e o código (na troca de senha, com a mesma senha). O artigo (`recursos/o-que-o-assistente-faz-pelo-mcp.md`) diz o mesmo e acrescenta que o código vale 10 minutos e só para aquele pedido. As ações que ele lista com confirmação são as dessas nove e mais três que esse acesso não tinha: desativar um fluxo, excluir um Setor e, nas automações do Instagram, ligar e excluir. Na **Atividade do MCP**, o primeiro pedido dessas ações não entra: a linha aparece quando a ação é confirmada e feita (`recursos/atividade-do-mcp-e-aprovacoes.md`).
- **Sem código:** as instruções do servidor mandam confirmar o texto com a pessoa antes de `enviar_mensagem`, `encerrar_atendimento` e `enviar_template`, confirmar antes de criar, editar ou bloquear pelas `plataforma_*` e, nas instruções vistas em 07/12/2026, confirmar a legenda e a mídia antes de `instagram_publicar`, que publica no Instagram da empresa, mas nenhuma delas, nem `agendar_mensagem`, tem `confirmacao`: aí tudo depende de o assistente perguntar. Para o que vai ao cliente, a trava que não depende dele é **Exigir aprovação antes de enviar ao cliente** (seção 5); o artigo dela (`recursos/limites-do-token-do-mcp.md`) cita a mensagem, o template, o agendamento e o link de pagamento, não a publicação no Instagram.
- **Fluxos, sempre em rascunho:** o assistente cria fluxo novo inativo e ajusta fluxo em uso só no rascunho; publicar e restaurar versão pedem confirmação por código. Na lista não há ferramenta que exclua um fluxo. O passo a passo de criar fluxo pelo MCP, com o formato do desenho e a tabela de blocos, fica na skill `cmv-flowbuilder`, arquivo `cmv-flowbuilder/references/mcp-fluxos.md`.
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
- ⚠️ Na confirmação por código, quem repete a chamada é o próprio assistente: ela depende de ele perguntar antes. Para que alguém da equipe libere cada envio do assistente ao cliente, o artigo manda ligar **Exigir aprovação antes de enviar ao cliente** nos limites do token.
- Ligar um fluxo a um Setor, pelo acesso do administrador que pode agir, vale na hora, sem confirmação: o artigo manda pedir ao assistente que mostre a mudança antes de fazer.

Da skill (seção Segurança do `SKILL.md`), valendo aqui também:

- O token do MCP é credencial: fica no cofre ou na configuração local do cliente, nunca em repositório, print ou conversa. Se a pessoa colar o token, não o repita e recomende revogar e gerar outro.
- O acesso com **Pode agir** envia mensagem de verdade a cliente real e, onde tiver `instagram_publicar`, publica no Instagram da empresa: confirme a legenda e a mídia com a pessoa antes (seção 6). Sugira começar só com leitura, ou com a aprovação ligada e os limites de Setor, Conexão e mensagens por dia.
- O acesso do operador da instalação alcança todas as empresas, e as `plataforma_*` que criam, editam e bloqueiam não pedem código (seção 6): só para quem administra a instância, e com cada mudança confirmada com a pessoa antes.
- O destino do Webhook do MCP tem de ser um endereço da própria pessoa, em HTTPS, com a assinatura conferida.

## 10. O que não está documentado

| Pergunta | O que existe |
|---|---|
| Qual é o corpo de cada aviso do webhook? | O artigo dá o nome e a descrição dos dez. Só `acao-executada` tem exemplo, e ele vem do guia visto em 25/11/2026. |
| O que cada ferramenta devolve? | Os parâmetros deixaram de ser pergunta: vêm no `tools/list` (seção 6). A resposta, não: o manual técnico não mostra nenhuma, e a descrição de algumas ferramentas só diz em palavras o que volta ("devolve a validação", "devolve o id"), sem o formato. As únicas respostas observadas são as das ferramentas de fluxo do teste de 02/12/2026, descritas em `cmv-flowbuilder/references/mcp-fluxos.md`. Mostre a resposta crua. |
| Quais são os nomes e os parâmetros das ferramentas de excluir Setor, desativar fluxo, Automações do Instagram e Mail Marketing? | Não foram vistos: o artigo as descreve em texto (seção 6), e o acesso de 03/12/2026 não as tinha. Vale o `tools/list` do acesso da pessoa. |
| Quais são os parâmetros das ferramentas de PDV e de reservas? | Não foram vistos: o acesso de 03/12/2026 não as mostrou. Há só os nomes, do guia e das instruções do servidor (seção 6). As de Instagram e de Campanhas já foram vistas, em 07/12/2026, por outro acesso (seção 6), mas só os esquemas: nenhuma foi chamada. |
| Qual lista de ferramentas tem o supervisor, o atendente ou o acesso que só lê? | Os artigos dizem em texto o que cada perfil perde (seção 5); a lista vista inteira é a de um acesso só, de operador e administrador com **Pode agir** (03/12/2026). Do acesso de empresa com **Pode agir** visto em 07/12/2026, a skill registra só as seis de Instagram e de Campanhas. Vale o `tools/list` do acesso da pessoa. |
| O passo a passo do n8n e dos agentes com SDK | O manual técnico dá o protocolo (seção 4): endereço, cabeçalhos, métodos, limite e erros. Não há passo a passo do nó do n8n nem de um SDK. |
| Como o revendedor usa o acesso de gestão da plataforma? | A frase do guia (seção 5), o aviso `plataforma-alterada` e, do servidor, as doze `plataforma_*` com os parâmetros delas (seção 6). Como um acesso vira o do operador da instalação, nenhuma das fontes diz. A documentação do revendedor só traz a opção do plano (`revendedor/recursos/configuracoes-planos.md`, `revendedor/recursos/como-habilitar-mcp-assistentes-de-ia.md`, que diz que o resto é do administrador da empresa). |
| O que o servidor responde ao token recusado pelo bloco **Segurança** (só login, validade vencida, endereço de rede fora da lista)? | Nada: o bloco só está na nota de 16/12/2026 (seção 5), sem código de erro. A tabela de erros do manual técnico (seção 4) não cita esses casos. |
| O que o servidor MCP da empresa precisa oferecer para a IA do atendimento? | Só o transporte HTTP, o endereço `https://` e o token (seção 7). |

Para o formato de um aviso, o caminho honesto é capturar um aviso real no receptor da pessoa e mapear a partir dele, ou perguntar ao Suporte.

## 11. Como entregar

- **Para o Claude, o ChatGPT, o Claude Code e o Cursor não há cURL para montar nem argumento para escrever:** a entrega é o passo a passo do cliente que a pessoa usa (seção 4), com o endereço que a tela dela mostra; o cliente lê sozinho os esquemas das ferramentas. Para agente próprio, n8n ou outro sistema direto no servidor, parta dos exemplos do manual técnico (seção 4), com o token em variável de ambiente, e tire os argumentos do `tools/list` do acesso (seção 6).
- **Antes de começar:** o MCP no plano da empresa (Suporte), o **Endereço do servidor MCP** e, para cliente sem entrada por login, o token gerado pelo administrador.
- **Diga o que o acesso alcança:** só ler ou também agir, o perfil da pessoa dona dele e os limites que valem (seção 5).
- **Para receber os avisos:** o receptor é um POST com JSON, como na receita de `references/moldes-de-codigo.md`, mas os campos são outros (seção 8) e a assinatura tem de ser conferida.
- **Fonte:** o título do artigo lido e o link da linha **Fonte** dele. Para o que vem do servidor (nomes, descrições e parâmetros das ferramentas), diga que é do próprio servidor MCP, visto em 03/12/2026 por um acesso de administrador com **Pode agir** (as seis de Instagram e de Campanhas: em 07/12/2026, em outra instalação, por um acesso de empresa com **Pode agir**, só os esquemas), e que a lista do acesso da pessoa pode ser outra. Para o que vem só do guia (exemplo do aviso, nomes das ferramentas de PDV e de reservas), diga que é da tela **Guia do MCP** do painel, com a data e a versão em que foi vista (25/11/2026, WS-30.215.0). Onde os dois divergem, vale o servidor. Para o que só foi anunciado em nota, diga a data da nota e que não foi visto no servidor. Caminho de arquivo não vai na resposta.
