# API Obter um Produto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-obter-um-produto
- **Categoria:** APIs
- **Menu:** APIs › Produtos › API Obter um Produto

---

🧩 Obter **um produto específico** do catálogo da sua empresa.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/products/{produtoId}
```

##### Método

```
GET
```

##### Autenticação

```
Bearer {seutokenaqui}
```

##### Payload

```
// sem payload
```

➡️ Esta chamada não tem payload.

◽ O `produtoId` vai no próprio endereço: é o `id` que vem na lista de produtos e na resposta da criação. Produto que não existe é recusado.

◽ O produto traz `id`, `name`, `sku`, `codigoDeBarras`, a lista `outrosCodigosDeBarras` (vazia quando o produto não tem outros códigos), `marca`, `description`, `details`, `price`, `imageUrl`, a cobrança padrão em `recorrencia` e o `ativo`.

◽ O `price` vem como texto decimal, com ponto: `"35.90"`.

◽ **Só no PDV:** `custo`, `precoDelivery`, `categoriaId`, `tipo` (`produto` ou `servico`), as `variacoes`, os `adicionais`, a ficha de `insumos`, a galeria em `imagens`, o peso e as medidas, e o estoque — `controlaEstoque` e `estoqueResumo`, com o saldo, o mínimo e se está baixo.

◽ **Só no PDV, a venda a granel e em pack:** `unidadeDeVenda` (`kg`, `L` ou `m`), a `embalagemDeCompra` (`quantidade` e `custo`), a `quantidadeMinima`, o `multiploDaQuantidade` e as `fracoesDaVitrine` da loja online, e o `unidadesDoPack`. Produto vendido por unidade e fora de pack traz esses campos em `null`.

◽ A granel, o `price` e o `custo` são os de 1 kg, 1 L ou 1 m, e a `quantidadeMinima` e o `multiploDaQuantidade` vêm como texto decimal com três casas: `"0.200"`.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/products/{produtoId}',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'GET',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/products/{produtoId}' -H 'Authorization: Bearer {seutokenaqui}'
```
