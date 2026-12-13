# API Desbloquear Número

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-desbloquear-numero
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Desbloquear Número

---

🧩 Desbloqueia **um número** da Blacklist: ele volta a receber os envios da empresa e, no bloqueio total, também a falar com ela.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}/desbloquear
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
    "motivo": "Quer voltar a receber as novidades",
    "userId": 4
}
```

➡️ **“motivo”:** por que o número foi desbloqueado, com até 200 caracteres; mais que isso é recusado. É o mesmo **Motivo** que a tela pede ao desbloquear, e aparece na auditoria e no histórico do número. **Opcional.**

➡️ **“userId”:** o usuário da empresa que aparece como autor na auditoria. Sem ele, o autor é a empresa. **Opcional.**

➡️ **Sem payload, a chamada também desbloqueia.**

◽ O `bloqueioId` vai no próprio endereço: é o `id` que vem na lista da Blacklist e na resposta do bloqueio. Bloqueio que não existe na empresa é recusado.

◽ Nada é apagado: o registro do número, as tentativas de contato e a auditoria ficam guardados.

◽ Número já desbloqueado é recusado.

◽ A resposta traz o bloqueio, já desbloqueado.

◽ O método **DELETE** em `/api/blacklist/{bloqueioId}` faz o mesmo, com os mesmos campos.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}/desbloquear',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "motivo": "Quer voltar a receber as novidades",
    "userId": 4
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
curl -X POST 'https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}/desbloquear' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"motivo":"Quer voltar a receber as novidades","userId":4}'
```
