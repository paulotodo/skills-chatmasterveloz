# Agente de IA

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/bloco-agente-de-ia
- **Categoria:** Recursos
- **Menu:** FlowBuilder Nativo › Blocos › Agente de IA

---

🧩 O bloco **Agente de IA** põe uma inteligência artificial para conversar com o cliente durante uma etapa do fluxo. Ela segue o **Mini prompt da etapa**, entende o que o cliente escreve com as próprias palavras e decide por qual saída o fluxo segue: a etapa concluiu, não concluiu, ou a conversa se encaixou numa das categorias cadastradas.

É como um recepcionista que conversa com quem chega, anota o que precisa e indica a porta certa, sem que você precise prever cada resposta num menu. As informações que a IA coleta viram variáveis do fluxo, para os blocos seguintes usarem.

**🏷️ Categoria: Mensagem - Dados - Roteador**

Ideal para:

☑️ **Triagem por assunto:** Entende o pedido escrito do jeito do cliente e leva a conversa ao caminho certo do fluxo, como vendas ou suporte.

☑️ **Coleta de dados em conversa:** Pergunta o que faltar, como o produto procurado e o orçamento, e entrega cada resposta como variável do fluxo para os blocos seguintes.

☑️ **Conversa no lugar do menu:** Troca a lista de opções numeradas por uma conversa, sem perder o controle do caminho que o fluxo segue.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Confira se a empresa tem a inteligência artificial configurada no menu **Integrações**.
>
> ➡️ No menu **FlowBuilder Nativo**, abra o fluxo no editor, clique no **+** e escolha **Agente de IA**.
>
> ➡️ Escreva o **Mini prompt da etapa**, cadastre as **Categorias (saídas)** e as **Informações a coletar** que a etapa pede e clique em **Adicionar**.
>
> ➡️ Ligue as saídas **Concluído**, **Não concluído** e a de cada categoria aos próximos passos.

## Como configurar o bloco Agente de IA

Acesse o menu **FlowBuilder Nativo  ›  editar fluxo  ›  +  ›  Agente de IA**

A janela **Adicionar bloco: Agente de IA** tem estes campos, de cima para baixo:

🔘 **Nome da etapa:** o nome que identifica a etapa. Aparece em negrito no bloco, no desenho, e no menu **Registro da IA**, nas respostas da IA desta etapa.

🔘 **Mini prompt da etapa:** o objetivo e as instruções da IA nesta etapa. A própria janela dá o exemplo *"descubra o que o cliente procura e o orçamento dele; quando souber os dois, conclua."* Sem o mini prompt, a janela avisa *"Escreva o mini prompt da etapa."* e não fecha.

🔘 **Primeira mensagem (opcional):** a mensagem enviada ao cliente assim que a conversa chega à etapa, antes de ele escrever. Nas palavras da janela, vazia, *"a IA abre a conversa seguindo o mini prompt"*.

🔘 **Categorias (saídas):** cada linha tem a **Categoria**, que dá nome à saída, e o **Quando sair por ela**, que diz à IA em que caso a conversa segue por ali. Quando a mensagem do cliente se encaixa numa categoria, o fluxo segue pela saída dela. O botão **ADICIONAR CATEGORIA** acrescenta uma linha, até 8 categorias, e a lixeira remove a linha.

🔘 **Mensagem ao sair por uma categoria:** a mensagem enviada ao cliente quando o fluxo segue por uma categoria, no lugar da resposta da IA. Aceita os dados do contato, como `{{firstName}}`. Vazia, a própria IA responde, como em *"Vou encaminhar sua solicitação para a equipe de vendas."*

🔘 **Informações a coletar:** cada linha tem a **Variável**, o nome que a informação recebe, e o **O que coletar**, que diz à IA o que descobrir. A IA pergunta o que faltar. Por qualquer saída (**Concluído**, uma categoria, **Não concluído** ou **Sem resposta**), cada informação vira variável do fluxo, que os blocos seguintes usam entre `%`, como `%produto%`, e a que o cliente não informou fica vazia. O botão **ADICIONAR INFORMAÇÃO** acrescenta uma linha, até 10 informações.

