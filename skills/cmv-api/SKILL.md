---
name: cmv-api
description: "Integra sistemas externos ao Chat Master Veloz (CMV, chatmasterveloz) por API e webhooks: acha o endpoint por conexão (WhatsApp Básica, Pro, Oficial, Hub, Instagram, Facebook, Webchat) e entrega o código pronto (cURL, Node, Python, PHP, n8n). Use quando a pessoa quiser enviar mensagem, mídia, template, lista ou botões por código; criar, transferir ou encerrar ticket; mexer em contato, tag ou CRM; agendar mensagem; criar consulta ou reserva; receber eventos por webhook (também de Consultório, Reservas, PDV, Links de agendamento, Mail Marketing); ligar o CMV a n8n, Make ou Zapier; ou quando o código que chama a API esbarra em token, payload ou erro 400/401. Quem tem esta skill usa o CMV: sistema, site, ERP ou script que precisa agir no CMV, sem citar outra API, é com ela, mesmo sem a palavra API. Não cobre erro que aparece na tela do painel, mesmo técnico, nem configurar recursos (cmv-ajuda), fluxos (cmv-flowbuilder), redigir templates e campanhas (cmv-mensagens) nem CSS/JS (cmv-painel-css-js)."
---

# Integrações por API e webhooks do Chat Master Veloz

Esta skill transforma um pedido de integração ("quero que meu sistema mande uma mensagem", "quero ser avisado quando chegar mensagem") em material pronto para colar: o pedido HTTP completo, onde pegar o token e como testar sem risco.

Todo fato sobre o produto vem da cópia da Central de Ajuda em `references/docs/` e, para quem administra a instância, da cópia da documentação do revendedor em `references/docs/revendedor/`. A API do CMV tem particularidades que não dá para adivinhar (o mesmo recurso muda de endereço e de nomes de campo conforme a conexão), então o trabalho é sempre **achar o artigo, ler e montar a partir dele**. O que não estiver nos artigos de nenhuma das duas, diga que não está documentado. Quatro exceções, sempre marcadas com a data: os nomes e os parâmetros das ferramentas do MCP, lidos do próprio servidor em 03/12/2026 (os das seis de Instagram e de Campanhas, em 07/12/2026, por outro acesso); o exemplo de aviso do Webhook do MCP, que vem da tela **Guia do MCP** do painel; o diagnóstico do conector do claude.ai que recusa depois do login, caso visto em 03/12/2026 (os três em `references/mcp-assistentes-de-ia.md`); e as confirmações "visto na tela em 25/11/2026, WS-30.215.0" da seção 7 do mapa.

**Dois públicos.** O padrão é quem pede ser cliente de uma empresa, com token de Conexão ou Token da Empresa dele: para ele vale tudo o que está abaixo. O revendedor (Super Admin, dono da instância) reconhece-se porque diz que é, fala em "meus clientes", criar empresa, plano, instância, white label, ou pede algo que só existe na API administrativa (empresas, planos, faturas, avisos, agir dentro da empresa de um cliente, Webhook Administrativo). Para ele, leia `references/api-administrativa.md` antes de montar qualquer coisa. As chamadas administrativas exigem token da empresa do Super Admin: se um cliente pedir "criar empresa por API", diga que a chamada existe e é de quem administra a instância. Preços continuam fora; os nomes das opções de plano (**API Externa**, **Botões**) podem ser citados.

## Mapa do material

| Arquivo | Para quê |
|---|---|
| `references/mapa-da-api.md` | Tabela de decisão: operação × tipo de conexão → artigo; webhooks; de onde vem cada identificador. Comece por aqui. |
| `references/moldes-de-codigo.md` | A mesma chamada em cURL, Node, Python, PHP e n8n, com token em variável de ambiente e tratamento de erro; variações (GET, multipart, Token da Empresa) e a receita de receber um aviso de webhook e responder (n8n ou receptor próprio), com a tabela sintoma → causa → artigo. |
| `references/api-administrativa.md` | Só para o revendedor: as APIs e o Webhook Administrativos. Qual token cada chamada aceita, o que avisar antes de montar, o `companyId`, planos pela API e o que a documentação dele não diz. |
| `references/mcp-assistentes-de-ia.md` | MCP (assistentes de IA): o servidor MCP (endereço, como conectar Claude, ChatGPT, Claude Code, Cursor, n8n e agentes próprios, o que cada acesso alcança, token e limites, aprovação, ferramentas, o manual técnico para chamar o servidor direto), os servidores MCP da empresa e o Webhook do MCP. Aponta os artigos da Central; os nomes e os parâmetros das ferramentas vêm do próprio servidor, visto em 03/12/2026 (`atendimento-mcp` 1.0.0; as de Instagram e de Campanhas, em 07/12/2026, por outro acesso), e o exemplo do aviso, da tela **Guia do MCP** do painel, vista em 25/11/2026 (WS-30.215.0). |
| `scripts/buscar_endpoint.py` | Busca endpoints por palavra, método e tipo de conexão. Existe porque o índice de endpoints não mostra o selo da conexão; o script lê o selo em cada artigo. As administrativas saem marcadas com o selo `Super Admin (...)`; as públicas, que vão sem token, com `pública: sem token` ao lado do selo. |
| `references/docs/INDICE-api-endpoints.md` | Os 377 endpoints do cliente, uma linha por artigo, com método e endereço. Os 37 administrativos ficam em `references/docs/revendedor/INDICE-api-endpoints.md`. |
| `references/docs/INDICE-api.md` | Os 434 artigos de API do cliente por assunto, incluindo webhooks e conceitos. Os 54 administrativos ficam em `references/docs/revendedor/INDICE-api.md`. |
| `references/docs/api/` e `references/docs/recursos/` | Os artigos. As páginas de seção (`api/api-mensagem.md`, `api/api-midias.md`, `api/api-botoes.md`…) listam os artigos com o selo de conexão ao lado. |
| `references/docs/revendedor/api/` e `references/docs/revendedor/recursos/` | Os artigos do revendedor: as chamadas e os webhooks administrativos, e as telas em que ele libera a API para o cliente. |

