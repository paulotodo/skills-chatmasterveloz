# Regras do Quadro de atendimentos

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/regras-do-quadro-de-atendimentos
- **Categoria:** Recursos
- **Menu:** Quadro de atendimentos › Regras do Quadro de atendimentos

---

🧩 Sabe a regra do e-mail que joga numa pasta toda mensagem que fala de boleto? As **regras do quadro** fazem a mesma coisa com os atendimentos: levam o card para uma coluna sozinhas, quando o atendimento combina com as condições que você definiu.

O que era arrastar card o dia inteiro passa a acontecer enquanto a equipe responde.

Ideal para:

☑️ **Separação por assunto:** Leva para a coluna do Financeiro todo atendimento em que o cliente falou em boleto, segunda via ou pagamento.

☑️ **Cobrança de retorno:** Separa numa coluna os atendimentos em que o cliente espera resposta há mais de uma hora.

☑️ **Atenção a quem importa:** Reúne numa coluna própria os atendimentos de contatos que merecem cuidado especial.

☑️ **Espera organizada:** Separa em colunas de fila, por assunto ou por tag, os atendimentos que ainda esperam no Aguardando, sem aceitar nenhum deles.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Quadro de atendimentos** e abra o quadro.
>
> ➡️ Clique em **Regras do quadro** e depois em **Nova regra**.
>
> ➡️ Dê um nome, monte as condições e escolha a coluna de destino. Na regra da equipe, escolha a coluna de cada fase: enquanto o atendimento espera no **Aguardando** e depois que ele é aceito.
>
> ➡️ Salve. Para aplicar já nos atendimentos que estão abertos, clique em **Executar regras agora**.

## Quando uma regra roda

A regra é conferida em cinco momentos:

🔘 quando o cliente **manda mensagem**;

🔘 quando uma **tag entra ou sai** do atendimento;

🔘 quando o atendimento é **aceito** — a regra confere de novo, agora na fase de atendimento;

🔘 **a cada minuto**, nas condições de tempo;

🔘 quando alguém clica em **Executar regras agora**.

## A ordem em que as regras valem

⚡ **Vale a primeira regra da lista que combinar.** As outras não chegam a ser testadas para aquele atendimento. Use **Subir (roda antes)** e descer para organizar a prioridade.

⚡ **As regras da equipe vêm antes das suas.** Uma regra da equipe que combine decide antes de qualquer regra pessoal.

⚡ **Cada regra age uma vez em cada fase do atendimento.** Uma vez enquanto ele espera no **Aguardando** e outra depois que alguém o aceita. Depois de agir naquela fase, a regra não traz o card de volta, mesmo que alguém o arraste para outra coluna.

⚡ **O card que alguém arrastou à mão** fica onde foi posto quando a regra tem a caixa **Não mover cards que alguém posicionou à mão** marcada. Com a caixa desmarcada, a regra leva esse card para a coluna dela, se ainda não agiu nele naquela fase. Ao aceitar o atendimento, começa a outra fase, e as regras conferem o card de novo.

⚡ **Encerrado e reaberto, o atendimento começa do zero.** Quando o cliente volta, as regras conferem o atendimento novo como se fosse a primeira vez.

## As condições

Em **Mover quando** você escolhe se a regra exige que **todas as condições** sejam verdadeiras ou se basta **qualquer uma**. Uma regra aceita até **20 condições**, e cada uma precisa de ao menos um item.

🔘 **Mensagem do cliente contém:** separe as palavras por vírgula. Basta uma aparecer na **última mensagem do cliente**; maiúsculas e acentos não importam.

🔘 **Tem a tag:** basta ter uma das tags escolhidas.

🔘 **Não tem a tag:** não pode ter nenhuma das tags escolhidas.

🔘 **Está na fila:** basta estar em um dos Setores escolhidos.

🔘 **É do contato:** basta ser um dos contatos escolhidos. Para achar, digite ao menos três letras do nome ou do número.

🔘 **Chegou pela conexão:** basta ter chegado por uma das conexões escolhidas.

🔘 **Cliente esperando resposta há:** a última mensagem é do cliente e ninguém respondeu. **Nota interna não conta como resposta**; uma **reação** da equipe conta.

🔘 **Cliente sem responder há:** a última mensagem é da equipe e o cliente não respondeu.

⚠️ Nas duas condições de tempo o mínimo é **10 minutos** e o máximo, **30 dias**, sempre em minutos inteiros.

## Para onde a regra move

Em **Para a coluna**, a regra da equipe tem uma linha para cada fase do atendimento:

🔘 **Se o atendimento estiver em Aguardando:** só as **colunas de fila** do próprio quadro. A regra troca só a coluna: o atendimento continua na fila, sem atendente e no mesmo Setor.

