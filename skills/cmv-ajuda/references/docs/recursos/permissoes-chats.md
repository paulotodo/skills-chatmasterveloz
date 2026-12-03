# Permissões Chats

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/permissoes-chats
- **Categoria:** Recursos
- **Menu:** Chats › Permissões Chats

---

🧩 O menu **Chats** abre para todos os perfis, mas cada pessoa encontra uma lista diferente. O que aparece depende de três coisas que se somam: o **perfil** da pessoa (administrador, supervisor ou atendente), os **Setores** em que ela está e as **permissões** do cadastro dela. Por cima disso, algumas opções da empresa mudam o que o atendente pode fazer na tela.

É por isso que dois colegas, olhando a mesma tela ao mesmo tempo, veem números diferentes nas abas. Na maioria das vezes não há nada errado: cada um vê o que o perfil, os Setores e o cadastro dele alcançam.

## O que cada perfil vê e faz                                                                              

|  | Administrador | Supervisor | Atendente |
|---|---|---|---|
| A lista abre mostrando | todos os atendimentos | todos os atendimentos | só os dele |
| Filtro **Usuários** | ✔️ | ✔️ | ❌ |
| Filtro **Setores** | ✔️ | ✔️ | ✔️ |
| Busca pelo texto das mensagens (**Mensagem**, na **Busca Avançada**) | ✔️ | ✔️ | ❌ |
| Botão **Mostrando: Abertos**, que leva aos encerrados | ✔️ | ✔️ | conforme a opção da empresa |
| Botão **Novo** | conforme a permissão | conforme a permissão | conforme a permissão |
| **FINALIZAR** no atendimento aguardando | ✔️ | ✔️ | ❌ |
| **Deletar Ticket** | ✔️ | ✔️ | ❌ |
| **Ver Resumo do Contato** | ✔️ | ✔️ | conforme a permissão |
| **Convidar operadores** no atendimento de outra pessoa | ✔️ | ✔️ | ❌ (só no dele) |
| Olho de **Espiar Conversa** | conforme a permissão | conforme a permissão | conforme a permissão |

### Administrador e supervisor

A lista do administrador e do supervisor abre em *Mostrando todos os atendimentos*, com o botão que alterna para os atendimentos da própria pessoa. Os dois filtram por **Usuários** e por **Setores**, têm sempre o botão **Mostrando: Abertos** para chegar aos atendimentos encerrados e, no atendimento aguardando, encerram direto pelo **FINALIZAR**, sem aceitar antes.

No **Mais ações** de qualquer atendimento, administrador e supervisor têm a lista completa, inclusive **Convidar operadores**, **Ver Resumo do Contato** e **Deletar Ticket**.

O administrador também escreve no atendimento de outra pessoa sem precisar assumir: a mensagem é enviada ao cliente com o nome dele na assinatura.

### Atendente

A lista do atendente abre em *Mostrando apenas meus atendimentos*. Com a opção **Operador Acessa Todos os Atendimentos do Setor?** ligada, ele ganha o botão que alterna para *Mostrando todos do setor*: os atendimentos de todo o Setor a que pertence, inclusive os dos colegas, que ele abre e pode encerrar, transferir ou devolver ao Setor. Sem a opção, o botão não aparece e a lista fica só com os dele.

O atendente não tem o filtro **Usuários** e não tem o **FINALIZAR** no atendimento aguardando: ele aceita o atendimento e depois encerra pelo **Resolver**. No **Mais ações**, o atendente nunca tem **Deletar Ticket**. No atendimento de um colega, o **Mais ações** dele vem também sem **Convidar operadores** e sem **Ver Resumo do Contato**; no atendimento dele, o **Convidar operadores** aparece, e o **Ver Resumo do Contato** depende da permissão **Vê Resumo do Contato**.

Na **Busca Avançada**, o botão ao lado do campo de busca da lista, o atendente procura só por **Contato (Nome/Número)**. A busca pelo texto das mensagens, a opção **Mensagem**, é do administrador e do supervisor.

### Acesso Limitado

Quem tem **Acesso Limitado** em **SIM**, na aba **Permissões** do cadastro, fica com o menu só em **Chats**. Dentro da lista, essa pessoa não tem o botão **Novo** nem o filtro **Setores**.

## O Setor decide quais atendimentos aparecem

A lista mostra os atendimentos dos Setores da pessoa: o filtro **Setores** já abre com os Setores dela. Por isso, colocar alguém num Setor é o primeiro passo para ela atender. Os Setores de cada pessoa ficam no menu **Equipe  ›  editar o usuário  ›  aba Setores e Conexões**, campo **Setores**.

