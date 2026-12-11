# API Deletar Cupom de Desconto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-deletar-cupom-de-desconto
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Deletar Cupom de Desconto

---

🧩 Apaga **um cupom de desconto** do Cardápio digital.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/cupons/{cupomId}
```

##### Método

```
DELETE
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

◽ O `cupomId` vai no próprio endereço: é o ID do cupom, que vem na lista de cupons e na resposta da criação.

➡️ **Os pedidos que já usaram o cupom continuam com o desconto e o código.**

◽ Para parar de aceitar o cupom sem apagar, atualize o cupom com `"ativo": false`.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/pdv/cupons/{cupomId}',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'DELETE',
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
curl -X DELETE 'https://api2.chatmasterveloz.com/api/pdv/cupons/{cupomId}' -H 'Authorization: Bearer {seutokenaqui}'
```
