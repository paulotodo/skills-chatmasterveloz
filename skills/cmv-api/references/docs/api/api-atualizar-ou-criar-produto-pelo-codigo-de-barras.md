# API Atualizar ou Criar Produto pelo Código de Barras

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-ou-criar-produto-pelo-codigo-de-barras
- **Categoria:** APIs
- **Menu:** APIs › Produtos › API Atualizar ou Criar Produto pelo Código de Barras

---

🧩 Atualiza ou cria **um produto pelo código de barras**, sem precisar do ID: o produto com esse código é atualizado e, se ainda não existir, é criado.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/products/codigo-de-barras/{codigoDeBarras}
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
  "name": "Café Torrado e Moído 500 g",
  "price": 24.90,
  "description": "Café tradicional, torra média.",
  "details": "Pacote a vácuo de 500 g."
}
```

➡️ **“codigoDeBarras”:** o código de barras do produto, o que o leitor lê na embalagem. Vai no próprio endereço, no lugar de `{codigoDeBarras}`, e é por ele que o produto é achado. Os espaços e a diferença entre maiúsculas e minúsculas não contam.

◽ O código pode ser o `codigoDeBarras` do produto ou um dos `outrosCodigosDeBarras` dele: nos dois casos, é o mesmo produto que é atualizado.

◽ Achou o produto: só os campos enviados mudam, e a resposta traz o produto com `"criado": false`.

◽ O produto lido pelo `GET` pode voltar inteiro, só com o que mudou: `imageUrl`, `description` e `details` aceitam `null`, que vale como vazio, e no produto sem controle de estoque o `estoque` igual ao atual é ignorado.

◽ Não achou: o produto é criado com esse código de barras, e a resposta traz o produto com `"criado": true`. Para criar, o `name` e o `price` são obrigatórios.

◽ O corpo não precisa do `codigoDeBarras`. Se mandar, ele precisa ser um código deste produto: o do endereço, o `codigoDeBarras` dele ou um dos `outrosCodigosDeBarras`. Qualquer um deles é aceito, e o `codigoDeBarras` gravado não muda. Um código que não é deste produto é recusado. Os espaços nas pontas não contam. Para trocar o código de barras de um produto, atualize-o pelo `id`.

◽ O `id` e o `productId` no corpo são ignorados: quem decide o produto é o código do endereço.

➡️ **“name”:** nome do produto, com até 120 caracteres. **Obrigatório** para criar o produto.

◽ Mais de 120 caracteres é recusado.

➡️ **“price”:** preço em formato decimal, com os centavos depois do **ponto** — por exemplo, `24.90`. **Obrigatório** para criar o produto.

➡️ **“description”:** descrição curta do produto. `null` deixa vazio.

➡️ **“details”:** detalhes ou especificações do produto. `null` deixa vazio.

➡️ **“sku”:** o código do produto (SKU). Ele não se repete na empresa, nem com maiúsculas e minúsculas trocadas: o código que já está em uso em outro produto é recusado.

➡️ **“outrosCodigosDeBarras”:** os outros códigos de barras do mesmo produto, como os de outra embalagem ou de outro fabricante, numa lista de até 20: `["7891234567888", "17891234567892"]`. Cada um segue a regra do código de barras: até 64 caracteres, com letras, números e `-` `.` `/` `+`.

◽ No produto que já existe, a lista enviada fica no lugar da atual, e o código que não vier é tirado do produto. Sem o campo, a lista fica como está; `[]` ou `null` tira todos.

◽ O código igual ao `codigoDeBarras` do produto pode vir na lista: ele é ignorado e não conta nos 20. O código que já está em uso em outro produto, como código de barras ou como um dos outros códigos, é recusado.

➡️ **“categoria”:** a categoria pelo nome: `Bebidas` ou, com a subcategoria, `Bebidas › Cafés` (o `>` também vale). A categoria ou a subcategoria que não existe é criada na hora, ativa e com o nome como foi enviado.

◽ Maiúsculas, acentos e espaços nas pontas não contam: `bebidas > cafes` acha a **Bebidas › Cafés** que já existe, sem criar outra. Até dois níveis, categoria e subcategoria.

➡️ **“controlaEstoque”:** `true` liga o controle de estoque do produto.

➡️ **“estoque”:** o saldo do produto como o seu sistema tem agora, com até três casas depois do ponto, como `12.5`. Diferente do saldo atual, ele entra no histórico do estoque como um ajuste, com o motivo *Sincronização pela API*; igual, nada é registrado.

◽ O produto precisa estar com o controle de estoque ligado e não ter variações. Sem o controle, o `estoque` igual ao atual é ignorado, e o diferente é recusado.

➡️ **“estoqueId”:** na empresa que usa os **Estoques por loja**, a loja do `estoque` enviado. Sem ele, o `estoque` é o saldo da loja padrão, e não o total do produto: com várias lojas, mande o saldo de cada uma numa chamada, com o `estoqueId` dela.

◽ O corpo aceita também os outros campos do cadastro do produto, com as mesmas regras: `imageUrl`, `marca`, `precoAnterior`, `custo`, `categoriaId`, `ativo`, `exibicaoVitrine`, `exibicaoCanal`, `tipo`, `estoqueMinimo`, `insumos`, `variacoes`, `adicionais` e os da venda a granel e em pack.

◽ **Só no PDV:** `categoria`, `controlaEstoque`, `estoque`, `estoqueId`, `precoAnterior`, `custo`, `categoriaId`, `ativo`, `exibicaoVitrine`, `exibicaoCanal`, `tipo`, `estoqueMinimo`, `insumos`, `variacoes`, `adicionais` e a venda a granel e em pack.

◽ Com um campo recusado, nada é gravado, e nenhum produto é criado.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/products/codigo-de-barras/{codigoDeBarras}',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
  "name": "Café Torrado e Moído 500 g",
  "price": 24.90,
  "description": "Café tradicional, torra média.",
  "details": "Pacote a vácuo de 500 g."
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/products/codigo-de-barras/{codigoDeBarras}' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"name":"Café Torrado e Moído 500 g","price":24.9,"description":"Café tradicional, torra média.","details":"Pacote a vácuo de 500 g."}'
```