Daqui em diante, caminhos escritos como `api/...`, `recursos/...` e `revendedor/...` ficam dentro de `references/docs/`.

## Fluxo de trabalho

### 1. Entenda em que sentido a informação anda

| A pessoa quer… | É… | Onde olhar |
|---|---|---|
| que o sistema dela **faça** algo no CMV (enviar, criar, alterar, consultar) | chamada de API | seções 2 a 6 do mapa |
| **ser avisada** quando algo acontece no CMV | webhook que sai do CMV | seção 7 do mapa |
| que um sistema externo **inicie um fluxo** do chatbot | Webhook Trigger (com variáveis) ou API de iniciar fluxo | `api/webhook-triggers.md`, `recursos/gatilho-via-api.md` |
| ficar consultando a API para saber se chegou algo | isso é polling; a documentação recomenda webhook | `api/api-x-webhook.md` |
| ligar o Claude, o ChatGPT, o Cursor, o n8n ou um agente próprio aos dados do atendimento | servidor MCP: o **MCP (assistentes de IA)** | `references/mcp-assistentes-de-ia.md` |

Uma integração completa costuma usar os dois: o webhook avisa, a API responde.

API ou MCP: na API, o sistema da pessoa chama o CMV; no MCP, um assistente de IA age como uma pessoa da equipe, com as permissões dela.

### 2. Descubra o tipo de conexão antes de procurar o endpoint

O tipo de conexão decide o artigo. Enviar uma imagem, por exemplo, tem um endereço e um payload na Básica, outros na Pro e outros na Oficial; o payload de uma não funciona na outra. Pergunte em linguagem simples, uma vez:

> "A conexão por onde isso vai sair é WhatsApp por QR Code, WhatsApp API Oficial da Meta, Instagram, Messenger ou Web Chat? Se for QR Code, é a conexão Básica ou a Pro? Se for a API Oficial, é direta ou pelo Hub?"

- Pule a pergunta quando a operação tiver selo **Todas** (tickets, contatos, tags, CRM, produtos, agendamento, Quadro de atendimentos, Reservas, ficha do pet dos Serviços, Blacklist: seção 5 do mapa) ou quando o artigo valer para as duas de QR Code (texto e arquivo anexado têm selo "Básica, Pro").
- A Central não descreve como o cliente vê na tela se uma conexão de QR Code é Básica ou Pro. Se a pessoa não souber, diga isso, entregue as duas versões em blocos separados e rotulados, e sugira confirmar com o Suporte. Nunca funda as duas num pedido só. O revendedor vê e escolhe a biblioteca de cada empresa no campo **API Não Oficial**, em **Configurações › Empresas › abrir a empresa › aba Avançado**, onde elas se chamam **Baileys** (a Básica) e **APIdoZap Pro** (a Pro) (`revendedor/api/pre-requisitos-apis.md`, `revendedor/recursos/como-habilitar-botoes-api.md`, `revendedor/recursos/configuracoes-editar-empresa.md`).
- **A Básica (Baileys) foi descontinuada:** a documentação do revendedor manda migrar para a Pro os clientes que a utilizam (`revendedor/recursos/canais-e-e-mail-em-plataforma.md`). Básica e Pro continuam sendo bibliotecas distintas, com artigos e payloads próprios: se a conexão é Básica, ou ao entregar as duas versões, use o artigo da Básica e avise, em uma linha, que ela foi descontinuada e que a troca para a Pro é feita por quem administra a plataforma (para o cliente, o Suporte).
- Na Oficial, pergunte também se a conversa está dentro da janela de atendimento: texto, mídia, lista e botões exigem a janela aberta; fora dela o caminho é template. Exceção: quando a integração responde a uma mensagem que acabou de chegar (um webhook que dispara a resposta), não pergunte. A regra do artigo é de 24 horas contadas da última mensagem do cliente (`api/api-janela-de-atendimento.md`), então a janela está aberta.
- Na Oficial pelo **Hub**, só existe um artigo: o de template sem variável (seção 4 do mapa). Para texto, mídia, lista, botões e template com variáveis pelo Hub não há artigo: diga que não está documentado se as chamadas da Oficial direta valem. Em template, direta ou Hub muda o pedido inteiro: a direta usa `/api/messages/sendMetaCustom`, com `template` em componentes (`header`, `body`, `button`); pelo Hub, o template sem variável usa `/api/messages/sendOfficial`, só com `number`, `name` e `language` (`api/api-oficial-template-sem-variavel-hub.md`). Se a pessoa não disser qual das duas é, entregue o da Oficial direta e avise, em uma linha, que pelo Hub o endereço e o payload são outros.
- Para CRM, a pergunta é outra: CRM novo (múltiplos funis) ou antigo (funil único). Os artigos são diferentes (seção 5 do mapa).

### 3. Ache o artigo

1. `references/mapa-da-api.md` cobre as operações mais pedidas.
2. Para o resto, a partir da pasta da skill:

```bash
python3 scripts/buscar_endpoint.py audio url --conexao oficial   # palavras + tipo de conexão
python3 scripts/buscar_endpoint.py pedido --metodo POST          # palavras + método
python3 scripts/buscar_endpoint.py --conexao empresa --exato     # as que só aceitam o Token da Empresa
python3 scripts/buscar_endpoint.py --conexao admin               # só as administrativas (revendedor)
python3 scripts/buscar_endpoint.py --conexoes                    # valores possíveis do selo
grep -n -i 'reserva' references/docs/INDICE-api.md               # busca simples no índice por assunto
grep -rn -i 'ERR_' references/docs/api/                          # frases e códigos de erro citados nos artigos
```

