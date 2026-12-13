# Aba Geral em Setores & Chatbot

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/aba-geral-em-setores-e-chatbot
- **Categoria:** Recursos
- **Menu:** Setores & Chatbot › Aba Geral em Setores & Chatbot

---

🧩 A aba **Geral** é a identidade e o comportamento do Setor. É aqui que você dá nome e cor, define quanto tempo uma conversa espera antes de ser transferida, escolhe quem é avisado, decide se o cliente que responde logo depois do encerramento volta para quem o atendia e liga a automação que vai atender antes de um humano.

É a única aba obrigatória do cadastro, e dentro dela três campos precisam ser preenchidos: **Nome**, **Ordenação do BOT** e **Cor**. O sistema recusa o salvamento sem eles. Todo o resto tem função específica e pode ficar vazio até você precisar.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Setores & Chatbot**.
>
> ➡️ Clique em **ADICIONAR SETOR**, ou no lápis de um Setor existente.
>
> ➡️ Preencha **Nome**, **Ordenação do BOT** e **Cor** e ajuste o que for necessário. Clique em **Adicionar** (Setor novo) ou **Salvar** (Setor existente).

## Identificação

🔘 **Nome:** como o Setor aparece para a equipe, nos relatórios e nas listas de transferência. Campo obrigatório e não pode repetir o nome de outro Setor.

🔘 **Cor:** a cor de identificação do Setor na lista de atendimentos. Permite ao atendente reconhecer a origem da conversa sem ler o nome. Campo obrigatório.

🔘 **Categoria:** agrupa Setores que têm a ver entre si, para organizar a lista quando ela cresce. As categorias são cadastradas na tela **Categorias**, logo abaixo de **Setores & Chatbot** no menu.

🔘 **Ordenação do BOT:** um número que define a posição do Setor na lista da tela **Setores & Chatbot** e no menu de Setores que a Conexão envia ao cliente quando aponta para dois ou mais Setores. O número menor vem primeiro. Na lista, ele aparece como prioridade **Alta** (1 a 3), **Média** (4 a 6) ou **Baixa** (7 em diante). Campo obrigatório.

Num Setor novo, a **Cor** e a **Ordenação do BOT** já vêm preenchidas com uma sugestão, que pode ser trocada.

🔘 **Arquivo de Capa:** imagem de capa do Setor, escolhida entre os arquivos do **Gerenciador de Arquivos**.

## Campos extras

🔘 **Campo extra 1** e **Campo extra 2:** dois campos livres para guardar a informação do Setor que não tem lugar próprio no cadastro — a unidade, o centro de custo, um código interno. Cada um aceita até 1.000 caracteres.

🔘 **A variável de cada campo** vem escrita embaixo dele. Nas palavras da tela: *Nas mensagens e no fluxo, use* `{{queue_extra1}}` — e `{{queue_extra2}}` para o **Campo extra 2**. A variável é trocada pelo valor do Setor na **Mensagem de saudação** do Setor, no texto do fluxo, na mensagem que o atendente envia (digitada ou pela resposta rápida) e no agendamento feito com o Setor.

## Distribuição do atendimento

🔘 **Rodízio de Atendentes:** passado o **Tempo de Escala**, sorteia a conversa entre os atendentes do Setor escolhido em **Mover** e a entrega ao sorteado já em atendimento. Funciona quando o cliente chega a este Setor pelo menu do chatbot. Quem está num período de **Férias / afastamento** fica fora do sorteio.

🔘 **Notificar Operador no WhatsApp:** avisa no WhatsApp pessoal os usuários do Setor que têm **Telefone** cadastrado quando uma conversa chega a ele e fica em **Aguardando** — o cliente que escolheu o Setor no menu, o que entrou direto pela Conexão que tem só este Setor, a conversa que um colega transferiu para cá e o cliente que parou no menu e foi trazido para cá pela regra **Após** e **Mover** da Conexão —, e também quando o rodízio entrega a conversa ao atendente sorteado. O aviso vale para os atendimentos de todos os canais: os do WhatsApp avisam pela própria Conexão; os dos outros canais, pela conexão de avisos do perfil do usuário, pela Conexão padrão do usuário ou pela Conexão padrão da empresa. O texto do aviso é a **Mensagem de Notificação Externa**, no menu **Configurações  ›  Opções  ›  Automação**, que pode trazer um resumo do atendimento feito pela IA.

