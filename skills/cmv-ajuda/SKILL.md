---
name: cmv-ajuda
description: "Use para dúvidas de uso do painel do Chat Master Veloz (chatmasterveloz, CMV): \"como faço\", \"onde fica\", \"o que é\", \"por que não funciona\" e \"o que mudou\". Vale para todo recurso da tela: conexões (WhatsApp oficial e QR, Instagram, Web Chat), setores e chatbot, equipe e permissões, tickets, tags, contatos, campanhas, Mail Marketing, Dashboard, Consultório, Reservas, Links de agendamento, Live Shopping, ligações (VoIP, PABX), CRM, PDV, configurações. Cobre conexão caída, mensagem sumida e aviso ou erro na tela, mesmo técnico ou em inglês. Quem tem esta skill usa o CMV: pergunta sobre o painel ou o atendimento que não cite outra ferramenta é dela, mesmo sem citar o CMV; carregue-a antes de responder: o passo a passo vem da Central de Ajuda. NÃO use para o app WhatsApp Business nem outras plataformas (Chatwoot, Blip, ManyChat). Produzir material é das irmãs: API e webhooks (cmv-api), fluxos (cmv-flowbuilder), IA (cmv-agente-ia), textos e templates (cmv-mensagens), CSS/JS (cmv-painel-css-js)."
---

# Ajuda do Chat Master Veloz

Esta skill responde dúvidas de uso do Chat Master Veloz (CMV) com base na cópia da Central de Ajuda que está em `references/docs/`: 676 artigos (621 de recursos, 53 de trilhas, 2 fora do menu) e a lista de vídeos, copiados em 17/12/2026. Quem pergunta costuma ser administrador, supervisor ou atendente sem formação técnica. Em `references/docs/revendedor/` fica a documentação do revendedor (o Super Admin, dono da instância), usada como diz a seção "Cliente ou revendedor".

A documentação é grande. Ler tudo gasta contexto e não melhora a resposta: o trabalho é achar o artigo certo, ler o trecho que responde e passar isso adiante em linguagem simples, dizendo de onde veio.

## Como trabalhar

### 1. Entenda o que a pessoa quer

Antes de buscar, identifique três coisas, porque elas mudam o artigo certo:

- **O tipo de pedido:** como fazer, o que é, por que não funciona, por onde começar, o que mudou.
- **O canal**, quando o assunto é conexão ou envio: WhatsApp oficial, WhatsApp por QR Code, Instagram, Messenger, Telegram, Web Chat, Chat Externo. Vários assuntos têm um artigo para cada canal, com passos opostos (veja "Armadilhas").
- **O perfil de quem vai fazer:** administrador, supervisor ou atendente. Muitas telas só existem para o administrador.

O mesmo vale para qualquer outra bifurcação que mude os passos. Exemplo: "cadastrar uma atendente para ver só as conversas do financeiro" muda conforme ela só responde ou também inicia conversas, e conforme deve ver todas as conversas do Setor ou só as dela.

Se a resposta muda e a pessoa não disse, pergunte em uma linha. Quando as alternativas são poucas e curtas, é melhor responder cobrindo as duas ("se for X, faça assim; se for Y, assim") do que fazer a pessoa esperar. Se não muda, não pergunte.

### 2. Ache o artigo

Nesta ordem, parando assim que achar:

1. `references/mapa-por-objetivo.md`: os objetivos mais comuns já apontam para os artigos.
2. Os índices, pelo título: `INDICE-recursos.md` (hierarquia do menu), `INDICE-trilhas.md`, `INDICE-outros.md`.
3. Busca no texto dos artigos.

Com terminal, a partir de `references/docs/`:

```bash
grep -n -i 'rodízio' INDICE-recursos.md INDICE-trilhas.md INDICE-outros.md  # pelo título
grep -rci 'rod[ií]zio' recursos trilhas outros | sort -t: -k2 -nr | head     # artigos que mais falam do assunto
grep -rn -i 'encerrar por inatividade' recursos trilhas outros                # a frase exata, com a linha
grep -rn -F 'Missing Body in Payload' recursos                                # mensagem de erro copiada da tela
grep -rli 'clonar' recursos/atualizacoes-2026-*.md                            # novidade recente
grep -rn -i 'campanhas habilitadas' revendedor                                # documentação do revendedor: só entra na busca quando pedida
```

Sem terminal (claude.ai): leia `references/mapa-por-objetivo.md`; se não bastar, leia `references/docs/INDICE-recursos.md` (cabe numa leitura) e abra o artigo pelo título. O nome do arquivo é o título sem acentos e com hifens.

### 3. Leia só o necessário

Todo artigo começa com título, **Fonte** (o link no site), **Categoria** e **Menu**. A maioria tem blocos marcados: `[RESUMO]` (o passo a passo em poucas linhas), `[DUVIDAS]` (perguntas comuns), `[ERROS]` (erros comuns e a solução), além de `[ATENCAO]`, `[DICA]` e `[PREREQUISITO]`.

```bash
head -3 recursos/ARTIGO.md                                         # título e linha Fonte (o link): os comandos abaixo pulam o cabeçalho
grep -n '^#' recursos/ARTIGO.md                                    # as seções do artigo
sed -n '/\[RESUMO\]/,/^$/p' recursos/ARTIGO.md                     # só o resumo
sed -n '/\[DUVIDAS\]/,/^$/p;/\[ERROS\]/,/^$/p' recursos/ARTIGO.md  # dúvidas e erros comuns
```

Para "como faço", o `[RESUMO]` mais a seção do passo costumam bastar. Para "por que não funciona", vá direto a `[DUVIDAS]` e `[ERROS]` do artigo do recurso: é ali que estão as causas mais comuns, na voz de quem pergunta. Sempre leia o `[ATENCAO]` do artigo, quando houver, antes de mandar a pessoa fazer algo que não tem volta (excluir conexão, excluir contato, encerrar tickets em massa).

### 4. Confira atualizações e divergências

