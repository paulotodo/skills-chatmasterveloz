# Receita: colocar o GPT Assistant no ar pelo painel

Sequência que junta, na ordem de execução, o que está espalhado por vários artigos. Use-a para montar o passo a passo da entrega, pulando o que a pessoa já fez. Os nomes de menu, de campo e de botão que aparecem aqui foram conferidos nos artigos e podem ser usados sem reabri-los. Abra o artigo da etapa quando a pessoa perguntar algo que este resumo não cobre, quando a tela dela for diferente do descrito, ou para copiar o link da linha **Fonte** (o índice `references/docs/INDICE.md` traz o link de cada artigo).

O que é fato documentado, recomendação da skill ou ponto não documentado está explicado em `references/comandos-e-capacidades.md`; aqui fica o procedimento.

Quem executa: o perfil **Administrador**. Os menus **Prompts OPEN.AI**, **Setores & Chatbot**, **Conexões** e **Integrações** só aparecem para ele (`references/docs/recursos/tipos-de-perfil.md`).

## Etapa 1: pré-requisitos

Artigos: `references/docs/recursos/pre-requisitos-ia.md`, `references/docs/recursos/token-openai.md`.

1. No painel, menu **Integrações**, olhar o card **OPEN.AI**. Se ele avisar "A inteligência artificial desta conta usa a chave da plataforma. Não é preciso cadastrar uma chave aqui.", não há token a criar nem a colar: pule os passos 2 e 3.
2. Criar o token na OpenAI: em https://platform.openai.com, entrar, ir em Dashboard > API Keys, criar uma nova chave (Create New Secret Key), dar um nome, copiar o token e guardar em local seguro.
3. No card **OPEN.AI**, colar a chave no campo **Token OpenAI**. Cada campo grava sozinho, sem botão Salvar; o campo esconde a chave, com o botão **Mostrar a chave**. **Model OpenAI** e **Idioma OpenAI** ficam vazios para manter o padrão.

Se um recurso de IA não aparecer para a pessoa, o artigo Pré-Requisitos IA manda falar com o suporte do Chat Master Veloz: cada recurso aparece por uma condição própria da conta, e alguns ficam só com o administrador. Essa condição é uma opção do plano da empresa, ligada por quem fornece a plataforma; para o assistente são duas, **AI** e **GPT Assistant**, e o nome das outras está em "O que libera cada recurso de IA", adiante.

A OpenAI cobra o consumo na conta dona da chave em uso: a da empresa, com o token que ela cadastra; a conta dona da chave da plataforma, quando o card avisa que a conta usa essa chave (`references/docs/recursos/token-openai.md`, `references/docs/revendedor/recursos/configuracoes-tokens-de-ia.md`). Quem escolhe entre as duas é quem administra a instância, empresa por empresa. Com chave própria e o **Token OpenAI** vazio, os recursos de IA aparecem na tela, mas não funcionam (`references/docs/revendedor/recursos/como-habilitar-inteligencia-rtificial.md`). A chave dá acesso à parte financeira da conta: não peça a chave; se a pessoa colar no chat, recomende gerar outra.

No mesmo menu, o card **Provedor de IA** escolhe "qual serviço de IA responde os prompts de chat" (`references/docs/recursos/provedor-de-ia.md`). Para usar a OpenAI, ele fica em **OpenAI**, que "mantém o comportamento atual", e o **Modelo** e a **Chave de API do provedor** não são obrigatórios: "Na OpenAI vale o modelo padrão e a chave da seção OpenAI, acima." Com outro provedor, o **Modelo** e a **Chave de API do provedor** são obrigatórios, e o card guarda uma chave só: ao trocar de provedor, cole a chave do novo.

## Etapa 2: Setores

Artigos: `references/docs/recursos/aba-geral-em-setores-e-chatbot.md`, `references/docs/recursos/visao-geral-setores-e-chatbot.md`, `references/docs/recursos/aguardando-x-atendendo.md`.

A skill recomenda dois Setores, o da IA e o da equipe, sem prompt: o artigo Tipo Prompt avisa que, se o Setor de transbordo tiver prompt, a IA continua respondendo (`references/comandos-e-capacidades.md`, seção 6).

1. Menu **Setores & Chatbot** › **ADICIONAR SETOR** (ou o lápis de um Setor existente).
2. Preencher **Nome**, **Ordenação do BOT** e **Cor**, que são obrigatórios, e clicar em **Adicionar** (Setor novo) ou **Salvar** (Setor existente).
3. No card do Setor da IA, conferir os selos: ele não deve ter outro motor de automação (**FlowBuilder Nativo**, **Chatbot**). A tela aceita dois sem avisar, e aí fica difícil prever qual responde.
4. No Setor da equipe, conferir duas coisas: que não tem o selo **Prompt GPT** e que há atendentes nele. O artigo da aba Geral indica como próximo passo "Cadastrar quem atende este Setor, no menu **Equipe › editar o usuário**", e o artigo Aguardando x Atendendo avisa que o atendente só vê em Aguardando os atendimentos dos Setores em que tem permissão. Sem ninguém no Setor, a transferência da IA cai em uma fila que ninguém enxerga.

## Etapa 3: tags (se o prompt usa tag)

Artigo: `references/docs/recursos/visao-geral-tags.md`.

1. Menu **Tags** › **+ NOVA TAG** para criar a que faltar.
2. A janela **COMANDOS DA IA** escolhe a tag pelo nome (etapa 5). O **ID** que aparece no lado direito de cada tag só serve para conferir o bloco inserido.

## Etapa 4: criar o assistente

Artigos: `references/docs/recursos/tipo-prompt.md`, `references/docs/recursos/base-de-conhecimento-do-gpt-assistant.md`.

Menu **Prompts OPEN.AI** › **Adicionar Prompt**. A coluna "valor para o caso comum" é recomendação desta skill, sempre dentro do que o artigo permite; diga isso à pessoa e ajuste depois dos testes.

