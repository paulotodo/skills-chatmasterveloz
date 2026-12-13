# Mapa da API do Chat Master Veloz: operação × tipo de conexão → artigo

Use este mapa para chegar ao artigo certo sem ler o índice inteiro. Ele só aponta: o payload, os campos e os avisos estão no artigo, que precisa ser aberto antes de escrever qualquer código.

- Todos os caminhos são relativos a `references/docs/` (por exemplo, `api/api-criar-ticket.md` é `references/docs/api/api-criar-ticket.md`).
- **❌** = a tabela de `api/bibliotecas.md` diz que o recurso não existe naquela biblioteca.
- **não documentado** = não há artigo para aquela variante. Diga isso à pessoa; não adapte o artigo de outra conexão.
- O que não estiver aqui: `python3 scripts/buscar_endpoint.py <palavras>` ou `INDICE-api.md`.
- Este mapa é o do cliente. As APIs e o Webhook Administrativos, do revendedor (artigos em `revendedor/api/`, selo `Super Admin (...)` no script, `--conexao admin` para listar), estão em `references/api-administrativa.md`.
- O MCP (assistentes de IA: servidor MCP, tokens, limites e Webhook do MCP) está em `references/mcp-assistentes-de-ia.md`, que aponta os artigos da Central.
- **visto na tela em 25/11/2026, WS-30.215.0** = conferido no painel real naquela data e versão, só leitura.

## Sumário

