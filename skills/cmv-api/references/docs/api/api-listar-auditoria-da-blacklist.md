# API Listar Auditoria da Blacklist

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-auditoria-da-blacklist
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Listar Auditoria da Blacklist

---

🧩 Obter a **auditoria da Blacklist**: quem incluiu, alterou, desbloqueou ou bloqueou de novo cada número, quando e por onde.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/blacklist/eventos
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
// sem payload — os filtros vão na própria URL
```

➡️ Esta chamada não tem payload. Os filtros são informados como **query** na URL, e todos são opcionais.

◽ **blacklistId:** só os eventos de um número — o `id` do bloqueio, como em `?blacklistId=12`.

◽ **pagina:** a página, a partir de `1`. Vêm 50 eventos por página.

◽ Os eventos vêm do mais novo para o mais antigo, em `eventos`, com `total`, `pagina` e `temMais`.

◽ Cada evento traz quando foi (`em`), o `numero`, a ação em `acao` — `incluido`, `alterado`, `desbloqueado` ou `rebloqueado` (bloqueado de novo) —, por onde em `origem` — `painel` (a tela da Blacklist), `atendimento`, `importacao`, `api` ou `sistema` — e o `userId` de quem fez, quando houver.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/blacklist/eventos',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/blacklist/eventos' -H 'Authorization: Bearer {seutokenaqui}'
```