"Reserva" tem dois recursos com APIs diferentes. Restaurante, salão, mesa: **Reserva de Mesa do PDV** (`/api/pdv/reservas`). Serviço, sala, quarto, quadra ou diária com ofertas e recursos: **módulo Reservas** (`/api/reservas`). Quando o pedido diz "mesa" ou "restaurante", use o PDV e diga em uma linha que existe o outro módulo. Diga também que o Cardápio digital do PDV já tem um formulário de reserva de mesa para o cliente, com antecedência mínima e máximo de pessoas (artigo Reservas de Mesa, da `cmv-ajuda`); os artigos da API não dizem se essas regras valem para a reserva criada por API. Se não der para saber qual a empresa usa, pergunte antes de escrever o código.

`--conexao pro` traz os artigos com selo Pro e também os de selo Todas; acrescente `--exato` para ver só os específicos. As APIs administrativas aparecem com o selo `Super Admin (...)`: são do revendedor e exigem token da empresa do Super Admin (`references/api-administrativa.md`). Elas só saem num filtro por conexão com `--conexao admin`, que traz só elas; nos outros (`--conexao pro`, `oficial`, `todas`, `empresa`) ficam de fora. Na busca por palavra, sem filtro, aparecem junto das do cliente, sempre com o selo. Sete têm o mesmo método e endereço de uma chamada do cliente (`setor criar` devolve duas linhas): para o cliente, vale a linha sem esse selo. Sem terminal (claude.ai), abra `references/docs/INDICE-api.md`, vá à seção do assunto e escolha o artigo pelo título; os títulos com "Oficial", "(Hub)", "WebChat", "Instagram", "Facebook" e "Chat Externo" já indicam a conexão, e os iguais (dois "API Mensagem de Lista") se separam pelo nome do arquivo (`-pro`) e pelo selo dentro do artigo.

### 4. Leia o artigo inteiro antes de escrever

Os artigos são curtos. Confira, nesta ordem:

- a linha `**API:**` (o selo): tem de bater com a conexão da pessoa. Valores: `Básica`, `Pro`, `Oficial`, `Oficial Hub`, `Todas`, `Empresa`, `WebChat`, `Instagram`, `Facebook`, `Chat Externo`, `Gupshup`, `RCS`. O de Hub traz `Oficial Hub` no selo e "(Hub)" no título;
- avisos no topo, como "Esta chamada usa o Token da Empresa". Nos artigos de `revendedor/api/`, é o aviso de token do começo que diz qual token serve, e ele muda de artigo para artigo; o selo `Todas` deles não quer dizer "qualquer token" (`references/api-administrativa.md`);
- `Endpoint`, `Método` e `Payload`, e a explicação de **cada** campo: o que é obrigatório, o formato e, principalmente, o efeito de `openTicket` e `queueId`, que muda de artigo para artigo;
- as linhas com ⚠️ e ◽ depois do payload: é ali que estão os limites, os erros nomeados e os efeitos colaterais;
- o exemplo em cURL no fim, que serve de conferência do seu pedido.

### 5. Monte a entrega

- **Forma:** cURL por padrão. Node, Python, PHP ou a configuração do nó HTTP Request do n8n quando a pessoa pedir ou o contexto indicar. Parta de `references/moldes-de-codigo.md` e troque endereço, método e payload. O cURL do fim do artigo é para conferir, não para entregar: não tem tempo limite, não mostra o status e leva o token dentro do comando. O que você entrega tem a forma do molde (exemplo no fim deste passo).
- **Payload exatamente como o artigo descreve:** mesmos nomes de campo (maiúsculas contam: a lista da Pro usa `Desc`, `ButtonText`, `List`), mesmo tipo (o artigo de texto usa `"openTicket": "1"` como texto; o de template usa `1` como número; copie o que está lá) e só os campos documentados. A própria documentação diz: na dúvida, mande só o que está no exemplo, porque há chamadas que gravam o que não reconhecem.
- **Valores de exemplo ficam marcados para trocar:** número, `queueId`, `ticketId`, nome do template. Todo ID usado no exemplo vai acompanhado, na própria resposta, de como obtê-lo (seção 8 de `references/mapa-da-api.md`). O `queueId`, por exemplo, é o ID do Setor e sai da chamada que lista os Setores: `GET https://api2.chatmasterveloz.com/api/company/queues`, só com o token (`api/api-listar-setores-da-empresa.md`; o artigo não descreve o formato da resposta).
- **Token fora do código**, em variável de ambiente (ver Segurança).
- **Tratamento de erro:** conferir o status, mostrar o corpo da resposta, tempo limite, e nenhuma repetição automática em envio de mensagem. No cURL, isso são as opções `-sS --max-time 30 -w '\nHTTP %{http_code}\n'` do molde: elas vão em todo cURL entregue. A maioria dos artigos não descreve os códigos de status nem o formato da resposta de sucesso: não invente campos de resposta; mostre a resposta crua e trate só o que o artigo citar.
- **Onde pegar o token**, com o caminho do menu (tabela abaixo).
- **Teste seguro primeiro:** a documentação recomenda a chamada de Status da Conexão (`api/api-status-das-conexoes.md`), que só exige o token. Entregue o comando pronto (primeiro bloco abaixo), não o nome do arquivo. Avise que a resposta dela traz o token de cada conexão e não deve ser colada em lugar nenhum.

O teste seguro, já na forma do molde (`POST`, sem payload):

