# Aguardando x Atendendo

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/aguardando-x-atendendo
- **Categoria:** Recursos
- **Menu:** Chats › Aguardando x Atendendo

---

🧩 Um ticket pode estar em três estados:

🔴 **Encerrado** (`closed`), 🟡 **Aguardando** (`pending`), 🟢 **Atendendo** (`open`)**.**

Cada estado te diz **em que pé está a conversa naquele momento**: esperando alguém da equipe aceitar (às vezes com um bot conversando), já com um atendente, ou resolvida.

☑️ **Saiba onde está cada conversa:** o estado já mostra se o ticket precisa de gente, já tem alguém, ou foi resolvido.

☑️ **Distribui trabalho com clareza:** atendentes assumem só o que está livre; ninguém pisa no atendimento do outro.

☑️ **Evita cliente esquecido:** ticket parado em Aguardando muito tempo é preocupação — você consegue agir antes de perder o cliente.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Os três estados são 🔴 **Encerrado**, 🟡 **Aguardando** e 🟢 **Atendendo**.
>
> ➡️ “Ticket **aberto**” = está em **Aguardando ou Atendendo** (qualquer um que não seja Encerrado).
>
> ➡️ **Aguardando** = esperando alguém da equipe aceitar (pode ter bot conversando, e pode já ter dono esperando que ele aceite).
>
> ➡️ **Atendendo** = com atendente humano.
>
> ➡️ Quem leva o atendimento de **Aguardando** para **Atendendo** é o botão **ACEITAR**.
>
> ➡️ O botão **Ordenar tickets** escolhe a ordem da lista **Aguardando**: **Mais recentes primeiro**, pela última mensagem do cliente, ou **Mais antigos primeiro**, com quem espera há mais tempo no topo.

## 📘 Como funciona o status de um ticket

**Os três estados**

### 🔴 **Encerrado**

(`closed` no código) — ticket fechado. ▫️ Aparece na lista quando o botão **Mostrando: Abertos**, na barra da lista, é trocado para **Mostrando: Encerrados**.

Nenhum atendimento ativo dentro dele. Para o atendente, o botão **Mostrando: Abertos** só aparece quando a empresa liga **Operador Visualiza Atendimentos Fechados?** no menu **Configurações**.

### 🟡 **Aguardando**

(`pending` no código) — ticket aberto que **ninguém da equipe aceitou ainda**. ▫️ Aparece na aba **Aguardando**, ou na aba **Aguardando (MEUS)** de quem já é o dono dele.

Pode estar:  
- esperando alguém da equipe aceitar;
- sendo atendido por uma **automação** (chatbot, FlowBuilder Nativo, IA) — ele continua em Aguardando enquanto ninguém da equipe aceita; ou
- com dono, esperando que essa pessoa aceite — por exemplo, quando um colega transferiu o atendimento para ela.

### 🟡 **Aguardando (MEUS)**

A aba **Aguardando (MEUS)** guarda o atendimento aguardando que já tem dono: ele fica só com essa pessoa, que abre a conversa e clica em **ACEITAR** para passar a 🟢 **Atendendo**. A aba existe quando a empresa liga **Aguardando com dono: só ele vê?** no menu **Configurações**. Com a opção desligada, a aba **Aguardando (MEUS)** não aparece e o atendimento com dono fica na aba **Aguardando** do dono, junto com os outros.

### 🟢 **Atendendo**

(`open` no código) — ticket aberto, **com atendente humano** atribuído. ▫️ Aparece na aba **Atendendo**.

### **A palavra "aberto"**

Quando alguém fala que o ticket está **aberto**, está se referindo aos dois estados ativos juntos — **Aguardando + Atendendo**. Na lista, o botão **Mostrando: Abertos** mostra os dois; trocado para **Mostrando: Encerrados**, mostra os fechados.

## **Como é o fluxo de um ticket**

O ticket não precisa passar por todos os estados. Os caminhos mais comuns são:

Ticket está **Encerrado**:  
- **Cliente manda mensagem nova:** o ticket é aberto com um novo protocolo em 🟡 **Aguardando**.

