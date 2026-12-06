# Glossário do Chat Master Veloz

Termos que aparecem o tempo todo nas perguntas. Cada definição é um resumo do artigo indicado, em `references/docs/`: abra o artigo antes de dar detalhes, porque aqui só está o suficiente para entender a pergunta e escolher onde ler.

## Estrutura do atendimento

| Termo | O que é | Artigo |
|---|---|---|
| Conexão | Um canal de atendimento ligado à plataforma: cada número de WhatsApp, conta de Instagram, bot de Telegram ou chat de site é uma conexão. | `recursos/conexoes.md` |
| Conexão Padrão | A conexão que a plataforma usa quando precisa escolher um canal sem indicação de qual. | `recursos/visao-geral-conexoes.md` |
| Setor (Fila, Departamento) | Divisão do atendimento por assunto (vendas, suporte, financeiro), com pessoas e horário próprios. Cada pessoa vê as conversas dos Setores em que está; o administrador vê as de todos. Fila e Departamento são os nomes antigos; "Fila" ainda aparece em alguns textos da tela. | `recursos/setores-e-chatbot.md`, `trilhas/como-o-atendimento-se-organiza.md` |
| Equipe | Cadastro das pessoas que entram na plataforma: perfil, permissões e por onde cada uma atende. | `recursos/equipe.md` |
| Perfil | Admin, Supervisor ou User (o atendente). Decide o tamanho do menu. Entregador e Garçom são perfis de uma tela só. | `recursos/tipos-de-perfil.md` |
| Acesso Limitado | Opção do cadastro que deixa o menu da pessoa só com **Meu dia** e Chats, em qualquer perfil. | `recursos/tipos-de-perfil.md`, `recursos/aba-permissoes-em-equipe.md` |
| Ticket | A conversa de um contato com uma conexão. Um ticket por par contato + conexão; o número não muda. | `recursos/ticket-x-protocolo.md` |
| Protocolo | Cada ciclo de abertura e fechamento dentro do ticket. Avaliação e tag de encerramento ficam no protocolo. | `recursos/ticket-x-protocolo.md` |
| Aguardando | Ticket aberto que ninguém da equipe aceitou ainda (pode ter robô conversando, e pode já ter dono esperando ele aceitar). | `recursos/aguardando-x-atendendo.md` |
| Aguardando (MEUS) | Aba da lista de Chats com os atendimentos aguardando que já têm dono, como os que um colega transferiu para a pessoa. Só existe com a opção **Aguardando com dono: só ele vê?** ligada; a transferência só deixa o atendimento ali com **Transferência para operador deixa no Aguardando (MEUS)?** também ligada. | `recursos/aguardando-x-atendendo.md` |
| Atendendo | Ticket aberto com atendente: alguém da equipe aceitou, pelo botão **ACEITAR**. | `recursos/aguardando-x-atendendo.md` |
| Encerrado | Ticket fechado. Mensagem nova do cliente reabre em Aguardando, com protocolo novo. Exceção: com **Retornar ao mesmo atendente** ligado no Setor, a resposta dentro de **Minutos para o retorno** volta em Atendendo, com o mesmo atendente. Se o atendente estiver **Ausente**, conta como offline, e o atendimento segue o **Setor de transbordo (atendente offline)**: vai para o Setor escolhido ou, com **Nenhum**, fica na fila do próprio Setor. **Minutos para o retorno** vazio vale 30 minutos. | `recursos/aguardando-x-atendendo.md`, `recursos/aba-geral-em-setores-e-chatbot.md` |
| Carteira de Clientes | Contatos exclusivos de um atendente, o "Proprietário do Lead". | `recursos/carteira-de-clientes.md` |
| Rodízio | Divisão dos atendimentos entre os atendentes. Quando ninguém pode receber, o atendimento vai para o Setor de transbordo ou, com **Aguardar na mesma fila e redistribuir assim que um desocupa** escolhido no cadastro do rodízio, espera a vez no mesmo Setor. | `recursos/rodizios.md`, `recursos/visao-geral-rodizios.md` |
| Mustaches | Variáveis do sistema entre chaves duplas, como `{{firstName}}`, trocadas pelo dado real na mensagem. | `recursos/mustaches.md` |

## WhatsApp e canais

