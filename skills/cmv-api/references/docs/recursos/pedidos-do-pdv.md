# Pedidos do PDV

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/pedidos-do-pdv
- **Categoria:** Recursos
- **Menu:** PDV › Pedidos do PDV

---

🧩 Onde está aquele pedido de ontem, quem vendeu e se já foi pago? A tela **Pedidos** mostra os pedidos da conversa, do balcão e do fluxo de atendimento, com a situação, o cliente, quem vendeu e o total, e é dela que um pedido antigo é reaberto.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **PDV  ›  Pedidos**.
>
> ➡️ Busque pelo número, cliente ou telefone, ou use os filtros.
>
> ➡️ Clique em **Abrir pedido** na linha para ver, pagar, cancelar ou confirmar um rascunho.
>
> ➡️ Para parar por um tempo os pedidos do Cardápio digital ou da Loja digital, clique em **FECHAR A LOJA**.

## Os filtros

🔘 **Busca:** número, cliente ou telefone.

🔘 **Situação:** **Rascunho**, **Confirmado**, **Em preparo**, **Pronto**, **Saiu para entrega**, **Entregue**, **Cancelado** ou todas.

🔘 **Pagamento:** **Não pago**, **Pago em parte**, **Pago** ou todos.

🔘 **Canal:** a origem do pedido, *Todos*, *iFood* ou *Venda própria*. Com *iFood*, a lista mostra só os pedidos que chegaram pelo iFood; com *Venda própria*, só os outros pedidos da empresa.

🔘 **De** e **Até:** o período.

## As colunas

A lista mostra **Nº**, **Quando**, **Cliente**, **Vendido por**, **Total**, **Situação** e **Pagamento**.

◽ No **Quando**, o pedido agendado traz também a data combinada, como *"Agendado: 28/10/2026 15:53"*.

◽ No **Cliente**, a venda de balcão sem contato aparece como *Consumidor*.

◽ No **Vendido por**, o pedido feito pelo cliente no fluxo de atendimento aparece sem vendedor.

◽ Na **Situação**, a linha diz também *Nota enviada* ou *Nota não enviada*.

◽ No **Pagamento**, o que falta receber, como *"Falta R$ 35,90"*.

◽ No **Nº**, o pedido que já tem resposta do sistema de gestão da empresa traz, ao lado do número, o selo da situação: **Enviado**, **Faturado** ou **Erro**. No **Erro**, parar o mouse no selo mostra a mensagem do sistema de gestão.

As ações da linha são **Abrir pedido**, **Reenviar nota** e **Abrir conversa**, que leva ao atendimento do pedido. O botão **Venda de balcão**, no topo, abre o Balcão.

Na empresa que também vende nas lives do Live Shopping, a venda paga de uma oferta ligada a um produto do PDV vira pedido. Nas palavras da tela da live: *"Ligada a um produto do PDV, cada venda paga vira um pedido."*

A janela do **Abrir pedido** mostra cada item com o preço, a quantidade e o total. No produto vendido a granel, o preço é o da medida e a quantidade é o peso, como *R$ 39,90 / kg · 25 g · R$ 1,00*. No produto em pack, a quantidade diz os packs e as unidades de cada um, como *R$ 18,00 · 2 packs (6 unidades cada) · R$ 36,00*, ou *1 pack (6 unidades)* com um pack só. O pedido guarda as unidades que o pack tinha no dia da venda: mudar depois as **Unidades no pack** do cadastro do produto não muda o pedido.

No pedido cancelado, a janela do **Abrir pedido** mostra quem cancelou e o motivo, como *"Cancelado por Ana — Cliente desistiu"*. Quando o cancelamento precisou do código de outra pessoa da equipe, ela mostra também quem autorizou: *"Cancelado por Ana · Autorizado por Carla — Cliente desistiu"*.

No pedido cancelado pela API, a janela mostra *Cancelado pela API*, a Conexão usada na chamada e o motivo, como *"Cancelado pela API · Matriz — Cliente desistiu"*.

Na empresa que usa os **Estoques por loja**, a janela do **Abrir pedido** mostra, abaixo da **Observação**, de qual loja o estoque foi baixado, como *"Estoque baixado da loja Loja Centro"*. O cancelamento devolve o estoque a essa mesma loja.