| Campo | O que o artigo diz | Valor para o caso comum e a razão |
|---|---|---|
| **Tipo** | **Prompt** (o tipo Agente OpenAI aparece desativado) | **Prompt** |
| **Nome** | Rótulo do assistente; assina as respostas da IA na conversa | Um nome que o cliente possa ler, como "Lia" ou "Assistente Virtual": a conversa mostra "Lia (IA)" |
| **Gatilho para Acionar em Grupos** | Só para uso em grupo | Vazio, salvo uso em grupo (fim deste arquivo) |
| **Prompt** | Recebe as instruções | O texto entregue, colado inteiro |
| **Modelo da IA** (antes **GPT Model**) | A primeira opção, **Modelo do provedor**, mostra entre parênteses o modelo que vale para a empresa; com a OpenAI, a lista traz os modelos da conta dona da chave e sugere o "gpt-4o-mini": qualidade e agilidade com custo baixíssimo. A lista traz só os modelos de conversa da conta, em ordem alfabética, e os mais novos, como os da família GPT-5, também respondem, sem mudar o prompt (a família GPT-6, só na nota de 14/12/2026). Pela nota de 14/12 a lista trazia também modelos de imagem, de voz e de programação, e com eles o cliente ficava sem resposta | "gpt-4o-mini", por ser a sugestão do artigo. Se ele não aparecer na lista, peça à pessoa que diga quais opções aparecem, em vez de indicar um nome que pode não existir na tela dela. Em prompt que já existia, confira que o modelo escolhido é de conversa |
| **Interpretar imagens e arquivos** | Opção logo abaixo de **Modelo da IA** (a nota de 01/12/2026 dizia logo abaixo do campo **Prompt**). Ligada, a IA lê as fotos, os PDFs, os documentos do Word, as planilhas e os textos que o cliente envia e responde sobre eles; desligada, responde que não tem acesso ao arquivo. Para as fotos, o modelo escolhido precisa aceitar imagens. Na janela **Adicionar Prompt** já abre ligada; no prompt que já existia, pode estar desligada | Ligada, como vem no prompt novo, quando faz sentido o cliente mandar foto ou arquivo (o pedido, um comprovante); nesse caso o prompt diz o que a IA faz com eles. Em prompt que já existia, conferir e ligar à mão |
| **Quem lê os arquivos** | Aparece com **Interpretar imagens e arquivos** ligada (logo abaixo dela, pela nota de 13/12/2026, versão WS-30.499.0). **O próprio modelo do prompt**: a plataforma tira o texto do PDF, e a foto vai ao modelo, que precisa aceitar imagens; o PDF digitalizado não tem texto para ler, e a IA explica isso ao cliente e pede outro formato. **Mistral OCR (PDFs e fotos)**: lê também o PDF digitalizado e o texto das fotos e entrega o texto ao modelo, que não precisa aceitar imagens; "Foto sem texto segue como imagem." Ao escolhê-lo, aparece o campo **Chave de API da Mistral**, com o botão **GRAVAR CHAVE**; a chave vale para todos os prompts da empresa e, gravada, ninguém a vê. Sem ela, a tela avisa "Falta a chave da Mistral: sem ela, os arquivos são lidos como de costume.", e o **Registro da IA** marca a resposta com o **Aviso da plataforma** | **O próprio modelo do prompt**. **Mistral OCR** quando o cliente manda PDF digitalizado ou foto com texto, ou quando o modelo escolhido não aceita imagens, e só com a chave da Mistral gravada. O artigo não diz se essa chave é a mesma do card **Provedor de IA** |
| **Setor para Atendimento Humano (Transbordo)** | Setor para onde o GPT transfere quando solicitado um atendimento humano; obrigatório ("Informe o setor") | O Setor da equipe, sem prompt |
| **Mensagem de Transbordo** | Mensagem enviada quando o GPT entende que deve transferir; vazia, vai "Aguarde enquanto transfiro para um atendente..." | Uma frase curta que diga quem continua a conversa e o horário da equipe |
| **Base de conhecimento** | A base que o prompt consulta antes de responder, ou **Nenhuma** | **Nenhuma** quando as informações cabem no prompt; uma base quando há material longo (tabela de preços, perguntas frequentes). Como criar: logo abaixo |
| **Voz** | **Texto** ou voz de uma IA (custo extra, Microsoft Azure) | **Texto**, com **Chave da API de Voz** e **Região de Voz** vazias |
| **Temperatura** | De 0 a 2; perto de 0, mais fiel ao prompt. Aceita casa decimal, como 0,3; fora da faixa, o prompt não é salvo | **0,5**. O artigo não dá um número; mais perto de 0 a IA segue mais o prompt e as instruções dos comandos. Se as respostas saírem duras ou repetitivas nos testes, suba um pouco |
| **Tokens** | Limite máximo de texto gerado na resposta; entre 500 e 1000 para começar; não aceita 0. A resposta que bate no limite chega ao cliente até a última linha inteira, e o **Registro da IA** avisa, na caixa **Aviso da plataforma**. Nos modelos novos que pensam antes de escrever, a plataforma dá uma folga além deste campo, e a resposta pode passar do limite. Para a lista de produtos da IA que vende pelo PDV, 800 ou mais | **500**. O prompt pede mensagens curtas, e esse é o piso da faixa do artigo. Com a IA que vende pelo PDV, **800** ou mais, como pede o artigo dela. Se alguma resposta vier incompleta, suba |
| **Máximo de mensagens no Histórico** | Últimas mensagens guardadas para o contexto; entre 10 e 20 | **20** quando há coleta de dados (a IA precisa lembrar o que o cliente disse no começo até a confirmação); **10** quando é só tirar dúvidas |
| **Dividir a resposta em várias mensagens** | Ligada, a IA escreve parágrafos curtos, cada um numa mensagem, com um pequeno intervalo, sem cortar frase e com a lista inteira numa mensagem; até 6 mensagens por resposta, e a última junta o restante. Desligada, a resposta chega numa mensagem só. Vale só para este prompt. O artigo não diz em que estado a opção vem. As partes que faltam param quando o cliente escreve no meio, e a IA responde à mensagem nova, ou quando alguém da equipe aceita o atendimento ou escreve nele | Desligada até o roteiro de testes passar: nenhum texto diz como a divisão convive com os comandos. Se a empresa quiser mensagens curtas, ligar depois e repetir os testes de comando (`references/comandos-e-capacidades.md`, seção 2) |