| Termo | O que é | Artigo |
|---|---|---|
| Canal oficial (API Oficial, WhatsApp Oficial) | WhatsApp pela API autorizada pela Meta: tem janela de atendimento, templates e cobrança por mensagem enviada. | `recursos/whatsapp-oficial-x-nao-oficial.md` |
| Canal não oficial (QR Code) | WhatsApp ligado por leitura de QR Code, como o WhatsApp Web; sem templates e sem janela, com risco de bloqueio. | `recursos/whatsapp-oficial-x-nao-oficial.md` |
| Canal não oficial: Básica (Baileys) × Pro (APIdoZap Pro) | As duas bibliotecas do WhatsApp por QR Code; os nomes entre parênteses são os que o Super Admin vê no campo **API Não Oficial** do cadastro da empresa. A Básica foi descontinuada na plataforma: quem a usa deve migrar para a Pro (confirmado pelo dono das skills em 24/11/2026). | `revendedor/api/pre-requisitos-apis.md`, `revendedor/recursos/canais-e-e-mail-em-plataforma.md` |
| Janela de atendimento | Prazo que a Meta abre quando o cliente escreve (24 horas depois da última mensagem dele; 72 horas quando ele chega por anúncio de clique para o WhatsApp, segundo `recursos/janela-de-atendimento.md`). Fora dele, só template. Sobre a cobrança, `recursos/whatsapp-oficial-x-nao-oficial.md` e `recursos/calculadora-meta.md` dizem que a janela grátis de quem chega por anúncio pode durar até 7 dias: diga cada número com o artigo dele. No Instagram e no Messenger, depois de 24 horas só a resposta digitada pelo atendente é enviada, por até 7 dias. | `recursos/janela-de-atendimento.md`, `recursos/whatsapp-oficial-x-nao-oficial.md`, `recursos/calculadora-meta.md`, `recursos/atualizacoes-2026-10-31.md` |
| Template | Modelo de mensagem aprovado antes pela Meta; único formato permitido com a janela fechada. | `recursos/mensagem-template.md` |
| Portfólio Empresarial (BM) | O cadastro da empresa dentro da Meta, onde nasce o número da API Oficial e se faz a verificação. | `recursos/portfolio-empresarial-bm.md` |
| Cloud API × Coexistência | Na Cloud API o número vive só na nuvem; na Coexistência continua também no aplicativo WhatsApp Business. | `recursos/adicionar-whatsapp-oficial.md` |
| WABA (Conta do WhatsApp Business) | A conta que guarda os números de WhatsApp Oficial da empresa. Não é sinônimo de API Oficial: é a conta em que os números ficam. | `revendedor/trilhas/meta.md`, `recursos/bloco-carrossel-de-produtos.md` |
| Modo Híbrido | Reparte os envios entre a conexão oficial (Coexistência) e uma por QR Code do mesmo número. | `recursos/whatsapp-modo-hibrido-oficial-e-qrcode.md` |
| "Híbrido" (três sentidos) | Na Central, é o Modo Híbrido da linha acima. Na documentação do revendedor, a palavra aparece em mais dois sentidos: a Coexistência é chamada de "modo híbrido", e o sistema é chamado de híbrido porque um cliente pode usar a integração Nativa e outro o NotificameHub. Se a pessoa disser só "híbrido", pergunte de qual fala. | `revendedor/recursos/como-habilitar-coexistencia.md`, `revendedor/trilhas/meta.md` |
| Modo Alternativo | Leva para uma página, por um botão, uma conversa que começou no WhatsApp Oficial. | `recursos/modo-alternativo-chat-externo-por-link.md` |
| Chat Externo | Conexão própria: uma página de conversa aberta por link, onde a conversa já começa. | `recursos/chat-externo.md` |
| Web Chat | Chat dentro do site do cliente, instalado colando um código. | `recursos/web-chat.md` |
| Concatenador | Junta numa só as mensagens que o atendente envia em sequência. | `recursos/concatenador-de-mensagens.md` |
| Limitador de Mensagens | Contador de envios da conexão oficial; informa, não bloqueia. | `recursos/limitador-de-mensagens.md` |

## Organização, vendas e automação