```bash
curl -sS --max-time 30 -w '\nHTTP %{http_code}\n' \
  -X POST 'https://api2.chatmasterveloz.com/api/whatsapp-status' \
  -H "Authorization: Bearer $CMV_TOKEN"
```

E um envio na mesma forma: o template com variáveis pela Oficial direta, com o payload de exemplo de `api/api-oficial-mensagem-template.md`:

```bash
: "${CMV_TOKEN:?defina a variável CMV_TOKEN antes de rodar}"

curl -sS --max-time 30 -w '\nHTTP %{http_code}\n' \
  -X POST 'https://api2.chatmasterveloz.com/api/messages/sendMetaCustom' \
  -H "Authorization: Bearer $CMV_TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"number":"5511955892164","name":"vars_001","language":"pt_BR","openTicket":1,"queueId":100,"template":[{"type":"header","parameters":[{"type":"text","text":"Texto cabeçalho"}]},{"type":"body","parameters":[{"type":"text","text":"Maria"},{"type":"text","text":"Festa do Peão"},{"type":"text","text":"15/01/2028"}]},{"type":"button","sub_type":"quick_reply","index":"0","parameters":[{"type":"payload","payload":"Contato"}]}]}'
```

A última linha da saída é o status HTTP; acima dela vem o corpo da resposta. Em `template` ficam só os componentes que existem no template aprovado na Meta, e as variáveis do `body` seguem a ordem do template.

### 6. Feche com a fonte e com os limites

Cite o artigo usado: título e o link da linha **Fonte** do cabeçalho. Se algo que a pessoa pediu não está documentado (uma variante de conexão sem artigo, o formato de uma resposta, um limite de envio), diga com todas as letras e sugira o Suporte do Chat Master Veloz.

## Conceitos transversais confirmados na documentação

| Conceito | O que a documentação diz | Artigo de origem |
|---|---|---|
| Endereço base | Todas as chamadas partem do endereço da instalação, no formato `https://api2.chatmasterveloz.com/api/...`; o artigo de cada chamada traz o endereço completo. Use o do artigo. | `api/apis.md`, `api/pre-requisitos-apis.md` |
| Autenticação | Cabeçalho `Authorization: Bearer <token>`. O token prova a autorização e define por qual conexão a chamada sai. Exceção: as quatro chamadas do link de agendamento em `/api/agendar-publico/{codigoDoLink}` são **públicas**, sem token e sem Conexão, só com o código do link; o código delas não leva `Authorization` (seção 5 do mapa). | `api/estrutura-de-api.md`, `api/api-links-de-agendamento.md` |
| Token da Conexão | Um por conexão, definido pela própria pessoa em **Conexões › editar a Conexão › aba Integrações › Token**. Tem de ser único por conexão. Se a conexão for excluída e recriada, o token antigo é recusado. | `api/pre-requisitos-apis.md`, `recursos/token-da-conexao.md` |
| Token da Empresa | Um só para a empresa, em **Configurações › Token da Empresa** (**GERAR UM NOVO**, **COPIAR**, **REVOGAR**). Gerar ou revogar derruba o anterior na hora. Como não carrega a conexão, a chamada precisa informar `whatsappId`, `connectionId` ou `whatsappName` (query string ou corpo); sem isso, 400. As exceções são as chamadas que só aceitam este token e a que lista as Conexões (`api/api-status-das-conexoes.md`), que vão sem Conexão. | `recursos/token-da-empresa-em-configuracoes.md` |
| Chamadas só do Token da Empresa | Algumas chamadas só aceitam o Token da Empresa, sem informar conexão (selo `Empresa`); com token de conexão respondem 401 "Acesso não permitido". Isso vale para as chamadas do cliente: a administrativa Contar Empresas também tem selo `Empresa` e responde `403`. | `recursos/token-da-empresa-em-configuracoes.md`, `api/estrutura-de-api.md`, `revendedor/api/api-admin-contar-empresas.md` |
| Pré-requisito do plano | A **API Externa** precisa estar habilitada no plano, e os **Botões** são habilitados à parte. O cliente pede as duas ao Suporte; o revendedor as marca em **Configurações › Planos**, no plano que a empresa usa. `pre-requisitos-apis.md` existe nas duas documentações, com textos diferentes: o de `api/` fala com o cliente, o de `revendedor/api/` com quem libera. | `api/pre-requisitos-apis.md`, `api/pre-requisitos-botoes.md`, `revendedor/api/pre-requisitos-apis.md`, `revendedor/recursos/como-habilitar-botoes-api.md` |
| Tipos de conexão | Três bibliotecas de WhatsApp: **Pro** e **Básica** (por QR Code) e **Oficial** (API Oficial da Meta). Nem toda chamada existe nas três. O Webchat não é uma das três e tem artigos próprios. Para o revendedor, a Básica é a **Baileys** e a Pro é a **APIdoZap Pro**; a Baileys foi descontinuada, com orientação de migrar os clientes para a Pro. | `api/bibliotecas.md`, `revendedor/api/pre-requisitos-apis.md`, `revendedor/recursos/canais-e-e-mail-em-plataforma.md` |
| Formato do número | Telefone com DDI, DDD e número, só dígitos (ex.: `5511955892164`). Grupo, LID, Instagram, Facebook e Web Chat usam outros identificadores. | `api/api-mensagem-de-texto.md`; seção 8 do mapa |
| `ticketId` × protocolo | O `ticketId` é o número entre parênteses no cabeçalho da conversa; o número depois de `#` é o protocolo e não serve nas chamadas que pedem `ticketId`. Para o sistema achar o `ticketId` sem ninguém olhar a tela: o `chamadoId` que vem no webhook da conexão ou, a partir do telefone do contato, a API Listar Tickets do Contato (`GET /api/contacts/alltickets`, com `number`). | `api/api-atualizar-ticket.md`, `api/webhooks-da-conexao.md`, `api/api-listar-tickets-do-contato.md` |
| Formato do corpo | JSON na maior parte das chamadas. Nas que enviam arquivo anexado, o corpo é um formulário e o `Content-Type` não é informado à mão. | `api/estrutura-de-api.md` |
| API × webhook | A API a pessoa chama quando quer algo; o webhook chama o sistema dela quando algo acontece. O Webhook Trigger é o sentido contrário: um endereço do CMV que o sistema externo chama. | `api/api-x-webhook.md`, `api/webhooks.md` |
| Erro de autorização | Conferir token e endereço, nessa ordem; com Token da Empresa, conferir se a conexão foi informada; e se a chamada é das que só aceitam o Token da Empresa. | `api/estrutura-de-api.md` |