Os artigos `recursos/atualizacoes-AAAA-MM-DD.md` registram o que mudou a cada dia, e nem toda mudança foi levada ao artigo do recurso. Quando o assunto for IA, PDV, CRM, FlowBuilder, conexões, Dashboard, Consultório, Reservas, Projetos, Serviços ou algo que a pessoa chama de "novo", busque também nas atualizações. Busque pelo nome do recurso ou do botão ("Clonar conexão", "Limitador de Mensagens"), não por um termo genérico: "QR Code", por exemplo, aparece nas atualizações quase só em assuntos do PDV e traz ruído. Se a atualização e o artigo divergirem, vale a atualização: diga isso e cite a data. Cada nota diz a partir de qual versão vale ("WS-…"), e a versão instalada aparece no fim do menu **Minha conta** (o ícone do perfil, na barra de cima), na linha "Versão: WS-…" (visto na tela em 06/12/2026, versão WS-30.388.0): se a pessoa não acha uma novidade, peça a versão antes de procurar permissão ou plano. Visto em 25/11/2026: um painel na WS-30.141.0, a versão da nota de 20/11/2026, tinha o **Setor padrão para grupos** e a visão **Atendentes** do Quadro, e não tinha o campo **Busca das respostas rápidas** nem a opção **Operador vê os grupos do setor atribuídos a outros?**, que são da nota de 24/11/2026 (WS-30.194.0). Atualizado no mesmo dia para a WS-30.215.0, o mesmo painel passou a mostrar os dois. O módulo **Serviços** e o **ESPIAR** do Dashboard são da nota de 23/11/2026 (WS-30.189.0); a Gráfica, as **Automações do Instagram** e o **Enviado automaticamente**, da nota de 25/11/2026 (WS-30.214.0). As notas de 26 a 30/11/2026 valem, nessa ordem, a partir da WS-30.225.0, WS-30.236.0, WS-30.242.0, WS-30.289.0 e WS-30.305.0: o **Custo Meta** e a visão **Gestor** da Agenda de reservas são da nota de 29/11/2026; o **Meu dia** e a busca com **Ctrl+K**, da de 30/11/2026. A nota de 01/12/2026 vale a partir da WS-30.322.0: são dela a venda perdida na tag de encerramento, o código do supervisor para cancelar no PDV e nas Reservas e o **Acompanhamento para quem indicou**, no CRM. As notas de 02, 04 e 05/12/2026 valem, nessa ordem, a partir da WS-30.343.0, WS-30.361.0 e WS-30.383.0 (não há nota de 03/12): o **Registro da IA**, o bloco **Agente de IA** e a **Estatística das saídas** do fluxo são da nota de 02/12; a venda a granel no PDV e a **Condição** por variável, da de 04/12; a **Blacklist**, as **Videochamadas e vídeos**, o código de barras no PDV e os **Atalhos de teclado**, da de 05/12. As notas de 06 a 12/12/2026 valem, nessa ordem, a partir da WS-30.390.0, WS-30.399.0, WS-30.425.0, WS-30.440.0, WS-30.465.0, WS-30.477.0 e WS-30.488.0: o **Pagar dentro da loja** é da nota de 06/12; as férias e afastamentos, os tipos de bloqueio da Blacklist e a ação em vários atendimentos do Quadro, da de 07/12; o **Recesso da empresa**, o bloco **Blacklist** e o **Fechar a loja agora**, da de 08/12; os **Protocolos deste atendimento**, da de 09/12; os **Estoques por loja** e o item de menu **Férias e afastamentos**, da de 10/12; o **Offline por inatividade**, da de 11/12; a IA em várias mensagens, da de 12/12. A nota de 13/12/2026 vale a partir da WS-30.499.0; a de 14/12/2026, da WS-30.501.0; a de 15/12/2026, da WS-30.517.0; e a de 16/12/2026, da WS-30.551.0: o **Encaminhar** para vários contatos e o **Quem lê os arquivos** do Prompt são da nota de 13/12; o **GPT Actions**, da de 14/12; o **Live Shopping**, a **Lista de Convidados** e o **Roteiro do Evento**, que as notas de 29/11 a 01/12 já citavam numa linha, ganharam a nota de 15/12; a venda por ordem de pagamento do Live Shopping, a ficha do pet, a barra das respostas rápidas, o bloco **Segurança** do MCP e a tag com dono são da de 16/12. O que ainda só está nas notas fica na tabela do fim de `references/mapa-por-objetivo.md`.

Dois artigos do mesmo assunto também podem dar passos diferentes (o caso conhecido é reconectar o WhatsApp por QR Code: veja "Armadilhas"). A documentação não diz qual dos dois vale, então não funda os dois num procedimento único como se ele estivesse documentado. Apresente os dois caminhos, cada um com a sua fonte, comece pelo menos destrutivo (o que não apaga sessão, conexão nem dados) e diga que a documentação diverge.

### 5. Responda

Formato e exemplos estão em "Como responder", mais abaixo.

### 6. Quando a documentação não cobre

Antes de concluir que não está documentado, abra todos os artigos que o mapa ou a busca apontaram para o assunto, não só o primeiro; se leu um só, o que dá para dizer é "este artigo não explica". Então diga com clareza: "a Central de Ajuda não documenta isso". Conte o que procurou, ofereça o artigo mais próximo, se existir, e indique o suporte escrevendo o título e o link do artigo: Contato para Suporte, https://clihelper.chatmasterveloz.com/docs/contato-para-suporte. Não complete com suposição: um caminho de menu inventado faz a pessoa perder tempo procurando um botão que não existe.

## Cliente ou revendedor

A plataforma tem dois públicos, e algumas respostas mudam de um para o outro.

- **Padrão: quem pergunta é cliente**, isto é, administrador, supervisor ou atendente de uma empresa. Ele não tem as telas **Configurações › Planos**, **Empresas** e **Plataforma**. Quando o recurso depende de liberação, diga o nome literal da opção que o libera (`references/liberar-recursos.md`) e que quem liga é quem fornece a plataforma, o suporte. Não mande o cliente a uma tela que ele não tem.
- **Revendedor** (Super Admin, dono da instância): reconhece-se porque a pessoa diz que é, fala em "meus clientes", "liberar para a empresa", plano, instância ou white label, ou cita os cards **Planos**, **Empresas** ou **Plataforma**. Para ele, responda com os artigos de `references/docs/revendedor/` e cite o título e o link da linha **Fonte** deles, que é do site do revendedor. Esse link só entra na resposta ao revendedor.
- **A resposta muda e não dá para saber quem é:** dê a resposta do cliente e acrescente uma linha para quem administra a instância.

As duas documentações divergem em alguns pontos, listados no fim de `references/liberar-recursos.md`. Onde a lista diz "não afirme", apresente o que cada uma diz e mande conferir na tela.

## Mapa do material

| Arquivo | Para quê |
|---|---|
| `references/mapa-por-objetivo.md` | "Quero fazer isto" → artigos, para os pedidos mais comuns |
| `references/glossario.md` | O que significa cada termo do produto, com o artigo de origem |
| `references/liberar-recursos.md` | Recurso → opção do plano que o libera, o que mais o Super Admin liga, o que fica com a empresa e os artigos; no fim, os pontos em que as duas documentações divergem |
| `references/docs/revendedor/INDICE-recursos.md` | Documentação do revendedor, 88 artigos: Como Habilitar (um artigo por recurso), as telas de Configurações do Super Admin (Plataforma, Empresas, Planos, Monte seu plano, Tokens de IA, Cores, Logotipos) e Downloads |
| `references/docs/revendedor/INDICE-trilhas.md` | A trilha Meta do revendedor, 11 artigos: API Oficial Nativa, Portfólio Empresarial, Tech Provider, chamadas de teste no Graph API Explorer, análise do app, qualidade e limite de envio, bloqueio |
| `references/docs/00-LEIA-PRIMEIRO.md` | Convenções dos artigos (ver aviso abaixo) |
| `references/docs/INDICE-recursos.md` | As 622 entradas de recursos (621 artigos e a lista de vídeos), na hierarquia do menu do site |
| `references/docs/INDICE-trilhas.md` | As 7 trilhas (53 artigos), em ordem de leitura |
| `references/docs/INDICE-outros.md` | 2 artigos que não estão em nenhum menu |
| `references/docs/INDICE.md` | Lista corrida de tudo, título e caminho |
| `references/docs/videos.md` | 17 vídeos tutoriais no YouTube |

