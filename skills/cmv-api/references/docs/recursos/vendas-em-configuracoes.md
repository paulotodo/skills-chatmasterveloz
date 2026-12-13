# Vendas em Configurações

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/vendas-em-configuracoes
- **Categoria:** Recursos
- **Menu:** Configurações › Vendas em Configurações

---

🧩 A aba **Vendas** reúne as opções dos recursos de venda da empresa, se disponíveis no seu plano: a seção **PDV**, com as regras de pedidos, pagamentos, entrega e impressão, a seção **IA que vende pelo PDV**, que deixa a IA do atendimento vender pelo catálogo, e a seção **CRM**, com a versão do CRM que a empresa usa e a regra da venda de mais de uma unidade.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Vendas**.
>
> ➡️ Para ir direto a um bloco do **PDV**, clique no subtítulo dele no índice do topo da aba.
>
> ➡️ Nos blocos com botão próprio, preencha e clique no botão do bloco, como **SALVAR**.
>
> ➡️ Para trocar a versão do CRM, desça até a seção **CRM** e escolha a **Versão do CRM**.
>
> ➡️ Para decidir como conta a venda de várias unidades, escolha a regra em **Venda em várias unidades conta**, na mesma seção.

## Os atalhos do menu

Dois atalhos do menu abrem esta aba direto, só para o administrador:

🔘 **Opções do PDV:** no fim do menu do PDV, abre a aba na seção **PDV**.

🔘 **Opções do CRM:** no fim do menu do CRM, abre a aba na seção **CRM**.

## A seção PDV

A seção **PDV** é a maior da aba **Vendas**. As primeiras opções vêm antes de qualquer subtítulo; dali em diante, as opções ficam em blocos, cada um com o seu subtítulo, como *Comissão do garçom*, *Taxa de entrega por bairro* e *Impressão térmica*.

Vários blocos do **PDV** têm o próprio botão, como **SALVAR**, **SALVAR COMISSÃO** e **SALVAR AVISOS**: preencha o bloco e clique no botão dele.

Na empresa que tem ao menos uma loja cadastrada em **Estoques por loja**, a seção mostra duas opções a mais, logo depois da opção de vender sem estoque:

🔘 **De qual loja a venda baixa o estoque:** *Da loja de quem fez o pedido*, *Da loja da conexão por onde o pedido entrou* ou *Da loja escolhida no pedido*. Sem a loja que a opção pede, a venda baixa da loja de quem vendeu e, sem ela, do estoque padrão.

🔘 **Quem não tem loja no cadastro vê:** *Todas as lojas* ou *Nenhuma loja*. Vale para os usuários sem loja marcada no cadastro; o administrador vê todas.

## A seção IA que vende pelo PDV

Logo depois da seção **PDV**, a seção **IA que vende pelo PDV** liga a venda pela IA do atendimento: com **A IA do atendimento vende pelo catálogo do PDV** em **Sim**, a IA responde os preços, envia as fotos e monta o pedido com os produtos do PDV. A seção ficava antes na aba **Automação**.

## O índice da aba Vendas

No topo da aba **Vendas** fica um índice: uma fileira com os subtítulos dos blocos da seção **PDV**. Clicar num subtítulo rola a tela até aquele bloco, sem precisar descer pela aba inteira. Entre as abas de **Opções**, só a **Vendas** tem índice.

## A seção CRM

🔘 **Versão do CRM:** escolhe qual CRM a empresa usa, *v1 — funil único (atual)* ou *v2 — múltiplos funis*. Trocar não move dado nenhum: cada versão guarda os próprios dados, e dá para voltar.

Com a *v2 — múltiplos funis* escolhida, a seção **CRM** mostra o selo *CRM v2 ativo*, o botão **GERENCIAR FUNIS**, que abre a tela de funis do CRM, e a opção **Venda em várias unidades conta**. Com a *v1 — funil único (atual)*, a seção fica só com a **Versão do CRM**.

O que está numa versão do CRM não aparece sozinho na outra. Na v2, cada funil tem um botão para importar o conteúdo da v1.

⚠️ A troca da **Versão do CRM** vale para a empresa inteira e é imediata. Se a equipe já trabalha no CRM v1, ao passar para a v2 ela encontra o quadro sem as oportunidades até a importação — combine com ela antes de trocar.

🔘 **Venda em várias unidades conta:** como conta a venda da oportunidade que tem mais de uma unidade responsável. Nas palavras da tela: *"Vale para as metas e o ranking das unidades quando a oportunidade tem mais de uma unidade responsável."* A mudança grava na hora, com o aviso *"Operação atualizada com sucesso."*

➡️ **O valor inteiro em cada unidade:** cada unidade recebe a venda com o valor completo.

➡️ **O valor dividido igualmente entre elas:** cada unidade recebe a venda, e o valor é dividido em partes iguais. Uma venda de R$ 100 em duas unidades conta uma venda e R$ 50 em cada uma.

➡️ **Só na primeira unidade escolhida:** só a unidade marcada primeiro na oportunidade recebe a venda.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Onde troco o CRM para a versão de múltiplos funis?** No menu **Configurações  ›  Opções  ›  Vendas**, seção **CRM**: em **Versão do CRM**, escolha *v2 — múltiplos funis*. Depois disso o menu do CRM ganha **Funis**, e o quadro passa a se chamar **Board**.
>
> **Trocar a Versão do CRM apaga o que já existe?** Não. Cada versão guarda os dados separadamente, e voltar para a anterior devolve o funil como estava.
>
> **A Versão do CRM saiu da seção *Webhooks | Eventos*?** Sim. Hoje ela fica na aba **Vendas**, seção **CRM**.
>
> **Uma oportunidade tem duas unidades responsáveis. A venda conta nas duas?** Depende da opção **Venda em várias unidades conta**, na seção **CRM** da aba **Vendas**: o valor inteiro em cada unidade, o valor dividido igualmente entre elas ou só na primeira unidade escolhida.
>
> **Onde ficou a IA que vende pelo PDV?** Na aba **Vendas**, na seção **IA que vende pelo PDV**, entre a seção **PDV** e a seção **CRM**.
>
> **Não encontro a opção Venda em várias unidades conta.** Ela aparece com a **Versão do CRM** em *v2 — múltiplos funis*. Com a *v1 — funil único (atual)*, a seção **CRM** mostra só a **Versão do CRM**.
