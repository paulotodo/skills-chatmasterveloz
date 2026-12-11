# API Verificar Número na Blacklist

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-verificar-numero-na-blacklist
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Verificar Número na Blacklist

---

🧩 Verificar **se um número está bloqueado** na Blacklist e se um tipo de envio está barrado para ele agora.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/blacklist/verificar?numero={number}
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

➡️ Esta chamada não tem payload. O número e o tipo de envio são informados como **query** na URL.

◽ **numero:** o número, com DDD: com ou sem o 55 e com ou sem o nono dígito. **Obrigatório.**

◽ **envio:** o envio a conferir, como em `&envio=campanhas`. Vale `atendimento` (a mensagem de quem atende), `campanhas`, `remarketing`, `agendadas` (mensagens agendadas) ou `automacoes` (automações que iniciam conversa).

➡️ **A resposta traz `bloqueado`, `tipo`, `itens`, `bloqueadoAte` e `id`.**

◽ Com o `envio`, `bloqueado` é `true` só quando aquele envio está barrado. Sem ele, é `true` para qualquer tipo de bloqueio que vale agora.

◽ O `tipo` diz o que está barrado: `total` (o número não fala com a empresa e nada é enviado a ele), `disparos` (a pessoa continua sendo atendida, mas não recebe nenhum envio automático) ou `personalizado` (ela continua sendo atendida e só não recebe o que está em `itens`: `campanhas`, `remarketing`, `agendadas` ou `automacoes`).

◽ Num número com bloqueio `disparos`, por exemplo, `campanhas` responde `true` e `atendimento` responde `false`: só o `total` barra a mensagem de quem atende.

◽ `bloqueadoAte` é até quando o bloqueio vale (`null`: sem prazo), e `id` é o ID do bloqueio.

◽ Número fora da lista, desbloqueado ou vencido vem com `bloqueado` em `false` e os outros campos vazios.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/blacklist/verificar?numero={number}',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/blacklist/verificar?numero={number}' -H 'Authorization: Bearer {seutokenaqui}'
```
