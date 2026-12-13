# API Listar as Lojas do Estoque

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-as-lojas-do-estoque
- **Categoria:** APIs
- **Menu:** APIs › Produtos › API Listar as Lojas do Estoque

---

🧩 Obter **a lista das lojas do estoque** da empresa e as opções de qual loja a venda baixa.

⚠️ Esta chamada é exclusiva do **PDV**.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/estoques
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

➡️ **A resposta traz `estoques`**, com as lojas cadastradas em **Estoques por loja**: o `id`, que as chamadas de estoque usam como `estoqueId`, o `nome`, `padrao` (a loja padrão) e `ativo`.

◽ Na empresa sem lojas, a lista vem vazia, e o saldo de cada produto é um só.

➡️ **A resposta traz também `opcoes`**, com o que está escolhido nas opções do **PDV**:

◽ **estoqueDaVenda:** de qual loja a venda baixa o estoque. `usuario` é a loja de quem fez o pedido, `conexao` é a loja da conexão por onde o pedido entrou, e `pedido` é a loja escolhida no pedido.

◽ **semEstoqueVe:** o que vê quem não tem loja no cadastro. `todos` é todas as lojas, e `nenhum` é nenhuma loja.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/estoques',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/estoques' -H 'Authorization: Bearer {seutokenaqui}'
```
