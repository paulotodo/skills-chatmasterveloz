# Estoques por loja

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/estoques-por-loja
- **Categoria:** Recursos
- **Menu:** PDV › Estoques por loja

---

🧩 Sua empresa vende em mais de um endereço, ou guarda mercadoria num depósito, e o estoque da plataforma é um número só para tudo? Com os **Estoques por loja**, cada loja (ou depósito) tem o seu saldo de cada produto, e o catálogo continua um só.

Com as lojas cadastradas, cada venda baixa da loja que as regras da empresa definem, a mercadoria passa de uma loja para outra por transferência, e cada pessoa da equipe vê só as lojas que o cadastro dela libera.

Ideal para:

☑️ **Loja e depósito:** Separa o que está à venda do que está guardado, e registra a reposição como transferência.

☑️ **Várias unidades:** Cada unidade vende do próprio estoque, e o total de cada produto continua somado.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **PDV  ›  Produtos** e, em **Mais ações**, clique em **Estoques por loja**.
>
> ➡️ Digite o nome em **Novo estoque** e clique em **ADICIONAR**. A primeira loja vira a padrão e recebe o saldo de hoje de cada produto.
>
> ➡️ No menu **Configurações  ›  Opções  ›  Vendas**, seção **PDV**, escolha **De qual loja a venda baixa o estoque** e **Quem não tem loja no cadastro vê**.
>
> ➡️ Marque as lojas de cada pessoa no menu **Equipe**: edite a pessoa e, na aba **Permissões**, use **Lojas (estoques) que vê**.
>
> ➡️ Para passar mercadoria de uma loja para outra, clique em **Movimentar estoque** na linha do produto e escolha o movimento **Transferência**.

## Cadastrar as lojas

Acesse o menu **PDV  ›  Produtos  ›  Mais ações  ›  Estoques por loja**. Só o administrador vê esse item. A janela **Estoques por loja** explica: *"Cada loja (ou depósito) tem o seu saldo de cada produto; o catálogo continua um só. A venda baixa da loja que as Opções do PDV definem."*

🔘 **Novo estoque:** o nome da loja ou do depósito, com até 80 letras, como *Loja Centro*. O botão **ADICIONAR** cria a loja. Nome repetido é recusado, mesmo com outras maiúsculas, com o aviso *"Já existe um estoque com esse nome."*

A primeira loja vira a **Padrão** e recebe o saldo de hoje de cada produto: o total não muda, só passa a ficar nela. As lojas seguintes começam com saldo zero e recebem mercadoria por entrada ou por transferência.

Na linha de cada loja ficam as ações:

🔘 **Renomear:** troca o nome da loja.

🔘 **Tornar padrão:** passa o selo **Padrão** para esta loja, sem mover saldo nenhum.

🔘 **Apagar (só vazio):** apaga a loja sem saldo. Com saldo, a tela avisa *"Só dá para apagar o estoque vazio. Transfira ou zere o saldo antes."*

🔘 **Ativo:** desligado, a loja guarda o saldo, mas não recebe entrada, saída nem transferência até ser religada.

⚠️ A loja padrão não se apaga nem se desativa: para apagá-la, torne outra loja padrão antes. Por isso, depois da primeira loja cadastrada, a empresa não volta ao estoque único.

## De qual loja a venda baixa

As regras ficam no menu **Configurações  ›  Opções  ›  Vendas**, seção **PDV**, logo depois de **PDV: vender sem estoque**. As duas opções aparecem quando a empresa já tem uma loja cadastrada.

🔘 **De qual loja a venda baixa o estoque:**

◽ **Da loja de quem fez o pedido:** a loja do cadastro de quem vende.

◽ **Da loja da conexão por onde o pedido entrou:** a loja ligada à Conexão do atendimento em que o pedido foi feito.

◽ **Da loja escolhida no pedido:** quem vende escolhe a loja na própria venda, no campo **Loja (estoque)**.

Nas palavras da tela: *"Sem a loja que esta opção pede, a venda baixa da loja de quem vendeu e, sem ela, do estoque padrão."* A venda de balcão, que não tem Conexão, segue essa mesma regra quando a opção pede a loja da conexão.

🔘 **Quem não tem loja no cadastro vê:** *Todas as lojas* ou *Nenhuma loja*. Nas palavras da tela: *"Vale para os usuários sem loja marcada no cadastro. O administrador vê todas."*

O pedido baixa o estoque quando é confirmado, e o pedido cancelado devolve o estoque à loja de onde a venda baixou. No menu **PDV  ›  Pedidos**, o **Abrir pedido** mostra a loja abaixo da **Observação**, como *"Estoque baixado da loja Loja Centro"*.

## Onde se liga a loja

🔘 **Lojas (estoques) que vê:** no cadastro da pessoa, no menu **Equipe**, aba **Permissões**. Marque uma ou mais lojas. A tela explica: *"Vazio: segue a opção da empresa (todas ou nenhuma)."* É a loja marcada aqui que vale na regra **Da loja de quem fez o pedido**.

🔘 **Loja (estoque) desta conexão:** no cadastro da Conexão, no menu **Conexões**. Conforme o canal da Conexão, o campo fica na aba **Setores & Tempos** ou logo abaixo de **Setores**. Escolha uma das lojas, ou *O estoque padrão*. Nas palavras da tela: *"O pedido que entra por esta conexão baixa desta loja, quando as Opções do PDV pedem a loja da conexão."*

## A loja na venda

Com a regra **Da loja escolhida no pedido**, a venda no **Balcão**, a janela **Novo pedido** da conversa e o rascunho reaberto pelo **Abrir pedido**, no menu **PDV  ›  Pedidos**, ganham o campo **Loja (estoque)**, com a ajuda *"De qual loja a venda baixa o estoque."* A lista mostra só as lojas que a pessoa vê.

