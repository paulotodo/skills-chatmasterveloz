# API Remover Imagem do Aviso

- **Fonte:** https://revendedor.chatmasterveloz.com/docs/api-admin-remover-imagem-do-aviso
- **Categoria:** APIs
- **Menu:** APIs Administrativas › Avisos › API Remover Imagem do Aviso

---

🧩 Remove **uma das imagens a mais** de um aviso.

⚠️ Esta chamada exige um token da **empresa do Super Admin**.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/announcements/imagens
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

```javascript
{
    "id": 5,
    "indice": 0
}
```

➡️ **“id”:** ID do aviso. **Obrigatório.**

➡️ **“indice”:** a posição da imagem na lista `imagens` do aviso, começando em `0`: a primeira imagem a mais é `0`. **Obrigatório.**

◽ O anexo principal (`mediaPath`) não conta nessa posição e não é removido por aqui.

◽ Posição sem imagem é recusada.

◽ A imagem é tirada do aviso e o arquivo é apagado do armazenamento.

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
  CURLOPT_CUSTOMREQUEST => 'DELETE',
  CURLOPT_POSTFIELDS =>'{
    "id": 5,
    "indice": 0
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
curl -X DELETE 'https://api2.chatmasterveloz.com/api/announcements/imagens' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"id":5,"indice":0}'
```
