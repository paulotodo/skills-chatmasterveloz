# Pagamento da Reserva

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/pagamento-da-reserva
- **Categoria:** Recursos
- **Menu:** Reservas › Pagamento da Reserva

---

🧩 O cliente pagou no balcão, uma parte em dinheiro e o resto no Pix? O bloco **Pagamento da reserva** guarda cada pagamento, por forma, e mostra quanto foi pago e quanto falta, sem planilha à parte.

O bloco fica no detalhe de cada reserva, na **Agenda de reservas**.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Agenda de reservas** e clique na reserva.
>
> ➡️ No bloco **Pagamento da reserva**, clique em **Registrar pagamento**.
>
> ➡️ Escolha a **Forma**, confira o **Valor** e clique em **Registrar**.

## O bloco

O bloco mostra a situação do pagamento e a conta: *"Valor R$ 50,00 · pago R$ 20,00 · falta R$ 30,00"*. As situações são **A receber**, **Pago em parte** e **Pago**.

Na oferta com sinal, o bloco se chama **Sinal da reserva** e mostra duas contas, cada uma com o valor, o que foi pago e o que falta: a do **Sinal** e a do **Total da reserva**, como *"Sinal R$ 80,00 · pago R$ 80,00 · falta R$ 0,00"* e *"Total da reserva R$ 200,00 · pago R$ 80,00 · falta R$ 120,00"*. Depois do sinal, o mesmo **Registrar pagamento** lança o restante da estadia: o **Valor** vai até o que falta, e a reserva fica **Quitado** quando tudo é pago.

Cada pagamento registrado aparece numa linha, com a forma, o valor e a situação, como *"Dinheiro · R$ 20,00 · pago"*.

## Confirmar só depois do sinal pago

Na **Nova reserva** de uma oferta com sinal, a caixa **Confirmar só depois do sinal pago** faz a reserva esperar o sinal antes de ser confirmada. Nas palavras da tela: *"A reserva fica aguardando o sinal e segura o horário até o prazo. Paga, vira confirmada e o cliente recebe a confirmação; sem o pagamento, cai sozinha."*

Enquanto espera o sinal, a reserva aparece como **Aguardando sinal** na visão **Lista** da **Agenda de reservas**. Sem o pagamento no prazo, a reserva fica **Cancelada** sozinha, com o motivo *"O sinal não foi pago no prazo"*.

## Registrar pagamento

🔘 **Forma:** **Dinheiro**, **Pix**, **Cartão**, **Boleto** ou **Outro**.

🔘 **Valor:** já vem com o que falta. Pode ser menos, para registrar só uma parte.

🔘 **Observação (opcional):** um recado sobre o pagamento.

Ao clicar em **Registrar**, a tela avisa *"Pagamento registrado."*, e a reserva aberta já mostra o novo valor pago e o que falta, sem fechar a janela. O **Registrar** não libera quando:

➡️ *"O valor passa do que falta."*

➡️ *"Digite um valor maior que zero."*

## Estornar

🔘 **Estornar:** fica na linha de cada pagamento. Ele vale na hora: a linha passa a **estornado**, e o valor volta para o que falta. A tela avisa *"Pagamento estornado."*

O **Estornar** desfaz um pagamento registrado, com a reserva valendo. O estorno de quem cancela a reserva é outro: fica no **Cancelar**, no bloco **Estorno** — **Sem estorno**, **Estorno total** ou **Estorno parcial**, e por onde o valor foi devolvido ao cliente.

## A reserva com pacote

A reserva marcada com um pacote do cliente fica sem preço, e o detalhe mostra o pacote no lugar do bloco de pagamento. O valor dela já está no preço do pacote, informado na venda, nos **Pacotes dos clientes**.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O cliente pagou metade agora e vai pagar o resto no dia.** Registre agora só a metade, trocando o **Valor**. O bloco fica **Pago em parte** e mostra quanto falta; no dia, registre o resto.
>
> **Como lanço o resto da estadia depois do sinal?** No bloco **Sinal da reserva**, clique em **Registrar pagamento** de novo: o **Valor** vai até o que falta, e com tudo pago a reserva fica **Quitado**.
>
> **Registrei o pagamento na forma errada.** Clique em **Estornar** na linha do pagamento e registre de novo, na forma certa.
>
> **A reserva marcada com Confirmar só depois do sinal pago sumiu da agenda.** O sinal não foi pago no prazo: a reserva caiu sozinha e ficou **Cancelada**, com o motivo *"O sinal não foi pago no prazo"*. Para vê-la, marque **Mostrar canceladas** na **Agenda de reservas**.
>
> **A reserva com pacote não mostra o Registrar pagamento.** É o esperado: a reserva com pacote não tem preço, porque gasta um crédito do pacote, que tem o preço dele na venda.
