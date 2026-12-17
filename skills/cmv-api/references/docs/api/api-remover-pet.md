# API Remover Pet

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-remover-pet
- **Categoria:** APIs
- **Menu:** APIs › Serviços › API Remover Pet

---

🧩 Remove **um pet** da ficha do tutor, sem apagar os atendimentos dele.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/servicos/itens-do-cliente/{petId}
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

➡️ Esta chamada não tem payload. O id do pet vai no endereço, no lugar de `{petId}`: é o `id` que a lista de pets do contato traz.

◽ O pet some das listas, mas não é apagado: os atendimentos de antes continuam ligados a ele, e a lista de pets do contato com `?todos=true` ainda o traz.

➡️ **A resposta traz o pet** removido.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/servicos/itens-do-cliente/{petId}',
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
curl -X DELETE 'https://api2.chatmasterveloz.com/api/servicos/itens-do-cliente/{petId}' -H 'Authorization: Bearer {seutokenaqui}'
```
