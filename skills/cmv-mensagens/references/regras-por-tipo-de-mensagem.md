# Regras por tipo de mensagem (o que a documentação diz)

Fichas com o que os artigos da Central de Ajuda do Chat Master Veloz afirmam sobre cada tipo de mensagem. Aqui só entram fatos dos artigos e, onde está escrito "visto na tela em 25/11/2026 (WS-30.215.0)", o que foi conferido no painel real nessa versão, só leitura; a tela pode mudar nas versões seguintes. Onde está escrito **não documentado**, os artigos não dizem: não deduza, avise o usuário e sugira um teste com o próprio número antes de usar com clientes.

Os caminhos `references/docs/...` são relativos à pasta da skill. Ao citar um artigo para o usuário, use o título e o link da linha **Fonte** do cabeçalho dele; nas linhas **Artigos:** de cada ficha os dois já vêm juntos, copiados de lá. O caminho do arquivo serve para você abrir o artigo: não vai na resposta.

Os artigos em `references/docs/revendedor/` são da documentação do revendedor (o Super Admin, quem fornece a plataforma). Nestas fichas eles completam as regras da Meta e dizem o que libera um recurso. O fato pode ser dito a qualquer pessoa; o título e o link deles só vão na resposta quando quem pergunta é o revendedor. Ao cliente de uma empresa, que não tem as telas de **Configurações › Planos** e **Configurações › Empresas**, diga o nome da opção e que quem liga é quem fornece a plataforma (o suporte). São: [Qualidade do Número e Limite de Envio da Conta](https://revendedor.chatmasterveloz.com/docs/qualidade-e-limite-de-envio-do-numero) (`references/docs/revendedor/trilhas/qualidade-e-limite-de-envio-do-numero.md`), [Bloqueio WhatsApp](https://revendedor.chatmasterveloz.com/docs/bloqueio-whatsapp) (`references/docs/revendedor/trilhas/bloqueio-whatsapp.md`), [Portfólio Empresarial (BM)](https://revendedor.chatmasterveloz.com/docs/portfolio-empresarial-bm) (`references/docs/revendedor/trilhas/portfolio-empresarial-bm.md`), [Campanhas](https://revendedor.chatmasterveloz.com/docs/como-habilitar-campanhas) (`references/docs/revendedor/recursos/como-habilitar-campanhas.md`), [Agendamentos](https://revendedor.chatmasterveloz.com/docs/como-habilitar-agendamentos) (`references/docs/revendedor/recursos/como-habilitar-agendamentos.md`), [Mail Marketing](https://revendedor.chatmasterveloz.com/docs/como-habilitar-mail-marketing) (`references/docs/revendedor/recursos/como-habilitar-mail-marketing.md`), [Planos em Configurações](https://revendedor.chatmasterveloz.com/docs/configuracoes-planos) (`references/docs/revendedor/recursos/configuracoes-planos.md`) e [Canais e e-mail em Plataforma](https://revendedor.chatmasterveloz.com/docs/canais-e-e-mail-em-plataforma) (`references/docs/revendedor/recursos/canais-e-e-mail-em-plataforma.md`).

## Sumário

- [0. Variáveis: cinco famílias que não se misturam](#0-variáveis-cinco-famílias-que-não-se-misturam)
- [1. Resposta rápida](#1-resposta-rápida)
- [2. Template da API Oficial](#2-template-da-api-oficial)
- [3. Campanha comum (conexão por QR Code)](#3-campanha-comum-conexão-por-qr-code)
- [4. Campanha pela API Oficial](#4-campanha-pela-api-oficial)
- [5. Agendamento](#5-agendamento)
- [6. Mensagem de aniversário](#6-mensagem-de-aniversário)
- [7. Mensagens do Setor](#7-mensagens-do-setor)
- [8. Complementares: mensagens da Conexão, do atendente e da empresa](#8-complementares-mensagens-da-conexão-do-atendente-e-da-empresa)
- [9. Riscos que valem para vários tipos](#9-riscos-que-valem-para-vários-tipos)
- [10. Divergências entre artigos](#10-divergências-entre-artigos)
- [11. E-mail do Mail Marketing](#11-e-mail-do-mail-marketing)
- [12. Avisos automáticos de agenda (Links de agendamento, Consultório, Reservas)](#12-avisos-automáticos-de-agenda-links-de-agendamento-consultório-reservas)

---

## 0. Variáveis: cinco famílias que não se misturam

| Onde se usa | Sintaxe | Quem troca pelo valor | Artigo |
|---|---|---|---|
| Textos automáticos e mensagens da plataforma (mustaches) | `{{codigo}}`, por exemplo `{{firstName}}` | O sistema, no momento do envio | `references/docs/recursos/mustaches.md` |
| Texto de um template da API Oficial | `{{1}}`, `{{2}}`, `{{3}}`… numeradas em sequência | Quem envia: a campanha (campos extras da lista), o bloco Template, a integração | `references/docs/recursos/mensagem-template.md` |
| Valor digitado numa variável do bloco Template (FlowBuilder) | `{nome}`, `{email}`, `{extra1}` (campos do webhook) e `%variavel%` (variáveis do fluxo) | O fluxo | `references/docs/recursos/bloco-template.md` |
| Assunto e textos do modelo do Mail Marketing (e-mail) | `{{nome}}`, `{{primeiro_nome}}`, `{{email}}`, `{{descadastro}}` e `{{coluna}}` (colunas a mais da planilha da lista) | O Mail Marketing, no envio de cada e-mail | `references/docs/recursos/modelos-de-e-mail-blocos-e-html.md` (seção 11) |
| Texto dos avisos automáticos dos módulos: Links de agendamento, Consultório, Reservas, Serviços, Tarefas e Projetos; e as mensagens com lista própria da seção 8: a **Mensagem do recesso**, os textos do **Atendente afastado**, a **Mensagem** do **Live Shopping** e o convite da **Lista de Convidados** | `{{cliente}}`, `{{paciente}}`, `{{data}}`, `{{hora}}`, `{{os}}`, `{{nome}}`, `{{volta}}`, `{{botao}}`, `{{evento}}`… na mesma grafia dos mustaches, mas com uma lista própria em cada módulo ou campo | O módulo, com os dados da reunião, da consulta, da reserva, da ordem de serviço ou do projeto, no envio; o recesso e o afastamento, com os dados do período; a live, com o que a pessoa digitou ao entrar; o convite, com os dados do convidado e do projeto | O artigo de cada módulo (seção 12); para o recesso, o afastamento, a live e o convite, a seção 8 |

### Lista oficial de mustaches (artigo Mustaches)

Fonte: `references/docs/recursos/mustaches.md`. Copie os códigos de lá, exatamente como estão.

| Grupo | Códigos |
|---|---|
| Contato | `{{contact_id}}` ID, `{{name}}` nome, `{{firstName}}` primeiro nome, `{{number}}` telefone |
| Setor | `{{queue}}` nome do setor, `{{queue_extra1}}`, `{{queue_extra2}}` campos extras do setor |
| Atendente | `{{user}}` nome do atendente do ticket, `{{user_extra1}}`, `{{user_extra2}}` campos extras do atendente |
| Ticket | `{{ticket_id}}` número do ticket, `{{protocol}}` protocolo rastreável, `{{protocol_random}}` protocolo aleatório |
| Conexão e empresa | `{{connection}}` nome da conexão, `{{name_company}}` nome da empresa |
| Texto e tempo | `{{ms}}` saudação (bom dia, boa tarde, boa noite, boa madrugada), `{{data_hora}}`, `{{date}}`, `{{hour}}`, `{{breakline}}` quebra de linha |
| Avançado (conexão e API) | `{{backendURL}}`, `{{connection_token}}` — não use em mensagem para cliente |

Regras do artigo Mustaches:

- Diferencia maiúsculas de minúsculas: `{{firstName}}` funciona, `{{firstname}}` não.
- Sem espaço dentro das chaves: `{{ ms }}` não é lido.
- Não dá para inventar código: o que não está na lista é enviado ao cliente literalmente, com as chaves.
- `{{firstName}}` sem nome salvo: o sistema tenta o nome público do perfil de WhatsApp do cliente.
- Os campos extras do atendente ficam em **Equipe › editar o usuário**, aba **Geral**; os do setor, em **Setores & Chatbot**, editando o Setor, aba **Geral**.

### O que cada artigo confirma sobre variáveis no seu campo

| Campo | O que o artigo do campo confirma |
|---|---|
| Resposta rápida de texto | "Você pode utilizar algumas Variáveis", com o exemplo `Olá {{firstName}}` trocado por "Olá Rodrigo" (o primeiro nome do contato). O artigo não lista os outros códigos; a tela do cadastro tem os botões de **Variáveis disponíveis** (seção 1). |
| Mensagem de saudação do Setor | `{{name}}`, com o exemplo `Olá, {{name}}! Você está no Suporte.` |
| URL da Avaliação Externa | Mustaches, com o exemplo `https://avaliachat.com.br/{{ticket_id}}/{{number}}` (`references/docs/recursos/avaliacoes.md`) |
| Mensagem de Encaminhamento (Configurações) | `{{ms}}` e `{{name}}`, com o exemplo `{{ms}} *{{name}}*, em alguns instantes um atendente irá prosseguir com seu atendimento.` (`references/docs/recursos/mensagens-automaticas-em-configuracoes.md`) |
| Template | `{{1}}`, `{{2}}`… |
| **Texto** do aviso dos Links de agendamento | As variáveis da reunião e, "as da conversa", `{{ms}}` e `{{firstName}}` (seção 12). Entre os avisos da seção 12, só este e os das Tarefas e dos Projetos têm mustaches confirmados no artigo. |
| Mensagem de fora de expediente do Setor, **Mensagem de Ausência**, **Mensagem de encerramento após inatividade** da Conexão | `{{name}}`, o nome do cliente, nas trilhas de "Nenhum Cliente sem Resposta"; a de fora de expediente e a de ausência aceitam "as variáveis das Respostas Rápidas" (os botões da seção 1). O artigo de cada campo continua sem dizer (seções 7 e 8). |
| **Mensagem do recesso** | `{{nome}}`, `{{volta}}` e `{{inicio}}`, com o que cada uma vira (seção 8). Mustaches: **não documentado** |
| **Texto ao cliente** e **Texto da nota** do **Atendente afastado** | `{{nome}}`, `{{atendente}}`, `{{volta}}` e `{{setor}}` (seção 8). Mustaches: **não documentado** |
| **Mensagem** da aba **WhatsApp** do **Live Shopping** | `{{nome}}`, `{{telefone}}`, `{{email}}`, `{{live}}`, `{{botao}}`, `{{link}}`, `{{produto}}` e `{{codigo}}`, da ajuda do campo; o que cada uma vira, salvo `{{nome}}` e `{{botao}}`: **não documentado** (seção 8). Mustaches: **não documentado** |
| **Modelo do link de pagamento (venda por ordem de pagamento)** do **Live Shopping**, na conexão oficial | O artigo cita `{{pagamento}}` (o link), `{{preco}}`, `{{prazo}}` e `{{ate}}`. Se o texto do template leva esses nomes ou as numeradas `{{1}}`, `{{2}}`, e o que as três últimas viram: **não documentado** (seção 8) |
| Caixa da mensagem do convite da **Lista de Convidados** | `{{nome}}` (o primeiro nome do convidado), `{{evento}}` (o nome do projeto) e `{{link}}` (o link do convite dele) (seção 8). Mustaches: **não documentado** |
| **Mensagem** do agendamento | Só a variável da resposta rápida escolhida pela barra **/** no começo do campo: "as variáveis dela, como `{{firstName}}`, são trocadas pelos dados do cliente no envio" (seção 5). A variável digitada à mão, sem a resposta rápida: **não documentado** |
| Mensagem simples de campanha, mensagem de aniversário, mensagem de conclusão/despedida | **não documentado** no artigo de cada campo |

O artigo Mustaches diz, de forma geral, que o mustache é trocado "em algum local que permite texto". Para os campos da última linha, isso não substitui a confirmação do artigo do campo: se usar, diga que é para testar antes.

---

## 1. Resposta rápida

**Onde se cadastra:** menu **Respostas Rápidas** › **ADICIONAR**. A tela começa perguntando o tipo, **Texto** ("Mensagem de texto simples") ou **Arquivo** ("Imagem, vídeo, áudio ou documento"), e segue em **Continuar** (visto na tela em 25/11/2026, WS-30.215.0). Os artigos descrevem cinco tipos (tabela abaixo); a tela só pergunta esses dois, e os artigos de contato, localização e fluxo mandam escolher **Texto**: o que muda é o que vai no campo **Mensagem**. Para alterar, **ícone Lápis**; para apagar, **ícone Lixeira**.

**Como o atendente usa:** no chat, digita `/` seguido de uma letra do **Atalho**; abre uma lista suspensa para escolher. A escolha é sempre na lista: escrever o atalho inteiro e teclar Enter sem clicar envia o próprio atalho ao cliente, como texto (`references/docs/recursos/visao-geral-respostas-rapidas.md`). Pela trilha Responda em Segundos o que Todo Cliente Pergunta, a barra sozinha, sem letra depois, não abre a lista, e o texto escolhido entra na caixa para conferir antes do Enter: a caixa mostra a variável como foi escrita, como `{{name}}`, e o cliente recebe com o nome no lugar (`references/docs/trilhas/responda-em-segundos-o-que-todo-cliente-pergunta.md`). O que a barra `/` acha depende do campo **Busca das respostas rápidas** de cada pessoa. O campo fica no cadastro da pessoa (**Equipe › editar a pessoa › aba Permissões**) e, desde 25/11/2026 (WS-30.214.0), a própria pessoa também escolhe a dela no **Perfil** (ícone 👤 do canto superior direito), aba **Permissões** (`references/docs/recursos/visao-geral-respostas-rapidas.md`, `references/docs/recursos/atualizacoes-2026-11-25.md`; os dois lugares foram vistos na tela em 25/11/2026, WS-30.215.0, com usuário administrador). Em **No texto todo (atalho, categoria e mensagem)**, o padrão, uma letra só traz as respostas cujo atalho tem aquela letra, em qualquer posição; a partir de dois caracteres, acha também por uma palavra da mensagem ou pela categoria, e a lista vem nesta ordem: os atalhos que começam com o que foi digitado, os que têm o termo no meio do atalho, a categoria e, por último, o texto da mensagem, cada grupo em ordem alfabética do atalho (nota de 15/12/2026, WS-30.517.0); em **Só pelo começo do atalho**, só pelo começo do atalho, e a lista fica vazia sem avisar; nesse modo, a lista vem em ordem alfabética do atalho e acha também o atalho gravado com "/" (`references/docs/recursos/visao-geral-respostas-rapidas.md`). Dica dos artigos: começar todo atalho com `/` (por exemplo `/saudação`), porque então `//` lista todos os atalhos cadastrados. Desde 10/12/2026 (WS-30.465.0), a barra **/** no começo do campo **Mensagem** do agendamento também abre as respostas rápidas (seção 5). Desde 16/12/2026 (WS-30.551.0), quem liga **Mostrar a barra das respostas rápidas mais usadas** no **Perfil**, aba **Permissões** (o administrador também liga pela pessoa, no cadastro dela em **Equipe**), vê acima do campo de mensagem uma barra com até 8 atalhos: primeiro as respostas rápidas que a pessoa mais enviou, em ordem de uso; as favoritas completam as vagas. Passando o mouse, a dica mostra o texto; um clique põe o texto no campo, sem enviar, para conferir (`references/docs/recursos/visao-geral-respostas-rapidas.md`; a barra também na nota `references/docs/recursos/atualizacoes-2026-12-16.md`). Como a lista e a barra mostram o atalho, um atalho curto, que comece pela palavra que o atendente vai procurar, é achado primeiro (dedução desta skill).

**Campos comuns**

Os campos do cadastro de **Texto**, na ordem em que aparecem (visto na tela em 25/11/2026, WS-30.215.0; o cadastro de **Arquivo** não foi aberto). Botões: **Voltar**, **Cancelar**, **Salvar**.

| Campo | O que é |
|---|---|
| **Atalho** | Nome usado para chamar a resposta. Os exemplos dos artigos têm barra, espaço e acento: `/catalogo roupa`, `/fluxo apresentação`, `/localização`. |
| **Categoria** | Ajuda da tela: "Opcional. Serve para agrupar e achar mais rápido. Sugere o que você já usa." Filtra a lista do menu e aparece entre parênteses na lista da barra `/` (`references/docs/recursos/visao-geral-respostas-rapidas.md`). |
| **Mensagem** | O texto, ou o código do tipo (tabela abaixo). |
| **Variáveis disponíveis** | Botões que a tela oferece para o texto (lista em **Variáveis aceitas**, abaixo). |
| **Tipo de Visibilidade** | Em **CONFIGURAÇÕES AVANÇADAS**. Quem pode usar a resposta: **Individual (apenas você)**, só quem cadastrou; **Por Setor (equipe específica)**, ligada ao Setor escolhido em **Selecione o Setor**; **Global (todos os usuários)**, toda a equipe. **Global** só aparece para o administrador; o supervisor escolhe entre as outras duas; no cadastro do atendente não aparecem o campo nem as **Configurações Avançadas** (`references/docs/recursos/permissoes-respostas-rapidas.md`; o que cada valor quer dizer está em `references/docs/recursos/resposta-rapida-de-fluxo.md`). |
| **Fluxos de Automação** | Em **CONFIGURAÇÕES AVANÇADAS**. O fluxo que a resposta inicia (tabela abaixo). Aparece no cadastro do administrador e do supervisor; no do atendente, não. |

A tela não tem uma chave **Global** de ligar e desligar. Os artigos de texto e de mídia ainda falam nela ("somente Admins podem definir"); os de contato, localização e fluxo e o artigo Permissões Respostas Rápidas descrevem o **Tipo de Visibilidade**, com os três valores acima. Ao orientar, use o **Tipo de Visibilidade** (seção 10).

**Tipos e o que vai no campo Mensagem**

| Tipo | Campo Mensagem | Extras | Artigo |
|---|---|---|---|
| Texto | O texto, com variáveis se quiser | — | `references/docs/recursos/resposta-rapida-envio-de-texto.md` |
| Mídia/arquivo | O mesmo nome do atalho entre colchetes. Atalho `/catalogo roupa` → mensagem `[/catalogo roupa]` | Botão **Anexar**; depois aparece o campo **Caption** (legenda, opcional) | `references/docs/recursos/resposta-rapida-envio-de-midia.md` |
| Contato | `<nome> Nome do Contato </nome> <telefone> 5511999999999 </telefone>` (WhatsApp no formato internacional) | — | `references/docs/recursos/resposta-rapida-envio-de-contato.md` |
| Localização | `<endereco> Uma mensagem qualquer aqui </endereco> <mapa> degreesLatitude: -22.950762, degreesLongitude: -43.2135083,18z </mapa>` (latitude e longitude tiradas da URL do local no Google Maps, depois do `@`) | — | `references/docs/recursos/resposta-rapida-envio-de-localizacao.md` |
| Fluxo | Nada: pelo artigo Visão Geral Respostas Rápidas, com um fluxo escolhido a resposta não tem campo **Mensagem** e o cliente recebe só o que o fluxo envia; no card e na caixa de mensagem da conversa aparece sozinho o atalho entre colchetes, como `[promocao]`. O artigo Resposta Rápida de Fluxo ainda manda escrever o atalho entre colchetes, `[/fluxo apresentação]` (seção 10) | Campo **Fluxos de Automação** | `references/docs/recursos/visao-geral-respostas-rapidas.md`, `references/docs/recursos/resposta-rapida-de-fluxo.md`, `references/docs/recursos/gatilho-via-resposta-rapida.md` |

**Variáveis aceitas:** ver a seção 0. Confirmado no artigo: existem variáveis e o primeiro nome do contato é uma delas; a lista oficial de códigos está no artigo Mustaches. No cadastro, **Variáveis disponíveis** mostra estes botões (visto na tela em 25/11/2026, WS-30.215.0): Primeiro Nome, Nome, Saudação, Protocolo, Último protocolo, Título do anúncio, Texto do anúncio, Link do anúncio, ID do anúncio, Protocolo Aleatório, Data, Hora, Nº do Cliente / Ticket, Setor, Campo extra 1 do atendente, Campo extra 2 do atendente, Campo extra 1 do setor, Campo extra 2 do setor, Conexão, Quebra de Linha. Qual código `{{…}}` cada botão insere não foi visto: não ligue botão a código por conta própria. Oriente a pessoa a clicar no botão; no texto que você entrega, o código continua vindo do artigo Mustaches. O artigo Mustaches não traz código de anúncio nem de último protocolo: para esses, só o botão.

**Limites e avisos**

- Legenda (Caption) do arquivo: até 4096 caracteres.
- Áudio: só `.mp3`. Áudio não suporta legenda: sem caption aparece como gravado na hora; com caption aparece como encaminhado.
- Nome do arquivo anexado: sem espaços, sem caracteres especiais e sem nome muito extenso.
- Cartão de contato: compartilhe apenas contatos que estão na agenda do celular daquele WhatsApp, para evitar risco de bloqueio da conta.
- Resposta rápida de fluxo: o campo **Fluxos de Automação** só aparece para o administrador e o supervisor. No fluxo chamado por ela não funcionam os blocos Menu, Pergunta e Http Request, e ele termina com o bloco **Encerrar Fluxo [Resposta Rápida]** (no artigo do gatilho, **Encerrar Mensagem Rápida**) ou com **Trocar Fluxo**. O desenho do fluxo é assunto da skill `cmv-flowbuilder`.
- Na conexão oficial, resposta rápida é mensagem comum: vale a regra da janela de atendimento (seção 9) e cada mensagem enviada entra na contagem de cobrança.
- Tamanho máximo do texto e do atalho: **não documentado**.
- Texto que ensina o cliente a escrever a palavra de uma ação do **GPT Actions** (desde 14/12/2026, WS-30.501.0): traga a palavra inteira, com o **#** se ela foi cadastrada assim (*#SUGESTÃO*; sem o **#**, ou colada em outra palavra, não dispara). O disparo não manda nada ao cliente, mas a mensagem do atendente que leva a palavra vai inteira a ele e, com **Equipe (mensagem do atendente)** marcada na ação, também dispara: confira isso antes de pôr a palavra numa resposta rápida (dedução desta skill) (`references/docs/recursos/gpt-actions.md`, `references/docs/recursos/atualizacoes-2026-12-14.md`).

**Banco de ideias pronto:** `references/docs/recursos/ideias-de-respostas-rapidas.md` traz atalhos e textos por área (Vendas, Suporte, Financeiro, Logística, Geral).

---

## 2. Template da API Oficial

Só existe na conexão oficial. É o único formato permitido com a janela de atendimento fechada.

**Onde se cadastra:** menu **Conexões** › no card da conexão oficial, **Gestão de Templates** › **NOVO TEMPLATE**. A tela não está no menu lateral. Template criado no Gerenciador do WhatsApp, na Meta (caminho para tipos que a plataforma não oferece, como **Flows**, e para partir da **Biblioteca de modelos**), aparece depois de clicar em **SINCRONIZAR** (no card, **CRIADO POR** mostra **BM**; criado por integração mostra **API**). Na Meta, o idioma vem marcado em **English**: troque para **Portuguese (BR)** antes de enviar; e, ao digitar `{{`, a tela já cria a variável numerada (o número digitado sobra no texto, como `{{1}}1`).

**O assistente NOVO TEMPLATE, em três passos** (artigo Criar Template pela Plataforma):

| Passo | Campo | O que o artigo diz |
|---|---|---|
| 1. Configurar modelo | **Conexão WABA** | A conexão oficial onde o template vai existir. |
| | **MARKETING**, **UTILIDADE**, **AUTENTICAÇÃO** | As abas das categorias. A **Autenticação** tem formulário próprio no passo 2 (*"Na Autenticação, a Meta escreve o texto"*): **Corpo da mensagem** fixo, *"{{1}} é o seu código de verificação."*; **Incluir o aviso de segurança**, que vem marcada e acrescenta *"Para sua segurança, não o compartilhe."*; **Validade do código (minutos)**, opcional, de 1 a 90, no rodapé (*"Este código expira em 10 minutos."*); e **Texto do botão de copiar o código**, opcional, até 25 caracteres (vazio, a Meta usa o texto padrão). Não há **Amostra de mídia**, **Cabeçalho** nem **ADICIONAR BOTÃO**. Na Autenticação, o que se redige é só o texto desse botão. |
| | **Tipo de mensagem** | **Padrão** nas três abas (em Marketing e Utilidade, texto, mídia e botões; na Autenticação, a mensagem do código); **Solicitação de permissões para ligação** (Marketing e Utilidade); outros só em Marketing, como **Catálogo**. |
| 2. Editar modelo | (todos) | Em Marketing e Utilidade, começam vazios (desde a WS-30.322.0, de 01/12/2026). O exemplo da categoria aparece só como dica dentro de **Cabeçalho**, **Corpo da mensagem** e **Rodapé**; enquanto os campos estão vazios, a **Prévia do modelo** mostra esse exemplo, com o aviso *"Exemplo desta categoria. Os campos começam vazios: preencha com a sua mensagem."* O template leva só o que for escrito nos campos. |
| | **Sugerir com IA** | No topo do passo, em Marketing e Utilidade, se disponível no plano (desde 10/12/2026, WS-30.465.0). Descreve-se a mensagem e **SUGERIR TEMPLATE** preenche nome, categoria, cabeçalho, corpo com variáveis e exemplos, rodapé e botões, no idioma do campo **Idioma**; nada vai para a Meta. A categoria pode mudar (pedido de promoção vem como **Marketing**, mesmo com o passo 1 em **Utilidade**), e os botões de **Telefone** e **URL** vêm com o número e o endereço em branco. Um novo pedido no mesmo formulário traz outro modelo, com nome próprio, no lugar do anterior. Quem já tem o texto desta skill cola nos campos; quem usou a sugestão, revise contra a lista única abaixo. |
| | **Nome do template** | A tela converte enquanto se digita: maiúscula vira minúscula, o acento sai e espaço vira sublinhado (`Confirmação Pedido` vira `confirmacao_pedido`). O **PRÓXIMO** só libera com o nome e o **Corpo da mensagem** preenchidos (na Autenticação, só com o nome). |
| | **Idioma** | O idioma do texto. |
| | **Amostra de mídia** | Opcional: **Nenhum**, **Imagem**, **Vídeo**, **Documento** ou **Localização**; com mídia, o **Cabeçalho** passa a ser ela. |
| | **Cabeçalho** | Até 60 caracteres. |
| | **Corpo da mensagem** | Até 1.024 caracteres, com as variáveis `{{1}}`, `{{2}}`. |
| | **Exemplo para variável** | Um campo por variável; é o exemplo que a Meta lê na aprovação. Valor realista e inventado, nunca o dado de um cliente real. |
| | **Rodapé** | Até 60 caracteres. |
| | **Botões** | **Tipo** (**Resposta rápida**, **URL** ou **Telefone**) e **Texto do botão**, de até 25 caracteres; **URL** pede o endereço, e **Telefone**, o número. Nenhum botão vem pronto: **ADICIONAR BOTÃO** inclui cada um, e o contador abaixo do campo mostra quantos caracteres já foram usados, como *"0/25 caracteres"*. |
| 3. Enviar para análise | **ENVIAR PARA APROVAÇÃO** | A tela resume **Nome**, **Categoria** e **Idioma**; **VOLTAR** corrige (a nota de 01/12/2026 fala em "um botão só, **ENVIAR PARA APROVAÇÃO**"; o artigo, revisto depois dela, mantém o **VOLTAR**). |

Nas listas, a categoria aparece como `MARKETING`, `UTILITY` ou `AUTHENTICATION`, com o idioma ao lado (`pt_BR`). Na campanha, o **extra1** é a URL da imagem do cabeçalho e os extras a partir do 7 preenchem botões.

**Estados:** o filtro **Status** da **Gestão de Templates** separa **Pendente**, **Submetido**, **Aprovado** e **Rejeitado**, e a pausa e a desativação se acompanham na Meta; o artigo Template Recusado, Pausado ou Desabilitado descreve as situações da Meta: **Em análise**, **Ativo** (com qualidade **Pendente**, **Alta**, **Média** ou **Baixa**), **Rejeitado**, **Apelação feita – Em análise**, **Pausado** e **Desabilitado**. Só template aprovado aparece para envio.

**Variáveis:** `{{1}}`, `{{2}}`… quantas o texto pedir, numeradas em sequência. Cada uma precisa receber valor no envio; variável vazia faz a Meta recusar a mensagem (erro de parâmetro faltando). Na campanha só há campos para `{{1}}` a `{{5}}` (seção 4).

**Categorias: a pergunta que decide**

| Categoria | Pergunta do artigo | Serve para | Texto |
|---|---|---|---|
| Utilidade | "O cliente está esperando isto porque fez alguma coisa antes?" Se sim, é Utilidade. | Fatura e boleto, status de pedido, confirmação de agendamento, aviso de problema na conta | Rígido: a Meta recusa se houver propaganda. "Informe e pare. Sem adjetivo, sem chamada para ação de venda." |
| Marketing | "O cliente pediu isto agora, ou sou eu que quero mostrar?" Se é você, é Marketing. | Oferta e cupom, lançamento, carrinho abandonado, felicitação de aniversário, convite, mensagem de bom dia | Aceita linguagem vendedora. É a categoria mais cara. |
| Autenticação | — | Código de verificação | Não aceita nada além do código. |

"Serviço" é a quarta categoria de conversa, mas não é template: é o atendimento comum dentro da janela.

**Limites e avisos**

- Mensagem misturada: um modelo quase todo de Utilidade com uma única frase de Marketing vira Marketing inteiro. Fatura numa mensagem, oferta em outra.
- Aprovação: "em geral algumas horas, mas pode ser dias" (Mensagem Template); "pode levar até 24 horas" (Criar Template pela Plataforma). A análise é da Meta (seção 10).
- Editar um template aprovado manda de volta para análise e ele para de funcionar até ser aprovado de novo. Template recusado pode ser editado quantas vezes for preciso. Na plataforma, o ícone **Editar** do card abre o mesmo assistente, com o título **Editar Template** e os campos preenchidos; no último passo o botão é **ATUALIZAR**, e **CANCELAR** sai sem mudar nada (Criar Template pela Plataforma).
- Excluir apaga na plataforma e pede à Meta que apague lá, sem volta; se a Meta recusar, a tela avisa com o motivo (*"Template excluído aqui, mas a Meta recusou excluir lá:"*) e o modelo continua na Meta. O nome de um template aprovado excluído só pode ser reusado depois de 30 dias.
- Pausa: com qualidade **Baixa**, a Meta pausa o template 3 horas na primeira vez e 6 na segunda; na terceira, ele é desabilitado e não volta (crie outro, com outro texto). Pausado, não é enviado nem cobrado.
- Categoria errada: dá para contestar logo depois de criar; se a Meta negar, a saída é apagar e criar outro com texto diferente.
- Cada conexão tem os seus templates: o mesmo texto precisa ser aprovado em cada número.
- O que causa reprovação, pausa ou bloqueio está reunido na lista única logo abaixo.
- Todo template enviado é cobrado pela Meta conforme a categoria (roteiro de custo na seção 9). Não cite valores.
- Grupos de templates: em **GRUPOS** você agrupa modelos; no cadastro do Setor, o campo **Grupos de templates** define o que a equipe enxerga. Vazio mostra todos. Setor com grupo vazio: a equipe não vê nenhum template na conversa.
- Envio falhou com template aprovado: botão **Erros de Template** no card da conexão, ou o menu **Erros de Template**, que aparece para administradores e supervisores da empresa com conexão oficial (vistas **RESUMO** e **OCORRÊNCIAS**; o detalhe mostra **O que o template pedia e o envio não levou**); o artigo Erros de Entrega do WhatsApp Oficial traduz os códigos (variável faltando, idioma, formato do valor).
- Botões: no assistente da plataforma, o **Texto do botão** aceita até 25 caracteres, e o número máximo de botões é **não documentado**. No Gerenciador do WhatsApp, o artigo fala em até 10 botões (com mais de 3, aparecem em lista para o cliente) e num contador de 40 caracteres no texto do botão.
- Envio pela conversa: com a janela fechada, a barra acima das mensagens vira **Janela de Atendimento ao Cliente Expirada**, com o botão **ENVIAR TEMPLATE**: escolhe-se o Setor e o template, preenchem-se as variáveis e envia-se. Quem tem a permissão **Pode deixar Resposta na Volta** (cadastro do usuário, menu **Equipe**) pode deixar pronta a mensagem que é enviada só quando o cliente responder: é mais um texto que se redige aqui (`references/docs/trilhas/crie-o-seu-primeiro-template-e-retome-a-conversa-com-ele.md`). Os campos dessa janela, um a um, e variáveis ou limite da Resposta na Volta: **não documentado**.

### "Que não seja reprovado": lista única do que os artigos apontam

Use esta lista quando a pessoa pedir um template "que passe". Diga sempre duas coisas: a análise é da Meta ("a plataforma só mostra o resultado") e a aprovação não pode ser garantida; o que dá para fazer é tirar do texto as causas que os artigos registram.

| O que os artigos apontam | Consequência descrita | Artigo |
|---|---|---|
| Linguagem vendedora em modelo de Utilidade (adjetivo, chamada para ação de venda) | "A Meta recusa na análise, e o modelo volta sem aprovação" (Mensagem Template). Os outros artigos dizem outra coisa: "não costuma ser recusado: a Meta aprova como Marketing, que é cobrado como Marketing" (trilha); "uma oferta enviada em **Utilidade** não é recusada: a Meta aprova o template já como **Marketing**" (Template Recusado, Pausado ou Desabilitado; Qualidade do Número e Limite de Envio diz o mesmo) (seção 10) | `references/docs/recursos/mensagem-template.md`, `references/docs/trilhas/resolva-quando-a-meta-recusa-ou-segura-o-envio.md`, `references/docs/recursos/template-recusado-pausado-ou-desabilitado.md`, `references/docs/recursos/qualidade-do-numero-e-limite-de-envio.md` |
| Template de Marketing ou de Utilidade que deveria ser de **Autenticação** (código de verificação) | A Meta recusa o template | `references/docs/recursos/template-recusado-pausado-ou-desabilitado.md` |
| Propaganda ou oferta dentro de um aviso de serviço | "A Meta recusa se houver propaganda dentro"; com uma única frase de Marketing, o modelo inteiro vira Marketing e o custo sobe | `references/docs/recursos/mensagem-template.md` |
| Marketing cadastrado como Utilidade | Listado entre as causas de bloqueio no canal oficial ("template na categoria errada"). A classificação pode ser contestada logo depois de criar; se a Meta negar, só apagando e criando outro com texto diferente | `references/docs/recursos/numero-bloqueado-no-whatsapp.md`, `references/docs/recursos/mensagem-template.md` |
| Conteúdo proibido: urgência artificial, links encurtados, produtos vedados | Listado entre as causas de bloqueio no canal oficial ("template com conteúdo proibido"). Prevenção do artigo: não usar encurtador de URL | `references/docs/recursos/numero-bloqueado-no-whatsapp.md` |
| Modelo de Autenticação com qualquer coisa além do código | "Não aceita nada além do código" | `references/docs/recursos/mensagem-template.md` |
| Envio para quem não deu opt-in; marketing sem opt-out claro | Queda da qualidade do número e suspensão de conta; opt-in é exigência no canal oficial | `references/docs/recursos/numero-bloqueado-no-whatsapp.md` |
| Destinatários denunciando ou bloqueando o número | Qualidade baixa; template pausado por baixa qualidade. Continuar enviando com o template que derrubou a qualidade piora o índice | `references/docs/recursos/numero-bloqueado-no-whatsapp.md` |
| Variável faltando ou com as chaves erradas, com caracteres especiais (#, $, %), fora de ordem (`{{1}}` e depois `{{3}}`), em número demais para o tamanho do texto, ou no começo ou no fim do texto | A Meta recusa o template. Escreva ao menos uma palavra antes da primeira variável e depois da última | `references/docs/recursos/template-recusado-pausado-ou-desabilitado.md` |
| Pedido de dado sensível completo (número do cartão, conta bancária, documento); texto abusivo, ameaçador ou com cara de spam ou golpe; corpo e rodapé iguais aos de outro template | A Meta recusa o template (os 4 últimos dígitos, por exemplo, são permitidos) | `references/docs/recursos/template-recusado-pausado-ou-desabilitado.md` |
| Variável sem valor na hora do envio | Não é reprovação: é recusa do envio, com erro de parâmetro faltando (código 132000) ou de variável enviada vazia (131008) | `references/docs/recursos/mensagem-template.md`, `references/docs/recursos/erros-de-entrega-do-whatsapp-oficial.md` |
| Valor da variável que, somado ao texto, passa do tamanho aceito (no cabeçalho, 60 caracteres) | Recusa do envio, código 132005: encurte o valor enviado ou o texto do template | `references/docs/recursos/erros-de-entrega-do-whatsapp-oficial.md` |
| Envio diferente do que foi aprovado (por exemplo, cabeçalho maior do que o permitido) | Falha no envio; o motivo aparece em **Erros de Template** | `references/docs/recursos/whatsapp-oficial-gestao-de-templates.md` |
| Editar um modelo aprovado | Volta para análise e para de funcionar até nova aprovação | `references/docs/recursos/mensagem-template.md`, `references/docs/recursos/whatsapp-oficial-gestao-de-templates.md` |

**Não documentado nestes artigos** (não afirme regra da Meta de memória; diga que a documentação não traz e que vale o que a tela de criação e a análise da Meta indicarem):

- A proporção exata entre texto e variáveis (o artigo só diz que variáveis "em número demais para o tamanho do texto" levam à recusa) e o número máximo de botões no assistente da plataforma (na Meta, o artigo fala em até 10).
- Divergência a avisar: os modelos do artigo Mensagem Template terminam em variável (`...link para pagamento: {{2}}`), e o artigo Template Recusado, Pausado ou Desabilitado diz que variável no fim do texto leva à recusa. Escreva uma palavra depois da última variável.

O motivo de uma recusa chega por e-mail a quem administra a conta de mensagens e aparece na **Página Inicial do Suporte para Empresas**, na Meta; na **Gestão de Templates**, o template aparece como **Rejeitado**, e a trilha Resolva Quando a Meta Recusa ou Segura o Envio também manda conferir o motivo nesses dois lugares da Meta. **Erros de Template** trata de envios recusados.

**Onde o template é usado:** envio pelo atendente na conversa (**ENVIAR TEMPLATE**, acima), campanha pela API Oficial (seção 4), agendamento (seção 5), remarketing da tag (abaixo), avisos automáticos do Consultório, dos Links de agendamento e dos Projetos (seção 12), bloco Template do FlowBuilder (skill `cmv-flowbuilder`), envio por API (skill `cmv-api`). Pela nota de 08/12/2026 (WS-30.425.0), "o template com botão de formulário é enviado de qualquer lugar"; a nota não diz mais nada (só na nota).

**Template no remarketing da tag:** o remarketing envia sozinho, um tempo depois de a tag ser colocada no atendimento (o menor prazo é **A partir de 5 minutos**). Desde 26/11/2026 (WS-30.225.0), na aba **Remarketing** da tag (**Tags › ícone Lápis da tag**), o campo **O que enviar** tem **Um fluxo de automação** ou **Um template aprovado (API Oficial)**; com o template, o botão **ESCOLHER TEMPLATE** abre a mesma janela do bloco **Template** do fluxo, a partir da **Conexão WhatsApp Oficial**, e o escolhido aparece com o idioma e o botão **TROCAR TEMPLATE**. Nas palavras da tela: *"Sai pela API oficial do WhatsApp (Meta ou Gupshup), mesmo fora da janela de 24 horas. Nas outras conexões não há template: o envio não sai e o registro do remarketing diz por quê."* Com o template em **O que enviar** e nenhum escolhido, a tela avisa *"Escolha o template que o remarketing envia."* O menu **Logs de Remarketing**, do administrador, mostra o motivo de cada envio que não aconteceu (com o template numa conexão que não é da API oficial, **Conexão sem template (não é da API oficial)**; com o contato bloqueado para o remarketing na **Blacklist**, **Contato na blacklist**, e a linha diz o tipo do bloqueio, como *Ignorado – blacklist (só disparos)*: seção 9) e o filtro **Motivo**; os registros são apagados depois de 48 horas (`references/docs/recursos/remarketing-em-tags.md`, `references/docs/recursos/atualizacoes-2026-11-26.md`, `references/docs/recursos/atualizacoes-2026-11-27.md`). Como as variáveis `{{1}}`, `{{2}}` do template são preenchidas no remarketing: **não documentado** (o artigo só diz que a janela é a mesma do bloco **Template**); recomendação desta skill: template de texto fixo, e um teste com uma tag de prazo curto no próprio número. O template enviado é cobrado conforme a categoria (seção 9). O fluxo do remarketing é assunto da `cmv-flowbuilder`.

**Artigos:** [Mensagem Template](https://clihelper.chatmasterveloz.com/docs/mensagem-template) (`references/docs/recursos/mensagem-template.md`), [Gestão de Templates](https://clihelper.chatmasterveloz.com/docs/whatsapp-oficial-gestao-de-templates) (`references/docs/recursos/whatsapp-oficial-gestao-de-templates.md`), [Template](https://clihelper.chatmasterveloz.com/docs/bloco-template) (`references/docs/recursos/bloco-template.md`), [Número bloqueado no WhatsApp](https://clihelper.chatmasterveloz.com/docs/numero-bloqueado-no-whatsapp) (`references/docs/recursos/numero-bloqueado-no-whatsapp.md`), [Criar Template pela Plataforma](https://clihelper.chatmasterveloz.com/docs/criar-template-pela-plataforma) (`references/docs/recursos/criar-template-pela-plataforma.md`), [Criar Template no Gerenciador do WhatsApp](https://clihelper.chatmasterveloz.com/docs/criar-template-no-gerenciador-do-whatsapp) (`references/docs/recursos/criar-template-no-gerenciador-do-whatsapp.md`), [Template Recusado, Pausado ou Desabilitado](https://clihelper.chatmasterveloz.com/docs/template-recusado-pausado-ou-desabilitado) (`references/docs/recursos/template-recusado-pausado-ou-desabilitado.md`), [Erros de Entrega do WhatsApp Oficial](https://clihelper.chatmasterveloz.com/docs/erros-de-entrega-do-whatsapp-oficial) (`references/docs/recursos/erros-de-entrega-do-whatsapp-oficial.md`), [Remarketing em Tags](https://clihelper.chatmasterveloz.com/docs/remarketing-em-tags) (`references/docs/recursos/remarketing-em-tags.md`), [Atualizações 26/11/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-26) (`references/docs/recursos/atualizacoes-2026-11-26.md`), [Atualizações 27/11/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-27) (`references/docs/recursos/atualizacoes-2026-11-27.md`), [Atualizações 01/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-01) (`references/docs/recursos/atualizacoes-2026-12-01.md`), [Atualizações 04/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-04) (`references/docs/recursos/atualizacoes-2026-12-04.md`), [Crie o Seu Primeiro Template e Retome a Conversa com Ele](https://clihelper.chatmasterveloz.com/docs/crie-o-seu-primeiro-template-e-retome-a-conversa-com-ele) (`references/docs/trilhas/crie-o-seu-primeiro-template-e-retome-a-conversa-com-ele.md`), [Resolva Quando a Meta Recusa ou Segura o Envio](https://clihelper.chatmasterveloz.com/docs/resolva-quando-a-meta-recusa-ou-segura-o-envio) (`references/docs/trilhas/resolva-quando-a-meta-recusa-ou-segura-o-envio.md`), [Qualidade do Número e Limite de Envio](https://clihelper.chatmasterveloz.com/docs/qualidade-do-numero-e-limite-de-envio) (`references/docs/recursos/qualidade-do-numero-e-limite-de-envio.md`), [Atualizações 08/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-08) (`references/docs/recursos/atualizacoes-2026-12-08.md`), [Atualizações 10/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-10) (`references/docs/recursos/atualizacoes-2026-12-10.md`).

---

## 3. Campanha comum (conexão por QR Code)

**Onde se cadastra:** menu **Campanhas** › botão **NOVA CAMPANHA**. A lista de destinatários é criada antes, no menu **Campanhas › Criar Listas**. Os intervalos de envio ficam nas configurações de campanhas (artigo Configurar Campanhas; o botão exato para chegar à tela é **não documentado**).

**Se o menu Campanhas não aparece:** o recurso depende de três lugares, "e os três são necessários": a opção **Campanhas** no plano, **Campanhas Habilitadas** no cadastro da empresa e **Acesso a Campanhas** no cadastro do usuário, no menu **Equipe › editar o usuário**. Os dois primeiros são ligados por quem fornece a plataforma: ao cliente, diga os nomes e que o pedido vai ao suporte; ao revendedor, os caminhos são **Configurações › Planos** e **Configurações › Empresas › abrir a empresa › aba Configurações**. Faltando só o terceiro, o recurso existe na empresa e o atendente não enxerga o menu (`references/docs/revendedor/recursos/como-habilitar-campanhas.md`). Vale também para a campanha pela API Oficial (seção 4), que usa a mesma tela.

**Campos, na ordem dos passos**

| Passo | Campo | O que é |
|---|---|---|
| 01 | **Nome** | Nome da campanha. |
| 01 | **Caracteres Ocultos** | Envia caracteres ocultos (no Android) para diferenciar mensagens repetidas perante os robôs da Meta. |
| 01 | **Usar Proxy** | Opção avançada; normalmente **Não**. |
| 02 | Fonte de contatos | Uma só: **Lista de Contato**, **Tags**, **Grupos** (envia no privado de cada participante) ou **Aniversário** (mês). |
| 03 | **Agendamento** | Data e horário em que os disparos começam. |
| 03 | **Pausar automaticamente** / **Reiniciar Automaticamente** | Horário de parar no dia e de retomar. Vazio: segue sem interrupção. |
| 04 | **Abrir Ticket** | Se o ticket fica aberto (Aguardando) depois do envio. Se não abrir, o ticket é fechado depois do envio, mesmo que já esteja em atendimento. |
| 04 | **Fila** | Fila do ticket, se abrir ticket. |
| 04 | **Mensagem de Descadastramento** | Rodapé explicando ao contato como se descadastrar da campanha. Como palavra de saída, escreva PARAR, não SAIR: no menu de opções do chatbot do Setor, quem responde **SAIR** encerra o atendimento (`references/docs/recursos/chatbot-e-menu-de-setores-na-conexao.md`). |
| 04 | **Conexão** | Uma ou mais. Com mais de uma, o sistema alterna as conexões remetentes. |
| 05 | **CAMPANHA VIA FLUXO** | **Fluxo de Bot** (Typebot) ou **Fluxos de Automação** (FlowBuilder Nativo). |
| 05 | **CAMPANHA VIA MENSAGEM SIMPLES** | **5 variações da mesma mensagem**, enviadas aleatoriamente para evitar texto repetido. |
| 05 | **Gatilho** | Envia antes uma mensagem gatilho e só manda a principal se o contato responder. |
| 05 | **Caption** | Se as mensagens viram legenda quando há **ANEXAR ARQUIVO**. |

**Listas (Campanhas › Criar Listas):** **Lista Manual** (um a um, ou planilha por **Importar**; cada contato tem nome, número, e-mail e **Campos Extras** de 1 a 10), **Por Tag**, **Por Grupo**, **Por Aniversário**, **Por Conexão**; e, quando o CRM faz parte do plano, a lista criada em **Leads para recuperar** (menu **CRM › Leads de anúncio**), com quem veio de um anúncio e não seguiu a conversa, que aparece em **Lista de Contatos** como as outras. Desde 15/12/2026 (WS-30.517.0), o botão **Criar campanha** do bloco **Quem assistiu**, na janela **Participantes** de uma live do **Live Shopping**, cria a lista **Live: <título da live> (data)** com quem assistiu (em **Para quem**, *Todos que assistiram (N)* ou *Só quem tocou no botão de interesse (N)*), e a **Nova Campanha** abre em seguida com a lista já escolhida. O bloco **Quem assistiu** é do administrador, e o **Criar campanha** só aparece para quem tem **Acesso a Campanhas** no cadastro; sem ele, o bloco tem só **Adicionar tag** (`references/docs/recursos/participantes-e-historico-em-live-shopping.md`, `references/docs/recursos/atualizacoes-2026-12-15.md`). Pela nota de 16/12/2026 (WS-30.551.0), com a opção da empresa da tag com dono ligada, a tag que tem dono some para os outros operadores "na caixa de tags do atendimento, no **Kanban** e nas listas de tags, como a das campanhas"; administradores e supervisores continuam vendo todas. Se a lista **Por Tag** não mostra uma tag, pode ser isso: a regra da tag com dono está no artigo Tags de Atendimento; a opção da empresa e a lista das campanhas, só na nota de 16/12/2026 (`references/docs/recursos/atualizacoes-2026-12-16.md`). Cada campanha usa uma lista só. A lista guarda os contatos do momento em que foi criada: quem ganhou a tag depois não entra; para atualizar, crie a lista de novo. A lista de campanha não tem relação com o menu **Contatos**. Há planilha modelo para download no artigo.

**Variáveis na mensagem simples:** **não documentado** nos artigos de Campanhas (ver seção 0).

**Intervalos (Configurar Campanhas)**

- Um lote acontece a cada **2 minutos**.
- **Mensagens por Lote**, **Delay Mínimo** e **Delay Máximo** (tempo entre uma mensagem e outra dentro do lote).
- Sugestão cautelosa do artigo: Delay Mínimo 60 segundos, 2 mensagens por lote, Delay Máximo 100 segundos.

**Limites e avisos**

- Risco de a Meta bloquear o chip ao usar envio em massa. Motivos principais citados: denúncia de SPAM, envio de mensagem em massa, negócio fora dos termos de uso da Meta.
- No canal não oficial, causam bloqueio: envio para quem não tem o número salvo na agenda, mensagens idênticas ou muito parecidas em sequência, taxa de denúncia ou bloqueio acima de 2%, volume muito acima do histórico recente, ritmo robótico. O risco nunca é zero, e o bloqueio pode ser permanente.
- Em qualquer canal: nunca enviar para listas compradas ou sem consentimento; não repetir o mesmo texto para muitos contatos em sequência; taxa baixa de resposta é sinal de problema.
- O fuso horário da empresa (**Configurações › Opções › Geral**, seção **Empresa e região**) vale para agendamentos e campanhas (`references/docs/recursos/gerenciamento-de-expediente-em-configuracoes.md`).
- Tamanho máximo da mensagem e como a plataforma trata a resposta de descadastramento: **não documentado**. O que tira um número dos disparos é a **Blacklist** no tipo **Só disparos**: a pessoa continua escrevendo e sendo atendida e só não recebe campanhas, remarketing, mensagens agendadas nem automações que iniciam conversa (seção 9). O número entra pela equipe ou por um fluxo com o bloco **Blacklist**, que pode atender a opção de saída do texto (o fluxo é da `cmv-flowbuilder`). No **Bloqueio total**, o número também deixa de ser atendido: não é o caminho para quem só pediu para sair.
- Pela nota de 04/12/2026 (WS-30.361.0), a mensagem da campanha entra no atendimento que já está aberto com o contato, e os envios ganharam busca. A nota não diz se isso muda o fechamento do ticket descrito em **Abrir Ticket**, que os artigos de Campanhas mantêm (`references/docs/recursos/atualizacoes-2026-12-04.md`). A nota de 05/11/2026 (WS-29.814.0), numa correção, diz que disparar "uma lista importada com tag não lota mais o Aguardando. O atendimento só aparece quando o contato responde"; também não diz como isso se combina com o **Abrir Ticket** em Sim, que os artigos descrevem como o ticket aberto (Aguardando) depois do envio (`references/docs/recursos/atualizacoes-2026-11-05.md`).
- Repetição automática de campanha (toda semana, todo mês): **não documentado**. Os artigos só descrevem a data e hora de início (**Agendamento**), a pausa e o reinício no dia.
- Campanha via fluxo: ver `references/docs/recursos/gatilho-via-campanha.md`; o fluxo é assunto da `cmv-flowbuilder`.

**Artigos:** [Campanhas](https://clihelper.chatmasterveloz.com/docs/campanhas) (`references/docs/recursos/campanhas.md`), [Nova Campanha](https://clihelper.chatmasterveloz.com/docs/nova-campanha) (`references/docs/recursos/nova-campanha.md`), [Configurar Campanhas](https://clihelper.chatmasterveloz.com/docs/configurar-campanhas) (`references/docs/recursos/configurar-campanhas.md`), [Fontes de Contatos para Campanhas](https://clihelper.chatmasterveloz.com/docs/fontes-de-contatos-para-campanhas) (`references/docs/recursos/fontes-de-contatos-para-campanhas.md`), [Número bloqueado no WhatsApp](https://clihelper.chatmasterveloz.com/docs/numero-bloqueado-no-whatsapp) (`references/docs/recursos/numero-bloqueado-no-whatsapp.md`), [Chatbot e Menu de Setores na Conexão](https://clihelper.chatmasterveloz.com/docs/chatbot-e-menu-de-setores-na-conexao) (`references/docs/recursos/chatbot-e-menu-de-setores-na-conexao.md`), [Gerenciamento de Expediente em Configurações](https://clihelper.chatmasterveloz.com/docs/gerenciamento-de-expediente-em-configuracoes) (`references/docs/recursos/gerenciamento-de-expediente-em-configuracoes.md`), [Gatilho via Campanha](https://clihelper.chatmasterveloz.com/docs/gatilho-via-campanha) (`references/docs/recursos/gatilho-via-campanha.md`), [Atualizações 04/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-04) (`references/docs/recursos/atualizacoes-2026-12-04.md`), [Atualizações 05/11/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-05) (`references/docs/recursos/atualizacoes-2026-11-05.md`), [Atualizações 16/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-16) (`references/docs/recursos/atualizacoes-2026-12-16.md`).

---

## 4. Campanha pela API Oficial

Dispara um template já aprovado para uma lista. Não há texto livre: o que se redige é o template (seção 2) e os valores das variáveis.

**Onde se cadastra:** menu **Campanhas** › **NOVA CAMPANHA** (mesma tela da seção 3).

**O que muda nos campos**

| Campo | Na API Oficial |
|---|---|
| **Gatilho** | Não utilize. |
| **Caracteres Ocultos** | Não utilize. |
| **Mensagem de Descadastramento** | Não utilize (é o que o artigo diz). Recomendação desta skill, para template de Marketing: pôr a opção de saída no próprio texto. |
| **Conexão** | Apenas uma. Não use multiconexões. |
| Passo 05 | Escolha um template pré-cadastrado. |
| **Fluxos de Automação** (passo 05, no artigo sob **TEMPLATE SEM VARIÁVEL**) | Inicia um fluxo do FlowBuilder Nativo depois da resposta do contato; o campo **Fila** precisa ter uma fila vinculada ao mesmo fluxo. Se o campo vale também para o template com variável, o artigo não diz. |

**Template com variáveis:** a fonte de contatos tem de ser uma **Lista de Contato** criada em **Campanhas › Criar Listas**. Colunas da planilha:

| Coluna | Conteúdo |
|---|---|
| `nome` | Nome do contato |
| `numero` | Telefone no formato internacional, somente números |
| `e-mail` | E-mail, se desejar |
| `extra1` | URL da imagem do cabeçalho do template |
| `extra2` | Valor da variável `{{1}}` |
| `extra3` | Valor da variável `{{2}}` |
| `extra4` | Valor da variável `{{3}}` |
| `extra5` | Valor da variável `{{4}}` |
| `extra6` | Valor da variável `{{5}}` |
| `extra7`, `extra8` | Botões (1º e 2º) |
| `extra9` | Texto do 3º botão, segundo o artigo Nova Campanha API Oficial; livre, segundo o artigo Fontes de Contatos (seção 10) |
| `extra10` | Livre |

Repare no deslocamento: o **extra2** é a `{{1}}`. **Edição em Massa**, na lista, preenche os Campos Extras de todos os contatos de uma vez (útil quando o valor é igual para todos, como um cupom); recarregue a página antes, se acabou de incluir contatos.

**Limites e avisos**

- Variável sem valor: a Meta recusa e a mensagem não chega.
- Limite de envio do canal oficial: máximo de contatos diferentes com quem a conta inicia conversa por dia, na escala 250 → 2.000 → 10.000 → 100.000 → ilimitado. É da conta, não de cada número. Atingir o limite não é bloqueio: os envios param e retomam no dia seguinte (no artigo Qualidade do Número e Limite de Envio, o limite vale "num período contínuo de 24 horas" e os envios "param até as 24 horas andarem").
- Sair dos 250: basta um de três caminhos: a verificação da empresa no portfólio, a verificação conduzida pelo parceiro que conectou o número, ou 2.000 mensagens entregues fora da janela de atendimento, para pessoas diferentes, em 30 dias, com templates de qualidade alta. Cumprido um deles, a Meta analisa a qualidade e libera, ou não, o degrau de 2.000: não prometa que a verificação leva direto aos 2.000 (seção 10) (`references/docs/recursos/qualidade-do-numero-e-limite-de-envio.md`, `references/docs/revendedor/trilhas/qualidade-e-limite-de-envio-do-numero.md`).
- Subir de degrau a partir dos 2.000: é automático e exige as duas coisas ao mesmo tempo, qualidade alta e ter usado pelo menos metade do limite atual nos últimos 7 dias (no degrau de 10.000, conversas iniciadas com 5.000 clientes únicos). Cumprida a meta, a mudança pode levar até 24 horas. Não há onde pedir aumento à Meta (os mesmos dois artigos).
- O limite e a meta contam pessoas diferentes, não mensagens: mil envios para duzentos clientes contam duzentos. Reenviar para a mesma lista não faz o degrau subir.
- Erro 131049 ("usuário saturado"): o WhatsApp limita quantas mensagens de marketing um contato recebe por dia, de todas as empresas somadas. Só resta tentar no dia seguinte; o artigo Erros de Entrega do WhatsApp Oficial manda esperar pelo menos 24 horas, porque insistir antes "bloqueia novas tentativas a ela" (`references/docs/recursos/erros-de-entrega-do-whatsapp-oficial.md`).
- Com a qualidade baixa, o artigo recomenda não mais de um template de marketing por dia para o mesmo contato.
- Número novo: warm-up, começando com volume baixo e aumentando cerca de 20% por dia.
- Opt-in é exigência no canal oficial: só enviar para quem solicitou ou aceitou receber.
- Cobrança: todo template é cobrado conforme a categoria (seção 9).
- Repetição automática de campanha (por exemplo, todo dia 5): **não documentado**. Os artigos só descrevem a data e hora de início (**Agendamento**), a pausa e o reinício no dia. O que está descrito é criar a campanha de novo a cada vez; a lista continua em **Minhas Listas** e pode ser escolhida em outra campanha, com os Campos Extras atualizados pela **Edição em Massa** (o mesmo valor para todos); se importar a planilha de novo atualiza quem já está na lista: **não documentado**.
- O fuso horário da empresa (**Configurações › Opções › Geral**, seção **Empresa e região**) vale para campanhas (`references/docs/recursos/gerenciamento-de-expediente-em-configuracoes.md`).

**Artigos:** [Nova Campanha API Oficial](https://clihelper.chatmasterveloz.com/docs/nova-campanha-api-oficial) (`references/docs/recursos/nova-campanha-api-oficial.md`), [Fontes de Contatos para Campanhas](https://clihelper.chatmasterveloz.com/docs/fontes-de-contatos-para-campanhas) (`references/docs/recursos/fontes-de-contatos-para-campanhas.md`), [Número bloqueado no WhatsApp](https://clihelper.chatmasterveloz.com/docs/numero-bloqueado-no-whatsapp) (`references/docs/recursos/numero-bloqueado-no-whatsapp.md`), [Mensagem Template](https://clihelper.chatmasterveloz.com/docs/mensagem-template) (`references/docs/recursos/mensagem-template.md`), [Qualidade do Número e Limite de Envio](https://clihelper.chatmasterveloz.com/docs/qualidade-do-numero-e-limite-de-envio) (`references/docs/recursos/qualidade-do-numero-e-limite-de-envio.md`), [Erros de Entrega do WhatsApp Oficial](https://clihelper.chatmasterveloz.com/docs/erros-de-entrega-do-whatsapp-oficial) (`references/docs/recursos/erros-de-entrega-do-whatsapp-oficial.md`), [Gerenciamento de Expediente em Configurações](https://clihelper.chatmasterveloz.com/docs/gerenciamento-de-expediente-em-configuracoes) (`references/docs/recursos/gerenciamento-de-expediente-em-configuracoes.md`).

---

## 5. Agendamento

Mensagem programada para um contato, única ou recorrente.

**Onde se cadastra:** menu **Agendamentos** › **+ Nova Agendamento**; ou dentro da conversa, no botão **Agendamento** das ações do topo do ticket (o contato já vem preenchido; quando não cabe, fica no botão **⋯**, e com as ações agrupadas, no botão **Mais**, grupo **ATENDIMENTO**).

**Se o menu Agendamentos não aparece:** o recurso depende da opção **Agendamentos** do plano, ligada por quem fornece a plataforma. Ao cliente, diga o nome da opção e que o pedido vai ao suporte; ao revendedor, o caminho é **Configurações › Planos** (`references/docs/revendedor/recursos/como-habilitar-agendamentos.md`).

**Campos**

| Campo | O que é |
|---|---|
| **Contato** | Busca digitando pelo menos 3 letras. O destinatário precisa estar cadastrado em Contatos. Um contato por agendamento. Envio em lote, que vira um agendamento por contato, está descrito em dois lugares: a **Mensagem a todos os atendimentos** de um atendente (abaixo) e a **Ação em massa na etapa** do CRM, no cabeçalho da coluna da etapa (`references/docs/recursos/board-de-oportunidades.md`). |
| **Conexão** | Qual conexão envia. Nem todo canal aceita agendamento: se a Conexão da conversa não está na lista, o agendamento não está disponível para esse canal. |
| **Fila** (o artigo Editar Agendamento e a trilha já chamam de **Setor**) | Opcional; só funciona com **Abrir Ticket**. |
| **Mensagem Template** | Aparece quando a conexão é API Oficial (Cloud). |
| **Mensagem** | O texto. |
| **Anexar Arquivo** | Ícone de clipe. |
| **Data e Horário do Envio** | Dia e minuto do primeiro (ou único) disparo. |
| **Abrir Ticket** | Não: envio silencioso. Sim: abre o chat para o atendente. Valor que vem marcado por padrão: **não documentado**. |
| **Criar Anotação** | Sim: o texto não vai ao cliente; vira mensagem interna no ticket. |
| **Repetir a cada** | "Não Repetir", uma frequência (a cada 1 dia, 7 dias…), **Todo dia...** (dia fixo do mês) ou a cada **Ano**. |
| **Repetir todo dia** | O dia do mês, quando **Repetir a cada** está em **Todo dia...**. |
| **Quantas vezes repetir** | Número fixo (por exemplo 12) ou "Ilimitado". |

Botão que grava um agendamento novo: **ADICIONAR**, na janela **Novo Agendamento** aberta pela conversa, com o aviso *"Agendamento salvo com sucesso."* (trilha Deixe uma Mensagem Pronta para Enviar Depois; os campos de repetição, **Abrir Ticket?** e **Criar Anotação** ficam em **Configurações Avançadas**). O artigo Adicionar Agendamento não dá o nome do botão; o de edição manda clicar em **Salvar**.

**Variáveis no campo Mensagem:** os artigos de Agendamentos não listam nenhuma. Pela trilha Deixe uma Mensagem Pronta para Enviar Depois (e pela nota de 10/12/2026, WS-30.465.0, que vale também para o menu **Agendamentos**), digitar **/** no começo do campo abre as respostas rápidas: a escolhida substitui o que estava escrito, "as variáveis dela, como `{{firstName}}`, são trocadas pelos dados do cliente no envio", e o arquivo dela não entra (anexe em **ANEXAR ARQUIVO**). Para pôr o nome do cliente num agendamento, o caminho documentado é este: cadastrar o texto como resposta rápida e escolhê-lo pela barra. O artigo Aba Geral em Setores & Chatbot diz que `{{queue_extra1}}` e `{{queue_extra2}}` são trocadas "no agendamento feito com o Setor" (`references/docs/recursos/aba-geral-em-setores-e-chatbot.md`); as outras (`{{name}}`, `{{firstName}}`…): **não documentado**. Como as variáveis `{{1}}`, `{{2}}` de um template são preenchidas num agendamento: **não documentado**.

**Cobrança ou aviso que se repete, na conexão oficial**

| Situação | Caminho | O que dizer |
|---|---|---|
| Mesmo texto para o cliente, todo mês | Agendamento com template de **texto fixo** (sem `{{n}}`), **Repetir a cada** › **Todo dia...** | Um agendamento por contato. Não use template com variável aqui: o preenchimento não está documentado. |
| Nome, valor ou link diferentes por cliente | Campanha pela API Oficial com **Lista de Contato** e campos extras (seção 4) | Repetição automática de campanha não está documentada: pelo que os artigos descrevem, é uma campanha a cada mês. |
| Muitos clientes, texto fixo | Agendamento em lote existe para os atendimentos abertos de um atendente (**Mensagem a todos os atendimentos**, abaixo) e para os contatos de uma etapa do funil (**Ação em massa na etapa**, no Board do CRM) | Para uma lista de clientes que não está numa etapa do CRM, ofereça a campanha (seção 4) ou um agendamento por contato. |

**Na conexão oficial**

- É obrigatório escolher um template aprovado. A caixa de texto é preenchida com o nome do template; o que for digitado por cima é ignorado e sobrescrito pelo texto original no envio.
- Texto comum e anexo comum não são enviados de forma agendada pela API Oficial, mesmo com a janela de 24 horas aberta. Sem template, o envio falha.
- Exceção: agendamento só com **Criar Anotação**, que é comunicação interna.
- **Ação em massa na etapa** do CRM: pela nota de 01/11/2026, "na conexão oficial do WhatsApp, a mensagem pode ser um template"; o artigo Board de Oportunidades não fala de template (`references/docs/recursos/atualizacoes-2026-11-01.md`).

**Mensagem a todos os atendimentos (de um atendente)**

Um aviso só para todos os clientes que estão em atendimento aberto com uma pessoa ("a Ana saiu de férias, quem assume é o Bruno"). Para férias, licença ou folga com data de volta, há também o **Férias / afastamento**, com a resposta automática do **Atendente afastado** a quem escrever para a pessoa (seção 8): a Mensagem a todos é o aviso de uma vez, mandado pela equipe. Está descrita no artigo Quadro de atendimentos por Atendente (`references/docs/recursos/quadro-de-atendimentos-por-atendente.md`) e nas notas de atualização de 21/11/2026 e de 22/11/2026 (`references/docs/recursos/atualizacoes-2026-11-21.md`, `references/docs/recursos/atualizacoes-2026-11-22.md`). Vale a partir da WS-30.149.0 (o que é da nota de 22/11, da WS-30.165.0), e a versão instalada aparece no fim do menu do ícone do perfil: se a pessoa não acha o avião de papel, confira a versão primeiro. A janela foi aberta e fechada sem enviar, e os três campos, o botão, o texto das variáveis e a frase do agendamento são os das notas (visto na tela em 25/11/2026, WS-30.215.0).

- **Onde:** menu **Quadro de atendimentos**, visão **Atendentes**, ícone do avião de papel na coluna da pessoa (**Enviar mensagem a todos os atendimentos deste atendente**). Só administrador e supervisor veem o botão.
- **Quem recebe:** os contatos dos atendimentos abertos daquela pessoa na conexão escolhida em **Enviar pela conexão** (cada envio usa uma conexão), uma vez cada, mesmo que apareçam em mais de um atendimento. Os filtros e a busca do Quadro valem: só entra o que o Quadro mostra. Atendimento que ainda aguarda a pessoa aceitar não recebe. Grupos não recebem: a prévia da janela diz "N atendimento(s) aberto(s), de N contato(s). Quem aparece em mais de um recebe uma vez. N grupo(s) ficam de fora." (visto na tela em 25/11/2026, WS-30.215.0; as notas não falam dos grupos). Desde 23/11/2026 (WS-30.189.0), a opção do Quadro de mostrar só os atendimentos sem resposta não conta o aviso automático da posição na fila como resposta: quem só recebeu esse aviso continua na lista (`references/docs/recursos/atualizacoes-2026-11-23.md`; o artigo Quadro de atendimentos por Atendente confirma para a Mensagem a todos: o atendimento que só recebeu esse aviso "entra na prévia e no envio"). Desde 22/11/2026, a janela diz quais filtros do Quadro estão valendo (sem filtro, a linha não aparece) e a mensagem chega também nos atendimentos do Chat Externo. Na tela, sem filtro ligado, a linha não apareceu; a chegada ao Chat Externo não foi vista.
- **Campos:** **Enviar pela conexão**, **Mensagem** e **Intervalo entre os envios** (de 15 segundos a 5 minutos). O botão **AGENDAR PARA N CONTATO(S)** confirma; **CANCELAR** fecha.
- **Variáveis:** `{{name}}` e `{{firstName}}`. A janela diz: `Para o nome de cada contato, escreva no texto: {{name}} · {{firstName}}`. Outras variáveis nesse campo: **não documentado**.
- **Como sai:** cada contato vira um agendamento, um depois do outro, começando em 1 minuto. Aparecem no menu **Agendamentos**, onde **Excluir** cancela cada um.
- **Na conexão oficial:** a nota e o artigo Quadro de atendimentos por Atendente não dizem se a janela pede template. O artigo da chamada pela API diz que, "na API Oficial do WhatsApp, no lugar do `body` vai o `template`", de um template aprovado, com as variáveis em `templateVariables` (`references/docs/api/api-enviar-mensagem-a-todos-os-atendimentos-de-um-atendente.md`). Como o envio vira agendamento, e agendamento na oficial só sai com template (acima), avise a pessoa e peça um teste com um atendimento antes de mandar para todos.
- Anexo, data e hora escolhidas e repetição nessa janela: **não documentado**.

**Limites e avisos**

- A recorrência segue a data inicial: para cobrar todo dia 05, a **Data e Horário do Envio** inicial tem de ser um dia 05.
- Fuso horário: o **Fuso horário da empresa**, em **Configurações › Opções › Geral**, seção **Empresa e região**, vale para agendamentos, campanhas e expediente. Sem escolha, o sistema usa o horário de Brasília; mudar o fuso muda a hora dos agendamentos. Ajuste antes de programar envios (`references/docs/recursos/gerenciamento-de-expediente-em-configuracoes.md`; o horário de Brasília, em `references/docs/recursos/aba-horarios-em-setores-e-chatbot.md`; a mudança de hora dos agendamentos, em `references/docs/recursos/empresa-e-regiao-em-configuracoes.md`).
- Na oficial, o template agendado é cobrado conforme a categoria (seção 9); a dúvida comum do artigo Adicionar Agendamento sobre Utilidade com a janela aberta traz a regra anterior (seção 10).
- Agendamento enviado não pode ser editado; crie outro.
- Excluir um agendamento recorrente pendente cancela todos os envios futuros do ciclo, sem volta.
- Cancele com antecedência: pouco antes da hora marcada o status passa de **Pendente** para **Agendada** e a mensagem é enviada em seguida. O artigo Excluir Agendamento diz "às vezes antes do minuto marcado"; pela nota de 09/12/2026 (WS-30.440.0), ela sai "no minuto marcado, nunca antes" (seção 10). Depois de enviada, excluir o agendamento não tira a mensagem da conversa.
- Status na lista: **Pendente**, **Agendada**, **Enviada**, **Erro**. No menu **Agendamentos**, **HISTÓRICO** separa as mensagens nos filtros **TODOS**, **ENVIADAS**, **AGENDADAS**, **PENDENTES**, **COM ERRO** e **NÃO ENVIADAS**, cada uma com quem a criou (trilha Deixe uma Mensagem Pronta para Enviar Depois).
- Fica com **Erro**, em vez de parecer enviado, o agendamento que não tem como chegar pelo canal escolhido, como uma conexão de WhatsApp para um contato do Messenger (nota de 04/12/2026, WS-30.361.0).
- Contato na **Blacklist** com bloqueio que inclui as mensagens agendadas (**Bloqueio total**, **Só disparos** ou **Personalizado** com esse item: seção 9): a mensagem não é enviada e vai para **NÃO ENVIADAS**, com o motivo na linha, e não para **COM ERRO** (trilha Deixe uma Mensagem Pronta para Enviar Depois; nota de 09/12/2026, WS-30.440.0). O motivo aparece como *"Não enviado – blacklist (só disparos)"* (nota de 07/12/2026, WS-30.399.0), e quem escolhe esse contato num agendamento lê *"Este contato não recebe mensagens agendadas (blacklist)."* (nota de 08/12/2026, WS-30.425.0). Os artigos da Blacklist ainda falam em erro, com o motivo *Número na Blacklist* (seção 10).
- Tamanho máximo do texto: **não documentado**.

**Artigos:** [Adicionar Agendamento](https://clihelper.chatmasterveloz.com/docs/adicionar-agendamento) (`references/docs/recursos/adicionar-agendamento.md`), [Editar Agendamento](https://clihelper.chatmasterveloz.com/docs/editar-agendamento) (`references/docs/recursos/editar-agendamento.md`), [Excluir Agendamento](https://clihelper.chatmasterveloz.com/docs/excluir-agendamento) (`references/docs/recursos/excluir-agendamento.md`), [Visão Geral Agendamentos](https://clihelper.chatmasterveloz.com/docs/visao-geral-agendamentos) (`references/docs/recursos/visao-geral-agendamentos.md`), [Agendamentos](https://clihelper.chatmasterveloz.com/docs/agendamentos) (`references/docs/recursos/agendamentos.md`), [Gerenciamento de Expediente em Configurações](https://clihelper.chatmasterveloz.com/docs/gerenciamento-de-expediente-em-configuracoes) (`references/docs/recursos/gerenciamento-de-expediente-em-configuracoes.md`), [Deixe uma Mensagem Pronta para Enviar Depois](https://clihelper.chatmasterveloz.com/docs/deixe-uma-mensagem-pronta-para-enviar-depois) (`references/docs/trilhas/deixe-uma-mensagem-pronta-para-enviar-depois.md`), [Blacklist](https://clihelper.chatmasterveloz.com/docs/blacklist) (`references/docs/recursos/blacklist.md`), [Atualizações 04/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-04) (`references/docs/recursos/atualizacoes-2026-12-04.md`), [Atualizações 21/11/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-21) (`references/docs/recursos/atualizacoes-2026-11-21.md`), [Atualizações 22/11/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-22) (`references/docs/recursos/atualizacoes-2026-11-22.md`), [Atualizações 23/11/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-23) (`references/docs/recursos/atualizacoes-2026-11-23.md`), [Quadro de atendimentos por Atendente](https://clihelper.chatmasterveloz.com/docs/quadro-de-atendimentos-por-atendente) (`references/docs/recursos/quadro-de-atendimentos-por-atendente.md`), [Board de Oportunidades](https://clihelper.chatmasterveloz.com/docs/board-de-oportunidades) (`references/docs/recursos/board-de-oportunidades.md`), [Atualizações 01/11/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-01) (`references/docs/recursos/atualizacoes-2026-11-01.md`), [API Enviar Mensagem a Todos os Atendimentos de um Atendente](https://clihelper.chatmasterveloz.com/docs/api-enviar-mensagem-a-todos-os-atendimentos-de-um-atendente) (`references/docs/api/api-enviar-mensagem-a-todos-os-atendimentos-de-um-atendente.md`), [Aba Geral em Setores & Chatbot](https://clihelper.chatmasterveloz.com/docs/aba-geral-em-setores-e-chatbot) (`references/docs/recursos/aba-geral-em-setores-e-chatbot.md`), [Aba Horários em Setores & Chatbot](https://clihelper.chatmasterveloz.com/docs/aba-horarios-em-setores-e-chatbot) (`references/docs/recursos/aba-horarios-em-setores-e-chatbot.md`), [Empresa e região em Configurações](https://clihelper.chatmasterveloz.com/docs/empresa-e-regiao-em-configuracoes) (`references/docs/recursos/empresa-e-regiao-em-configuracoes.md`), [Atualizações 07/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-07) (`references/docs/recursos/atualizacoes-2026-12-07.md`), [Atualizações 08/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-08) (`references/docs/recursos/atualizacoes-2026-12-08.md`), [Atualizações 09/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-09) (`references/docs/recursos/atualizacoes-2026-12-09.md`), [Atualizações 10/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-10) (`references/docs/recursos/atualizacoes-2026-12-10.md`).

---

## 6. Mensagem de aniversário

Um texto único, enviado sozinho no dia do aniversário do contato, sempre às 10 horas da manhã, no fuso horário da empresa.

**Onde se cadastra:** menu **Configurações › Opções › Automação**, seção **Mensagens automáticas**, campo **Mensagem de Aniversário (enviada todos os dias às 10 horas, no fuso da empresa)**. Os dois artigos dão o mesmo caminho.

**O que precisa estar pronto**

| Onde | O quê |
|---|---|
| **Contatos › editar o contato**, campo **Aniversário** | **Dia** e **Mês**; o **Ano** é opcional. Data escrita em anotações não vale. |
| **Conexões › Editar › Geral** | Uma conexão marcada como **Padrão**: é ela que envia. Sem conexão padrão, o disparo falha. |
| Campo **Mensagem de Aniversário** | O texto. Vazio, nada é enviado. |

**Variáveis:** **não documentado** nos dois artigos.

**Limites e avisos**

- O horário (10h) não pode ser mudado. Ele segue o **Fuso horário da empresa**, no menu **Configurações › Opções › Geral**, seção **Empresa e região**.
- Na API Oficial, o disparo obedece à janela de 24 horas: com a janela fechada, a mensagem de texto comum é bloqueada pelo WhatsApp. Os artigos não descrevem uso de template nesse campo.
- Alternativa documentada para alcançar aniversariantes: lista **Por Aniversário** (contatos que fazem aniversário no mês escolhido) em **Campanhas › Criar Listas**, usada numa campanha. Felicitação de aniversário, como template, é categoria Marketing (`references/docs/recursos/mensagem-template.md`).
- Erro comum do artigo: escrever só "Feliz aniversário", sem chamada para ação (um link, um mimo ou uma pergunta).
- Contato na **Blacklist** em **Só disparos** (ou em **Personalizado**, com **Automações que iniciam conversa (ex.: aniversário)** marcado) não recebe a mensagem de aniversário (seção 9).

**Artigos:** [Mensagem de Aniversário](https://clihelper.chatmasterveloz.com/docs/mensagem-de-aniversario) (`references/docs/recursos/mensagem-de-aniversario.md`), [Mensagens automáticas em Configurações](https://clihelper.chatmasterveloz.com/docs/mensagens-automaticas-em-configuracoes) (`references/docs/recursos/mensagens-automaticas-em-configuracoes.md`), [Fontes de Contatos para Campanhas](https://clihelper.chatmasterveloz.com/docs/fontes-de-contatos-para-campanhas) (`references/docs/recursos/fontes-de-contatos-para-campanhas.md`), [Mensagem Template](https://clihelper.chatmasterveloz.com/docs/mensagem-template) (`references/docs/recursos/mensagem-template.md`).

---

## 7. Mensagens do Setor

**Onde se cadastra:** menu **Setores & Chatbot** › editar o Setor › aba **Mensagens** › **Salvar**.

**Campos**

| Campo | O que é | Variáveis |
|---|---|---|
| **Mensagem de saudação** | O que o cliente recebe ao chegar no Setor (a Conexão aponta só para ele, ou ele escolheu no menu). Com a Conexão de Setor único, só vai com **Mensagem de Saudação para setor único?** em **Sim**. É enviada de novo quando o cliente volta depois de o atendimento ter sido encerrado, salvo com **Enviar a saudação no máximo uma vez por dia para o contato?** em **Sim**: quem já recebeu uma saudação no dia, a do Setor ou a da Conexão, não recebe outra no mesmo dia (pela nota de 11/12/2026, WS-30.477.0, isso passou a valer também no Chat Externo). Quem escreve de novo enquanto aguarda, antes de alguém assumir, não recebe a saudação outra vez. As duas opções ficam em **Configurações › Opções › Automação**, seção **Bot e FlowBuilder Nativo** (`references/docs/recursos/bot-e-flowbuilder-em-configuracoes.md`). | `{{name}}` confirmado no artigo |
| **Mensagem de fora de expediente** | O que o cliente recebe ao escrever com o Setor fechado. Vazia, vale a mensagem de fora do expediente da Conexão por onde ele escreveu; com as duas escritas, vale a do Setor. O campo só aparece com o expediente por Setor ligado: **Configurações › Opções › Geral**, **Gerenciamento de Expediente** em **Gerenciamento Por Setor**. Os horários ficam na aba **Horários** do Setor. A trilha orienta a dizer quando a equipe volta e o que o cliente pode adiantar, com o exemplo *"Olá, {{name}}! Nosso atendimento é de segunda a sexta, das 8h às 18h. Deixe a sua mensagem que respondemos assim que abrirmos."* | `{{name}}`, na trilha Avise Quem Escreve Fora do Horário ("aceita as variáveis das Respostas Rápidas"); o artigo do campo não diz |
| **Despedida ao encerrar** e **Mensagem de despedida do setor** | A regra da despedida nos atendimentos do Setor e o texto dela. A do Setor vale quando o atendente não tem a dele; sem nenhuma, vai a **Mensagem de conclusão** da Conexão (seção 8). | **não documentado** |
| **Palavras-Chave e Gatilhos** | Palavras separadas por vírgula, como `boleto,fatura`. Na Conexão com o menu de Setores, quem escreve uma delas (na primeira mensagem ou no lugar de escolher uma opção) vai direto para o Setor e recebe a saudação dele. Vale no meio da frase, sem diferença de maiúsculas, minúsculas e acento. | Não se aplica |

**Limites e avisos**

- Saudação vazia não impede o Setor de funcionar, mas o cliente não recebe retorno nenhum.
- Uma boa saudação, segundo o artigo: diz onde a pessoa chegou, avisa que alguém vai atender e, se for o caso, informa o horário. "Duas ou três linhas bastam."
- Não prometa o que o Setor não cumpre ("responderemos em instantes" num Setor que só atende à tarde).
- A saudação do Setor e a da Conexão são textos diferentes e **somam**: com as duas preenchidas, o cliente recebe as duas (`references/docs/recursos/adicionar-whatsapp-qrcode.md`, `references/docs/recursos/adicionar-whatsapp-oficial.md`).
- O que acontece fora do horário depende de **Abrir Atendimentos Fora do Expediente?** em **Configurações › Opções › Geral**, seção **Gerenciamento de Expediente**: em **Sim**, a conversa entra no Setor e o cliente recebe a mensagem de fora de expediente e a saudação; em **Não**, recebe só a de fora de expediente e o atendimento é encerrado (`references/docs/recursos/aba-horarios-em-setores-e-chatbot.md`). Isso muda o que o texto pode prometer.
- Setor fechado sem nenhuma mensagem de fora de expediente, nem a dele nem a da Conexão: o cliente não recebe nada, nem a posição na fila, e o atendimento segue só **Abrir Atendimentos Fora do Expediente?**. Em **Não**, é encerrado na hora, sem entrar no Setor e sem mensagem nenhuma ("para o cliente a empresa simplesmente não respondeu"); em **Sim**, fica em **Aguardando** no Setor (Aba Mensagens em Setores & Chatbot; nota de 06/12/2026, WS-30.390.0). A trilha pede ao menos uma das duas: a da Conexão serve a todos os Setores que chegam por ela; a do Setor, quando ele tem um horário ou um recado próprio.
- No **Recesso da empresa**, a **Mensagem do recesso** vai logo na primeira mensagem do cliente, uma vez por recesso; o que vem depois, inclusive se as mensagens do Setor também saem, depende do campo **Depois da mensagem** (seção 8).
- Tamanho máximo: **não documentado**.

**Artigos:** [Aba Mensagens em Setores & Chatbot](https://clihelper.chatmasterveloz.com/docs/aba-mensagens-em-setores-e-chatbot) (`references/docs/recursos/aba-mensagens-em-setores-e-chatbot.md`), [Avise Quem Escreve Fora do Horário](https://clihelper.chatmasterveloz.com/docs/avise-quem-escreve-fora-do-horario) (`references/docs/trilhas/avise-quem-escreve-fora-do-horario.md`), [Bot e FlowBuilder Nativo em Configurações](https://clihelper.chatmasterveloz.com/docs/bot-e-flowbuilder-em-configuracoes) (`references/docs/recursos/bot-e-flowbuilder-em-configuracoes.md`), [Atualizações 06/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-06) (`references/docs/recursos/atualizacoes-2026-12-06.md`), [Atualizações 11/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-11) (`references/docs/recursos/atualizacoes-2026-12-11.md`).

---

## 8. Complementares: mensagens da Conexão, do atendente e da empresa

Campos de mensagem automática que ficam fora do Setor: na Conexão, no cadastro e no Perfil do atendente e em **Configurações**.

| Mensagem | Onde se cadastra | Regras do artigo | Artigo |
|---|---|---|---|
| **Mensagem de saudação** da Conexão | **Conexões › editar a Conexão › aba Mensagens** | Quando a conversa começa. Com dois ou mais Setores marcados na Conexão ela é obrigatória e abre o menu: o sistema acrescenta sozinho uma linha por Setor, no formato "1 - Suporte" (com **Tipo Chatbot** em **Texto**; conforme o canal, as opções podem aparecer como botões). Quem responde algo que não é uma das opções recebe o menu de novo, conforme **Repetições do Bot**: com **Enviar a saudação no máximo uma vez por dia para o contato?** em **Sim**, só as opções, sem a saudação; em **Não**, a saudação volta junto com as opções a cada resposta fora delas (Bot e FlowBuilder Nativo em Configurações; nota de 12/12/2026, WS-30.488.0). Por isso, em **Não**, escreva uma saudação curta, ou sugira a opção em **Sim** (dedução desta skill). Saudação uma vez por dia: seção 7. | `references/docs/recursos/chatbot-e-menu-de-setores-na-conexao.md`, `references/docs/recursos/adicionar-whatsapp-qrcode.md`, `references/docs/recursos/bot-e-flowbuilder-em-configuracoes.md`, `references/docs/recursos/atualizacoes-2026-12-12.md` |
| **Mensagem de conclusão** | **Conexões › editar a conexão › aba Mensagens**, campo **Mensagem de conclusão** | A despedida base, enviada quando o atendente escolhe **Encerrar com despedida** na janela de encerrar (ou **Encerrar com avaliação**, que envia a despedida e, em seguida, a avaliação) e nem ele nem o Setor têm texto próprio. Deve ser uma afirmação final, sem pergunta: se o cliente responder, abre um ticket novo. Na API Oficial, quando a Meta recusa a despedida ou a avaliação de um atendimento já encerrado, a plataforma envia de novo sozinha, até 2 vezes (em 2 e 15 minutos), com **Reenvio automático da despedida e da avaliação recusadas** habilitado em **Configurações › Opções › Automação**. Não saem despedida nem avaliação: ao encerrar vários atendimentos de uma vez no **Quadro de atendimentos** (só na nota de 07/12/2026, WS-30.399.0); e ao encerrar, por qualquer opção, o atendimento de um número na **Blacklist** em **Bloqueio total** (Encerrar Ticket; nota de 10/12/2026, WS-30.465.0). | `references/docs/recursos/mensagem-de-encerramento.md`, `references/docs/recursos/mensagens-automaticas-em-configuracoes.md`, `references/docs/recursos/encerrar-ticket.md`, `references/docs/recursos/atualizacoes-2026-12-07.md`, `references/docs/recursos/atualizacoes-2026-12-10.md` |
| **Mensagem de Despedida** do atendente | **Equipe › editar o usuário › aba Geral**, campo **Mensagem de Despedida** | Tem prioridade sobre a do Setor e a da Conexão, mas só funciona se a da Conexão também estiver preenchida. Se a despedida é obrigatória, opcional ou desligada, decide o campo **Despedida ao encerrar** do atendente, do Setor e da Conexão de WhatsApp e, por último, **Despedida obrigatória ao encerrar?** em **Configurações › Opções › Atendimento**. Obrigatória, o botão de encerrar sem despedida some; os artigos dão dois nomes a ele: **Encerrar sem despedida** (Mensagem de Encerramento, Avaliações) e **Resolver sem Mensagem de Encerramento** (Aba Mensagens em Setores & Chatbot). | `references/docs/recursos/mensagem-de-encerramento.md`, `references/docs/recursos/avaliacoes.md`, `references/docs/recursos/aba-mensagens-em-setores-e-chatbot.md` |
| **Mensagem de Ausência** | Menu **Minha conta › Perfil**, no canto direito da barra de cima › campo **Mensagem de Ausência** › **SALVAR**; ou, no cadastro da pessoa, **Equipe › editar o usuário › aba Geral**; depois, status **Ausente** | Só dispara nos tickets em que o usuário já é o atendente, e a cada nova mensagem do cliente enquanto o status estiver Ausente. Com o status em **Offline**, não é enviada. Diga quando volta. A trilha confirma `{{name}}` ("aceita as variáveis das Respostas Rápidas"). Sobre o **Telefone** do cadastro e a Inatividade, a trilha e a nota de 05/12/2026 (WS-30.383.0) divergem: pela nota, é enviada mesmo sem **Telefone** e não conta mais para a Inatividade (seção 10). A janela do Perfil não traz texto de ajuda nesse campo (visto na tela em 06/12/2026, versão WS-30.388.0): só um teste de envio decide. Com **Passar para Offline quem fica sem ação** ligado pela empresa, o atendente Ausente que fica o tempo escolhido sem ação passa para **Offline**, a ausência deixa de ser enviada e, na próxima ação, ele volta como **Online**, não como Ausente (Status do Perfil). Para férias, licença ou folga, o artigo indica o **Férias / afastamento** (linha **Atendente afastado**, abaixo). | `references/docs/recursos/mensagem-de-ausencia.md`, `references/docs/trilhas/responda-por-quem-saiu-um-instante.md`, `references/docs/recursos/atualizacoes-2026-12-05.md`, `references/docs/recursos/status-do-perfil.md` |
| **Mensagem de fora de expediente** da Conexão | **Conexões › editar a Conexão › aba Mensagens** | Enviada quando o cliente escreve com o Setor fechado e o Setor não tem a mensagem dele; quando o Setor tem, vale a do Setor. A Conexão não tem horário próprio: vale o de cada Setor, e a mensagem só dispara com **Gerenciamento Por Setor** ligado (**Configurações › Opções › Geral**, **Gerenciamento de Expediente**). Sem esta e sem a do Setor: seção 7. | `references/docs/recursos/adicionar-whatsapp-qrcode.md`, `references/docs/recursos/adicionar-whatsapp-oficial.md` |
| **Mensagem de avaliação** da Conexão | **Conexões › editar a Conexão › aba Mensagens**, campo **Mensagem de avaliação** (no artigo Avaliações, **Mensagem de Avaliação**) | Os artigos descrevem de dois jeitos: no artigo Avaliações é a mensagem de pós-avaliação, enviada depois que o cliente escolhe a nota, quando a opção dessa nota está em **Nenhum** no campo **Fluxo após esta nota** (nota com fluxo começa o fluxo e não envia a mensagem); no artigo da Conexão é "o convite para o cliente avaliar o atendimento". A pergunta e as opções da pesquisa ficam no menu **Avaliações** (campo **Mensagem de Avaliação** da avaliação, mais **Opções de Avaliação**). Avise da divergência e sugira um teste. | `references/docs/recursos/avaliacoes.md`, `references/docs/recursos/adicionar-whatsapp-qrcode.md` |
| **Mensagem Saída Forçada** | **Configurações › Opções › Automação**, seção **Mensagens automáticas** | Enviada quando o atendimento é encerrado pelo sistema, não pelo atendente. | `references/docs/recursos/mensagens-automaticas-em-configuracoes.md` |
| **Mensagem de Encaminhamento** | Mesma seção | Enviada ao cliente quando a conversa é encaminhada a um atendente (por exemplo, pelo rodízio). Vale para toda a empresa. Aceita `{{ms}}` (saudação do horário) e `{{name}}`, com o exemplo `{{ms}} *{{name}}*, em alguns instantes um atendente irá prosseguir com seu atendimento.` Desde 26/11/2026 (WS-30.225.0), logo abaixo fica o campo **Conexões que enviam a mensagem de encaminhamento**: marcam-se só as conexões em que o cliente deve receber a mensagem quando o atendimento é movido; sem nenhuma marcada, o campo mostra **Todas as conexões** e a mensagem vale para todas. É também o que recebe o cliente que parou no menu ou num bloco do fluxo e foi levado a um Setor pelo **Mover Após** da Conexão; a trilha diz que ela "aceita as variáveis das Respostas Rápidas, como `{{name}}`", e orienta a não prometer prazo, porque o mesmo texto vai para quem é levado de madrugada. | `references/docs/recursos/mensagens-automaticas-em-configuracoes.md`, `references/docs/recursos/atualizacoes-2026-11-26.md`, `references/docs/trilhas/leve-ao-setor-quem-parou-no-menu.md` |
| **Mensagem de Notificação Externa** | Mesma seção | Não vai ao cliente: é o aviso que o atendente recebe no WhatsApp quando um atendimento chega ao Setor que tem **Notificar Operador no WhatsApp** ligado; vai para o telefone do usuário, no menu **Equipe**. Exemplo do artigo: *"Existe atendimento aguardando sua atenção na plataforma."* Desde as notas de 27/11 (WS-30.236.0) e 29/11/2026 (WS-30.289.0): logo abaixo do campo, **Variáveis disponíveis** traz as mesmas variáveis das Respostas Rápidas, como **Primeiro Nome**, **Protocolo**, **Setor** e **Conexão** (clique, e ela entra no ponto do cursor); com **Incluir um resumo do atendimento feito pela IA** ligado, o resumo entra no lugar da variável **Resumo do atendimento (IA)**, que só aparece aqui (na nota de 29/11, `{{resumo}}`), ou, sem ela, no fim do aviso, depois de uma linha em branco, sob *Resumo do atendimento (IA):*, e usa o provedor de IA da empresa; e o aviso vale para os atendimentos de todos os canais (os do WhatsApp avisam pela própria Conexão; os dos outros canais, pela conexão de avisos do perfil do usuário, pela Conexão padrão do usuário ou pela Conexão padrão da empresa). O código `{{resumo}}` só está na nota de 29/11, não no artigo do campo nem no artigo Mustaches: oriente a clicar na variável. Exemplo da trilha: *"Cliente {{name}} esperando no Setor {{queue}}."* O aviso sai quando a conversa chega ao Setor e fica em **Aguardando**: o cliente que escolheu o Setor no menu, o que entrou pela Conexão de Setor único, a conversa que um colega transferiu e o cliente que parou no menu e foi levado pelo **Mover Após** da Conexão (este último voltou a ser avisado pela nota de 06/12/2026, WS-30.390.0); e também quando o rodízio entrega a conversa (Aba Geral em Setores & Chatbot; trilha Saiba na Hora que Chegou Cliente). | `references/docs/recursos/mensagens-automaticas-em-configuracoes.md`, `references/docs/recursos/atualizacoes-2026-11-27.md`, `references/docs/recursos/atualizacoes-2026-11-29.md`, `references/docs/trilhas/saiba-na-hora-que-chegou-cliente.md`, `references/docs/recursos/aba-geral-em-setores-e-chatbot.md`, `references/docs/recursos/atualizacoes-2026-12-06.md` |
| **Mensagem de encerramento após inatividade** (em alguns canais, **Mensagem de despedida**) | **Conexões › editar a Conexão › aba Mensagens** | Aviso enviado quando a plataforma fecha a conversa por falta de resposta, pela **Inatividade** da Conexão; é também a despedida da **Inatividade Sem Setor**, de quem parou no menu. O tempo conta da última mensagem da empresa: se o cliente escreveu por último, ou a conversa espera em **Aguardando**, o atendimento não é encerrado. `{{name}}` confirmado na trilha, com o exemplo *"{{name}}, como não tivemos mais retorno, estamos encerrando este atendimento. Se precisar, é só chamar de novo por aqui."* | `references/docs/recursos/adicionar-whatsapp-qrcode.md`, `references/docs/trilhas/encerre-com-despedida-quem-parou-de-responder.md`, `references/docs/trilhas/leve-ao-setor-quem-parou-no-menu.md` |
| **Atendente afastado** › **Responder o cliente** (campo **Texto ao cliente**) | **Configurações › Opções › Automação**, seção **Atendente afastado** › ligar **Responder o cliente** › **Texto ao cliente** › **SALVAR** (*"Atendente afastado salvo."*). O período da pessoa é marcado no menu **Férias e afastamentos** (botão **FÉRIAS / AFASTAMENTO**) ou no guarda-sol do card dela no menu **Equipe**; em **Ajustes deste afastamento (opcional)**, o campo **Resposta ao cliente** troca o texto só naquele período e só para aquela pessoa | Desde 07/12/2026 (WS-30.399.0). Vai quando o cliente escreve num atendimento que está com a pessoa de férias, licença, folga ou afastada, em **Atendendo** ou em **Aguardando**: uma vez por protocolo em cada afastamento (várias mensagens seguidas recebem uma resposta só). Desde a nota de 15/12/2026 (WS-30.517.0), os ajustes do afastamento valem mesmo com a ação desligada na seção (*"Preenchido, vale para esta pessoa mesmo com a opção desligada nas Opções; em branco, vale o padrão da empresa."*): com a **Resposta ao cliente** preenchida, o cliente recebe essa resposta mesmo com **Responder o cliente** desligado; com o **Setor de destino** do afastamento, o atendimento vai para o **Aguardando** desse Setor, sem atendente, mesmo com **Transferir para um setor** desligado. Sem **Transferir para um setor (Aguardando, sem atendente)** ligado e sem **Setor de destino** no afastamento, o atendimento continua com quem está fora: não escreva que "outro atendente já vai responder" (é o erro comum do artigo). **Transferir os abertos agora**, do afastamento, não envia nada ao cliente. Variáveis da linha **Variáveis nos textos**: `{{nome}}` (o nome do cliente, ou *Visitante* sem nome), `{{atendente}}` (quem está afastado), `{{volta}}` (a data e a hora da volta, como *07/12 às 12:40*) e `{{setor}}` (o **Setor de destino**; sem transferência nem **Setor de destino** no afastamento, o que ela vira não está documentado). Texto apagado volta ao texto original da plataforma ao salvar; esse texto e o tamanho máximo: **não documentado**. A **Nota interna no atendimento** (**Texto da nota**) só a equipe lê. Diferença para a **Mensagem de Ausência**: esta é para saída curta, depende do status **Ausente** e responde a cada mensagem; o afastamento tem data de volta, responde uma vez por protocolo e pode passar o cliente a outra pessoa. | `references/docs/recursos/atendente-afastado-em-configuracoes.md`, `references/docs/recursos/ferias-e-afastamento-de-atendente.md`, `references/docs/recursos/atualizacoes-2026-12-07.md`, `references/docs/recursos/atualizacoes-2026-12-15.md` |
| **Mensagem do recesso** | **Configurações › Opções › Geral**, seção **Recesso da empresa** (só o administrador vê) › **Empresa em recesso** › **Início do recesso** (vazio: começa ao salvar), **Dia da volta** (obrigatório: o primeiro dia de atendimento normal), **Mensagem do recesso**, **Depois da mensagem** › **SALVAR** (*"Recesso salvo."*) | Desde 08/12/2026 (WS-30.425.0). Para férias coletivas, fim de ano e feriado prolongado. Obrigatória, até 2.000 caracteres. Vai uma vez por recesso, logo na primeira mensagem do cliente, e fica na conversa como mensagem enviada. Vale para a empresa inteira (não se escolhe Conexão) e desliga sozinho no **Dia da volta**. Quem já estava em atendimento só recebe com **Mandar também para os atendimentos em aberto quando o cliente mandar nova mensagem** ligada, e continua com o mesmo atendente. **Depois da mensagem**: **Deixar o cliente seguir o fluxo normal** (depois dela vem "o que a Conexão e o Setor já enviam", como a saudação e o menu: recomendação desta skill, não repita no recesso o que eles dizem), **Não acionar o chatbot e levar para um setor** (o cliente recebe só a mensagem do recesso e fica em **Aguardando** no Setor escolhido) ou **Encerrar o atendimento** (não prometa que a mensagem ficou registrada). Variáveis: `{{nome}}` (o nome do contato; sem nome, some junto com a vírgula antes: *"Olá, {{nome}}!"* chega como *"Olá!"*), `{{volta}}` (o dia da volta, como *10/12/2026*) e `{{inicio}}` (o primeiro dia; em branco com o **Início do recesso** vazio). Mustaches (`{{name}}`, `{{ms}}`…): **não documentado**. | `references/docs/recursos/recesso-da-empresa-em-configuracoes.md`, `references/docs/recursos/atualizacoes-2026-12-08.md` |
| **Texto da autorização (opcional)** da gravação e **Mensagem de Recusa de Chamada** | **Configurações › Opções › Chamadas** (a gravação das chamadas da plataforma, se disponível no plano) | **Texto da autorização**: o que o cliente lê na página de entrada da videochamada antes de responder **Autorizo a gravação** ou **Não autorizo**. Em branco, vale o texto da plataforma, no idioma do cliente (pela nota de 11/12/2026, WS-30.477.0, *"Esta chamada pode ser gravada. Você autoriza a gravação da sua imagem e da sua voz?"*); preenchido, o cliente lê só o da empresa, e o convidado do palco de uma live do **Live Shopping** lê o mesmo texto antes de marcar a caixa **Autorizo a gravação e a transmissão** (Chamadas em Configurações; Convidados no Palco em Live Shopping). Como um texto só serve aos dois, escreva-o de modo que funcione com os botões do cliente e com a caixa do convidado e, se a empresa faz lives com convidados, que fale também da transmissão (dedução desta skill). **Pedir a autorização do cliente antes de gravar** vem em **Sim, pedir a autorização** (nota de 11/12/2026). **Mensagem de Recusa de Chamada**: o texto que o cliente recebe quando a ligação é recusada (**Aceitar Chamada** em **Não Aceitar**); sem ele, o cliente só vê a chamada cair. Variáveis e tamanho máximo dos dois: **não documentado**. | `references/docs/recursos/chamadas-em-configuracoes.md`, `references/docs/recursos/convidados-no-palco-em-live-shopping.md`, `references/docs/recursos/atualizacoes-2026-12-11.md` |
| **Observação (nota interna)** da transferência | Janela **Transferir Ticket** | Não vai ao cliente: entra na conversa como nota interna, *"Nota de transferência"*, com o Setor e o atendente que recebem; até 1000 caracteres, opcional (só na nota de 11/12/2026, WS-30.477.0). Para avisar o cliente da troca, é outra mensagem. | `references/docs/recursos/atualizacoes-2026-12-11.md` |

Variáveis nesses campos: **não documentado** no artigo de cada campo, salvo a **Mensagem de Encaminhamento** (ver seção 0), a **Mensagem de Notificação Externa**, o **Atendente afastado** e a **Mensagem do recesso** (linhas deles, acima); as trilhas confirmam `{{name}}` na **Mensagem de Ausência** e na de encerramento após inatividade (linhas delas, acima). As variáveis do afastamento e do recesso só valem no campo delas, e as duas têm um `{{nome}}` que não é o do e-mail; o mesmo vale para a mensagem do **Live Shopping** e o convite da **Lista de Convidados**, abaixo.

### Respostas automáticas das Automações do Instagram

O que a conta do Instagram responde sozinha a quem comenta um post, manda uma palavra no Direct ou responde a um story. Montar a automação (passos **Quando**, **Faça** e **Ajustes**) é da `cmv-ajuda`; aqui fica o que se escreve no passo **Faça** (menu **Automações do Instagram** › **NOVA AUTOMAÇÃO**; só administrador e supervisor gerenciam).

| Campo | O que o artigo diz |
|---|---|
| **Responder no comentário (público)** › **Respostas escritas** › **Respostas** | Só no modelo **Comentário no post**. "Uma por linha. A cada vez, uma é sorteada, para não repetir o mesmo texto." Entregue várias versões, uma por linha. |
| **Resposta pela IA**, o outro jeito de **Responder no comentário (público)** | A IA escreve a resposta de cada comentário. Em **Como a IA deve responder** vão o tom de voz, o que dizer e o que evitar (é instrução para a IA: skill `cmv-agente-ia`); em **Respostas de reserva (opcional)**, "Uma por linha. Se a IA não responder, vai uma destas, sorteada." |
| **Enviar um Direct** | **Texto do Direct**, **Imagem (link https, opcional)** e **Tipo de botão**: **Link (abre um site)** ou **Respostas rápidas**. No comentário, "o Direct vai como resposta privada: o texto com o botão clicável (a imagem não vai). Se a Meta recusar o botão, vai o link no fim do texto." Direct ligado sem texto: *"Escreva o Direct (ou informe uma imagem)."* |
| **Link (abre um site)** | Até 3 botões, cada um com o **Texto do botão** (até 20 caracteres) e o **Link do botão**, que começa com `https://`. "O botão chega clicável no Direct, sem o link aparecer no texto." |
| **Respostas rápidas** | Até 13 opções que a pessoa escolhe com um toque. Cada uma tem o **Texto do botão** (até 20 caracteres), o **Identificador (payload)**, **Responder com (opcional)**, **Iniciar o fluxo**, **Enviar para o setor** e **Etiquetas**: cada opção leva a um caminho (uma mensagem, um fluxo, um Setor ou etiquetas). Aparecem no app do Instagram; no computador, a pessoa pode escrever a opção, e quem escreve o texto do botão em vez de tocar também conta. |
| **Convite na resposta privada** | Aparece no comentário, com **Respostas rápidas**: "No comentário, a resposta privada não leva botões: vai este convite, e as opções aparecem quando a pessoa responder o Direct." |
| **Exigir seguir a conta** › **Pedido para seguir** | O texto que pede para seguir. Quem ainda não segue recebe o pedido com o botão "Já segui", e o Direct (a recompensa) só é enviado depois que o Instagram confirma que a pessoa segue. |

Com **Executar fluxo do FlowBuilder**, a automação começa um fluxo do FlowBuilder Nativo com quem interagiu: o fluxo é da `cmv-flowbuilder`. Variáveis nesses textos e o tamanho máximo das respostas, do Direct e do convite: **não documentado** (as variáveis `%instagram_…%` do artigo são para dentro do fluxo). Escreva sem variável.

**Artigo:** [Automações do Instagram](https://clihelper.chatmasterveloz.com/docs/automacoes-do-instagram) (`references/docs/recursos/automacoes-do-instagram.md`).

### Mensagem do botão de interesse do Live Shopping

Desde 15/12/2026 (WS-30.517.0). O que o cliente recebe no WhatsApp, em segundos, quando aperta o botão de interesse da live: o da aba **Geral** ou o da oferta que está no ar.

**Onde se cadastra:** menu **Live Shopping** › **Nova live**, ou **Editar** na linha da live › aba **WhatsApp** › **Conexão** › **Mensagem** › **Salvar**. O campo **Mensagem** só aparece depois de escolher a **Conexão**.

| Item | O que os artigos dizem |
|---|---|
| **Mensagem** | Até 2.000 caracteres. Vazia, vale a mensagem padrão (o texto dela: **não documentado**). |
| **Conexão** | Só conexões de WhatsApp ativas, por QR Code ou da API Oficial. "Na API Oficial, a conversa começa com um modelo aprovado." Qual modelo, e se e como o texto da **Mensagem** vai junto: **não documentado**. |
| Variáveis | A ajuda do campo lista `{{nome}}`, `{{telefone}}`, `{{email}}`, `{{live}}`, `{{botao}}`, `{{link}}`, `{{produto}}` e `{{codigo}}`. `{{nome}}` vira o nome que a pessoa digitou ao entrar (o campo **Seu nome** é opcional, até 60 caracteres; o que `{{nome}}` vira sem ele: **não documentado**). `{{botao}}` é o **Texto do botão** da aba **Geral** (**Tenho Interesse**, **Mais Informações**, **Eu Quero** ou um texto de até 40 caracteres); com uma oferta da aba **Vendas** no ar (botão também de até 40 caracteres), se ele vira o texto da oferta: **não documentado**. O que `{{telefone}}`, `{{email}}` e `{{live}}` viram o artigo não explica; o que `{{link}}`, `{{produto}}` e `{{codigo}}` viram: **não documentado** (a aba **Vendas** tem os campos **Produto** e **Código do produto** da oferta, mas os artigos não os ligam às variáveis). Mustaches (`{{firstName}}`, `{{ms}}`…): **não documentado**. Use só `{{nome}}`, `{{botao}}` e `{{live}}`, as do exemplo da tela, e peça um teste para as outras. |
| Exemplo da tela | `Olá, {{nome}}! Vimos que você clicou em "{{botao}}" na nossa live "{{live}}". Já vamos te passar todas as informações por aqui.` |
| Na conversa | A mensagem "fica numa conversa fechada do contato que tem o nome e o WhatsApp digitados na entrada". Dedução desta skill: conversa fechada não entra em **Aguardando**; peça no texto que o cliente responda (o produto, a cor, o tamanho), em vez de prometer que alguém vai chamar. |
| Se saiu | Na linha da live, **Participantes**: a coluna **Mensagem** mostra *Enviado*; o **Exportar CSV** traz também o **Motivo do não envio**. |

**O link de pagamento da venda por ordem de pagamento.** Desde 16/12/2026 (WS-30.551.0). Na oferta da aba **Vendas** com **Preço** e **Quantidade disponível**, *"quem toca no botão entra na fila e as primeiras pessoas, até a quantidade, recebem pelo WhatsApp o link de pagamento com o prazo"*. O link é gerado pela conta de pagamento conectada no PDV (Asaas, Mercado Pago, PagSeguro ou PaggPix). O texto da mensagem que leva o link não tem campo descrito: fora do modelo da conexão oficial, não há o que redigir.

| Item | O que os artigos dizem |
|---|---|
| Conexão oficial | *"o link de pagamento só chega com a janela de 24 horas aberta."* Para enviar também a quem ainda não conversou com a empresa, escolhe-se um modelo aprovado em **Modelo do link de pagamento (venda por ordem de pagamento)**, *"com `{{pagamento}}` (o link), `{{preco}}`, `{{prazo}}` e `{{ate}}`"*. O que se redige é esse template (seção 2). |
| Não documentado | Se o texto do modelo leva esses nomes entre chaves ou as numeradas `{{1}}`, `{{2}}` ligadas a eles pela tela (os templates das seções 2 e 4 usam as numeradas); o que `{{preco}}`, `{{prazo}}` e `{{ate}}` viram; em que aba da live fica o campo. Peça um teste com o próprio número no **Modo de teste** da live antes de aprovar o texto. |
| Devolução | Quem pagou depois de a peça ficar com outra pessoa recebe o dinheiro de volta pelo **Devolver o pagamento**; na venda pelo Asaas, *"a pessoa recebe o aviso da devolução pelo WhatsApp"*. O texto desse aviso: **não documentado**. |
| Instagram | A automação de comentário das Automações do Instagram também pode pôr nesta fila quem comenta o código da oferta numa live do Instagram, como *QUERO 12*. O nome da ação, **Vender pela fila da live (código da oferta no comentário)**, e que o link chega pelo Direct estão só na nota de 16/12/2026; o texto do Direct: **não documentado**. |

Depois da live, o bloco **Quem assistiu** da janela **Participantes** cria a lista de campanha com quem assistiu (seção 3). Montar a live (estúdio, ofertas, convidados no palco, moderação) é da `cmv-ajuda`.

**Artigos:** [Aba WhatsApp em Live Shopping](https://clihelper.chatmasterveloz.com/docs/aba-whatsapp-em-live-shopping) (`references/docs/recursos/aba-whatsapp-em-live-shopping.md`), [Aba Geral em Live Shopping](https://clihelper.chatmasterveloz.com/docs/aba-geral-em-live-shopping) (`references/docs/recursos/aba-geral-em-live-shopping.md`), [Aba Vendas em Live Shopping](https://clihelper.chatmasterveloz.com/docs/aba-vendas-em-live-shopping) (`references/docs/recursos/aba-vendas-em-live-shopping.md`), [Página da Live para Quem Assiste](https://clihelper.chatmasterveloz.com/docs/pagina-da-live-para-quem-assiste) (`references/docs/recursos/pagina-da-live-para-quem-assiste.md`), [Participantes e Histórico em Live Shopping](https://clihelper.chatmasterveloz.com/docs/participantes-e-historico-em-live-shopping) (`references/docs/recursos/participantes-e-historico-em-live-shopping.md`), [Venda por Ordem de Pagamento em Live Shopping](https://clihelper.chatmasterveloz.com/docs/venda-por-ordem-de-pagamento-em-live-shopping) (`references/docs/recursos/venda-por-ordem-de-pagamento-em-live-shopping.md`), [Atualizações 15/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-15) (`references/docs/recursos/atualizacoes-2026-12-15.md`), [Atualizações 16/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-16) (`references/docs/recursos/atualizacoes-2026-12-16.md`).

### Convite da Lista de Convidados

Desde 15/12/2026 (WS-30.517.0). O convite de um evento (casamento, festa, evento corporativo) que vai pelo WhatsApp com um link só daquele convidado, para ele responder **Vou**, **Talvez** ou **Não vou**, com os acompanhantes e a restrição alimentar.

**Onde se escreve:** menu **Projetos** › abrir o projeto do evento › bloco **Convidados** › **Mandar os convites**, no topo do bloco (para todos), ou o ícone **Mandar o convite pelo WhatsApp**, na linha do convidado. "As duas janelas têm a caixa da mensagem. Vazia, vai a mensagem padrão." O bloco é de quem abre o projeto: administrador e supervisor em todos, o atendente nos projetos em que está na equipe.

| Item | O que o artigo diz |
|---|---|
| Variáveis | `{{nome}}` (o primeiro nome do convidado), `{{evento}}` (o nome do projeto) e `{{link}}` (o link do convite dele). As duas janelas lembram: *"Use {{nome}}, {{evento}} e {{link}}. Vazio, vai a mensagem padrão. Mandar todos envia para quem ainda não recebeu."* Mustaches: **não documentado**. |
| Exemplo do artigo | `Olá, {{nome}}! Você está convidado(a) para {{evento}}. Confirme a sua presença por aqui: {{link}}` |
| Quem recebe | Só o convidado com **Telefone (WhatsApp)**; sem ele, aparece em *Não saíram*, e o caminho é **Copiar o link do convite** e mandar por outro meio. |
| Reenvio | **Mandar os convites** envia só a quem ainda não recebeu: clicar de novo não reenvia, e não serve de lembrete para todos. Para reenviar a uma pessoa, o ícone **Mandar o convite pelo WhatsApp**, na linha dela: *"Para quem já recebeu, o mesmo ícone envia o convite outra vez."* |
| Na conversa | "A mensagem fica numa conversa do convidado, como enviada pela empresa, sem abrir atendimento." |
| O link | Abre sem login, com o nome da empresa, o primeiro nome do convidado, *"Você está convidado(a) para …"* e a data do evento. |

**Não documentado:** a conexão por onde o convite sai, o modelo aprovado na conexão oficial (com a janela fechada), o tamanho máximo e o texto padrão. Peça um teste com o próprio número, cadastrado como convidado, antes de mandar a todos. Como `{{evento}}` vira o nome do projeto, o nome do projeto precisa estar como o convidado deve ler (dedução desta skill).

O **Roteiro do Evento** do mesmo projeto não envia mensagem: **Gerar o link do roteiro** cria o link de leitura e o copia, para a equipe mandar por outro caminho (`references/docs/recursos/roteiro-do-evento.md`).

**Artigos:** [Lista de Convidados do Projeto](https://clihelper.chatmasterveloz.com/docs/lista-de-convidados-do-projeto) (`references/docs/recursos/lista-de-convidados-do-projeto.md`), [Roteiro do Evento](https://clihelper.chatmasterveloz.com/docs/roteiro-do-evento) (`references/docs/recursos/roteiro-do-evento.md`), [Atualizações 15/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-15) (`references/docs/recursos/atualizacoes-2026-12-15.md`).

### Encaminhar para vários contatos (não é campanha)

Desde 13/12/2026 (WS-30.499.0). No atendimento, o atendente marca uma ou mais mensagens da conversa e as encaminha a vários contatos de uma vez; o artigo apresenta o recurso como "Comunicado para vários clientes".

**Como:** menu **Chats** › abrir a conversa de WhatsApp › menu da mensagem › **Encaminhar** › marcar as mensagens › seta da caixa de mensagem › janela **Encaminhar mensagem** › marcar os contatos (**Seus atendimentos abertos** ou **Buscar outro contato**) › **ENCAMINHAR** (com dois ou mais, **ENCAMINHAR PARA 3 CONTATOS**, por exemplo).

- Vai para um contato por vez (*"Enviando para …"*), só a contatos de WhatsApp, pela conexão de WhatsApp da conversa. Quem não recebe aparece num aviso, como *"Não foi possível encaminhar para Maria."*, e o envio segue para os outros.
- **Assinar:** a chave ao lado do **ENCAMINHAR** vem ligada. Ligada, *"o nome de quem encaminha vai na primeira linha da mensagem, no lugar da assinatura que ela já tinha"*; desligada, a mensagem vai sem assinatura nenhuma. Na conversa de cada contato, a mensagem encaminhada aparece com o nome de quem encaminhou, a data e a hora no rodapé (Encaminhar Mensagem; nota de 15/12/2026, WS-30.517.0). Com **Assinar** ligada, o nome do atendente já abre a mensagem: não é preciso escrever no texto quem envia (dedução desta skill).
- **Não documentado:** limite de contatos, intervalo entre os envios, descadastro, efeito da **Blacklist** e o que acontece na conexão oficial com a janela de 24 horas fechada.
- Dedução desta skill: não é campanha, sem lista, variações, intervalos configuráveis nem **Mensagem de Descadastramento**. Na conexão por QR Code, a mesma mensagem para muitos contatos em sequência é o que os artigos apontam como causa de bloqueio (seção 3; armadilha 19 do `SKILL.md`): para mais que alguns contatos, o caminho é a campanha. O texto encaminhado vai como está, sem variável trocada: escreva sem o nome de um cliente.

**Artigos:** [Encaminhar Mensagem](https://clihelper.chatmasterveloz.com/docs/encaminhar-mensagem) (`references/docs/recursos/encaminhar-mensagem.md`), [Atualizações 13/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-13) (`references/docs/recursos/atualizacoes-2026-12-13.md`), [Atualizações 15/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-15) (`references/docs/recursos/atualizacoes-2026-12-15.md`).

---

## 9. Riscos que valem para vários tipos

| Risco | O que os artigos dizem | Artigo |
|---|---|---|
| Janela de atendimento (oficial) | Abre quando a plataforma recebe mensagem do cliente (ligação recebida também abre), renova a cada mensagem recebida, fecha 24 horas depois da última mensagem do cliente. Responder não renova. Quem chega por anúncio de clique para o WhatsApp, com resposta da empresa dentro das 24 horas, abre uma janela grátis que pode durar até 7 dias: é uma janela de cobrança, e o prazo para mensagem livre continua de 24 horas (Janela de Atendimento; WhatsApp Oficial x Não Oficial e Calculadora da API Oficial também falam em até 7 dias). Fechada, só template. | `references/docs/recursos/janela-de-atendimento.md`, `references/docs/recursos/whatsapp-oficial-x-nao-oficial.md`, `references/docs/recursos/calculadora-meta.md` |
| Mensagem fora da janela | Não é entregue. A opção **Bloquear mensagem comum fora da janela de 24h**, na aba **Geral** da Conexão oficial, só muda o aviso (em português, na conversa). Desde 10/12/2026 (WS-30.465.0), a opção **Permitir abrir ticket sem template**, na mesma aba, traz o **Abrir sem template** ao **Novo Ticket**: o atendimento abre "sem mensagem ao cliente" e a janela não abre; para escrever a ele, continua sendo preciso um template. | `references/docs/recursos/janela-de-atendimento.md`, `references/docs/recursos/adicionar-whatsapp-oficial.md` |
| Cobrança (oficial) | Desde 1º de outubro de 2026 a Meta cobra pelas mensagens que a empresa envia e que são entregues, inclusive texto livre dentro da janela. Franquia de 1.000 mensagens de serviço por número, por mês, sem acumular. Template tem cobrança própria, pela categoria. O que o cliente envia não é cobrado; a janela aberta por anúncio segue gratuita. Quem cobra é a Meta. Atendente, chatbot e IA pagam igual: o que reduz é o número de mensagens. | `references/docs/trilhas/a-cobranca-do-whatsapp-oficial-mudou.md`, `references/docs/recursos/whatsapp-oficial-x-nao-oficial.md`, `references/docs/trilhas/entenda-quando-a-meta-cobra.md` |
| Limitador de Mensagens | Contador da conexão oficial (card da conexão › **Limitador de Mensagens**). Só informa: chegar ao teto não impede nenhum envio. Separa conversa livre, template, celular e híbrida. | `references/docs/recursos/limitador-de-mensagens.md` |
| Bloqueio no canal não oficial | Risco existe desde o primeiro uso, pode ser permanente e sem apelação garantida. | `references/docs/recursos/numero-bloqueado-no-whatsapp.md`, `references/docs/recursos/whatsapp-oficial-x-nao-oficial.md` |
| Bloqueio no canal oficial | "Raro e mais gradual", nas palavras da Central: qualidade baixa por denúncias, template com conteúdo proibido ou em categoria errada, envio sem opt-in. Nenhum número está livre do risco: o artigo do revendedor diz que a Meta "pode bloquear um número de WhatsApp a qualquer momento", inclusive de "quem nunca disparou uma campanha", e a Central, que a API Oficial "não impede, reduz muito". Não prometa segurança. | `references/docs/recursos/numero-bloqueado-no-whatsapp.md`, `references/docs/recursos/entenda-a-api-oficial.md`, `references/docs/revendedor/trilhas/bloqueio-whatsapp.md` |
| Limite de envio (oficial) | A Meta limita para quantos clientes diferentes a empresa pode iniciar conversa em 24 horas (degraus a partir de 250), por portfólio; responder quem escreveu não conta. Conta pessoas, não mensagens. Campanha grande pode parar no meio do dia. As regras de subida de degrau estão na seção 4. | `references/docs/recursos/qualidade-do-numero-e-limite-de-envio.md` |
| Qualidade e status do número (oficial) | A qualidade é de cada número, em três faixas: alta (verde), média (amarela) e baixa (vermelha). Os status **Sinalizado** e **Restrito** foram descontinuados pela Meta em 7 de outubro de 2025 (dito só na trilha do revendedor): material que fala em número sinalizado, ou restrito por ter batido o limite, descreve a regra anterior. Bater o limite do dia não muda o status. | `references/docs/recursos/qualidade-do-numero-e-limite-de-envio.md`, `references/docs/revendedor/trilhas/qualidade-e-limite-de-envio-do-numero.md` |
| Mensagem não entregue (oficial) | A Meta devolve um código de erro, listado no botão **Erros de template** do card da conexão; o artigo traduz cada código (janela fechada, limite de marketing por cliente, variável faltando, template pausado, pagamento). O template enviado pela API de mensagens que a Meta não entrega é enviado de novo sozinho, até 2 vezes (em 30 segundos e em 3 minutos), pela opção **Reenvio automático do template enviado pela API**, em **Configurações › Opções › Automação**, que vem **Habilitada**; o envio por API é da `cmv-api`. | `references/docs/recursos/erros-de-entrega-do-whatsapp-oficial.md` |
| Reprovação de template | Utilidade com linguagem vendedora é recusada, ou aprovada como Marketing (os artigos divergem: seção 10); mistura de categorias vira Marketing. | `references/docs/recursos/mensagem-template.md` |
| Número na **Blacklist** (desde a WS-30.383.0) | A lista dos números que a empresa bloqueou, em todas as Conexões. Desde 07/12/2026 (WS-30.399.0), cada bloqueio tem um **Tipo de bloqueio**. **Bloqueio total**, o padrão (e o tipo de quem já estava na lista): o número não abre atendimento e "nada é enviado" a ele; é o único que o artigo Blacklist descreve (seção 10). **Só disparos**: a pessoa continua escrevendo e sendo atendida e só não recebe campanhas, remarketing, mensagens agendadas nem automações que iniciam conversa, como a de aniversário; é o tipo para quem pede para não receber mais (PARAR). **Personalizado**: continua atendida, e marcam-se os envios barrados (**Campanhas e disparos em massa**, **Remarketing**, **Mensagens agendadas**, **Automações que iniciam conversa (ex.: aniversário)**). O que foi barrado aparece com o motivo: no agendamento, **NÃO ENVIADAS**, como *"Não enviado – blacklist (só disparos)"* (seção 5); no remarketing, **Contato na blacklist** (seção 2). Desde 08/12/2026 (WS-30.425.0), o bloco **Blacklist** do FlowBuilder põe o contato na lista no meio do fluxo, com **Só disparos** como padrão: é o que deixa o cliente pedir para sair sozinho, por uma opção de menu (o fluxo é da `cmv-flowbuilder`). A conversa de quem está em **Só disparos** mostra o selo **Sem disparos**. No **Bloqueio total**: encerrar com despedida ou com avaliação não envia nada (seção 8), e o visitante do Chat Externo com telefone bloqueado lê um texto fixo da plataforma, *"O atendimento pausou esta conversa por enquanto. Quando ela for liberada, você poderá escrever de novo por aqui."* (nota de 06/12/2026, WS-30.390.0). Bloquear, alterar o tipo e desbloquear (menu **Blacklist**, ou **Adicionar à Blacklist** no atendimento) é da `cmv-ajuda`. | `references/docs/recursos/blacklist.md`, `references/docs/recursos/bloco-blacklist.md`, `references/docs/recursos/remarketing-em-tags.md`, `references/docs/recursos/encerrar-ticket.md`, `references/docs/recursos/atualizacoes-2026-12-05.md`, `references/docs/recursos/atualizacoes-2026-12-06.md`, `references/docs/recursos/atualizacoes-2026-12-07.md`, `references/docs/recursos/atualizacoes-2026-12-08.md` |

Para reduzir a quantidade de mensagens cobradas, os artigos citam o **Concatenador** (junta mensagens de texto do atendente; `references/docs/recursos/concatenador-de-mensagens.md`) e o **Modo Híbrido** (`references/docs/recursos/whatsapp-modo-hibrido-oficial-e-qrcode.md`). Para a redação, a consequência é direta: uma mensagem completa custa menos que três curtas.

### Roteiro de custo da API Oficial (sem valores)

Para responder "isso vai me custar?". Siga a ordem e não cite preço: nenhum valor está na documentação.

| Pergunta | O que os artigos dizem | Artigo |
|---|---|---|
| Quem cobra? | A Meta, direto no meio de pagamento cadastrado na conta dela. A cobrança das mensagens é "paga por você diretamente, e não à plataforma que você usa para atender". | `references/docs/recursos/entenda-a-api-oficial.md` |
| O que é cobrado? | O que a empresa envia pelo canal oficial: o texto livre dentro da janela (acima da franquia) e os templates, que têm cobrança própria pela categoria, inclusive o de Utilidade com a janela aberta. Não muda conforme quem escreveu (atendente, chatbot ou IA). | `references/docs/trilhas/a-cobranca-do-whatsapp-oficial-mudou.md`, `references/docs/recursos/bloco-template.md` |
| O que não é cobrado? | O que o cliente envia; a janela grátis de quem chega por anúncio de clique para o WhatsApp, quando a empresa responde dentro das 24 horas (até 7 dias), em que nenhuma mensagem é cobrada, de nenhuma categoria; a mensagem que não sai (recusada fora da janela). Na conexão por QR Code não há custo por mensagem. | `references/docs/recursos/janela-de-atendimento.md`, `references/docs/recursos/whatsapp-oficial-x-nao-oficial.md`, `references/docs/recursos/calculadora-meta.md` |
| O que conta para a franquia? | A franquia é de 1.000 mensagens de serviço por número, por mês, e não acumula. Vale para as respostas que a equipe escreve dentro da conversa. Template não entra: tem cobrança própria. | `references/docs/trilhas/a-cobranca-do-whatsapp-oficial-mudou.md`, `references/docs/recursos/whatsapp-oficial-x-nao-oficial.md` |
| Qual categoria custa mais? | Marketing é a mais cara; Utilidade custa menos que Marketing. Sobre qual é a mais barata, o artigo se contradiz (seção 10). | `references/docs/recursos/mensagem-template.md` |
| Onde vejo o valor de cada categoria? | Na página **Calculadora da API Oficial**, da Central: a pessoa informa quantas mensagens de **Marketing**, **Utility**, **Authentication** e **Service** envia no mês e quantos números usa, e a página mostra o custo de cada categoria e o total em real, pela tabela da Meta para números do Brasil, e gera um PDF. É estimativa: não desconta a janela grátis do anúncio nem o desconto por volume de Utility e Authentication, e a conta ainda cobrada em dólar segue a tabela em dólar. Os valores não estão escritos no artigo: mande à página, pelo link da **Fonte**, e continue sem citar preço. | `references/docs/recursos/calculadora-meta.md`, `references/docs/trilhas/entenda-quando-a-meta-cobra.md` |
| O que precisa estar em dia? | Um meio de pagamento cadastrado na conta da Meta em que o número está (Meta Business Suite › **Cobrança e pagamentos** › aba **Contas de mensagens** › **Adicionar forma de pagamento**). Sem ele, nenhum template é enviado e as respostas só são entregues até acabar a franquia gratuita do mês. | `references/docs/trilhas/a-cobranca-do-whatsapp-oficial-mudou.md`, `references/docs/recursos/forma-de-pagamento-do-whatsapp-oficial.md` |
| Onde acompanho quanto já enviei? | **Conexões** › card da conexão oficial › **Limitador de Mensagens**: **Mensagens por ciclo** (1.000, se a ideia é acompanhar a franquia), **Dia de corte** e **Mostrar o contador no card**. **Neste ciclo** separa conversa livre, template, celular e híbrida; **Ver meses anteriores** guarda os seis últimos ciclos. O contador soma template junto: para comparar com a franquia, olhe a linha de conversas livres. Ele conta mensagens, não dinheiro, e não bloqueia nenhum envio. | `references/docs/recursos/limitador-de-mensagens.md`, `references/docs/trilhas/medir-quanto-voce-ja-enviou-no-mes.md` |
| Onde vejo a estimativa em dinheiro? | No **Custo Meta**, no topo de cada atendimento da conexão oficial (desde a WS-30.322.0, abaixo do nome do atendente): o custo estimado das mensagens daquele atendimento, por categoria, para quem a empresa escolher em **Configurações › Opções › Atendimento**, campo **Quem vê o Custo Meta no atendimento** (**Só administradores**, **Administradores e supervisores** ou **Toda a equipe**). E no bloco **API Oficial: envios e custo** do Dashboard, de administrador e supervisor, que soma as mensagens e os templates do período: "sem os preços cadastrados na plataforma, o bloco mostra só as contagens". Quem cadastra esses preços é quem fornece a plataforma: sem eles, o bloco avisa *"Os preços da API Oficial ainda não foram cadastrados pela plataforma: aparecem só as contagens."*, e os cards de custo ficam com um traço (Estatísticas e Informações do Dashboard); ao cliente, diga para pedir a quem fornece a plataforma. Pelas notas de 04/12 e 05/12/2026, a explicação do **Custo Meta** diz quando a Meta não cobrou nenhuma das mensagens, que cada número tem uma franquia grátis por mês e que a conversa que começa por um anúncio não é cobrada. | `references/docs/trilhas/entenda-quando-a-meta-cobra.md`, `references/docs/recursos/estatisticas-e-informacoes-do-dashboard.md`; notas: `references/docs/recursos/atualizacoes-2026-11-20.md`, `references/docs/recursos/atualizacoes-2026-11-29.md`, `references/docs/recursos/atualizacoes-2026-12-01.md`, `references/docs/recursos/atualizacoes-2026-12-04.md`, `references/docs/recursos/atualizacoes-2026-12-05.md` |
| Como gasto menos? | Menos mensagens: uma completa em vez de várias curtas, **Concatenador**, fluxo com menos idas e voltas. Em envio de template em volume, "o número de envios é decisão de custo". | `references/docs/recursos/whatsapp-oficial-x-nao-oficial.md`, `references/docs/recursos/bloco-template.md` |

**Não documentado:** o valor de cada categoria, em texto (a tabela está na página da Calculadora, não nos artigos); se o **Custo Meta** do atendimento usa os mesmos preços do Dashboard (o artigo do revendedor Canais e e-mail em Plataforma só diz que os **Preços da API Oficial**, no fim da seção **WABA** de **Configurações › Plataforma**, grupo **Canais e e-mail**, são os valores do custo estimado no **Dashboard** de todas as empresas, e que "em branco, o custo não aparece (só as contagens)": `references/docs/revendedor/recursos/canais-e-e-mail-em-plataforma.md`; a seção **Preços da API Oficial** vista em 25/11/2026 em **Configurações › Opções › Integrações e segurança**, ainda na WS-30.141.0, não teve o conteúdo lido); se a plataforma cobra algo além do que a Meta cobra pelas mensagens. Sobre o último ponto, os artigos só afirmam que a cobrança por mensagem é da Meta. Quanto a empresa paga pela plataforma é definido no plano, por quem a fornece (campo **Valor** do plano; `references/docs/revendedor/recursos/configuracoes-planos.md`); nenhum valor está na documentação, e preços não fazem parte desta skill.

---

## 10. Divergências entre artigos

Quando dois artigos discordam, ou um artigo se contradiz, diga isso ao usuário e mostre os dois trechos.

| Assunto | Artigo A | Artigo B | Como tratar |
|---|---|---|---|
| Template de Utilidade com a janela aberta é cobrado? | Adicionar Agendamento (Dúvidas Comuns): "a Meta não cobrará por esse disparo de Utilidade". | Template (bloco), WhatsApp Oficial x Não Oficial e a trilha da cobrança: é cobrado, inclusive o de utilidade com a janela aberta, desde 1º de outubro de 2026. | Os artigos da cobrança são os específicos do assunto e trazem a data da mudança. Trate como cobrado e avise que o artigo de Agendamento ainda traz a regra anterior. |
| Qual categoria de template é a mais barata? | Mensagem Template, seção "As quatro categorias": Utilidade é "a categoria mais barata das que a empresa inicia"; Autenticação é "barata e extremamente restrita". | O mesmo artigo, adiante: "Utilidade é a faixa intermediária" (seção "O que separa uma da outra") e Autenticação é "a mais barata e a mais restrita" (Dúvidas Comuns). | O que é consistente: Marketing é a mais cara e Utilidade custa menos que Marketing. Não afirme qual das duas, Utilidade ou Autenticação, é a mais barata: diga que o artigo se contradiz e que os valores não estão na documentação. |
| Campos extras 7 a 10 na lista de campanha | Nova Campanha API Oficial: extra7, extra8 e extra9 são o texto do 1º, 2º e 3º botão. | Fontes de Contatos para Campanhas: 7 e 8 são os valores dos botões; 9 e 10 são livres. | Para até dois botões os artigos concordam. Com três botões, avise da divergência e peça um teste com uma lista só com o número do próprio usuário. |
| Fonte de contatos da campanha | Nova Campanha: escolha entre Lista de Contato, Tags, Grupos ou Aniversário. | Fontes de Contatos: a campanha sempre usa uma Lista de Contatos; para alcançar uma tag, cria-se a lista **Por Tag**. | Oriente pelo caminho da lista (**Campanhas › Criar Listas**), que atende aos dois. |
| Prazo de aprovação de template | Mensagem Template (Dúvidas Comuns): "em geral algumas horas, mas pode ser dias". | Criar Template pela Plataforma e Template Recusado, Pausado ou Desabilitado: a análise "pode levar até 24 horas". Calculadora da API Oficial: "costuma levar de minutos a 24 horas". | Diga que costuma levar horas, que os artigos falam em até 24 horas e em dias, e que o prazo é da Meta. |
| A verificação da empresa leva direto ao limite de 2.000? | Número bloqueado no WhatsApp (Dúvidas Comuns): "Quem está no degrau de 250 também sobe ao concluir a verificação da empresa". Portfólio Empresarial (BM), do revendedor: com verificação, "o limite salta para **2.000**". | Qualidade do Número e Limite de Envio (Central): cumprido um dos três caminhos, a Meta "analisa a qualidade e libera, ou não, o degrau de 2.000". Qualidade do Número e Limite de Envio da Conta (revendedor): a Meta "aprova — ou não". | Não prometa o salto. Diga que a verificação é um dos três caminhos para sair dos 250 e que a liberação depende da análise da Meta. |
| Número oficial bloqueado: onde pedir a revisão e em quanto tempo | Número bloqueado no WhatsApp (Central), que separa os canais: no oficial, pelo **Business Support Home**, no Meta Business Manager, com "Prazo de resposta: 24 a 48 horas". | Bloqueio WhatsApp (revendedor), que não separa canal oficial de não oficial: pedido "de dentro do próprio aplicativo, no aparelho do número bloqueado", com resposta que "costuma chegar em até 24 horas". | Para a conexão oficial, fique com o que a Central descreve para esse canal e não apresente o caminho do artigo do revendedor como regra do oficial. O prazo e a decisão são da Meta: não prometa nenhum dos dois. |
| Aviso dos Links de agendamento: modelo aprovado | Links de agendamento: o artigo não fala de conexão oficial nem de modelo. | Nota de atualização de 17/11/2026: com conexão oficial, "o aviso pode usar um modelo aprovado". | Não é contradição: o artigo está atrás da nota. A tela tem a opção **Usar um modelo** no aviso (visto na tela em 25/11/2026, WS-30.215.0). Diga que o que vem depois de marcar **Usar um modelo** não foi visto nem está descrito e peça um teste (seção 12). |
| Quem pode usar a resposta rápida | Resposta Rápida Envio de Texto e Envio de Mídia: opção **Global** que se ativa ou desativa ("somente Admins podem definir"). | Os artigos de contato, localização e fluxo e Permissões Respostas Rápidas: campo **Tipo de Visibilidade**, em **Configurações Avançadas**, com **Individual (apenas você)**, **Por Setor (equipe específica)** e **Global (todos os usuários)**. | Os dois primeiros estão atrás: a tela já tinha o **Tipo de Visibilidade** em 25/11/2026 (WS-30.215.0). Oriente pelo **Tipo de Visibilidade** (seção 1). |
| Resposta rápida de fluxo: o que vai no campo **Mensagem** | Resposta Rápida de Fluxo: o nome do atalho entre colchetes, como `[/fluxo apresentação]`. | Visão Geral Respostas Rápidas (e as notas de 27/11, WS-30.236.0, e 29/11/2026, WS-30.289.0): com um fluxo escolhido em **Fluxos de Automação**, a resposta não tem campo **Mensagem** (*"…o que o cliente recebe é o que o fluxo envia, e não há texto para escrever aqui."*); o atalho entre colchetes aparece sozinho no card e na caixa de mensagem, e o cliente não o recebe. | O artigo Resposta Rápida de Fluxo está atrás. Entregue o atalho e o nome do fluxo, e diga que não há texto para escrever. O atalho entre colchetes só serve se a tela (versão anterior às notas) ainda mostrar o campo **Mensagem**. |
| Template de Utilidade com tom de venda: recusado ou aprovado como Marketing? | Mensagem Template (Erros Comuns): "a Meta recusa na análise, e o modelo volta sem aprovação". | Template Recusado, Pausado ou Desabilitado: "Uma oferta enviada em **Utilidade** não é recusada: a Meta aprova o template já como **Marketing**" (Qualidade do Número e Limite de Envio diz o mesmo); trilha Resolva Quando a Meta Recusa ou Segura o Envio: "não costuma ser recusado: a Meta aprova como Marketing, que é cobrado como Marketing"; trilha Crie o Seu Primeiro Template: a Meta "pode classificar como Marketing"; Criar Template pela Plataforma (Erros Comuns): "o texto vendedor faz a Meta tratar o template como Marketing". | Só o artigo Mensagem Template ainda fala em recusa. Diga os dois desfechos, com o aprovado como Marketing (e cobrado como Marketing) como o mais provável pelos artigos. A orientação não muda: no template de Utilidade, informe e pare; a oferta vai em outro template, de Marketing. |
| **Blacklist**: o número bloqueado deixa de ser atendido? | Blacklist (artigo): a lista dos "números que não podem mais falar com a empresa"; a mensagem deles não abre atendimento, e "nada é enviado" a eles. O artigo descreve um tipo só. | Notas de 07/12/2026 (WS-30.399.0) e 08/12/2026 (WS-30.425.0) e o artigo do bloco Blacklist: três tipos de bloqueio. O do artigo Blacklist é o **Bloqueio total**; em **Só disparos** e **Personalizado**, a pessoa continua sendo atendida. | O artigo Blacklist está atrás. Para quem pede para não receber mais, oriente o **Só disparos** (seção 9): usar o **Bloqueio total** nesse caso é o erro comum do artigo do bloco Blacklist, porque o cliente deixa de ser atendido. |
| Mensagem agendada para um número na **Blacklist**: erro ou não enviada? | Blacklist (Dúvidas Comuns): "o agendamento fica com erro, pelo motivo *Número na Blacklist*". | Trilha Deixe uma Mensagem Pronta para Enviar Depois e nota de 09/12/2026 (WS-30.440.0): vai para **NÃO ENVIADAS**, com o motivo, "e não entra mais em erro"; nota de 07/12/2026: motivo como *"Não enviado – blacklist (só disparos)"*. | Os artigos da Blacklist estão atrás. Da WS-30.440.0 em diante, mande procurar em **NÃO ENVIADAS**; em versão anterior, em **COM ERRO**. |
| A mensagem agendada pode sair antes do minuto marcado? | Excluir Agendamento (Erros Comuns): "a mensagem é enviada em seguida — às vezes antes do minuto marcado". | Nota de 09/12/2026 (WS-30.440.0), numa correção: "é enviada no minuto marcado, nunca antes". | O artigo está atrás da nota. Da WS-30.440.0 em diante, vale o minuto marcado. O conselho de cancelar com antecedência continua: pouco antes da hora, o status já passa para **Agendada**. |
| **Mensagem de Ausência**: depende do **Telefone** do atendente? Conta para a Inatividade? | Trilha Responda por Quem Saiu um Instante: "só é enviada quando o atendente tem o **Telefone** preenchido" no cadastro, e "conta como uma resposta da empresa" para o encerramento por inatividade (a trilha Encerre com Despedida diz o mesmo). | Nota de 05/12/2026 (WS-30.383.0): "é enviada mesmo com o atendente sem **Telefone** no cadastro, e não conta mais para a Inatividade". | As trilhas estão atrás da nota. Da WS-30.383.0 em diante vale a nota; em versão anterior, confira o **Telefone** e avise que a ausência pode levar ao encerramento por inatividade. A versão aparece no fim do menu do ícone do perfil. |
| Quando sai o aviso **Vaga na lista de espera** das Reservas | Aba Avisos em Reservas: "quando um horário abre, por uma reserva cancelada ou remarcada". | Lista de Espera das Reservas: "quando uma reserva daquele dia é cancelada". | Os dois concordam no cancelamento. Sobre a remarcação, diga que só o artigo da aba **Avisos** cita. |

---

## 11. E-mail do Mail Marketing

Campanha de e-mail em massa, enviada pelo menu **Mail Marketing** do CMV por uma conta de e-mail da empresa ou, desde 09/12/2026 (WS-30.440.0), por um provedor de envio por API cadastrado no menu **Contas de E-mail**. Não tem relação com conexão de WhatsApp, janela de atendimento, template da Meta nem cobrança da Meta: nada das seções 2, 4 e 9 vale aqui. E-mail enviado fora do Mail Marketing (Gmail, Outlook, outra ferramenta) não é desta skill.

**Quem pode:** o módulo depende da opção **Mail Marketing** do plano, ligada por quem fornece a plataforma; sem ela, a tela avisa *"O Mail Marketing não faz parte do plano da sua empresa. Fale com o suporte para liberar."* (ao revendedor, o caminho é **Configurações › Planos**). A empresa também precisa de ao menos uma conta de e-mail ativa no menu **Contas de E-mail** (`references/docs/revendedor/recursos/como-habilitar-mail-marketing.md`, `references/docs/revendedor/recursos/configuracoes-planos.md`). O menu **Mail Marketing** é do Administrador e do Supervisor; o atendente não vê o menu. A aba **Configurações** (rodapé e texto do link de descadastro) só o Administrador altera; o Supervisor vê os campos desativados.

**Onde se cadastra:** o texto do e-mail é o **modelo**: **Mail Marketing › Modelos › Novo modelo** › **Salvar**. O envio é a **campanha**: **Mail Marketing › Campanhas › Nova campanha**, que junta a conta que envia, o modelo e uma ou mais listas. As listas ficam em **Mail Marketing › Listas** (não são as listas de **Campanhas › Criar Listas**, que são das campanhas de WhatsApp).

**O que se redige, campo por campo**

| Onde | Campo | O que o artigo diz |
|---|---|---|
| Modelo | **Nome do modelo** | Interno: aparece na escolha do modelo da campanha. Obrigatório para salvar. |
| Modelo | **Assunto** | O assunto do e-mail. Aceita variável. A campanha usa este quando o **Assunto** dela fica em branco. |
| Modelo | **Pré-cabeçalho** | "O texto curto que aparece ao lado do assunto na caixa de entrada." |
| Modelo | **Blocos** ou **HTML** | Alternador do topo: monta o e-mail com blocos, sem código, ou com o HTML de um e-mail pronto colado num campo só. |
| Modelo, blocos | **Título** | Texto, **Tamanho** (Grande, Médio ou Pequeno) e **Alinhamento**. |
| Modelo, blocos | **Texto** | Várias linhas e **Alinhamento**; aceita `**negrito**`, `_itálico_` e `[texto do link](https://...)`. |
| Modelo, blocos | **Botão** | Texto, **Link**, **Alinhamento** e **Cor do botão**. |
| Modelo, blocos | **Imagem** | **Endereço da imagem** (público, começando com `https://`; não recebe arquivo do computador), **Link**, **Descrição da imagem** e **Largura (%)**, de 10 a 100. |
| Modelo, blocos | **Colunas**, **Divisor**, **Espaço**, **HTML livre** | Duas ou três colunas com imagem, título, texto e link; uma linha divisória; um respiro de 4 a 120 px; um trecho de HTML no meio dos blocos. |
| Modelo | Estilo | Cores (**Fundo**, **Conteúdo**, **Texto**, **Destaque**), **Fonte** (Arial, Georgia, Trebuchet MS, Verdana ou Courier New) e **Endereço da logo (opcional)**. Não existe no modo HTML. |
| Campanha | **Assunto** | "Em branco, vale o assunto do modelo." Preenchido, vale o da campanha. |
| Campanha | **Nome do remetente** | O nome que o cliente vê junto do endereço da conta de e-mail. Com uma conta de e-mail escolhida em **Conta de e-mail que envia**, o endereço é o dela. Com um provedor de envio por API ativo, o campo se divide em **Contas de e-mail (SMTP)** e **Provedores por API**; que endereço o cliente vê com o provedor: **não documentado**. |
| Campanha | **Responder para (opcional)** | O endereço que recebe as respostas, quando não deve ser o da própria conta. |
| Configurações | **Rodapé dos e-mails** | "Nome da empresa, endereço e por que a pessoa recebe. Aparece em todo e-mail, acima do link de descadastro." Vale para todos os e-mails da empresa e aparece na prévia. Só o Administrador salva. |
| Configurações | **Texto do link de descadastro** | O texto do link no fim de todo e-mail. Em branco, volta para um texto pronto ao salvar. Só o Administrador salva. |

O modelo novo já abre com blocos de exemplo, como **Título**, **Texto** e **Botão**: oriente a trocar o conteúdo, não a somar.

**Variáveis (lista do artigo Modelos de E-mail: Blocos e HTML)**

| Variável | No e-mail enviado |
|---|---|
| `{{nome}}` | O nome da pessoa, como está na lista |
| `{{primeiro_nome}}` | A primeira palavra do nome |
| `{{email}}` | O endereço de e-mail da pessoa |
| `{{descadastro}}` | O link para a pessoa não receber mais (opcional: sem ele, o link entra sozinho no rodapé) |
| `{{cidade}}`, `{{plano}}`… | Cada coluna a mais da planilha da lista, com o nome da coluna entre chaves duplas |

- A variável funciona "no assunto e nos textos do e-mail". O editor mostra as variáveis em botões; clicar copia o código. Copie de lá, não de memória.
- Coluna sem valor para aquela pessoa: o e-mail vai com o espaço em branco. Escreva a frase de modo que continue boa sem o dado.
- Os mustaches da plataforma (`{{firstName}}`, `{{name}}`, seção 0) não aparecem nos artigos do Mail Marketing: não use no e-mail. O primeiro nome aqui é `{{primeiro_nome}}`.
- A coluna precisa existir na planilha com o mesmo nome da variável. Cabeçalho da planilha: `email`, `nome` e as outras colunas, separadas por ponto e vírgula, vírgula ou tabulação (exemplo do artigo: `email;nome;cidade;plano`). Se o nome da coluna diferencia maiúsculas ou aceita acento e espaço: **não documentado**. Recomendação desta skill: nome curto, minúsculo, sem acento e sem espaço.
- As colunas a mais só existem quando os contatos vêm de planilha; quem entrou por **Adicionar um** (e-mail e nome) ou **Do atendimento** recebe o espaço em branco no lugar delas.

**Descadastro**

- Todo e-mail de campanha leva no rodapé o link de descadastro, com o texto das **Configurações**. Se o modelo não tem `{{descadastro}}`, o link entra sozinho no fim; no modo HTML, o rodapé é somado ao fim do HTML colado. Não precisa escrever o link no texto.
- Abrir o link não descadastra: a página pergunta "Não receber mais estes e-mails?" e só o botão **Confirmar o descadastro** conclui.
- O descadastro vale para todas as campanhas da empresa, em qualquer lista, até a equipe usar **Voltar a enviar** (só a pedido da pessoa). **Tirar da lista** não descadastra.
- Não escreva "responda PARAR" no e-mail: o caminho documentado é o link. Que uma resposta ao e-mail descadastre alguém não está documentado; quem pedir por outro canal é descadastrado pela equipe, na aba **Descadastros**.

**Teste (documentado, diferente do WhatsApp)**

- **Prévia** do modelo: mostra o desenho com o rodapé e o link de descadastro, em largura de computador e de celular, mas não troca as variáveis (`{{primeiro_nome}}` aparece escrito).
- **Enviar um teste** (aparece depois de salvar o modelo) e **Enviar teste** (na campanha): o e-mail chega com **[Teste]** na frente do assunto, **Maria** no `{{primeiro_nome}}`, **Maria Silva** no `{{nome}}`, o endereço do teste no `{{email}}` e as colunas da planilha em branco. O link de descadastro não funciona no teste, e o teste não entra no relatório. O teste da campanha usa o **Nome do remetente** e o **Responder para** dela e sai pelo mesmo caminho do envio (conta de e-mail ou provedor); com o provedor, o teste recusado mostra o motivo que ele devolveu.

**Limites e avisos**

- **E-mails por minuto:** de 1 a 600. A tela orienta: "Comece devagar com uma conta nova e aumente aos poucos" e "O ritmo protege a reputação da sua conta de e-mail."
- Para agendar, a campanha precisa de conta de e-mail, modelo, assunto (do modelo ou da campanha) e listas com contatos (linha "Falta para agendar:").
- Quem está em mais de uma lista recebe uma vez só, com as informações das listas juntas (a cidade de uma e o plano de outra entram no mesmo e-mail); quem está nos **Descadastros** fica de fora.
- Os links do modelo em HTML "são rastreados"; o relatório mostra aberturas, cliques, **Links mais clicados** e descadastros por campanha.
- O e-mail da campanha não fica na pasta de enviados da conta; o registro fica no relatório.
- Ao **Remover** um modelo, a confirmação avisa: *"As campanhas que já foram agendadas guardam a cópia delas e não mudam."* O artigo só diz isso do **Remover**; editar o modelo está entre os pontos não documentados, abaixo. **Duplicar** cria uma cópia do modelo ou da campanha (com "(cópia)" no nome): é o caminho documentado para reaproveitar um e-mail já enviado. A cópia da campanha vem com o mesmo modelo, o mesmo assunto, as mesmas listas e a mesma **Conta de e-mail que envia**, também quando é um provedor.
- Custo: o artigo Mail Marketing diz que não é preciso contratar serviço de envio à parte, porque o envio sai pelas contas de e-mail da empresa; o artigo Campanhas de E-mail acrescenta o provedor de envio por API como outro caminho, cadastrado pela empresa. Preço não faz parte desta skill; o nome da opção do plano está em "Quem pode".
- **Não documentado:** tamanho máximo do assunto, do pré-cabeçalho e do texto; anexos (não há campo de anexo descrito); se as variáveis funcionam no **Pré-cabeçalho**, no **Nome do remetente**, no **Assunto** da campanha e dentro do HTML colado (o artigo fala em "no assunto e nos textos do e-mail"); o que vai no lugar de `{{nome}}` quando a lista não tem nome; o texto pronto do link de descadastro; se editar um modelo muda uma campanha já agendada; repetição automática de campanha; o fuso da hora do envio. Nesses casos, diga que a Central não informa e mande conferir com **Enviar teste**.

**Artigos:** [Mail Marketing](https://clihelper.chatmasterveloz.com/docs/mail-marketing) (`references/docs/recursos/mail-marketing.md`), [Visão Geral Mail Marketing](https://clihelper.chatmasterveloz.com/docs/visao-geral-mail-marketing) (`references/docs/recursos/visao-geral-mail-marketing.md`), [Modelos de E-mail: Blocos e HTML](https://clihelper.chatmasterveloz.com/docs/modelos-de-e-mail-blocos-e-html) (`references/docs/recursos/modelos-de-e-mail-blocos-e-html.md`), [Campanhas de E-mail](https://clihelper.chatmasterveloz.com/docs/campanhas-de-e-mail) (`references/docs/recursos/campanhas-de-e-mail.md`), [Listas de Envio do Mail Marketing](https://clihelper.chatmasterveloz.com/docs/listas-de-envio-do-mail-marketing) (`references/docs/recursos/listas-de-envio-do-mail-marketing.md`), [Descadastros do Mail Marketing](https://clihelper.chatmasterveloz.com/docs/descadastros-do-mail-marketing) (`references/docs/recursos/descadastros-do-mail-marketing.md`), [Configurações do Mail Marketing](https://clihelper.chatmasterveloz.com/docs/configuracoes-do-mail-marketing) (`references/docs/recursos/configuracoes-do-mail-marketing.md`), [Permissões Mail Marketing](https://clihelper.chatmasterveloz.com/docs/permissoes-mail-marketing) (`references/docs/recursos/permissoes-mail-marketing.md`), [Relatório da Campanha de E-mail](https://clihelper.chatmasterveloz.com/docs/relatorio-da-campanha-de-e-mail) (`references/docs/recursos/relatorio-da-campanha-de-e-mail.md`), [Atualizações 09/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-09) (`references/docs/recursos/atualizacoes-2026-12-09.md`).

---

## 12. Avisos automáticos de agenda (Links de agendamento, Consultório, Reservas)

Mensagens que a plataforma envia sozinha ao cliente por causa de um compromisso marcado: a reunião do link de agendamento, a consulta do Consultório, a reserva das Reservas. O texto é escrito uma vez, num campo do próprio módulo, e cada módulo tem a sua lista de variáveis.

Redigir o texto do aviso é desta skill. Montar o módulo (agenda, horários, profissionais, recursos, página, Setor e conexão do aviso) é da `cmv-ajuda`. No fim da seção estão os avisos do módulo **Serviços** e os avisos ao cliente das **Tarefas** e dos **Projetos**, cada um com a sua lista de variáveis.

**Regra das variáveis, que vale para todos os módulos desta seção**

- As variáveis desta seção só valem no campo do módulo em que estão listadas. Não vão para resposta rápida, campanha, agendamento, template nem e-mail.
- As de um módulo não valem no outro, e o nome muda: o cliente é `{{cliente}}` nos Links e nas Reservas e `{{paciente}}` no Consultório; a empresa é `{{empresa}}` nas Reservas e `{{clinica}}` no Consultório; `{{link}}` aparece nos três e `{{local}}` em dois, e o que cada uma vira é o que o artigo daquele módulo diz, quando diz.
- No sentido contrário, os mustaches da seção 0 (`{{firstName}}`, `{{name}}`, `{{ms}}`…) e a `{{1}}` do template não entram nesses textos. Exceção documentada: o **Texto** do aviso dos Links e as mensagens das Tarefas e dos Projetos aceitam `{{ms}}` e `{{firstName}}`. No Consultório, nas Reservas e nos Serviços, nenhum mustache está documentado.
- Copie o código da lista do módulo, letra por letra: `{{diaDaSemana}}`, `{{dataSaida}}` e `{{horaFim}}` têm maiúscula no meio. Se esses campos diferenciam maiúsculas, ou o que fazem com um código que não reconhecem: **não documentado**.

**Como o aviso aparece na conversa:** desde 25/11/2026 (WS-30.214.0), os avisos que a plataforma manda sozinha aparecem na conversa como **Enviado automaticamente**, com a data e a hora; **Enviado externamente** fica só para o que saiu pelo celular da conexão ou por uma integração. Serve para conferir se um aviso saiu. A nota dá como exemplos o aviso do pedido, a prova da arte, a posição na fila, a despedida, o fluxo e o código da loja; não cita pelo nome os avisos dos Links, do Consultório e das Reservas. As mensagens de antes da mudança continuam como estavam (`references/docs/recursos/atualizacoes-2026-11-25.md`).

### Links de agendamento

**Onde fica:** menu **Links de agendamento** › **Novo link** (ou **Editar link**, na lista) › seção **Avisos e automações**, depois dos **Dias e horários de atendimento** › **Avisos ao cliente** › **Adicionar aviso** › campo **Texto** › **Salvar**. O menu é do administrador. Os nomes **Avisos e automações**, **Avisos ao cliente**, **Conexão dos avisos**, **Setor da conversa**, **Quando** (com o valor **Ao marcar**), **Texto** e **Usar um modelo** são os da tela de **Editar link** (visto na tela em 25/11/2026, WS-30.215.0, aberta e fechada sem salvar).

**Quando sai:** cada aviso tem o campo **Quando**. São até 10 avisos por link.

| **Quando** | Tempo |
|---|---|
| **Ao marcar** | Logo depois da marcação |
| **Antes da reunião** | **Quanto antes**, em minutos, horas ou dias, de 5 minutos a 30 dias |
| **No dia, a uma hora** | A **Hora** do aviso |
| **Depois da reunião** | **Quanto depois do fim**, de 5 minutos a 30 dias |

**Por onde sai:** só pelo WhatsApp. **Conexão dos avisos** lista só conexões de WhatsApp (ajuda da tela: "Vazia: a conversa do cliente, ou a conexão padrão."); vazia, o aviso vai pela conversa de WhatsApp do cliente (ou pela conexão padrão), mesmo que ele tenha um atendimento mais novo em outro canal. A resposta do cliente cai no **Setor da conversa** escolhido no link.

**Variáveis do campo Texto.** O artigo dos Links lista os códigos e só explica `{{link}}` e `{{local}}`. O significado dos outros está no artigo Avisos ao Cliente em Tarefas, que descreve os mesmos códigos para os avisos das tarefas (a reunião marcada pelo link é uma tarefa do tipo **Reunião**). No bloco **Avisos ao cliente**, a tela traz a linha `Variáveis: {{cliente}}, {{tarefa}}, {{data}}, {{hora}}, {{quando}}, {{responsavel}}, {{link}}, {{local}} e as da conversa: {{ms}}, {{firstName}}` (visto na tela em 25/11/2026, WS-30.215.0).

| Variável | O que vira | Onde está dito |
|---|---|---|
| `{{cliente}}` | O nome do cliente | Tarefas. O artigo dos Links acrescenta: se o contato tinha só o número como nome, passa a ter o nome digitado em **Seu nome**, "e os avisos chamam o cliente por esse nome" |
| `{{tarefa}}` | O título da tarefa | Tarefas. O título da reunião marcada pelo link junta o nome do link e o do cliente, como *Reunião de apresentação · Maria* (Links) |
| `{{data}}`, `{{hora}}` | O dia e a hora de início | Tarefas |
| `{{quando}}` | O dia e a hora juntos, como *em 20/11/2026 às 14:00* | Tarefas |
| `{{responsavel}}` | A pessoa responsável pela tarefa | Tarefas |
| `{{link}}` | O link da videochamada | Links |
| `{{local}}` | O local da reunião; no local presencial, o nome e o endereço do local, como *Unidade Centro — Rua das Flores, 100* | Links |
| `{{ms}}`, `{{firstName}}` | "As da conversa": a saudação do horário e o primeiro nome do contato | Links (lista os dois); o significado é o do artigo Mustaches (seção 0) |

Exemplo do artigo: `{{ms}}, {{cliente}}! Lembrete: {{tarefa}} começa {{quando}}.` Repare que `{{quando}}` já traz o "em" e o "às": não escreva "começa em {{quando}}".

**O que os artigos avisam**

- **Texto** de até 2.000 caracteres; acima disso o **Salvar** é recusado (*"O texto do aviso passou de 2000 caracteres."*).
- Quando o texto não tem `{{link}}`, o link da videochamada entra sozinho, numa linha nova no fim da mensagem. Não é preciso escrevê-lo. Na reunião num local presencial, que não tem videochamada, nada entra no fim: para mandar o endereço, use `{{local}}`.
- Reunião remarcada na tarefa: os avisos **Antes da reunião**, **No dia, a uma hora** e **Depois da reunião** acompanham o horário novo.
- Sem nenhum aviso cadastrado, nenhuma mensagem é enviada: o cliente só vê a confirmação na página.
- Conexão oficial: a nota de atualização de 17/11/2026 diz que "com uma conexão oficial, o aviso pode usar um modelo aprovado, para chegar fora da janela de 24 horas". O artigo dos Links não descreve esse campo. Na tela, o aviso tem a opção **Usar um modelo**, junto de **Quando** e **Texto** (visto na tela em 25/11/2026, WS-30.215.0); o que ela pede depois de marcada não foi visto.

**Não documentado**

- No artigo dos Links, o significado de `{{cliente}}`, `{{tarefa}}`, `{{data}}`, `{{hora}}`, `{{quando}}` e `{{responsavel}}`: a tabela acima usa o artigo das Tarefas. Como `{{tarefa}}` aparece no aviso de um link (o título já leva o nome do cliente) só um teste mostra.
- O que `{{local}}` mostra num local **Online (videochamada)**, numa faixa **Sem local** ou num link sem locais.
- Outros mustaches além de `{{ms}}` e `{{firstName}}`.
- O que a opção **Usar um modelo** pede depois de marcada (a opção existe no aviso; o passo seguinte não foi visto), como as variáveis do modelo são preenchidas e o que acontece com o aviso de texto comum com a janela fechada. Pela regra geral (seção 9), mensagem comum fora da janela não é entregue: avise e peça um teste.
- Aviso ao cliente quando a reunião é cancelada.
- Onde conferir se o aviso de um link foi enviado: o artigo dos Links não diz. O das Tarefas mostra, na tarefa aberta em **Editar**, a situação de cada aviso (*Enviado em* ou *Não foi enviado*, com o motivo), sem confirmar que isso vale para os avisos do link (`references/docs/recursos/avisos-ao-cliente-em-tarefas.md`).
- O formato de `{{data}}` e `{{hora}}`.

Os avisos das **Tarefas** e dos **Projetos** têm tela e textos próprios: estão no fim desta seção.

### Consultório

**Onde fica:** menu **Consultório › Cadastros do consultório** › aba **Confirmação** › **Salvar**. Só o administrador tem **Cadastros do consultório** no menu e salva ali.

**O que se redige e quando o paciente recebe**

| Campo | Quando sai |
|---|---|
| **Mensagem da consulta** | Quando a recepção clica em **Enviar a confirmação ao paciente (Confirmar, Remarcar, Cancelar)**, na seção **Consultório** do painel do contato. Vai com os três botões. |
| **Botão Confirmar**, **Botão Remarcar**, **Botão Cancelar** | O texto de cada botão, com até 20 letras. |
| **Resposta quando o paciente confirma**, **Resposta quando o paciente pede para remarcar**, **Resposta quando o paciente cancela** | Depois do clique no botão. |
| **Resposta quando a consulta já não pode mudar** | Quando o paciente clica depois que a consulta já começou ou já mudou. |
| **Texto** de cada lembrete (**Lembretes automáticos** › **Adicionar lembrete**) | Sozinho, uma vez só, antes da consulta, com os mesmos botões. O prazo é **Quanto antes** e **Em**: de 5 a 1.440 minutos, de 1 a 720 horas ou de 1 a 30 dias (em dias, com a **Hora do envio**). Até 6 lembretes por consulta. |

Campo em branco usa o texto padrão.

Os nomes dos oito campos acima, até **Resposta quando a consulta já não pode mudar**, e mais **Cancelar: perguntar antes se o paciente tem certeza**, **Remarcar: abrir o atendimento no setor**, **Conexão**, **Usar um modelo aprovado da API oficial** e **Quando o paciente responder, mandar para o setor** são os da aba (visto na tela em 25/11/2026, WS-30.215.0). Os **Lembretes automáticos** não entraram na conferência.

**Por onde sai:** o campo **Conexão** vale para a confirmação e os lembretes. Traz só as Conexões ativas, sem a do Chat Externo; **A do atendimento do paciente** usa a Conexão da conversa dele. Cada lembrete tem ainda **Por onde o lembrete é enviado**. A resposta do paciente chega pela Conexão por onde o aviso foi enviado.

**Na conexão oficial:** o artigo diz que "fora da janela de 24 horas só é enviada mensagem por modelo aprovado". Com **Usar um modelo aprovado da API oficial** marcado, a aba pede o modelo e "liga cada variável dele a uma informação da consulta". Nesse caso o que se redige é o template (seção 2, com `{{1}}`, `{{2}}`…), e não o texto com `{{paciente}}`. Na conexão por QR Code, "vai o texto de sempre".

**Variáveis** ("as variáveis da consulta, que aparecem na própria aba"): `{{paciente}}`, `{{data}}`, `{{hora}}`, `{{diaDaSemana}}`, `{{profissional}}`, `{{servico}}`, `{{local}}`, `{{clinica}}` e `{{link}}`. O artigo lista os nove códigos e não descreve o que cada um vira, por isso não há tabela de significado aqui. Valem na mensagem, nas respostas e no **Texto** do lembrete ("com as mesmas variáveis"). A aba mostra as nove, nessa ordem e nessa grafia, com o texto "…variáveis abaixo; deixe vazio para voltar ao texto padrão." (visto na tela em 25/11/2026, WS-30.215.0).

**O que o artigo avisa**

- A mensagem e os lembretes vão com os botões **Confirmar**, **Remarcar** e **Cancelar**, e "o clique do paciente muda a consulta sozinho". O texto acompanha os botões: pedir resposta digitada ("responda SIM") não é o caminho descrito.
- **Remarcar** não desmarca: com **Remarcar: abrir o atendimento no setor**, o paciente vai para o Setor com a consulta ainda marcada, para a recepção combinar o novo horário. A **Resposta quando o paciente pede para remarcar** não deve dizer que a consulta foi desmarcada. Com **Só avisar a equipe com a nota no atendimento**, nenhum atendimento é aberto.
- **Cancelar: perguntar antes se o paciente tem certeza:** marcado, o clique não cancela na hora; o paciente recebe uma pergunta com um botão para confirmar o cancelamento e outro para manter a consulta.
- Consulta remarcada: os lembretes são refeitos para o novo horário. Quem marca a consulta depois da hora de um lembrete não recebe aquele lembrete.
- Cada lembrete pode valer só para alguns **Serviços** e para as consultas **Agendada**, **Confirmada** ou as duas (**Quem recebe**): dá para ter um texto para quem ainda não confirmou e outro para quem já confirmou.

**Não documentado**

- O que cada variável vira e em que formato; em especial `{{local}}` e `{{link}}`.
- O texto padrão de cada campo.
- Tamanho máximo da mensagem, das respostas e do texto do lembrete (só os botões têm limite, de 20 letras), e se variável funciona no texto dos botões.
- Mustaches (`{{firstName}}`, `{{ms}}`) nesses campos.
- Aviso automático no momento em que a consulta é marcada, remarcada ou cancelada pela equipe: o artigo só descreve a confirmação enviada pelo botão e os lembretes.
- Se o modelo aprovado vale também para os lembretes e se ele precisa trazer os três botões.
- O texto da pergunta de confirmação do **Cancelar**.

### Reservas

**Onde fica:** menu **Reservas** › aba **Avisos** › ligue o aviso, ajuste o texto › **Salvar** (*"Avisos salvos."*). Só o administrador tem o menu **Reservas** e salva nele; o resto da equipe trabalha na **Agenda de reservas**. Todos os avisos começam desligados.

**Os avisos e quando cada um sai**

| Aviso | Quando sai |
|---|---|
| **Reserva confirmada** | Quando a reserva já nasce confirmada, pela agenda ou pela página |
| **Pedido recebido** | Quando o cliente pede pela página e a equipe ainda vai confirmar |
| **Confirmada pela equipe** | Quando a equipe confirma um pedido pendente |
| **Reserva remarcada** | Quando o horário ou o recurso da reserva muda |
| **Reserva cancelada** | Quando a reserva é cancelada, pela equipe ou pelo cliente |
| **Pedido de cancelamento recusado** | Quando o cliente pede o cancelamento pela página e a equipe clica em **Manter a reserva**. O texto padrão avisa que o pedido foi recebido e que a reserva continua valendo, com o link da **Minha reserva**; na diária, o `{{hora}}` do texto vira a hora da entrada. Com o aviso desligado, o **Manter a reserva** não envia nada ao cliente |
| **Lembretes antes do horário** | Até cinco por reserva confirmada. **Adicionar lembrete** cria um, com **Ligado** e **Quanto tempo antes**: 30 min, 1 h, 2 h, 3 h, 6 h, 12 h, 1 dia, 2 dias, 3 dias ou 7 dias |
| **Vaga na lista de espera** | Quando um horário abre, por uma reserva cancelada ou remarcada, para quem está na lista de espera daquele dia; ou na hora, pelo botão **Avisar** da **Lista de espera**, com até cinco dos horários livres do dia |

**Por onde sai:** campo **Enviar pela conexão**. A opção **A conversa do cliente (ou a conexão padrão)** usa a conversa que o cliente já tem; as outras são as conexões da empresa. O aviso vai para o telefone da reserva: reserva sem telefone não recebe aviso.

**Variáveis** (lista do artigo Aba Avisos em Reservas)

| Variável | O que vira |
|---|---|
| `{{cliente}}` | O nome do cliente |
| `{{servico}}` | A oferta da reserva |
| `{{recurso}}` | O recurso da reserva |
| `{{data}}` | O dia |
| `{{diaDaSemana}}` | O dia da semana |
| `{{hora}}` | A hora do começo |
| `{{horaFim}}` | A hora do fim |
| `{{dataSaida}}` | A data de saída da diária |
| `{{noites}}` | O número de noites da diária |
| `{{pessoas}}` | Quantas pessoas |
| `{{empresa}}` | O nome da empresa |
| `{{codigo}}` | O código da reserva |
| `{{link}}` | O link da **Minha reserva**; no aviso da lista de espera, o link da página |
| `{{motivo}}` | O motivo do cancelamento, no aviso **Reserva cancelada** |
| `{{horarios}}` | Os horários livres, só no aviso **Vaga na lista de espera** |

O aviso **Vaga na lista de espera** tem lista própria: `{{cliente}}`, `{{servico}}`, `{{data}}`, `{{diaDaSemana}}`, `{{horarios}}`, `{{link}}` e `{{empresa}}`. Nele, use só essas sete.

**O que os artigos avisam**

- Diária: sem `{{dataSaida}}` e `{{noites}}` no texto, o hóspede recebe só a data de entrada. O artigo sugere acrescentar à **Reserva confirmada** uma linha como `Saída: {{dataSaida}} · {{noites}} noite(s)`.
- O motivo do cancelamento é opcional na tela (**Motivo do cancelamento (opcional)**) e "vai no aviso de cancelamento ao cliente". Recomendação desta skill: escreva a frase de modo que continue boa sem ele, com `{{motivo}}` numa linha própria.
- Lembrete: *"Quem reservar depois da hora do lembrete não o recebe."*
- Ligar **Vaga na lista de espera** também faz a página de reservas oferecer a lista de espera em dia lotado. Quem recebe o aviso não ganha a vaga: reserva pela página, e quem reservar antes fica com o horário. O texto não deve prometer a vaga.
- Para conferir o envio: no detalhe da reserva, na **Agenda de reservas**, o bloco **Mensagens ao cliente** mostra cada aviso como **enviado** ou **não enviado**, com o motivo.

**Não documentado**

- Conexão oficial: os artigos das Reservas não falam de janela de 24 horas nem de modelo aprovado nos avisos. Pela regra geral (seção 9), mensagem comum fora da janela não é entregue: avise, peça um teste e mande conferir o bloco **Mensagens ao cliente**.
- Se os avisos saem por conexão que não é de WhatsApp. Só o da lista de espera tem o canal dito: a página promete avisar "pelo WhatsApp" (`references/docs/recursos/lista-de-espera-das-reservas.md`).
- Se cada lembrete tem texto próprio: o artigo só cita **Ligado** e **Quanto tempo antes**.
- O texto que já vem pronto em cada aviso e o tamanho máximo.
- O que `{{motivo}}` mostra num cancelamento sem motivo, e se ela funciona fora do aviso **Reserva cancelada**.
- Se as variáveis fora da lista da lista de espera (`{{hora}}`, `{{codigo}}`, `{{recurso}}`…) funcionam naquele aviso.
- O que `{{dataSaida}}` e `{{noites}}` mostram numa reserva que não é diária, e o formato de data e hora.
- Mustaches (`{{firstName}}`, `{{ms}}`) nesses textos.

### Serviços (ordem de serviço, pedido da gráfica, atendimento do petshop, prova da arte, retorno do tutor, agenda)

Avisos que o módulo **Serviços** manda sozinho ao cliente, pelo WhatsApp. O módulo depende da opção **Serviços (assistência técnica)** do plano, ligada por quem fornece a plataforma, e as abas **Configuração**, **Avisos** e **Webhook** são do administrador da empresa (`references/docs/revendedor/recursos/configuracoes-planos.md`).

**Avisos por etapa.** Menu **Serviços** › aba **Avisos** › **Conexão que envia** › ligue o aviso, ajuste o texto › **Salvar** (*"Avisos salvos."*). Os avisos começam desligados. Ao ligar, aparece o texto padrão, que pode ser trocado; **Voltar ao texto padrão** devolve o original. Cada aviso ligado é enviado quando a ordem de serviço chega à etapa dele.

| Aviso (assistência) | Na gráfica | No petshop | O que o artigo acrescenta |
|---|---|---|---|
| **Equipamento recebido** | **Pedido recebido** | **Pet recebido** | Quando a ordem é aberta |
| **Em análise** | **Criação da arte** | **Em avaliação** | |
| **Orçamento enviado** | **Orçamento enviado** | **Orçamento enviado** | Enviado de novo, com o total novo, quando a equipe muda um item ou o desconto de um orçamento já enviado |
| **Orçamento aprovado** | **Orçamento aprovado** | **Orçamento aprovado** | |
| **Orçamento recusado** | **Orçamento recusado** | **Orçamento recusado** | |
| **Aguardando peça** | **Aguardando material** | **Aguardando produto** | |
| **Serviço iniciado** | **Produção iniciada** | **Banho e tosa iniciado** | |
| **Pronto para retirada** | **Pronto para retirada** | **Pet pronto** | Quando o serviço é concluído |
| **Equipamento entregue** | **Pedido entregue** | **Entregue ao tutor** | |
| **Ordem cancelada** | **Pedido cancelado** | **Atendimento cancelado** | |

A gráfica é o **Tipo de negócio** *Gráfica, comunicação visual e personalizados*, escolhido na aba **Configuração**: os avisos ganham o nome e o texto padrão da gráfica. O petshop é o **Tipo de negócio** *Petshop, banho e tosa*: os avisos ganham os nomes do petshop, a lista de variáveis traz também `{{pet}}`, "o pet do atendimento, o mesmo que `{{equipamento}}`" (*"Cada variável vira o dado do atendimento: os é o número do atendimento; pet (ou equipamento), o pet."*), e, no **Pet pronto** e no aviso de entrega, a opção **Mandar junto as fotos que o cliente vê** junta ao aviso as fotos que a equipe marcou com **O cliente vê** no atendimento. No petshop, o botão **Avisar o cliente** é **Avisar o tutor**, e o **Nome do petshop**, da aba **Configuração**, *"Aparece para o tutor nos avisos e nos comprovantes."* (`references/docs/recursos/aba-avisos-em-servicos.md`, `references/docs/recursos/servicos-no-petshop.md`).

| Variável | O que vira |
|---|---|
| `{{cliente}}` | O nome do cliente |
| `{{os}}` | O código da ordem, como **OS-000001** |
| `{{equipamento}}` | O equipamento da ordem |
| `{{situacao}}` | A situação da ordem |
| `{{total}}`, `{{saldo}}` | O total da ordem e o que falta pagar |
| `{{previsao}}` | A previsão de entrega |
| `{{garantia}}` | A data até quando vale a garantia |
| `{{link}}` | O link da página em que o cliente acompanha a ordem |
| `{{motivo}}` | O motivo do cancelamento |
| `{{empresa}}`, `{{pagamento}}` | "A lista da tela traz também"; o artigo não diz o que viram |

Textos padrão do artigo, que servem de modelo de tom e de uso das variáveis: `Olá, {{cliente}}! Recebemos o seu {{equipamento}}. A sua ordem de serviço é a {{os}}. Acompanhe por aqui: {{link}}` (**Equipamento recebido**) e `Boa notícia, {{cliente}}! O seu {{equipamento}} ({{os}}) está pronto para retirada. Falta pagar: {{saldo}}.` (**Pronto para retirada**).

- Cada texto aceita até 1000 letras. Aviso ligado com o texto vazio não salva (*"Escreva o texto do aviso ligado."*).
- **Conexão que envia:** **A da conversa do cliente** usa a conversa que o cliente já tem; as outras opções são as conexões de WhatsApp da empresa. O aviso vai para o telefone da ordem: ordem sem telefone não recebe, e com a conexão desconectada nenhum aviso chega.
- Para conferir: o **Histórico** da ordem registra *"Aviso enviado: Recebido"* ou *"Aviso não enviado (Recebido)"*, com o motivo. Na conversa, o aviso aparece como **Enviado automaticamente** (acima).
- O botão **Avisar o cliente**, na página da ordem, envia na hora o aviso da etapa em que a ordem está, mesmo que ele esteja desligado.

**Prova da arte (só na gráfica).** Na página do pedido, bloco **Prova da arte** › **Enviar prova da arte** › escolha o arquivo › janela **Enviar a prova da arte**. A caixa **Avisar o cliente pelo WhatsApp com o link** abre marcada e mostra o campo **Mensagem**, com o texto padrão `Olá, {{cliente}}! A prova da arte do pedido {{os}} está pronta (versão {{versao}}). Confira e aprove por aqui: {{link}}`. Variáveis da **Mensagem**: `{{cliente}}` (o nome do cliente do pedido), `{{os}}` (o número do pedido), `{{versao}}` (o número da versão da prova), `{{link}}` (a página do pedido, onde o cliente vê a prova) e `{{empresa}}` (o **Nome da gráfica**, da aba **Configuração**). A mudança na **Mensagem** vale só para aquela prova: na versão seguinte, a janela volta com o texto padrão. Administrador, supervisor e atendente enviam. Quando o aviso não é enviado, o **Histórico** do pedido diz o motivo, como *"— aviso não enviado: O cliente não tem telefone no pedido."*

**Trazer o tutor de volta (só no petshop).** Desde 16/12/2026 (WS-30.551.0). Menu **Serviços** › aba **Avisos** › seção **Trazer o tutor de volta** › ligue o aviso, ajuste o texto › **Salvar**. Nas palavras da tela, *"Avisos que saem sozinhos depois da entrega, uma vez só por pet e por período, no horário de atendimento da agenda. Não vão a quem pediu para não receber (na ficha do pet). Todos começam desligados."*

| Aviso | Quando sai | Texto padrão |
|---|---|---|
| **Hora do próximo banho** | *"Passado o intervalo do serviço (ou da ficha do pet) desde a última entrega, sem horário marcado."* O intervalo é o **Retorno em (dias)** do serviço, na aba **Produtos e serviços** (*"Vazio: sem aviso."*), ou o **Próximo banho em (dias)** da ficha do pet | `Olá, {{cliente}}! Já faz {{dias}} dias do último banho do {{pet}}. Vamos marcar? {{link}}` |
| **Vacina e antipulgas vencendo** | *"Alguns dias antes do vencimento que está na ficha do pet."*, com quantos dias antes | `Olá, {{cliente}}! A {{vacina}} do {{pet}} vence em {{data}}. Que tal já deixar agendado? {{link}}` |
| **Aniversário do pet** | *"No dia do aniversário (pela data de nascimento da ficha)."* | `Olá, {{cliente}}! Hoje é aniversário do {{pet}}! Toda a equipe da {{empresa}} deseja muitas felicidades.` |

- Variáveis da seção: `{{cliente}}`, `{{pet}}`, `{{dias}}`, `{{link}}`, `{{servico}}`, `{{vacina}}`, `{{data}}`, `{{idade}}` e `{{empresa}}`. O artigo não diz o que cada uma vira: os textos padrão mostram onde entram `{{dias}}`, `{{vacina}}`, `{{data}}` e `{{link}}`.
- Sem o vencimento da vacina e a data de nascimento na ficha do pet, *"o aviso da vacina e o do aniversário não têm de onde partir"*.
- O tutor que pede para não receber fica de fora pela opção **Não enviar os avisos de retorno (o tutor pediu)**, da ficha do pet. Se a **Blacklist** barra esses avisos: **não documentado**.
- A aba **Relatório**, só do administrador, mostra os **Pets que não voltam** (30 a 59, 60 a 89 e 90 dias ou mais). O "chamado de volta num clique" do **Relatório** está só na nota de 16/12/2026, sem texto descrito.

**Agenda dos Serviços.** Aba **Agenda** › **Configurar agenda** › **Avisos pelo WhatsApp**: **Confirmação do horário**, **Horário remarcado**, **Horário cancelado** e **Lembrete antes do horário**, "cada um com o interruptor, o texto e as variáveis". O lembrete é enviado quantas horas antes disser o campo **Lembrete (horas antes)**, de 1 a 168. O artigo não lista as variáveis desses quatro avisos: peça a lista que a tela mostra. No petshop, *"os textos padrão falam do pet"*, como `Olá, {{cliente}}! O {{servico}} do {{pet}} está marcado para {{data}} às {{hora}}…`.

- **Lembrete com os botões Confirmar e Remarcar:** *"Nos canais com botão (API oficial, Instagram, Facebook, Telegram, Chat Externo, WebChat), o lembrete leva os botões: Confirmar deixa o horário Confirmado; Remarcar responde com o link. Nos outros, vai o link do horário."* Os campos **Botão Remarcar** e **Resposta ao Remarcar** trocam o texto do botão e da resposta: são mais dois textos a redigir.
- Na página do horário, aberta pelo link, o cliente tem **Confirmar presença** (o horário passa a **Confirmado**, sem pergunta), **Remarcar** (com a opção de remarcar ligada em **Configurar agenda**) e **Cancelar horário** (`references/docs/recursos/pagina-de-agendamento-do-cliente-nos-servicos.md`). Como a conexão por QR Code não está na lista dos canais com botão, escreva o lembrete de modo que sirva com e sem os botões, sem "toque em Confirmar" (dedução desta skill).

**Não documentado**

- Mustaches (`{{firstName}}`, `{{ms}}`) nesses textos, e o que os campos fazem com um código que não reconhecem.
- O que `{{empresa}}` e `{{pagamento}}` viram nos avisos por etapa, o formato de `{{previsao}}` e `{{garantia}}` e o que `{{motivo}}` mostra num cancelamento sem motivo.
- O texto padrão dos avisos por etapa da gráfica e do petshop (o artigo só dá os nomes; a nota de 16/12/2026 diz que, no petshop, "os avisos falam do banho e tosa") e os avisos no tipo **Balanças comerciais e industriais** (a nota de 30/11/2026, WS-30.305.0, não fala dos avisos: `references/docs/recursos/atualizacoes-2026-11-30.md`; o artigo Serviços nas Balanças está fora desta cópia).
- No **Trazer o tutor de volta**: o que cada variável vira (o formato de `{{data}}` e de `{{idade}}`, e a página que `{{link}}` abre), o tamanho máximo e por qual conexão o aviso sai.
- As variáveis e o tamanho máximo dos avisos da agenda dos Serviços, do **Botão Remarcar** e da **Resposta ao Remarcar**, e o tamanho máximo da **Mensagem** da prova da arte.
- Conexão oficial: janela de 24 horas e modelo aprovado. Pela regra geral (seção 9), mensagem comum fora da janela não é entregue: avise e peça um teste.

### Tarefas e Projetos

Avisos ao cliente com um texto só para a empresa toda, escrito pela gestão. Cada tarefa escolhe se avisa; nos projetos, avisa a situação que estiver ligada.

| | Tarefas | Projetos |
|---|---|---|
| Onde fica | Menu **Tarefas** › botão **Avisos ao cliente**, do administrador | Menu **Projetos** › **Avisos ao cliente**, de administrador e supervisor |
| O que se redige | Duas mensagens: **Quando a tarefa é criada** e **Antes do horário** | A **Mensagem** de cada situação ligada em **Avisar quando entrar em "…"** |
| Tamanho | Até 2.000 caracteres cada | Até 2.000 caracteres |
| Texto sugerido | `{{ms}}, {{cliente}}! Está marcado: {{tarefa}}, {{quando}}.` e `{{ms}}, {{cliente}}! Lembrete: {{tarefa}} começa {{quando}}.` | `{{ms}}, {{cliente}}! Seu projeto {{projeto}} agora está na situação {{situacao}}.` |
| Variáveis | As da tabela dos Links, acima, menos `{{local}}`: `{{cliente}}`, `{{tarefa}}`, `{{data}}`, `{{hora}}`, `{{quando}}`, `{{responsavel}}` e `{{link}}` (o link da videochamada, quando a tarefa tem uma sala de reunião) | `{{projeto}}` (o nome do projeto), `{{situacao}}` (a situação em que entrou), `{{cliente}}`, `{{responsavel}}` e `{{prazo}}` (como *30/11/2026*) |
| Mustaches | `{{ms}}` e `{{firstName}}` | `{{ms}}` e `{{firstName}}` |
| Quando sai | Na tarefa com **Avisar o cliente pelo WhatsApp** ligado: **Avisar ao criar a tarefa** e **Avisar antes do horário** (**60 min antes (o lembrete)**, **15 minutos**, **30 minutos**, **1 h**, **2 h**, **3 h** ou **1 dia antes**). Tarefa sem horário só tem o aviso ao criar | Quando o projeto entra na situação. Mover para a situação em que já está não envia de novo; se sai e volta, envia outra vez |
| Por onde sai | Só WhatsApp. **Enviar pela conexão** vazio: pela conversa do cliente (ou pela conexão padrão). Contato do Messenger ou do Instagram não recebe | **Enviar pela conexão** lista as conexões ativas; vazio, pela conversa do cliente (a aberta, a última ou a Conexão padrão). Cliente sem telefone não recebe |
| Conexão oficial | O artigo só cita o modelo no aviso de erro (*"Preencha as duas mensagens (e o modelo completo, se escolheu um)."*) | **Usar um modelo aprovado da API oficial**: fora da janela de 24 horas, só por modelo aprovado (aí se redige o template, seção 2); por QR Code, vale a **Mensagem** |

- Os **Avisos das minhas tarefas no WhatsApp** (lembrete e resumo do dia, no **Perfil** de cada pessoa) vão para a própria equipe, e as notas de 20 e 21/11/2026 não descrevem texto editável neles (`references/docs/recursos/atualizacoes-2026-11-20.md`, `references/docs/recursos/atualizacoes-2026-11-21.md`).
- Projetos, respostas das perguntas: cada pergunta do modelo de projeto vira uma variável, como `{{campo_numero_de_convidados}}`, que a **Mensagem** troca pela resposta daquele projeto. Ela aparece embaixo da pergunta, no modelo, e na linha **Das perguntas dos modelos** da janela **Avisos ao cliente**, com o nome da pergunta entre parênteses, como `{{campo_local}}` (Local). Copie de lá: escrita sem o `campo_` na frente, a variável sai vazia (`references/docs/recursos/avisos-ao-cliente-em-projetos.md`).
- **Lista de Convidados** do projeto: o convite do evento tem a sua caixa de mensagem e variáveis próprias (`{{nome}}`, `{{evento}}`, `{{link}}`), na seção 8.
- **Sessões** do projeto: a confirmação da sessão marcada e o lembrete antes do horário são ligados em cada sessão e usam os textos dos avisos ao cliente das Tarefas (coluna Tarefas, acima), sem campo de texto próprio descrito (`references/docs/recursos/avisos-ao-cliente-em-projetos.md`).
- **Parcelas a receber** do projeto: na página do projeto, bloco **Parcelas a receber** › **Avisos ao cliente**, com **Lembrar antes do vencimento** (**Dias antes**) e **Avisar o atraso** (**Dias depois do vencimento** e **Repetir a cada (dias)**; com **0**, uma vez só), cada aviso com o seu **Texto (vazio = o padrão)**. Variáveis: `{{projeto}}`, `{{cliente}}`, `{{parcela}}`, `{{valor}}`, `{{vencimento}}`, `{{link}}`, `{{diasDeAtraso}}` e `{{ms}}`. Texto padrão do lembrete: `{{ms}}, {{cliente}}! Lembrete: a parcela {{parcela}} do projeto {{projeto}}, de {{valor}}, vence em {{vencimento}}. {{link}}`. Vão pelo WhatsApp, das 9h às 20h, pela mesma conexão dos avisos do projeto; são um ajuste da empresa, valem para as parcelas de todos os projetos, e só administrador e supervisor configuram. O que cada variável vira (em especial `{{link}}`), o texto padrão do aviso de atraso, o tamanho máximo e `{{firstName}}` nesses textos: **não documentado** (`references/docs/recursos/parcelas-a-receber-do-projeto.md`).

**Artigos:** [Atualizações 25/11/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-25) (`references/docs/recursos/atualizacoes-2026-11-25.md`), [Links de agendamento](https://clihelper.chatmasterveloz.com/docs/links-de-agendamento) (`references/docs/recursos/links-de-agendamento.md`), [Avisos ao Cliente em Tarefas](https://clihelper.chatmasterveloz.com/docs/avisos-ao-cliente-em-tarefas) (`references/docs/recursos/avisos-ao-cliente-em-tarefas.md`), [Atualizações 17/11/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-17) (`references/docs/recursos/atualizacoes-2026-11-17.md`), [Atualizações 20/11/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-20) (`references/docs/recursos/atualizacoes-2026-11-20.md`), [Atualizações 21/11/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-21) (`references/docs/recursos/atualizacoes-2026-11-21.md`), [Aba Confirmação em Cadastros do Consultório](https://clihelper.chatmasterveloz.com/docs/aba-confirmacao-em-cadastros-do-consultorio) (`references/docs/recursos/aba-confirmacao-em-cadastros-do-consultorio.md`), [Permissões Consultório](https://clihelper.chatmasterveloz.com/docs/permissoes-consultorio) (`references/docs/recursos/permissoes-consultorio.md`), [Aba Avisos em Reservas](https://clihelper.chatmasterveloz.com/docs/aba-avisos-em-reservas) (`references/docs/recursos/aba-avisos-em-reservas.md`), [Agenda de reservas](https://clihelper.chatmasterveloz.com/docs/agenda-de-reservas) (`references/docs/recursos/agenda-de-reservas.md`), [Lista de Espera das Reservas](https://clihelper.chatmasterveloz.com/docs/lista-de-espera-das-reservas) (`references/docs/recursos/lista-de-espera-das-reservas.md`), [Permissões Reservas](https://clihelper.chatmasterveloz.com/docs/permissoes-reservas) (`references/docs/recursos/permissoes-reservas.md`), [Aba Avisos em Serviços](https://clihelper.chatmasterveloz.com/docs/aba-avisos-em-servicos) (`references/docs/recursos/aba-avisos-em-servicos.md`), [Prova da Arte nos Serviços](https://clihelper.chatmasterveloz.com/docs/prova-da-arte-nos-servicos) (`references/docs/recursos/prova-da-arte-nos-servicos.md`), [Agenda dos Serviços](https://clihelper.chatmasterveloz.com/docs/agenda-dos-servicos) (`references/docs/recursos/agenda-dos-servicos.md`), [Serviços no Petshop](https://clihelper.chatmasterveloz.com/docs/servicos-no-petshop) (`references/docs/recursos/servicos-no-petshop.md`), [Trazer o Tutor de Volta](https://clihelper.chatmasterveloz.com/docs/trazer-o-tutor-de-volta) (`references/docs/recursos/trazer-o-tutor-de-volta.md`), [Ficha do Pet](https://clihelper.chatmasterveloz.com/docs/ficha-do-pet) (`references/docs/recursos/ficha-do-pet.md`), [Página de Agendamento do Cliente nos Serviços](https://clihelper.chatmasterveloz.com/docs/pagina-de-agendamento-do-cliente-nos-servicos) (`references/docs/recursos/pagina-de-agendamento-do-cliente-nos-servicos.md`), [Atualizações 16/12/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-16) (`references/docs/recursos/atualizacoes-2026-12-16.md`), [Avisos ao Cliente em Projetos](https://clihelper.chatmasterveloz.com/docs/avisos-ao-cliente-em-projetos) (`references/docs/recursos/avisos-ao-cliente-em-projetos.md`), [Parcelas a Receber do Projeto](https://clihelper.chatmasterveloz.com/docs/parcelas-a-receber-do-projeto) (`references/docs/recursos/parcelas-a-receber-do-projeto.md`), [Atualizações 29/11/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-29) (`references/docs/recursos/atualizacoes-2026-11-29.md`), [Atualizações 30/11/2026](https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-30) (`references/docs/recursos/atualizacoes-2026-11-30.md`).
