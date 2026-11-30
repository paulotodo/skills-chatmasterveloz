# API Gerar Legenda do Instagram com IA

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-gerar-legenda-do-instagram-com-ia
- **Categoria:** APIs
- **Menu:** APIs › Publicações › API Gerar Legenda do Instagram com IA

---

🧩 Escreve **a legenda de uma publicação do Instagram** com a IA da sua empresa: frase de abertura, parágrafos curtos, chamada para ação e hashtags.

**API:** Instagram

##### Endpoint

```
https://api2.chatmasterveloz.com/api/instagram/legenda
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

```javascript
{
    "tema": "promoção de fim de semana, 20% em todos os tênis",
    "tipo": "reels",
    "tom": "divertido"
  }
```

➡️ **“tema”:** sobre o que é a publicação.

➡️ **“tipo”:** o formato da publicação — `post`, `carrossel`, `reels` ou `story`.

➡️ **“tom”:** o tom do texto, como `divertido` ou `formal`.

◽ Para a IA melhorar uma legenda que você já tem, acrescente `"legendaAtual"` com o texto dela.

◽ Para outro idioma, acrescente `"idioma"`, como `"inglês"`. Sem ele, a legenda vem em português do Brasil.

➡️ **A resposta traz a `legenda`.** Use o texto em `legenda` ao criar ou atualizar a publicação.

⚠️ A chamada usa a IA que a empresa configurou em **Integrações**. Sem IA configurada, ela é recusada.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/instagram/legenda',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "tema": "promoção de fim de semana, 20% em todos os tênis",
    "tipo": "reels",
    "tom": "divertido"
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
curl -X POST 'https://api2.chatmasterveloz.com/api/instagram/legenda' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"tema":"promoção de fim de semana, 20% em todos os tênis","tipo":"reels","tom":"divertido"}'
```