1. [Qual coluna é a da pessoa](#1-qual-coluna-é-a-da-pessoa)
2. [Envio pelo WhatsApp: Básica, Pro e Oficial](#2-envio-pelo-whatsapp-básica-pro-e-oficial)
3. [Envio pelos outros canais](#3-envio-pelos-outros-canais)
4. [Templates](#4-templates)
5. [Operações que não dependem da conexão (selo Todas)](#5-operações-que-não-dependem-da-conexão-selo-todas)
6. [Chamadas que só aceitam o Token da Empresa](#6-chamadas-que-só-aceitam-o-token-da-empresa)
7. [Webhooks](#7-webhooks)
8. [De onde vem cada identificador](#8-de-onde-vem-cada-identificador)

## 1. Qual coluna é a da pessoa

| A conexão é… | Coluna / selo | Fonte |
|---|---|---|
| WhatsApp por QR Code | **Básica** ou **Pro** (são duas bibliotecas diferentes; a Central não descreve como o cliente vê na tela qual das duas é a da conexão. O revendedor vê no campo **API Não Oficial** da empresa, com os nomes **Baileys**, a Básica, e **APIdoZap Pro**, a Pro) | `api/bibliotecas.md`, `revendedor/api/pre-requisitos-apis.md`, `revendedor/recursos/configuracoes-editar-empresa.md` |
| WhatsApp API Oficial da Meta | **Oficial** | `api/bibliotecas.md` |
| WhatsApp Oficial pelo Hub | **Oficial Hub**, só no artigo de template sem variável (seção 4). Texto, mídia, lista, botões e template com variáveis pelo Hub: não documentado | `api/bibliotecas.md`, `api/api-oficial-template-sem-variavel-hub.md` |
| Instagram Direct | **Instagram** | `api/api-instagram-mensagem-de-texto.md` |
| Facebook Messenger | **Facebook** | `api/api-facebook-mensagem-de-texto.md` |
| Widget Web Chat | **WebChat** | `api/api-webchat-mensagem-de-texto.md` |
| Página do Chat Externo | **Chat Externo** | `api/api-chat-externo-mensagem-de-texto.md` |
| WhatsApp Gupshup / RCS | **Gupshup** / **RCS** (só há artigo de template) | seção 4 |

## 2. Envio pelo WhatsApp: Básica, Pro e Oficial

Nas chamadas **Oficial** de texto, mídia, lista e botões, o artigo exige a Janela de Atendimento **aberta**; fora dela, o caminho é template (seção 4). Para consultar a janela: `api/api-janela-de-atendimento-pelo-numero.md`.

A coluna **Oficial** desta tabela é a conexão Oficial direta. Para a Oficial pelo **Hub** só existe o artigo de template sem variável da seção 4 (`api/bibliotecas.md` ainda fala em três chamadas de template pelo Hub, mas só esse artigo está na documentação), e não há artigo de Hub para nenhuma linha desta tabela. Se a pessoa usa o Hub e pede outra coisa, diga que não está documentado se as chamadas desta coluna valem para ela.

A coluna **Básica** é a biblioteca Baileys, que a documentação do revendedor dá como descontinuada, com a orientação de migrar para a Pro os clientes que a utilizam (`revendedor/recursos/canais-e-e-mail-em-plataforma.md`). Os artigos dela continuam na Central e o payload continua diferente do da Pro: ao entregar um artigo desta coluna, sozinho ou ao lado do da Pro, avise em uma linha.

| Operação | Básica | Pro | Oficial |
|---|---|---|---|
| Mensagem de texto | `api/api-mensagem-de-texto.md` | `api/api-mensagem-de-texto.md` (por LID em vez de telefone: `api/api-mensagem-de-texto-via-lid.md`) | `api/api-oficial-mensagem.md` |
| Imagem por URL | `api/api-enviar-imagem-por-url.md` | `api/api-enviar-imagem-por-url-pro.md` | `api/api-oficial-enviar-imagem-por-url.md` |
| Áudio por URL | `api/api-enviar-audio-por-url.md` | `api/api-enviar-audio-por-url-pro.md` | `api/api-oficial-enviar-audio-por-url.md` |
| Vídeo por URL | `api/api-enviar-video-por-url.md` | `api/api-enviar-video-por-url-pro.md` | `api/api-oficial-enviar-video-por-url.md` |
| Documento por URL | `api/api-enviar-documento-por-url.md` | `api/api-enviar-documento-por-url-pro.md` | `api/api-oficial-enviar-documento-por-url.md` |
| Arquivo anexado à requisição (multipart) | `api/api-enviar-arquivo.md` | `api/api-enviar-arquivo.md` | ❌ |
| Áudio em Base64 | ❌ | `api/api-enviar-audio-base64-pro.md` | ❌ |
| Mensagem de lista | `api/api-mensagem-de-lista.md` | `api/api-mensagem-de-lista-pro.md` | `api/api-oficial-mensagem-de-lista.md` |
| Botão Quick Reply | `api/api-botao-quick-reply.md` | `api/api-botao-quick-reply-pro.md` | `api/api-oficial-botao-quick-reply.md` |
| Botão URL | `api/api-botao-url.md` | `api/api-botao-url-pro.md` | `api/api-oficial-botao-url.md` |
| Botão Copia e Cola | `api/api-botao-copia-e-cola.md` | `api/api-botao-copia-e-cola-pro.md` | ❌ |
| Botão Ligação | ❌ | `api/api-botao-ligacao-pro.md` | ❌ |
| Botão Pix | ❌ | `api/api-botao-pix-pro.md` | ❌ |
| Botão Carrossel | ❌ | `api/api-botao-carrossel.md` | ❌ |
| Texto para grupo | `api/api-mensagem-para-grupos.md` | `api/api-mensagem-para-grupos-pro.md` | ❌ |
| Mídia por URL para grupo | ❌ | `api/api-enviar-imagem-por-url-para-grupos-pro.md`, `api/api-enviar-audio-por-url-para-grupos-pro.md`, `api/api-enviar-video-por-url-para-grupos-pro.md`, `api/api-enviar-documento-por-url-para-grupos-pro.md`, `api/api-enviar-arquivo-por-url-para-grupos-pro.md` | ❌ |
| "Digitando…" | `api/api-digitando.md` | `api/api-digitando-pro.md` | `api/api-oficial-digitando.md` |
| "Gravando…" | `api/api-gravando.md` | `api/api-gravando-pro.md` | ❌ |
| Cartão de contato | `api/api-enviar-contato.md` só pela tabela de `api/bibliotecas.md` e pela página da seção (`api/api-mensagem.md`, que marca Básica e Pro); o selo do artigo diz só Pro: confirme com o Suporte | `api/api-enviar-contato.md` (selo do artigo e página da seção; a tabela de `api/bibliotecas.md` marca ❌) | ❌ |
| Figurinha | ❌ | `api/api-enviar-figurinha.md` | `api/api-enviar-figurinha.md` |
| Status (texto, imagem, vídeo) | ❌ | `api/api-enviar-status-de-texto.md`, `api/api-enviar-status-de-imagem.md`, `api/api-enviar-status-de-video.md` | ❌ |
| Modo Alternativo (chat externo por link) | ❌ | ❌ | `api/api-modo-alternativo-enviar-link.md`, `api/api-modo-alternativo-mensagem-de-texto.md`, `api/api-modo-alternativo-enviar-arquivo-por-url.md`, `api/api-modo-alternativo-enviar-arquivo.md` (a tabela de `api/bibliotecas.md` lista três chamadas; a de arquivo do computador, este último, não está nela) |

O que muda de uma coluna para a outra, além do endereço (leia o artigo, isto é só o alerta):

- **Mídia por URL.** Na Básica há um endereço por tipo de arquivo e o payload leva `mimeType` (menos o de vídeo, que só traz `number`, `body` e `caption`). Na Pro há um endereço só para todos os tipos (`sendUrlFilesWhatsmeowPRO`) e na Oficial outro só (`official/sendMediaByURL`); nas duas o payload leva `type`. Copiar o payload de uma para a outra não funciona.
- **Nomes de campo.** Lista na Básica usa `body`, `buttonLabel`, `options`; na Pro usa `Desc`, `ButtonText`, `TopText`, `List`; na Oficial usa `type`, `header`, `body`, `footer`, `action`. Botões Quick Reply, URL, Copia e Cola, Ligação e Pix na Pro usam `phone` no lugar de `number`; o Carrossel da Pro usa `number`.
- **Botões.** Dependem também da opção **Botões** habilitada no plano, separada da **API Externa** (`api/pre-requisitos-botoes.md`). O revendedor marca as duas em **Configurações › Planos** e escolhe a biblioteca no campo **API Não Oficial**, em **Configurações › Empresas › abrir a empresa › aba Avançado** (`revendedor/recursos/como-habilitar-botoes-api.md`). Na Básica, os artigos avisam que a chamada não abre atendimento nem grava a mensagem no painel. Na Pro, avisam que resposta de sucesso não garante a entrega.
- **`openTicket` e `queueId`.** O efeito sobre o atendimento muda de artigo para artigo (até entre os dois artigos de template da Oficial). Explique à pessoa o que o artigo daquela chamada diz.

## 3. Envio pelos outros canais

| Operação | Instagram | Facebook | WebChat | Chat Externo |
|---|---|---|---|---|
| Mensagem de texto | `api/api-instagram-mensagem-de-texto.md` | `api/api-facebook-mensagem-de-texto.md` | `api/api-webchat-mensagem-de-texto.md` | `api/api-chat-externo-mensagem-de-texto.md` |
| Imagem por URL | `api/api-instagram-enviar-imagem-por-url.md` | `api/api-facebook-enviar-imagem-por-url.md` | não documentado | `api/api-chat-externo-enviar-arquivo-por-url.md` |
| Áudio por URL | `api/api-instagram-enviar-audio-por-url.md` | `api/api-facebook-enviar-audio-por-url.md` | não documentado | `api/api-chat-externo-enviar-arquivo-por-url.md` |
| Vídeo por URL | `api/api-instagram-enviar-video-por-url.md` | `api/api-facebook-enviar-video-por-url.md` | não documentado | `api/api-chat-externo-enviar-arquivo-por-url.md` |
| Documento por URL | `api/api-instagram-enviar-documento-por-url.md` | `api/api-facebook-enviar-documento-por-url.md` | não documentado | `api/api-chat-externo-enviar-arquivo-por-url.md` |
| Arquivo anexado (multipart) | não documentado | não documentado | `api/api-webchat-enviar-arquivo.md` | `api/api-chat-externo-enviar-arquivo.md` |
| Mensagem de lista | `api/api-instagram-mensagem-de-lista.md` | `api/api-facebook-mensagem-de-lista.md` | `api/api-webchat-mensagem-de-lista.md` | `api/api-chat-externo-mensagem-de-lista.md` |
| Botão Quick Reply | `api/api-instagram-botao-quick-reply.md` | `api/api-facebook-botao-quick-reply.md` | `api/api-webchat-botao-quick-reply.md` | `api/api-chat-externo-botao-quick-reply.md` |
| Template | não documentado | não documentado | não documentado | não documentado |
| Grupos | não documentado | não documentado | não documentado | não documentado |

- **Instagram e Facebook:** o campo `number` não é telefone; é o identificador do contato no canal, o `sender` que chega no webhook. O artigo exige a janela de atendimento aberta.
- **WebChat:** o destinatário é o `sessionId` do visitante. Nos artigos de texto e de arquivo ele vai no campo `sessionId`; nos de lista e de botão Quick Reply, no campo `number` (ou o `ticketId` no lugar dele). O artigo de texto exige o ticket aberto ou pendente; os de lista e de botão, que o visitante já tenha aberto o chat do site.
- **Chat Externo:** o destinatário é o `ticketId` (o `chamadoId` do webhook). Criar ticket por API nessa conexão é recusado (`api/api-criar-ticket.md`).
- **Publicar ou agendar no Instagram (post, carrossel, Reels, Story):** seção própria, `api/api-publicacoes.md`, com nove artigos de selo **Instagram**. Criar, para sair na hora, num horário agendado ou ficar como rascunho: `api/api-criar-publicacao-no-instagram.md`. Publicar na hora um rascunho, uma agendada ou uma que falhou: `api/api-publicar-agora-no-instagram.md`. Listar, obter, atualizar e apagar: `api/api-listar-publicacoes-do-instagram.md`, `api/api-obter-uma-publicacao-do-instagram.md`, `api/api-atualizar-publicacao-do-instagram.md`, `api/api-deletar-publicacao-do-instagram.md`. Contas que podem publicar: `api/api-listar-contas-do-instagram.md`. Subir a mídia e receber o endereço público dela: `api/api-enviar-midia-para-publicacao-do-instagram.md` (formulário, campo `file`). Legenda escrita pela IA da empresa: `api/api-gerar-legenda-do-instagram-com-ia.md`.
- **Publicações, atenção (está nos artigos):** a mídia tem de estar num endereço público `https://`; a publicação é feita em segundo plano, e o resultado se consulta pelo `id` (`status` `publicada`, com o `permalink`, ou `falhou`, com o motivo em `erro`); sem `conta`, vale a conta da Conexão do token; atualizar troca a publicação inteira pelo que vai no payload; apagar não tira do Instagram o que já foi publicado; a Meta aceita até 100 publicações pela API por conta a cada 24 horas.

## 4. Templates

| Situação | Artigo | Selo |
|---|---|---|
| Template com variáveis, cabeçalho ou botões (Oficial direta) | `api/api-oficial-mensagem-template.md` | Oficial |
| Template sem variável (Oficial direta) | `api/api-oficial-mensagem-template-sem-variavel.md` | Oficial |
| Template sem variável pelo Hub | `api/api-oficial-template-sem-variavel-hub.md` | Oficial Hub |
| Template com variável ou customizado pelo Hub | não documentado | |
| Template pela conexão WhatsApp Gupshup | `api/api-gupshup-mensagem-template.md` | Gupshup |
| Template do agente RCS (provedor Gupshup) | `api/api-rcs-mensagem-template.md` | RCS |
| Listar os templates da conexão, com filtro | `api/api-listar-mensagens-template-meta.md` | Oficial |
| Listar todos os templates cadastrados na Meta | `api/api-listar-todas-mensagens-template-meta.md` | Oficial |
| Obter um template | `api/api-obter-uma-mensagem-template-meta.md` | Oficial |
| Criar um template | `api/api-criar-mensagens-template-meta.md` | Oficial |
| Básica e Pro | ❌ (não há template nas bibliotecas por QR Code) | `api/bibliotecas.md` |

O nome e o idioma do template têm de ser idênticos aos aprovados; os componentes do payload seguem o que existe no template aprovado, na ordem das variáveis. Redigir o texto do template é assunto da skill `cmv-mensagens`.

**Template de Autenticação.** A criação aceita `category` `AUTHENTICATION` (`api/api-criar-mensagens-template-meta.md`), mas o artigo não traz campo próprio dessa categoria: os botões que ele descreve são `QUICK_REPLY`, `URL` e `PHONE_NUMBER`. A nota de 04/12/2026 (`recursos/atualizacoes-2026-12-04.md`, WS-30.361.0) diz que, na tela **NOVO TEMPLATE**, a categoria **Autenticação** tem formulário próprio: corpo fixo (*"{{1}} é o seu código de verificação."*), **Incluir o aviso de segurança**, **Validade do código** e o texto do botão de copiar o código, sem cabeçalho, mídia nem botões de resposta. Nenhum artigo da API traz os campos desse formulário: não documentado como criar um template de Autenticação por API, nem como o código vai no envio (`api/api-oficial-mensagem-template.md` descreve o botão `copy_code` sem citar essa categoria). O caminho documentado é criar pela tela.

**Reenvio automático do template enviado pela API.** Na API Oficial, o template enviado pela API de mensagens que a Meta não entrega é enviado de novo sozinho, até 2 vezes, em 30 segundos e em 3 minutos. A opção **Reenvio automático do template enviado pela API** fica em **Configurações › Opções › Automação**, seção **Mensagens automáticas**; em **Desabilitado**, a falha fica registrada no atendimento e nada é reenviado (`recursos/mensagens-automaticas-em-configuracoes.md`). Da nota de 01/12/2026 (`recursos/atualizacoes-2026-12-01.md`, WS-30.322.0): a opção vem em **Habilitado**, e na conversa o balão da falha reenvia o template, até no atendimento encerrado. Os dois artigos de template da Oficial direta (`api/api-oficial-mensagem-template.md`, `api/api-oficial-mensagem-template-sem-variavel.md`) trazem o reenvio por chamada: `reenviarSeFalhar` em `false` faz aquele envio não ser repetido; sem o campo, vale o reenvio de até 2 vezes. Os mesmos artigos trazem `aguardarConfirmacao` (`true` espera até 30 segundos; ou um número de 1 a 60 segundos): a resposta vem com `confirmacao` e, nela, a `situacao` (`entregue`, `lida`, `enviada`, `aguardando` ou `falhou`, com o `motivo`); sem o campo, a chamada responde antes de se saber da entrega. O artigo do template pelo Hub não traz esses campos. Nenhuma fonte diz se o reenvio gera aviso; a falha da entrega chega ao webhook da conexão quando o status das mensagens está ligado (seção 7). Para quem integra: antes de programar uma repetição própria do mesmo template, mande `reenviarSeFalhar` em `false` ou saiba como está a opção da empresa (inferência: as duas repetições se somariam).

## 5. Operações que não dependem da conexão (selo Todas)

O artigo é o mesmo para Básica, Pro e Oficial. Ainda assim o token decide a empresa e, em várias chamadas, a conexão afetada. A exceção é do revendedor: com token da empresa do Super Admin, as chamadas de criar Setor, usuário, fluxo, resposta rápida e tag e a de listar respostas rápidas agem na empresa indicada em `companyId`, e a de atualizar usuário alcança o usuário de qualquer empresa (seção 5 de `references/api-administrativa.md`).

### Tickets

| Operação | Artigo | Atenção (está no artigo) |
|---|---|---|
| Criar ticket | `api/api-criar-ticket.md` | Usa `contactId`; se o contato já tem ticket na conexão, devolve o existente. |
| Obter um ticket | `api/api-obter-um-ticket.md` | GET com o `ticketId` no endereço; só leitura, não muda nada no ticket. |
| Mudar status, Setor ou atendente de **um** ticket (transferir um atendimento) | `api/api-atualizar-ticket.md` | É por aqui que se transfere um ticket só. Ao transferir, aceita `notaDeTransferencia` (até 1000 caracteres), gravada como mensagem interna para quem recebe; o cliente não recebe. No encerramento, aceita o retorno ao mesmo atendente (`retornoAoAtendente`, `minutosDoRetorno`, `setorDeTransbordoId`). |
| Transferir **todos** os tickets da conexão para um Setor | `api/api-transferir-tickets-para-um-setor.md` | Move todos, inclusive encerrados; não há filtro. |
| Transferir todos os tickets de uma conexão para outra | `api/api-transferir-tickets-entre-conexoes.md` | Migração em bloco. |
| Entregar um atendimento a um operador pelo rodízio | `api/api-distribuir-atendimento-por-rodizio.md` | Ninguém disponível não é erro: o artigo diz que a chamada responde que não distribuiu e o atendimento vai para o Setor de transbordo do rodízio, quando ele tem um. A nota de 21/11/2026 (`recursos/atualizacoes-2026-11-21.md`) trouxe ao cadastro do rodízio a opção **Aguardar na mesma fila e redistribuir assim que um desocupa**: com ela, o atendimento fica em Aguardando no mesmo Setor, sem ir para outro, e é entregue quando alguém desocupa. Nenhum artigo de rodízio da API (distribuir, listar, relatório) cita a opção nem o que a chamada responde com ela ligada. Se a nota e o artigo divergem, vale a nota, a partir da versão que ela cita (WS-30.149.0; a instalada aparece no fim do menu do ícone do perfil): diga a data e mande a pessoa testar no rodízio dela. |
| Encerrar um ticket | `api/api-encerrar-ticket.md` | |
| Encerrar vários tickets | `api/api-encerrar-ticket-em-massa.md` | Em bloco, por status e Setor. |
| Apagar ticket | `api/api-apagar-ticket.md` | Apaga as mensagens junto; não há como desfazer. |
| Listar tickets com os filtros do painel | `api/api-listar-tickets-do-painel.md` | GET com corpo; exige `queueIds` e mais um filtro. |
| Buscar tickets por tags, situação, Setor e tempo parado | `api/api-buscar-tickets-por-filtro.md` | |
| Listar tickets de um contato | `api/api-listar-tickets-do-contato.md` | |
| Listar tickets que têm uma tag | `api/api-listar-contatos-por-tag.md` | Sem `tagid`, devolve todos os tickets da empresa. |
| Mensagens de um ticket | `api/api-listar-mensagens-do-ticket.md` | Páginas andam para trás no tempo; notas internas vêm no meio. |
| Mensagens de um protocolo | `api/api-listar-mensagens-por-protocolo.md` | |
| Mensagem interna (só a equipe vê) | `api/api-mensagem-interna.md` | |
| Trazer para o histórico as conversas de outro sistema (sem enviar ao contato) | `api/api-inserir-mensagem-no-historico-do-ticket.md` | `POST /api/tickets/{ticketId}/insertMessage`, uma mensagem por chamada. `fromMe` diz quem escreveu (`false`, o contato); `originalAt` é quando aconteceu (sem ele, vale o momento da chamada; data no futuro é recusada). O mesmo `externalId` no mesmo ticket devolve a mensagem que já existe, sem gravar outra: é o que deixa repetir a importação sem duplicar. Arquivo por `mediaUrl` público, até 20 MB, com `mediaType` (lista no artigo). Só na nota de 04/12/2026 (`recursos/atualizacoes-2026-12-04.md`, WS-30.361.0): a mensagem inserida não dispara webhook nem robô. |
| Janela de atendimento | `api/api-janela-de-atendimento.md`, `api/api-janela-de-atendimento-pelo-numero.md` | |

### Contatos

| Operação | Artigo | Atenção (está no artigo) |
|---|---|---|
| Criar contato | `api/api-criar-contato.md` | Não confere o número no WhatsApp. |
| Criar contato validando o número | `api/api-criar-contato-com-validacao.md` | Selo **Básica, Pro**; na Oficial ❌. |
| Validar se um número existe no WhatsApp | `api/api-validar-contato.md` | Selo **Básica, Pro**; depende de duas configurações do painel. |
| Obter um contato pelo número | `api/api-obter-um-contato.md` | |
| Atualizar contato | `api/api-atualizar-contato.md` | Pelo `id`; `extraInfo` substitui o conjunto inteiro. |
| Listar contatos | `api/api-listar-contatos.md` | |
| Listar contatos de uma tag | `api/api-listar-contatos-de-uma-tag.md` | |
| Apagar **todos** os contatos | `api/api-deletar-todos-os-contatos.md` | Destrutivo. Nunca sugira sem a pessoa pedir exatamente isso. |

### Tags

| Operação | Artigo | Atenção (está no artigo) |
|---|---|---|
| Adicionar tags a um ticket, mantendo as que já estão | `api/api-adicionar-tags-ao-ticket.md` | Tag de raia do Kanban tira a raia anterior. |
| Remover tags de um ticket | `api/api-remover-tags-do-ticket.md` | |
| Definir as tags de um ticket (substitui todas) | `api/api-atualizar-tags-do-ticket.md` | As que não forem enviadas são removidas. |
| Listar tags da empresa | `api/api-listar-tags-da-empresa.md` | Filtros na URL. |
| Criar tag no cadastro | `api/api-criar-tag.md` | Criar não aplica a tag a nenhum ticket. |
| Apagar tag do cadastro | `api/api-deletar-tag.md` | Apaga da empresa inteira; não é "tirar do ticket". |

### CRM

A versão do CRM da empresa decide o conjunto de artigos: os de `/crm/v2/` exigem o CRM novo ativado, e os "V1" exigem o CRM antigo. A versão é escolhida em **Configurações › Opções › Vendas**, seção **CRM**, campo **Versão do CRM** (`recursos/vendas-em-configuracoes.md`).

| Operação | CRM novo | CRM antigo (V1) |
|---|---|---|
| Descobrir ids de funil e raia | `api/api-listar-funis.md` | não documentado |
| Criar oportunidade | `api/api-criar-oportunidade.md` | `api/api-criar-oportunidade-v1.md` |
| Atualizar oportunidade | `api/api-atualizar-oportunidade.md` | `api/api-atualizar-oportunidade-v1.md` |
| Mover de raia | `api/api-mover-oportunidade-de-raia.md` | não documentado |
| Listar oportunidades | `api/api-listar-oportunidades.md` | não documentado |
| Obter uma oportunidade | `api/api-obter-uma-oportunidade.md` | não documentado |
| Apagar oportunidade | `api/api-deletar-oportunidade.md` | `api/api-deletar-oportunidade-v1.md` |
| Origens de venda e motivos de perda | `api/api-listar-origens-de-venda.md`, `api/api-listar-motivos-de-perda.md` | não documentado |

**Rodízio como responsável da oportunidade.** No lugar do `userId`, a criação aceita `rodizioId`, o ID de um rodízio cadastrado (a lista sai de `api/api-listar-rodizios.md`), com o atendimento em `ticketId` ou só o `contactId`, que vale pelo atendimento aberto mais recente do contato. O atendimento é distribuído com as regras do rodízio, e a oportunidade nasce com quem o recebeu; sem ninguém disponível, ela nasce sem responsável. `userId` e `rodizioId` juntos são recusados. `forcar` em `true`, só com `rodizioId`, redistribui o atendimento que já tem dono; sem ele, o atendimento e a oportunidade ficam com quem já atendia. Vale no CRM novo e no V1 (`api/api-criar-oportunidade.md`, `api/api-criar-oportunidade-v1.md`); só o artigo do CRM novo diz que também são recusados o `rodizioId` sem atendimento e o rodízio que não existe.

### Produtos e estoque

| Operação | Artigo | Atenção (está no artigo) |
|---|---|---|
| Listar produtos; obter um pelo id, pelo SKU ou pelo código de barras | `api/api-listar-produtos.md`, `api/api-obter-um-produto.md`, `api/api-obter-um-produto-pelo-sku.md`, `api/api-obter-um-produto-pelo-codigo-de-barras.md` | Pelo código de barras: o código vai no endereço, espaços e maiúsculas não contam, e código que não existe na empresa é recusado. A lista (cuja busca `searchParam` também acha pelo código de barras) e as três consultas trazem `codigoDeBarras`. |
| Criar, atualizar e apagar produto | `api/api-criar-produto.md`, `api/api-atualizar-produto.md`, `api/api-deletar-produto.md` | Criar e atualizar aceitam `sku`, `codigoDeBarras` (nenhum dos dois se repete na empresa) e, só no PDV, os campos do cadastro completo (preço riscado, custo, categoria, variações, adicionais, venda a granel e em pack). Atualizar acha o produto pelo `id`, obrigatório, e o saldo não muda por ela, nem com `estoque` no corpo: o saldo anda pela movimentação de estoque. Criar aceita o saldo inicial em `estoque`. A nota de 12/12/2026 (`recursos/atualizacoes-2026-12-12.md`, WS-30.488.0) diverge do artigo: diz que a integração atualiza o produto pelo SKU ou pelo código de barras, sem o código interno, cria o que não existe, manda a categoria pelo nome e pode mandar o saldo na atualização (entra no histórico como **Ajuste (contagem)**, motivo *Sincronização pela API*). O artigo não traz como fazer nada disso: não monte o pedido com campos que ele não traz; diga a data da nota e mande confirmar com o Suporte. |
| Lançar e listar movimentações do estoque | `api/api-lancar-movimentacao-no-estoque.md`, `api/api-listar-movimentacoes-do-estoque.md` | Exclusivas do PDV. Com os **Estoques por loja**, `estoqueId` escolhe a loja; sem ele, o lançamento entra na loja padrão. |
| Lojas do estoque e transferência entre lojas | `api/api-listar-as-lojas-do-estoque.md`, `api/api-transferir-estoque-entre-lojas.md` | Selo Todas, exclusivas do PDV. A lista traz também de qual loja a venda baixa; sem saldo na loja de origem, ou com loja desativada, a transferência é recusada. |

### Agendamento, fluxos e apoio

| Operação | Artigo | Atenção (está no artigo) |
|---|---|---|
| Agendar mensagem | `api/api-criar-agendamento.md` | Exige `contactId`, `userId` e `whatsappId`; aceita template para canais oficiais. |
| Listar e obter agendamentos | `api/api-listar-agendamentos.md`, `api/api-obter-um-agendamento.md` | Trazem `situacao` (`pendente`, `enviado`, `erro` ou `nao_enviado`) e `erroMotivo`; a de obter traz também `status`, o mesmo estado em maiúsculas. `nao_enviado` é o agendamento que não saiu porque o contato está na Blacklist: não conta como `erro`, e o motivo vem em `erroMotivo`. `recursos/blacklist.md` ainda diz que esse agendamento fica com erro, pelo motivo *Número na Blacklist*; a nota de 09/12/2026 (`recursos/atualizacoes-2026-12-09.md`, WS-30.440.0) confirma o artigo da API (**Não enviada**, não mais erro), e a de 07/12/2026 (`recursos/atualizacoes-2026-12-07.md`, WS-30.399.0) dá um exemplo de motivo, *"Não enviado – blacklist (só disparos)"*. Pela nota de 04/12/2026 (`recursos/atualizacoes-2026-12-04.md`, WS-30.361.0), fica com erro o que não tem como chegar pelo canal escolhido. Os artigos da API não dizem o texto que vem em `erroMotivo`. |
| Atualizar agendamento | `api/api-atualizar-agendamento.md` | Só o que ainda não foi enviado. |
| Apagar agendamento | `api/api-deletar-agendamento.md` | Só os criados pela API. |
| Iniciar um fluxo do FlowBuilder | `api/api-iniciar-um-fluxo-do-flowbuilder.md`, `recursos/gatilho-via-api.md` | O `queueId` é o do Setor vinculado ao fluxo; o ticket vai para Aguardando. |
| Iniciar um fluxo do Typebot | `api/api-iniciar-um-fluxo-do-typebot.md` | |
| Listar fluxos | `api/api-listar-fluxos.md` | |
| Testar token e listar conexões | `api/api-status-das-conexoes.md` | A resposta traz o token de cada conexão: não exibir nem guardar em log. |
| Listar Setores (ids para `queueId`) | `api/api-listar-setores-da-empresa.md` | |
| Listar usuários (ids para `userId`) | `api/api-listar-usuarios-da-empresa.md` | |
| Recesso da empresa: obter; programar, ligar ou desligar | `api/api-obter-o-recesso-da-empresa.md`, `api/api-atualizar-o-recesso-da-empresa.md` | Selo Todas. Atualizar muda só os campos enviados (`{"ligado": false}` sozinho desliga e mantém o resto). Ligado, responde a clientes de verdade: quem escrever para qualquer Conexão, do `inicio` até a véspera da `volta`, recebe a `mensagem`. O exemplo do artigo vai com `false`, mas grava as datas e o texto dele no lugar dos da empresa: troque antes. Os avisos vão para o Webhook do recesso (seção 7). |

### Quadro de atendimentos, Reservas, Consultório, Tarefas, Equipe e Blacklist

| Grupo | Artigos (a página da seção lista todos) | Atenção (está no artigo) |
|---|---|---|
| Quadro de atendimentos: quadros, colunas, regras, atendimentos do quadro (mover de coluna, fixar no topo, trocar a tag), mensagem a todos os atendimentos de um atendente | `api/api-quadro-de-atendimentos.md`; por exemplo `api/api-listar-quadros.md`, `api/api-listar-atendimentos-do-quadro.md`, `api/api-mover-atendimento-de-coluna.md`, `api/api-enviar-mensagem-a-todos-os-atendimentos-de-um-atendente.md`, `api/api-conferir-quem-recebe-a-mensagem-a-todos-os-atendimentos-de-um-atendente.md` | Selo Todas. A mensagem a todos é envio em bloco: vai aos atendimentos **abertos** do atendente numa Conexão (`whatsappId` obrigatório), cada contato vira um agendamento, o máximo é de 5.000 contatos por envio e, na API Oficial, vai o `template` no lugar do `body`. Entregue antes a chamada de conferir, que só conta quem recebe; nela, `queueIds` e `whatsappIds` fora dos colchetes são ignorados. |
| Reservas: reservas e séries, situação, horários e noites livres, ofertas, recursos, pacotes, relatório | `api/api-reservas.md`; por exemplo `api/api-criar-reserva.md`, `api/api-listar-horarios-livres-das-reservas.md`, `api/api-listar-reservas.md` | Selo Todas. |
| Reserva de mesa do salão (PDV): criar, listar, obter, atualizar e mudar a situação; mesas e comandas | `api/api-criar-reserva-de-mesa.md`, `api/api-listar-reservas-de-mesa.md`, `api/api-obter-uma-reserva-de-mesa.md`, `api/api-atualizar-reserva-de-mesa.md`, `api/api-atualizar-a-situacao-de-uma-reserva-de-mesa.md`, `api/api-listar-mesas-e-comandas.md` | Selo Todas. É outro recurso, não o módulo Reservas: endereço `/api/pdv/reservas`. A mesma mesa recusa reservas que se cruzam, entre pendentes e confirmadas, e a listagem devolve `inicio` e `fim` em UTC. Quem reserva por um formulário de site quase nunca é contato: mande `clienteNome` e `clienteTelefone` (o `number` é para telefone de contato; o artigo não diz o que acontece com `number` de quem não é contato). Para saber o que está livre antes de reservar: `api/api-obter-a-disponibilidade-das-mesas.md` (as mesas livres agora ou num `inicio` com `duracao`; confira o `dentroDoHorario`, que vem `false` com o salão fechado, e as mesas continuam em `livres`; sem fuso no `inicio`, vale o horário do servidor da plataforma) e `api/api-obter-a-agenda-das-mesas.md` (as reservas e os horários `livres` de cada mesa num `dia`, já na hora da loja). A lista de mesas e comandas traz `reservaAgora` e `proximaReserva`. |
| Consultório: pacientes, consultas (marcar, remarcar, status), horários livres, profissionais, salas, serviços, convênios | `api/api-consultorio.md`; por exemplo `api/api-marcar-consulta.md`, `api/api-listar-horarios-livres-do-consultorio.md`, `api/api-buscar-pacientes.md` | Selo Empresa: só o Token da Empresa (seção 6). |
| Tarefas: obter uma, comentários, anexos e conflitos de agenda | `api/api-obter-uma-tarefa.md`, `api/api-listar-comentarios-da-tarefa.md`, `api/api-criar-comentario-na-tarefa.md`, `api/api-listar-anexos-da-tarefa.md`, `api/api-anexar-arquivo-na-tarefa.md`, `api/api-deletar-anexo-da-tarefa.md`, `api/api-conferir-conflitos-de-agenda.md` | As outras chamadas de Tarefas estão em `api/api-tarefas.md`. Conferir conflitos (`POST /api/tasks/conflitos`, selo Todas) só confere, não grava; criar, atualizar e concluir a tarefa que se repete também devolvem `conflitosDeAgenda`, só como aviso. |
| Marcar pelo link de agendamento, de fora do painel: horários livres, código de confirmação por WhatsApp, confirmar o número e marcar | `api/api-links-de-agendamento.md`; `api/api-obter-os-horarios-livres-de-um-link-de-agendamento.md` (`GET /api/agendar-publico/{codigoDoLink}`), `api/api-enviar-o-codigo-de-confirmacao-pelo-link-de-agendamento.md` (`POST …/codigo`), `api/api-confirmar-o-numero-do-cliente-pelo-link-de-agendamento.md` (`POST …/confirmar`), `api/api-marcar-um-horario-pelo-link-de-agendamento.md` (`POST /api/agendar-publico/{codigoDoLink}`) | Selo Todas, mas **públicas: vão sem token e sem Conexão**, só com o código do link (o fim de `/agendar/<código>`); o código entregue não leva `Authorization`. Com o link **Pausado**, não respondem. Os horários vêm no fuso da empresa (`fuso`), período de até 31 dias, até 120 leituras por minuto. Com `confirmarTelefone` em `true`, marcar exige a `prova`, que sai de enviar o código (vale 10 minutos; outro só depois de 1 minuto; até 5 por hora por número no link) e confirmar o número (a `prova` vale 30 minutos, para aquele telefone e uma marcação; no quinto erro o código é bloqueado). Marcar: até 3 reuniões por telefone no link, 10 marcações por minuto e 20 por hora do mesmo endereço de rede, 60 por hora no link; horário que não está livre é recusado, e a reunião entra nas **Tarefas** de quem atende. |
| Página própria do link de agendamento (HTML, CSS e JS da empresa, no botão **Página pública**) | `recursos/links-de-agendamento.md` | Na página publicada, o JS recebe em `window.__AGENDAMENTO__` o endereço da API pública do link, no campo `api`; chamado com `?de=AAAA-MM-DD&ate=AAAA-MM-DD`, ele devolve os dias do período com os horários livres. A tela manda usar a "API pública (Agendamento público, na documentação da API)"; nos índices da API, a seção se chama **Links de Agendamento** (linha acima). O artigo do link não diz que o endereço de `api` é o mesmo `GET /api/agendar-publico/{codigoDoLink}` (inferência: os filtros `de` e `ate` são os mesmos). Mande partir do modelo inicial do editor, que já traz o tratamento do horário que outra pessoa pegou antes. |
| Link de login automático de uma pessoa da Equipe (abre o painel já logado, também em iframe) | `api/api-gerar-link-de-login-automatico.md` | Só o Token da Empresa; exige **Ligar o login automático** em **Configurações › Opções › Integrações e segurança**, seção **Segurança**; chamar do servidor, nunca do navegador. |
| Blacklist (número bloqueado na empresa inteira, em todas as conexões): bloquear, atualizar, desbloquear, um por vez ou em massa; consultar por número, por id ou verificar um envio; listar, resumo, tentativas de contato e auditoria | `api/api-blacklist.md`; `api/api-bloquear-numero.md`, `api/api-atualizar-bloqueio.md`, `api/api-desbloquear-numero.md`, `api/api-bloquear-e-desbloquear-numeros-em-massa.md`, `api/api-obter-o-bloqueio-de-um-numero.md`, `api/api-obter-bloqueio-pelo-id.md`, `api/api-verificar-numero-na-blacklist.md`, `api/api-listar-numeros-da-blacklist.md`, `api/api-obter-o-resumo-da-blacklist.md`, `api/api-listar-tentativas-de-contato-de-um-numero.md`, `api/api-listar-auditoria-da-blacklist.md` | Selo Todas. Bloquear exige `numero` e `motivo` e vale na hora, em todas as conexões. O **`tipo`** decide o que é barrado: `total` (o padrão: a mensagem e a ligação do número não abrem atendimento, e nada é enviado a ele), `disparos` (a pessoa continua sendo atendida; só não recebe campanhas, remarketing, mensagens agendadas nem automações que iniciam conversa) ou `personalizado` (só o que estiver em `itens`: `campanhas`, `remarketing`, `agendadas`, `automacoes`). Número já bloqueado é recusado, a não ser com `?atualizar=1`; o que já esteve na lista volta no mesmo registro, como `total` se o `tipo` não vier. `validoAte` dá prazo; sem ele, vale até alguém desbloquear. Atualizar, obter pelo id e desbloquear são pelo `bloqueioId` (seção 8); desbloquear aceita `motivo` e `userId` no corpo (o `DELETE` em `/api/blacklist/{bloqueioId}` faz o mesmo). Em massa (`POST /api/blacklist/lote`): até 1.000 números por chamada, `acao` `bloquear` ou `desbloquear`, um resultado por registro. Para decidir um envio, não basta `bloqueado`: olhe `tipo` e `itens`, ou use a verificação com `envio` (`atendimento`, `campanhas`, `remarketing`, `agendadas` ou `automacoes`), que responde se aquele envio está barrado agora. A auditoria mudou de endereço para `/api/blacklist/auditoria` (o antigo, `/api/blacklist/eventos`, responde igual). Sem `userId`, o autor na auditoria é a empresa. O que a chamada de envio da API responde para um número bloqueado não está documentado (seção "Número na Blacklist" do `SKILL.md`). |

PDV, Projetos, Chat Interno, Gravações, Rodízios, E-mail, Respostas Rápidas, Campanhas e Extras: veja a seção correspondente em `INDICE-api.md`. Algumas chamadas dessas seções, com o que os artigos avisam:

- **Loja do PDV e a situação da loja** (selo Todas): `api/api-obter-a-loja-do-pdv.md`, `api/api-atualizar-a-loja-do-pdv.md`, `api/api-obter-a-situacao-da-loja-do-pdv.md`, `api/api-atualizar-a-situacao-da-loja-do-pdv.md`. Atualizar a loja muda só o que vier no corpo, mas a lista de horários substitui a anterior: mande os sete dias, porque o dia que não vem fica aberto o dia todo. Fechar pela situação vale na hora: o cliente vê **Fechado** e não faz pedido, nem pelo QR Code da mesa; para reabrir, `{"aberta": true}`. O fechamento e a reabertura saem no Webhook do Cardápio Digital (`cardapio-pausado`, `cardapio-reaberto`).
- **Cupons de desconto do Cardápio digital** (selo Todas): `api/api-criar-cupom-de-desconto.md`, `api/api-listar-cupons-de-desconto.md`, `api/api-atualizar-cupom-de-desconto.md`, `api/api-deletar-cupom-de-desconto.md`. Não devolva ao atualizar o número que veio na consulta: na resposta, o desconto vem multiplicado por 100 e o pedido mínimo em centavos; no corpo, R$ 5,50 é `"5,50"`.
- **Parcelas e sessões do projeto** (selo Empresa, seção 6): criar, listar, atualizar e apagar parcelas, dar baixa, desfazer a baixa (`api/api-desfazer-a-baixa-da-parcela-do-projeto.md`) e gerar o link de pagamento, que com `enviar` em `true` vai ao cliente do projeto pelo WhatsApp (`api/api-gerar-link-de-pagamento-da-parcela-do-projeto.md`); criar, listar, atualizar e apagar sessões e conferir os conflitos da equipe antes de salvar (`api/api-conferir-conflitos-da-sessao-do-projeto.md`, não grava nada). A sessão pode avisar o cliente (`aviso`, em `api/api-criar-sessao-do-projeto.md`); apagar parcela ou sessão não tem volta.
- **Leads de anúncio** (selo Todas, seção CRM do índice): `api/api-criar-lead-de-formulario.md` (o lead de formulário entra e vira contato; o mesmo `externoId` não grava outro), `api/api-listar-leads-para-recuperar.md` e `api/api-criar-lista-de-leads-para-recuperar.md` (a lista vira uma **Lista de Contatos** que pode ir a uma campanha). O webhook de cada lead novo e de cada lista só está na nota de 11/12/2026 (seção 7).

**Confirmar pedido do PDV e o link de pagamento: só na nota.** A nota de 04/12/2026 (`recursos/atualizacoes-2026-12-04.md`, WS-30.361.0) traz, nas Opções do PDV, a opção **Enviar o link de pagamento ao confirmar o pedido**: com uma conta de pagamento escolhida, o link vai sozinho para a conversa do cliente quando o pedido é confirmado "pela equipe, pela IA ou pelo fluxo", menos quando o pedido prevê pagar na entrega ou já está pago. `api/api-confirmar-pedido.md` não cita o link, e a nota não cita a confirmação pela API: não documentado se a chamada também envia. Antes de entregar a chamada de confirmar, mande conferir essa opção (inferência: o cliente pode receber a cobrança). O link gerado pelo Asaas tem aviso no Webhook do PDV, `link-de-pagamento-gerado` (`api/webhook-do-pdv.md`).

## 6. Chamadas que só aceitam o Token da Empresa

São os artigos com `**API:** Empresa` (Projetos, inclusive as parcelas e as sessões, Chat Interno, Gravações, Consultório e o link de login automático). Liste com `python3 scripts/buscar_endpoint.py --conexao empresa --exato` (sem o `--exato`, entram também as de selo Todas). Com o token de uma conexão, a resposta é 401 "Acesso não permitido" (`recursos/token-da-empresa-em-configuracoes.md`).

Essa lista e esse 401 são das chamadas do cliente. Existe uma chamada administrativa do mesmo tipo, **Contar Empresas** (selo `Super Admin (Empresa)` no script, listada com `--conexao admin`): só aceita o Token da Empresa da empresa do Super Admin e, com token de conexão, responde `403` (`revendedor/api/api-admin-contar-empresas.md`).

## 7. Webhooks

| Webhook | Sentido | Onde configurar (como está no artigo) | O que avisa | Artigo |
|---|---|---|---|---|
| Da Conexão | sai do CMV | **Conexões › editar a Conexão › aba Integrações**, campo **Webhook** (há um principal e um secundário: ver abaixo) | Mensagem recebida e enviada, atendimento aberto, encerrado, reaberto ou mexido (Setor, atendente, status) por qualquer caminho, retorno ao mesmo atendente (resposta do cliente ou prazo esgotado), tags, mensagem interna e Registro do atendimento, resposta à avaliação, videochamada, operador convidado | `api/webhooks-da-conexao.md` |
| Do Setor | sai do CMV | **Setores & Chatbot › editar o Setor**, campo **URL do Webhook** | Mensagem recebida e enviada, atendimento que chega ao Setor, tag, mensagem interna e Registro do atendimento, retorno ao mesmo atendente, só dos tickets daquele Setor; os valores de `acao` são outros (`queue_webhook`, `queue_webhook_from_internal`, `queue_webhook_update`) | `api/webhook-de-setor.md` |
| Eventos | sai do CMV | **Configurações › Opções › Integrações e segurança**, seção **Webhooks e integrações** (seção vista na tela em 25/11/2026, WS-30.215.0). `recursos/n8n-via-webhook.md` dá outro caminho: **Configurações > seção Webhook \| Eventos > escolha o evento** | Mensagens internas, TAG, Usuários (status) e CRM, um campo para cada | `api/webhook-eventos.md`, `recursos/webhooks-e-integracoes-em-configuracoes.md` |
| Do funil (CRM) | sai do CMV | **CRM › Funis**, em **Novo funil** ou **Editar funil** | Movimentação de oportunidades daquele funil; o campo `evento` diz qual (`CREATED`, `LANE_CHANGED`, `WON`, `LOST`…). Com segredo gerado, cada aviso vem assinado (HMAC-SHA256, valor começando em `sha256=`) | `recursos/webhook-do-funil.md` |
| Do Chat Interno | sai do CMV | menu **Chat Interno**, ícone **Webhook do chat interno** (botão visto na tela em 25/11/2026, WS-30.215.0, com usuário administrador) | Conversas, mensagens, reações e chamadas da equipe | `api/webhook-do-chat-interno.md` |
| Do PDV | sai do CMV | **Configurações › Opções › Integrações e segurança**, seção **Webhooks e integrações**, **Webhook do PDV** | Pedidos, pagamentos, caixa, estoque (também as lojas de **Estoques por loja** e a transferência entre elas), entrega, setores de produção. Assinado com o Token da Empresa (`X-Assinatura-Pdv`). O evento `pagamento-recusado`, com o motivo em `pagamento.observacao`, só está na nota de 06/12/2026 (`recursos/atualizacoes-2026-12-06.md`, WS-30.390.0), do pagamento dentro da loja: a tabela do artigo não o lista | `api/webhook-do-pdv.md`, `recursos/webhooks-e-integracoes-em-configuracoes.md` |
| Do Cardápio Digital | sai do CMV | o mesmo **Webhook do PDV** | Loja (também fechada e reaberta na hora, pela tela ou pela integração: `cardapio-pausado`, `cardapio-reaberto`), endereços, mesas, comandas, reservas | `api/webhook-do-cardapio-digital.md` |
| De Projetos | sai do CMV | **Configurações › Opções › Integrações e segurança**, seção **Webhooks e integrações**, **Webhook de Projetos** | Projetos, etapas, tarefas e modelos. Assinado com o Token da Empresa (`X-Assinatura-Projetos`) | `api/webhook-de-projetos.md` |
| De E-mail | sai do CMV | **Configurações › Opções › Integrações e segurança**, seção **Webhooks e integrações**, **Webhook de e-mail** | E-mail recebido e enviado (as campanhas em massa têm webhook próprio, o do Mail Marketing). Assinado com o Token da Empresa (`X-Assinatura-Email`) | `api/webhook-de-e-mail.md` |
| Da avaliação pela IA | sai do CMV | **Configurações › Opções › Integrações e segurança**, seção **Webhooks e integrações**, **Webhook da avaliação** | Atendimento avaliado, falha da avaliação, aula gerada, alerta da avaliação; a tela lista também `contato-fora-da-avaliacao` e `contato-de-volta-na-avaliacao` (`recursos/webhooks-e-integracoes-em-configuracoes.md`) | `recursos/webhook-da-avaliacao-pela-ia.md` |
| Do MCP (assistentes de IA) | sai do CMV | **Configurações › Opções › Integrações e segurança**, seção **Webhooks e integrações**, **Webhook do MCP** (só `https://`) | Dez avisos de token, assistente conectado, ação do assistente, aprovação e gestão da plataforma (`token-criado`, `acao-executada`, `aprovacao-pedida`…). Assinado com o Token da Empresa (`X-Assinatura-Mcp`); o nome do evento vem no campo `evento` e no cabeçalho `X-Mcp-Evento`. O artigo não mostra o corpo dos avisos | `api/webhook-do-mcp.md`, `recursos/webhooks-e-integracoes-em-configuracoes.md`; seção 8 de `references/mcp-assistentes-de-ia.md` |
| Da Blacklist | sai do CMV | **Configurações › Opções › Integrações e segurança**, **Webhook da Blacklist**; só o administrador configura | Texto da tela: "Recebe os números bloqueados, alterados e desbloqueados, cada tentativa de contato ignorada e as importações." Eventos listados na tela: `numero-bloqueado`, `bloqueio-alterado`, `numero-desbloqueado`, `tentativa-ignorada`, `importacao-concluida`, `envio-ignorado` (o envio automático que o bloqueio barrou), `bloqueio-expirado` e `lote-concluido` (o lote bloqueado ou desbloqueado pela API). Não há artigo de API: o corpo, o campo que traz o nome do evento e a assinatura não estão documentados | `recursos/webhooks-e-integracoes-em-configuracoes.md`, `recursos/blacklist.md`, `recursos/permissoes-blacklist.md` |
| Das videochamadas sem contato | sai do CMV | **Configurações › Opções › Integrações e segurança**, seção **Webhooks e integrações**, **Webhook das videochamadas sem contato**; o administrador preenche | As salas do menu **Videochamadas e vídeos**, abertas sem atendimento. Texto da tela, citado no artigo: "Recebe a sala aberta e encerrada, a gravação concluída com o endereço do vídeo, a transcrição e o link público." A tela completa: "Os mesmos eventos da videochamada do atendimento, com o nome da sala." (os da videochamada do atendimento estão em `api/webhooks-da-conexao.md`). Não há artigo de API deste webhook: os nomes dos eventos, o corpo e a assinatura dele não estão documentados | `recursos/videochamadas-e-videos.md`, `recursos/webhooks-e-integracoes-em-configuracoes.md` |
| Do atendente afastado | sai do CMV | **Configurações › Opções › Integrações e segurança**, seção **Webhooks e integrações**, **Webhook do atendente afastado** | Férias e afastamentos da equipe e o que a plataforma fez sozinha nos atendimentos. Eventos listados na tela: `afastamento-marcado`, `afastamento-alterado`, `afastamento-encerrado`, `afastamento-excluido`, `atendimento-tratado`, `atendimentos-transferidos`. Não há artigo de API: corpo e assinatura não documentados | `recursos/webhooks-e-integracoes-em-configuracoes.md` |
| Do recesso | sai do CMV | mesma seção, **Webhook do recesso** | O **Recesso da empresa** ligado, alterado ou desligado e cada mensagem de recesso enviada: `recesso-alterado`, `recesso-mensagem-enviada` (eventos listados na tela). Não há artigo de API: corpo e assinatura não documentados | `recursos/webhooks-e-integracoes-em-configuracoes.md` |
| Dos leads de anúncio | sai do CMV | só na nota: **Configurações › Opções › Integrações e segurança** | Só na nota de 11/12/2026 (`recursos/atualizacoes-2026-12-11.md`, WS-30.477.0): cada lead novo de formulário e cada lista de recuperação criada. Nenhum artigo traz o campo, os eventos ou o corpo | `recursos/atualizacoes-2026-12-11.md` |
| Das Reservas | sai do CMV | menu **Reservas**, aba **Webhook** | Reservas feitas, confirmadas, remarcadas ou canceladas, pagamentos, pacotes. Assinado com o Token da Empresa (`X-Assinatura-Reservas`) | `api/webhook-das-reservas.md` |
| Do Consultório | sai do CMV | **Consultório › Cadastros do consultório**, aba **Webhook** (na tela, **WEBHOOK**; aba vista em 25/11/2026, WS-30.215.0) | Consultas, recepção, pagamentos. Assinado com o Token da Empresa (`X-Assinatura-Consultorio`) | `api/webhook-do-consultorio.md` |
| Do Mail Marketing | sai do CMV | **Mail Marketing › Configurações**, campo **Webhook do Mail Marketing** | Envio de campanha, abertura, clique, descadastro. Nome do evento em `X-MailMarketing-Evento`, assinatura em `X-Assinatura-MailMarketing` | `api/webhook-do-mail-marketing.md` |
| Dos Links de agendamento | sai do CMV | menu **Links de agendamento**, bloco **Webhook do agendamento** (um endereço só, para todos os links da empresa) | `link-criado`, `link-alterado`, `link-removido` e `agendamento-criado`. Texto da tela, visto em 25/11/2026 (WS-30.215.0): "Recebe link-criado, link-alterado, link-removido e agendamento-criado (o cliente marcou), assinados com o token da empresa." O artigo não mostra o payload nem o cabeçalho da assinatura, nem diz se o aviso leva o local escolhido em **Locais de atendimento** | `recursos/links-de-agendamento.md` |
| Do Link na Bio | sai do CMV | menu **Link na Bio**, campo **Webhook do Link na Bio** | Cada toque num botão (`link-na-bio-clique`) e cada vez que a página é salva (`link-na-bio-atualizado`). Texto da tela, visto em 25/11/2026 (WS-30.215.0): "Recebe cada toque num botão e cada vez que a página é salva." | `recursos/link-na-bio.md` |
| Dos Serviços | sai do CMV | menu **Serviços**, aba **Webhook**, campo **URL do webhook** (só `https://`) | Ordens de serviço, orçamentos, prova da arte, pagamentos, cobranças, catálogo, avisos e agenda, tudo no mesmo endereço (`ordem-criada`, `orcamento-aprovado`, `pagamento-registrado`, `agendamento-criado`…; a tabela completa está no artigo). O nome do evento vem no cabeçalho `X-Servicos-Evento`. Assinado com o Token da Empresa (`X-Assinatura-Servicos`); sem esse token gerado, os avisos ficam parados. O artigo não mostra o corpo dos avisos | `api/webhook-dos-servicos.md` |
| Webhook Trigger | **entra** no CMV | menu **Webhooks \| Triggers**, **Novo Webhook \| Trigger** | Um sistema externo chama o endereço gerado e inicia um fluxo. Pode exigir autenticação (ver abaixo) | `api/webhook-triggers.md`, `recursos/gatilho-via-webhooks-trigger.md` |
| Administrativo (do revendedor) | sai do CMV | **Configurações › Plataforma**, seção **Configurações Globais**, campo **Webhook de Eventos [Conexões]** | Conexão de qualquer empresa que muda de status e empresa nova criada, no mesmo endereço; o campo `event` separa os dois. Entrega única: aviso não entregue não é guardado. Endereço preenchido e fora do ar pode interromper a plataforma inteira | `revendedor/api/habilitar-webhook-administrativo.md`, `revendedor/api/webhook-admin-alteracao-na-conexao.md`, `revendedor/api/webhook-admin-criacao-de-empresa.md`; seção 6 de `references/api-administrativa.md` |

Apoio: como escolher (`api/qual-webhook-usar.md`), visão geral (`api/webhooks.md`), arquivos recebidos (`api/arquivos-no-webhook.md`), buscar de novo um aviso perdido da Conexão ou do Setor, por até 7 dias (`api/api-listar-entregas-do-webhook-da-conexao.md`), n8n (`recursos/n8n-via-webhook.md`, `recursos/n8n-via-flowbuilder.md`).

### Webhook principal e secundário da Conexão

- `api/webhooks-da-conexao.md` descreve um campo só, **Webhook**, na aba **Integrações** da Conexão.
- `recursos/n8n-via-webhook.md` manda colar a URL em **Conexões > editar > Integrações > Webhook Principal ou Secundário**.
- Pela API, a Conexão tem os campos `webhook` e `webhookb`: "os endereços do webhook principal e do secundário" (`api/api-atualizar-conexao.md`); em `api/api-criar-conexao.md`, `webhookb` é "a URL do seu webhook secundário".
- No WebChat, "o secundário recebe os mesmos eventos, para uma integração paralela" (`recursos/web-chat.md`).
- O texto da opção do status das mensagens diz que o evento `message.update` vai para "o webhook e o webhook B da conexão" (`recursos/webhooks-e-integracoes-em-configuracoes.md`; abaixo).
- **Não documentado:** se nas outras conexões os dois recebem os mesmos avisos, se um é reserva do outro e em que ordem são chamados. Não afirme nada sobre isso. Se a pessoa preencheu os dois e recebe em dobro, apresente como hipótese a conferir, não como causa confirmada.

### Autenticação do Webhook Trigger

Artigos: `api/webhook-triggers.md` (passo 7 em diante) e `recursos/gatilho-via-webhooks-trigger.md`.

- Abaixo da **URL do Webhook**, o bloco **🔐 Autenticação** escolhe como o sistema externo prova quem é. "A requisição que não passar volta 401 e não dispara o fluxo." Grava-se em **SALVAR AUTENTICAÇÃO**.

| Tipo | O que se preenche (do artigo) |
|---|---|
| **Nenhuma (só a URL)** | Nada: quem tem o endereço dispara o fluxo |
| **Basic Auth** | **Usuário**, sem dois-pontos, e **Senha**, com pelo menos 8 caracteres |
| **Header Auth** | **Nome do cabeçalho**, que vem preenchido com *X-Api-Key* e aceita letras, números e hífen, e **Valor (token)**, com pelo menos 16 caracteres |
| **JWT Auth** | **Chave secreta**, com pelo menos 16 caracteres, e **Algoritmo**: **HS256**, **HS384** ou **HS512**. O token vai em `Authorization: Bearer`; a assinatura e a expiração (`exp`) são conferidas |

- Cada tipo mostra na tela um **Exemplo de chamada**, pronto para copiar, e o **Gerar token** cria um valor aleatório. O artigo não reproduz os exemplos: mande copiar o da tela e guarde a credencial fora do código, como qualquer token.
- **GERAR NOVO TOKEN** (Header Auth e JWT Auth) ou **GERAR NOVA SENHA** (Basic Auth) e **GERAR NOVA URL** valem na hora: a credencial ou a URL antiga deixa de funcionar, e até o sistema externo ser atualizado as chamadas dele não disparam o fluxo. O **Desativar**, no topo da página, faz o webhook recusar a requisição.
- **O sistema externo recebe 401 ou o fluxo não dispara:** a página do Webhook Trigger mostra se a última requisição foi aceita ou recusada, com a data, a hora e o motivo (o webhook está desativado, a requisição veio sem a credencial, a credencial não confere, o token JWT expirou ou é inválido). É o primeiro lugar a olhar.
- **Não documentado:** o que o JWT precisa trazer além do `exp`, e o código de resposta do webhook desativado.

### O que os artigos avisam e costuma quebrar integrações

Esta é a lista completa; `SKILL.md` e `references/moldes-de-codigo.md` só apontam para cá. A receita de receber e responder, com a tabela sintoma → causa → artigo, está em `references/moldes-de-codigo.md`.

- **`acao` × `action`.** Tudo chega no mesmo endereço e o campo `acao` diz o que aconteceu; nos avisos de tag a chave é `action` (alguns trazem as duas). No Webhook Eventos, o `acao` vem dentro de `body`. No do Setor, os valores de `acao` não são os da Conexão. Artigos: `api/webhooks-da-conexao.md`, `api/webhook-de-setor.md`, `api/webhook-eventos.md`.
- **Dois avisos por mensagem recebida.** Na Conexão, primeiro `start`, com o conteúdo como veio; depois `from_internal` (canal Oficial) ou `fila-data` (canais por QR Code), com a mensagem gravada. No Setor, `queue_webhook` e depois `queue_webhook_from_internal`. O segundo é o que vale tratar. A mensagem enviada costuma gerar só o segundo.
- **`mensagem` muda de formato.** No `from_internal` é um objeto; no `start` é uma lista; nos canais por QR Code o texto está em `msg.message`.
- **Direção.** `fromMe` é `false` quando o cliente mandou e `true` quando a mensagem saiu daqui. `name` muda de conteúdo conforme a direção e não serve para isso. Com `fromMe` verdadeiro, `mensagem.userId` preenchido é um atendente pela tela e `mensagem.fromApp` é alguém pelo celular da conta.
- **Quem gerou o aviso.** Todo aviso da Conexão e do Setor traz `origemDoEvento` (`contato`, `painel`, `flowbuilder`, `chatbot`, `ia`, `agendamento`, `sistema` ou `api`); os artigos dizem que é o campo que separa o aviso de algo que a própria integração fez (`api`). A nota de 10/12/2026 (`recursos/atualizacoes-2026-12-10.md`, WS-30.465.0) registra uma correção: os avisos automáticos chegam ao webhook da conexão marcados com a origem **Sistema**; se vierem com outra, confira a versão instalada.
- **Resposta automática em laço (inferência).** Como a mensagem enviada também gera aviso, uma integração que responde a todo aviso responde às próprias respostas. Os artigos não falam em laço; a proteção que eles sustentam é tratar só `fromMe` igual a `false` e ignorar `origemDoEvento` igual a `api`.
- **Repetidos e perdidos.** Todo aviso da Conexão e do Setor traz `eventoId`, `sequencia` e `enviadoEm`. O repetido se descarta pelo `eventoId`, igual em todos os endereços que recebem o mesmo fato; o `mensagem.wid` não serve para isso, porque a mesma mensagem gera mais de um aviso. A `sequencia` sobe de 1 em 1 por endereço: um número pulado é um aviso perdido, que se busca de novo por até 7 dias em `api/api-listar-entregas-do-webhook-da-conexao.md`.
- **Conexão + Setor.** Ligados ao mesmo tempo, os dois disparam para o atendimento que está no Setor escolhido; fora dele, só o da Conexão (`api/qual-webhook-usar.md`). Os dois avisos da mesma mensagem chegam com o mesmo `eventoId` (`api/webhook-de-setor.md`).
- **Mídia recebida.** Chegam dois avisos e é o segundo que traz o arquivo; o jeito de buscá-lo muda por biblioteca: endereço em `body.mensagem.mediaUrl` na Oficial, base64 dentro do aviso na Pro, endereço montado com `backendURL`, `mediaFolder` e `mediaName` na Básica (`api/arquivos-no-webhook.md`).
- **Áudio transcrito.** Com a transcrição ligada, o texto transcrito aparece em `mensagem.body`.
- **Atendimento.** `chamadoId` é o identificador do atendimento (número do ticket); `ticketData` traz o retrato do atendimento (`status`, `protocolo`, `userId`, `contact.number`). Exceções: no `action_from_user`, `ticketData` traz só o que mudou e `ticketData_completo` o atendimento de antes; os avisos `avaliacao-resposta` e os de retorno ao atendente não trazem `ticketData`. A nota de 01/12/2026 (`recursos/atualizacoes-2026-12-01.md`, WS-30.322.0) registra uma correção no webhook da conexão: a transferência que deixa o atendimento em **Aguardando** chega com o estado certo. Se o estado desse aviso vem errado, confira a versão instalada (fim do menu do ícone do perfil).
- **Retorno ao mesmo atendente: quatro avisos.** `retorno-ao-atendente`, `retorno-transbordo` e `retorno-expirado` são resposta do cliente a um atendimento encerrado; o `retorno-expirado` é o da resposta que veio depois do prazo. O `retorno-prazo-esgotado` é outro: sai quando o prazo de **Minutos para o retorno** termina sem o cliente responder, em até um minuto depois do fim do prazo, com o atendimento ainda encerrado. Nele, `retorno.destino` vem `null`, `retorno.motivo` é `prazo-esgotado`, `retorno.minutosDepois` repete o prazo e `retorno.encerradoEm` traz a hora do encerramento; se o cliente responder depois, chega também o `retorno-expirado` (`api/webhooks-da-conexao.md`). Os quatro chegam também ao Webhook do Setor: ao Setor em que o atendimento foi encerrado, menos o `retorno-transbordo`, que chega ao Setor de transbordo quando o atendimento vai para ele (`api/webhook-de-setor.md`).
- **Status da mensagem enviada.** A primeira opção da seção **Webhooks e integrações** (**Configurações › Opções › Integrações e segurança**) é **Enviar o status das mensagens (enviada, entregue, lida, falhou) ao webhook da conexão?**. Texto da tela: "Sim: a cada mudança de status de uma mensagem da API Oficial, o webhook e o webhook B da conexão recebem o evento message.update, com o mesmo messageId que a API devolveu no envio e, na falha, o erro da Meta. Não: nada muda para quem já usa o webhook." (`recursos/webhooks-e-integracoes-em-configuracoes.md`). Só na nota de 04/12/2026 (`recursos/atualizacoes-2026-12-04.md`, WS-30.361.0): o toque do cliente num botão do template também chega ao webhook. `api/webhooks-da-conexao.md` não cita o evento: o corpo do aviso, o campo que traz o nome `message.update` e os valores do status não estão documentados. Dos artigos de envio da Oficial, só os dois de template da Oficial direta descrevem algo da resposta (`confirmacao`, com `aguardarConfirmacao`: seção 4). Mande ligar a opção e mapear a partir de um aviso real.
- **Segredo dentro do aviso.** Os avisos da Conexão e do Setor carregam o token da conexão (`token_origin`, `connection_token`, `ticketData.whatsapp.token`) e dados do contato; o de Usuários, e-mail, telefone e hash de senha; o de TAG, o token da conexão. O destino tem de ser um endereço da própria pessoa, em HTTPS, sem o corpo inteiro em log.
- **Exemplos incompletos.** Os artigos avisam que os campos mostrados não são a lista completa e mudam entre versões da plataforma.

### Não documentado sobre webhooks (diga isso à pessoa, não deduza)

| Pergunta | O que existe nos artigos |
|---|---|
| O endereço da mídia (`mediaUrl`, ou o montado na Básica) exige token ou outro cabeçalho? | Nada. `api/arquivos-no-webhook.md` só diz que o arquivo é baixado por GET. |
| Quais são os valores possíveis de `mensagem.mediaType`? | Nada sobre o webhook: o exemplo dele traz `null`. Fora do webhook, os artigos de API citam `internal`, na listagem de mensagens (`api/api-listar-mensagens-do-ticket.md`), e `conversation`, `extendedTextMessage`, `image`, `audio`, `ptt`, `video`, `document` e `sticker`, os tipos aceitos ao inserir mensagem no histórico (`api/api-inserir-mensagem-no-historico-do-ticket.md`). Nenhum diz que essa é a lista do aviso. |
| Onde se liga a transcrição de áudio na tela? | Não está nos artigos desta skill. Pela API existe o campo `isTranscribe` do Setor ("`true` transcreve os áudios recebidos no Setor"): `api/api-criar-setor.md`, `api/api-atualizar-setor.md`. O caminho pela tela é assunto da skill `cmv-ajuda`. A nota de 25/11/2026 (`recursos/atualizacoes-2026-11-25.md`) traz outra opção, **Transcrever os áudios enviados pela equipe** (**Configurações › Opções**, aba **Atendimento**, seção **Conversa**), para o áudio que o atendente manda; ela não diz se esse texto vai no aviso. |
| Qual `acao` tem cada um dos dois avisos de mídia? | `api/arquivos-no-webhook.md` não diz; só descreve o conteúdo de cada um. |
| Onde fica o identificador da mensagem no aviso `fila-data` (QR Code)? | O exemplo com `mensagem.wid` é do `from_internal`; para QR Code o artigo só diz que o texto está em `msg.message`. |
| Qual é o corpo dos avisos do Webhook do MCP e do Webhook dos Serviços? | Os artigos (`api/webhook-do-mcp.md`, `api/webhook-dos-servicos.md`) trazem os eventos, os cabeçalhos e a assinatura, não o corpo. Do MCP, o único exemplo é o de `acao-executada`, visto na tela **Guia do MCP** em 25/11/2026, WS-30.215.0 (seção 8 de `references/mcp-assistentes-de-ia.md`). |
| O pedido da Loja digital vendido por metro quadrado traz a medida, as peças e a arte no aviso? | Só o anúncio da nota de 25/11/2026 (`recursos/atualizacoes-2026-11-25.md`): esse pedido "abre sozinho nos Serviços, com a medida, a tiragem e a arte anexada", e "o pagamento fica no PDV". `api/webhook-do-pdv.md` diz de qual vitrine veio o pedido (`pedido.loja`, com `tipo` `loja`) e não cita medida nem arte; `api/webhook-dos-servicos.md` tem o evento `ordem-criada`, mas não mostra o corpo do aviso nem fala do pedido que vem da Loja digital. Não monte código contando com esses campos. |
| Como aparece no aviso uma mensagem enviada pela API (`userId`, `fromApp`)? | Os artigos só descrevem o atendente pela tela e o celular da conta. O que está documentado é o `origemDoEvento` igual a `api`. Na tela, a nota de 25/11/2026 (`recursos/atualizacoes-2026-11-25.md`) deixa a marca **Enviado externamente** para "o que foi enviado pelo celular da conexão ou por uma integração"; do aviso ela não fala. |
| Qual é o payload dos avisos de Webhook Eventos? | `api/webhook-eventos.md` não traz exemplo; só diz que o `acao` vem dentro de `body`. |
| Diferença entre webhook principal e secundário da Conexão | Ver acima. |

Para qualquer uma dessas, o caminho honesto é capturar um aviso real no receptor da pessoa (sem expor o token) e mapear a partir dele, ou perguntar ao Suporte.

## 8. De onde vem cada identificador

| Identificador | De onde vem | Artigo |
|---|---|---|
| `number` (WhatsApp) | Telefone com DDI, DDD e número, só dígitos (ex.: `5511955892164`) | `api/api-mensagem-de-texto.md` |
| `number` de grupo | ID do grupo, que fica no lugar do telefone no ticket do grupo | `api/api-mensagem-para-grupos.md` |
| `number` por LID | O LID do destinatário (ex.: `903280432480329@lid`) | `api/api-mensagem-de-texto-via-lid.md` |
| `number` no Instagram e no Facebook | O `sender` do webhook da mensagem do contato | `api/api-instagram-mensagem-de-texto.md`, `api/api-facebook-mensagem-de-texto.md` |
| `sessionId` (WebChat) | Gerado pelo widget; vem pelo webhook, pela mensagem-marcador do ticket ou pela página de visitantes ao vivo | `api/api-webchat-mensagem-de-texto.md` |
| `ticketId` | Número entre parênteses no cabeçalho da conversa (em **João da Silva (52) \| #25678** é o 52; 25678 é o protocolo); no webhook é o `chamadoId`; a partir do telefone do contato, a API Listar Tickets do Contato (`GET /api/contacts/alltickets`, com `number`) | `api/api-atualizar-ticket.md`, `api/webhooks-da-conexao.md`, `api/api-listar-tickets-do-contato.md` |
| `queueId` | ID do Setor; consulte com a chamada que lista os Setores (o artigo não descreve o formato da resposta) | `api/api-listar-setores-da-empresa.md` |
| `userId` | ID do usuário; aparece no card da pessoa no menu **Equipe**, e há uma chamada que lista os usuários | `recursos/incorporar-atendimento-em-outro-sistema.md`, `api/api-listar-usuarios-da-empresa.md` |
| `contactId` | ID do contato cadastrado na plataforma; há uma chamada que consulta o contato pelo número (o artigo não descreve o formato da resposta) | `api/api-criar-ticket.md`, `api/api-obter-um-contato.md` |
| `connectionId` / `whatsappId` / `whatsappName` | ID ou nome da conexão; lista em **Configurações › Token da Empresa** ou pela chamada de status | `recursos/token-da-empresa-em-configuracoes.md`, `api/api-status-das-conexoes.md` |
| `bloqueioId` (Blacklist) | O `id` que vem na resposta do bloqueio e na lista da Blacklist; a partir do número, a consulta `GET /api/blacklist/numero/{number}` o traz em `bloqueio.id`. Na auditoria, o mesmo id vai no filtro `blacklistId` | `api/api-bloquear-numero.md`, `api/api-listar-numeros-da-blacklist.md`, `api/api-obter-o-bloqueio-de-um-numero.md`, `api/api-listar-auditoria-da-blacklist.md` |
| `pipelineId`, `laneId` | Ids de funil e raia; o artigo manda começar por esta listagem, porque não há como adivinhá-los | `api/api-listar-funis.md` |
| `companyId` | O da própria empresa aparece no campo `companyId` das respostas das outras chamadas. Para o revendedor, o de uma empresa cliente vem da chamada que lista as empresas da instância (o artigo não descreve o formato da resposta) e do `company.id` do aviso `new_company` do Webhook Administrativo | `api/api-listar-configuracoes-da-empresa.md`, `revendedor/api/api-admin-listar-empresas.md`, `revendedor/api/webhook-admin-criacao-de-empresa.md` |