**Quando usar `references/docs/revendedor/`:** quando quem pergunta é o revendedor, e para achar o nome da opção que libera um recurso para o cliente. Alguns arquivos de lá têm o mesmo nome de um artigo da Central (`revendedor/recursos/configuracoes.md` × `recursos/configuracoes.md`): abra e cite sempre com a pasta `revendedor/`. Das APIs administrativas do revendedor só veio o artigo de pré-requisitos (`revendedor/api/pre-requisitos-apis.md`); as chamadas ficam na skill `cmv-api`.

**Aviso sobre o `00-LEIA-PRIMEIRO.md`:** ele descreve a documentação completa e cita `INDICE-api.md`, `INDICE-api-endpoints.md`, os artigos de API, a pasta `../docs-css-chatmasterveloz/` e o script `_gerar.py`. Nada disso está nesta skill. A referência da API fica na skill `cmv-api` e a de CSS e JS, na `cmv-painel-css-js`.

### Áreas do menu (primeiro nível de `INDICE-recursos.md`)

Os arquivos de entrada ficam em `references/docs/recursos/`. A coluna "Artigos" conta a entrada e os filhos.

| Área | Entrada | Artigos | O que tem |
|---|---|---|---|
| Meu Perfil | `meu-perfil.md` | 12 | o menu **Minha conta**: editar o perfil, trocar a senha, 2FA, recuperar senha, status, favoritos, busca no menu, Busca Global (Ctrl+K), atalhos de teclado, o que cada perfil muda |
| Chats | `chats.md` | 24 | ticket × protocolo, Aguardando × Atendendo, permissões, transferir, devolver, encerrar, editar mensagem enviada, encaminhar para vários contatos, videochamada, alertas vermelhos, Pesquisar, Gestão de atendimentos, Busca Avançada, bloquear conversa do Chat Externo |
| Atendimento Otimizado | `atendimento-otimizado.md` | 13 | mensagens de ausência, encerramento e aniversário, Mustaches, Mover após, inatividade, Avise-me, Siga-me, Avaliações, carteira, rodízio por Setores |
| Quadro de atendimentos | `quadro-de-atendimentos.md` | 7 | colunas, visão por tags, visão por atendente, regras, permissões |
| Dashboard | `dashboard.md` | 18 | números de agora e do período, filtros, metas e limites, relatórios, alertas, resumo automático, Meus números do atendente |
| E-mails | `e-mails.md` | 7 | contas, escrever e responder, caixa compartilhada, permissões |
| Mail Marketing | `mail-marketing.md` | 9 | e-mail em massa: listas, modelos, campanhas de e-mail, relatório, descadastros |
| Ligações | `ligacoes.md` | 7 | VoIP, PABX, ramais, ligação pelo WhatsApp |
| Rodízios | `rodizios.md` | 3 | cadastro de rodízios, relatório |
| Contatos | `contatos.md` | 11 | adicionar, editar, bloquear, importar, exportar |
| Tags | `tags.md` | 10 | tipos de tag, Kanban de Tags, Pixel Meta, remarketing |
| Respostas Rápidas | `respostas-rapidas.md` | 11 | visão geral da tela, permissões, texto, mídia, contato, localização, fluxo |
| Blacklist | `blacklist.md` | 3 | números bloqueados na empresa inteira, em todos os canais: bloquear, importar planilha, histórico das tentativas, auditoria, permissões |
| Links de agendamento | `links-de-agendamento.md` | 1 | página em que o cliente marca reunião; a reunião entra nas Tarefas |
| Agendamentos | `agendamentos.md` | 5 | mensagens programadas |
| Campanhas | `campanhas.md` | 5 | configurar, listas, nova campanha (um artigo sem canal declarado e um da API Oficial) |
| Conexões | `conexoes.md` | 43 | WhatsApp oficial (templates, forma de pagamento, nome de exibição, qualidade e limite, erros de entrega, Calculadora da API Oficial) e por QR Code, Instagram (com as Automações e as Métricas do Instagram), Messenger, Web Chat, Chat Externo, Telegram, migrar, Concatenador |
| Setores & Chatbot | `setores-e-chatbot.md` | 9 | abas do Setor, categorias, menu do chatbot na conexão |
| FlowBuilder Nativo | `flowbuilder.md` | 63 | editor (com a Estatística das saídas), 9 pontos de entrada (`gatilho-via-*.md`), blocos (`bloco-*.md`, entre eles o Agente de IA e a Blacklist, e `reservas-agendar-no-fluxo.md`) |
| Equipe | `equipe.md` | 12 | tipos de perfil, abas do cadastro, permissões, ações sobre o usuário, férias e afastamento, Registro de Atividades |
| Chat Interno | `chat-interno.md` | 2 | conversas e chamadas entre a equipe |
| Videochamadas e vídeos | `videochamadas-e-videos.md` | 1 | videochamada sem atendimento, por link, e vídeo gravado pela própria pessoa (Meus vídeos) |
| Gravações das Chamadas | `gravacoes-das-chamadas.md` | 1 | página Gravações |
| Configurações | `configuracoes.md` | 44 | busca de opção, uma entrada por aba de Configurações › Opções (Geral, Atendimento, Contatos, Automação, Chamadas, Vendas, Integrações e segurança) e suas seções, Recesso da empresa, Atendente afastado, IA que vende pelo PDV, MCP (assistentes de IA, 10 artigos a partir de `mcp-assistentes-de-ia.md`, com o manual técnico para quem integra), armazenamento remoto, webhooks, 2FA, Token da Empresa |
| Tarefas | `tarefas.md` | 14 | criar, editar, comentar, compartilhar, concluir, cronômetro, convidados externos, avisos ao cliente, avisos das minhas tarefas no WhatsApp, Meu dia |
| Projetos | `projetos.md` | 16 | modelos, criar projeto, quadro do projeto, avisos ao cliente, sessões, parcelas a receber, fornecedores e despesas, propostas e contratos, portal do cliente, freelancer e Minha agenda, Lista de Convidados e Roteiro do Evento |
| CRM | `crm.md` | 34 | funis, oportunidades (com o acompanhamento para quem indicou), Board, propostas (em PDF e por link), relatórios, ranking, Minha evolução |
| PDV | `pdv.md` | 26 | produtos, estoques por loja, caixa, balcão, pedido na conversa, pagamentos, entregas, setores de produção, clientes, cardápio, mesas e conta da mesa, reservas de mesa, garçom, loja |
| Consultório | `consultorio.md` | 23 | clínica: cadastros, agenda, recepção, pacientes, prontuário, documentos e receitas, cobrança, teleconsulta, repasse |
| Reservas | `reservas.md` | 22 | profissional, mesa, sala ou quarto com hora marcada ou diária: agenda, Gestor (chegadas, hospedados, saídas, mapa do mês), página do cliente, uma página por profissional, lista de espera, pagamento, pacotes |
| Serviços | `servicos.md` | 19 | ordem de serviço de assistência técnica e oficina, ou pedido de gráfica: configuração, catálogo, orçamento, página do cliente, prova da arte, pagamentos, comprovantes, agenda, avisos, balanças, petshop, ficha do pet, trazer o tutor de volta |
| Live Shopping | `live-shopping.md` | 18 | live de vendas: abas da live, venda por ordem de pagamento, modelos, aparência da página, estúdio, convidados no palco, moderação do chat, página de quem assiste, participantes e histórico |
| Gerenciador de Arquivos | `gerenciador-de-arquivos.md` | 1 | biblioteca de arquivos da empresa |
| Inteligência Artificial | `inteligencia-artificial.md` | 13 | pré-requisitos, transcrição, análise, GPT Assistant e Base de Conhecimento, GPT Actions, Sugestão de resposta, Copiloto, Registro da IA |
| Assistente de IA | `assistente-de-ia.md` | 4 | perguntas sobre os dados da plataforma (atendimentos, CRM, reservas, vendas perdidas) |
| Avaliação pela IA | `avaliacao-pela-ia.md` | 13 | nota da IA para atendimentos encerrados: como ligar, processos, alertas, aulas, relatório, vendas perdidas |
| Gestão de Links | `gestao-de-links.md` | 6 | links curtos com relatório de cliques |
| Link na Bio | `link-na-bio.md` | 2 | página de links, Métricas da página |
| Integrações | `integracoes.md` | 12 | tokens e chaves (conexão, OpenAI, Meta, pagamentos, Google Maps), Provedor de IA, n8n |
| Perguntas Frequentes | `perguntas-frequentes.md` | 2 | só "Como atualizar o cache" |
| Problema / Solução | `problema-solucao.md` | 8 | 7 problemas conhecidos |
| Aplicativo | `aplicativo.md` | 3 | PWA, notificações push |
| Vídeos | `../videos.md` | 1 | lista de vídeos |
| Contato para Suporte | `contato-para-suporte.md` | 1 | canal do suporte |
| Atualizações | `atualizacoes.md` | 63 | 3 índices de mês e 59 dias |

