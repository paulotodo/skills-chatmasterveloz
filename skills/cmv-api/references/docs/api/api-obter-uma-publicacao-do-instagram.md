# API Obter uma Publicação do Instagram

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-obter-uma-publicacao-do-instagram
- **Categoria:** APIs
- **Menu:** APIs › Publicações › API Obter uma Publicação do Instagram

---

🧩 Obter **uma publicação do Instagram**, com o estado dela e, depois de publicada, o link do post.

**API:** Instagram

##### Endpoint

```
https://api2.chatmasterveloz.com/api/instagram/publicacoes/{publicacaoId}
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

◽ O `publicacaoId` vai no próprio endereço: é o `id` que a publicação recebe ao ser criada.

➡️ **A resposta traz a publicação**, com o `status`: `rascunho`, `agendada`, `publicando`, `publicada` ou `falhou`.

◽ Depois de publicada, vem o `permalink`, o link do post, e o `igMediaId`, o ID do post no Instagram.

◽ Com o `status` `falhou`, o motivo vem em `erro` — por exemplo, mídia que o Instagram não consegue processar, permissão que falta na conta ou o limite de 24 horas.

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
curl -X GET 'https://api2.chatmasterveloz.com/api/instagram/publicacoes/{publicacaoId}' -H 'Authorization: Bearer {seutokenaqui}'
```
