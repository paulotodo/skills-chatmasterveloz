# Visão Geral Rodízios

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/visao-geral-rodizios
- **Categoria:** Recursos
- **Menu:** Rodízios › Visão Geral Rodízios

---

🧩 O menu **Rodízios** lista os rodízios da empresa, mostra em quais fluxos cada um está em uso e guarda os registros das últimas 24 horas. É nele que nasce e se altera cada rodízio que o bloco **Rodízio** do FlowBuilder Nativo usa.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Rodízios**.
>
> ➡️ Clique em **Novo rodízio**, dê um nome, escolha como distribuir, o que fazer quando ninguém puder receber e os participantes, e clique em **Salvar**.
>
> ➡️ No fluxo, abra o bloco **Rodízio** e escolha o rodízio em **Distribuição**.
>
> ➡️ Para saber por que um atendimento não chegou a ninguém, clique em **Logs (24h)**.

## O que a lista mostra

Cada linha da lista do menu **Rodízios** é um rodízio:

🔘 **Nome** e **ID:** o nome do rodízio e o número dele.

🔘 **Ativo:** liga e desliga o rodízio direto na lista. Desligado, o atendimento que chega ao bloco vai para o Setor de transbordo. Quem já estava esperando na mesma fila fica onde está e volta a ser distribuído quando o rodízio é reativado.

🔘 **Participantes:** quantas pessoas participam do rodízio.

🔘 **Ciclo:** quando a contagem recomeça, ou a rodada sorteada.

🔘 **Usado nos fluxos:** os fluxos que usam o rodízio, ou *Nenhum fluxo*.

🔘 **Ações:** **Editar** e **Excluir**. Rodízio em uso num fluxo não se exclui: a tela avisa *"Em uso em algum fluxo: desative em vez de excluir"*. Ao excluir, a tela lembra que *"O histórico de distribuição continua no relatório."*

Com o **Relatório do Rodízio** ligado, o topo da tela também tem **Ver relatório**.

## Como cadastrar um rodízio

Acesse o menu **Rodízios  ›  Novo rodízio**

🔘 **Nome do rodízio** e **Ativo:** o nome que aparece no bloco **Rodízio** do fluxo, e se o rodízio está valendo.

🔘 **Como distribuir:** **Equilibrado no ciclo (pelos percentuais)** ou **Rodada sorteada (um para cada antes de repetir)**.

🔘 **Ciclo de Rodízio:** só no modo equilibrado. Define quando a contagem dos percentuais recomeça: **Por Hora Cheia**, **Por Dia**, **Por Semana**, **Por Mês** ou **Integral (Total)**, que considera todo o histórico.

🔘 **Se não encontrar operador disponível (offline ou no limite de atendimentos), mover para:** o **Setor** que recebe o atendimento quando nenhum participante pode receber, ou **Aguardar na mesma fila e redistribuir assim que um desocupa**, a primeira opção da lista, para o atendimento esperar a vez no Setor em que está.

🔘 **Escolha os participantes:** escolha cada pessoa em **Operador**. Cada participante tem o **Status** (**Online** recebe só quando está conectado; **Indiferente** recebe mesmo offline), a **Porcentagem** dele no modo equilibrado, o **Setor** em que o atendimento fica (ou **Manter o setor atual**) e **Entregar em** (**Padrão da empresa**, **Atendendo** ou **Aguardando (MEUS)**).

Clique em **Salvar**. A tela confirma *"Rodízio salvo."*

## Como dividir o transbordo entre vários Setores

Escolhido o Setor de transbordo, a janela do rodízio oferece **Dividir o transbordo entre mais filas**. Clicado, aparece o painel da divisão. Nas palavras da tela: *"Quando ninguém puder receber, o atendimento vai para uma destas filas, dividido pelos percentuais dentro do ciclo do rodízio. Com todos os percentuais em zero, divide igual."*

🔘 **Fila principal (escolhida acima):** o Setor escolhido em **Se não encontrar operador disponível**, com o **Percentual (%)** dele.

🔘 **Fila de transbordo:** outro Setor que divide o transbordo, com o **Percentual (%)** dele.

🔘 **Adicionar fila:** inclui mais um Setor na divisão.

## Como funciona a espera na mesma fila

Com **Aguardar na mesma fila e redistribuir assim que um desocupa**, o rodízio não leva o atendimento para outro Setor quando ninguém pode receber. Nas palavras da tela: *"Sem ninguém disponível, o atendimento fica em Aguardando na fila em que está — sem transbordo — e o rodízio entrega, na ordem de chegada, assim que alguém fica disponível. Quem chega depois espera a vez dos que já estavam na fila."* Com essa opção, o **Dividir o transbordo entre mais filas** não aparece.

➡️ **Quando a espera anda:** assim que um participante fica **Online**, ou termina um atendimento e abre vaga no limite dele, o rodízio entrega a ele, em poucos segundos, o atendimento que espera há mais tempo.

➡️ **Quem sai da espera sem o rodízio:** o atendimento encerrado, assumido por alguém ou movido para outro Setor deixa a espera, e os seguintes andam.

