# IA que vende pelo PDV em Configurações

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/ia-que-vende-pelo-pdv-em-configuracoes
- **Categoria:** Recursos
- **Menu:** Configurações › Vendas em Configurações › IA que vende pelo PDV em Configurações

---

🧩 O cliente pergunta quanto custa e se tem no estoque, e alguém da equipe precisa parar para olhar o cadastro? Com a seção **IA que vende pelo PDV**, a IA do atendimento consulta os produtos do PDV e responde com os dados do cadastro.

Ligada, a IA responde os preços, envia a foto do produto na conversa e monta o pedido com os produtos do PDV. A opção vale para as respostas dos prompts de IA, a IA que responde o cliente no Setor.

Ideal para:

☑️ **Resposta de preço na hora:** o cliente recebe o preço e a disponibilidade sem esperar um atendente.

☑️ **Pedido já montado:** a equipe recebe o pedido com os produtos e os preços do cadastro, pronto para conferir.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Vendas**, seção **IA que vende pelo PDV**. O atalho **Opções do PDV**, no fim do menu do PDV, abre a mesma aba.
>
> ➡️ Em **A IA do atendimento vende pelo catálogo do PDV**, escolha **Sim**.
>
> ➡️ Decida em **A IA confirma o pedido sozinha** se a IA confirma o pedido ou se a equipe confirma.
>
> ➡️ Com a confirmação pela IA, escolha em **Link de pagamento depois de confirmar** a conta que envia a cobrança, **Igual a "Enviar o link de pagamento ao confirmar o pedido"** ou **Não enviar link**.

## Os campos da seção

Acesse o menu **Configurações  ›  Opções  ›  Vendas**. A seção **IA que vende pelo PDV** fica logo depois da seção **PDV**, quando o **PDV** faz parte do seu plano. Cada campo aparece quando o anterior está em **Sim**.

🔘 **A IA do atendimento vende pelo catálogo do PDV:** liga a venda pela IA. Nas palavras da tela: *"Sim: a IA responde os preços, envia as fotos e monta o pedido com os produtos do PDV. Vale para as respostas dos prompts de IA."*

🔘 **A IA confirma o pedido sozinha:** decide quem confirma o pedido que a IA montou. Nas palavras da tela: *"Sim: depois do sim do cliente, a IA confirma o pedido e o estoque é baixado. Não: o pedido fica em rascunho e a equipe recebe a nota no atendimento para conferir e confirmar."*

🔘 **Link de pagamento depois de confirmar:** aparece só com **A IA confirma o pedido sozinha** em **Sim**. Nas palavras da tela: *"A IA envia ao cliente a cobrança pela conta escolhida. Aparecem só as contas configuradas no PDV."*

◽ **Uma das contas configuradas no PDV:** a IA envia a cobrança por ela.

◽ **Igual a "Enviar o link de pagamento ao confirmar o pedido":** a IA segue a conta escolhida nessa opção, na seção **PDV** da mesma aba. Com ela em **Não enviar (pelo botão Gerar link)**, a IA não envia link.

◽ **Não enviar link:** a IA confirma o pedido e não envia cobrança, mesmo com uma conta escolhida em **Enviar o link de pagamento ao confirmar o pedido**. A ajuda dessa opção avisa: *"A IA segue esta opção só quando a opção da IA pede."*

## O que o cliente recebe

Com **A IA do atendimento vende pelo catálogo do PDV** em **Sim**, a IA responde a pergunta de preço e de estoque com o que está no cadastro do produto. Quando o produto tem foto, a IA envia a imagem na conversa, com o nome e o preço na legenda — por exemplo, *"Caneca Azul — R$ 42,50"*.

A IA procura o produto pelo nome e pela descrição do cadastro, sem diferença de acento nem de maiúsculas: quem escreve *xicara pessego* ou *PRATO LIMAO* recebe a *Xícara Pêssego* ou o *Prato Limão*, e quem pergunta por *porcelana* acha o produto que tem essa palavra na descrição. As palavras podem vir em qualquer ordem e misturar o nome e a descrição: *limao prato* acha o *Prato Limão*, e *porcelana pessego* acha a *Xícara Pêssego*, que tem *porcelana* na descrição. Por isso vale escrever na descrição as palavras que o cliente usa para pedir o produto, como o material e a cor.