🔘 **Limite de mensagens do cliente:** quantas mensagens o cliente pode mandar nesta etapa. Quando ele chega a esse número sem a etapa concluir, o fluxo segue pela saída **Não concluído**. No bloco novo, o campo vem com **10**.

🔘 **Dividir a resposta em várias mensagens:** ligada, a IA escreve parágrafos curtos nesta etapa, e cada parágrafo é enviado ao cliente numa mensagem separada, com uma pausa entre uma e outra, sem o *digitando…* na conversa. A divisão acontece entre parágrafos, sem cortar frase no meio, e uma lista fica inteira numa mensagem, junto da frase que a apresenta. Nas palavras da janela, *"Se o cliente escrever no meio, as partes que faltam não são enviadas e a mensagem dele é respondida."* Desligada, cada resposta da IA chega numa mensagem só. A opção vale só para este bloco.

🔘 **Sem resposta: seguir pela saída depois de (minutos):** com minutos preenchidos, o bloco ganha a saída **Sem resposta**, para quem parar de responder nesse tempo. Vazio ou 0 desliga.

🔲 Para finalizar, clique em **Adicionar**.

⚠️ O nome em **Variável** aceita só letras, números e `_`: espaço e hífen somem enquanto você digita, e *produto zz-1* fica *produtozz1*. Use `_` para separar palavras, como `forma_de_pagamento`, e escreva nos blocos seguintes o nome do jeito que ficou no campo.

## As saídas do bloco Agente de IA

No desenho, o bloco **Agente de IA** mostra o **Nome da etapa**, o começo do mini prompt e, quando a **Mensagem ao sair por uma categoria** está preenchida, o quadro **Interrupção do agente** com esse texto. As saídas ficam embaixo:

🔘 **Concluído:** a IA cumpriu o objetivo do **Mini prompt da etapa**.

🔘 **Não concluído:** o cliente chegou ao **Limite de mensagens do cliente** sem a etapa concluir.

🔘 **Uma saída por categoria:** com o nome de cada **Categoria**, na ordem em que foram cadastradas.

🔘 **Sem resposta:** aparece só com minutos preenchidos, com o tempo ao lado, como *Sem resposta · 1 min*.

Por qualquer saída, inclusive a **Sem resposta**, as **Informações a coletar** seguem para os próximos blocos como variáveis: a que o cliente disse vai preenchida, e a que ele não informou vai vazia.

⚠️ Ligue cada saída a um próximo passo, inclusive **Não concluído** e **Sem resposta**. Saída sem ligação faz o fluxo parar ali.

## Como escrever o mini prompt e as categorias

O **Mini prompt da etapa** diz o objetivo da etapa e quando ela está concluída. O que deve levar a conversa por uma categoria fica só na categoria, no **Quando sair por ela**.

Não dê ao mini prompt, como objetivo, o que uma categoria decide. Se o mini prompt manda concluir assim que o cliente disser o produto, a conversa de quem relata um defeito num produto também conclui, e segue por **Concluído** em vez da categoria de suporte. Numa etapa de triagem por categorias, um mini prompt neutro, como *entenda o assunto do cliente e encaminhe*, deixa a decisão com as categorias.

Com **Informações a coletar** cadastradas, a IA pode perguntar o que falta antes de seguir por uma categoria, até a conversa chegar ao **Limite de mensagens do cliente** e seguir por **Não concluído**. Quando a categoria deve valer assim que o caso aparece, diga isso no mini prompt, como *saia pela categoria Vendas assim que o cliente pedir orçamento, sem perguntar mais nada*.

## Quem conversa e onde ver o que a IA decidiu

Quem conversa com o cliente no bloco **Agente de IA** é a inteligência artificial configurada pela empresa no menu **Integrações**. Enquanto a etapa conversa, o atendimento fica em **Aguardando**, no Setor.

No WebChat, a nota *"Visitante preencheu o formulário"* não conta como mensagem do cliente: o **Agente de IA** não responde a ela.

