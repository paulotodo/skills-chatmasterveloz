# API Inserir Mensagem no Histórico do Ticket

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-inserir-mensagem-no-historico-do-ticket
- **Categoria:** APIs
- **Menu:** APIs › Mensagem › API Inserir Mensagem no Histórico do Ticket

---

🧩 Grava **uma mensagem no histórico de um ticket**, com a data em que ela aconteceu e sem enviá-la ao contato — para trazer conversas de outro sistema.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/tickets/{ticketId}/insertMessage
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
    "fromMe": false,
    "body": "Oi, meu pedido já saiu para entrega?",
    "originalAt": "2026-12-02T09:15:00",
    "externalId": "crm-88231"
}
```

➡️ **“ticketId”:** ID do Ticket — vai no próprio endereço, no lugar de `{ticketId}`. **Obrigatório.**

◽ É o número entre parênteses no cabeçalho da conversa. Em **João da Silva (52) | #25678**, o ticketId é o **52**.

◽ O **25678** é o protocolo, e não serve nesta chamada.

➡️ **“fromMe”:** quem escreveu: `false` para o contato e `true` para a empresa. **Obrigatório.**

◽ Na conversa, a do contato aparece como recebida, e a da empresa como enviada, com a marca **Enviado externamente em** e a data.

➡️ **“body”:** o texto da mensagem, ou a legenda do arquivo. **Obrigatório** quando não há `mediaUrl`. Até 65000 caracteres.

➡️ **“originalAt”:** a data e a hora em que a mensagem aconteceu — é nesse ponto que ela entra na conversa. Opcional: sem ela, vale o momento da chamada.

◽ No exemplo, `2026-12-02T09:15:00` é o dia 02/12/2026 às 09h15, no fuso da empresa. O formato `02/12/2026 09:15` também é aceito.

◽ Para informar outro fuso, acrescente-o no fim: em `2026-12-02T09:15:00-03:00`, o `-03:00` é o fuso de Brasília.

◽ Data no futuro é recusada.

◽ No painel, a mensagem com data antiga pode só aparecer depois de **Carregar mais mensagens**, no começo da conversa — aí ela fica na ordem certa.

◽ A última mensagem do ticket, na lista de atendimentos, só muda quando a inserida é a mais nova da conversa.

➡️ **“externalId”:** o código da mensagem no seu sistema. Opcional. Mandar o mesmo `externalId` de novo, no mesmo ticket, não grava outra mensagem: a chamada devolve a que já existe.

◽ Letras, números, `-`, `_`, `.` e `:`, até 100 caracteres.

◽ É o que permite repetir uma importação sem duplicar o histórico.

➡️ **“mediaUrl”:** endereço público (`http` ou `https`) de um arquivo — uma foto, um PDF. O arquivo é copiado para o armazenamento da empresa. Até 20 MB. Opcional.

➡️ **“mediaType”:** o tipo da mensagem: `conversation` (texto, o padrão), `extendedTextMessage`, `image`, `audio`, `ptt`, `video`, `document` ou `sticker`. Opcional.

◽ Com o `mediaUrl` e sem o `mediaType`, o tipo vem do arquivo: um PDF vira `document`.

◽ `image`, `audio`, `ptt`, `video`, `document` e `sticker` exigem o `mediaUrl`.

➡️ **“quotedMsgId”:** a mensagem que esta responde, deste mesmo contato — o `id` ou o `wid` dela. Opcional.

➡️ **“userId”:** ID do usuário que fica como autor, nas mensagens da empresa (`"fromMe": true`). Opcional.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/tickets/{ticketId}/insertMessage',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "fromMe": false,
    "body": "Oi, meu pedido já saiu para entrega?",
    "originalAt": "2026-12-02T09:15:00",
    "externalId": "crm-88231"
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
curl -X POST 'https://api2.chatmasterveloz.com/api/tickets/{ticketId}/insertMessage' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"fromMe":false,"body":"Oi, meu pedido já saiu para entrega?","originalAt":"2026-12-02T09:15:00","externalId":"crm-88231"}'
```
