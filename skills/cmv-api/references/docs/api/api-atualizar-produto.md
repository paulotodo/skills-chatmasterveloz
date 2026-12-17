# API Atualizar Produto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-produto
- **Categoria:** APIs
- **Menu:** APIs › Produtos › API Atualizar Produto

---

🧩 Atualiza os dados de **um produto existente** no catálogo — só o que vier no corpo muda.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/products
```

##### Método

```
PUT
```

##### Autenticação

```
Bearer {seutokenaqui}
```

##### Payload

```javascript
{
  "id": 9,
  "name": "Consultoria Premium",
  "price": 1800.00,
  "description": "Consultoria personalizada para empresas - versão 2026",
  "details": "Inclui 10 horas mensais, relatórios detalhados e acompanhamento semanal.",
  "imageUrl": "https://meusite.com/imagens/consultoria.jpg"
}
```

➡️ **“id”:** ID do produto a ser atualizado. **Obrigatório.**

➡️ **“name”:** novo nome do produto, com até 120 caracteres.

◽ Mais de 120 caracteres é recusado, e nada do corpo é gravado.

➡️ **“price”:** novo preço em formato decimal, com os centavos depois do **ponto** — por exemplo, `1800.00`.

➡️ **“description”:** nova descrição curta do produto. `null` deixa vazio.

➡️ **“details”:** novos detalhes ou especificações do produto. `null` deixa vazio.

➡️ **“imageUrl”:** novo endereço público da imagem do produto.

➡️ **“precoAnterior”:** novo preço antes da promoção, que a loja online mostra riscado. Com `59.90` aqui e `49.90` no `price`, o cliente vê o desconto e paga R$ 49,90. É o campo **Preço antes da promoção (riscado)** do cadastro, e precisa ser maior que o `price`.

◽ Vai com ponto ou com vírgula: `59.90` e `"59,90"` gravam o mesmo valor. `0` ou `null` tiram a promoção.

◽ Valor que não é número, ou negativo, é recusado, e o valor que estava fica.

◽ Valor igual ao `price`, ou menor, também é recusado. Sem o `price` no corpo, a comparação é com o preço gravado.

➡️ **“custo”:** novo custo de uma unidade para a loja, com os centavos depois do **ponto** — por exemplo, `12.50`. É dele que o **Relatório do PDV** tira o lucro e a margem. `null` apaga o custo.

◽ Valor que não é número é recusado.

➡️ **“sku”:** novo código do produto (SKU). Ele não se repete na empresa, nem com maiúsculas e minúsculas trocadas: o código de outro produto é recusado, com o nome do produto que o tem. Vazio (`""`) deixa o produto sem SKU.

➡️ **“codigoDeBarras”:** novo código de barras da embalagem — EAN, GTIN ou o código da etiqueta —, com até 64 caracteres: letras, números e `-` `.` `/` `+`. Com ele, o leitor de código de barras do Balcão acha o produto. Vazio (`""`) deixa o produto sem código de barras.

◽ Ele não se repete na empresa, nem com maiúsculas e minúsculas trocadas: o código de outro produto, como código de barras ou como um dos outros códigos, é recusado, e a resposta diz qual produto já o usa.

◽ Os espaços são retirados: `789 1000 100103` é gravado como `7891000100103`.

◽ Outro caractere, ou mais de 64, é recusado.

➡️ **“outrosCodigosDeBarras”:** a nova lista dos outros códigos de barras do mesmo produto, como os de outra embalagem ou de outro fabricante, com até 20: `["7891234567888", "17891234567892"]`. Cada um segue a regra do `codigoDeBarras`, e o leitor de código de barras do Balcão, a busca da lista de produtos e a consulta pelo código de barras acham o produto por qualquer um deles.

◽ A lista enviada fica no lugar da atual, na ordem enviada, e o código que não vier é tirado do produto. Sem o campo, a lista fica como está; `[]` ou `null` tira todos.

◽ O código igual ao `codigoDeBarras` pode vir na lista: ele é ignorado e não conta nos 20. Os repetidos, mesmo com maiúsculas e minúsculas trocadas ou com espaços nas pontas, ficam uma vez só.

◽ O código que já está em uso em outro produto, como código de barras ou como um dos outros códigos, é recusado, e nada do corpo é gravado.

◽ Mais de 20 códigos é recusado, e a lista que estava fica.

➡️ **“marca”:** nova marca do produto, com até 60 caracteres. na Loja digital, os produtos são organizados, buscados e filtrados pela marca. Vazio (`""`) deixa o produto sem marca.

◽ Mais de 60 caracteres é recusado.

➡️ **“categoriaId”:** o ID da nova categoria de produto — a lista de categorias vem em `GET /api/pdv/categorias`. `null` deixa o produto sem categoria.

◽ Categoria que não existe na empresa é recusada.

➡️ **“categoria”:** a categoria pelo nome, para quem não guarda o ID: `Bebidas` ou, com a subcategoria, `Bebidas › Cafés` (o `>` também vale). A categoria ou a subcategoria que não existe é criada na hora, ativa e com o nome como foi enviado.

◽ Maiúsculas, acentos e espaços nas pontas não contam: `bebidas > cafes` acha a **Bebidas › Cafés** que já existe, sem criar outra.

◽ Até dois níveis, categoria e subcategoria. Com três, ou com um valor que não é texto, a chamada é recusada, e nenhuma categoria é criada.

◽ Com o `categoriaId` junto, vale o `categoriaId`, e a categoria do nome não é criada. Vazio (`""`) ou `null` deixa o produto sem categoria.

➡️ **“ativo”:** `false` deixa o produto **inativo**: ele sai do Cardápio digital e da Loja digital, mas continua no cadastro. `true` volta a mostrar.

➡️ **“exibicaoVitrine”:** para a empresa que usa as duas vitrines, em qual o produto aparece: `ambas`, `cardapio` (só no Cardápio digital) ou `loja` (só na Loja digital). É a lista **Em qual vitrine aparece** do cadastro.

◽ Outro valor é recusado.

➡️ **“exibicaoCanal”:** onde o produto aparece no Cardápio digital: `todos`, `cardapio` (só no pedido online) ou `mesa` (só no QR Code da mesa).

◽ Outro valor é recusado.

➡️ **“tipo”:** `produto` ou `servico`. O serviço não tem estoque: mudar para `servico` desliga o `controlaEstoque`, e ele não volta a ligar enquanto o produto for serviço.

◽ Outro valor é gravado como `produto`.

➡️ **“controlaEstoque”:** `true` liga o controle de estoque do produto.

➡️ **“estoque”:** o saldo do produto como o seu sistema tem agora, com até três casas depois do ponto, como `12.5`. Diferente do saldo atual, ele entra no histórico do estoque como um ajuste, com o motivo *Sincronização pela API*; igual, nada é registrado.

◽ O produto precisa estar com o controle de estoque ligado e não ter variações: o saldo de cada variação muda pela movimentação de estoque (`POST /api/products/{produtoId}/estoque`). Sem o controle, o `estoque` igual ao atual é ignorado.

◽ Valor negativo, ou que não é número, é recusado, e nada do corpo é gravado.

➡️ **“estoqueId”:** na empresa que usa os **Estoques por loja**, a loja do `estoque` enviado: o saldo e o ajuste são os daquela loja. Sem ele, o `estoque` é o saldo da loja padrão, e não o total do produto.

◽ Com várias lojas, mande o saldo de cada uma numa chamada, com o `estoqueId` dela.

◽ Loja que não existe na empresa é recusada, e nada do corpo é gravado.

➡️ **“estoqueMinimo”:** com o saldo no mínimo ou abaixo dele, o produto aparece como estoque baixo. `null` tira o mínimo.

➡️ **“insumos”:** a **Ficha de insumos** do produto composto: a venda baixa do estoque os insumos, e não o produto. Cada linha traz o `productId` do insumo e a `quantidade` dele numa unidade do produto, até três casas — `[{"productId": 12, "quantidade": 0.25}]`. O insumo é um produto com controle de estoque e sem variações. `null` tira a ficha; sem o campo, ela fica como está.

➡️ **“variacoes”:** a lista completa das **Variações**, que fica no lugar da atual: a que vem com o `id` continua, com o `nome` e o `preco` enviados; a que vem sem `id` nasce com o estoque zerado; e a que não vem é apagada — `[{"id": 17, "nome": "P", "preco": 11}, {"nome": "M", "preco": 12}]`. `[]` apaga todas.

◽ O `id` de cada variação vem na consulta do produto.

◽ A variação que tem estoque não é apagada, e a chamada é recusada: zere o saldo dela antes.

◽ Nome de variação repetido é recusado.

➡️ **“adicionais”:** a lista completa dos grupos de **Adicionais**, que fica no lugar da atual: cada grupo com o `nome`, o `minimo` e o `maximo` de escolhas e as `opcoes`, cada uma com `nome` e `preco` — `[{"nome": "Bordas", "minimo": 0, "maximo": 1, "opcoes": [{"nome": "Catupiry", "preco": 5}]}]`. `[]` tira todos os grupos.

◽ O `maximo` não pode passar do número de opções: fora disso, o grupo é recusado.

➡️ **“unidadeDeVenda”:** para vender **a granel**: `kg`, `L` ou `m`. O `price`, o `custo` e o estoque passam a ser os de 1 kg, 1 L ou 1 m, e a quantidade dos pedidos aceita até três casas — `0.025` são 25 g.

◽ `null` volta a vender por unidade, e a `quantidadeMinima`, o `multiploDaQuantidade` e as `fracoesDaVitrine` voltam a `null`.

◽ Outro valor é gravado como `null`, e o produto fica vendido por unidade.

➡️ **“embalagemDeCompra”:** a embalagem em que a loja compra o produto, com a `quantidade` e o `custo` dela: `{"quantidade": 5, "custo": 100}` são 5 kg por R$ 100,00. O `custo` do produto é calculado a partir dela — no exemplo, R$ 20,00 o kg.

◽ A `quantidade` e o `custo` vão juntos: só um dos dois é recusado.

◽ `null` tira a embalagem, e o `custo` fica como estava.

➡️ **“quantidadeMinima”:** a granel, na loja online: o menor pedido, na unidade de venda — `0.2` são 200 g. Até três casas e até `1000`. `null` ou `0` tira o mínimo.

➡️ **“multiploDaQuantidade”:** a granel, na loja online: de quanto em quanto o cliente pede — `0.05` é de 50 g em 50 g. `null` ou `0` libera qualquer quantidade.

➡️ **“fracoesDaVitrine”:** a granel, na loja online: as porções prontas para o cliente escolher — `[0.25, 0.5, 1]` são 250 g, 500 g e 1 kg. Até 8, gravadas em ordem e sem repetir. Com elas, o mínimo e o múltiplo não valem. `null` ou a lista vazia `[]` fazem o cliente voltar a digitar a quantidade.

➡️ **“unidadesDoPack”:** para vender **em pack**: quantas unidades vêm nele, de `2` a `1000`. O `price` é o do pack — é ele que o carrinho, o pedido e o estoque usam —, e a loja online mostra também o preço de uma unidade, com *"Pack com 6 unidades por R$ 18,00"*. `null`, `0` ou `1` volta a vender como sempre.

◽ Número quebrado ou acima de `1000` é recusado.

◽ **Só no PDV:** `precoAnterior`, `custo`, `categoriaId`, `categoria`, `ativo`, `exibicaoVitrine`, `exibicaoCanal`, `tipo`, `controlaEstoque`, `estoque`, `estoqueId`, `estoqueMinimo`, `insumos`, `variacoes`, `adicionais` e a venda a granel e em pack — `unidadeDeVenda`, `embalagemDeCompra`, `quantidadeMinima`, `multiploDaQuantidade`, `fracoesDaVitrine` e `unidadesDoPack`.

◽ Os campos que você não enviar ficam como estão.

◽ Mudar o preço vale para as propostas feitas dali em diante. As que já foram emitidas **não** são recalculadas.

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
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
  "id": 9,
  "name": "Consultoria Premium",
  "price": 1800.00,
  "description": "Consultoria personalizada para empresas - versão 2026",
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/products' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"id":9,"name":"Consultoria Premium","price":1800,"description":"Consultoria personalizada para empresas - versão 2026","details":"Inclui 10 horas mensais, relatórios detalhados e acompanhamento semanal.","imageUrl":"https://meusite.com/imagens/consultoria.jpg"}'
```