🔘 **Tempo de Escala:** tempo que o sistema aguarda antes de escalar o atendimento. As opções vão de **Desativado** a **60 minutos** (2, 5, 10, 15, 30, 45 ou 60).

🔘 **Mover:** para qual Setor a conversa é transferida quando o tempo se esgota.

⚠️ **Mover para um Setor sem atendentes** é o erro clássico: a conversa é transferida corretamente e fica parada, porque ninguém tem acesso ao destino. Antes de escolher o Setor de destino, confirme que há gente cadastrada nele.

🔘 **Retornar ao mesmo atendente:** fica na tela logo depois de **Tempo de Escala**. Com a opção ligada, o atendimento encerrado neste Setor volta para quem o atendia quando o cliente responde dentro do prazo de **Minutos para o retorno** — um "ok", um "obrigado". Ele volta em **Atendendo**, com o mesmo atendente e no mesmo Setor, sem a saudação e sem a posição na fila de espera, e o atendimento ganha uma nota para o atendente: *"↩️ O cliente respondeu logo depois do encerramento: o atendimento voltou para Maria, no Setor "Vendas", sem passar pelo fluxo."* Nas palavras da tela: *"Encerrado neste Setor, se o cliente responder dentro do tempo abaixo (um "ok", um "obrigado"), o atendimento volta para quem o atendia, sem passar pelo fluxo — e o atendente é avisado no atendimento."*

Se o atendente que o atendia estiver **offline** quando o cliente responde, o atendimento não volta para ele: segue o que estiver escolhido em **Setor de transbordo (atendente offline)**. O atendente em **Ausente** conta como offline. Quem está num período marcado no menu **Equipe  ›  Férias / afastamento** também não recebe o atendimento de volta, mesmo com o status **Online**.

🔘 **Minutos para o retorno:** aparece quando **Retornar ao mesmo atendente** está ligado. É o prazo, contado do encerramento, em que a resposta do cliente traz o atendimento de volta para o mesmo atendente: de 1 a 10.080 minutos (7 dias). Com o campo vazio, a tela mostra *"Vazio, vale o padrão de 30 minutos."* e, ao salvar, avisa: *"Minutos para o retorno" ficou vazio: o Setor ficou com o padrão de 30 minutos.* Passado o prazo, ou com a opção desligada, a resposta do cliente segue o caminho de sempre de um atendimento encerrado. Quando o prazo termina sem o cliente responder, nada muda no atendimento nem na conversa, e o fim do prazo é avisado ao webhook da Conexão e à **URL do Webhook** do Setor, em até um minuto.

🔘 **Setor de transbordo (atendente offline):** aparece logo abaixo de **Minutos para o retorno**, também só com **Retornar ao mesmo atendente** ligado. Nas palavras da tela: *"Se o cliente responder dentro do tempo, mas o atendente estiver offline, o atendimento vai para este Setor, sem passar pelo fluxo."* A lista traz *"Nenhum — fica na fila deste Setor"* e os outros Setores da empresa.

Com um **Setor de transbordo** escolhido, a resposta do cliente dentro do prazo, com o atendente offline, leva o atendimento para esse Setor, em **Aguardando** e sem atendente, sem a saudação e sem a posição na fila de espera. O atendimento ganha a nota *"↩️ O cliente respondeu logo depois do encerramento, mas Maria está offline: o atendimento foi para o Setor de transbordo "Suporte", sem passar pelo fluxo."* Quando o atendente estava em **Ausente**, a nota diz *"↩️ O cliente respondeu logo depois do encerramento, mas Maria está ausente: o atendimento foi para o Setor de transbordo "Suporte", sem passar pelo fluxo."*

