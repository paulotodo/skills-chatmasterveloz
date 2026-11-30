# API Enviar Mídia para Publicação do Instagram

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-enviar-midia-para-publicacao-do-instagram
- **Categoria:** APIs
- **Menu:** APIs › Publicações › API Enviar Mídia para Publicação do Instagram

---

🧩 Envia **uma imagem ou um vídeo** para o armazenamento da sua empresa e devolve o endereço público, para usar numa publicação do Instagram.

**API:** Instagram

##### Endpoint

```
https://api2.chatmasterveloz.com/api/instagram/midia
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

```php
array(
    'file' => new CURLFile('/caminho/promo.jpg', 'image/jpeg')
  )
```

➡️ **“file”:** a imagem, em JPG ou PNG, ou o vídeo, em MP4 ou MOV.

⚠️ O campo se chama `file`, no singular. Com outro nome, como `files`, a chamada é recusada com erro.

◽ Informe o **tipo** do arquivo — o segundo valor do `CURLFile`, como `image/jpeg`, `image/png` ou `video/mp4`.

➡️ **A resposta traz a `url`** do arquivo, o `tipo` (`imagem` ou `video`) e o `nome`. Use a `url` em `midias` ao criar ou atualizar a publicação.

◽ O arquivo fica só no armazenamento da empresa: ele vai para o Instagram quando entra numa publicação.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/instagram/midia',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS => array(
    'file' => new CURLFile('/caminho/promo.jpg', 'image/jpeg')
  ),
  CURLOPT_HTTPHEADER => array(
    'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```