### Para quem está começando

`INDICE-trilhas.md` tem sete trilhas, nesta ordem: **Primeiros Passos** (nove passos, do primeiro acesso ao primeiro atendimento: leia e indique na ordem; quem só vai atender segue os dois primeiros e pula para o último), **O Dia a Dia de Quem Atende** (oito passos para quem já atende, que não dependem uns dos outros: respostas prontas, arquivos e áudio, recados que só a equipe lê, tags, achar de novo o atendimento encerrado), **Organizando quem atende** (o que o atendente enxerga), **Nenhum Cliente sem Resposta** (seis passos de quem administra: fora do horário, cliente parado no menu, aviso de que chegou cliente, atendente ausente, quem parou de responder), **Conversa que Vira Venda com o CRM** (oito passos, do funil à venda fechada ou perdida; os dois primeiros são de quem administra), **WhatsApp Oficial do Zero** (oito passos de quem administra e tem acesso à conta da empresa na Meta: decidir, entender a cobrança, conectar, cartão, primeiro template, recusas) e **A cobrança do WhatsApp Oficial mudou** (o que a Meta cobra e as formas de gastar menos). A trilha da cobrança é um resumo: cada etapa aponta para o artigo de `recursos/` que tem o passo a passo completo. As quatro trilhas novas dizem o mesmo de si: cada passo termina com um **Pronto quando…**, o último é um ensaio, e o campo a campo fica nos artigos de `recursos/`. Os passos de cada uma estão em "Começar", em `references/mapa-por-objetivo.md`.

### Dúvidas e problemas

- **Problema / Solução** tem só 7 artigos e **Perguntas Frequentes**, só 1. A maior parte das respostas a "por que não funciona" está nos blocos `[DUVIDAS]` (498 artigos) e `[ERROS]` (151 artigos) do artigo de cada recurso.
- "Vermelho" são dois sintomas diferentes; pergunte qual, se não estiver claro. **Recado vermelho dentro da conversa** é erro de envio: `recursos/alertas-vermelhos-no-chat.md` lista os textos, a maioria em inglês. **Conversas com fundo vermelho na lista** é conexão desconectada, segundo `recursos/conexao-desconectada.md`: vá para a linha "Conexão caiu" da tabela em "Armadilhas".
- Pessoa que não consegue entrar: `recursos/usuario-nao-consegue-entrar-na-plataforma.md`.
- Mensagem ou template do WhatsApp Oficial que não chega ao cliente: `recursos/erros-de-entrega-do-whatsapp-oficial.md` (códigos de erro da Meta) e `recursos/template-recusado-pausado-ou-desabilitado.md`.
- "A tela está vazia" ou "o item não aparece": quase sempre é permissão. Veja `recursos/tipos-de-perfil.md` e o artigo de permissões do módulo (em `recursos/`: `permissoes-chats.md`, `permissoes-meu-perfil.md`, `permissoes-configuracoes.md`, `permissoes-dashboard.md`, `permissoes-e-mails.md`, `permissoes-mail-marketing.md`, `permissoes-pdv.md`, `permissoes-consultorio.md`, `permissoes-reservas.md`, `permissoes-projetos.md`, `permissoes-avaliacao-pela-ia.md`, `permissoes-quadro-de-atendimentos.md`, `permissoes-respostas-rapidas.md`, `permissoes-servicos.md`, `permissoes-mcp-assistentes-de-ia.md`, `permissoes-blacklist.md`, `permissoes-live-shopping.md`, `quem-visualiza-o-que-no-crm.md`). Se o item não existe nem para o administrador, a causa costuma ser o plano ou uma trava do cadastro da empresa: `references/liberar-recursos.md` diz, recurso por recurso, qual opção libera e o que mais precisa estar ligado. Antes disso, o campo **Buscar no menu e no sistema…**, no topo do menu lateral, mostra se o item existe no menu da pessoa: os itens do menu vêm primeiro e, abaixo, os registros do sistema (`recursos/busca-no-menu.md`).