| Termo | O que é | Artigo |
|---|---|---|
| Tag de Atendimento / Encerramento / CRM | Etiquetas ligadas, nessa ordem, ao ticket, ao protocolo e à oportunidade. | `outros/tipos-de-tags.md` |
| Kanban de Tags | Quadro em que cada tag de atendimento vira uma coluna. | `recursos/kanban-de-tags.md` |
| Quadro de atendimentos | Os mesmos atendimentos da lista de conversas, vistos em colunas. | `recursos/quadro-de-atendimentos.md` |
| Resposta Rápida | Mensagem pronta, chamada no chat digitando `/` e um pedaço do atalho, do texto ou da categoria (ou só o começo do atalho, conforme a **Busca das respostas rápidas**, campo da aba **Permissões** em **Equipe › editar a pessoa** e em **Minha conta › Perfil**). Quem pode usar a resposta é o **Tipo de Visibilidade**: **Individual**, **Por Setor** ou **Global**, esta só do administrador. | `recursos/visao-geral-respostas-rapidas.md`, `recursos/permissoes-respostas-rapidas.md`, `recursos/aba-permissoes-em-equipe.md` |
| Espiar | Abrir a conversa só para ler, sem assumir o atendimento. Quem espia se decide por pessoa, no campo **Pode espiar conversas**, na aba Permissões do cadastro: **Sim**, **Não** ou **Padrão do perfil**, em que administrador e supervisor espiam e o atendente só com **Operador Visualiza Prévias?** ligada. No Dashboard, é o botão **Espiar** das listas de atendimentos. Nas Gravações, **Espiar (ouvir ao vivo)** é outra coisa: ouvir uma chamada que está sendo gravada. | `recursos/aba-permissoes-em-equipe.md`, `recursos/atendimento-e-operador-em-configuracoes.md`, `recursos/listas-de-atendimentos-do-dashboard.md`, `recursos/gravacoes-das-chamadas.md` |
| Enviado automaticamente × Enviado externamente | Marcas da mensagem na conversa. **Enviado automaticamente**: aviso que a plataforma mandou sozinha (posição na fila, despedida, fluxo, aviso do pedido). **Enviado externamente**: o que saiu pelo celular da conexão ou por um sistema externo, pela API. As mensagens mais antigas continuam com a marca que tinham. | `recursos/chats-visao-geral.md`, `recursos/atualizacoes-2026-11-25.md` |
| Funil, Etapa, Oportunidade | O funil é o caminho da venda; a oportunidade é o card de cada negociação, que anda pelas etapas. | `recursos/funis-do-crm.md`, `recursos/oportunidade-no-crm.md` |
| Board | O quadro do funil no CRM: cada etapa é uma coluna. | `recursos/board-de-oportunidades.md` |
| FlowBuilder | Construtor de fluxos de conversa; cada etapa é um bloco. No painel, menu FlowBuilder Nativo. | `recursos/flowbuilder.md`, `recursos/blocos.md` |
| Ponto de entrada (gatilho) | O que faz um fluxo começar a rodar numa conversa. | `recursos/pontos-de-entrada.md` |
| Variável de fluxo | Dado guardado pelo fluxo, escrito entre `%`, como `%nome%`. | `recursos/bloco-variavel.md` |
| Token da Conexão / Token da Empresa | Chaves para usar a API: uma por conexão, ou uma só para a empresa inteira. | `recursos/token-da-conexao.md`, `recursos/token-da-empresa-em-configuracoes.md` |
| PWA | A forma de usar a plataforma como aplicativo no celular, instalada pelo navegador. | `recursos/aplicativo.md` |
| Meu dia | Item do menu, logo antes de Chats (para o atendente, o primeiro item): o resumo do dia, os números, as tarefas, as menções e as oportunidades de quem abre a tela; o administrador e o supervisor consultam também o dia de outra pessoa da equipe, sem mexer em nada por ela. Não é o **Meus números** do Dashboard. | `recursos/meu-dia.md` |
| Custo Meta | O custo estimado das mensagens da API Oficial, no topo do chat de cada atendimento, na linha abaixo do nome do atendente; clicado, abre o quadro **Custo Meta deste atendimento**, com o valor de cada categoria. A empresa escolhe quem da equipe vê, na opção **Quem vê o Custo Meta no atendimento**. | `recursos/atendimento-e-operador-em-configuracoes.md`, `trilhas/entenda-quando-a-meta-cobra.md` |
| Blacklist | Lista dos números bloqueados na empresa inteira, em todas as Conexões: a mensagem e a ligação deles não abrem atendimento, e nada é enviado a eles. Cada tentativa de contato fica registrada. Não é o **Ignorar Números**, que vale para uma Conexão só. | `recursos/blacklist.md`, `recursos/visao-geral-blacklist.md` |
| Código de quem autoriza | Código de 4 a 8 números, gravado na aba **Geral** do cadastro de uma pessoa da equipe, com que ela autoriza o cancelamento de um pedido do PDV ou de uma reserva por quem não pode cancelar sozinho (**Pode cancelar pedidos do PDV** ou **Pode cancelar reservas** em **Não**). Vale para qualquer perfil; a nota de 01/12/2026 e alguns artigos ainda o chamam de código do supervisor. | `recursos/aba-geral-em-equipe.md`, `recursos/aba-permissoes-em-equipe.md` |
| Freelancer | Pessoa da equipe com **Freelancer** em **Sim**, na aba Permissões do cadastro: o menu dela fica só com a **Minha agenda** (as sessões dos Projetos em que está escalada, sem o cliente e sem valores) e as **Tarefas**, e o perfil vira User. | `recursos/freelancer-e-minha-agenda.md`, `recursos/aba-permissoes-em-equipe.md` |
| Convidado externo | Pessoa de fora da empresa que acompanha uma tarefa ou um projeto por um link, sem login e só para ver. Depende do plano. | `recursos/convidados-externos-na-tarefa.md`, `recursos/quadro-do-projeto.md` |

