# API Listar Tentativas de Contato de um Número

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-tentativas-de-contato-de-um-numero
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Listar Tentativas de Contato de um Número

---

🧩 Obter as **tentativas de contato** de um número da Blacklist, da mais nova para a mais antiga.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}/tentativas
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
// sem payload
```

➡️ Esta chamada não tem payload.

◽ O `bloqueioId` vai no próprio endereço: é o `id` que vem na lista da Blacklist e na resposta do bloqueio. Bloqueio que não existe na empresa é recusado.

◽ Só o bloqueio do tipo `total` gera tentativas: nos outros tipos, a pessoa continua sendo atendida.

◽ **pagina:** acrescente `?pagina=2` para a página seguinte. Vêm 50 tentativas por página.

◽ A resposta traz o `bloqueio`, `conexoesAcionadas` (quantas conexões o número procurou), as `tentativas`, `total`, `pagina` e `temMais`.

◽ Cada tentativa traz o `protocolo`, que começa com `BL-` (como `BL-000001`), o `numero`, a conexão (`whatsappId` e `conexao`), o `canal`, quantas `mensagens` foram ignoradas e a primeira e a última (`primeiraEm` e `ultimaEm`).

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}/tentativas',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}/tentativas' -H 'Authorization: Bearer {seutokenaqui}'
```