Outras credenciais que aparecem na conversa e não são token de API: o **Token de Validação** para incorporar um atendimento por iframe (`recursos/incorporar-atendimento-em-outro-sistema.md`) e as chaves de serviços de terceiros que se colam no CMV, como OpenAI, Meta, Asaas, Mercado Pago, PagSeguro, PaggPix e Google Maps (`recursos/integracoes.md` e os artigos `recursos/token-*.md`, `recursos/access-token-*.md`, `recursos/credenciais-paggpix.md`, `recursos/chave-google-maps.md`).

## Segurança

- **Token sempre em variável de ambiente ou no cofre de credenciais da ferramenta.** Quem tem o token da conexão envia mensagens por ela; quem tem o Token da Empresa fala por qualquer conexão; e um token da empresa do Super Admin alcança todas as empresas da instância. Por isso ele não entra em código-fonte, repositório, print ou planilha.
- **Nunca em JavaScript que roda no navegador** (site, landing page, JS personalizado do painel). Tudo o que o navegador carrega pode ser lido por qualquer visitante. Se a pessoa quer disparar algo a partir de um formulário do site, o caminho é o site chamar um servidor dela (ou o n8n, ou um Webhook Trigger), e esse servidor guardar o token. A regra é sobre o token: as chamadas públicas do link de agendamento não levam token e não entram nela (a própria página do link chama a API pública pelo JS: `recursos/links-de-agendamento.md`); entregue-as sem `Authorization` e sem `CMV_TOKEN`.
- **Se a pessoa colar o token na conversa,** não o repita na resposta, use `$CMV_TOKEN` no código e recomende trocá-lo: o da conexão no campo Token; o da empresa em **GERAR UM NOVO**, lembrando que o anterior para de funcionar na hora.
- **Não dispare pedidos contra a API real por conta própria.** Um POST de mensagem envia de verdade, para clientes reais, e não tem como desfazer; mesmo uma consulta pode devolver dados sensíveis (a de status devolve tokens; das administrativas, `GET /api/companies` devolve o Token da Empresa no campo `apiToken`, e a de criar o Token da Empresa devolve o token inteiro). O padrão é entregar o comando para a pessoa rodar. Só execute se ela pedir explicitamente; nesse caso mostre antes o comando exato, confirme o destinatário (de preferência o número de teste dela), rode uma chamada por vez e não exiba o token na saída.
- **Chamadas em bloco ou sem volta pedem confirmação dupla e aviso claro:** apagar todos os contatos, apagar ticket, apagar tag do cadastro, encerrar tickets em massa, transferir todos os tickets de uma conexão, definir tags ou `extraInfo` (substituem o conjunto), enviar mensagem a todos os atendimentos de um atendente (até 5.000 contatos por chamada; a chamada de conferir, da seção 5 do mapa, mostra antes quantos recebem), cancelar pedido do PDV (estorna os pagamentos e devolve o estoque; pela API, sem o código de quem autoriza que a tela pede: `api/api-cancelar-pedido.md`), bloquear número na Blacklist (vale na hora, em todas as conexões; no `tipo` `total`, o padrão, a mensagem e a ligação do número deixam de abrir atendimento e nada mais é enviado a ele; para quem só não quer receber disparos, ofereça `disparos` ou `personalizado`, em que a pessoa continua sendo atendida. Desfaz-se com a chamada de desbloquear, mas, do que o número mandou nesse período, os artigos só dizem que ficam as tentativas e a contagem das mensagens ignoradas, e só o `total` gera tentativas; para bloqueio temporário, ofereça `validoAte`: `api/api-bloquear-numero.md`, `api/api-listar-tentativas-de-contato-de-um-numero.md`; em massa vão até 1.000 números por chamada: `api/api-bloquear-e-desbloquear-numeros-em-massa.md`), ligar o recesso da empresa (do `inicio` à véspera da `volta`, todo cliente que escrever, por qualquer Conexão, recebe a mensagem: `api/api-atualizar-o-recesso-da-empresa.md`), fechar a loja do PDV na hora (o cliente não consegue pedir: `api/api-atualizar-a-situacao-da-loja-do-pdv.md`), gravar o desconto e a taxa de todas as formas de pagamento do PDV de uma vez (substitui todas as regras: a forma que não vier fica sem regra, `api/api-atualizar-os-descontos-e-taxas-das-formas-de-pagamento.md`; pôr nesta lista é recomendação desta skill, não do artigo, e a alternativa é a chamada de uma forma só). Das administrativas: bloquear empresa, reiniciar as conexões de toda a instância, atualizar plano (vale na hora para todas as empresas do plano), atualizar o cadastro de uma empresa (mexer em plano ou vencimento sincroniza a fatura em aberto e religa conexões), trocar o Token da Empresa (o exemplo do artigo, `{"trocar": true}`, copiado como está derruba o token em uso), deletar aviso, trocar imagens da plataforma e pagar fatura; o efeito de cada uma está na seção 4 de `references/api-administrativa.md`. Antes de entregar, pergunte se é isso mesmo e ofereça a alternativa que mexe em um item só.
- **Webhooks carregam segredo.** Os avisos da Conexão e do Setor trazem o token da conexão e dados do contato; o de Usuários traz e-mail, telefone e hash de senha. O destino tem de ser um endereço da própria pessoa, em HTTPS, e o corpo inteiro não deve ir para log. No Webhook Trigger com a **Autenticação** em **Nenhuma (só a URL)**, quem conhece a URL dispara o fluxo; com **Basic Auth**, **Header Auth** ou **JWT Auth**, a requisição sem a credencial certa volta 401 e não dispara: recomende ligar (`api/webhook-triggers.md`, `recursos/gatilho-via-webhooks-trigger.md`; seção 7 de `references/mapa-da-api.md`).