🔘 **Se o atendimento estiver em atendimento:** só as **colunas de atendimento** do próprio quadro — as colunas de classificação que você cria.

Em cada linha, **Não mover nesta fase** deixa a regra parada naquela fase. É preciso escolher a coluna de ao menos uma das duas; sem nenhuma, o editor não salva e avisa *Escolha a coluna de ao menos uma das fases.*

A regra pessoal, em **Minhas regras** ou **Suas regras**, tem uma lista só, com as **colunas de atendimento** de cada quadro que a pessoa enxerga, agrupadas pelo nome do quadro. A regra pessoal não organiza o Aguardando: isso é só da regra da equipe.

Na lista de regras, cada uma mostra para onde move, com o quadro entre parênteses, na mesma ordem do editor: primeiro *No Aguardando: mover para* a coluna de fila e depois *Em atendimento: mover para* a coluna de atendimento. A regra que age numa fase só mostra a linha dela.

⚠️ **A regra organiza o card; ela não aceita nem devolve o atendimento.** Por isso não move para Pendentes, nem para a coluna de quem está em atendimento, nem para uma coluna automática por fila. No Aguardando, o atendimento continua esperando que alguém o aceite.

⚠️ Na regra da equipe, quando falta a coluna de uma fase, a linha dela avisa: *"Este quadro não tem coluna de fila. Crie uma na configuração do quadro para organizar o Aguardando."* ou *"Este quadro não tem coluna de atendimento."* Sem nenhuma das duas, o editor avisa *"Nenhuma coluna disponível neste quadro. Crie uma coluna de fila ou de atendimento na configuração do quadro."* — e a regra não tem para onde mandar o card.

## Regras da equipe

Na aba **Regras da equipe** ficam as regras que valem para um quadro inteiro, criadas por administrador ou supervisor. Na própria regra você escolhe em **Vale para** se ela atinge **todos que usam o quadro** ou **só estas pessoas**.

**Quem usa o quadro** é quem o tem atribuído no cadastro, no menu **Equipe  ›  editar o usuário  ›  aba Setores e Conexões**, campo **Quadros de atendimento**. Depois que o atendimento é aceito, a regra da equipe só move atendimentos dessas pessoas — o de quem não tem o quadro atribuído fica de fora.

**No Aguardando, a regra da equipe vale para toda a fila.** Enquanto o atendimento espera, ele ainda não tem dono, então a coluna escolhida para essa fase vale para qualquer atendimento que combine com a regra — mesmo com **Vale para** em **só estas pessoas** e mesmo num quadro sem ninguém atribuído.

Administrador e supervisor não recebem atribuição — o campo só existe para o perfil User —, então a regra da equipe não age nos atendimentos deles. Para organizar os próprios atendimentos, os dois usam **Minhas regras**, que valem para eles.

Sem ninguém atribuído ao quadro, a regra da equipe não age nos atendimentos já aceitos; a coluna escolhida para o Aguardando continua valendo para a fila.

Quem usa o quadro vê as regras da equipe, mas não altera. Elas rodam antes das regras de cada pessoa.

## As regras do atendente

O atendente com quadro atribuído também cria as próprias regras. Para ele a janela **Regras do quadro** não tem abas: em cima ficam as regras **Da equipe (rodam antes das suas)**, só para leitura, e embaixo **Suas regras**, com o botão **Nova regra**. As regras do atendente valem para os atendimentos dele.

## Executar regras agora

Uma regra nova só age a partir do próximo gatilho. O botão **Executar regras agora** aplica as regras imediatamente — para administrador e supervisor, nos **atendimentos abertos de quem usa este quadro**; para o atendente, nos **atendimentos abertos dele**. É o jeito de arrumar o que já estava na tela antes da regra existir.

O resultado aparece na hora, como *16 atendimento(s) avaliado(s), 0 movido(s).* Quando o quadro tem regra da equipe com coluna para o **Aguardando**, o botão confere também os atendimentos que esperam na fila. Com muitos atendimentos, a tela avalia os mais recentes, avisa quantos foram, e os demais continuam sendo organizados quando o cliente escrever.

## Como saber que foi uma regra

O card que uma regra moveu ganha um raio ao lado do nome. Passando o mouse, ele mostra **Organizado pela regra** com o nome dela e a hora em que ela agiu, como *Organizado pela regra "Boletos" em 14:32*. Se alguém arrasta o card depois, o raio sai.

O raio fica só no card que a regra organizou naquela fase. Quando o atendimento é aceito e a regra não tem coluna para a fase de atendimento, o card vai para a coluna de quem atende sem o raio; quando a regra também tem coluna para essa fase, o card vai para ela e o raio volta, com a hora nova.