➡️ **Atendente sem Setor:** a lista fica vazia, nas três abas.

➡️ **Administrador sem Setor:** o filtro **Setores** traz todos os Setores da empresa, e a lista mostra os atendimentos de todos eles. Na janela **Criar Ticket**, do botão **Novo**, ele também escolhe entre todos os Setores da empresa; quem está em algum Setor escolhe só entre os seus.

➡️ **Supervisor sem Setor:** o filtro **Setores** aparece vazio, com *Nenhum setor disponível*, e a lista fica sem os atendimentos dos Setores. Coloque o supervisor nos Setores que ele acompanha.

➡️ **Atendimento que ainda não tem Setor:** o supervisor também o vê, no **Aguardando**. Com **Restringir acesso apenas aos setores específicos** em **SIM**, na aba **Geral** do cadastro do supervisor, esses atendimentos somem da lista dele, e ele fica só com os dos Setores dele.

## Abrir um atendimento pelo endereço

Quem abre a conversa pelo endereço de um atendimento que não alcança (um link copiado, por exemplo) volta para a lista com um aviso:

➡️ *Atendimento em uso por outro setor!* — o atendimento é de um Setor em que a pessoa não está.

➡️ *Este atendimento está sem setor: só quem o atendeu e a gestão podem abri-lo.* — o atendimento não tem Setor. Para o atendente, o atendimento encerrado sem Setor abre quando a empresa liga **Operador Visualiza Atendimentos Fechados?**.

## As opções da empresa que mudam a tela do atendente

Valem para a empresa inteira, ao mesmo tempo, e ficam no menu **Configurações  ›  Opções**. Quase todas falam do atendente, que a tela chama de "operador".                                          

| Opção | O que muda em Chats |
|---|---|
| **Operador Acessa Todos os Atendimentos do Setor?** | o botão que alterna entre os atendimentos do atendente e os de todo o Setor; desligada, o botão some |
| **Aguardando com dono: só ele vê?** | a aba **Aguardando (MEUS)**; desligada, a aba some para o atendente e para o supervisor, e o atendimento com dono fica na aba **Aguardando** do dono |
| **Operador Visualiza Atendimentos Fechados?** | o botão **Mostrando: Abertos** do atendente, que leva aos encerrados |
| **Operador Visualiza Grupos?** | o botão **Visualização: Individual/Grupos** |
| **Operador Visualiza Prévias?** | o trecho da última mensagem em cada item da lista e, para quem está em **Padrão do perfil** no espiar, o olho de **Espiar Conversa** |
| **Operador Pode Escolher Enviar a Assinatura?** | o botão **Assinar mensagem**, no **+** da caixa de mensagem; desligada, o botão some e as mensagens do atendente vão sempre assinadas |
| **Botão de Comentário Interno Disponível?** | os botões **Mensagem interna** e **Comunicação interna** do atendente |
| **Bloquear aceitar acima do limite de atendimentos** | o **ACEITAR** de quem chegou ao limite do cadastro (veja **Limite de atendimentos simultâneos**, abaixo) |

## As permissões do cadastro que valem em Chats

Ficam no menu **Equipe  ›  editar o usuário**, quase todas na aba **Permissões**, e valem pessoa a pessoa.

🔘 **Pode iniciar novos atendimentos:** com **NÃO**, o botão **Novo** some da lista da pessoa. Aceitar, responder, transferir e devolver ao Setor continuam iguais.

🔘 **Pode responder sem aceitar:** com **SIM**, a pessoa responde um atendimento que está no **Aguardando** sem aceitá-lo. O campo de mensagem avisa *Respondendo sem aceitar — o atendimento continua aguardando*, a mensagem chega ao cliente e o atendimento segue aguardando, sem dono. Com **NÃO**, o campo mostra *Reabra ou aceite esse ticket para enviar uma mensagem.*, e é preciso aceitar antes de responder.

🔘 **Pode espiar conversas:** decide quem vê o olho de **Espiar Conversa** na lista, que abre a conversa só para leitura, sem assumir o atendimento. **Sim** e **Não** valem para a pessoa em qualquer perfil. Em **Padrão do perfil**, administrador e supervisor espiam, e o atendente espia só com **Operador Visualiza Prévias?** ligada.

🔘 **Vê Resumo do Contato:** com **SIM**, o atendente ganha **Ver Resumo do Contato** no **Mais ações** do atendimento dele. Administrador e supervisor têm o botão sempre.

