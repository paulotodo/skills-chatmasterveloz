# API Obter o Histórico do Pet

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-obter-o-historico-do-pet
- **Categoria:** APIs
- **Menu:** APIs › Serviços › API Obter o Histórico do Pet

---

🧩 Obter **o histórico de um pet**: os atendimentos dele, do mais novo para o mais antigo, e o próximo horário marcado.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/servicos/itens-do-cliente/{petId}/historico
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

➡️ Esta chamada não tem payload. O id do pet vai no endereço, no lugar de `{petId}`: é o `id` que a lista de pets do contato traz.

◽ O pet de outra empresa responde igual ao que não existe.

➡️ **A resposta traz os atendimentos do pet**, cada um com o código, a situação, quando o pet entrou e saiu, o serviço pedido, o que foi feito, o porte e o peso anotados naquela visita, o total e quem atendeu.

◽ A resposta traz também o próximo horário marcado para o pet, quando houver.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/servicos/itens-do-cliente/{petId}/historico',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/servicos/itens-do-cliente/{petId}/historico' -H 'Authorization: Bearer {seutokenaqui}'
```