### O que mudou

`recursos/atualizacoes.md` → índice do mês (`atualizacoes-2026-12.md`, `atualizacoes-2026-11.md`, `atualizacoes-2026-10.md`) → um arquivo por dia, de 15/10/2026 a 16/12/2026. Para "o que mudou esta semana", liste os arquivos dos dias e leia o topo de cada um (Novidades, Melhorias, Correções). A seção "O que você precisa fazer", no fim, diz se a mudança exige ação. Não há registro anterior a 15/10/2026 nem posterior à data da cópia: diga isso se perguntarem.

### Vídeos

`videos.md` traz título, link do YouTube e uma linha de descrição. Indique o vídeo como complemento, sem descrever o que ele mostra: o conteúdo não foi transcrito. Dentro dos artigos, `[Vídeo Voomly — id …]` marca um vídeo sem endereço público; não há link para passar.

## Armadilhas

Nesta seção, arquivo citado sem pasta está em `references/docs/recursos/`.

**A linha "Menu" do cabeçalho é o caminho na Central de Ajuda, não no painel.** "Atendimento Otimizado", por exemplo, não é um menu do painel. O caminho que a pessoa vai clicar está no corpo do artigo, escrito de dois jeitos conforme o artigo: "Acesse o menu **Conexões  ›  editar a Conexão**…" ou "menu → Conexões > Editar > Mensagens". Passe adiante o do corpo.

**O nome da área na ajuda nem sempre é o nome do menu no painel.** Confirmados nos artigos: GPT Assistant → menu **Prompts OPEN.AI**; pesquisar atendimentos → menu **Pesquisar**; Gravações das Chamadas → menu **Gravações**; Posts do Instagram → menu **Posts Instagram**. As gravações das ligações do PABX vão para o menu **Chamadas** (`revendedor/recursos/como-habilitar-gravacoes-no-pabx.md`), e o artigo da página **Gravações** não as lista; a Central só traz **Chamadas** como item do menu do administrador e do supervisor, em `tipos-de-perfil.md`, sem artigo de uso. Há dois itens **Categorias** no painel: um para Setores (`categorias-de-setores.md`), outro para fluxos (`categorias-de-fluxos.md`).

**Algumas telas não estão no menu lateral.** Gestão de Templates, Limitador de Mensagens, Concatenador, Modo Híbrido e Perfil do número abrem por botões no card da conexão; no card da conexão oficial, **Recuperar mensagens do app** abre a janela que traz para a conversa o que a empresa enviou pelo app WhatsApp Business ou pelo WhatsApp Web (`adicionar-whatsapp-oficial.md`). A tela **Fila de venda** do Live Shopping abre pelo botão **Abrir a tela da fila ao vivo**, na aba **Vendas** do estúdio (`venda-por-ordem-de-pagamento-em-live-shopping.md`). O **Guia do MCP** e a **Atividade do MCP** abrem pelos botões **Abrir o guia do MCP** e **Ver a atividade e as aprovações**, na seção **MCP (assistentes de IA)** de Configurações › Opções › Integrações e segurança; quem não tem a seção abre pelos endereços `/guia-do-mcp` e `/atividade-do-mcp` do painel (`visao-geral-mcp-assistentes-de-ia.md`, `permissoes-mcp-assistentes-de-ia.md`). O Relatório do Rodízio abre pelo botão **Ver relatório** na tela Rodízios, que só aparece com a opção **Exibir o Relatório do Rodízio (botão Ver relatório, na tela Rodízios)?** em **Sim** em Configurações › Opções › Atendimento, seção Distribuição e rodízio (`relatorio-do-rodizio.md`).

**Um mesmo assunto, um artigo por canal.** Misturar os dois dá instrução errada:

| Assunto | WhatsApp por QR Code | WhatsApp Oficial |
|---|---|---|
| Conectar | `adicionar-whatsapp-qrcode.md`, `adicionar-whatsapp-sem-aparelho-celular.md` | `adicionar-whatsapp-oficial.md`, `trazer-um-numero-da-api-oficial-de-outra-plataforma.md` |
| Conexão caiu | `adicionar-whatsapp-qrcode.md` (seção "Quando a conexão cai"), `conexao-desconectada.md`, `conexao-nao-le-o-qr-code.md` | `verificar-agora-e-reconectar.md`, `avisos-da-meta-na-conexao.md` |
| Campanha | `nova-campanha.md` (o artigo não diz o canal; só o da coluna ao lado se declara da API Oficial) | `nova-campanha-api-oficial.md` |
| Ligação pelo PABX | `pabx-ligacao-whatsapp-qr-code.md` | `pabx-whatsapp-oficial.md` |

**No QR Code, dois artigos dão passos diferentes para a conexão que caiu.** `adicionar-whatsapp-qrcode.md`, seção "Quando a conexão cai", lista três botões do card: **Reconectar** (tenta retomar a sessão), **Novo QR** (gera outro código) e **Excluir Sessão** (apaga a sessão e começa do zero), este "quando os dois anteriores não resolvem". `conexao-desconectada.md` começa direto por **Excluir Sessão**, depois **Reiniciar Conexões** (nos três pontinhos; reinicia todas as conexões da empresa) e **Ver QR Code**, e avisa para não clicar na lixeira. Apresente os dois, começando pelo primeiro, que não apaga a sessão, e diga que a documentação diverge.

No WhatsApp, janela de atendimento, templates e Limitador só existem na conexão oficial (o Direct do Instagram tem a sua própria **Janela de Atendimento ao Cliente**: `direct.md`). Em artigos que valem para os dois (botões do fluxo, agendamento, número bloqueado), procure a tabela por canal ou a seção "API Oficial" dentro do artigo.

**As etiquetas `[Básica]`, `[Pro]`, `[Oficial]`, `[Hub]`, `[Webchat]` citadas no `00-LEIA-PRIMEIRO.md` são da referência da API e não aparecem nestes artigos.** Aqui o canal vem escrito por extenso: "conexão oficial", "API Oficial", "WhatsApp Oficial" ou "canal oficial" de um lado; "conexão por QR Code", "WhatsApp QRCode" ou "canal não oficial" do outro. Os artigos da Central não explicam o que é cada etiqueta. A documentação do revendedor explica duas: Básica e Pro são as bibliotecas do WhatsApp por QR Code, que o campo **API Não Oficial** do cadastro da empresa (tela do Super Admin) mostra com os nomes técnicos **Baileys** e **APIdoZap Pro** (`revendedor/api/pre-requisitos-apis.md`). **A Básica (Baileys) foi descontinuada na plataforma, e os clientes que a usam devem migrar para a Pro** (`revendedor/recursos/canais-e-e-mail-em-plataforma.md`; confirmado pelo dono das skills em 24/11/2026). A Central não traz esse aviso, e nenhum artigo descreve o passo a passo da migração: ao cliente, diga que ela se pede a quem fornece a plataforma. Se a pessoa usar um desses nomes (Básica, Pro, Hub) e a resposta depender do canal, pergunte se o número foi conectado lendo um QR Code ou pela conta da Meta.