## Módulos com nomes parecidos

| Termo | O que é | Artigo |
|---|---|---|
| Dashboard / Dashboard (legado) / Meus números | O Dashboard é a tela de números da gestão (administrador e supervisor). O legado é a versão anterior, com outras regras de contagem. Meus números é a página do atendente, só com os números dele. | `recursos/dashboard.md`, `recursos/meus-numeros-do-atendente.md` |
| Agendamentos × Links de agendamento | Agendamento é a mensagem programada para sair depois. Link de agendamento é a página em que o cliente marca uma reunião sozinho; a reunião entra nas Tarefas. | `recursos/agendamentos.md`, `recursos/links-de-agendamento.md` |
| Reservas (recurso, oferta) × Reserva de mesa | Reservas é o módulo de hora marcada ou diária: o recurso recebe a reserva (profissional, mesa, sala, quarto), a oferta é o que o cliente escolhe. Reserva de mesa é do PDV, na página do salão. **Gestor** é a visão da Agenda de reservas com as chegadas, os hospedados e as saídas do dia, as reservas que aguardam pagamento e os pedidos de cancelamento, mais o **Mapa do mês**; é usado pelo administrador e pelo supervisor, e o atendente também o abre e cancela reservas por ele. | `recursos/reservas.md`, `recursos/reservas-de-mesa.md`, `recursos/gestor-das-reservas.md` |
| Campanhas × Mail Marketing | Campanhas são envios em massa pela conexão. Mail Marketing envia e-mails em massa pelas contas de e-mail da empresa, com listas, modelos e relatório próprios. | `recursos/campanhas.md`, `recursos/mail-marketing.md` |
| GPT Assistant × Assistente de IA | O GPT Assistant é o prompt de IA que responde clientes num Setor. O Assistente de IA responde perguntas da equipe sobre os dados da plataforma e não muda nada. O MCP (assistentes de IA) é uma terceira coisa: veja a linha abaixo. | `recursos/gpt-assistant.md`, `recursos/assistente-de-ia.md` |
| MCP (assistentes de IA) | Liga o assistente que a empresa já usa (Claude, ChatGPT ou um agente próprio) aos dados dela; as notas o chamam de Conexão com assistentes de IA. Cada acesso age como uma pessoa da equipe, com as permissões dela: sem **Pode agir**, só lê; com ele, também responde clientes e mexe nos atendimentos. Entra-se pelo login de cada pessoa ou por um token, que o administrador gera para um usuário. No sentido contrário, os **Servidores MCP da empresa** deixam a IA que atende os clientes consultar um sistema da empresa. | `recursos/mcp-assistentes-de-ia.md`, `recursos/tokens-do-mcp.md`, `recursos/servidores-mcp-da-empresa.md` |
| Agente de IA (bloco) × Registro da IA | O bloco **Agente de IA** do FlowBuilder Nativo põe a IA para conversar numa etapa do fluxo, seguindo o **Mini prompt da etapa**, e decide por qual saída o fluxo segue. O **Registro da IA** é o menu do administrador que guarda por 90 dias cada resposta da IA ao cliente e cada sugestão dada ao atendente, com o que ela leu, as instruções que seguiu e as consultas que fez. | `recursos/bloco-agente-de-ia.md`, `recursos/registro-da-ia.md` |
| Base de Conhecimento | Material da empresa (horários, preços, políticas) que a IA consulta antes de responder; é vinculada a um prompt. | `recursos/base-de-conhecimento-do-gpt-assistant.md` |
| Serviços (ordem de serviço, pedido) | Módulo das assistências técnicas e oficinas e das gráficas. Na assistência, cada trabalho é uma **ordem de serviço**: o equipamento, o defeito, o orçamento que o cliente aprova por link, os pagamentos e a entrega. Com o **Tipo de negócio** em Gráfica, a ordem vira **pedido**, com prova da arte. O **Tipo de negócio** também pode ser **Petshop, banho e tosa**, em que a ordem vira **atendimento** do pet, ou **Balanças comerciais e industriais**. Não é o cadastro de serviços do Consultório. Depende do plano. | `recursos/servicos.md`, `recursos/ordem-de-servico.md`, `recursos/aba-configuracao-em-servicos.md`, `recursos/servicos-nas-balancas.md`, `recursos/servicos-no-petshop.md`, `revendedor/recursos/como-habilitar-servicos.md` (o plano) |
| Consultório | Módulo de clínica: agenda das consultas, recepção, pacientes e prontuário, ligados às conversas. | `recursos/consultorio.md` |
| Videochamada com o cliente × Videochamadas e vídeos | A primeira começa dentro de um atendimento, e a gravação volta para a conversa dele. A segunda é um menu à parte, que depende do plano: uma sala por link, sem atendimento nem contato, e o vídeo gravado pela própria pessoa, que fica em **Meus vídeos**; na página **Gravações**, aparece com a **Origem** **Sala livre**. | `recursos/videochamada-com-o-cliente.md`, `recursos/videochamadas-e-videos.md` |
| Gravações × Chamadas | **Gravações** é a página das chamadas gravadas dentro da plataforma: videochamadas dos atendimentos, chamadas do Chat Interno e reuniões das tarefas. As gravações das ligações do PABX vão para outro menu, **Chamadas**. | `recursos/gravacoes-das-chamadas.md`, `revendedor/recursos/como-habilitar-gravacoes-no-pabx.md` |

