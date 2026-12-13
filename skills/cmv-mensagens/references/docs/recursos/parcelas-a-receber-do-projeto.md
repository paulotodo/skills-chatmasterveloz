# Parcelas a Receber do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/parcelas-a-receber-do-projeto
- **Categoria:** Recursos
- **Menu:** Projetos › Parcelas a Receber do Projeto

---

🧩 O sinal do casamento chegou, a segunda parcela atrasou e ninguém lembra de cobrar? As **parcelas a receber** do projeto guardam o sinal e as parcelas de cada evento, com o vencimento, o que já foi pago e o que está em atraso, e podem lembrar o cliente antes do vencimento.

O bloco **Parcelas a receber** fica na página do projeto e soma tudo no topo: o total, o recebido, o que falta receber e o que está em atraso.

Ideal para:

☑️ **Plano de pagamento:** divide o valor do evento em sinal e parcelas, com os vencimentos, de uma vez.

☑️ **Cobrança em dia:** mostra as parcelas atrasadas e avisa o cliente antes e depois do vencimento.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Projetos** e abra o projeto.
>
> ➡️ No bloco **Parcelas a receber**, clique em **Gerar parcelas**, ou em **Nova parcela** para criar uma a uma.
>
> ➡️ Quando o cliente pagar, clique em **Marcar como paga** na parcela.
>
> ➡️ Para lembrar o cliente, configure os **Avisos ao cliente** do bloco.

## O bloco Parcelas a receber

No topo do bloco, **Total**, **Recebido**, **A receber** e, quando há parcela vencida, **Em atraso**.

Cada linha mostra o vencimento, a descrição, o valor e a situação: **A receber**, **Atrasada** ou **Paga**. A parcela cujo vencimento passou fica **Atrasada**. A paga mostra a data e a forma do pagamento, como *"Paga em 29/11/2026 · Dinheiro"*.

🔘 **Link de pagamento:** gera a cobrança da parcela por uma conta de pagamento conectada à empresa e pode enviá-la ao cliente pelo WhatsApp. Sem conta conectada, a janela pede para conectar uma antes.

🔘 **Marcar como paga:** registra o pagamento.

🔘 **Editar parcela** e **Apagar parcela:** apagar pergunta antes: *"Apagar esta parcela? O link de pagamento dela deixa de valer."*

🔘 **Desfazer o pagamento:** na parcela paga, volta a parcela para a situação de antes, depois de uma confirmação.

## Como gerar as parcelas

Clique em **Gerar parcelas**. Nas palavras da tela: *"Divide o total em parcelas com vencimentos a cada mês, quinzena ou semana. O centavo que sobra vai na última."*

🔘 **Total:** o valor a dividir. Vem preenchido com o valor da venda, quando o projeto tem venda vinculada. Sem venda, vem com o **Preço** do modelo do projeto, o que o modelo tem na hora; sem preço no modelo, vem vazio.

🔘 **Entrada (opcional):** o sinal. Nas palavras da tela: *"A primeira parcela, no primeiro vencimento; o resto se divide nas demais."* A entrada conta como uma das parcelas: R$ 1.000,00 com entrada de R$ 300,00 em 3 parcelas viram a entrada de R$ 300,00 e duas parcelas de R$ 350,00.

🔘 **Quantidade de parcelas:** de 1 a 60.

🔘 **Primeiro vencimento** e **A cada:** a data da primeira parcela e o intervalo — **Mês**, **Quinzena** (15 dias) ou **Semana**.

🔘 **Substituir as parcelas pendentes (as pagas ficam):** aparece quando o projeto já tem parcela. Marcado, o plano novo troca as parcelas que ainda não foram pagas. Sem marcar, as parcelas novas se somam às que já existem.

Clique em **Gerar**. A tela confirma *"Parcelas geradas."*

⚠️ A entrada precisa ser menor que o total, e com entrada o plano precisa de pelo menos 2 parcelas. Fora disso, a janela avisa *"Confira o plano: a quantidade (1 a 60), o intervalo e a entrada (menor que o total, e com pelo menos 2 parcelas)."*

## Como criar uma parcela avulsa

Clique em **Nova parcela** e preencha a **Descrição** (como *Sinal*, *Parcela 2/5* ou *Saldo na entrega*), o **Valor**, o **Vencimento** e, se quiser, a **Observação**. A tela confirma *"Parcela salva."*

## Como marcar a parcela como paga

Clique em **Marcar como paga** e confira:

🔘 **Como foi pago:** **Pix**, **Dinheiro**, **Cartão**, **Transferência**, **Boleto** ou **Outro**.

🔘 **Valor pago:** vem com o valor da parcela.