Cada resposta da IA nesta etapa fica registrada no menu **Registro da IA**, com o tipo **Agente do fluxo** e o **Nome da etapa**. Ao abrir a resposta, a caixa **Decisão da etapa** mostra o que a etapa decidiu: *"Continuou a conversa"*, enquanto a conversa segue, ou *"Concluiu a etapa"*, na resposta que decidiu a saída, às vezes com o motivo, como *"Concluiu a etapa: O cliente só queria tirar uma dúvida sobre um produto."* O botão **EXPLICAR O MOTIVO** explica a resposta em texto claro.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Qual a diferença entre o bloco Agente de IA e levar a conversa a um Setor atendido por IA?** O **Agente de IA** conversa só durante uma etapa, seguindo o **Mini prompt da etapa** escrito no próprio bloco, e devolve a conversa ao fluxo por uma das saídas, que seguem para os próximos blocos. Levar a conversa a um Setor atendido por IA entrega o atendimento à IA daquele Setor, que responde dali em diante.
>
> **Quando as Informações a coletar do Agente de IA viram variável?** Quando o fluxo deixa a etapa, por qualquer saída: **Concluído**, uma categoria, **Não concluído** ou **Sem resposta**. Cada informação chega aos blocos seguintes com o nome escrito no campo **Variável**, e eles a usam entre `%`, como `%produto%`, sem precisar de um bloco Variável. A informação que o cliente não deu chega vazia.
>
> **O Agente de IA sabe qual botão o cliente tocou?** Sabe. Quando o bloco **Agente de IA** vem logo depois do bloco **Botões**, a IA recebe a pergunta, as opções e a escolha do cliente, e já responde sobre o que foi tocado, sem o cliente precisar escrever.
>
> **A mensagem que fez o fluxo começar conta no Limite de mensagens do cliente do Agente de IA?** Não. Conta só o que o cliente escreve depois que a conversa chega à etapa.
>
> **A Mensagem ao sair por uma categoria substitui a resposta da IA?** Substitui. Preenchida, ela é enviada quando o fluxo segue por uma categoria e a IA não responde. Vazia, a própria IA responde ao cliente.
>
> **Posso ver por que o Agente de IA escolheu uma saída?** Pode. No menu **Registro da IA**, que é do administrador, cada resposta da etapa aparece com o **Nome da etapa** e a caixa **Decisão da etapa**, como *Continuou a conversa* ou *Concluiu a etapa*, e o botão **EXPLICAR O MOTIVO** explica a resposta em texto claro.
>
> **Que inteligência artificial o bloco Agente de IA usa?** A configurada pela empresa no menu **Integrações**. O bloco não tem escolha própria de modelo: o que muda de uma etapa para outra é o **Mini prompt da etapa**.
>
> **Como faço o Agente de IA responder em várias mensagens curtas?** Ligue **Dividir a resposta em várias mensagens** na janela do bloco: a IA escreve parágrafos curtos e cada um é enviado numa mensagem, sem cortar frase no meio. A opção vale só para o bloco em que foi ligada; desligada, cada resposta chega numa mensagem só.
>
> **O cliente mandou outra pergunta enquanto o Agente de IA enviava as partes da resposta. O que acontece?** Com **Dividir a resposta em várias mensagens** ligada, as partes que faltavam não são enviadas, e a IA responde à mensagem nova do cliente.

> **[ERROS]**
>
> #### Erros Comuns
>
> **A janela mostra "Escreva o mini prompt da etapa.":** o **Mini prompt da etapa** ficou vazio. **Solução:** escreva o objetivo da etapa e clique em **Adicionar**.
>
> **A conversa segue por Concluído quando devia seguir por uma categoria:** o **Mini prompt da etapa** manda concluir num caso que também cabe numa categoria, como concluir ao saber o produto quando o cliente relata um defeito nele. **Solução:** tire do mini prompt o que a categoria decide e descreva o caso no **Quando sair por ela**; numa etapa de triagem, use um mini prompt neutro.
>
> **A IA continua perguntando e a conversa segue por Não concluído, em vez da categoria:** com **Informações a coletar** cadastradas, a IA pode pedir o que falta antes de sair, até o **Limite de mensagens do cliente**. **Solução:** diga no **Mini prompt da etapa** que a conversa sai pela categoria assim que o caso aparecer, sem perguntar mais nada.