Com **Nenhum** no **Setor de transbordo**, o atendimento fica em **Aguardando** na fila do próprio Setor, sem atendente e sem a saudação, com a nota *"↩️ O cliente respondeu logo depois do encerramento, mas Maria está offline: o atendimento ficou na fila do Setor "Vendas", sem atendente e sem passar pelo fluxo."* Nos dois casos, nada é enviado ao cliente.

Quando a pessoa que atendia está de férias ou afastada, com **Nenhum** no **Setor de transbordo**, o atendimento também fica em **Aguardando** na fila do próprio Setor, sem atendente, e a nota diz que ela está ausente: *"↩️ O cliente respondeu logo depois do encerramento, mas Maria está ausente: o atendimento ficou na fila do Setor "Vendas", sem atendente e sem passar pelo fluxo."*

## Grupo do Setor no Chat Interno

🔘 **Criar grupo no chat interno com o mesmo nome:** serve à empresa que usa o **Chat Interno**. Fica na tela entre os campos de **Retornar ao mesmo atendente** e o **Mover**. Nas palavras da tela: *"O Setor ganha um grupo no chat interno com o mesmo nome. Quem tem acesso ao Setor entra no grupo sozinho, e quem perde o acesso sai. Desligar não apaga o grupo."*

O grupo do Setor nasce quando o Setor é salvo com a opção ligada, e muda de nome junto com o Setor. Desligar a opção não apaga o grupo: ele fica com quem já estava e deixa de acompanhar quem entra e sai do Setor. Religada, a opção volta a usar o mesmo grupo e acerta os participantes pelo acesso ao Setor.

## Comportamento do atendimento

🔘 **Motivo de Encerramento Obrigatório:** exige que o atendente escolha uma tag de encerramento ao finalizar a conversa. Serve para você saber depois **por que** cada atendimento terminou, e não só quantos terminaram.

⚠️ Este campo só funciona se existirem tags do tipo **Encerramento** cadastradas no menu **Tags**. Sem elas, o atendente é obrigado a escolher de uma lista vazia.

🔘 **Ativar Transcrição de Áudio:** no WhatsApp, transforma em texto os áudios que o cliente envia neste Setor. O texto fica na própria mensagem de áudio e, com um **Prompt OPEN.AI (ChatGPT)** no Setor, a IA responde ao que foi falado.

🔘 **Grupos de templates:** limita quais templates ficam disponíveis neste Setor. Deixando vazio, o Setor mostra todos os templates da Conexão. O campo lista **grupos**, não templates avulsos — e os grupos são criados fora daqui, no menu **Conexões  ›  editar a Conexão oficial  ›  Gestão de Templates  ›  GRUPOS**. Sem nenhum grupo criado, este campo abre vazio.

🔘 **URL do Webhook:** endereço para o qual o sistema envia os eventos deste Setor, quando você quer integrar com um sistema próprio.

## Automação: os caminhos desta aba

⚠️ Esta aba oferece **quatro formas diferentes** de colocar um robô para atender, e a aba **Integrações**, quando o seu plano a inclui, oferece outras. Escolha **uma** e conheça as outras antes de decidir — o recomendado hoje é montar a automação no construtor de fluxos.

🔘 **Fluxos de Automação:** escolhe qual fluxo do construtor entra em ação quando chega uma mensagem do cliente com a conversa neste Setor. É o caminho mais completo: dentro do fluxo você monta menus, condições, envio de mídia e até um assistente de inteligência artificial.

Um fluxo desativado no **FlowBuilder Nativo** aparece na lista com *(inativo)* e não pode ser escolhido. Se o fluxo do Setor é desativado depois, o campo mostra o nome dele com *(inativo)* e um aviso de que, ali, ele vale como **Sem fluxo**: o Setor atende como um Setor sem fluxo, com as mensagens do próprio Setor, como a posição na fila de atendimento, até o fluxo ser ativado no **FlowBuilder Nativo**, no menu ⋮ do card do fluxo. O Setor continua ligado ao fluxo, que volta a rodar assim que é ativado.