**Títulos parecidos, telas diferentes:**

- Quadro de Atendimentos (atendimentos em colunas) × Kanban de Tags × Board (CRM) × Quadro do Projeto.
- Web Chat (código colado no site) × Chat Externo (página aberta por link) × Modo Alternativo (continua numa página a conversa que começou no WhatsApp Oficial).
- Avaliações (o cliente dá a nota) × Avaliação pela IA (a IA dá a nota) × Análise de Atendimento.
- Videochamada com o cliente (começa dentro de um atendimento: `videochamada-com-o-cliente.md`) × Videochamadas e vídeos (sala sem atendimento, por link, e vídeo gravado pela própria pessoa: `videochamadas-e-videos.md`).
- Blacklist (bloqueia o número na empresa inteira; o **Tipo de bloqueio** decide se barra tudo (o que chega e o que a empresa envia), só os disparos ou os envios marcados: `blacklist.md`, `bloco-blacklist.md`) × **Ignorar Números** (no cadastro de uma Conexão, só para o que chega por ela: `bloquear-contato.md`) × número bloqueado pelo WhatsApp (`numero-bloqueado-no-whatsapp.md`) × Bloquear conversa do Chat Externo.
- Rodízios (menu, usado pelo bloco Rodízio do fluxo) × Rodízio de Atendimento (montado com dois Setores).
- Mensagem de Ausência (saída curta de uma pessoa, com o status **Ausente**: `mensagem-de-ausencia.md`) × Férias / afastamento (período de uma pessoa, com data de volta: `ferias-e-afastamento-de-atendente.md`) × Recesso da empresa (a empresa inteira parada: `recesso-da-empresa-em-configuracoes.md`) × Offline por falta de ação, chamado nas notas de Offline por inatividade (`status-do-perfil.md`) × **Inatividade** da Conexão, que encerra o atendimento (`encerrar-por-inatividade.md`).
- Gestão de atendimentos (menu de ações em massa: `gestao-de-atendimentos.md`) × **Selecionar vários atendimentos** do Quadro de atendimentos (só nas notas de 07 e 08/12/2026).
- Agendamentos (mensagem programada) × Links de agendamento (o cliente marca uma reunião) × Reservas (módulo de hora marcada ou diária) × Reservas de mesa (PDV) × Agenda do Consultório × aba **Agenda** dos Serviços (módulo de ordens de serviço: `agenda-dos-servicos.md`).
- Campanhas × Mail Marketing (e-mail em massa); GPT Assistant (responde clientes) × GPT Actions (uma palavra combinada na conversa faz a IA trabalhar a mensagem, e o resultado vira tarefa, aviso, nota interna ou envio a outro sistema, sem nada ao cliente: `gpt-actions.md`) × Assistente de IA (responde perguntas da equipe sobre os dados) × MCP (assistentes de IA), que as notas chamam de Conexão com assistentes de IA (o assistente que a empresa já usa, ligado à plataforma por MCP: `mcp-assistentes-de-ia.md` e a linha do MCP em `references/mapa-por-objetivo.md`) × bloco **Agente de IA** do FlowBuilder Nativo (a IA conversa numa etapa do fluxo: `bloco-agente-de-ia.md`); Dashboard × Dashboard (legado), que conta diferente.
- Token da Conexão × Token da Empresa × token do MCP (o acesso de um assistente de IA, gerado para um usuário: `tokens-do-mcp.md`); Produtos do CRM × Produtos do PDV; Propostas do CRM × Propostas e contratos do Projeto; Tarefas × tarefas de um Projeto × Atividades da Oportunidade.
- Busca no Menu (campo do menu lateral, que acha telas e registros) × Busca Avançada (botão da lista de Chats, que acha um texto da conversa) × Pesquisar (menu dos atendimentos antigos).
- `X.md` × `X-em-configuracoes.md`: o primeiro explica o recurso, o segundo descreve a aba ou a seção em Configurações › Opções. Ex.: `avaliacoes.md` × `avaliacoes-em-configuracoes.md`; `carteira-de-clientes.md` × `contatos-em-configuracoes.md` (seção Carteiras de Clientes); `mensagem-de-aniversario.md` × `mensagens-automaticas-em-configuracoes.md`.

**Dois artigos ficam em `outros/` e não aparecem em `INDICE-recursos.md`:** Adicionar Tag e Tipos de Tags. Por isso as buscas incluem `outros`. O do Telegram, que ficava ali, agora é `telegram.md`, em `recursos/`.

**Busca com e sem acento.** O texto dos artigos tem acento; os nomes de arquivo, não. `grep -i 'rodizio'` acha 7 artigos, `grep -i 'rodízio'` acha 40. Busque com acento ou com `rod[ií]zio`. Termos curtos casam dentro de outras palavras: use `grep -w`.

**Mensagens de erro vêm em inglês.** Busque o texto exato com `grep -F`, sem traduzir.

**Os artigos usam palavras diferentes para a mesma coisa.** Quase todos dizem "Setor", mas "Fila" ainda aparece no lugar dele em textos da tela (**Fila principal**, no bloco Rodízio; **Filas / Setores**, na exportação de contatos), e "Departamento" é um nome antigo. A aba da conexão aparece como "Setores & Tempos" em 19 artigos e como "Filas & Tempos" em 1. `setores-e-chatbot.md` diz que hoje a plataforma chama de **Setor** em todo lugar (a palavra "fila" fica para o sentido de espera); "Filas & Tempos" é o nome antigo, que sobrou em `encerrar-por-inatividade.md`. Ao responder, use **Setor** e **Setores & Tempos**, e avise do nome antigo quando o artigo lido ainda o usar. Os títulos em `videos.md` também usam nomes diferentes dos artigos ("Filas & Chatbot"). A tela também escreve diferente dos artigos no nome do FlowBuilder (visto na tela em 25/11/2026, WS-30.215.0): os artigos dizem seção **Bot e FlowBuilder Nativo**, opção **Concatenação no FlowBuilder Nativo?** e selo **FlowBuilder Nativo** no card do Setor; a tela mostra **Bot e FlowBuilder**, **Concatenação no Flowbuilder?** e o selo **FlowBuilder**. O item de menu é **FlowBuilder Nativo**. Nesses três, diga os dois nomes. O menu das campanhas: os dois artigos de Nova Campanha (`nova-campanha.md`, `nova-campanha-api-oficial.md`) o escrevem no singular, **Campanha**; os outros (`fontes-de-contatos-para-campanhas.md`, `gatilho-via-campanha.md`) e o grupo do menu lateral, **Campanhas** (visto na tela em 06/12/2026, versão WS-30.388.0).

