# API Atualizar Publicação do Instagram

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-publicacao-do-instagram
- **Categoria:** APIs
- **Menu:** APIs › Publicações › API Atualizar Publicação do Instagram

---

🧩 Atualiza **uma publicação do Instagram** que ainda não foi publicada: o rascunho, a agendada ou a que falhou.

**API:** Instagram

##### Endpoint

```
https://api2.chatmasterveloz.com/api/instagram/publicacoes/{publicacaoId}
```

##### Método

```
PUT
```

##### Autenticação

```
Bearer {seutokenaqui}
```

##### Payload

```javascript
{
    "tipo": "post",
    "midias": [
      {
        "url": "https://suite.chatmasterveloz.com/api/image.jpg",
        "tipo": "imagem"
      }
    ],
    "legenda": "Fim de semana com 20% OFF!\n\n#promo #oferta",
    "agendadaPara": "2026-12-05T10:00:00-03:00",
    "publicarAgora": false
  }
```

➡️ **“publicacaoId”:** ID da publicação — vai no próprio endereço, no lugar de `{publicacaoId}`.

⚠️ A publicação é trocada pelo que vai no payload, com as mesmas regras de criar, e o que ficar de fora se perde: sem a `legenda`, ela fica sem legenda. Mande sempre o `tipo`, as `midias`, a `legenda` e o horário que ela deve ter.

➡️ **“tipo”:** o formato da publicação — `post`, `carrossel`, `reels` ou `story`. **Obrigatório.**

◽ O `post` leva uma imagem; o `reels`, um vídeo; o `story`, uma imagem ou um vídeo; e o `carrossel`, de 2 a 10 imagens ou vídeos. Vídeo no feed vai como `reels`.

➡️ **“midias”:** as imagens ou os vídeos, na ordem em que aparecem. **Obrigatório.**

◽ **url:** o endereço público da mídia, começando com `https://` — é de lá que o Instagram baixa o arquivo. Endereço com `http://` é recusado.

◽ Sem a mídia num endereço público, a plataforma guarda o arquivo e devolve a `url` pelo envio de mídia, em `/api/instagram/midia`.

◽ **tipo:** `imagem` ou `video`. Sem ele, vale `video` quando o endereço termina em `.mp4`, `.mov` ou `.m4v`, e `imagem` no resto.

➡️ **“legenda”:** o texto da publicação, com até 2.200 caracteres e 30 hashtags. O Story não tem legenda: ela é ignorada.

➡️ **“agendadaPara”:** quando publicar — uma data no futuro, com a hora e o fuso, como `2026-12-05T10:00:00-03:00`. Data que já passou é recusada.

➡️ **“publicarAgora”:** `true` publica na hora, e o `agendadaPara` é ignorado. Com `false` e sem `agendadaPara`, a publicação fica como **rascunho**.

◽ Para publicar em outra conta do Instagram da empresa, acrescente `"conta"` com o ID dela — o `conta` que a lista de contas do Instagram devolve. Sem ele, vale a conta da Conexão do token.

◽ A publicação que já foi publicada, ou que está sendo publicada, não muda: a chamada é recusada.

➡️ **A resposta traz a publicação atualizada**, com o `status` dela.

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
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
    "tipo": "post",
    "midias": [
      {
        "url": "https://suite.chatmasterveloz.com/api/image.jpg",
        "tipo": "imagem"
      }
    ],
    "legenda": "Fim de semana com 20% OFF!\n\n#promo #oferta",
    "agendadaPara": "2026-12-05T10:00:00-03:00",
    "publicarAgora": false
  }',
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/instagram/publicacoes/{publicacaoId}' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"tipo":"post","midias":[{"url":"https://suite.chatmasterveloz.com/api/image.jpg","tipo":"imagem"}],"legenda":"Fim de semana com 20% OFF!\n\n#promo #oferta","agendadaPara":"2026-12-05T10:00:00-03:00","publicarAgora":false}'
```