Quando o cliente pede a lista de produtos sem dizer o que procura, a IA não lista o catálogo inteiro: mostra alguns produtos, cada um numa linha com o preço, e oferece as categorias do catálogo para o cliente escolher. Escolhida a categoria, a IA mostra os produtos dela.

A lista precisa de espaço na resposta: no prompt do Setor, deixe o campo **Tokens** em 800 ou mais. Com menos, a resposta pode parar no meio da lista. O cliente recebe o texto até a última linha inteira, e o menu **Registro da IA** avisa que a resposta bateu no limite.

Quando o produto é vendido em pack, a IA diz o preço do pack e quanto sai cada unidade: um pack de 6 unidades por R$ 18,00 sai por R$ 3,00 a unidade.

Quando o cliente pede a foto numa mensagem seguinte, depois de a IA responder sobre o produto, a IA envia a foto do produto que acabou de oferecer, também com o nome e o preço na legenda, e a resposta dela vem logo depois. Sem foto nenhuma no cadastro do produto, a IA avisa o cliente que não tem foto daquele produto.

Quando o produto não tem a foto principal, a IA envia uma das fotos da galeria do produto, também com o nome e o preço. Se uma foto não abrir, a IA envia a próxima da galeria. E, quando o cliente pede para ver todas as fotos do produto, ou pede mais fotos ou outras fotos dele, a IA envia também as fotos da galeria do mesmo produto.

Quando o produto tem variações, como tamanhos, a IA responde o preço e o estoque de cada variação. Perguntada pelas opções do produto, a IA também lista os adicionais, com o preço de cada um.

Antes de montar o pedido, a IA diz ao cliente o total, já com os adicionais escolhidos: dois produtos de R$ 30,00 com um adicional de R$ 6,00 em cada saem por R$ 72,00, o mesmo valor do pedido. Quando o produto tem um adicional obrigatório, a IA pergunta qual o cliente quer, com as opções e os preços, antes de montar o pedido, e pergunta de novo se o cliente disser que não quer nenhum.

A IA que vende segue o prompt do Setor também no jeito de enviar a resposta. Com a opção **Dividir a resposta em várias mensagens** ligada no prompt, no menu **Prompts OPEN.AI**, a resposta chega ao cliente em várias mensagens curtas, como o preço dos produtos, o total e a pergunta de confirmação do pedido, cada um numa mensagem. Se o cliente escrever no meio, as mensagens que faltam não são enviadas, e a IA responde ao que ele escreveu. As que faltam também param quando alguém da equipe aceita o atendimento ou escreve nele. A seção **IA que vende pelo PDV** não tem opção própria para isso.

## O pedido que a equipe confere

Com **A IA confirma o pedido sozinha** em **Não**, o pedido que a IA monta fica em rascunho, com os produtos e as quantidades que o cliente escolheu na conversa e os preços do cadastro. Cada compra gera um pedido só: quando o cliente confirma na conversa, a IA não abre outro pedido.

Com produto de variação, o pedido leva a variação e os adicionais que o cliente escolheu, com o preço do adicional somado ao do produto. O pedido não é montado sem um adicional obrigatório do produto: a IA pergunta ao cliente qual ele quer.

Na conversa, a IA diz ao cliente o total e que a equipe vai conferir e confirmar o pedido. O atendimento recebe uma nota interna que começa com *"Pedido #24 montado pela IA com o cliente — confira e confirme."*, seguida dos itens e do total. Cada item aparece com a variação e os adicionais, como em *"1 x Pizza (Grande) + Catupiry · R$ 50,00"*. A equipe confere os produtos e confirma o pedido.

## O pedido que a IA confirma

Com **A IA confirma o pedido sozinha** em **Sim**, depois do sim do cliente a IA confirma o pedido, o estoque do produto é baixado, e a IA avisa o cliente na conversa que o pedido foi confirmado. Com uma conta em **Link de pagamento depois de confirmar**, escolhida ali ou pela opção **Igual a "Enviar o link de pagamento ao confirmar o pedido"**, a IA envia a cobrança por ela. Quando o link não pode ser gerado, o atendimento recebe uma nota interna como *"Pedido nº 209 confirmado pela IA, mas o link de pagamento não foi gerado — envie a cobrança."*, com os itens e o total, para a equipe enviar a cobrança.

