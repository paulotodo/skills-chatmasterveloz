---
name: cmv-mensagens
description: "Redige mensagens prontas para colar no Chat Master Veloz (CMV, chatmasterveloz): respostas rápidas, templates da API Oficial do WhatsApp, campanhas de WhatsApp e e-mail (Mail Marketing, até em HTML), agendamentos, aniversário, saudação e fora de expediente, ausência e encerramento, com as variáveis certas. Quem tem esta skill atende pelo CMV: carregue-a antes de escrever, melhorar ou revisar qualquer texto que a empresa envia a clientes e contatos (aviso, cobrança, lembrete, confirmação, reativação, pós-venda, boas-vindas, mensagem automática), por mais simples que pareça e mesmo sem citar o CMV, \"resposta rápida\" ou \"template\"; não use para e-mail fora do Mail Marketing (Gmail, Outlook), roteiro de ligação, post ou impresso, nem para outra ferramenta. Vale também para template reprovado, categoria utilidade ou marketing, janela de 24h, cobrança da Meta e risco de bloqueio. Não cobre fluxo de chatbot (cmv-flowbuilder), envio de template por API (cmv-api) nem prompt de IA (cmv-agente-ia)."
---

# cmv-mensagens: redigir mensagens para o Chat Master Veloz

Esta skill transforma um pedido como "cria respostas rápidas para minha clínica" em material pronto: o texto de cada mensagem, com as variáveis na sintaxe que o campo aceita, o lugar exato do painel onde cadastrar e os avisos de risco que a documentação registra.

Quem pede costuma não ser técnico. A resposta precisa poder ser seguida por alguém que só sabe abrir o painel e colar.

## Fluxo de trabalho

### 1. Descubra o tipo de conexão antes de escrever

É a primeira pergunta porque muda quase tudo: o que pode ser enviado, se precisa de aprovação, se custa e qual é o risco.

| | Conexão oficial (API Oficial) | Conexão por QR Code (não oficial) |
|---|---|---|
| Falar primeiro ou depois de 24h sem resposta do cliente | Só por template aprovado pela Meta | Texto livre |
| Dentro da janela de atendimento | Texto livre | Não se aplica |
| Cobrança por mensagem enviada | Sim, pela Meta | Não |
| Risco principal | Template reprovado, mensagem que não é entregue, custo | Bloqueio do número, que pode ser definitivo |

Se a pessoa não souber qual usa, ensine a conferir: no menu **Conexões**, o card da conexão oficial tem os botões **Gestão de Templates** e **Limitador de Mensagens**; a conexão por QR Code não tem. Se ela usa as duas, ou não respondeu, entregue as duas versões identificadas, em vez de escolher por ela.

Artigos: `references/docs/recursos/whatsapp-oficial-x-nao-oficial.md`, `references/docs/recursos/entenda-a-api-oficial.md`, `references/docs/recursos/janela-de-atendimento.md`.

E-mail só entra quando vai pelo **Mail Marketing** do CMV, e aí esta pergunta não se aplica: siga para o passo 2 e para a seção 11 de `references/regras-por-tipo-de-mensagem.md`. E-mail avulso (Gmail, Outlook, outra ferramenta) fica fora desta skill.

### 2. Levante o contexto com poucas perguntas

Pergunte de uma vez só, e apenas o que falta:

1. Negócio e o que vende (segmento, produto ou serviço).
2. Para quem é a mensagem (cliente novo, cliente ativo, inadimplente, quem sumiu).
3. Objetivo: o que o cliente deve fazer depois de ler.
4. Tom (formal, próximo, descontraído) e nome da empresa.

Em pedido de cobrança, ou de qualquer aviso que se repete, pergunte também, porque as respostas decidem entre agendamento e campanha (armadilha 9):

5. Qual é o dia do vencimento e em que dia a mensagem deve sair (no dia, antes ou depois).
6. Se o valor ou o link de pagamento mudam de um cliente para outro.
7. Quantos clientes recebem.

Se o pedido já traz o suficiente, não trave: escreva, declare as suposições em uma linha e deixe entre colchetes o que só o usuário sabe (`[link]`, `[data]`, `[valor]`); em resposta rápida, quem manda é a armadilha 15.

### 3. Escolha o tipo de mensagem