Na conversa, cada movimento feito por uma regra deixa um **Registro do atendimento**, como *Regra "Boletos" moveu o card de "Pendentes" para "Cobrança" (gatilho: mensagem do cliente)*. O registro diz de onde e para onde o card foi e o que fez a regra agir — uma tag adicionada ou removida, a mensagem do cliente, o atendimento aceito ou o **Executar regras agora**. O cliente não vê esse registro.

Assim ninguém fica sem entender por que o atendimento mudou de coluna.

Para o sistema da empresa, a janela **Regras do quadro** avisa: *"Cada mudança de coluna (pela regra, pelo arrasto ou pela API) é avisada no webhook da conexão do atendimento, com a ação coluna-do-quadro."*

## Excluir uma regra

Excluir uma regra **não mexe nos cards que ela já organizou**: eles continuam onde estão. A regra só para de agir dali em diante.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Criei uma regra e os cards não se mexeram.** A regra só age no próximo gatilho — mensagem do cliente, tag, tempo ou o aceite do atendimento. Para aplicar já, clique em **Executar regras agora**.
>
> **Arrastei um card e a regra não o devolveu para a coluna dela. É erro?** Não. Cada regra age uma vez em cada fase do atendimento e não traz de volta o card que alguém moveu depois. Com a caixa **Não mover cards que alguém posicionou à mão** marcada, o card arrastado antes de a regra agir também fica onde foi posto.
>
> **Duas regras combinam com o mesmo atendimento. Qual vale?** A primeira da lista. As regras da equipe vêm antes das pessoais; entre as suas, use **Subir (roda antes)** para mudar a prioridade.
>
> **A regra pode aceitar o atendimento por mim?** Não. Ela só organiza o card: no Aguardando, entre as colunas de fila, e depois do aceite, entre as colunas de atendimento. Aceitar, devolver e transferir continuam sendo ação de alguém.
>
> **Nota interna conta como resposta na condição Cliente esperando resposta há?** Não. Só mensagem para o cliente, ou uma reação da equipe à mensagem dele, tira o atendimento dessa condição.
>
> **O que acontece com os cards se eu excluir a regra?** Nada. Eles continuam onde a regra os deixou.
>
> **A regra da equipe não moveu o atendimento de um colega.** Confira se ele tem o quadro atribuído no cadastro, campo **Quadros de atendimento**: depois que o atendimento é aceito, a regra da equipe só age nos atendimentos de quem usa o quadro.
>
> **O atendente pode criar as próprias regras do quadro?** Pode, com o quadro atribuído. Ele vê as regras da equipe só para leitura e cria as dele em **Suas regras**.
>
> **O supervisor pode criar regras da equipe?** Pode. Administrador e supervisor criam regras da equipe na aba **Regras da equipe**.
>
> **A regra pode organizar os atendimentos que ainda esperam no Aguardando?** Pode, a regra da equipe. Em **Para a coluna**, escolha uma coluna de fila na linha **Se o atendimento estiver em Aguardando**. O atendimento continua na fila, sem atendente e no mesmo Setor; quando alguém o aceita, as regras rodam de novo e vale a coluna da fase de atendimento.
>
> **Minha regra pessoal pode organizar o Aguardando?** Não. Só as regras da equipe organizam o Aguardando; a regra pessoal usa só colunas de atendimento.
>
> **Arrastei o card no Aguardando e, ao aceitar o atendimento, ele mudou de coluna.** É assim: o aceite começa a fase de atendimento, e a regra que tem coluna para essa fase leva o card para lá, mesmo que ele tenha sido arrastado à mão antes.
>
> **Abri uma regra antiga e a caixa Não mover cards que alguém posicionou à mão está desmarcada.** As regras criadas antes de a caixa existir abrem com ela desmarcada. Marque e salve se quiser que o card arrastado à mão fique onde foi posto.
>
> **A regra da equipe não age nos atendimentos do administrador nem do supervisor.** É assim: a regra da equipe só age nos atendimentos de quem tem o quadro atribuído, e o campo **Quadros de atendimento** só existe para o perfil User. Para os próprios atendimentos, administrador e supervisor usam **Minhas regras** — essas valem para eles.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Não aparece nenhuma coluna para escolher como destino:** o quadro não tem a coluna daquela fase. **Solução:** crie uma no menu **Quadro de atendimentos  ›  Configurar quadros**, com o tipo **Coluna de atendimento**, para depois do aceite, ou **Coluna de fila (pendente)**, para o Aguardando.
>
> **A regra nunca dispara:** quase sempre outra regra acima dela combina primeiro e fica com o atendimento. **Solução:** confira a ordem da lista e suba a regra que deve ter prioridade.
>
> **Palavra que não pega:** a condição olha só a **última** mensagem do cliente. **Solução:** se a palavra pode vir numa mensagem anterior, combine com uma condição de tag ou de tempo.
