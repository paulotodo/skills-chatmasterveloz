# API Listar Contas do Instagram

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-contas-do-instagram
- **Categoria:** APIs
- **Menu:** APIs › Publicações › API Listar Contas do Instagram

---

🧩 Obter a **lista de contas do Instagram** da sua empresa que podem publicar.

**API:** Instagram

##### Endpoint

```
https://api2.chatmasterveloz.com/api/instagram/contas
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

➡️ **A resposta traz as contas**, cada uma com `conta`, `nome`, `usuario`, `canal`, `status` e `igId`.

◽ O `conta` é o ID da Conexão da conta: é ele que vai no campo `conta` para publicar numa conta que não é a da Conexão do token.

◽ Só aparecem as Conexões com uma conta comercial do Instagram vinculada. A Conexão do Facebook cuja página tem essa conta vinculada também aparece, com o `canal` `facebook_inc` e o mesmo `igId`.

◽ O `igId` é o ID da conta no Instagram.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/instagram/contas',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/instagram/contas' -H 'Authorization: Bearer {seutokenaqui}'
```