🔘 **Pode Criar Tags no Chat**, **Pode Atribuir Tag no Atendimento** e **Pode Remover Tag do Atendimento:** decidem o que a pessoa faz na barra de tags do atendimento — criar tag nova, pôr uma tag que já existe e tirar uma tag. Sem a permissão de criar, a barra mostra *Selecione tags (criar desabilitado)*; sem a de remover, as tags da conversa ficam sem o **X**. Sem a permissão de atribuir, a tag escolhida no campo não fica na conversa.

🔘 **Pode Usar o Bloco de Notas do Contato:** libera o **Bloco de notas do contato**, no **+** da caixa de mensagem.

🔘 **Pode usar sugestão de IA:** libera o **Copiloto de mensagens** na caixa de mensagem.

🔘 **Busca das respostas rápidas:** decide se a barra **/** da caixa de mensagem acha as respostas rápidas pelo texto todo ou só pelo começo do atalho.

🔘 **Ocultar números (mostrar só os 4 últimos)**, na aba **Geral**: com **SIM**, a pessoa vê o número do contato mascarado também dentro da conversa, só com os quatro últimos dígitos.

🔘 **Despedida ao encerrar**, na aba **Geral**: com **Sempre enviar a despedida (obrigatória)**, o **Encerrar sem despedida** some da janela de encerrar dessa pessoa.

🔘 **Limite de atendimentos simultâneos**, na aba **Geral**: com a opção da empresa **Bloquear aceitar acima do limite de atendimentos** ligada, quem chega ao limite e clica em **ACEITAR** lê *Você atingiu o seu limite de atendimentos abertos. Finalize algum atendimento para aceitar novos.*, e o atendimento continua aguardando. O botão não fica desativado: a recusa vem no clique. Nas palavras da tela, administrador e supervisor não são bloqueados.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Por que o meu colega vê na lista de Chats atendimentos que eu não vejo?** A lista de cada pessoa depende do perfil, dos Setores e do cadastro dela. O administrador e o supervisor começam vendo todos os atendimentos dos Setores do filtro **Setores**; o atendente começa só com os dele e vê os do Setor inteiro quando a empresa liga **Operador Acessa Todos os Atendimentos do Setor?**. Confira também se vocês dois estão nos mesmos Setores.
>
> **O atendente não encontra o botão Novo na lista de Chats.** No cadastro dele, **Pode iniciar novos atendimentos** está em **NÃO**, ou **Acesso Limitado** está em **SIM**. Os dois ficam na aba **Permissões**, no menu **Equipe  ›  editar o usuário**.
>
> **O atendente não consegue encerrar um atendimento que está no Aguardando.** O **FINALIZAR** do atendimento aguardando é só do administrador e do supervisor. O atendente aceita o atendimento pelo **ACEITAR** e depois encerra pelo **Resolver**.
>
> **O atendente pode apagar um atendimento pelo Deletar Ticket?** Não. O **Deletar Ticket** aparece só para o administrador e para o supervisor.
>
> **O supervisor não vê os atendimentos dos Setores na lista de Chats.** Ele não está em nenhum Setor: o filtro **Setores** dele aparece vazio, com *Nenhum setor disponível*. Coloque-o nos Setores que ele acompanha, no menu **Equipe  ›  editar o usuário  ›  aba Setores e Conexões**.
>
> **Abri o link de um atendimento e voltei para a lista com o aviso Atendimento em uso por outro setor!.** O atendimento é de um Setor em que você não está. Peça para ser incluído no Setor ou para alguém do Setor transferir o atendimento para você.
>
> **Como impeço que o atendente veja os atendimentos encerrados em Chats?** Desligue **Operador Visualiza Atendimentos Fechados?**, no menu **Configurações  ›  Opções**: o botão **Mostrando: Abertos** some da lista do atendente. Administrador e supervisor continuam com o botão.
>
> **Desliguei Aguardando com dono: só ele vê? e a aba Aguardando (MEUS) sumiu também para o supervisor. É normal?** É. A opção vale para a empresa inteira: sem ela, a aba **Aguardando (MEUS)** não existe para ninguém, e o atendimento com dono fica na aba **Aguardando** do dono.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Dar perfil de administrador para o atendente enxergar o Setor inteiro:** a pessoa passa a ver a empresa toda, com **Usuários**, **Deletar Ticket** e as telas de configuração junto. **Solução:** ligue **Operador Acessa Todos os Atendimentos do Setor?**, no menu **Configurações  ›  Opções**, e o atendente ganha o botão que mostra os atendimentos do Setor dele.
>
> **Deixar alguém sem Setor e esperar que ele atenda:** o atendente sem Setor abre os Chats e encontra as abas vazias. **Solução:** coloque a pessoa nos Setores certos, no menu **Equipe  ›  editar o usuário  ›  aba Setores e Conexões**.