A janela grava com **Salvar** (**Adicionar**, no prompt novo).

**Base de Conhecimento (opcional).** Menu **Prompts OPEN.AI** › **BASE DE CONHECIMENTO** › **NOVA BASE**: preencher **Nome da base** e clicar em **SALVAR**; abrir a base e acrescentar cada informação em **NOVO ITEM** (**Título** e **Conteúdo**; o título pesa mais na busca, então use as palavras que o cliente usaria) ou em **ENVIAR ARQUIVO** (.pdf, .docx, .txt, .md ou .csv, um por vez; confira o texto extraído antes de salvar). Depois, escolher a base no campo **Base de conhecimento** do prompt e salvar. Com base, o prompt ainda precisa da regra de não inventar e de transferir o que não estiver escrito.

## Etapa 5: inserir os comandos pela janela COMANDOS DA IA

Artigo: `references/docs/recursos/comandos-gpt-assistant.md`. O que está e o que não está documentado sobre a janela: `references/comandos-e-capacidades.md`, seções 3 a 5.

Ordem única: os marcadores de dados do negócio são preenchidos antes de colar; o prompt pode ir ao painel levando só os marcadores de comando, que se trocam lá, pela janela **COMANDOS DA IA**; o `--final` roda na versão definitiva, que é a que a pessoa devolve depois do **INSERIR NO PROMPT**, antes dos testes.

Cada marcador de comando do prompt entregue diz o que escolher na janela e o texto de **Quando a IA deve fazer isso**. Roteiro para passar à pessoa (documentado no artigo):

1. Cole o prompt no campo **Prompt**, com os dados do negócio já preenchidos e ainda com os marcadores de comando.
2. Na janela do prompt, clique em **COMANDOS DA IA**.
3. Em **O que a IA deve fazer**, escolha o comando do marcador; em **Quando a IA deve fazer isso**, cole o texto do marcador; preencha os campos do comando (o Setor, o operador ou a tag pelo nome; no de agenda, **Tipo do compromisso** e **Duração (minutos)**). Nos comandos que pedem Setor, pessoa ou tag, o **INSERIR NO PROMPT** só fica ativo depois dessa escolha.
4. Confira a prévia e clique em **INSERIR NO PROMPT**: a instrução entra no fim do campo **Prompt**, numa seção com o nome do comando, e a tela avisa "Instrução adicionada ao prompt".
5. Apague do texto a linha do marcador que acabou de inserir. A lista de situações em que transferir continua no prompt.
6. Repita para cada marcador de comando. No fim, não pode sobrar nenhum `[[` no texto.
7. Clique em **Salvar** na janela do prompt (**Adicionar**, no prompt novo): o comando só vale depois disso.
8. Copie o texto final do campo **Prompt** e cole aqui, para a conferência final (`--final`) antes dos testes.

Quem preferir não editar o texto pode, depois do passo 4, colar aqui o trecho que o painel inseriu, e você devolve o prompt final sem os marcadores.

## Etapa 6: ligar o assistente ao Setor

Artigos: `references/docs/recursos/tipo-prompt.md`, `references/docs/recursos/aba-geral-em-setores-e-chatbot.md`.

1. Menu **Setores & Chatbot** › editar o Setor da IA › aba **Geral**.
2. No campo **Prompt OPEN.AI (ChatGPT)**, escolher o assistente criado.
3. Se os clientes mandam áudio, ligar **Ativar Transcrição de Áudio**: com prompt no Setor, a IA responde ao que foi falado.
4. Clicar em **Salvar**. O card do Setor passa a mostrar o selo **Prompt GPT**.

## Etapa 7: saudação do Setor da IA

Artigos: `references/docs/recursos/aba-mensagens-em-setores-e-chatbot.md`, `references/docs/recursos/tipo-prompt.md`.

O artigo Tipo Prompt recomenda estimular o cliente a escrever depois que a conversa chega ao Setor do assistente. A exceção é o botão: quando o cliente toca numa opção do bloco **Botões** do fluxo e o fluxo passa o atendimento ao Setor da IA, ela responde logo ao que ele tocou, sem o cliente escrever. A **Mensagem de saudação** do Setor é o texto que o cliente recebe ao chegar pela Conexão.

1. No mesmo cadastro do Setor, aba **Mensagens**, campo **Mensagem de saudação**.
2. Escrever uma saudação curta que termine pedindo ao cliente que conte o que precisa, e clicar em **Salvar**.

## Etapa 8: testar antes de abrir ao público

Use `assets/plano-de-testes.md`. A seção "Como levar a conversa de teste ao Setor da IA" dá a rota que não mexe na Conexão. Cada resposta do teste fica no menu **Registro da IA**, com o que a IA leu, as instruções que seguiu e as consultas que fez (`references/docs/recursos/registro-da-ia.md`).

## Etapa 9: fazer as conversas chegarem ao Setor da IA

