# API Desbloquear Número

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-desbloquear-numero
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Desbloquear Número

---

🧩 Desbloqueia **um número** da Blacklist: ele volta a falar com a empresa em todos os canais.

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

```
// sem payload
```

➡️ Esta chamada não tem payload.

◽ O `bloqueioId` vai no próprio endereço: é o `id` que vem na lista da Blacklist e na resposta do bloqueio. Bloqueio que não existe na empresa é recusado.

◽ Para registrar quem desbloqueou na auditoria, acrescente `?userId=` com o ID de um usuário da empresa. Sem ele, o autor é a empresa.

◽ O registro do número e as tentativas de contato ficam guardados.

◽ Número já desbloqueado é recusado.

◽ A resposta traz o bloqueio, já desbloqueado.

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
curl -X POST 'https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}/desbloquear' -H 'Authorization: Bearer {seutokenaqui}'
```
