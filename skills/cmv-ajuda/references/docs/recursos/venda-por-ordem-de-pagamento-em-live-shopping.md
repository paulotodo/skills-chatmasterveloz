# Venda por Ordem de Pagamento em Live Shopping

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/venda-por-ordem-de-pagamento-em-live-shopping
- **Categoria:** Recursos
- **Menu:** Live Shopping › Venda por Ordem de Pagamento em Live Shopping

---

🧩 Você mostra a última peça na live, dez pessoas dizem "eu quero" e, quando a equipe consegue responder, metade já desistiu? Na **venda por ordem de pagamento**, a live guarda a ordem de quem pediu, manda o link de pagamento e deixa a peça com quem paga primeiro.

Nas palavras da tela da live: *"Com preço e quantidade, a oferta vende por ordem de pagamento: quem toca no botão entra na fila e as primeiras pessoas, até a quantidade, recebem pelo WhatsApp o link de pagamento com o prazo. Quem paga primeiro leva; quem não paga a tempo perde a vez para o próximo."*

Ideal para:

☑️ **Peça única ou estoque curto:** a quantidade da oferta limita quantas pessoas recebem o link ao mesmo tempo.

☑️ **Live com muitos pedidos ao mesmo tempo:** a fila guarda a ordem de quem tocou no botão, sem a equipe anotar nomes no chat.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Live Shopping**, abra a live em **Editar** e vá à aba **Vendas**.
>
> ➡️ Em cada oferta que vai vender, preencha o **Preço**, a **Quantidade disponível** e o **Prazo para pagar**, e clique em **Salvar**.
>
> ➡️ Durante a live, abra o estúdio e ponha a oferta no ar pela aba **Vendas**, com **Pôr no ar**.
>
> ➡️ Para acompanhar a fila de cada peça, clique em **Abrir a tela da fila ao vivo**, na aba **Vendas** do estúdio.

## Como montar a oferta que vende

Acesse o menu **Live Shopping**, abra a live em **Editar** e vá à aba **Vendas**. Além do **Texto do botão**, do **Produto** e do **Código do produto**, a oferta que vende por ordem de pagamento tem:

🔘 **Preço:** o valor da peça, que aparece na página de quem assiste.

🔘 **Quantidade disponível:** quantas peças a oferta vende. As primeiras pessoas da fila, até essa quantidade, recebem o link de pagamento.

🔘 **Prazo para pagar:** quanto tempo cada pessoa tem para pagar depois de receber o link: 2, 3, 5, 10, 15, 30 ou 60 minutos.

🔘 **Produto do PDV (opcional):** para a empresa que também usa o PDV. Escolher um produto preenche o **Preço** e o **Produto** da oferta. Nas palavras da tela: *"Ligada a um produto do PDV, cada venda paga vira um pedido."*

O **Preço** e a **Quantidade disponível** andam juntos. Com um e sem o outro, o campo vazio avisa *"Informe a quantidade para vender por ordem de pagamento."* ou *"Informe o preço para vender por ordem de pagamento."*, e o **Salvar** fica desativado. Sem os dois, a oferta continua a de sempre, só com o botão de interesse.

O **Editar** da aba **Vendas** do estúdio traz os mesmos campos, para ajustar a oferta sem sair do estúdio.

## O que quem assiste vê

Com a oferta no ar, a página da live mostra o preço e quantas peças restam, como *"R$ 19,90 · Restam 1"*, junto com o botão da oferta. O toque põe a pessoa na fila: o botão passa a **Você está na fila** e a página avisa *"Estamos gerando o seu link…"*. Com o link pronto, ele chega pelo WhatsApp e a página mostra até que horas pagar.

Se o link não sai, a página avisa *"Não deu certo desta vez: não conseguimos gerar o seu link. Toque no botão para tentar de novo."* e o botão vira **Tentar de novo**. A peça continua livre.

## O pagamento

O link de pagamento é gerado pela conta de pagamento conectada no PDV (Asaas, Mercado Pago, PagSeguro ou PaggPix) e chega pelo WhatsApp, com o prazo para pagar. Sem conta conectada, o estúdio avisa *"Para mandar o link de pagamento, conecte uma conta no PDV (Asaas, Mercado Pago, PagSeguro ou PaggPix)."*

➡️ **Quem paga no prazo** leva a peça. Na oferta ligada a um **Produto do PDV**, a venda paga vira um pedido no PDV.

➡️ **Quem não paga no prazo** perde a vez, e a peça passa para o próximo da fila.

