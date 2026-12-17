# API Criar Produto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-criar-produto
- **Categoria:** APIs
- **Menu:** APIs › Produtos › API Criar Produto

---

🧩 Cria **um novo produto** no catálogo da empresa.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/products
```

##### Método

```
POST
```

##### Autenticação

```
Bearer {seutokenaqui}
```

##### Payload

```javascript
{
  "name": "Consultoria Premium",
  "price": 1500.00,
  "description": "Consultoria personalizada para empresas",
  "details": "Inclui 10 horas mensais, relatórios detalhados e acompanhamento semanal.",
  "imageUrl": "https://meusite.com/imagens/consultoria.jpg"
}
```

➡️ **“name”:** nome do produto, com até 120 caracteres. **Obrigatório.**

◽ Mais de 120 caracteres é recusado, e o produto não é criado.

➡️ **“price”:** preço em formato decimal, com os centavos depois do **ponto** — por exemplo, `1500.00`. **Obrigatório.**

➡️ **“description”:** descrição curta do produto.

➡️ **“details”:** detalhes completos ou especificações do produto.

➡️ **“imageUrl”:** endereço público da imagem do produto.

➡️ **“precoAnterior”:** o preço antes da promoção, que a loja online mostra riscado. Com `59.90` aqui e `49.90` no `price`, o cliente vê o desconto e paga R$ 49,90. É o campo **Preço antes da promoção (riscado)** do cadastro, e precisa ser maior que o `price`.

◽ Vai com ponto ou com vírgula: `59.90` e `"59,90"` gravam o mesmo valor. `0` ou `null` deixam o produto sem promoção.

◽ Valor que não é número, ou negativo, é recusado, e o produto não é criado.

◽ Valor igual ao `price`, ou menor, também é recusado.

➡️ **“custo”:** quanto custa uma unidade para a loja, com os centavos depois do **ponto** — por exemplo, `12.50`. É dele que o **Relatório do PDV** tira o lucro e a margem.

◽ Valor que não é número é recusado.

➡️ **“sku”:** o código do produto (SKU). Ele não se repete na empresa, nem com maiúsculas e minúsculas trocadas: o código que já está em uso é recusado, com o nome do produto que o tem.

➡️ **“codigoDeBarras”:** o código de barras da embalagem — EAN, GTIN ou o código da etiqueta —, com até 64 caracteres: letras, números e `-` `.` `/` `+`. Com ele, o leitor de código de barras do Balcão acha o produto.

◽ Ele não se repete na empresa, nem com maiúsculas e minúsculas trocadas: o código que já está em uso em outro produto, como código de barras ou como um dos outros códigos, é recusado, e a resposta diz qual produto já o usa.

◽ Os espaços são retirados: `789 1000 100103` é gravado como `7891000100103`.

◽ Outro caractere, ou mais de 64, é recusado.

➡️ **“outrosCodigosDeBarras”:** os outros códigos de barras do mesmo produto, como os de outra embalagem ou de outro fabricante, numa lista de até 20: `["7891234567888", "17891234567892"]`. Cada um segue a regra do `codigoDeBarras`, e o leitor de código de barras do Balcão, a busca da lista de produtos e a consulta pelo código de barras acham o produto por qualquer um deles.

◽ O código igual ao `codigoDeBarras` pode vir na lista: ele é ignorado e não conta nos 20. Os repetidos, mesmo com maiúsculas e minúsculas trocadas ou com espaços nas pontas, ficam uma vez só.

◽ O código que já está em uso em outro produto, como código de barras ou como um dos outros códigos, é recusado, e o produto não é criado.

◽ Mais de 20 códigos é recusado, e o produto não é criado.

➡️ **“marca”:** a marca do produto, com até 60 caracteres; os espaços do começo e do fim saem. na Loja digital, os produtos são organizados, buscados e filtrados pela marca.

◽ Mais de 60 caracteres é recusado.

➡️ **“categoriaId”:** o ID de uma categoria de produto da empresa — a lista de categorias vem em `GET /api/pdv/categorias`.

◽ Categoria que não existe na empresa é recusada.

➡️ **“categoria”:** a categoria pelo nome, para quem não guarda o ID: `Bebidas` ou, com a subcategoria, `Bebidas › Cafés` (o `>` também vale). A categoria ou a subcategoria que não existe é criada na hora, ativa e com o nome como foi enviado.

◽ Maiúsculas, acentos e espaços nas pontas não contam: `bebidas > cafes` acha a **Bebidas › Cafés** que já existe, sem criar outra.

◽ Até dois níveis, categoria e subcategoria. Com três, ou com um valor que não é texto, a chamada é recusada, e nenhuma categoria é criada.

◽ Com o `categoriaId` junto, vale o `categoriaId`, e a categoria do nome não é criada. Vazio (`""`) ou `null` deixa o produto sem categoria.

➡️ **“ativo”:** `false` cria o produto **inativo**: ele não aparece no Cardápio digital nem na Loja digital, mas continua no cadastro. Sem o campo, o produto nasce ativo.

➡️ **“exibicaoVitrine”:** para a empresa que usa as duas vitrines, em qual o produto aparece: `ambas` (o padrão), `cardapio` (só no Cardápio digital) ou `loja` (só na Loja digital). É a lista **Em qual vitrine aparece** do cadastro.

◽ Outro valor é recusado.

➡️ **“exibicaoCanal”:** onde o produto aparece no Cardápio digital: `todos` (o padrão), `cardapio` (só no pedido online) ou `mesa` (só no QR Code da mesa).

◽ Outro valor é recusado.

➡️ **“tipo”:** `produto` (o padrão) ou `servico`. O serviço não tem estoque: com `servico`, o `controlaEstoque` fica desligado, mesmo que venha `true`.

◽ Outro valor é gravado como `produto`.

➡️ **“controlaEstoque”:** `true` liga o controle de estoque do produto.

➡️ **“estoque”:** o saldo inicial do produto, com até três casas depois do ponto, como `12.5`. Vai junto com o `"controlaEstoque": true`. Sem o campo, o produto nasce com o saldo zerado.

◽ Sem o controle de estoque ligado, ou no serviço, a chamada é recusada, e o produto não é criado.

◽ O produto com `variacoes` não aceita o `estoque`: o saldo é de cada variação, e a chamada é recusada.

◽ Valor negativo, ou com mais de três casas, é recusado.

◽ O saldo entra no histórico do estoque como um ajuste, com o motivo *Cadastro pela API*.

◽ Depois do cadastro, o saldo muda pela movimentação de estoque (`POST /api/products/{produtoId}/estoque`) ou pelo `estoque` enviado na atualização do produto.

➡️ **“estoqueId”:** na empresa que usa os **Estoques por loja**, a loja em que o `estoque` entra. Sem ele, o saldo entra na loja padrão.

◽ Loja que não existe na empresa é recusada, e o produto não é criado.

➡️ **“estoqueMinimo”:** com o saldo no mínimo ou abaixo dele, o produto aparece como estoque baixo.

➡️ **“insumos”:** a **Ficha de insumos** do produto composto: a venda baixa do estoque os insumos, e não o produto. Cada linha traz o `productId` do insumo e a `quantidade` dele numa unidade do produto, até três casas — `[{"productId": 12, "quantidade": 0.25}]`. O insumo é um produto com controle de estoque e sem variações.

➡️ **“variacoes”:** as **Variações**, como tamanhos e sabores, cada uma com o `nome` e o `preco`, que vale no lugar do `price` do produto — `[{"nome": "P", "preco": 10}, {"nome": "G", "preco": 15}]`. Elas nascem ativas e com o estoque zerado.

◽ Nome de variação repetido é recusado.

➡️ **“adicionais”:** os grupos de **Adicionais**, como bordas e extras: cada grupo com o `nome`, o `minimo` e o `maximo` de escolhas e as `opcoes`, cada uma com `nome` e `preco` — `[{"nome": "Extras", "minimo": 0, "maximo": 2, "opcoes": [{"nome": "Queijo", "preco": 2}, {"nome": "Bacon", "preco": 3}]}]`.

◽ O `maximo` não pode passar do número de opções: fora disso, o grupo é recusado.

➡️ **“unidadeDeVenda”:** para vender **a granel**: `kg`, `L` ou `m`. O `price`, o `custo` e o estoque passam a ser os de 1 kg, 1 L ou 1 m, e a quantidade dos pedidos aceita até três casas — `0.025` são 25 g. Sem o campo, o produto é vendido por unidade.

◽ Outro valor é gravado como `null`, e o produto fica vendido por unidade.

➡️ **“embalagemDeCompra”:** a embalagem em que a loja compra o produto, com a `quantidade` e o `custo` dela: `{"quantidade": 5, "custo": 100}` são 5 kg por R$ 100,00. O `custo` do produto é calculado a partir dela — no exemplo, R$ 20,00 o kg.

◽ A `quantidade` e o `custo` vão juntos: só um dos dois é recusado.

➡️ **“quantidadeMinima”:** a granel, na loja online: o menor pedido, na unidade de venda — `0.2` são 200 g. Até três casas e até `1000`. Sem o campo, ou com `0`, não há mínimo.

➡️ **“multiploDaQuantidade”:** a granel, na loja online: de quanto em quanto o cliente pede — `0.05` é de 50 g em 50 g. Sem o campo, ou com `0`, vale qualquer quantidade.

➡️ **“fracoesDaVitrine”:** a granel, na loja online: as porções prontas para o cliente escolher — `[0.25, 0.5, 1]` são 250 g, 500 g e 1 kg. Até 8, gravadas em ordem e sem repetir. Com elas, o mínimo e o múltiplo não valem. Sem o campo, o cliente digita a quantidade.

➡️ **“unidadesDoPack”:** para vender **em pack**: quantas unidades vêm nele, de `2` a `1000`. O `price` é o do pack — é ele que o carrinho, o pedido e o estoque usam —, e a loja online mostra também o preço de uma unidade, com *"Pack com 6 unidades por R$ 18,00"*. Sem o campo, ou com `0` ou `1`, o produto é vendido como sempre.

◽ Número quebrado ou acima de `1000` é recusado.

◽ **Só no PDV:** `precoAnterior`, `custo`, `categoriaId`, `categoria`, `ativo`, `exibicaoVitrine`, `exibicaoCanal`, `tipo`, `controlaEstoque`, `estoque`, `estoqueId`, `estoqueMinimo`, `insumos`, `variacoes`, `adicionais` e a venda a granel e em pack — `unidadeDeVenda`, `embalagemDeCompra`, `quantidadeMinima`, `multiploDaQuantidade`, `fracoesDaVitrine` e `unidadesDoPack`.

◽ Campo que não existe no cadastro é ignorado, sem erro.

◽ O produto passa a aparecer nos seletores do painel: na oportunidade e na proposta do CRM, nas regras de encadeamento e nos comandos da IA.

◽ A chamada não envia nada a contato nenhum e não cria atendimento.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/products',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
  "name": "Consultoria Premium",
  "price": 1500.00,
  "description": "Consultoria personalizada para empresas",
  "details": "Inclui 10 horas mensais, relatórios detalhados e acompanhamento semanal.",
  "imageUrl": "https://meusite.com/imagens/consultoria.jpg"
}',
  CURLOPT_HTTPHEADER => array(
    'Content-Type: application/json',
    'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```

cURL:

```bash
curl -X POST 'https://api2.chatmasterveloz.com/api/products' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"name":"Consultoria Premium","price":1500,"description":"Consultoria personalizada para empresas","details":"Inclui 10 horas mensais, relatórios detalhados e acompanhamento semanal.","imageUrl":"https://meusite.com/imagens/consultoria.jpg"}'
```