🔘 **Prompt OPEN.AI (ChatGPT):** coloca um assistente de inteligência artificial direto no Setor, sem passar por um fluxo, se disponível no seu plano. Os assistentes são criados no menu **Prompts OPEN.AI**.

🔘 **Opções do Chatbot:** monta um menu numerado que o cliente recebe depois de escolher este Setor no menu da Conexão. Cada opção responde com um texto ou encaminha a conversa. É o caminho mais simples e o mais antigo.

🔘 **ChatBot Externo:** liga o atendimento deste Setor a um robô de fora da plataforma.

## Próximo Passo

🧭 Escrever a mensagem que o cliente recebe ao chegar, na aba **Mensagens** do mesmo cadastro.

🧭 Cadastrar quem atende este Setor, no menu **Equipe  ›  editar o usuário**.

🧭 Se for usar o expediente, escolher **Gerenciamento Por Setor** em **Gerenciamento de Expediente**, no menu **Configurações  ›  Opções  ›  Geral**, e voltar à aba **Horários**.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Quais campos são obrigatórios?** Três, todos na aba Geral: **Nome**, **Ordenação do BOT** e **Cor**. O sistema não deixa salvar sem eles. O restante do cadastro pode ficar vazio e ser ajustado depois. Num Setor novo, a **Cor** e a **Ordenação do BOT** já vêm sugeridas.
>
> **Liguei o Motivo de Encerramento Obrigatório e o atendente não consegue finalizar. Por quê?** Provavelmente não existem tags do tipo **Encerramento** cadastradas. O campo obriga a escolher um motivo, e se a lista está vazia não há o que escolher. Crie as tags no menu **Tags**, com o tipo **Encerramento**.
>
> **Posso ligar mais de uma automação no mesmo Setor?** Não recomendamos. Existem quatro caminhos nesta aba e outros na aba Integrações, e preencher dois ao mesmo tempo torna difícil prever qual responde. Escolha um.
>
> **Qual a diferença entre Fluxos de Automação e Prompt OPEN.AI?** O **Fluxo** é um roteiro que você desenha no construtor, com etapas, perguntas e condições — e dentro dele cabe também um assistente de inteligência artificial. O **Prompt OPEN.AI** coloca o assistente direto no Setor, sem roteiro em volta. O fluxo é mais completo; o prompt é mais direto.
>
> **O fluxo do Setor aparece com (inativo) em Fluxos de Automação. O que o cliente recebe?** O fluxo foi desativado no **FlowBuilder Nativo** e não roda: o Setor atende como **Sem fluxo**, com as mensagens do próprio Setor, como a posição na fila de atendimento. Quando o administrador ativa o fluxo, no menu ⋮ do card do fluxo, ele volta a rodar no Setor, sem precisar escolher de novo.
>
> **O que é "Ordenação do BOT"?** É o número que define a posição do Setor na lista da tela **Setores & Chatbot** e no menu de Setores que a Conexão envia ao cliente quando aponta para dois ou mais Setores. O número menor vem primeiro.
>
> **Para que serve deixar "Grupos de templates" vazio?** Vazio, o Setor mostra todos os templates da Conexão. Preencher só faz sentido quando você quer que aquele Setor use apenas parte deles.
>
> **O campo "Grupos de templates" abre vazio. Por quê?** Porque nenhum grupo foi criado ainda. Ele lista grupos, e não os templates em si. Crie os grupos no menu **Conexões  ›  editar a Conexão oficial  ›  Gestão de Templates  ›  GRUPOS** e eles passam a aparecer aqui.
>
> **O Notificar Operador no WhatsApp avisa os atendimentos que chegam por outros canais?** Avisa. O aviso vale para os atendimentos de todos os canais: os do WhatsApp avisam pela própria Conexão, e os dos outros canais, pela conexão de avisos do perfil do usuário, pela Conexão padrão do usuário ou pela Conexão padrão da empresa.
>
> **O Notificar Operador no WhatsApp avisa a conversa transferida para o Setor, ou a que a Conexão leva para ele pelo Após e Mover?** Avisa. A conversa que um colega transfere para o Setor e a do cliente que parou no menu e foi levado ao Setor pela regra **Após** e **Mover** da Conexão geram o aviso ao chegar em **Aguardando**, como a do cliente que escolheu o Setor no menu e a que entra direto pela Conexão que tem só este Setor.
>
> **Como tiro o grupo que escolhi?** Abra o campo e clique de novo no grupo que está marcado — ele desmarca. Não existe uma opção "sem grupo" na lista.
>
> **Vinculei um grupo e não apareceu selo no card do Setor.** É o esperado. Grupos de templates não geram selo na tela de lista, diferente do fluxo ou do webhook.
>
> **Para que servem o Campo extra 1 e o Campo extra 2 do Setor?** Guardam uma informação do Setor que o cadastro não tem, como a unidade ou o centro de custo, para usar nas mensagens e no fluxo com as variáveis `{{queue_extra1}}` e `{{queue_extra2}}`.
>
> **O cliente respondeu "obrigado" depois do encerramento e o atendimento voltou para o mesmo atendente. Por quê?** É a opção **Retornar ao mesmo atendente**, na aba **Geral** do Setor: dentro do prazo de **Minutos para o retorno**, a resposta do cliente traz o atendimento de volta para quem o atendia, em **Atendendo**, com uma nota avisando o atendente. Para a resposta seguir o caminho de sempre, desligue a opção. Uma integração que encerra o atendimento pela API também pode encerrar sem o retorno, só naquele atendimento.
>
> **Com Retornar ao mesmo atendente ligado, o cliente volta para quem está de férias?** Não. Durante o período marcado no menu **Equipe  ›  Férias / afastamento**, o atendimento não volta para a pessoa, mesmo que ela esteja **Online**. Com **Nenhum** no **Setor de transbordo**, ele fica em **Aguardando** no próprio Setor, para outra pessoa aceitar.
>
> **Com Retornar ao mesmo atendente ligado, o cliente que responde dias depois também volta para o mesmo atendente?** Só dentro do prazo de **Minutos para o retorno**, que vai até 10.080 minutos (7 dias). Passado o prazo, a resposta segue o caminho de sempre de um atendimento encerrado.
>
> **Deixei vazio o campo Minutos para o retorno. Qual prazo vale?** O de 30 minutos. Com o campo vazio, a tela mostra *"Vazio, vale o padrão de 30 minutos."* e, ao salvar, avisa que o Setor ficou com o padrão de 30 minutos.
>
> **O cliente respondeu logo depois do encerramento e o atendimento foi para outro Setor, sem atendente. Por quê?** O atendente que o atendia estava offline ou em **Ausente**, e o Setor tem um **Setor de transbordo (atendente offline)** escolhido na aba **Geral**: a resposta dentro do prazo de **Minutos para o retorno** leva o atendimento para esse Setor, em **Aguardando**, com uma nota que explica o caminho e diz se o atendente estava offline ou ausente. Com **Nenhum**, o atendimento fica na fila do próprio Setor, sem atendente.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Configurar Mover para um Setor sem atendentes:** a conversa é transferida no tempo certo e fica parada no destino, porque ninguém ali tem acesso para assumir. **Solução:** antes de escolher o destino, confirme em **Equipe** que há gente cadastrada naquele Setor.
>
> **Ligar o Motivo de Encerramento sem criar as tags antes:** o atendente é obrigado a escolher um motivo de uma lista vazia e não consegue finalizar. **Solução:** crie as tags do tipo **Encerramento** no menu **Tags** antes de ligar a opção.
>
> **Preencher dois motores de automação achando que se completam:** eles não se somam. Com dois caminhos preenchidos, fica difícil prever qual atende. **Solução:** escolha um caminho por Setor.
>
> **Criar o Setor com tudo preenchido de uma vez:** quando algo não funciona, não dá para saber qual dos dez campos causou. **Solução:** salve com os três campos obrigatórios, confirme que a conversa chega, e só então acrescente automação, tempos e integração.