| O usuário quer… | Tipo no CMV | Observação |
|---|---|---|
| Textos que o atendente dispara no meio da conversa | Resposta rápida | Texto, mídia, contato, localização ou fluxo |
| Avisar ou abordar clientes pela conexão oficial fora da janela | Template | Utilidade ou Marketing |
| Mandar a mesma mensagem para muita gente | Campanha | Por QR Code: 5 variações de texto. Oficial: um template |
| Repassar a alguns contatos, pelo atendimento, uma mensagem que já está numa conversa | **Encaminhar** | Só WhatsApp, pela conexão da conversa, um contato por vez. Não é campanha: na conexão por QR Code vale a armadilha 19 deste SKILL.md |
| Mandar algo para um contato em data futura, ou todo mês | Agendamento | Na oficial, só com template |
| Avisar de uma vez todos os clientes em atendimento com um atendente | Mensagem a todos os atendimentos | Pelo Quadro de atendimentos; vira um agendamento por contato; grupos ficam de fora (visto na tela em 25/11/2026, WS-30.215.0); `{{name}}` e `{{firstName}}` |
| Parabenizar no dia do aniversário | Mensagem de Aniversário | Um texto só, enviado às 10h |
| O que o cliente lê ao chegar ou fora do horário | Mensagens do Setor (e da Conexão) | Saudação, fora de expediente |
| Aviso de que o atendente saiu por pouco tempo; despedida | Mensagem de Ausência; Mensagem de conclusão/Despedida | Campos do Perfil, do atendente, do Setor e da Conexão |
| Responder sozinho quem escreve para um atendente de férias, licença, folga ou afastado | **Atendente afastado** › **Responder o cliente**, ou a **Resposta ao cliente** do afastamento da pessoa | **Configurações › Opções › Automação** (a empresa toda) ou **Férias e afastamentos** (só aquela pessoa, mesmo com a ação desligada); uma vez por protocolo; variáveis próprias, como `{{volta}}` (seção 8) |
| Avisar quem escreve nas férias coletivas, no fim de ano ou num feriado prolongado | **Mensagem do recesso** | **Configurações › Opções › Geral**, seção **Recesso da empresa**, só do administrador; uma vez por recesso; variáveis próprias (seção 8) |
| Responder no WhatsApp quem aperta o botão de interesse numa live | **Mensagem** da aba **WhatsApp** do **Live Shopping** | Até 2.000 caracteres; variáveis próprias, como `{{nome}}` e `{{botao}}`; na oficial, começa por um modelo aprovado não descrito (seção 8) |
| Mandar o link de pagamento a quem entrou na fila de uma peça da live | Link de pagamento da venda por ordem de pagamento do **Live Shopping** | Sai sozinho, sem campo de texto descrito; na oficial, para quem nunca conversou com a empresa, um modelo aprovado em **Modelo do link de pagamento (venda por ordem de pagamento)**: se ele usa `{{pagamento}}` ou `{{1}}`, não está documentado (seção 8) |
| Convidar para um evento (casamento, festa, evento corporativo) com um link para confirmar presença | Convite da **Lista de Convidados** do projeto | Bloco **Convidados** › **Mandar os convites**; `{{nome}}`, `{{evento}}` e `{{link}}`; **Mandar os convites** não reenvia a quem já recebeu, e o ícone da linha reenvia a uma pessoa (seção 8) |
| Mandar um e-mail em massa (promoção, novidade, convite) pelo CMV | E-mail do Mail Marketing | Modelo (assunto, pré-cabeçalho, blocos ou HTML) e campanha; variáveis próprias |
| Confirmar, lembrar ou avisar sozinho quem marcou reunião, consulta ou reserva pelo CMV | Aviso automático de agenda | Links de agendamento, Consultório ou Reservas; cada módulo tem a sua lista de variáveis (seção 12) |
| Avisar o cliente a cada etapa da ordem de serviço, do pedido da gráfica ou do atendimento do petshop, ou mandar a prova da arte | Aviso por etapa dos Serviços | Aba **Avisos** do menu **Serviços**, com variáveis próprias (`{{os}}`, `{{equipamento}}`…); a prova da arte e a agenda dos Serviços têm os seus textos (seção 12) |
| Chamar o tutor de volta ao petshop: hora do próximo banho, vacina vencendo, aniversário do pet | Aviso **Trazer o tutor de volta** dos Serviços | Só no tipo **Petshop, banho e tosa**; aba **Avisos**; uma vez por pet e por período; variáveis próprias (`{{pet}}`, `{{dias}}`, `{{vacina}}`…) (seção 12) |
| Avisar o cliente quando a tarefa é criada, antes do horário dela, quando o projeto muda de situação, ou lembrar e cobrar a parcela do projeto | Aviso ao cliente das Tarefas e dos Projetos | Um texto para a empresa toda, com variáveis próprias (seção 12) |
| Mandar algo sozinho um tempo depois de pôr uma tag no atendimento (follow-up, cobrança) | Remarketing da tag | Um fluxo (`cmv-flowbuilder`) ou, pela conexão oficial, um template aprovado, também fora da janela (seção 2) |

Um pedido pode render mais de um tipo. "Campanha de reativação" na oficial, por exemplo, é um template de Marketing mais a lista com os campos extras preenchidos.

### 4. Redija consultando o material, nesta ordem

1. `references/regras-por-tipo-de-mensagem.md` — a ficha do tipo: campos, variáveis aceitas, limites. É a fonte para qualquer afirmação sobre o produto. Abra a ficha antes de escrever, mesmo em pedido que parece simples: a ordem dos passos da tela, os nomes exatos dos campos, os valores que o artigo recomenda e os links para citar estão nela, não neste arquivo.
2. `assets/modelos.md` — ponto de partida por objetivo. Adapte; não entregue o modelo cru.
3. `references/boas-praticas-de-redacao.md` — revisão de texto. São recomendações gerais de comunicação, não regras da plataforma: ao falar com o usuário, não as apresente como exigência do CMV ou da Meta.
4. O artigo de origem em `references/docs/`, quando precisar de um detalhe que a ficha não traz.

### 5. Entregue no formato padrão, com passo a passo e avisos

Veja "Formato de entrega" abaixo. Toda entrega termina com os riscos que se aplicam àquele caso, cada um com o artigo citado.

## Como consultar a documentação

A cópia da Central de Ajuda está em `references/docs/` (um arquivo por artigo). Não leia tudo. A pasta `references/docs/revendedor/` traz artigos de outra documentação, a do revendedor (quem fornece a plataforma): veja "Dois públicos", abaixo.

1. Abra `references/docs/INDICE.md` e localize o artigo pelo título. Cada linha traz o título, o caminho do arquivo e o link da **Fonte**: dá para citar um artigo sem abri-lo.
2. Com terminal, busque o termo: `grep -il 'descadastramento' references/docs/recursos/*.md` e depois `grep -n -i 'descadastramento' references/docs/recursos/nova-campanha.md`. Sem terminal, abra o artigo indicado pelo índice.
3. Leia só o artigo necessário. Os blocos `> **[RESUMO]**`, `> **[DUVIDAS]**` e `> **[ERROS]**` concentram o passo a passo e as armadilhas.
4. Ao afirmar algo sobre o produto, cite o **título do artigo** e o link da **Fonte** (está no `INDICE.md`, no cabeçalho do artigo e, já ao lado do título, nas linhas **Artigos:** das fichas). A linha **Menu** do cabeçalho do artigo é o caminho na Central de Ajuda, não no painel: o caminho que a pessoa clica está no corpo do artigo, e, quando o artigo não diz por onde se chega à tela, diga que isso não está documentado.

Regras de honestidade, e o motivo de cada uma:

- **Só afirme o que está no artigo**, ou o que a ficha marca como "visto na tela em 25/11/2026 (WS-30.215.0)": nomes de campos e botões conferidos no painel real nessa versão, só leitura. O usuário vai colar o texto e disparar para clientes; uma variável inventada chega ao cliente como texto literal com chaves, e um caminho de menu errado faz a pessoa desistir.
- **Imagens não foram transcritas.** Alguns formulários só aparecem em imagem. Não descreva campos que você não leu em texto.
- **Diga "a documentação não cobre isso"** quando for o caso, e proponha um teste antes do envio real (ver "Teste antes do envio").
- **Não misture variantes de conexão.** O que vale para a oficial não vale para a por QR Code, e vice-versa. Os artigos dizem por extenso a que conexão se aplicam ("conexão oficial", "por QR Code"); a comparação está em `references/docs/recursos/whatsapp-oficial-x-nao-oficial.md`.
- **Não cite preços.** A cobrança é da Meta e muda; diga que existe, quem cobra e o que conta (ver "Quando perguntarem quanto custa"); para o valor, indique a página **Calculadora da API Oficial**, da Central. O nome de uma opção de plano pode ser citado, literal como está no artigo (**Campanhas**, **Agendamentos**, **Mail Marketing**): é ele que responde "esse menu não aparece para mim" (fichas 3, 5 e 11).
- **Dois públicos.** Por padrão, quem pede é cliente de uma empresa: ele não tem a tela **Configurações › Planos** nem a **Visão geral do parceiro** da Meta. Quando um recurso depende de liberação, diga o nome da opção e que quem liga é quem fornece a plataforma (o suporte); não mande o cliente a uma tela que ele não tem nem a um link do site do revendedor. Revendedor (Super Admin, dono da instância) é quem diz que é, ou fala em "meus clientes", "minha carteira", plano, instância, parceiro da Meta: para ele, use os artigos de `references/docs/revendedor/` e cite o título e o link da **Fonte** deles. Depois de mudar o plano, quem estava com a plataforma aberta precisa recarregar a página.
- **Não afirme regra da Meta de memória.** Aprovação de template é decisão da Meta e não pode ser garantida; o que os artigos dizem sobre reprovação está reunido numa lista única na ficha de template.
- **Variável `{{...}}` se copia, não se digita de memória.** A referência da sintaxe e da lista de códigos é `references/docs/recursos/mustaches.md`. Antes de entregar, confira cada variável do texto contra a lista desse artigo, letra por letra. No e-mail do Mail Marketing, a lista é a de `references/docs/recursos/modelos-de-e-mail-blocos-e-html.md`; nos avisos de agenda, a do módulo (seção 12 da ficha); na mensagem do Live Shopping e no convite da Lista de Convidados, a do campo (seção 8 da ficha).

## Mapa do material