No rascunho reaberto pelo **Abrir pedido**, a janela traz o campo **Loja (estoque)** quando a opção **De qual loja a venda baixa o estoque** está em **Da loja escolhida no pedido**, no menu **Configurações  ›  Opções  ›  Vendas**, seção **PDV**. O campo vem com a loja guardada no **SALVAR RASCUNHO**, e o *Em estoque* de cada item mostra o saldo da loja escolhida: trocar a loja troca o saldo.

Quando a quantidade passa do saldo da loja, o item mostra quanto há, como *"Só 3 em estoque"*. Se a empresa não vende sem estoque, a janela avisa *"Há item com quantidade maior que o estoque. Ajuste a quantidade para confirmar."* e **CONFIRMAR E ENVIAR** fica desativado até a quantidade ser ajustada ou outra loja ser escolhida.

Na empresa que integra os pedidos com o sistema de gestão dela pela API, a janela do **Abrir pedido** mostra no fim, embaixo de **Pagamentos**, o bloco **Sistema de gestão**, com o que esse sistema respondeu sobre o pedido:

◽ A situação: **Enviado**, **Faturado** ou **Erro**.

◽ O número da pré-venda, como *"Pré-venda nº 48213"*, quando o sistema de gestão manda o número.

◽ No **Erro**, a mensagem que o sistema de gestão mandou. Quando a resposta seguinte é **Faturado**, a mensagem do erro some e o número fica.

◽ A data e a hora da resposta, como *"Retorno em 13/12/2026, 17:11"*.

O pedido sem resposta do sistema de gestão não mostra o bloco. No pedido cancelado, o bloco continua, embaixo da linha de quem cancelou. O bloco e o selo aparecem para quem vê o pedido na lista: o administrador, o supervisor e o atendente que vendeu.

O selo da coluna **Nº** e o bloco **Sistema de gestão** mudam sozinhos quando o retorno do sistema de gestão chega, em menos de um segundo, também com a tela **Pedidos** e a janela do **Abrir pedido** já abertas: não é preciso atualizar a tela.

A janela aberta acompanha o pedido: quando ele muda em outro lugar, por exemplo cancelado por outra pessoa ou pela API, ou com os itens trocados, a janela mostra o pedido como ficou em menos de um segundo, sem atualizar a tela. No rascunho em que você já digitou alguma coisa, a janela não apaga o que foi digitado: mostra no topo *"Este pedido mudou em outro lugar (a situação, o pagamento ou os itens). O que você digitou aqui continua; atualize para ver o pedido como está agora."*, com o botão **ATUALIZAR**, que mostra o pedido como está agora e descarta o que foi digitado.

## Fechar a loja na hora

O botão **FECHAR A LOJA**, no topo da tela **Pedidos**, fecha o Cardápio digital ou a Loja digital na hora, quando a cozinha lota ou falta entregador, e reabre, sem mexer nos horários da semana. Ele abre a janela **Fechar ou reabrir a loja**, com uma seção para cada loja da empresa.

🔘 **Motivo (opcional):** aparece ao lado do aviso de loja fechada, na janela e na página do cliente.

🔘 **Por quanto tempo:** *Até eu reabrir*, *Por 30 minutos*, *Por 60 minutos*, *Por 120 minutos* ou *Por 240 minutos*.

➡️ **FECHAR AGORA** fecha a loja daquela seção. Com a loja fechada, a seção mostra até quando e o motivo, como *"A loja está fechada agora — até 09:27 · Cozinha lotada"*, e o botão **REABRIR AGORA**.

◽ O **FECHAR A LOJA** aparece para o administrador e para quem tem **Pode fechar e reabrir a loja** em **Sim**, na aba **Permissões** do cadastro. A permissão não abre a configuração da loja.

## Importar os endereços dos clientes

No topo da tela **Pedidos**, administrador e supervisor veem também **Modelo de endereços** e **Importar endereços**, que guardam de uma vez os endereços de entrega dos clientes. O atendente não vê os dois botões.

➡️ **Modelo de endereços** baixa a planilha com as colunas **Telefone**, **Nome**, **Apelido**, **Endereço**, **Bairro**, **CEP** e **Principal**, e uma aba de instruções.

➡️ O cliente é achado pelo **Telefone**, o WhatsApp dele com o DDI e o DDD, como *5511999998888*. O **Endereço** é obrigatório, e **Principal** com *Sim* marca o endereço que já vem escolhido no pedido. Cada cliente guarda até 10 endereços.

➡️ **Importar endereços** recebe a planilha preenchida e abre a janela **Importação de endereços**, com o resultado, como *"2 de 2 endereços importados. Já existiam: 0. Clientes novos cadastrados: 0."*