Enquanto estiver no **Aguardando**, pode acontecer:  
- **Atendente aceitar o ticket** (botão **ACEITAR**) → 🟢 **Atendendo**.
- **Atendente responder sem aceitar** (com a permissão **Pode responder sem aceitar** no cadastro dele): a mensagem chega ao cliente e o atendimento continua em 🟡 **Aguardando**, no mesmo setor e sem dono.
- **Alguém da equipe encerrar sem aceitar** (com a permissão **Pode encerrar atendimentos da fila sem aceitar** no cadastro): o botão **FINALIZAR** leva a 🔴 **Encerrado**, sem passar por Atendendo.
- **Bot resolver sozinho:** automação encerra o ticket ainda em 🟡 Aguardando → 🔴 **Encerrado**, sem nunca passar por Atendendo.

Enquanto estiver no **Atendendo**, pode acontecer:  
- **Atendente devolver ao setor:** 🟢 Atendendo → 🟡 **Aguardando** de novo, mantendo o setor atual, e o atendimento volta à lista **Aguardando** como se tivesse acabado de chegar.
- **Atendente transfere pra outra pessoa:** o ticket ganha outro dono. Ele continua 🟢 **Atendendo**, ou volta a 🟡 **Aguardando**, na aba **Aguardando (MEUS)** de quem recebe, até essa pessoa aceitar. Vai para o **Aguardando (MEUS)** quando a empresa liga as duas opções, **Aguardando com dono: só ele vê?** e **Transferência para operador deixa no Aguardando (MEUS)?**; com uma delas desligada, chega em 🟢 **Atendendo** com o novo dono.
- **Atendente encerra:** vai pra 🔴 **Encerrado**.

Agora com o ticket **Encerrado** novamente:  
- **Cliente manda mensagem após encerrado:** ticket reabre em 🟡 Aguardando, com **um novo protocolo** dentro do mesmo número de ticket, e o ciclo reinicia.

Em qualquer transição, o **número do ticket não muda**. O que muda é o **protocolo** ativo dentro dele — cada vez que o ticket fecha e reabre, um novo protocolo nasce.

### O que o atendente consegue visualizar

Atendente só visualiza tickets em Aguardando dos **Setores** em que tem permissão. Atendente sem Setor configurado vê tela vazia — não é bug. O ticket existe, só não é dele.

## O que o card mostra na lista

O card de cada atendimento, nas abas **Aguardando** e **Atendendo**, mostra a última mensagem da conversa que não é mensagem interna: a do cliente ou a de quem atende. A mensagem interna que a equipe escreve na conversa não toma o lugar dessa mensagem no card.

Na aba **Aguardando**, o card do cliente que acabou de chegar mostra a mensagem automática enviada pela conexão, como a posição na fila de atendimento, até o cliente escrever de novo.

A prévia do card mostra o texto como ele foi enviado: as variáveis de um fluxo aparecem já trocadas pelos valores, e e-mails e endereços de sites aparecem inteiros. Só os símbolos de formatação ficam de fora: os asteriscos do negrito, os sublinhados do itálico, o til do tachado e as crases do texto monoespaçado não aparecem, e a prévia é texto simples, sem negrito nem itálico.

A prévia ocupa sempre uma linha: a quebra de linha da mensagem vira espaço, e o texto que passa do limite termina em "…". O limite é o número de caracteres que a empresa escolhe no campo **Limite de caracteres da prévia**, no menu **Configurações  ›  Opções  ›  Atendimento**, e conta o texto já sem os símbolos de formatação; com **0**, não há limite de caracteres. Em qualquer caso, a linha também termina em "…" onde a largura da lista acaba.

## Espiar e marcar como lida

No item do atendimento na lista **Aguardando**, o olho (**Espiar Conversa**) abre a janela **Espiar**: a conversa só para leitura, com o botão **FECHAR**. Espiar é ler a conversa sem assumir o atendimento, que continua em 🟡 **Aguardando**.

Quem vê o olho é decidido pela permissão **Pode espiar conversas**, no cadastro de cada pessoa, no menu **Equipe  ›  editar o usuário  ›  Permissões**:

🔘 **Padrão do perfil:** administrador e supervisor espiam; o atendente, só quando a empresa liga **Operador Visualiza Prévias?** no menu **Configurações**. Com essa opção desligada, o atendente perde o olho junto com a prévia da última mensagem.

