# API Publicar Agora no Instagram

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-publicar-agora-no-instagram
- **Categoria:** APIs
- **Menu:** APIs › Publicações › API Publicar Agora no Instagram

---

🧩 Publica **na hora** um rascunho, uma publicação agendada ou uma que falhou.

**API:** Instagram

##### Endpoint

```
https://api2.chatmasterveloz.com/api/instagram/publicacoes/{publicacaoId}/publicar
```

##### Método

```
POST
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

➡️ **A resposta traz a publicação com o `status` `publicando`**: ela é feita em segundo plano. Para saber o resultado, consulte a publicação pelo `id` — o `status` vira `publicada`, com o `permalink`, ou `falhou`, com o motivo em `erro`.

⚠️ A Meta aceita até **100 publicações pela API por conta a cada 24 horas**.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/instagram/publicacoes/{publicacaoId}/publicar',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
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
curl -X POST 'https://api2.chatmasterveloz.com/api/instagram/publicacoes/{publicacaoId}/publicar' -H 'Authorization: Bearer {seutokenaqui}'
```
