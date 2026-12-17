# API Listar Movimentações do Estoque

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-movimentacoes-do-estoque
- **Categoria:** APIs
- **Menu:** APIs › Produtos › API Listar Movimentações do Estoque

---

🧩 Obter **o histórico do estoque** de um produto, do movimento mais novo ao mais antigo.

⚠️ Esta chamada é exclusiva do **PDV**.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/products/{produtoId}/estoque?tipo={tipoDoMovimento}&de={dataInicio}&ate={dataFim}&pageNumber={pageNumber}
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
// sem payload — os filtros vão na própria URL
```

➡️ Esta chamada não tem payload. Os filtros são informados como **query** na URL, e todos são opcionais.

◽ O `produtoId` vai no próprio endereço: é o `id` do produto.

◽ **tipo:** `entrada`, `saida`, `ajuste`, `venda` ou `cancelamento`.

◽ **de** e **ate:** a partir de e até esse dia, no formato `AAAA-MM-DD` ou `DD/MM/AAAA`.

◽ **variacaoId:** só os movimentos desta variação.

◽ **estoqueId:** na empresa que usa os **Estoques por loja**, só os movimentos desta loja. Loja que não existe é recusada.

◽ **pageNumber:** a página, de **20 em 20**. Padrão `1`. O `hasMore` da resposta diz se há outra página, e o `count`, quantos movimentos há.

➡️ **A resposta traz o `produto`**, com o saldo em `estoque`, o `estoqueMinimo` e o `estoqueBaixo`, as `variacoes`, com o saldo de cada uma, e os `movimentos`.

◽ Na empresa que usa os **Estoques por loja**, a resposta traz também `estoques`, com o saldo de cada loja e, em `variacoes`, o saldo de cada variação naquela loja (`variacaoId` e `saldo`). A variação só aparece numa loja depois do primeiro movimento dela ali.

◽ Cada movimento traz `tipo`, `quantidade` (negativa na saída e na venda), `saldoAnterior`, `saldoPosterior`, `motivo`, `pedidoId` e `pedidoNumero` (o pedido da venda), `variacaoId`, quem lançou em `usuario` e `createdAt`.

◽ O `usuario` vem com o `id` e o `nome` de quem lançou pela tela, ou do `userId` enviado na chamada. Ele vem `null` quando a mudança chegou pela API sem usuário: o cadastro e a sincronização do produto, o movimento sem `userId` e a venda ou o cancelamento do pedido pela API.

◽ Com os **Estoques por loja**, cada movimento diz também a loja, em `estoque` (`id` e `nome`), que vem `null` nos movimentos de antes das lojas.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/products/{produtoId}/estoque?tipo={tipoDoMovimento}&de={dataInicio}&ate={dataFim}&pageNumber={pageNumber}',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/products/{produtoId}/estoque?tipo={tipoDoMovimento}&de={dataInicio}&ate={dataFim}&pageNumber={pageNumber}' -H 'Authorization: Bearer {seutokenaqui}'
```