◽ O endereço que o cliente já tem não entra de novo e conta em **Já existiam**.

◽ A linha recusada aparece com o número dela na planilha, contando o cabeçalho como linha 1, e o motivo, como *"Linha 2"* e *"Ainda não entregamos neste bairro."*

Os endereços importados aparecem no pedido da conversa, na lista de endereços salvos do cliente.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Mudei as Unidades no pack do produto. Os pedidos já feitos mudam?** Não. O **Abrir pedido** mostra o pack como foi vendido, com as unidades do dia da venda, como *2 packs (6 unidades cada)*, mesmo com o cadastro do produto mudado depois.
>
> **Como continuo um pedido salvo em rascunho?** Pela tela **Pedidos**: filtre por **Rascunho** e clique em **Abrir pedido**. O botão **Pedido** da conversa sempre começa um pedido novo.
>
> **Reabri um rascunho na tela Pedidos e a janela avisa Há item com quantidade maior que o estoque. O que faço?** A quantidade de algum item passa do saldo da loja escolhida no campo **Loja (estoque)**, e o item mostra quanto há, como *Só 3 em estoque*. Ajuste a quantidade ou escolha uma loja com saldo, e o aviso some.
>
> **O atendente não vê todos os pedidos.** É o esperado: o atendente vê só os pedidos que ele vendeu. Administrador e supervisor veem todos.
>
> **Por que o pedido do fluxo diz Nota não enviada?** O pedido feito pelo cliente no fluxo de atendimento não envia a nota do pedido. Para mandar, abra o pedido e use **Reenviar nota**.
>
> **Onde vejo quem cancelou um pedido e por quê?** Na tela **Pedidos**, filtre a **Situação** por **Cancelado** e clique em **Abrir pedido**: a janela mostra quem cancelou, o motivo e, no cancelamento autorizado, quem autorizou. No **Relatório do PDV**, a lista **Cancelados no período** traz quem cancelou e o motivo de todos os cancelados do período.
>
> **O pedido diz Cancelado pela API. Quem cancelou?** Um sistema integrado, pela API, e não uma pessoa da equipe. Ao lado vêm o nome da Conexão usada na chamada e o motivo do cancelamento.
>
> **O atendente não vê o botão Importar endereços na tela Pedidos.** É o esperado: **Modelo de endereços** e **Importar endereços** são do administrador e do supervisor.
>
> **Não vejo o botão FECHAR A LOJA.** Ele aparece só para o administrador e para quem tem **Pode fechar e reabrir a loja** em **Sim**, na aba **Permissões** do cadastro.
>
> **O pedido aparece com o selo Erro na coluna Nº. O que aconteceu?** O sistema de gestão da empresa respondeu com erro sobre esse pedido. Pare o mouse no selo para ler a mensagem, ou clique em **Abrir pedido**: o bloco **Sistema de gestão** mostra a mensagem inteira e a hora do retorno. Depois que o sistema de gestão responde **Faturado**, o selo e o bloco passam a mostrar **Faturado**, sem a mensagem.
>
> **Onde vejo o número da pré-venda que o sistema de gestão criou?** Em **Abrir pedido**, no bloco **Sistema de gestão**, como *Pré-venda nº 48213*. Sem o número na resposta, o bloco mostra só a situação e a hora do retorno.
>
> **Preciso atualizar a tela Pedidos para ver o retorno do sistema de gestão?** Não. Quando o sistema de gestão responde, o selo da coluna **Nº** e o bloco **Sistema de gestão** da janela do **Abrir pedido** mudam sozinhos, mesmo com a tela já aberta.
>
> **Estava com o rascunho aberto e apareceu "Este pedido mudou em outro lugar". O que faço?** Alguém mudou o pedido enquanto você editava, por exemplo cancelou ou trocou os itens. Clique em **ATUALIZAR** para ver como ele está; o que você digitou na janela é descartado.
>
> **Fechei a loja por 30 minutos. Preciso reabrir?** Não precisa: passado o tempo, a loja volta sozinha a seguir os horários da semana. Para abrir antes, clique em **REABRIR AGORA** na seção da loja.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Planilha de endereços recusada:** a janela **Importação de endereços** avisa *"A planilha não tem as colunas obrigatórias: Endereço. Baixe o modelo e preencha nele."* **Solução:** baixe o **Modelo de endereços**, preencha nele sem mudar as colunas e importe de novo.