➡️ **Trocar a opção:** com atendimentos esperando, escolher um Setor no lugar de **Aguardar na mesma fila e redistribuir assim que um desocupa** leva os que esperavam para esse Setor.

➡️ **Rodízio desativado:** desligar o **Ativo** com atendimentos esperando não os tira da espera. Eles ficam onde estavam, na fila de espera, e voltam a ser distribuídos, na ordem de chegada, quando o rodízio é reativado.

Cada passo da espera — a entrada, a posição, a entrega e a saída — fica nos **Logs (24h)**, com o tipo **Espera**.

## Como ver os Logs (24h)

Acesse o menu **Rodízios  ›  Logs (24h)**

A janela *"Logs do rodízio — últimas 24 horas"* mostra cada atendimento que foi para o transbordo, cada espera na mesma fila e cada erro da distribuição nas últimas 24 horas, com um resumo no topo, como *"2 transbordo(s), 3 na fila de espera e 0 erro(s) nas últimas 24 horas."*

🔘 **Rodízio** e **Tipo:** filtram os Logs (24h) por rodízio e por tipo — **Todos**, **Transbordo**, **Erro** ou **Espera**.

🔘 **Atualizar:** recarrega os registros.

Cada linha dos Logs (24h) traz **Quando**, **Tipo**, **Rodízio**, **Atendimento** e **Motivo**. O motivo do transbordo diz por que ninguém recebeu: *"O rodízio está desativado."*, *"O rodízio não tem participantes."* ou *"Ninguém do rodízio podia receber naquela hora."* No último caso, a linha mostra cada participante com o motivo dele: *offline*, *ausente*, *no limite de atendimentos*, *em chamada*, *desativado neste rodízio*, *usuário inativo* ou *afastado (férias, licença ou folga)*.

A linha também diz para onde o atendimento foi — *"O atendimento foi para a fila …"* ou *"Sem fila de transbordo: ficou onde estava."* — e se ele veio de um rodízio cadastrado, de um *Bloco configurado no fluxo* ou da integração (*pela API*).

As linhas do tipo **Espera** contam a espera na mesma fila. Na entrada: *"Ninguém do rodízio podia receber naquela hora. Entrou na fila de espera, na posição 1."*, com o motivo de cada participante, ou *"Já havia atendimentos esperando neste rodízio: este entrou no fim da fila."* A posição conta só os atendimentos que ainda estão esperando.

Na saída, a linha diz para quem o atendimento foi entregue — *"Saiu da fila de espera: entregue a Maria. Esperou 0 min 36 s."* — ou por que ele saiu sem o rodízio: *"Saiu da fila de espera sem o rodízio:"* seguido de *o atendimento foi encerrado*, *alguém assumiu o atendimento*, *o atendimento foi movido para outra fila* ou *a opção de aguardar foi desligada; seguiu para o transbordo*, sempre com o tempo de espera.

Desativado o rodízio com atendimentos esperando, cada atendimento que esperava ganha a linha *"O rodízio foi desativado: o atendimento ficou onde estava, na fila de espera, e volta a ser distribuído quando o rodízio for reativado."*

Os erros mostram o que falhou na distribuição, como *"A distribuição falhou e o atendimento ficou onde estava"*.

Sem nada no período, a janela diz *"Nenhum transbordo nem erro nas últimas 24 horas."*

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Por que um atendimento do rodízio foi para o Setor de transbordo?** Abra **Logs (24h)** no menu **Rodízios**: a linha do atendimento diz o motivo — rodízio desativado, rodízio sem participantes ou ninguém disponível — e, no último caso, por que cada participante não recebeu.
>
> **Com Aguardar na mesma fila, o que acontece quando ninguém do rodízio está online?** O atendimento fica em **Aguardando** no Setor em que está, esperando a vez. Quando um participante fica **Online** ou termina um atendimento, o rodízio entrega, na ordem de chegada. Para levar o atendimento a outro Setor nessa hora, escolha esse Setor em **Se não encontrar operador disponível**.
>
> **Desliguei o rodízio com atendimentos esperando na mesma fila. O que acontece com eles?** Ficam onde estavam, na fila de espera, sem ir para o transbordo. Quando o **Ativo** é ligado de novo, o rodízio volta a entregar, na ordem de chegada.
>
> **Posso excluir um rodízio que está em uso num fluxo?** Não. O menu **Rodízios** avisa *"Em uso em algum fluxo: desative em vez de excluir"*. Desligue **Ativo** na lista, ou tire o rodízio do bloco **Rodízio** do fluxo antes de excluir.
>
> **No transbordo dividido, o que acontece com todos os percentuais em zero?** A divisão fica igual entre os Setores do painel.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Sem Setor de transbordo:** a equipe sai para o almoço, todos ficam offline e o atendimento fica onde estava — os **Logs (24h)** mostram *"Sem fila de transbordo: ficou onde estava."* **Solução:** escolha, em **Se não encontrar operador disponível**, no cadastro do rodízio, um Setor ou **Aguardar na mesma fila e redistribuir assim que um desocupa**, para o rodízio entregar assim que alguém ficar disponível.
