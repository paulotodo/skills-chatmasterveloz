# API Anexar Imagens ao Aviso

- **Fonte:** https://revendedor.chatmasterveloz.com/docs/api-admin-anexar-imagens-ao-aviso
- **Categoria:** APIs
- **Menu:** APIs Administrativas › Avisos › API Anexar Imagens ao Aviso

---

🧩 Anexa **várias imagens** a um aviso, além do anexo principal.

⚠️ Esta chamada exige um token da **empresa do Super Admin**.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/announcements/imagens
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
    'id' => 5,
    'file' => new CURLFile('/caminho/foto-1.png', 'image/png')
  )
```

➡️ **“id”:** ID do aviso. **Obrigatório.**

➡️ **“file”:** a imagem, em PNG, JPG, GIF ou WEBP. **Obrigatório.**

◽ Para mandar várias na mesma chamada, repita o campo `file`, um por imagem, na ordem em que devem aparecer. Em PHP, o array não repete o campo: mande uma imagem por chamada.

◽ Se o aviso ainda não tem anexo, a primeira imagem vira o anexo principal e as outras vão para `imagens`; se já tem, todas vão para `imagens`.

◽ O aviso aceita até **10 imagens**. Se uma das imagens da chamada passar do limite ou não for imagem, nenhuma é gravada.

◽ A resposta traz o aviso atualizado, com o anexo em `mediaPath` e as imagens a mais em `imagens`.

◽ As telas são avisadas na hora.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/announcements/imagens',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS => array(
    'id' => 5,
    'file' => new CURLFile('/caminho/foto-1.png', 'image/png')
  ),
  CURLOPT_HTTPHEADER => array(
    'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```