**Os artigos quase não têm links entre si.** Quando um artigo manda ver outro pelo nome ("saiba como em Pré-Requisitos de IA"), ache-o pelo título no índice.

**Onde fica uma opção.** `recursos/configuracoes.md` dá a regra: o que vale para a empresa inteira fica em Configurações; o que é por pessoa, no cadastro em Equipe; o que é por canal, em Conexões. Em Configurações › Opções, as abas são Geral, Atendimento, Contatos, Automação, Chamadas, Vendas e Integrações e segurança, e o campo **Pesquisar opção**, acima das abas, acha a opção pelo nome (`visao-geral-configuracoes.md`). A maioria das opções grava sozinha; alguns blocos têm botão próprio, como **SALVAR**. Há um quarto nível, que o cliente não enxerga: o que vale para todas as empresas da instância fica no card **Plataforma**, que só o Super Admin vê e não tem versão por empresa (`revendedor/recursos/plataforma-em-configuracoes.md`), e o que o Super Admin define para uma empresa (plano, bloqueios, chave da OpenAI) fica no cadastro dela, em Configurações › Empresas (`revendedor/recursos/configuracoes-editar-empresa.md`). Exemplo: **Exigir senha forte** é da instância e vale para os usuários de todas as empresas (`revendedor/recursos/marca-e-acesso-em-plataforma.md`); o que ela exige de quem troca a senha está em `trocar-minha-senha.md`.

**Item que não aparece pode ser plano, não permissão.** `recursos/tipos-de-perfil.md` diz que o que o plano da empresa não libera não aparece para ninguém. Os nomes das opções de plano estão na documentação do revendedor: `references/liberar-recursos.md` diz qual opção libera cada recurso e o que mais precisa estar ligado. Cite a opção pelo nome literal da tela e, ao cliente, diga que quem liga é quem fornece a plataforma. Preços continuam fora: a documentação não traz nenhum, não cite. Sobre a cobrança da Meta no WhatsApp Oficial, repita só o que o artigo diz, com as datas dele.

## Sinônimos: o que a pessoa diz × como a documentação chama

| A pessoa diz | Procure por | Onde |
|---|---|---|
| fila, departamento | Setor | `setores-e-chatbot.md` |
| atendente, operador, usuário | a mesma pessoa; o perfil dela se chama **User** ("agente", nos artigos, é o assistente de IA; a exceção é o **Ranking de Agentes** do Dashboard, que lista as pessoas da equipe) | `tipos-de-perfil.md`, `equipe-canais-no-dashboard.md` |
| conversa, chat, atendimento | ticket (protocolo é outra coisa) | `ticket-x-protocolo.md` |
| finalizar, fechar, concluir | encerrar; o botão é **Resolver** | `encerrar-ticket.md` |
| chatbot, robô, menu automático | menu de Setores na conexão, ou fluxo do FlowBuilder | `chatbot-e-menu-de-setores-na-conexao.md`, `flowbuilder.md` |
| disparo, envio em massa | Campanhas | `campanhas.md` |
| etiqueta | Tag | `tags.md` |
| variável, nome do cliente na mensagem | Mustaches `{{ }}`; no fluxo, `%nome%` | `mustaches.md`, `bloco-variavel.md` |
| modelo de mensagem | Template | `mensagem-template.md` |
| BM, Business Manager | Portfólio Empresarial (BM) | `portfolio-empresarial-bm.md` |
| WhatsApp normal, WhatsApp Web, QR | conexão por QR Code, canal não oficial | `adicionar-whatsapp-qrcode.md` |
| API do WhatsApp, WABA, Cloud API | API Oficial, conexão oficial. WABA é a conta do WhatsApp Business que guarda os números oficiais, não a API (ver glossário) | `entenda-a-api-oficial.md` |
| kanban, quadro | mais de uma tela possível: pergunte qual | ver "Títulos parecidos" |
| pipeline, negócio, lead no funil | Funil, Oportunidade, Board | `funis-do-crm.md`, `oportunidade-no-crm.md` |
| pesquisa de satisfação, nota do atendimento | Avaliações | `avaliacoes.md` |
| horário de atendimento, fora do horário | Expediente, aba Horários do Setor | `aba-horarios-em-setores-e-chatbot.md` |
| distribuição automática | Rodízio | `rodizios.md` |
| indicadores, métricas do atendimento, painel de números | Dashboard; para o atendente, Meus números | `dashboard.md`, `meus-numeros-do-atendente.md` |
| e-mail marketing, newsletter, e-mail em massa | Mail Marketing | `mail-marketing.md` |
| marcar horário, agenda online | depende do que se marca: reunião (Links de agendamento), consulta (Consultório), mesa, sala, quarto ou serviço (Reservas), horário na assistência técnica, oficina ou gráfica (aba Agenda dos Serviços). Pergunte | `links-de-agendamento.md`, `consultorio.md`, `reservas.md`, `agenda-dos-servicos.md` |
| ordem de serviço, OS, assistência técnica, oficina, gráfica, pedido da gráfica, prova da arte, petshop, banho e tosa, balança | Serviços. Petshop, banho e tosa e balanças também são tipos de negócio dos Serviços, cada um com artigo próprio | `servicos.md`, `ordem-de-servico.md`, `doctermoservicos-na-grafica.md`, `servicos-nas-balancas.md`, `servicos-no-petshop.md` |
| ficha do pet, vacina do pet, porte, pet que não volta mais | Ficha do Pet e Trazer o Tutor de Volta, no tipo **Petshop, banho e tosa** dos Serviços | `ficha-do-pet.md`, `trazer-o-tutor-de-volta.md` |
| ligar o Claude ou o ChatGPT na empresa, conector, MCP, token do assistente | MCP (assistentes de IA); nas notas, Conexão com assistentes de IA | `mcp-assistentes-de-ia.md`, `conectar-um-assistente-ao-mcp.md` |
| boas-vindas | Mensagem de saudação | `chatbot-e-menu-de-setores-na-conexao.md`, `aba-mensagens-em-setores-e-chatbot.md` |
| aplicativo, app | PWA | `aplicativo.md` |
| chat do site, widget | Web Chat ou Chat Externo | `web-chat.md`, `chat-externo.md` |
| verificação em duas etapas, 2FA | no login do painel: a empresa libera em **Habilitar 2FA na empresa**, na seção Segurança de Configurações, e cada pessoa liga a sua em **Minha conta › 2FA**. No número do WhatsApp: é da Meta, e aparece na migração de número | `autenticacao-em-dois-fatores-2fa.md`, `seguranca-em-configuracoes.md`, `trazer-um-numero-da-api-oficial-de-outra-plataforma.md` |
| número banido, bloqueado pelo WhatsApp | número bloqueado, restrição | `numero-bloqueado-no-whatsapp.md` |
| lista negra, bloquear um número, não quero mais receber mensagem desse número | Blacklist, que vale para todas as Conexões; o bloqueio de uma Conexão só é o **Ignorar Números** | `blacklist.md`, `bloquear-contato.md` |
| parar de mandar campanha, disparo ou agendamento para um número, o cliente pediu para não receber ofertas | Blacklist com o **Tipo de bloqueio** **Só disparos**: a pessoa continua sendo atendida; pelo fluxo, o bloco **Blacklist** | `bloco-blacklist.md`, `blacklist.md` |
| férias, folga, licença ou afastamento do atendente | Férias / afastamento, no menu **Férias e afastamentos** | `ferias-e-afastamento-de-atendente.md`, `atendente-afastado-em-configuracoes.md` |
| recesso, férias coletivas, empresa fechada no fim de ano | Recesso da empresa | `recesso-da-empresa-em-configuracoes.md` |