| Caminho | Como | Artigo |
|---|---|---|
| A Conexão aponta só para o Setor da IA | Menu **Conexões** › editar a Conexão › aba **Setores & Tempos** › em **Setores**, marcar apenas o Setor da IA › **Salvar**. O artigo diz que, com um único Setor, a conversa vai direto para ele. | `references/docs/recursos/setor-unico-com-fluxo-automatico.md` |
| Menu de Setores | Na mesma aba, marcar dois ou mais Setores: o cliente recebe o menu e escolhe. A **Mensagem de saudação** da Conexão passa a ser obrigatória. | `references/docs/recursos/chatbot-e-menu-de-setores-na-conexao.md` |
| Fluxo do FlowBuilder | O bloco **GPT Assistant (OpenAI)** leva a conversa ao Setor com assistente; é o caminho que os artigos GPT Assistant e Tipo Prompt recomendam. O bloco **Agente de IA** é outra coisa: a IA conversa só numa etapa do fluxo, com o mini prompt do próprio bloco, e devolve a conversa ao fluxo, em vez de entregar o atendimento à IA do Setor. O desenho do fluxo é da skill `cmv-flowbuilder`. | `references/docs/recursos/bloco-gpt-assistant-openai.md`, `references/docs/recursos/bloco-agente-de-ia.md` |

Recomendação desta skill ao mudar a Conexão: anotar antes quais Setores estavam marcados em **Setores & Tempos**, para poder voltar atrás, e fazer a troca em horário de pouco movimento.

## Opcional: usar o assistente em um grupo

Artigos: `references/docs/recursos/gpt-assistant-em-grupos.md`, `references/docs/recursos/gerenciamento-de-grupos-em-configuracoes.md`; do revendedor, `references/docs/revendedor/recursos/como-habilitar-gpt-assistant-em-grupos.md` e `references/docs/revendedor/recursos/configuracoes-editar-empresa.md`.

Antes do gatilho, o grupo precisa entrar na plataforma como atendimento. Há até três travas de grupo, em telas diferentes, e cada documentação cita só duas:

| Trava | Onde fica | Quem cita |
|---|---|---|
| **Bloquear Grupos** do cadastro da empresa: "ligado, mensagens de grupo não viram atendimento nesta empresa" | **Configurações › Empresas** › abrir a empresa › aba **Configurações**, tela de quem administra a instância (Super Admin) | Revendedor |
| **Ignorar Mensagens de Grupos**: **Ativado** descarta as mensagens de grupo | **Configurações › Opções › Atendimento**, seção **Gerenciamento de Grupos**, no painel da empresa | Central e revendedor |
| **Bloquear Grupos** de cada Conexão: precisa estar desmarcado | **Conexões › editar a Conexão › aba Geral**, no painel da empresa | Central |

Nenhum artigo diz as três juntas nem como se combinam: peça para conferir as três e não afirme qual vence. O cliente só alcança as duas últimas; se elas estão liberadas e o grupo não entra, a primeira é com quem fornece a plataforma (o suporte).

1. Menu **Prompts OPEN.AI**, ao criar ou editar o prompt, preencher **Gatilho para Acionar em Grupos** (a tela orienta "Exemplo: #meubot | Evite usar @"). Vazio, o prompt escolhido no contato do grupo responde sem ser chamado.
2. Escolher quem responde: menu **Contatos** › editar o contato do grupo › campo **Prompt OPEN.AI (ChatGPT)**; ou deixar o contato sem prompt e transferir o atendimento do grupo, que chega sem Setor, para um Setor com prompt, ou escolher esse Setor no campo **Setor padrão para grupos** da Conexão (aba **Setores & Tempos**, logo abaixo de **Setores**: os atendimentos em grupo da conexão entram em **Aguardando** nele; o grupo que já esperava sem Setor só entra no Setor escolhido quando volta a falar) (aí a IA só responde às mensagens que começam com o gatilho).
3. No grupo, começar a mensagem com o gatilho: `#meubot quanto custa a entrega?`. Gatilho no fim da frase não chama a IA.

## Opcional: a IA vende pelo catálogo do PDV

Artigo: `references/docs/recursos/ia-que-vende-pelo-pdv-em-configuracoes.md`. O que a IA faz com a opção ligada, o que só está nas notas (28/11, 04/12 e 08/12/2026) e o que não está documentado: `references/comandos-e-capacidades.md`, seção 10.

1. Menu **Configurações › Opções › Vendas**, seção **IA que vende pelo PDV**, logo depois da seção **PDV**; o atalho **Opções do PDV**, no fim do menu do PDV, abre a mesma aba. Ela só aparece quando o **PDV** faz parte do plano. A nota de 26/11/2026 ainda põe a seção na aba **Automação**: se não estiver em **Vendas**, olhe lá.
2. **A IA do atendimento vende pelo catálogo do PDV:** **Sim**. Vem em **Não**.
3. **A IA confirma o pedido sozinha:** em **Não**, o pedido fica em rascunho e a equipe recebe uma nota interna no atendimento para conferir e confirmar; em **Sim**, a IA confirma depois do sim do cliente e o estoque é baixado. Recomendação desta skill: começar em **Não**.
4. Só com **Sim** no passo 3, **Link de pagamento depois de confirmar:** uma das contas configuradas no PDV, que envia a cobrança; **Igual a "Enviar o link de pagamento ao confirmar o pedido"**, para a IA seguir a regra da equipe, a conta escolhida nessa opção da seção **PDV** (em **Não enviar (pelo botão Gerar link)**, a IA não envia link); ou **Não enviar link**, que vale mesmo com uma conta escolhida na opção do PDV. Quando o link não sai, a equipe recebe uma nota interna com os itens e o total para enviar a cobrança.
5. A opção vale para as respostas dos prompts: o atendimento precisa estar no Setor da IA (etapa 6). O preço, o estoque e a foto são os do cadastro do produto no PDV. Com a loja fechada (na hora, fora do horário ou num dia fechado), a IA não vende: diz ao cliente o motivo e quando a loja volta, pelo horário da loja, mesmo que o prompt traga outro. Avisa já na primeira resposta, quando o cliente pergunta se a loja está aberta ao procurar um produto.
6. Horário de funcionamento só no **Cardápio digital**. O mesmo artigo avisa: quando o prompt ou a **Base de conhecimento** do prompt também traz um horário, a IA pode responder por esse texto, sem consultar a loja, e dizer que está fechada num horário em que a loja está aberta. Por isso, no prompt do Setor, tire o horário das informações e da mensagem de transferência (recomendação desta skill, a partir do aviso).
7. No prompt do Setor, **Tokens** em 800 ou mais: é o que o artigo pede para a lista de produtos. Com menos, a resposta pode parar no meio da lista, e o **Registro da IA** avisa que ela bateu no limite. Quando o cliente pede a lista sem dizer o que procura, a IA mostra alguns produtos com o preço e oferece as categorias do catálogo.