🔘 **Sim:** a pessoa espia.

🔘 **Não:** o olho some para a pessoa.

Ao abrir a conversa de um atendimento com mensagens novas, o número de não lidas no avatar do item zera ou não conforme a opção **Marcar Como Lida** da empresa, no menu **Configurações**: com **Ao Visualizar**, abrir a conversa já zera; com **Ao Responder**, o número fica até a conversa ser respondida.

## A ordem da lista Aguardando

O botão **Ordenar tickets**, na barra da lista, escolhe a ordem da lista **Aguardando**:

🔘 **Mais recentes primeiro:** fica no topo o atendimento com a mensagem mais recente do cliente. Quando o cliente escreve de novo, o atendimento sobe na lista.

🔘 **Mais antigos primeiro:** quem espera há mais tempo fica no topo, e a equipe atende primeiro quem está esperando há mais tempo.

A escolha fica guardada no navegador.

A espera conta a partir do momento em que o atendimento entrou em 🟡 **Aguardando**, e não da primeira mensagem do cliente. Ao lado de cada atendimento da lista **Aguardando** aparece há quanto tempo ele espera, como *(agora mesmo)* ou *(1 min atrás)*.

Na lista **Aguardando**, o atendimento transferido para outro Setor ou para outra pessoa da equipe sem ser aceito **mantém o lugar**: ele continua em 🟡 **Aguardando**, com o mesmo tempo de espera.

Na lista **Aguardando**, o atendimento **volta como recém-chegado** quando:

➡️ É devolvido ao Setor: a espera recomeça do zero.

➡️ Foi encerrado e o cliente volta a escrever: o ticket reabre em 🟡 **Aguardando**, com novo protocolo, como recém-chegado.