| Preciso de… | Onde |
|---|---|
| Campos, variáveis, limites e avisos de cada tipo | `references/regras-por-tipo-de-mensagem.md` |
| Sintaxe e lista oficial das variáveis `{{...}}` (mustaches) | `references/docs/recursos/mustaches.md` |
| As cinco famílias de variável e o que cada campo confirma | `references/regras-por-tipo-de-mensagem.md`, seção 0 |
| O que causa reprovação de template, pausa ou bloqueio (lista única) | `references/regras-por-tipo-de-mensagem.md`, seção 2 |
| Roteiro de custo da API Oficial, sem valores | `references/regras-por-tipo-de-mensagem.md`, seção 9 |
| Pontos em que os artigos se contradizem | `references/regras-por-tipo-de-mensagem.md`, seção 10 |
| Modelos por objetivo (saudação, ausência, cobrança, confirmação, lembrete, pós-venda, pesquisa, reativação, retorno do tutor do petshop, aniversário, carrinho, live, convite de evento) | `assets/modelos.md` |
| Critérios de redação e lista de conferência | `references/boas-praticas-de-redacao.md` |
| Resposta rápida de texto, a tela, a categoria, como a barra `/` busca e a barra das respostas rápidas mais usadas | `references/docs/recursos/resposta-rapida-envio-de-texto.md`, `references/docs/recursos/visao-geral-respostas-rapidas.md` |
| Resposta rápida de mídia, contato, localização e fluxo | `references/docs/recursos/resposta-rapida-envio-de-midia.md`, `references/docs/recursos/resposta-rapida-envio-de-contato.md`, `references/docs/recursos/resposta-rapida-envio-de-localizacao.md`, `references/docs/recursos/resposta-rapida-de-fluxo.md` |
| Banco de ideias de respostas rápidas por área | `references/docs/recursos/ideias-de-respostas-rapidas.md` |
| Template: categorias, modelos, erros | `references/docs/recursos/mensagem-template.md` |
| Template: onde criar, sincronizar, grupos, erros de envio; o **ENVIAR TEMPLATE** da conversa e a Resposta na Volta | `references/docs/recursos/whatsapp-oficial-gestao-de-templates.md`, `references/docs/trilhas/crie-o-seu-primeiro-template-e-retome-a-conversa-com-ele.md` |
| Template: o formulário **NOVO TEMPLATE** (com o **Sugerir com IA** e o formulário próprio da **Autenticação**) e a criação na Meta | `references/docs/recursos/criar-template-pela-plataforma.md`, `references/docs/recursos/criar-template-no-gerenciador-do-whatsapp.md` |
| Template recusado, pausado ou desabilitado; códigos de erro de entrega | `references/docs/recursos/template-recusado-pausado-ou-desabilitado.md`, `references/docs/recursos/erros-de-entrega-do-whatsapp-oficial.md`, `references/docs/trilhas/resolva-quando-a-meta-recusa-ou-segura-o-envio.md` |
| Campanha por QR Code | `references/docs/recursos/nova-campanha.md`, `references/docs/recursos/configurar-campanhas.md` |
| Campanha oficial e a planilha com extras | `references/docs/recursos/nova-campanha-api-oficial.md` |
| Listas de contatos | `references/docs/recursos/fontes-de-contatos-para-campanhas.md` |
| Agendamentos | `references/docs/recursos/adicionar-agendamento.md`; pela conversa: `references/docs/trilhas/deixe-uma-mensagem-pronta-para-enviar-depois.md` |
| Mensagem a todos os atendimentos de um atendente | `references/docs/recursos/quadro-de-atendimentos-por-atendente.md`, `references/docs/recursos/atualizacoes-2026-11-21.md` |
| Aniversário | `references/docs/recursos/mensagem-de-aniversario.md`, `references/docs/recursos/mensagens-automaticas-em-configuracoes.md` |
| Mensagens automáticas da empresa (Saída Forçada, Encaminhamento, Aniversário) e o aviso ao atendente (Notificação Externa) | `references/regras-por-tipo-de-mensagem.md`, seção 8; `references/docs/recursos/mensagens-automaticas-em-configuracoes.md`, `references/docs/trilhas/leve-ao-setor-quem-parou-no-menu.md`, `references/docs/trilhas/saiba-na-hora-que-chegou-cliente.md` |
| Respostas automáticas das Automações do Instagram (comentário, Direct, story) | `references/regras-por-tipo-de-mensagem.md`, seção 8; `references/docs/recursos/automacoes-do-instagram.md` |
| Template no remarketing da tag | `references/regras-por-tipo-de-mensagem.md`, seção 2; `references/docs/recursos/remarketing-em-tags.md`, `references/docs/recursos/atualizacoes-2026-11-26.md` |
| Saudação e fora de expediente do Setor; saudação no máximo uma vez por dia | `references/docs/recursos/aba-mensagens-em-setores-e-chatbot.md`, `references/docs/recursos/aba-horarios-em-setores-e-chatbot.md`, `references/docs/trilhas/avise-quem-escreve-fora-do-horario.md`, `references/docs/recursos/bot-e-flowbuilder-em-configuracoes.md` |
| Mensagens da Conexão (saudação, conclusão, fora de expediente, avaliação, inatividade) e menu de Setores | `references/docs/recursos/adicionar-whatsapp-qrcode.md`, `references/docs/recursos/adicionar-whatsapp-oficial.md`, `references/docs/recursos/chatbot-e-menu-de-setores-na-conexao.md` |
| Ausência, encerramento e despedida (da Conexão, do Setor e do atendente), e a despedida por inatividade | `references/docs/recursos/mensagem-de-ausencia.md`, `references/docs/recursos/mensagem-de-encerramento.md`, `references/docs/trilhas/responda-por-quem-saiu-um-instante.md`, `references/docs/trilhas/encerre-com-despedida-quem-parou-de-responder.md` |
| Férias, licença ou folga de um atendente (**Atendente afastado**) e **Recesso da empresa** | `references/regras-por-tipo-de-mensagem.md`, seção 8; `references/docs/recursos/atendente-afastado-em-configuracoes.md`, `references/docs/recursos/ferias-e-afastamento-de-atendente.md`, `references/docs/recursos/recesso-da-empresa-em-configuracoes.md` |
| Mensagem do botão de interesse do **Live Shopping**, o modelo do link de pagamento da venda por ordem de pagamento e a lista de campanha de quem assistiu | `references/regras-por-tipo-de-mensagem.md`, seções 8 e 3; `references/docs/recursos/aba-whatsapp-em-live-shopping.md`, `references/docs/recursos/venda-por-ordem-de-pagamento-em-live-shopping.md`, `references/docs/recursos/aba-geral-em-live-shopping.md`, `references/docs/recursos/participantes-e-historico-em-live-shopping.md` |
| Convite da **Lista de Convidados** do projeto (o **Roteiro do Evento** não envia mensagem) | `references/regras-por-tipo-de-mensagem.md`, seção 8; `references/docs/recursos/lista-de-convidados-do-projeto.md`, `references/docs/recursos/roteiro-do-evento.md` |
| **Encaminhar** uma mensagem a vários contatos pelo atendimento | `references/regras-por-tipo-de-mensagem.md`, seção 8; `references/docs/recursos/encaminhar-mensagem.md` |
| Texto da autorização da gravação da videochamada (o mesmo que lê o convidado do palco da live) e mensagem de recusa de chamada | `references/regras-por-tipo-de-mensagem.md`, seção 8; `references/docs/recursos/chamadas-em-configuracoes.md`, `references/docs/recursos/convidados-no-palco-em-live-shopping.md` |
| Pesquisa de satisfação (Avaliações) | `references/docs/recursos/avaliacoes.md`, `references/docs/recursos/avaliacoes-em-configuracoes.md` |
| Janela de 24h, a janela grátis de quem chega por anúncio (até 7 dias, só para a cobrança: o prazo da mensagem livre continua de 24 horas) e o **Abrir sem template** | `references/docs/recursos/janela-de-atendimento.md` |
| Cobrança da API Oficial e onde acompanhar o consumo e o custo estimado | `references/docs/trilhas/a-cobranca-do-whatsapp-oficial-mudou.md`, `references/docs/trilhas/entenda-quando-a-meta-cobra.md`, `references/docs/trilhas/medir-quanto-voce-ja-enviou-no-mes.md`, `references/docs/recursos/limitador-de-mensagens.md` |
| Onde ficam os valores da Meta por categoria (página com a estimativa em real) | `references/docs/recursos/calculadora-meta.md` |
| Número na Blacklist: **Bloqueio total** (não recebe nada e não é atendido), **Só disparos** (o caminho para quem pede para não receber: segue atendido, sem campanha, remarketing, agendada nem automação) ou **Personalizado**; o bloco **Blacklist** do fluxo | `references/regras-por-tipo-de-mensagem.md`, seção 9; `references/docs/recursos/blacklist.md`, `references/docs/recursos/bloco-blacklist.md` |
| Bloqueio de número, opt-in, limites de envio | `references/docs/recursos/numero-bloqueado-no-whatsapp.md`, `references/docs/recursos/qualidade-do-numero-e-limite-de-envio.md`; do revendedor: `references/docs/revendedor/trilhas/qualidade-e-limite-de-envio-do-numero.md`, `references/docs/revendedor/trilhas/bloqueio-whatsapp.md`, `references/docs/revendedor/trilhas/portfolio-empresarial-bm.md` |
| Menu que não aparece: o que libera Campanhas, Agendamentos e Mail Marketing | `references/regras-por-tipo-de-mensagem.md`, seções 3, 5 e 11; do revendedor: `references/docs/revendedor/recursos/como-habilitar-campanhas.md`, `references/docs/revendedor/recursos/como-habilitar-agendamentos.md`, `references/docs/revendedor/recursos/como-habilitar-mail-marketing.md`, `references/docs/revendedor/recursos/configuracoes-planos.md` |
| Meio de pagamento na Meta | `references/docs/recursos/forma-de-pagamento-do-whatsapp-oficial.md` |
| Corrigir uma mensagem já enviada ao cliente | `references/docs/recursos/editar-mensagem-enviada-ao-cliente.md` |
| E-mail do Mail Marketing: modelo, variáveis, campanha, listas, descadastro | `references/regras-por-tipo-de-mensagem.md`, seção 11; `references/docs/recursos/modelos-de-e-mail-blocos-e-html.md`, `references/docs/recursos/campanhas-de-e-mail.md` |
| Avisos dos Serviços (etapas da ordem de serviço, do pedido da gráfica ou do atendimento do petshop, prova da arte, retorno do tutor, agenda) e a marca **Enviado automaticamente** na conversa | `references/regras-por-tipo-de-mensagem.md`, seção 12; `references/docs/recursos/aba-avisos-em-servicos.md`, `references/docs/recursos/trazer-o-tutor-de-volta.md`, `references/docs/recursos/prova-da-arte-nos-servicos.md`, `references/docs/recursos/agenda-dos-servicos.md`, `references/docs/recursos/atualizacoes-2026-11-25.md` |
| Avisos ao cliente das Tarefas e dos Projetos (situação, sessões e parcelas a receber) | `references/regras-por-tipo-de-mensagem.md`, seção 12; `references/docs/recursos/avisos-ao-cliente-em-tarefas.md`, `references/docs/recursos/avisos-ao-cliente-em-projetos.md`, `references/docs/recursos/parcelas-a-receber-do-projeto.md` |
| Avisos automáticos de agenda (Links de agendamento, Consultório, Reservas): onde fica o texto, quando sai, variáveis de cada módulo | `references/regras-por-tipo-de-mensagem.md`, seção 12; `references/docs/recursos/links-de-agendamento.md`, `references/docs/recursos/aba-confirmacao-em-cadastros-do-consultorio.md`, `references/docs/recursos/aba-avisos-em-reservas.md` |