## Limites e custos: o que dá para afirmar

- O consumo é cobrado pela OpenAI, na conta dona da chave; tarifas e limites de uso são consultados na conta da OpenAI (`references/docs/recursos/token-openai.md`). Se o card **OPEN.AI** avisar que a conta usa a chave da plataforma, não há chave a cadastrar, e a cobrança cai na conta da OpenAI dona dessa chave (`references/docs/revendedor/recursos/configuracoes-tokens-de-ia.md`).
- **Tokens** e **Máximo de mensagens no Histórico** "impactam diretamente o custo", que é calculado pelo que é processado (histórico mais a última pergunta) e pelo tamanho da resposta; o artigo manda testar os dois campos para otimizar (`references/docs/recursos/tipo-prompt.md`).
- O artigo descreve o "gpt-4o-mini" como opção de custo baixíssimo, e a voz como custo extra, pela Microsoft Azure (`references/docs/recursos/tipo-prompt.md`).
- O assistente responde nos Setores em que foi escolhido e só com o atendimento em **Aguardando**; o mesmo prompt pode ficar em mais de um Setor (`references/docs/recursos/tipo-prompt.md`).
- Cada recurso de IA aparece por uma condição própria da conta (se não aparecer, o caminho é o suporte), e o campo **Prompt OPEN.AI (ChatGPT)** existe "se disponível no seu plano" (`references/docs/recursos/pre-requisitos-ia.md`, `references/docs/recursos/aba-geral-em-setores-e-chatbot.md`). A condição é uma opção do plano, e o nome de cada uma está na seção seguinte.

Valores em dinheiro, preço de plano e limite de mensagens não estão documentados: não cite.

## O que libera cada recurso de IA

Fonte: os artigos do revendedor, em `references/docs/revendedor/recursos/` (os nomes de arquivo desta seção ficam nessa pasta). Use conforme a regra "Dois públicos": ao cliente, diga o nome da opção de plano e que quem liga é quem fornece a plataforma (o suporte), sem mandá-lo a **Configurações › Planos**, **Empresas** ou **Tokens de IA** e sem o link do site do revendedor; ao revendedor, dê o caminho da tela e cite o título e o link da linha **Fonte** do artigo.

As opções ficam em **Configurações › Planos** (`configuracoes-planos.md`). O nome em negrito é o literal da tela.

| Recurso | Opção de plano | Além do plano | Artigo |
|---|---|---|---|
| Base da IA: card **OPEN.AI** no menu **Integrações** e, na janela do Setor, os campos **Prompt OPEN.AI (ChatGPT)** e **Ativar Transcrição de Áudio** | **AI** | A chave da OpenAI (abaixo) | `como-habilitar-inteligencia-rtificial.md` |
| GPT Assistant: menu **Prompts OPEN.AI**, campo **Prompt OPEN.AI (ChatGPT)** no Setor e no contato de grupo, bloco **GPT Assistant** do FlowBuilder | **AI** e **GPT Assistant** | A chave; o assistente criado e vinculado ao Setor | `como-habilitar-gpt-assistant.md` |
| GPT Assistant em grupos | **AI** e **GPT Assistant** | A chave; as travas de grupo ("Opcional: usar o assistente em um grupo") | `como-habilitar-gpt-assistant-em-grupos.md` |
| Análise de Atendimento: **Analisar Atendimento com IA**, **Resumo do período** e o menu **GPT Análises** | **AI** e **GPT Análises** | A chave | `como-habilitar-gpt-analises.md` |
| Transcrição de áudio, pedida pelo atendente ou automática no Setor | **AI** | A chave; na automática, **Ativar Transcrição de Áudio** em cada Setor | `como-habilitar-transcricao-de-audio.md`, `como-habilitar-transcricao-de-audio-automatica.md` |
| Copiloto de mensagens e menu **Sugestão de resposta IA** | **Sugestão de resposta IA** (o card **OPEN.AI**, para quem usa chave própria, vem com **AI**) | Saldo de créditos ou **Ilimitado**; a chave; a permissão **Pode usar sugestão de IA** do usuário | `como-habilitar-sugestao-de-resposta-ia.md`, `configuracoes-tokens-de-ia.md` |
| Menu **Registro da IA** | **AI**, pelo artigo Inteligência Artificial (Como Habilitar), que cita a tela entre os recursos do módulo; o artigo de Planos não a cita | Perfil Administrador da empresa | `como-habilitar-inteligencia-rtificial.md`; a tela, em `references/docs/recursos/registro-da-ia.md` |
| Card **Provedor de IA** | **Provedores de IA** | O administrador da empresa escolhe o serviço no card | `como-habilitar-provedores-de-ia.md` |
| Avaliação pela IA | **Avaliação pela IA** | O administrador da empresa liga **Avaliar os atendimentos pela IA** | `como-habilitar-avaliacao-pela-ia.md` |
| IA que vende pelo PDV (seção **IA que vende pelo PDV**, na aba **Vendas** das Opções) | **PDV** | O administrador da empresa põe **A IA do atendimento vende pelo catálogo do PDV** em **Sim**; o assistente ligado ao Setor (linha do GPT Assistant) | `configuracoes-planos.md`; a seção, em `references/docs/recursos/ia-que-vende-pelo-pdv-em-configuracoes.md` |
| Sistemas da empresa consultados pela IA do atendimento (**Servidores MCP da empresa**) | **MCP (assistentes de IA)** | O administrador da empresa cadastra o servidor e escolhe os prompts e as ferramentas | `configuracoes-planos.md`; o cadastro, em `references/docs/recursos/servidores-mcp-da-empresa.md` |
| Menu **GPT Actions** (uma palavra na conversa vira tarefa, aviso, nota ou envio a outro sistema) | **AI** e **GPT Actions**. Ao ligar o **GPT Actions**, o **GPT Assistant** fica ligado e travado no plano: "Ligado junto com o GPT Actions: é a IA que trabalha o conteúdo." Para desligar o **GPT Assistant**, desligue antes o **GPT Actions** | A chave; o administrador da empresa cria as ações no menu **GPT Actions** | `como-habilitar-gpt-actions.md`, `configuracoes-planos.md`; o uso, em `references/docs/recursos/gpt-actions.md` |
| Copilot da raia, no CRM | **Copilot CRM** | **Versão do CRM** em **v2 — múltiplos funis** | `como-habilitar-copiloto-do-crm.md`; uso em `references/docs/recursos/copilot-da-raia.md` |