Os arquivos da última coluna ficam em `references/docs/recursos/`. Mais termos em `references/glossario.md`.

## Como responder

Quem lê não é técnico e está com o painel aberto. A resposta precisa permitir que a pessoa execute sem voltar para perguntar:

1. **Uma frase** dizendo o que vai ser feito e, se couber, onde.
2. **Quem pode fazer**, quando o artigo diz ("só o administrador tem este menu"). Se o artigo não diz, confira o menu em `recursos/tipos-de-perfil.md`; se continuar sem resposta, não afirme.
3. **Para qual canal vale**, quando a resposta muda de um canal para outro.
4. **Passo a passo numerado**, com o caminho do menu e os nomes de botões e campos em negrito, escritos como no artigo. Não traduza nem "melhore" nome de botão: a pessoa vai procurar a palavra exata na tela.
5. **Avisos** do artigo que evitam perda (ação sem desfazer, mensagem que deixa de ser entregue).
6. **Fonte:** título do artigo e o link da linha **Fonte** do cabeçalho. Quando a resposta junta vários artigos, cite os dois ou três que sustentam os passos, não todos os que você consultou. Caminho de arquivo desta skill (`recursos/encerrar-por-inatividade.md`) não vai na resposta, porque a pessoa não tem esses arquivos: vão o título do artigo e o link da linha **Fonte**.

Não descreva o que estaria numa imagem ou num vídeo: eles não foram transcritos. Não copie o artigo inteiro; entregue o trecho que resolve. O que você deduziu e o artigo não diz (a consequência de um problema, a causa provável) fica de fora ou vem marcado como dedução sua, separado do que é do artigo.

**Exemplo 1: como fazer.** Pedido: "como faço pro sistema fechar sozinho a conversa quando o cliente some?"
Busca: mapa por objetivo → `recursos/encerrar-por-inatividade.md`. Entrega: uma frase ("isso é o Encerramento por Inatividade, configurado em cada conexão"); os passos (menu **Conexões** → editar a conexão → aba **Setores & Tempos**, avisando que este artigo ainda a chama de **Filas & Tempos** → campos **Inatividade**; depois a aba **Mensagens** → **Mensagem por Inatividade**); os dois avisos do artigo (o sistema não encerra se a última mensagem foi do cliente; tempo curto demais fecha conversa de quem só demorou); a fonte: "Encerrar por Inatividade (Atendendo)", com o link.

**Exemplo 2: por que não funciona.** Pedido: "meu whatsapp desconectou, como reconecto?"
A resposta depende do canal, então pergunte primeiro: "O número foi conectado lendo um QR Code ou pela conta da Meta (API Oficial)?". QR Code → dois artigos, com passos diferentes: primeiro o de `recursos/adicionar-whatsapp-qrcode.md` (**Reconectar**; se não voltar, **Novo QR**), depois, se não resolver, o de `recursos/conexao-desconectada.md` (**Excluir Sessão**, **Reiniciar Conexões**, **Ver QR Code**, com o aviso de não clicar na lixeira), dizendo que a documentação traz os dois caminhos e citando as duas fontes. Oficial → `recursos/verificar-agora-e-reconectar.md` (**Verificar agora**, **Reconectar**, com o aviso de não excluir a conexão). Os artigos dizem a causa e como reconectar; não dizem o que acontece com as mensagens enquanto a conexão está caída, então isso não entra na resposta como fato.

**Exemplo 3: o que mudou.** Pedido: "teve novidade no PDV em novembro?"
Busca: `grep -l -i 'pdv' recursos/atualizacoes-2026-11-*.md`, depois as seções de PDV de cada dia. Entrega: lista curta por data, uma linha por novidade, o que exige ação e os links dos artigos de cada dia.

**Exemplo 4: a resposta muda conforme o público.** Pedido: "como mudo a cor do painel?"
A Central de Ajuda não documenta mudar as cores do painel: do painel, só traz o botão **Tema**, na barra de cima, que alterna entre o modo claro e o escuro (`trilhas/conheca-a-tela-da-plataforma.md`); o resto é a aparência de páginas vistas pelo cliente (Web Chat, Chat Externo, Link na Bio, Cardápio e Loja Digital). A documentação do revendedor documenta: cores em **Configurações › Cores** (`revendedor/recursos/configuracoes-cores.md`) e logotipos em **Configurações › Logotipos / Ícones** (`revendedor/recursos/configuracoes-logotipos-icones.md`). As duas telas são do Super Admin e valem para a instância inteira; logotipo por empresa não existe, e cor por empresa só pelo **CSS desta empresa**, no cadastro dela, que também é do Super Admin (`revendedor/recursos/configuracoes-editar-empresa.md`). Ao cliente: confirme se era o painel, mostre o botão **Tema**, diga que cores e logotipos são da instância e que a mudança se pede a quem fornece a plataforma, sem mandar abrir essas telas. Ao revendedor: passe o caminho, com o título e o link do artigo. CSS e JS são da skill `cmv-painel-css-js`.

## Onde termina esta skill

| O pedido é… | Skill |
|---|---|
| Escrever código, montar payload, chamar endpoint, configurar webhook no n8n | `cmv-api` |
| Usar as APIs administrativas do revendedor (as do Super Admin, que agem sobre as empresas da instância) | `cmv-api` |
| Desenhar ou gerar um fluxo de chatbot ou automação | `cmv-flowbuilder` |
| Escrever o prompt do GPT Assistant ou ajustar a IA | `cmv-agente-ia` |
| Redigir respostas rápidas, templates, textos de campanha e de agendamento | `cmv-mensagens` |
| Mudar aparência ou comportamento do painel com CSS e JS | `cmv-painel-css-js` |

Esta skill continua valendo para a parte de "onde fica e como se usa" desses mesmos recursos: onde cadastrar o token da conexão, como abrir o editor de fluxos, onde colar o prompt, como criar uma campanha. Explique o uso e, quando o pedido passar para produzir o material, indique a skill vizinha.