## Revendedor e instância

Termos da documentação do revendedor, em `references/docs/revendedor/`. O cliente de uma empresa não tem essas telas: veja "Cliente ou revendedor", no `SKILL.md`.

| Termo | O que é | Artigo |
|---|---|---|
| Instância | O conjunto das empresas que um revendedor administra. O que é da instância vale para todas as empresas ao mesmo tempo. | `revendedor/recursos/configuracoes.md` |
| Super Admin (revendedor) | Quem administra a instância: as empresas, os planos que elas assinam, a identidade visual e os meios de pagamento. Só ele vê o card **Plataforma**. | `revendedor/recursos/configuracoes.md`, `revendedor/recursos/plataforma-em-configuracoes.md` |
| Plano | O pacote que a empresa assina: decide quantos usuários, conexões e Setores ela pode ter e quais recursos aparecem no menu dela. Qual opção libera cada recurso está em `references/liberar-recursos.md`. | `revendedor/recursos/configuracoes-planos.md` |
| Aplicativo próprio × aplicativo da plataforma (Portal) | Os dois caminhos dos canais oficiais da Meta: pelo aplicativo do próprio revendedor, aprovado na Meta, ou pelo aplicativo da plataforma, sem aprovar aplicativo nenhum. No plano, o aplicativo próprio é **WABA WL** no WhatsApp e **INC** no Facebook e no Instagram. | `revendedor/recursos/configuracoes-planos.md`, `revendedor/trilhas/api-oficial-nativa.md` |