➡️ Quem tem loja no cadastro começa em **A minha loja (ou a padrão)**: a venda baixa da loja do cadastro dela, sem precisar escolher a loja a cada venda.

➡️ Quem não tem loja no cadastro começa em **A loja padrão**: a venda baixa da loja padrão.

O *Em estoque* de cada item segue a loja escolhida, também em **A loja padrão**. Quando a quantidade passa do saldo da loja, o item mostra quanto há, como *"Só 3 em estoque"*, ou *"Só 0 em estoque"* com a loja zerada. Se a empresa não vende sem estoque, a venda não fecha até a quantidade ser ajustada ou outra loja ser escolhida: na janela do pedido, o aviso *"Há item com quantidade maior que o estoque. Ajuste a quantidade para confirmar."* aparece e **CONFIRMAR E ENVIAR** fica desativado.

O rascunho guarda a loja escolhida: salvo com **SALVAR RASCUNHO**, ele volta pelo **Abrir pedido** com a mesma loja e o *Em estoque* dela.

Com as outras duas regras, o campo **Loja (estoque)** não aparece no **Balcão**, e o *Em estoque* mostra o saldo da loja de quem vende, ou da loja padrão para quem não tem loja no cadastro.

## Transferir entre lojas

O botão **Movimentar estoque**, na linha do produto em **Produtos**, abre a janela **Estoque**, com o total do produto e o saldo de cada loja, e *(Padrão)* ao lado da loja padrão. Em **Movimento**, escolha **Transferência**:

🔘 **Da loja** e **Para a loja:** de onde a mercadoria sai e para onde vai. A loja escolhida em **Da loja** não aparece em **Para a loja**.

🔘 **Variação:** no produto com variações, a variação transferida.

🔘 **Quantidade** e **Motivo:** o motivo é opcional, com até 400 letras. Acima disso, a tela avisa *"O motivo da transferência passa de 400 letras. Encurte o texto e tente de novo."*, e nada é gravado.

O botão **REGISTRAR** grava a transferência, com o aviso *"Transferência registrada."* Sem saldo suficiente na loja de origem, a tela avisa *"Não há estoque suficiente para essa saída."*

A transferência não muda o total do produto. O **Histórico** ganha dois movimentos: uma saída na loja de origem, com o motivo *"Transferência para Depósito — reposição"*, e uma entrada na loja de destino, com o motivo *"Transferência de Loja Centro — reposição"*.

Na **Entrada**, na **Saída** e no **Ajuste (contagem)**, o campo **Loja** diz em qual loja o movimento entra: o saldo antes e depois é o daquela loja, e o total do produto anda junto.

O **Histórico** da janela **Estoque** ganha a coluna **Loja** e o filtro **Ver a loja**, com *Todas as lojas* ou uma loja só. Na lista de **Produtos**, o card de cada produto mostra, abaixo do estoque, o saldo de cada loja, como *"Loja Centro: 5 · Depósito: 2"*, e acompanha cada movimento.

## Quem vê cada loja

O administrador vê todas as lojas. Para as outras pessoas, valem as lojas marcadas em **Lojas (estoques) que vê**; sem nenhuma marcada, vale a opção **Quem não tem loja no cadastro vê**.

O item **Estoques por loja**, em **Mais ações**, é só do administrador. O atendente não abre **Produtos**: ele vende da loja do cadastro dele e, no campo **Loja (estoque)**, vê só as lojas marcadas para ele.

Com *Nenhuma loja*, o supervisor sem loja no cadastro abre a janela **Estoque** sem saldo de loja e sem histórico, e o card do produto fica sem a linha do estoque. Ao tentar lançar um movimento, a tela avisa: *"Você não vê esta loja. Peça ao administrador para incluí-la no seu cadastro."*

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Criei a primeira loja nos Estoques por loja. O estoque dos produtos mudou?** Não. O total de cada produto continua o mesmo: o saldo de hoje passa inteiro para a primeira loja, que vira a padrão.
>
> **Posso apagar a loja padrão dos Estoques por loja?** Não. Torne outra loja padrão antes, em **Tornar padrão**. A loja padrão também não pode ser desativada.
>
> **Por que não consigo apagar uma loja nos Estoques por loja?** Só a loja sem saldo é apagada. Transfira o saldo de cada produto para outra loja, ou zere o saldo, e apague.
>
> **A venda baixou de uma loja diferente da que eu esperava. Por quê?** Quem decide é a opção **De qual loja a venda baixa o estoque**, no menu **Configurações  ›  Opções  ›  Vendas**, seção **PDV**. Sem a loja que a regra pede, a venda baixa da loja de quem vendeu e, sem ela, da loja padrão.
>
> **O atendente vê só uma loja no campo Loja (estoque). Está certo?** Sim. O campo **Loja (estoque)** mostra só as lojas marcadas em **Lojas (estoques) que vê**, no cadastro dele, no menu **Equipe**.
>
> **Cancelei um pedido. O estoque volta para qual loja?** Para a loja de onde a venda baixou, a mesma que o **Abrir pedido** mostra em *Estoque baixado da loja*.
>
> **A transferência entre lojas muda o total do produto?** Não. A transferência tira da loja de origem e põe na de destino, e o total do produto continua igual.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Loja fora do cadastro:** a tela avisa *"Você não vê esta loja. Peça ao administrador para incluí-la no seu cadastro."* **Solução:** o administrador marca a loja em **Lojas (estoques) que vê**, no cadastro da pessoa, no menu **Equipe**, aba **Permissões**.
