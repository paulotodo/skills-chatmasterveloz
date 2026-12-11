# API Obter Bloqueio pelo ID

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-obter-bloqueio-pelo-id
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Obter Bloqueio pelo ID

---

🧩 Obter **um bloqueio** da Blacklist pelo ID dele.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}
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

◽ A resposta traz o `id` do bloqueio, o `numero` (só os dígitos, com o código do país), `nome`, `motivo`, o `tipo`, os `itens`, `observacoes`, `validoAte` (`null`: sem prazo) e a `situacao`: `bloqueado` (vale agora), `vencido` ou `desbloqueado`.

◽ O `tipo` diz o que está barrado: `total` (o número não fala com a empresa e nada é enviado a ele), `disparos` (a pessoa continua sendo atendida, mas não recebe nenhum envio automático) ou `personalizado` (ela continua sendo atendida e só não recebe o que está em `itens`: `campanhas`, `remarketing`, `agendadas` ou `automacoes`).

◽ Vêm também as `tentativas` de contato e as `mensagens` ignoradas, a última tentativa em `ultimoContatoEm`, e quando e por quem o número entrou na lista (`criadoEm`, `criadoPorId`) e foi desbloqueado (`desbloqueadoEm`, `desbloqueadoPorId`).

◽ A `origem` diz por onde o número foi bloqueado da última vez: `painel` (a tela da Blacklist), `atendimento`, `importacao` (a planilha), `api`, `fluxo` (um fluxo do FlowBuilder Nativo) ou `sistema`.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}' -H 'Authorization: Bearer {seutokenaqui}'
```
