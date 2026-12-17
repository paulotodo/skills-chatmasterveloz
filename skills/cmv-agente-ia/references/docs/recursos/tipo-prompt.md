# Tipo Prompt

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/tipo-prompt
- **Categoria:** Recursos
- **Menu:** Inteligência Artificial › GPT Assistant › Tipo Prompt

---

🧩 O tipo **Prompt** monta a IA dentro da própria plataforma: você escreve as instruções, escolhe o modelo e liga o prompt a um **Setor**. A partir daí, a IA responde os clientes que aguardam nesse Setor e, quando o cliente pede uma pessoa, transfere o atendimento para o Setor de transbordo.

**Antes de começar:** a plataforma precisa da chave da OpenAI, colada no campo **Token OpenAI** do card **OPEN.AI**, no menu **Integrações**. Se o card avisar que a conta usa a chave da plataforma, não há chave a cadastrar.

## Como criar um GPT Assistant do tipo Prompt

Acesse o menu **Prompts OPEN.AI  ›  Adicionar Prompt**

![Janela do prompt com os campos Tipo, Nome, Prompt, GPT Model, transbordo, voz e parâmetros](https://clihelper.chatmasterveloz.com/docs-imagem/21242-gptAssistant-config-prompt-1024x862.jpg)

#### Tipo

Prompt. A outra opção da lista, **Agente OpenAI**, aparece desativada e não funciona mais.

#### Nome

Defina um rótulo para seu Assistente. O nome também assina as respostas da IA na conversa.

#### Gatilho para Acionar em Grupos

A palavra que chama o assistente num grupo de WhatsApp, no começo da mensagem. A tela orienta *"Exemplo: #meubot | Evite usar @"*, e a ajuda do campo resume quem responde: *"No grupo, responde o prompt do contato do grupo. Sem ele, responde o prompt do Setor do atendimento, só nas mensagens que começam com este gatilho."*

#### Prompt

Nesse campo, você define as **instruções, regras e direções** para o seu assistente, como:  
- **Tom de voz e estilo** das respostas.
- **Limites e restrições** sobre o que ele pode ou não fazer.
- **Objetivos, referências e formatos de resposta**, entre outros ajustes.

#### COMANDOS DA IA

O botão abre a janela que escreve, com os dados da sua empresa, a instrução de uma ação que a IA executa no atendimento, como transferir ou encerrar, e a acrescenta no fim do campo **Prompt**. A IA só executa a ação que o prompt manda.

#### Modelo da IA

Escolha o modelo de IA para o seu assistente, considerando desempenho e custo. A primeira opção, **Modelo do provedor**, mostra entre parênteses o modelo que vale para a empresa e segue esse modelo. Com a OpenAI, a lista traz também os modelos da conta dona da chave que a sua empresa usa, e uma ótima opção é o **“gpt-4o-mini”**, que oferece qualidade e agilidade com um custo baixíssimo.

Os modelos mais novos da OpenAI, como os da família GPT-5, também respondem: a plataforma ajusta sozinha o que cada um aceita, sem você mudar o prompt. A lista traz só os modelos de conversa da conta da OpenAI, em ordem alfabética.

#### Interpretar imagens e arquivos

A opção **Interpretar imagens e arquivos**, logo abaixo de **Modelo da IA**, deixa a IA ler o que o cliente envia além do texto. Nas palavras da tela: *"A IA lê as fotos, PDFs, documentos do Word, planilhas e textos que o cliente envia e responde sobre eles. Para as fotos, o modelo escolhido precisa aceitar imagens."*

Com a opção **Interpretar imagens e arquivos** ligada, a IA responde ao que está na foto ou no arquivo, como o código de um pedido numa foto ou o valor de um orçamento em PDF, e lembra do arquivo nas respostas seguintes da conversa. Com a opção desligada, a IA não lê o arquivo e responde que não tem acesso a ele.

Quando o cliente manda a foto ou o arquivo e a pergunta sobre ele, uma logo depois da outra, a IA responde uma vez só, às duas juntas, já com o arquivo lido.

A leitura vale também no Chat Externo: a foto e o PDF que o visitante envia pela página do chat chegam à IA do prompt, como no WebChat.

Na janela **Adicionar Prompt**, a opção já abre ligada. Nos prompts que você já tinha, confira a opção ao editar: ela pode estar desligada.

#### Quem lê os arquivos

O campo aparece com a opção **Interpretar imagens e arquivos** ligada e escolhe quem lê o PDF e a foto que o cliente envia:

🔘 **O próprio modelo do prompt:** a plataforma tira o texto do PDF, e a foto vai ao modelo escolhido em **Modelo da IA**, que precisa aceitar imagens. O PDF digitalizado, que é só a imagem da página, não tem texto para ler: a IA explica isso ao cliente e pede outro formato.

🔘 **Mistral OCR (PDFs e fotos):** um serviço próprio para ler documentos, que precisa da chave da Mistral. Nas palavras da tela: *"O Mistral OCR lê o PDF, também o digitalizado, e o texto das fotos; esse texto vai para o modelo do prompt, que não precisa aceitar imagens. Foto sem texto segue como imagem."*

Ao escolher **Mistral OCR (PDFs e fotos)**, aparece o campo **Chave de API da Mistral**, com o botão **GRAVAR CHAVE**. A chave vale para todos os prompts da empresa e, depois de gravada, ninguém a vê. Sem ela, a tela avisa *"Falta a chave da Mistral: sem ela, os arquivos são lidos como de costume."*, e a leitura é a mesma de **O próprio modelo do prompt**. Nesse caso, o menu **Registro da IA** marca a resposta com o **Aviso da plataforma** *"O Mistral OCR não leu o arquivo "…" (não há chave da Mistral configurada); a leitura foi a de sempre."*, com o nome com que o cliente enviou o arquivo.

#### Dividir a resposta em várias mensagens

Com a opção **Dividir a resposta em várias mensagens** ligada, a IA escreve a resposta em parágrafos curtos, e cada parágrafo é enviado ao cliente numa mensagem separada, com um pequeno intervalo entre uma e outra, como uma pessoa conversando. Com a opção desligada, a resposta chega numa mensagem só.

A divisão acontece sempre entre parágrafos, sem cortar frase no meio, e uma lista, com marcadores ou sem eles, fica inteira numa mensagem, junto da frase que a apresenta. Cada resposta é enviada em até 6 mensagens: quando a IA escreve mais parágrafos, a última mensagem junta o restante.

Se o cliente escrever enquanto as partes são enviadas, as que faltam não são enviadas, e a IA responde à mensagem nova. As partes também param quando alguém da equipe aceita o atendimento ou escreve nele.

A opção vale por prompt: ligue **Dividir a resposta em várias mensagens** em cada prompt que deve responder assim.

#### Setor para Atendimento Humano (Transbordo)

Escolha um **Setor** para o GPT Assistant transferir a conversa quando solicitado um atendimento humano. O campo é obrigatório: sem ele, a janela avisa *"Informe o setor"*.

#### Mensagem de Transbordo

Mensagem personalizada que o GPT envia quando entende que deve transferir para um atendimento humano. Com o campo vazio, a plataforma envia *"Aguarde enquanto transfiro para um atendente..."*.

#### Base de conhecimento

O material que a IA consulta antes de responder: horários, políticas, preços, perguntas frequentes. As bases são cadastradas no menu **Prompts OPEN.AI  ›  Base de Conhecimento**. Com **Nenhuma**, a IA não consulta material além do prompt.

#### Voz

Modo que seu assistente enviará as respostas:

**➡️** via **Texto**

**➡️** ou por voz de uma IA: **Francisca (Feminino)**, **Antonio (Masculino)**, **Jenny (English)**, **Guy (English)**, **Elvira (Español)** ou **Alvaro (Español)**.

Tenha em mente que a opção por voz tem um custo extra, através da Microsoft Azure, e demanda a integração nos campos:  
- **Chave da API de Voz** (fornecida pela Azure)
- **Região de Voz**

Obs: deixe esses dois campos vazios se optar por “Texto”

#### Temperatura

Ajuste de **0 a 2**: quanto mais alto, mais criativo o assistente será; quanto mais perto de **0**, mais ele seguirá fielmente o prompt. O valor pode ter casa decimal, como 0,3. Fora dessa faixa, a tela avisa *"Use um número de 0 a 2 (pode ter casa decimal, como 0,3)."* e o prompt não é salvo.

#### Tokens

Determina o **limite máximo de texto gerado na resposta**. O campo aceita um número inteiro de 1 para cima: com **0**, a tela avisa *"Use um número inteiro de 1 para cima."* e o prompt não é salvo.

Quando a resposta bate no limite, o cliente recebe o texto até a última linha inteira, sem o pedaço cortado, e o menu **Registro da IA** avisa que ela foi cortada.

Alguns modelos novos da OpenAI pensam antes de escrever. Neles, a plataforma dá uma folga além do campo **Tokens**, para a resposta não ficar pela metade, e ela pode passar do limite.

Um token pode representar uma palavra curta, um pedaço de palavra ou até um espaço, ou seja, a cada token representa em média de 3 a 4 caracteres.

**Sugestão**: entre 500 a 1000 tokens é um bom início. Mas faça testes para encontrar um ponto ideal para o seu negócio.

#### Máximo de mensagens no Histórico

Quantidade de últimas mensagens que o assistente guarda no histórico para entender o contexto da conversa.

**Sugestão**: entre 10 a 20 mensagens, mas depende também do seu negócio.

Os campos **Tokens** e **Máximo de mensagens no Histórico** impactam diretamente o custo do seu GPT.

Isso ocorre porque o custo é calculado com base na quantidade de **informações processadas**, incluindo todo o histórico da conversa (mensagens anteriores + última pergunta) e o **tamanho da resposta** gerada pelo seu assistente GPT.

Faça testes nesses dois campos para ir otimizando seus custos conforme a necessidade de seu negócio.

## Como ativar seu GPT Assistant do tipo Prompt

Com um GPT Assistant criado, acesse o menu **Setores & Chatbot**, edite o Setor e, no campo **Prompt OPEN.AI (ChatGPT)**, defina qual assistente será ativado nesse Setor. O card do Setor passa a mostrar o selo **Prompt GPT**.

![Cadastro do Setor com o campo Prompt OPEN.AI (ChatGPT) preenchido](https://clihelper.chatmasterveloz.com/docs-imagem/21242-gptAssistant-ativar-1024x810.jpg)

O jeito recomendado de levar o cliente até esse Setor é o bloco **GPT Assistant (OpenAI)** do **FlowBuilder Nativo**, que lista só os Setores com prompt e pode devolver o atendimento ao fluxo quando o cliente fica sem responder. O Setor também pode receber a conversa direto, pela Conexão ou por transferência.

> **[ATENCAO]**
>
> #### Importante
>
> O GPT Assistant responde nos Setores em que foi escolhido, e somente quando o atendimento estiver em **Aguardando**. Com o atendimento aceito por alguém da equipe, ele fica calado; se o atendimento voltar para **Aguardando**, ele volta a responder. O mesmo prompt pode ficar em mais de um Setor.
>
> O menu **Prompts OPEN.AI** é do administrador: o supervisor e o atendente não têm o item no menu.

#### 💭 Tenha em mente

O seu assistente começa a agir somente depois que o atendimento passa para o Setor do GPT.

Sendo assim, estimule seu cliente a enviar uma mensagem após essa troca de Setor.

Mensagens enviadas antes da troca para o Setor do GPT não serão respondidas pelo seu assistente. Quando o cliente escreve de novo, a IA lê também o que veio antes e pode responder a pergunta antiga junto com a nova.

A exceção é o botão: quando o cliente toca numa opção do bloco **Botões** do fluxo e o fluxo passa o atendimento ao Setor do GPT, a IA responde logo ao que ele tocou, sem o cliente precisar escrever.

## Como a resposta da IA aparece na conversa

A resposta da IA chega em poucos segundos. Na conversa, a mensagem aparece assinada com o nome do prompt seguido de **(IA)**, por exemplo *"Assistente Virtual (IA)"*, e com o selo **IA**, para a equipe saber o que foi escrito pela IA. Quando o nome do prompt já termina em IA, como *"Bia IA"* ou *"Bia (IA)"*, a assinatura mostra o nome como está, sem repetir o **(IA)**. Com a opção **Dividir a resposta em várias mensagens** ligada, cada parte da resposta aparece na conversa como uma mensagem, com a mesma assinatura.

Quando o cliente escreve aos pedaços, em várias mensagens curtas seguidas, a IA espera o cliente terminar e responde uma vez só, ao pedido inteiro. Se o cliente manda a mesma mensagem duas vezes seguidas, a IA também responde uma vez só. Se o cliente manda uma pergunta nova depois da resposta, a IA responde à pergunta nova.

Para conferir uma resposta do prompt, o administrador da empresa abre o menu **Registro da IA**: cada resposta aparece ali como *IA que atende*, com o nome do prompt, as mensagens que a IA leu, as instruções que seguiu, as consultas que fez e o texto da resposta. Na mesma tela, **EXPLICAR O MOTIVO** pede à IA que explique por que respondeu daquele jeito.

## Transbordo: quando a IA passa para uma pessoa

Quando o cliente pede para falar com uma pessoa, a IA envia a **Mensagem de Transbordo** e passa o atendimento para o Setor escolhido em **Setor para Atendimento Humano (Transbordo)**.

⚠️ Para a conversa ficar com a equipe, escolha como transbordo um Setor **sem** prompt. Se o Setor de transbordo tiver prompt, inclusive o próprio Setor da IA, a IA desse Setor continua respondendo.

## Áudio do cliente

Com a opção **Ativar Transcrição de Áudio** ligada no cadastro do Setor, o áudio do cliente é transcrito e a IA responde ao conteúdo dele, no WhatsApp, no WebChat e no Chat Externo. No WhatsApp e no WebChat, o texto transcrito fica junto da mensagem de áudio, na conversa; no Chat Externo, chega numa mensagem à parte, marcada **Transcrição do áudio**.

## Responder com os produtos do PDV

Quando o **PDV** faz parte do seu plano, o prompt também pode responder com os produtos cadastrados ali. Com a opção **A IA do atendimento vende pelo catálogo do PDV** ligada, no menu **Configurações  ›  Opções  ›  Vendas**, seção **IA que vende pelo PDV**, a IA responde o preço e o estoque com o cadastro do produto e envia a foto na conversa, com o nome e o preço na legenda. Para a lista de produtos caber na resposta, deixe o campo **Tokens** do prompt em 800 ou mais. Na mesma seção ficam o pedido que a IA monta, quem o confirma e o link de pagamento.

## Consultar os sistemas da empresa

Se disponível no seu plano, o prompt pode consultar um sistema da empresa — um sistema de gestão, uma agenda, um estoque — por um servidor MCP. O servidor é cadastrado no menu **Configurações  ›  Opções  ›  Integrações e segurança**, em **Servidores MCP da empresa (para a IA do atendimento)**, onde se escolhe em quais prompts ele vale e quais ferramentas a IA pode usar. Com o servidor ligado, a IA usa essas ferramentas para responder; o que elas não cobrem, ela responde que não tem a informação.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **A IA do prompt entende a foto ou o PDF que o cliente manda?** Entende, com a opção **Interpretar imagens e arquivos** ligada no prompt: ela lê fotos, PDFs, documentos do Word, planilhas e textos, e responde sobre o conteúdo. Para as fotos, o modelo escolhido em **Modelo da IA** precisa aceitar imagens. Se o cliente manda a foto e a pergunta uma logo depois da outra, a IA responde uma vez só, já com o arquivo lido.
>
> **A IA do prompt lê PDF digitalizado?** Com **Quem lê os arquivos** em **O próprio modelo do prompt**, não: o PDF digitalizado é só a imagem da página, e a IA explica isso ao cliente e pede outro formato. Pela ajuda da tela, o **Mistral OCR (PDFs e fotos)** lê também o PDF digitalizado, com a chave da Mistral gravada.
>
> **Como faço a IA do prompt responder em várias mensagens curtas, como uma pessoa?** Ligue a opção **Dividir a resposta em várias mensagens** no prompt: a IA escreve parágrafos curtos e cada um é enviado numa mensagem, até 6 por resposta, sem cortar frase no meio. A opção vale só para o prompt em que foi ligada; desligada, a resposta chega numa mensagem só.
>
> **O cliente escreveu no meio da resposta dividida em várias mensagens. O que acontece?** As partes que faltam não são enviadas, e a IA responde à mensagem nova do cliente.
>
> **A IA do prompt responde ao botão que o cliente tocou no fluxo?** Responde. Quando o cliente toca numa opção do bloco **Botões** e o fluxo passa o atendimento ao Setor do prompt, a IA responde logo ao que ele tocou, sem o cliente escrever de novo.
>
> **A resposta da IA do prompt chegou cortada. O que faço?** Aumente o campo **Tokens** do prompt: é ele que limita o tamanho da resposta.
>
> **A IA do prompt parou de responder depois que troquei o modelo. O que faço?** Abra o menu **Registro da IA**: se a linha da resposta está como **Falhou**, com o aviso *"O modelo escolhido não conversa…"*, volte ao **Modelo do provedor** ou escolha outro da lista. A falha também fica registrada no menu **Erros do Sistema**.
>
> **Como sei por que a IA do prompt respondeu aquilo ao cliente?** No menu **Registro da IA**, que o administrador da empresa abre: clique na linha da resposta para ver as mensagens que a IA leu, as instruções que seguiu e as consultas que fez, e em **EXPLICAR O MOTIVO** para a IA explicar a resposta.
>
> **O que acontece com o Setor quando eu excluo um prompt em uso?** Ao clicar para excluir, a janela avisa em quais Setores o prompt está em uso: *"Este prompt está em uso no(s) setor(es):"*, seguido dos nomes, e *"Eles ficarão sem IA."* Com **OK**, o prompt é excluído e esses Setores ficam sem IA, sem responder os clientes que aguardam neles, até você escolher outro prompt no cadastro do Setor.