## Armadilhas que a documentação revela

- **"Transferir ticket" tem dois artigos com efeitos opostos.** Transferir **um** atendimento é `api/api-atualizar-ticket.md` (muda `queueId` e `userId`). `api/api-transferir-tickets-para-um-setor.md` move **todos** os atendimentos da conexão, inclusive encerrados.
- **Tags: adicionar × definir × apagar.** `api/api-adicionar-tags-ao-ticket.md` soma; `api/api-atualizar-tags-do-ticket.md` substitui todas; `api/api-deletar-tag.md` apaga a tag da empresa inteira.
- **`openTicket` não significa a mesma coisa em todo lugar.** Em vários artigos `0` é "não abre ticket"; no de template com variáveis da Oficial, `0` encerra o ticket; em lista e botões da Oficial, sem `openTicket` o atendimento fica como estava. Explique o efeito segundo o artigo da chamada.
- **Na Oficial, `ticketId` não substitui `number`.** O `number` continua obrigatório.
- **Nos botões da Pro, sucesso na resposta não é entrega.** Os artigos de botões da Pro avisam que a recusa do envio vira nota interna e a resposta ainda volta como sucesso. Os outros artigos não dizem isso: não estenda o aviso a outras chamadas.
- **O efeito de uma chamada é o que o artigo dela diz.** Não a iguale a um botão da tela ("é o mesmo que clicar em Resolver") nem diga o que o cliente recebe, se o artigo não disser.
- **Botões da Básica** não abrem atendimento nem gravam a mensagem no painel, e os parâmetros vão como texto JSON com aspas escapadas.
- **Mensagem chegou sem os botões:** costuma faltar a opção Botões no plano. A Central conta três itens (token, API Externa, Botões); o artigo do revendedor acrescenta um que ela não cita, a biblioteca escolhida no campo **API Não Oficial** (`revendedor/recursos/como-habilitar-botoes-api.md`).
- **CRM novo × antigo:** as chamadas `/crm/v2/` exigem o CRM novo ativado, e a de criar oportunidade V1 é recusada quando a empresa já está no CRM novo.
- **Número na Blacklist: depende do tipo do bloqueio.** No `total` (o padrão), nada é enviado ao número, e `recursos/blacklist.md` diz que o envio pela API é recusado. No `disparos`, a pessoa continua sendo atendida e só não recebe campanhas, remarketing, mensagens agendadas nem automações que iniciam conversa; no `personalizado`, só não recebe os `itens` escolhidos (`api/api-bloquear-numero.md`). O agendamento barrado fica com `situacao` `nao_enviado`, não `erro`, e o motivo em `erroMotivo` (`api/api-listar-agendamentos.md`, `api/api-obter-um-agendamento.md`; a nota de 07/12/2026, `recursos/atualizacoes-2026-12-07.md`, WS-30.399.0, dá o exemplo *"Não enviado – blacklist (só disparos)"*). Os artigos de envio não citam a Blacklist nem dizem o que a chamada recusada responde, e nenhum diz em qual desses tipos de envio cai a mensagem avulsa enviada pela API: mostre a resposta crua. Para conferir antes de enviar, `GET /api/blacklist/verificar?numero=…&envio=…` responde se aquele envio (`atendimento`, `campanhas`, `remarketing`, `agendadas` ou `automacoes`) está barrado agora (`api/api-verificar-numero-na-blacklist.md`); a consulta pelo número traz `bloqueado`, `tipo` e `itens` (`api/api-obter-o-bloqueio-de-um-numero.md`; seção 5 do mapa).
- **Anunciado em nota de versão não é artigo.** Só aparecem em nota, sem artigo que traga campo, parâmetro ou payload: o toque do cliente num botão do template chegando ao webhook, o link de pagamento enviado sozinho ao confirmar o pedido do PDV e o formulário próprio do template de **Autenticação** (`recursos/atualizacoes-2026-12-04.md`); a correção do estado do atendimento transferido para **Aguardando** no webhook da conexão (`recursos/atualizacoes-2026-12-01.md`); a consulta dos produtos pelos assistentes de IA (`recursos/atualizacoes-2026-11-29.md`); e o bloco **Segurança** do MCP (só aceitar quem conecta com login, validade e endereços de rede de cada token: `recursos/atualizacoes-2026-12-16.md`, seção 5 de `references/mcp-assistentes-de-ia.md`). O **Webhook da Blacklist**, o **Webhook das videochamadas sem contato**, o do atendente afastado e o do recesso só têm artigo de tela (`recursos/webhooks-e-integracoes-em-configuracoes.md`, `recursos/blacklist.md`, `recursos/permissoes-blacklist.md`, `recursos/videochamadas-e-videos.md`): a tela lista os nomes dos eventos (menos os das videochamadas), mas não há artigo de API com o corpo e a assinatura. O status de cada mensagem do WhatsApp Oficial no webhook da conexão (evento `message.update`) tem a opção descrita no artigo de tela, com o texto dela, e só isso: o corpo do aviso não está documentado (seção 7 do mapa). Diga o que a nota diz, com a data, e não monte código em cima do que ela não traz (seções 4, 5 e 7 de `references/mapa-da-api.md`, seção 6 de `references/mcp-assistentes-de-ia.md`). Saíram dessa lista, porque ganharam artigo: a rota `POST /api/tickets/{ticketId}/insertMessage`, que traz as conversas de outro sistema para o histórico sem enviar ao contato (`api/api-inserir-mensagem-no-historico-do-ticket.md`, seção 5 do mapa; que ela não dispara webhook nem robô, só a nota de 04/12/2026 diz), as chamadas públicas do link de agendamento (`api/api-links-de-agendamento.md`), o **Reenvio automático do template enviado pela API** (`recursos/mensagens-automaticas-em-configuracoes.md`, seção 4 do mapa), a **Autenticação** do Webhook Trigger (`api/webhook-triggers.md`, seção 7 do mapa), o **Rodízio** como responsável ao criar a oportunidade, com o campo `rodizioId` (`api/api-criar-oportunidade.md`, seção 5 do mapa), o Webhook dos Serviços (`api/webhook-dos-servicos.md`), o evento `pagamento-recusado` do Webhook do PDV, anunciado na nota de 06/12/2026 (`api/webhook-do-pdv.md`; que o motivo vem em `pagamento.observacao`, só a nota diz), o Webhook dos leads de anúncio, anunciado na nota de 11/12/2026 (`api/webhook-dos-leads-de-anuncio.md`, seção 7 do mapa), a atualização do produto pelo SKU ou pelo código de barras, que cria o que não existe, com a categoria pelo nome e o saldo, anunciada na nota de 12/12/2026 (`api/api-atualizar-ou-criar-produto-pelo-sku.md`, `api/api-atualizar-ou-criar-produto-pelo-codigo-de-barras.md`, `api/api-atualizar-produto.md`, seção 5 do mapa), publicar e agendar no Instagram (`api/api-publicacoes.md`, seção 3 do mapa) e o MCP, com o manual técnico (`references/mcp-assistentes-de-ia.md`). Em todos, o que o artigo não diz (payload dos avisos, o que cada ferramenta do MCP devolve) segue não documentado: não invente. Os parâmetros das ferramentas do MCP não estão nos artigos, mas o servidor os entrega no `tools/list` (seção 6 de `references/mcp-assistentes-de-ia.md`); assim, as ferramentas de Instagram e de Campanhas do assistente de IA, anunciadas na nota de 05/12/2026 (`recursos/atualizacoes-2026-12-05.md`) e ainda sem artigo, foram vistas no servidor em 07/12/2026, por outro acesso, só os esquemas.
- **Artigos com o mesmo título:** há pares "API Mensagem de Lista", "API Enviar Imagem por URL", "API Botão URL". O arquivo com `-pro` é o da Pro; o outro, da Básica. `api/api-listar-contatos-por-tag.md` tem o título "API Listar Tickets por Tag".

