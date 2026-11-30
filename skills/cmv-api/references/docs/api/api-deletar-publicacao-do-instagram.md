# API Deletar Publicação do Instagram

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-deletar-publicacao-do-instagram
- **Categoria:** APIs
- **Menu:** APIs › Publicações › API Deletar Publicação do Instagram

---

🧩 Apaga **uma publicação** da lista de publicações do Instagram da plataforma.

**API:** Instagram

##### Endpoint

```
https://api2.chatmasterveloz.com/api/instagram/publicacoes/{publicacaoId}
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

◽ O `publicacaoId` vai no próprio endereço: é o `id` da publicação.

⚠️ A publicação que já foi publicada **continua no Instagram**: a chamada apaga só o registro da plataforma. Para tirar o post do perfil, apague pelo próprio Instagram.

◽ A publicação que está sendo publicada não pode ser apagada: a chamada é recusada.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/instagram/publicacoes/{publicacaoId}',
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
curl -X DELETE 'https://api2.chatmasterveloz.com/api/instagram/publicacoes/{publicacaoId}' -H 'Authorization: Bearer {seutokenaqui}'
```