🔘 **Pago em:** vem com a data de hoje.

Clique em **Confirmar**. A tela confirma *"Parcela marcada como paga."*

Para voltar atrás, clique em **Desfazer o pagamento** na parcela paga. A janela **Desfazer o pagamento** pergunta antes, com o nome da parcela, como *"Desfazer a baixa da parcela Sinal? Ela volta a ficar a receber, e o projeto passa a ter esse valor em aberto."* Clique em **OK** e a tela confirma *"Pagamento desfeito."*; com **CANCELAR**, a parcela continua paga.

## As baixas no histórico do projeto

A baixa e o desfazer de cada parcela entram no **Histórico** do projeto, no painel **Sobre o projeto**: com a tela larga, na seção **Histórico**, ao lado da descrição e dos comentários; com a tela estreita, na aba **Histórico**.

Cada baixa e cada desfazer viram uma linha, com quando e quem fez, como *"Deu baixa na parcela Sinal"* e *"Desfez a baixa da parcela Sinal"*. A linha não traz o valor nem a forma do pagamento.

Quando a baixa ou o desfazer vêm de uma integração, a linha mostra **API (Token da Empresa)** no lugar do nome de quem fez.

## Os avisos ao cliente das parcelas

Clique em **Avisos ao cliente**, no bloco **Parcelas a receber**. Nas palavras da tela: *"O lembrete e o aviso de atraso vão ao cliente do projeto pelo WhatsApp, das 9h às 20h, pela mesma conexão dos avisos do projeto."*

🔘 **Lembrar antes do vencimento:** em **Dias antes**, quantos dias antes do vencimento o cliente é lembrado.

🔘 **Avisar o atraso:** em **Dias depois do vencimento**, quando o primeiro aviso vai, e em **Repetir a cada (dias)**, de quanto em quanto tempo ele se repete — com **0**, o aviso vai uma vez só.

🔘 **Texto (vazio = o padrão):** o texto de cada aviso. Valem as variáveis `{{projeto}}`, `{{cliente}}`, `{{parcela}}`, `{{valor}}`, `{{vencimento}}`, `{{link}}`, `{{diasDeAtraso}}` e `{{ms}}`.

O texto padrão do lembrete é `{{ms}}, {{cliente}}! Lembrete: a parcela {{parcela}} do projeto {{projeto}}, de {{valor}}, vence em {{vencimento}}. {{link}}`.

Os avisos ao cliente das parcelas são um ajuste da empresa: valem para as parcelas de todos os projetos. Só o administrador e o supervisor configuram.

## Quem vê as parcelas

O bloco **Parcelas a receber** aparece para quem vê o valor do projeto. Quem não vê o valor do projeto não vê o bloco.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **A entrada conta como uma das parcelas do projeto?** Conta. Com entrada, a **Quantidade de parcelas** inclui a entrada: o resto do total se divide nas demais.
>
> **Para onde vai o centavo que sobra ao dividir as parcelas?** Para a última parcela: R$ 100,00 em 3 parcelas viram 33,33, 33,33 e 33,34.
>
> **De onde vem o Total do Gerar parcelas do projeto?** Do valor da venda, quando o projeto tem venda vinculada. Sem venda, do **Preço** do modelo do projeto, o que o modelo tem na hora: mudar o preço no modelo muda o **Total** sugerido também nos projetos que já nasceram dele. Sem preço no modelo, o **Total** vem vazio.
>
> **Gerei as parcelas de novo. As antigas somem?** Só com **Substituir as parcelas pendentes (as pagas ficam)** marcado, e só as que ainda não foram pagas. Sem marcar, as parcelas novas se somam às que já existem.
>
> **Desfazer o pagamento de uma parcela pede confirmação?** Pede. A janela **Desfazer o pagamento** avisa que a parcela volta a ficar a receber, e só o **OK** desfaz a baixa. **CANCELAR** deixa a parcela paga.
>
> **Onde vejo quem deu baixa ou desfez o pagamento de uma parcela do projeto?** No **Histórico** do projeto, no painel **Sobre o projeto**. Cada baixa e cada desfazer viram uma linha, com quando e quem fez; o que vem de uma integração aparece como **API (Token da Empresa)**.
>
> **Os avisos ao cliente das parcelas valem só para um projeto?** Não. São um ajuste da empresa e valem para as parcelas de todos os projetos.
>
> **Em que horário o lembrete da parcela é enviado ao cliente?** Das 9h às 20h, pelo WhatsApp, pela mesma conexão dos avisos do projeto.
>
> **Por que o atendente não vê as parcelas do projeto?** O bloco **Parcelas a receber** aparece para quem vê o valor do projeto.