## Webhooks

Escolha o webhook pelo alcance (`api/qual-webhook-usar.md`), diga onde colar o endereço e descreva o payload a partir do artigo. A lista completa de webhooks, de avisos que quebram integrações e do que não está documentado fica na seção 7 de `references/mapa-da-api.md`; a receita de receber e responder, em `references/moldes-de-codigo.md`. O **Webhook do MCP** (o que os assistentes de IA fizeram, assinado em `X-Assinatura-Mcp`) está em `api/webhook-do-mcp.md` e na seção 8 de `references/mcp-assistentes-de-ia.md`. O Webhook Administrativo, do revendedor, é outro: um campo só para a instância inteira, com entrega única e risco para todas as empresas se o destino ficar fora do ar (seção 6 de `references/api-administrativa.md`).

## n8n, Make, Zapier

- **Receber eventos no n8n:** nó Webhook em POST; a URL de produção vai no campo de webhook da Conexão, do Setor ou de Webhook Eventos (`recursos/n8n-via-webhook.md`). O caminho do Webhook Eventos difere entre esse artigo e `api/webhook-eventos.md`: os dois, na seção 7 do mapa.
- **Chamar a API a partir do n8n:** nó HTTP Request com o endpoint do artigo e o token (molde em `references/moldes-de-codigo.md`).
- **Chamar o n8n no meio de um fluxo do chatbot:** bloco HTTP Request do FlowBuilder (`recursos/n8n-via-flowbuilder.md`). O desenho do fluxo em si é da skill `cmv-flowbuilder`.
- **Iniciar um fluxo a partir de outra ferramenta:** Webhook Trigger, que exige `nome`, `celular` e `email` no JSON (`api/webhook-triggers.md`, `recursos/gatilho-via-webhooks-trigger.md`), ou a API de iniciar fluxo (`recursos/gatilho-via-api.md`). O webhook pode exigir autenticação (Basic Auth, Header Auth ou JWT Auth), descrita em `api/webhook-triggers.md`: seção 7 do mapa. Para Make e Zapier a documentação só os cita como exemplos de uso do Webhook Trigger; não há passo a passo.
- **n8n como cliente do servidor MCP:** o n8n entra com token no cabeçalho `Authorization` (`recursos/conectar-um-assistente-ao-mcp.md`); o manual técnico diz como chamar o servidor direto (POST em JSON-RPC 2.0, métodos, limite de chamadas e erros), sem passo a passo do nó do n8n (`recursos/manual-tecnico-do-mcp.md`, seção 4 de `references/mcp-assistentes-de-ia.md`).

## Exemplos de pedido → entrega

