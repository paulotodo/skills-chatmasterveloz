# API Obter o Resumo da Blacklist

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-obter-o-resumo-da-blacklist
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Obter o Resumo da Blacklist

---

🧩 Obter o **resumo da Blacklist**: quantos números estão bloqueados, as tentativas de contato e o que foi ignorado.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/blacklist/resumo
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

➡️ Esta chamada não tem payload. O período é informado como **query** na URL, e é opcional.

◽ **desde** e **ate:** o período, em `AAAA-MM-DD` ou `DD/MM/AAAA`. Os dois dias entram inteiros, no fuso da empresa, e dá para informar só um deles. Por exemplo, `?desde=2026-12-01&ate=2026-12-31`.

➡️ **A resposta traz `bloqueados`, `porTipo`, `tentativasDeContato`, `mensagensIgnoradas`, `enviosIgnorados`, `novosBloqueios`, `desbloqueios`, `expirados` e `periodo`.**

◽ `bloqueados` e `porTipo` (`total`, `disparos` e `personalizado`) são sempre os de agora, com ou sem período.

◽ `tentativasDeContato` são as tentativas ignoradas, e `mensagensIgnoradas` soma as mensagens delas e os envios barrados. Sem período, os dois contam só os números bloqueados agora; com período, o que aconteceu nele.

◽ `enviosIgnorados` (envios barrados), `novosBloqueios`, `desbloqueios` e `expirados` (o prazo venceu) contam, sem período, tudo o que já aconteceu; com período, só o que aconteceu nele.

◽ `periodo` traz o começo e o fim usados na conta, ou `null` quando nenhum foi informado.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/blacklist/resumo',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/blacklist/resumo' -H 'Authorization: Bearer {seutokenaqui}'
```
