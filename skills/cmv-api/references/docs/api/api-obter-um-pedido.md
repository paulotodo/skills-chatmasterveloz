# API Obter um Pedido

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-obter-um-pedido
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Obter um Pedido

---

🧩 Obter **um pedido específico** do PDV, com os itens, os totais, os pagamentos, as datas e o retorno do seu sistema de gestão.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/pedidos/{pedidoId}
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

◽ O `pedidoId` vai no próprio endereço: é o ID do pedido, que vem na listagem dos pedidos e na resposta da criação.

➡️ **O pedido traz o `erp`**, o retorno do seu sistema de gestão: `situacao` (`enviado`, `faturado` ou `erro`), `numero` (o da pré-venda), `mensagem` e `atualizadoEm`.

◽ Sem retorno, o `erp` vem `null`.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/pdv/pedidos/{pedidoId}',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/pdv/pedidos/{pedidoId}' -H 'Authorization: Bearer {seutokenaqui}'
```