Quando o cliente pede o link de um pedido que a IA já confirmou, como em *"E o link para pagar?"* ou *"Pode me mandar o link de pagamento?"*, a IA não monta outro pedido: ela tenta de novo a cobrança do mesmo pedido. Se o link não pode ser gerado, a IA diz ao cliente que a equipe envia a forma de pagamento, e o atendimento recebe a nota *"O cliente pediu o link do pedido nº 212, mas ele não pôde ser gerado — envie a cobrança."*, com os itens e o total. Com **Igual a "Enviar o link de pagamento ao confirmar o pedido"** e essa opção em **Não enviar (pelo botão Gerar link)**, a IA não tenta o link, e a nota é *"O cliente pediu o link do pedido nº 222. A loja não envia o link automático — envie a forma de pagamento."*, também com os itens e o total. Um novo *"Sim, confirmo"* do cliente também não gera outro pedido.

## Com a loja fechada

Com a loja fechada, a IA não vende: ela avisa o cliente e não monta nem confirma pedido, nem quando o cliente diz que quer. Vale para os três jeitos de a loja estar fechada:

◽ **Fechada na hora**, pelo botão **FECHAR A LOJA**, no menu **PDV  ›  Pedidos**.

◽ **Fora do horário da semana**, marcado em **Horários**, no **Cardápio digital**.

◽ **Num dia fechado**, como um feriado, marcado em **Dias fechados**, no mesmo lugar.

Na resposta, a IA diz o motivo e quando a loja volta, como *"estamos fora do horário de funcionamento. Retornamos às 18:00."* ou *"a loja está fechada hoje devido a um feriado municipal e voltará a funcionar em 12/12 às 00:00."* No fechamento na hora, o motivo é o que foi escrito ao fechar, como em *"a loja está fechada no momento devido à cozinha lotada e voltará a atender às 12:13."*

A IA avisa que a loja está fechada já na primeira resposta, antes de qualquer pedido, quando o cliente pergunta se a loja está aberta ou se pode comprar hoje ao procurar um produto, como em *"Boa tarde! A loja está aberta agora? Tem vaso verde?"*. A resposta traz o motivo e a hora da volta, como *"A loja está fechada agora, fora do horário de funcionamento. Voltamos às 18:00."*

Com a loja fechada, o horário que a IA diz é o da loja, mesmo que o prompt traga outro. No fechamento na hora com **Até eu reabrir**, a IA não promete hora: diz que ainda não há previsão. E, no fechamento na hora sem motivo, a IA não inventa um.