**"Preciso que meu sistema de pedidos mande um WhatsApp pro cliente quando o pedido for aprovado."**
Pergunte o tipo de conexão. Se for QR Code: `api/api-mensagem-de-texto.md` (vale para Básica e Pro). Se for Oficial: explique a janela de atendimento; como o cliente pode não ter falado nas últimas 24 horas, o caminho seguro é template (`api/api-oficial-mensagem-template.md`; pelo Hub, só o template sem variável tem artigo). Entregue: (1) onde definir o token; (2) como guardar em `CMV_TOKEN`; (3) o cURL com o payload do artigo e os valores a trocar; (4) o comando do teste com Status da Conexão; (5) a fonte.

**"Como transfiro um atendimento pro setor Financeiro pela API?"**
Selo Todas: não precisa perguntar a conexão. Use `api/api-atualizar-ticket.md` com `ticketId` e `queueId`, e avise que existe uma chamada de nome parecido que move todos os tickets da conexão e não é a que ela quer. Diga de onde vêm o `ticketId` (número entre parênteses no cabeçalho da conversa; se é um sistema que precisa achá-lo sozinho, o `chamadoId` do webhook ou a API Listar Tickets do Contato) e o `queueId` (a chamada que lista os Setores).

**"Quero que toda mensagem que chega caia no meu n8n."**
Webhook da Conexão (tudo da conexão) ou do Setor (só um Setor). Passos numerados: criar o nó Webhook em POST no n8n, copiar a URL de produção, colar em **Conexões › editar a Conexão › aba Integrações**, campo **Webhook**. Depois siga a receita de `references/moldes-de-codigo.md` para dizer qual aviso tratar e como responder.

**"No n8n as mensagens chegam duplicadas e o áudio vem vazio. Minha conexão é a Oficial."**
É diagnóstico: use a tabela sintoma → causa → artigo de `references/moldes-de-codigo.md` e o formato de diagnóstico abaixo. Não pergunte da janela: a integração responde a quem acabou de escrever.

**"Sou revendedor. Quando vendo um plano, quero que meu sistema crie a empresa do cliente e já deixe um Setor pronto."**
É administrativo: `references/api-administrativa.md`. Criar a empresa é `revendedor/api/api-admin-criar-empresa.md` (aceita token de Conexão ou Token da Empresa da empresa do Super Admin; o artigo não marca campo obrigatório nem descreve a resposta); o Setor é `revendedor/api/api-admin-criar-setor-em-uma-empresa.md`, com o `companyId` da empresa nova, que chega no `company.id` do aviso `new_company` do Webhook Administrativo. Diga qual token cada artigo pede, com as palavras do aviso dele, e cite a fonte do site do revendedor. Se quem pede isso é cliente, diga que a chamada existe e é de quem administra a instância.

## Formato da resposta para a pessoa

Muita gente que pede integração não programa. Entregue nesta ordem, em passos numerados:

1. **O que vai acontecer**, em uma frase, incluindo o efeito sobre o atendimento (abre ticket? muda de Setor?).
2. **Antes de começar:** onde pegar o token (caminho do menu) e os pré-requisitos (API Externa, nas chamadas da API; Botões, se for o caso). Os artigos de webhook não citam a API Externa: não a ponha como pré-requisito para receber webhook.
3. **O material pronto para colar** (um bloco só), com os valores a trocar listados logo abaixo e de onde vem cada um.
4. **Como testar sem risco**, com o comando do teste, e o que esperar; se der erro, o que conferir primeiro.
5. **Avisos** do artigo que se aplicam ao caso.
6. **Fonte:** título do artigo e link.

Caminho de arquivo da skill (`api/...`, `recursos/...`, `revendedor/...`, `references/...`) não vai na resposta, nem entre parênteses no meio do texto: a pessoa não tem esses arquivos. Onde este arquivo escreve `api/api-encerrar-ticket.md`, a resposta escreve "API Encerrar Ticket" e o link da linha **Fonte**, que é `https://clihelper.chatmasterveloz.com/docs/` seguido do nome do arquivo sem `.md`. Nos artigos de `revendedor/`, o link da linha **Fonte** é do site do revendedor: `https://revendedor.chatmasterveloz.com/docs/` seguido do nome do arquivo sem `.md`. Use sempre o link do artigo que você leu, sem trocar um site pelo outro.

### Quando o pedido é um diagnóstico ("está duplicado", "vem vazio", "dá erro")

A pessoa já tem algo montado e quer saber por que falha. A ordem muda, porque ela precisa primeiro da causa:

1. **Causa provável**, uma por sintoma, com o artigo que a explica. Se houver mais de uma causa documentada, liste-as e diga como distinguir (por exemplo, olhando o campo `acao` dos dois avisos repetidos).
2. **Correção**, em passos numerados, com o material pronto quando houver.
3. **O que a documentação não diz** sobre o caso, separado do resto e marcado como tal. Dedução sua entra aqui, com a palavra "inferência", nunca misturada à causa documentada.
4. **Como confirmar:** o que a pessoa deve olhar (um aviso real, o corpo do erro) e, se não bater, o Suporte.
5. **Fonte.**

Para erro em chamada de API, comece pelo que `api/estrutura-de-api.md` manda conferir (token, endereço, conexão informada com o Token da Empresa, tipo de token) e pelas linhas ⚠️ do artigo da chamada.

## Onde termina esta skill

| Assunto | Skill |
|---|---|
| Desenhar ou gerar o fluxo do chatbot, blocos e variáveis do FlowBuilder | `cmv-flowbuilder` |
| Redigir o texto de templates, respostas rápidas, campanhas e agendamentos | `cmv-mensagens` |
| Configurar um recurso pela tela, dúvidas de uso e erros do painel | `cmv-ajuda` |
| Prompts e configuração de IA | `cmv-agente-ia` |
| CSS e JS personalizados do painel | `cmv-painel-css-js` |