Quando alguém aceita o atendimento, ele sai da lista **Aguardando** e passa para 🟢 **Atendendo**.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Como o ticket entra em Aguardando?** Quando o cliente manda mensagem em um ticket com status Encerrado, quando alguém usa **Devolver ao Setor** e quando uma transferência para outra pessoa deixa o atendimento na aba **Aguardando (MEUS)** dela, esperando que ela aceite.
>
> **Aguardando aparece pra todo mundo da empresa?** Não. Só aparece pra quem tem **permissão no setor** daquele ticket. Por isso atendente sem Setor configurado vê tela vazia.
>
> **Bot conversando com o cliente é Aguardando?** Sim. Enquanto ninguém da equipe aceita, o ticket continua em Aguardando — mesmo que o bot esteja respondendo ativamente.
>
> **O bot pode encerrar o ticket sem passar por Atendendo?** Pode. Depende da programação.
>
> **Posso pular Aguardando e atender direto?** Pode. Pelo botão **NOVO** você inicia uma conversa do zero — esse ticket nasce em 🟢 Atendendo, com você como dono. O botão **NOVO** só aparece para quem está com **Pode iniciar novos atendimentos** em **SIM**, na aba **Permissões** do cadastro, e não aparece para quem tem **Acesso Limitado**. Ao digitar o nome do contato, cada opção mostra o nome, o identificador do contato e as tags dele, o que ajuda a escolher o certo quando dois contatos têm o mesmo nome.
>
> **Devolver ao setor é o mesmo que encerrar e reabrir?** Não. **Devolver ao setor** mantém o ticket aberto, sem atendente e altera os status para 🟡 Aguardando de novo, mantendo o protocolo atual, e o atendimento volta à lista **Aguardando** como se tivesse acabado de chegar. **Encerrar** fecha o ticket e o protocolo.
>
> **O cliente mandou mensagem de novo e o atendimento subiu na lista Aguardando. Por quê?** Com **Mais recentes primeiro**, no botão **Ordenar tickets**, a lista segue a última mensagem do cliente: quem escreveu por último fica no topo. Para ver primeiro quem espera há mais tempo, escolha **Mais antigos primeiro**.
>
> **Transferir de Setor faz o cliente perder o lugar na lista Aguardando?** Não. O atendimento transferido para outro Setor, ou para outra pessoa sem ser aceito, continua em 🟡 Aguardando com o mesmo tempo de espera e no mesmo lugar da lista.
>
> **Dá para mostrar primeiro quem espera há mais tempo na lista Aguardando?** Dá. No botão **Ordenar tickets**, escolha **Mais antigos primeiro**: quem espera há mais tempo fica no topo. Com **Mais recentes primeiro**, fica no topo o atendimento com a mensagem mais recente do cliente.
>
> **Quando um ticket muda de Setor?** Quando alguém usa **Transferir Ticket** e escolhe outro Setor. A janela de **Transferir Ticket** sempre pede o Setor de destino; para o colega que está num Setor só, ele já vem escolhido. Devolver ao Setor não troca o Setor — mantém o mesmo.
>
> **Dá para responder quem está em Aguardando sem assumir o atendimento?** Dá, com a permissão **Pode responder sem aceitar** no cadastro da pessoa: a mensagem chega ao cliente e o atendimento continua em 🟡 Aguardando, sem dono, e o campo de mensagem avisa *Respondendo sem aceitar — o atendimento continua aguardando*. Sem a permissão, é preciso aceitar antes.
>
> **Dá para encerrar quem está em Aguardando sem aceitar antes?** Dá, com a permissão **Pode encerrar atendimentos da fila sem aceitar** em **SIM**, no menu **Equipe  ›  editar o usuário  ›  aba Permissões**. Ela mostra o botão **FINALIZAR** no atendimento aguardando e vale para qualquer perfil; o atendente encerra só os dos Setores dele. No item da lista, no topo da conversa e no **Finalizar** do ⋯ **Mais ações**, o **FINALIZAR** mostra o aviso *Finalizando o atendimento…* com o botão **DESFAZER** e a barra do tempo, e o atendimento só é encerrado quando a barra termina. O tempo é escolhido pela empresa, que também pode desligar o Desfazer para o **FINALIZAR** encerrar na hora. Fechar o aviso no **×** encerra na hora. Sem a permissão, aceite o atendimento e encerre pelo **Resolver**.
>
> **Por que o ACEITAR avisa *Você atingiu o seu limite de atendimentos abertos*?** A pessoa chegou ao **Limite de atendimentos simultâneos** do cadastro dela, e a empresa barra o aceitar acima do limite. Encerrar um dos atendimentos abertos libera o próximo.
>
> **Escrevi uma mensagem interna e o card do atendimento continuou mostrando a mensagem anterior. Por quê?** O card mostra a última mensagem da conversa que não é mensagem interna, do cliente ou de quem atende. A mensagem interna fica na conversa, só para a equipe, e não toma o lugar dessa mensagem no card.
>
> **A prévia da última mensagem aparece cortada na lista de atendimentos. Dá para mostrar mais?** A prévia ocupa sempre uma linha. O número de caracteres é o do campo **Limite de caracteres da prévia**, no menu **Configurações  ›  Opções  ›  Atendimento**, que vale para a empresa inteira; mesmo com um número maior, a linha termina em "…" onde a largura da lista acaba.
>
> **Comecei a escrever numa conversa e abri outro atendimento. O texto se perde?** Não. O rascunho de cada conversa fica guardado: ao voltar a ela, o texto que você tinha escrito está na caixa de mensagem, também depois de recarregar a página ou numa aba nova do mesmo navegador. O rascunho fica no navegador, e apagar o texto da caixa apaga o rascunho.
>
> **Ticket pode ficar Aguardando pra sempre?** Pode, se ninguém puxar e nenhuma automação estiver configurada.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Confundir devolver ao setor com transferir.** Devolver tira você do atendimento e manda o ticket pra Aguardando do mesmo Setor, como recém-chegado. Transferir manda pra outra pessoa ou para outro Setor, com o Setor de destino escolhido na janela.
>
> **Atendente sem permissão no setor ficando procurando ticket "que sumiu".** Aguardando é filtrado por setor. Se o atendente não tem acesso ao setor daquele ticket, ele não vê — não é bug.

#### 💡 Sugestões de Ouro  
- Use **Mover após (Aguardando)** pra evitar ticket parado. Se nada acontecer em X minutos, o sistema age sozinho.
- Use o **Avise-me** vinculado ao setor. Você é avisado no celular assim que entra um ticket novo no Aguardando desse Setor, sem precisar olhar a tela.