⚠️ Deixe o horário de funcionamento só no **Cardápio digital**. Quando o prompt ou a **Base de conhecimento** do prompt também traz um horário, a IA pode responder por esse texto sem consultar a loja e dizer que está fechada num horário em que a loja está aberta.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Liguei a IA que vende pelo catálogo e a IA não responde o preço do produto.** A opção vale para as respostas dos prompts de IA: o atendimento precisa estar num Setor em que a IA responde o cliente pelo prompt.
>
> **A IA que vende pelo catálogo envia o link de pagamento?** Envia quando confirma o pedido sozinha e há uma conta em **Link de pagamento depois de confirmar**, escolhida ali ou pela opção **Igual a "Enviar o link de pagamento ao confirmar o pedido"**. Na lista aparecem só as contas configuradas no PDV; com **Não enviar link**, a IA não envia link, e a cobrança fica com a equipe.
>
> **Escolhi uma conta em Enviar o link de pagamento ao confirmar o pedido. A IA envia o link também?** Só com **Link de pagamento depois de confirmar** em **Igual a "Enviar o link de pagamento ao confirmar o pedido"**. Com **Não enviar link**, a IA confirma o pedido sem enviar cobrança, como avisa a ajuda da opção: *"A IA segue esta opção só quando a opção da IA pede."*
>
> **O cliente pediu o link de pagamento depois de confirmar. A IA monta outro pedido?** Não. A IA tenta de novo a cobrança do pedido já confirmado; se o link não pode ser gerado, ela diz ao cliente que a equipe envia a forma de pagamento, e o atendimento recebe uma nota interna para a equipe enviar a cobrança.
>
> **Quem confirma o pedido que a IA montou?** Depende de **A IA confirma o pedido sozinha**: com **Sim**, a IA confirma depois do sim do cliente; com **Não**, o pedido fica em rascunho e a equipe confirma, a partir da nota interna no atendimento.
>
> **A IA que vende pelo catálogo abre um pedido novo a cada mensagem do cliente?** Não. Cada compra gera um pedido só, com os produtos e o total da conversa: quando o cliente confirma, a IA não abre outro pedido. Com **A IA confirma o pedido sozinha** em **Não**, é esse pedido que a nota interna do atendimento mostra para a equipe conferir.
>
> **A IA que vende pelo catálogo entende as variações do produto, como o tamanho?** Entende. A IA responde o preço e o estoque de cada variação e põe no pedido a variação e os adicionais que o cliente escolheu, com o preço do adicional somado. Quando o produto tem um adicional obrigatório, a IA pergunta qual o cliente quer antes de montar o pedido.
>
> **O total que a IA que vende pelo catálogo diz ao cliente inclui os adicionais?** Inclui. Antes de montar o pedido, a IA diz o total já com os adicionais escolhidos, o mesmo valor que o pedido traz.
>
> **A IA que vende pelo catálogo envia as fotos da galeria do produto?** Envia. Sem a foto principal, a IA envia uma foto da galeria; quando o cliente pede para ver todas as fotos do produto, ou pede mais fotos ou outras fotos dele, a IA envia também as da galeria.
>
> **A IA que vende pelo catálogo acha o produto se o cliente escrever sem acento?** Acha. A IA procura pelo nome e pela descrição do produto no cadastro, sem diferença de acento nem de maiúsculas: *pessego* acha o produto *Pêssego*, e *PRATO LIMAO* acha o *Prato Limão*.
>
> **A IA que vende pelo catálogo manda o catálogo inteiro quando o cliente pede a lista de produtos?** Não. Sem um produto procurado, a IA mostra alguns produtos com o preço e oferece as categorias; quando o cliente escolhe uma categoria, ela mostra os produtos dessa categoria.
>
> **A lista de produtos da IA que vende pelo catálogo parou no meio. O que faço?** Aumente o campo **Tokens** do prompt do Setor, no menu **Prompts OPEN.AI**, para 800 ou mais: é ele que limita o tamanho da resposta.
>
> **A IA que vende pelo catálogo diz o preço de cada unidade do pack?** Diz. No produto vendido em pack, a IA responde o preço do pack e quanto sai cada unidade, como R$ 3,00 a unidade num pack de 6 por R$ 18,00.
>
> **A IA que vende pelo catálogo envia a foto se o cliente pedir depois?** Envia. Quando o cliente pede a foto numa mensagem seguinte, a IA envia a foto do produto que acabou de oferecer, com o nome e o preço na legenda.
>
> **A IA que vende pelo catálogo pode responder em várias mensagens curtas?** Pode. A IA que vende segue o prompt do Setor: com a opção **Dividir a resposta em várias mensagens** ligada no prompt, a resposta chega ao cliente em várias mensagens curtas. A seção **IA que vende pelo PDV** não tem opção própria para isso.
>
> **A IA que vende pelo catálogo vende com a loja fechada?** Não. Com a loja fechada na hora, fora do horário da semana ou num dia fechado, a IA avisa o cliente e não monta nem confirma pedido. Ela diz o motivo e quando a loja volta, pelo horário da loja; com **Até eu reabrir**, diz que ainda não há previsão.
>
> **O cliente pergunta se a loja está aberta, e ela está fechada. O que a IA que vende pelo catálogo responde?** Que a loja está fechada, com o motivo e a hora da volta, já na primeira resposta e sem montar pedido, quando o cliente pergunta se a loja está aberta ou se pode comprar hoje ao procurar um produto.
>
> **Como vejo o que a IA que vende pelo catálogo pesquisou nos produtos?** No menu **Registro da IA**, que o administrador da empresa abre: clique na linha da resposta, e o passo **3. Fez consultas aos sistemas** mostra cada pesquisa nos produtos, com o que a IA pediu e o que recebeu de volta.
>
> **Quem pode ligar a IA que vende pelo catálogo?** O administrador. A seção **IA que vende pelo PDV** fica no menu **Configurações**, que o supervisor e o atendente não abrem.