Depois de mudar o plano, quem já estava com a plataforma aberta precisa recarregar a página (`configuracoes-planos.md`).

### De quem é a chave da OpenAI

Documentado em `configuracoes-editar-empresa.md`, seção **Chave da OpenAI**:

- Quem administra a instância escolhe, empresa por empresa, em **Configurações › Empresas** › card da empresa › aba **Integrações**: **Chave própria do cliente** (a que a empresa cadastra no card **OPEN.AI**) ou **Chave da plataforma (subsidiada)**. "A chave da plataforma nunca aparece para a empresa."
- A chave da plataforma vale para "a IA que responde no Setor (os prompts), a análise e o resumo do atendimento, o Copiloto de mensagens, a transcrição de áudio pedida pelo atendente e a IA nas gravações das chamadas". A chave que a empresa já tinha fica guardada e volta a valer quando a da plataforma é tirada.
- **Chave da plataforma salva e inválida.** "O **SALVAR CHAVE** aceita uma chave no formato da OpenAI mesmo que ela não funcione. Com uma chave assim salva, a IA que responde no Setor fica calada e as gravações das chamadas ficam sem transcrição, até a chave ser trocada ou tirada." A empresa não vê essa chave nem tem onde corrigi-la: quem troca (**SALVAR CHAVE**) ou tira (**TIRAR A CHAVE DA PLATAFORMA**) é quem administra a instância. Para o cliente, o caminho é o suporte, que é também o que a Central diz (`references/docs/recursos/token-openai.md`).
- **Chave própria e Token OpenAI vazio.** Os recursos de IA aparecem na tela, mas não funcionam: a IA do Setor não responde ao cliente, e o **Analisar Atendimento com IA** grava a nota "Não foi possível analisar o atendimento: nenhum provedor de IA está configurado na empresa." (`como-habilitar-inteligencia-rtificial.md`).

### Créditos do Copiloto

Documentado em `configuracoes-tokens-de-ia.md` e `como-habilitar-sugestao-de-resposta-ia.md`:

- O crédito é uma moeda da plataforma para medir e limitar o uso: "o crédito não paga a IA". Quem paga a OpenAI é a conta dona da chave em uso.
- Quem recarrega é quem administra a instância, em **Configurações › Tokens de IA**, no **+** da linha da empresa (**Recarregar tokens**). Para o cliente, a Central diz "Para recarregar, fale com o suporte" (`references/docs/recursos/sugestao-de-resposta-ia.md`).
- "Não há ciclo mensal: o que você credita vale até acabar." O saldo não se renova sozinho.
- "O saldo trava só o Copiloto de mensagens e o Concatenador de Mensagens no modo Com IA." A transcrição de áudio, o resumo e a análise de atendimento não descontam crédito.
- "A empresa recém-habilitada começa com saldo **zero**, e o saldo vale também com a chave da plataforma": sem crédito e sem **Ilimitado**, o botão aparece e o cliente recebe o aviso de créditos esgotados.
- Cada uso desconta o **Custo sugestão** ou o **Custo melhoria** da empresa, que vêm em 1 e aceitam de 0 a 1000.
- **Ilimitado: duas explicações, em conflito.** O artigo do revendedor diz que é o interruptor **Ilimitado** da linha da empresa, ligado por quem administra a instância, e que o uso desconta do saldo "com a **Chave própria do cliente** ou com a **Chave da plataforma (subsidiada)**". A Central cita o texto que a tela mostra junto do Ilimitado: "Esta empresa usa a credencial de IA dela: o uso não desconta do saldo da plataforma. Os tokens continuam sendo consumidos e cobrados direto pelo provedor de IA." (`references/docs/recursos/sugestao-de-resposta-ia.md`, `references/docs/recursos/copiloto-de-mensagens.md`). Não afirme por que o saldo aparece Ilimitado: diga as duas, cada uma com a fonte, e que só a tela resolve. O que os dois lados confirmam: com Ilimitado não há trava, o uso não entra no extrato e o consumo continua cobrado na conta da OpenAI dona da chave.

### O que os artigos não esclarecem

Diga "não documentado", sem palpite:

- Se a chave da plataforma cobre a Avaliação pela IA e a transcrição automática do Setor. A lista do revendedor só traz "a transcrição de áudio pedida pelo atendente"; a Central fala em "a transcrição de áudio", sem separar as duas.
- Como a chave, própria ou da plataforma, se combina com um Provedor de IA que não seja a OpenAI.
- De que opção de plano ou crédito dependem quatro recursos, que no máximo dizem usar a IA da empresa: a transcrição dos áudios da equipe (**Transcrever os áudios enviados pela equipe**: "Usa a IA da empresa", `references/docs/recursos/conversa-em-configuracoes.md`), o **GERAR COM IA** da **Nova publicação** do Instagram (`references/docs/recursos/posts-do-instagram.md`), a **Resposta pela IA** no comentário do Instagram ("a IA da empresa", `references/docs/recursos/automacoes-do-instagram.md`) e o resumo do atendimento no aviso do Setor ("Usa o provedor de IA da empresa", `references/docs/recursos/mensagens-automaticas-em-configuracoes.md`). Dos dois do Instagram, o que está documentado é o menu: **Posts Instagram** vem com **Instagram INC** ou **Instagram PORTAL**, e **Automações do Instagram**, com **Automação Instagram** junto de um dos dois (`configuracoes-planos.md`); a IA dentro deles, não.
- O que querem dizer os selos "⭐ Módulo AI" e "⭐ Módulo CRM Nativo", no alto dos artigos Como Habilitar, e o que o revendedor precisa contratar por causa deles.
- Qual opção do plano libera o modo **Com IA** do Concatenador de Mensagens. O modo se escolhe em **Conexões** › card da conexão › **Concatenador** e desconta do saldo (`references/docs/recursos/concatenador-de-mensagens.md`); quando aparece com o aviso "requer plano com IA", a Central manda falar com o suporte, e o artigo do revendedor (`references/docs/revendedor/recursos/como-habilitar-concatenador-de-mensagens.md`) não diz qual opção é essa.
- Preço de plano, de crédito e de módulo.

Um descompasso entre os artigos, para não repetir: o Inteligência Artificial (Como Habilitar) manda habilitar só a **AI** e cita análise de atendimento e sugestão de resposta; pelos artigos de cada recurso e pelo de Planos, as duas pedem também **GPT Análises** e **Sugestão de resposta IA**.

## Quando algo não funciona