## Armadilhas encontradas na documentação

Cada uma já causou, ou causaria, uma entrega errada. Confira antes de responder.

1. **Cinco famílias de variável.** `{{firstName}}` (mustache da plataforma), `{{1}}` (template), `{nome}` / `%variavel%` (preenchimento do bloco Template no FlowBuilder), `{{primeiro_nome}}` / `{{nome}}` (só no e-mail do Mail Marketing) e `{{cliente}}` / `{{paciente}}` / `{{data}}` (só nos avisos automáticos de agenda, dos Serviços, das Tarefas e dos Projetos, com uma lista para cada módulo: seção 12; e, com listas próprias, `{{nome}}` / `{{volta}}` na **Mensagem do recesso** e nos textos do **Atendente afastado**, `{{nome}}` / `{{botao}}` / `{{live}}` (e outras) na mensagem do **Live Shopping**, e `{{nome}}` / `{{evento}}` / `{{link}}` no convite da **Lista de Convidados**: seção 8) não são intercambiáveis. Fora do e-mail, do recesso, do afastamento, da live e do convite, `{{nome}}` não existe; e, onde existe, muda de sentido: no e-mail é o nome como está na lista, no convite o primeiro nome do convidado, na live o nome digitado ao entrar. `{{cliente}}` não vale em resposta rápida, campanha, template nem e-mail. Caso à parte: o **Modelo do link de pagamento** da live, na conexão oficial, cita `{{pagamento}}`, `{{preco}}`, `{{prazo}}` e `{{ate}}`; se o template leva esses nomes ou as numeradas `{{1}}`, não está documentado (seção 8).
2. **Mustache é exato** (`references/docs/recursos/mustaches.md`). Maiúsculas contam (`{{firstName}}`, não `{{firstname}}`), não pode haver espaço dentro das chaves e não dá para inventar código: o que o sistema não reconhece vai literal para o cliente.
3. **Nem todo campo confirma variáveis.** O artigo do Setor confirma `{{name}}` na saudação; o da resposta rápida confirma que há variáveis (exemplo `{{firstName}}`); o de Mensagens automáticas confirma `{{ms}}` e `{{name}}` na **Mensagem de Encaminhamento**; as trilhas de "Nenhum Cliente sem Resposta" confirmam `{{name}}` na fora de expediente do Setor, na **Mensagem de Ausência** e na de encerramento após inatividade (seções 7 e 8 da ficha). No agendamento, só a variável da resposta rápida escolhida pela barra **/** no campo **Mensagem** (seção 5). Para mensagem simples de campanha, aniversário e conclusão, nada confirma. Nesses, escreva sem variável ou avise que é para testar.
4. **Utilidade contaminada.** Uma única frase de oferta num template de Utilidade faz o modelo inteiro virar Marketing; e Utilidade com linguagem vendedora é aprovada e cobrada como Marketing (Template Recusado, Pausado ou Desabilitado e a trilha do WhatsApp Oficial) ou, pelo artigo Mensagem Template, recusada (seção 10 da ficha). O **Sugerir com IA** do **NOVO TEMPLATE** também pode mudar a categoria: revise o que ele preencher. Cobrança e aviso: informe e pare. A oferta vai em outro template.
5. **Editar template aprovado tira ele do ar** até nova aprovação, e excluir apaga também na Meta. Ao revisar um template em uso, sugira criar um novo em vez de editar.
6. **Na campanha oficial o extra2 é a `{{1}}`.** O extra1 é a imagem do cabeçalho. Só há campos para `{{1}}` a `{{5}}`: template para campanha não deve ter mais de cinco variáveis no corpo. Template com variável exige **Lista de Contato** com os extras preenchidos; variável vazia faz a Meta recusar.
7. **Campos que não se usam na campanha oficial:** **Gatilho**, **Caracteres Ocultos**, **Mensagem de Descadastramento** e mais de uma conexão. Em template de Marketing, ponha a opção de saída no próprio texto: é recomendação desta skill, não frase de artigo, e assim deve ser dita.
8. **Agendamento na oficial ignora o texto digitado.** É obrigatório escolher um template; o que for escrito por cima é sobrescrito, e texto livre sem template falha mesmo com a janela aberta.
9. **Cobrança recorrente na oficial: no agendamento, template de texto fixo.** Os artigos não dizem como as variáveis `{{1}}`, `{{2}}` de um template são preenchidas num agendamento, então não entregue template com variável para esse uso. O agendamento é descrito com um campo **Contato**, um cliente por agendamento; agendar para vários de uma vez não está documentado. Quando nome, valor ou link mudam por cliente, o caminho documentado é a campanha pela API Oficial, com **Lista de Contato** e campos extras. Mas os artigos de Campanhas só descrevem data e hora de início, pausa e reinício: repetição mensal de campanha não está documentada. Diga isso e explique que, pelo que está descrito, é uma campanha nova a cada mês (a lista pode ser reaproveitada, com os campos extras atualizados).
10. **Mensagem de aniversário na oficial** é texto comum: com a janela fechada, é bloqueada. A alternativa documentada é a lista **Por Aniversário** (aniversariantes do mês) numa campanha com template de Marketing.
11. **Saudação da Conexão e saudação do Setor somam.** Com as duas preenchidas o cliente recebe as duas. Pergunte qual já existe antes de escrever outra. Quem escreve de novo antes de alguém assumir não recebe a saudação outra vez, e, com **Enviar a saudação no máximo uma vez por dia para o contato?** em **Sim**, quem volta no mesmo dia também não (seção 7). Em **Não**, a saudação da Conexão que abre o menu volta junto com as opções a cada resposta fora delas: escreva-a curta ou sugira a opção em **Sim** (dedução desta skill; seção 8).
12. **Mensagem de encerramento não pode terminar em pergunta:** a resposta do cliente abre um ticket novo.
13. **Mensagem de ausência repete** a cada mensagem do cliente enquanto o status estiver Ausente (em **Offline**, ela não é enviada). Escreva um texto que não irrite na terceira vez e diga quando o atendente volta. Para férias, licença ou folga, o caminho é o **Atendente afastado**, que responde uma vez por protocolo; e, sem **Transferir para um setor** ligado e sem **Setor de destino** no afastamento da pessoa, o atendimento continua com quem está fora: não prometa que outra pessoa vai responder (seção 8).
14. **Fora de expediente depende de uma opção.** Com **Abrir Atendimentos Fora do Expediente?** (**Configurações › Opções › Geral**) em **Não**, o atendimento é encerrado: não escreva "sua mensagem ficou registrada". Sem nenhuma mensagem de fora de expediente, nem a do Setor nem a da Conexão, o Setor fechado segue a mesma opção sem mandar nada: em **Não**, encerra em silêncio; em **Sim**, deixa em **Aguardando** (seção 7). Deixe escrita ao menos uma das duas.
15. **Colchetes em resposta rápida.** No campo **Mensagem**, `[nome do atalho]` é o código das respostas de mídia e de fluxo (a de fluxo não tem mais campo **Mensagem**: o artigo Visão Geral Respostas Rápidas diz que o atalho entre colchetes aparece sozinho, e o artigo Resposta Rápida de Fluxo ainda manda escrevê-lo: seção 10 da ficha). Em resposta de texto, nenhum `[...]` fica no texto salvo. O que é fixo do negócio (nome da empresa, endereço, chave Pix) o usuário troca antes de salvar. O que muda a cada cliente (valor, data, link) não vai entre colchetes: escreva em MAIÚSCULAS (VALOR, DATA) e diga que o atendente troca na hora de enviar.
16. **A cobrança mudou em 1º de outubro de 2026.** Desde então a Meta cobra também o texto livre enviado dentro da janela (há uma franquia mensal por número) e o template de Utilidade com a janela aberta. O artigo de Agendamento ainda traz a regra antiga numa dúvida comum. Na oficial, uma mensagem completa custa menos que três curtas: redija assim.
17. **O Limitador de Mensagens só informa.** Não o apresente como trava de gasto.
18. **A lista de campanha é uma foto.** Quem entrou na tag depois de a lista ser criada não recebe. Em campanha que se repete, oriente a criar a lista de novo.
19. **Risco de bloqueio na conexão por QR Code nunca é zero**, mesmo com intervalos e variações. Não prometa segurança; mostre o que o artigo recomenda e deixe a decisão com o usuário.
20. **O fuso horário da empresa vale para agendamentos, campanhas e a mensagem de aniversário** (**Configurações › Opções › Geral**, seção **Empresa e região**). Sem escolha, o sistema usa o horário de Brasília. Em envio com hora marcada, lembre de conferir.
21. **Palavra de saída: PARAR, não SAIR.** No menu de opções do chatbot do Setor a plataforma acrescenta a linha **SAIR - Encerrar Atendimento**, e quem responde SAIR encerra o atendimento (`references/docs/recursos/chatbot-e-menu-de-setores-na-conexao.md`). Na **Mensagem de Descadastramento** da campanha e na opção de saída do template, escreva "responda PARAR". O que de fato para os envios é a **Blacklist** no tipo **Só disparos** (a pessoa segue sendo atendida); **Bloqueio total** corta também o atendimento. Desde 08/12/2026, um fluxo com o bloco **Blacklist** pode fazer isso sozinho, por uma opção de menu: aí a palavra ou a opção do texto é a que o fluxo espera, combinada com quem o monta (`cmv-flowbuilder`). O artigo do bloco fala do cliente "que responde *SAIR*"; no menu do chatbot do Setor, SAIR continua encerrando o atendimento (seção 9).
22. **E-mail do Mail Marketing não sai com "responda PARAR".** O link de descadastro entra sozinho no rodapé e vale para todas as campanhas de e-mail da empresa. Negrito no bloco **Texto** é `**assim**`, e imagem só por endereço `https://`.

## Quando perguntarem quanto custa

Responda sem valores, seguindo o roteiro da seção 9 de `references/regras-por-tipo-de-mensagem.md`: quem cobra (a Meta, direto na conta dela), o que é cobrado e o que não é, o que conta para a franquia, a ordem de preço entre categorias que os artigos sustentam e onde acompanhar a quantidade enviada (**Limitador de Mensagens**) e a estimativa em dinheiro (o **Custo estimado** do Dashboard e, desde 29/11/2026, o **Custo Meta** no topo da conversa, para quem a empresa liberar). Para o valor de cada categoria, indique a página **Calculadora da API Oficial**, da Central, pelo título e pelo link da **Fonte** de `references/docs/recursos/calculadora-meta.md`: ela estima o custo em real, e os valores não estão escritos nos artigos. Diga com clareza o que não está documentado: qualquer cobrança da plataforma além da Meta. Quanto a empresa paga pela plataforma é definido no plano, por quem a fornece; nenhum valor está na documentação.

## Teste antes do envio

Sugerir um teste é recomendação desta skill; os artigos não descrevem um recurso de teste. O que eles sustentam, e serve para montar o teste:

- Agendamento só aceita destinatário já cadastrado em **Contatos**: para testar, o número de teste precisa estar lá.
- Lista de campanha pode ser uma **Lista Manual** com um contato só (botão **Novo**), com os campos extras preenchidos.
- A **Gestão de Templates** mostra uma prévia do texto de cada modelo. O botão **Erros de Template** mostra por que um **envio** de template já aprovado foi recusado. O motivo de um template **rejeitado na análise** não aparece ali: chega por e-mail a quem administra a conta de mensagens e fica na **Página Inicial do Suporte para Empresas**, na Meta (Template Recusado, Pausado ou Desabilitado; trilha Resolva Quando a Meta Recusa ou Segura o Envio). Na **Gestão de Templates**, o template aparece como **Rejeitado**, e a trilha manda abrir a Gestão, conferir o motivo que a Meta informou, corrigir e enviar de novo.
- Na oficial, todo template enviado é cobrado, inclusive o do teste. O template pausado "não é enviado e a tentativa não é cobrada" (Template Recusado, Pausado ou Desabilitado).
- Desde 25/11/2026 (WS-30.214.0), o aviso que a plataforma manda sozinha aparece na conversa como **Enviado automaticamente**, com a data e a hora: é onde conferir se ele saiu (`references/docs/recursos/atualizacoes-2026-11-25.md`; seção 12 da ficha).

No e-mail do Mail Marketing o teste é documentado: **Enviar um teste** no modelo e **Enviar teste** na campanha (seção 11 da ficha).

O resto é prática, e deve ser dito assim: usar um número de teste diferente do número da conexão e conferir a mensagem recebida antes de disparar para clientes.

## Formato de entrega

Use sempre esta estrutura, porque ela separa o que colar, onde colar e o que pode dar errado.

**0. Resposta curta**, só quando a pessoa fez perguntas diretas ("tem como?", "vai custar?", "pode?"). Uma linha por pergunta, na ordem em que foram feitas, com sim, não ou "a documentação não diz", antes de qualquer outra coisa. O detalhe vem nos blocos seguintes.

**1. Contexto em uma linha:** conexão considerada, objetivo e suposições.

**2. Tabela das mensagens** (o resumo):

| Nome / atalho | Tipo | Texto | Variáveis usadas | Onde cadastrar |
|---|---|---|---|---|
| `/confirmar` | Resposta rápida de texto | `{{firstName}}, seu horário de SERVIÇO está confirmado para DATA, às HORA. Até lá!` | `{{firstName}}` = primeiro nome do contato | **Respostas Rápidas** › **ADICIONAR** |

- Uma linha por mensagem. Em **Variáveis usadas**, diga o que cada uma vira; escreva "nenhuma" quando não houver.
- Liste à parte o que está entre colchetes, para o usuário preencher antes de salvar, e o que o atendente troca a cada envio (armadilha 15).
- Texto com mais de um parágrafo: mantenha a linha na tabela e repita o texto logo abaixo, num bloco de código com o mesmo nome, para a pessoa copiar com as quebras de linha.
- Campanha com variações longas (as cinco da campanha por QR Code, cada uma com mais de um parágrafo): a tabela é opcional, porque o texto não cabe nela. No lugar dela, diga uma vez o tipo, as variáveis usadas e onde cadastrar, e entregue um bloco de código por variação ("Variação 1" a "Variação 5"), mais um para a **Mensagem de Descadastramento**.
- Template: ponha sempre o texto num bloco de código próprio, mesmo com um parágrafo só, e deixe na tabela apenas o resumo (nome, categoria, para que serve). O texto do template é copiado para uma tela de aprovação, e qualquer caractere a mais ou a menos muda o que a Meta analisa.
- E-mail do Mail Marketing: na tabela, só o resumo; abaixo, um bloco de código para **Assunto**, um para **Pré-cabeçalho** e um por bloco do e-mail, na ordem (Título, Texto, Botão com texto e link), ou o HTML inteiro num bloco só. Diga a que coluna da planilha corresponde cada `{{coluna}}`.
- Para template, acrescente por mensagem: categoria, nome sugerido, o significado de cada `{{n}}` com um valor de exemplo e, se for para campanha, o campo extra correspondente.

**3. Passo a passo numerado para cadastrar**, com o caminho do menu em negrito, na ordem em que a pessoa clica. Um bloco de passos por tipo de mensagem, não por mensagem.

**4. Avisos**, só os que se aplicam, cada um com o artigo (título e link da **Fonte**).

**5. O que a documentação não cobre**, se algo ficou em aberto, com o teste sugerido.

Caminho de arquivo desta skill (o que começa por `references/` ou `assets/`) não vai na resposta: o usuário não tem esses arquivos. No lugar dele vão o título do artigo e o link da linha **Fonte**.

## Exemplos de pedido e entrega

**Pedido:** "cria umas respostas rápidas pra minha clínica de estética, atendo pelo WhatsApp normal com QR code"

**Entrega:** contexto em uma linha (conexão por QR Code, tom próximo); tabela com oito a dez respostas rápidas (`/saudacao`, `/horario`, `/valores`, `/confirmar`, `/lembrete`, `/localizacao`, `/pix`, `/posvenda`, `/obrigado`), cada uma com tipo, texto e variáveis; a de localização no formato `<endereco> … </endereco> <mapa> … </mapa>`; passo a passo em **Respostas Rápidas** › **ADICIONAR**, com a dica de começar o atalho com `/` e o campo **Tipo de Visibilidade**, em **Configurações Avançadas** (**Global (todos os usuários)** para a equipe toda, opção que só o administrador tem); aviso de trocar os colchetes antes de salvar e de que as MAIÚSCULAS (DATA, HORA) o atendente troca na hora de enviar (armadilha 15); citação do artigo Resposta Rápida Envio de Texto.

**Pedido:** "migrei pra API oficial e preciso de um template de cobrança de mensalidade que não seja reprovado. tem como mandar automático todo dia 5? e isso vai me custar?"

**Entrega:**
- **Resposta curta:** dá para mandar todo dia 5 por agendamento, cliente a cliente, com um template de texto fixo; com valor e link por cliente, o caminho é campanha, e repetição automática de campanha não está documentada. Custa: todo template enviado é cobrado pela Meta conforme a categoria; o valor não está na documentação.
- **Perguntas que faltam:** vencimento em relação ao dia 5, se valor ou link mudam por cliente, quantos clientes.
- **Template de Utilidade de texto fixo**, em bloco de código, para o agendamento (**Repetir a cada** › **Todo dia...**, com a data inicial num dia 5 e o fuso conferido).
- **Template de Utilidade com `{{1}}` a `{{5}}`** (nome, referência, valor, vencimento, link), em bloco de código, com exemplo de valor e o campo extra de cada variável, para campanha pela API Oficial.
- **"Que não seja reprovado":** a lista única da ficha de template (sem oferta, sem linguagem vendedora, sem link encurtado, sem urgência artificial, categoria certa), dizendo que a aprovação é da Meta e não pode ser garantida, e o que os artigos não trazem sobre formato.
- **Passo a passo:** **Conexões** › card da conexão oficial › **Gestão de Templates** › **NOVO TEMPLATE** (os três passos do assistente, com **Exemplo para variável** preenchido) e depois **Agendamentos** › **+ Nova Agendamento**.
- **Custo:** o roteiro sem valores e onde acompanhar no **Limitador de Mensagens**.

**Pedido:** "quero disparar uma campanha pra reativar cliente que sumiu"

**Entrega:** primeiro a pergunta da conexão. Por QR Code: cinco variações do texto, o texto do campo **Mensagem de Descadastramento** com "responda PARAR" (não SAIR: armadilha 21) e o que a equipe faz com quem responder (**Blacklist** em **Só disparos**), a criação da lista em **Campanhas › Criar Listas** (por exemplo **Por Tag**), a sugestão de intervalos do artigo Configurar Campanhas e o aviso de risco de bloqueio, com o artigo Número bloqueado no WhatsApp. Pela oficial: um template de Marketing com opção de saída no próprio texto, a planilha com `extra2` em diante, o aviso de opt-in, do limite diário de conversas iniciadas e de que a mensagem é cobrada como Marketing.

## Onde termina esta skill

| O pedido é… | Skill |
|---|---|
| Desenhar o fluxo do chatbot, escolher blocos, configurar o bloco Template dentro de um fluxo | `cmv-flowbuilder` |
| Enviar template ou mensagem por API, webhook, n8n, payload | `cmv-api` |
| Escrever o prompt do GPT Assistant ou de outro recurso de IA | `cmv-agente-ia` |
| Dúvida de uso do painel que não envolve redigir mensagem (conectar número, permissões, erro de tela, configurar o Mail Marketing) | `cmv-ajuda` |
| Montar os Links de agendamento, o Consultório, as Reservas ou os Serviços (agenda, horários, profissionais, recursos, página, etapas, conexão e Setor do aviso) | `cmv-ajuda`. O texto do aviso automático desses módulos (confirmação, lembrete, remarcação, cancelamento, etapa da ordem ou do pedido) é daqui: seção 12 da ficha, com as variáveis próprias de cada módulo |
| Montar uma automação do Instagram (tela **Automações do Instagram**, passos **Quando**, **Faça** e **Ajustes**) | `cmv-ajuda`. O texto das respostas automáticas (comentário no post, Direct, botões, convite na resposta privada, pedido para seguir, respostas de reserva da IA) é redigido aqui, sem variável: os campos e os limites estão no fim da seção 8 da ficha. A instrução do campo **Como a IA deve responder** é da `cmv-agente-ia` |
| Legenda de publicação do Instagram (menu **Posts Instagram** › **Nova publicação**) | Nenhuma: post fica fora desta skill. A nota de 25/11/2026 (`references/docs/recursos/atualizacoes-2026-11-25.md`) cita a legenda com contador de caracteres e os botões **Gerar com IA** e **Melhorar com IA**; o limite de caracteres não está documentado |
| Cadastrar a resposta rápida, enviar o template ou agendar por um assistente de IA conectado ao painel (MCP) | Conectar o assistente: `cmv-api`. O texto é redigido aqui do mesmo jeito. O **Guia do MCP** do painel (visto na tela em 25/11/2026, WS-30.215.0; os artigos do MCP na Central não listam as ferramentas pelo nome) lista as ferramentas `resposta_rapida_criar` ("Cria uma resposta rápida de texto"), `listar_templates`, `enviar_template` e `agendar_mensagem`; os parâmetros de cada uma não estão descritos. Pela nota de 05/12/2026 (`references/docs/recursos/atualizacoes-2026-12-05.md`), o assistente também lista as campanhas e mostra os envios de cada uma; a nota não dá o nome das ferramentas |
| E-mail que não vai pelo Mail Marketing do CMV (Gmail, Outlook, outra ferramenta) | Nenhuma: fora desta skill |

Quando o pedido mistura as duas coisas (por exemplo, "campanha que dispara um fluxo"), entregue aqui os textos e a parte de campanha, e diga com clareza qual parte cabe à outra skill. Os textos de dentro de um fluxo podem ser redigidos aqui; a montagem do fluxo, não.