➡️ **Quem chega depois que as peças acabaram** entra na lista de espera, com o aviso *"Esgotou — você está na lista de espera"*, e recebe a vez se alguém não pagar a tempo.

➡️ **Quem paga depois do prazo**, com a peça já com outra pessoa, recebe o dinheiro de volta pelo botão **Devolver o pagamento**, na linha dessa pessoa na fila da oferta. Na venda pelo Asaas, o valor volta pelo próprio Asaas e a pessoa recebe o aviso da devolução pelo WhatsApp. Nos outros provedores, a devolução é feita no painel do provedor, e a reserva fica marcada como devolvida.

Na Conexão do WhatsApp oficial, o link de pagamento só chega com a janela de 24 horas aberta. Para enviar também a quem ainda não conversou com a empresa, escolha um modelo aprovado em **Modelo do link de pagamento (venda por ordem de pagamento)**, com `{{pagamento}}` (o link), `{{preco}}`, `{{prazo}}` e `{{ate}}`.

## O estúdio e a tela da fila

Na aba **Vendas** do estúdio, cada oferta que vende mostra o preço, a quantidade e o prazo, como *"R$ 19,90 · 1 un. · 2 min para pagar"*, e os contadores **Disponível**, **Aguardando pagamento**, **Pagas** e **Na fila**. Quando o link de alguém não sai, aparece também o contador **Link não gerado**, com quantas pessoas ficaram sem link. **Ver a fila** mostra quem está na fila daquela peça, e **Esconder a fila** fecha a lista; a pessoa sem link aparece com *Link não gerado* e o motivo, como *"nenhuma conta de pagamento conectada no PDV (Asaas, Mercado Pago, PagSeguro ou PaggPix)"*.

🔘 **Abrir a tela da fila ao vivo:** abre numa aba nova a tela **Fila de venda**, feita para ficar aberta ao lado durante a live. Nas palavras da tela: *"Deixe esta tela aberta durante a live: ela mostra, por peça, quem está na vez, quem pagou e quem perdeu o prazo. Ela se atualiza sozinha."* Cada peça aparece com o nome, o código, o preço, os contadores e a fila; a peça que ninguém tocou ainda mostra *"Ninguém na fila ainda."*

A aba **Vendas** do estúdio e a tela da fila são de quem modera a live: os administradores e as pessoas do campo **Moderadores**, na aba **Chat** da janela da live.

Na empresa com as automações do Instagram, a automação de comentário também pode pôr nesta fila quem comenta o código da oferta numa live do Instagram, como *QUERO 12*. O preço, a quantidade e o prazo são os da aba **Vendas** da live escolhida na automação.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Preciso de uma conta de pagamento para vender por ordem de pagamento na live?** Precisa. O link de pagamento é gerado pela conta conectada no PDV, Asaas, Mercado Pago, PagSeguro ou PaggPix. Sem ela, o estúdio avisa *"Para mandar o link de pagamento, conecte uma conta no PDV (Asaas, Mercado Pago, PagSeguro ou PaggPix)."*
>
> **A oferta sem preço também vende por ordem de pagamento?** Não. Sem **Preço** e **Quantidade disponível**, a oferta é a de sempre: o toque no botão é um interesse, e a empresa fala com a pessoa pelo WhatsApp.
>
> **O que acontece com quem não paga o link no prazo?** Perde a vez: a peça passa para o próximo da fila, que recebe o link. O **Prazo para pagar** de cada oferta fica na aba **Vendas** da live.
>
> **Quem vê a fila de cada peça durante a live?** Quem modera a live: os administradores e as pessoas do campo **Moderadores**. Elas veem a fila na aba **Vendas** do estúdio e na tela aberta por **Abrir a tela da fila ao vivo**.

> **[ERROS]**
>
> #### Erros Comuns
>
> **"Informe a quantidade para vender por ordem de pagamento.":** a oferta tem **Preço** e não tem **Quantidade disponível**, e o **Salvar** fica desativado. **Solução:** informe a quantidade, ou apague o preço para a oferta ser a de sempre.
>
> **"Informe o preço para vender por ordem de pagamento.":** a oferta tem **Quantidade disponível** e não tem **Preço**, e o **Salvar** fica desativado. **Solução:** informe o preço, ou apague a quantidade.
>
> **"Não deu certo desta vez: não conseguimos gerar o seu link.":** a pessoa tocou no botão da oferta e o link de pagamento não foi gerado; no estúdio, ela entra no contador **Link não gerado**. **Solução:** veja o motivo na linha da pessoa em **Ver a fila**, como a falta de uma conta de pagamento conectada no PDV, e corrija. Depois, a pessoa toca em **Tentar de novo**.
