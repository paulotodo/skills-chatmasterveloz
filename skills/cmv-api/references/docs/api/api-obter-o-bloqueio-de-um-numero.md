# API Obter o Bloqueio de um Número

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-obter-o-bloqueio-de-um-numero
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Obter o Bloqueio de um Número

---

🧩 Obter **o bloqueio de um número** na Blacklist, para saber se ele vale agora.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/blacklist/numero/{number}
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

◽ O número vai no próprio endereço, com DDD: com ou sem o 55 e com ou sem o nono dígito.

◽ A resposta traz `bloqueado`, que é `true` só quando o bloqueio vale agora, seja qual for o tipo, e `bloqueio`.

◽ Em `bloqueio` vem o registro do número, também quando ele está vencido ou desbloqueado: o `id` do bloqueio, o `numero` (só os dígitos, com o código do país), `nome`, `motivo`, o `tipo`, os `itens`, `observacoes`, `validoAte`, a `situacao` — `bloqueado` (vale agora), `vencido` ou `desbloqueado` —, as `tentativas` de contato e as `mensagens` ignoradas, a última tentativa em `ultimoContatoEm`, e quando e por quem o número entrou na lista (`criadoEm`, `criadoPorId`) e foi desbloqueado (`desbloqueadoEm`, `desbloqueadoPorId`). Número que nunca entrou na lista vem com `null`.

◽ O `tipo` diz o que está barrado: `total` (o número não fala com a empresa e nada é enviado a ele), `disparos` (a pessoa continua sendo atendida, mas não recebe nenhum envio automático) ou `personalizado` (ela continua sendo atendida e só não recebe o que está em `itens`: `campanhas`, `remarketing`, `agendadas` ou `automacoes`).

◽ Para decidir um envio, olhe o `tipo` e os `itens`, e não só o `bloqueado`: no `disparos` e no `personalizado`, a pessoa continua sendo atendida.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/blacklist/numero/{number}',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/blacklist/numero/{number}' -H 'Authorization: Bearer {seutokenaqui}'
```
