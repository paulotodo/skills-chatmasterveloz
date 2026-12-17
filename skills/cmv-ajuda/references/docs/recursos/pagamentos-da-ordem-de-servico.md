# Pagamentos da Ordem de Serviço

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/pagamentos-da-ordem-de-servico
- **Categoria:** Recursos
- **Menu:** Serviços › Pagamentos da Ordem de Serviço

---

🧩 O cliente deixou um sinal na entrada e vai pagar o resto na retirada, uma parte em dinheiro e outra no Pix? O bloco **Pagamentos** da ordem de serviço guarda cada pagamento, com a forma e a data, e mostra quanto falta, sem planilha à parte.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Serviços**, abra a aba **Ordens de serviço** e clique na ordem.
>
> ➡️ No bloco **Pagamentos**, clique em **Registrar pagamento**.
>
> ➡️ Confira o **Valor**, escolha a **Forma** e clique em **Registrar**.

## A situação do pagamento

Na lista da aba **Ordens de serviço**, embaixo do total, cada ordem mostra a situação do pagamento: **A pagar**, **Pago em parte**, **Pago** ou **Sem valor**. A ordem cancelada e a de orçamento recusado aparecem como *"R$ 0,00 · Sem cobrança"*; se algum pagamento já tinha entrado, a lista mostra o valor que entrou, com **Pago**. Dentro da ordem, o bloco **Pagamentos** lista cada pagamento registrado e o que falta pagar.

## Registrar pagamento

A janela **Registrar pagamento** abre com o saldo, como *"Falta pagar R$ 460,00."*

🔘 **Valor:** já vem com o que falta. Pode ser menos, para registrar só uma parte. Acima do que falta, o **Registrar** não libera.

🔘 **Forma:** **Dinheiro**, **Pix**, **Cartão de crédito**, **Cartão de débito**, **Transferência**, **Boleto**, **Link de pagamento** ou **Outro**.

🔘 **Data do pagamento:** nas palavras da tela, *"Vazio usa agora."*

🔘 **Observação:** um recado sobre o pagamento.

Ao clicar em **Registrar**, a tela avisa *"Pagamento registrado."*, e o **Histórico** da ordem de serviço ganha a linha com o valor, como *"Pagamento de R$ 200,00 registrado"*. Com uma parte paga, a ordem fica **Pago em parte**; com tudo pago, **Pago**.

## Estornar

🔘 **Estornar pagamento:** fica na linha de cada pagamento. Nas palavras da tela, *"O pagamento de R$ 200,00 deixa de contar na ordem. O registro continua no histórico."* O **Motivo** é opcional. A tela avisa *"Pagamento estornado."*, a linha do pagamento passa a mostrar *"Estornado:"* com o motivo, e o valor volta para o que falta.

## Entrega com saldo

A opção **Exigir o pagamento para entregar**, da aba **Configuração**, decide se a ordem pode ser entregue com saldo em aberto. Ligada, **Entregar ao cliente** com saldo é recusado com *"A entrega só pode ser feita com a ordem paga."* Desligada, a ordem é entregue mesmo com saldo.

## O que foi pago na reserva

Para a empresa que usa também as **Reservas**, a ordem aberta por uma reserva traz o que foi pago nela. O que for pago na reserva, antes ou depois de abrir a ordem, entra como pagamento da ordem, como *"Pix · R$ 70,00 · Pago na reserva 3SX52DWR"*, e o estorno feito na reserva estorna também na ordem. A reserva paga com o crédito de um pacote abre a ordem já paga pelo pacote, com a linha *"Pago pelo pacote NOME (reserva CÓDIGO)"* e o saldo, como *"Pacote NOME: restam 3 de 4"*.

## Link de pagamento

Ao lado do **Registrar pagamento** fica o **Link de pagamento**, para o cliente pagar on-line. Sem uma conta de pagamento conectada pela empresa, ele fica desativado, com a dica *"Conecte uma conta de pagamento (Asaas, Mercado Pago, PagSeguro ou PaggPix) para gerar o link."*

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O cliente vai pagar metade da ordem de serviço agora e o resto na retirada. Como registro?** Registre agora só a parte paga, trocando o **Valor** em **Registrar pagamento**. A ordem fica **Pago em parte**, e na retirada o **Valor** já vem com o que falta.
>
> **Registrei o pagamento da ordem com a forma errada. Como corrijo?** Clique em **Estornar pagamento** na linha dele e registre de novo com a **Forma** certa. O pagamento estornado continua no **Histórico**, marcado como estornado.
>
> **A ordem de serviço cancelada aparece como Sem cobrança na lista. O que isso quer dizer?** Que a ordem não cobra nada do cliente: cancelada ou com o orçamento recusado, ela aparece como *"R$ 0,00 · Sem cobrança"*, e não como **A pagar**.
>
> **Por que o Registrar não libera na janela Registrar pagamento?** O **Valor** passa do que falta pagar ou está zerado. Ajuste o **Valor** para até o saldo mostrado no topo da janela.