| Sintoma | O que conferir | Artigo |
|---|---|---|
| Não aparece o menu **Prompts OPEN.AI** | Perfil Administrador (documentado). Se a pessoa já é Administradora, falar com o suporte: cada recurso de IA aparece por uma condição própria da conta, e as telas de IA que não fazem parte do plano deixam de aparecer. O menu vem da opção de plano **GPT Assistant**, "que precisa também do **AI**"; quem liga é quem fornece a plataforma | `references/docs/recursos/tipos-de-perfil.md`, `references/docs/recursos/pre-requisitos-ia.md`, `references/docs/recursos/atualizacoes-2026-11-12.md`, `references/docs/revendedor/recursos/configuracoes-planos.md` |
| A IA não responde | A conversa está no Setor da IA? Está em **Aguardando**? O cliente escreveu depois de a conversa chegar ao Setor? O token está no card **OPEN.AI** (ou o card avisa chave da plataforma)? O card **Provedor de IA** está completo? O **Modelo da IA** é um modelo de conversa? A lista só traz esses desde a versão WS-30.551.0 (nota de 16/12/2026); com modelo de imagem, de voz ou de programação, o cliente fica sem resposta (nota de 14/12/2026). Se a IA parou depois de trocar o modelo, o **Registro da IA** mostra a resposta como *Falhou*, com o aviso "O modelo escolhido não conversa…": volte ao **Modelo do provedor** ou escolha outro da lista (artigo Tipo Prompt). O Setor tem dois motores? Com chave própria e o **Token OpenAI** vazio, os recursos aparecem e a IA do Setor não responde. Se o card avisa chave da plataforma e o resto confere, a chave da plataforma pode estar salva e não funcionar: a IA do Setor fica calada, a empresa não vê essa chave e não corrige sozinha; quem troca ou tira é quem administra a instância (para o cliente, o suporte) | `references/docs/recursos/tipo-prompt.md`, `references/docs/recursos/provedor-de-ia.md`, `references/docs/recursos/atualizacoes-2026-12-14.md`, `references/docs/recursos/atualizacoes-2026-12-16.md`, `references/docs/recursos/visao-geral-setores-e-chatbot.md`, `references/docs/recursos/token-openai.md`, `references/docs/revendedor/recursos/configuracoes-editar-empresa.md`, `references/docs/revendedor/recursos/como-habilitar-inteligencia-rtificial.md` |
| A IA falha e não se sabe por quê | O menu **Erros do Sistema** (só o Administrador o vê) registra o motivo das falhas da IA, com o recurso e o atendimento, como "o provedor recusou a chave de acesso" ou "o modelo escolhido não é de conversa". No menu **Registro da IA**, o filtro **Situação** em *Falhou* lista as respostas que não chegaram ao cliente, com o erro que o provedor devolveu | `references/docs/recursos/provedor-de-ia.md`, `references/docs/recursos/tipos-de-perfil.md`, `references/docs/recursos/registro-da-ia.md` |
| A IA respondeu algo inesperado, ou não se sabe de onde veio a resposta | Menu **Registro da IA** (só o Administrador): achar a resposta pelos filtros (**Nº do atendimento**, **Prompt**, **Buscar na resposta**) e clicar na linha. **1. Leu as mensagens da conversa** mostra o que a IA leu; **VER AS INSTRUÇÕES**, o texto inteiro que ela recebeu, com o prompt e a base de conhecimento; **3. Fez consultas aos sistemas**, o que pediu e o que recebeu; **EXPLICAR O MOTIVO** pede a explicação à IA. Os registros duram 90 dias e não trazem as respostas de antes da chegada da tela (versão WS-30.343.0). A resposta **Descartada** foi preparada e não enviada, porque o cliente escreveu de novo antes: a que ele recebeu, a tudo junto, está em outra linha, como *Respondeu* | `references/docs/recursos/registro-da-ia.md`, `references/docs/recursos/atualizacoes-2026-12-02.md` |
| A janela do prompt não salva | **Tokens** com 0 ("Use um número inteiro de 1 para cima."), **Setor para Atendimento Humano (Transbordo)** vazio ("Informe o setor") ou **Temperatura** fora de 0 a 2: o aviso é "Use um número de 0 a 2 (pode ter casa decimal, como 0,3)." | `references/docs/recursos/tipo-prompt.md` |
| A lista do bloco GPT Assistant está vazia | Nenhum Setor tem assistente ligado | `references/docs/recursos/bloco-gpt-assistant-openai.md` |
| O comando não executa | A instrução está no fim do campo **Prompt** e o prompt foi salvo depois do **INSERIR NO PROMPT**? O texto de **Quando a IA deve fazer isso** descreve bem o momento? Bloco editado à mão difere da forma do artigo (`references/comandos-e-capacidades.md`, seção 3)? | `references/docs/recursos/comandos-gpt-assistant.md` |
| A IA não usa a Base de Conhecimento | A base está escolhida no campo **Base de conhecimento** e o prompt foi salvo? O **Título** dos itens usa as palavras do cliente? | `references/docs/recursos/base-de-conhecimento-do-gpt-assistant.md` |
| A IA não lê a foto ou o arquivo que o cliente mandou | **Interpretar imagens e arquivos** está ligada naquele prompt? No prompt que já existia antes da opção, ela pode estar desligada, e aí a IA responde que não tem acesso ao arquivo. Para foto, o modelo escolhido em **Modelo da IA** aceita imagens? Se não aceita, ou se o PDF é digitalizado, **Quem lê os arquivos** em **Mistral OCR**, com a chave da Mistral gravada (artigo Tipo Prompt; versão WS-30.499.0, na nota de 13/12/2026): com **O próprio modelo do prompt**, a IA explica ao cliente que não lê o PDF digitalizado e pede outro formato. No chat do site, pela nota de 16/12/2026, a IA voltou a responder quando o visitante manda PDF ou foto a partir da versão WS-30.551.0. A opção chegou na versão WS-30.322.0; a versão instalada aparece no fim do menu **Minha conta**, o ícone do perfil na barra de cima, como "Versão: WS-…" (visto na tela em 06/12/2026). No **Chat Externo**, a foto e o PDF chegam à IA como no WebChat (artigo Tipo Prompt), a partir da versão WS-30.361.0 (nota de 04/12/2026) | `references/docs/recursos/tipo-prompt.md`, `references/docs/recursos/atualizacoes-2026-12-01.md`, `references/docs/recursos/atualizacoes-2026-12-04.md`, `references/docs/recursos/atualizacoes-2026-12-13.md`, `references/docs/recursos/atualizacoes-2026-12-16.md` |
| A IA não responde o preço do produto do PDV, ou a seção **IA que vende pelo PDV** não aparece | **A IA do atendimento vende pelo catálogo do PDV** está em **Sim**? O atendimento está num Setor em que a IA responde pelo prompt? A seção só aparece com o **PDV** no plano (para o cliente, o suporte). A foto só vai quando o produto tem foto no cadastro ("Opcional: a IA vende pelo catálogo do PDV"). A loja está fechada? Aí a IA não vende nem monta pedido: avisa o motivo e quando a loja volta | `references/docs/recursos/ia-que-vende-pelo-pdv-em-configuracoes.md` |
| As respostas chegam num bloco de texto e a empresa quer mensagens curtas, ou o contrário | A opção **Dividir a resposta em várias mensagens**, de cada prompt (versão WS-30.488.0, nota de 12/12/2026): ligada, cada parágrafo curto vai numa mensagem, até 6, e a última junta o restante; desligada, uma mensagem só. Ao ligar, repetir os testes de comando (`references/comandos-e-capacidades.md`, seção 2) | `references/docs/recursos/tipo-prompt.md`, `references/docs/recursos/atualizacoes-2026-12-12.md` |
| Transferiu e ninguém atende | Há atendentes no Setor de destino? (etapa 2, passo 4) | `references/docs/recursos/aguardando-x-atendendo.md` |
| Transferiu e a IA continua respondendo | O Setor de destino (ou o de transbordo) tem prompt? Nesse caso, a IA desse Setor continua respondendo | `references/docs/recursos/tipo-prompt.md`, `references/docs/recursos/comandos-gpt-assistant.md` |
| O assistente não responde no grupo | A mensagem **começa** com o gatilho, escrito igual ao do campo **Gatilho para Acionar em Grupos**? O contato do grupo tem prompt em **Prompt OPEN.AI (ChatGPT)** ou, sem ele, o atendimento do grupo está num Setor com prompt? Se o grupo nem aparece como atendimento, confira as três travas de grupo ("Opcional: usar o assistente em um grupo") | `references/docs/recursos/gpt-assistant-em-grupos.md`, `references/docs/recursos/gerenciamento-de-grupos-em-configuracoes.md`, `references/docs/revendedor/recursos/configuracoes-editar-empresa.md` |
| O Copiloto recusa por falta de créditos ou pelo modelo, ou o botão ✨ não aparece | O saldo cobre o custo de um uso? A empresa recém-habilitada começa com saldo zero, e o saldo não se renova sozinho: quem recarrega é quem administra a instância (para o cliente, o suporte). Botão sumido: a permissão **Pode usar sugestão de IA** do usuário, em **Equipe › editar o usuário › Permissões** (pela nota de 30/11/2026, a opção passou a reabrir com o valor salvo), e a opção de plano **Sugestão de resposta IA** ("Créditos do Copiloto"). Aviso "O modelo escolhido para a Sugestão de resposta não existe mais. Peça ao administrador para escolher outro. Os pontos não foram descontados.": o administrador escolhe outro **Modelo** no menu **Sugestão de resposta IA** e clica em **SALVAR** | `references/docs/recursos/copiloto-de-mensagens.md`, `references/docs/recursos/sugestao-de-resposta-ia.md`, `references/docs/revendedor/recursos/configuracoes-tokens-de-ia.md`, `references/docs/revendedor/recursos/como-habilitar-sugestao-de-resposta-ia.md`, `references/docs/recursos/atualizacoes-2026-11-30.md` |

Problemas gerais do painel que não são de IA (conexão caiu, usuário sem acesso) são da skill `cmv-ajuda`.
