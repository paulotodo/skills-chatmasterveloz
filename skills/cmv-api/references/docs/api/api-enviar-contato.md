# API Enviar Contato

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-enviar-contato
- **Categoria:** APIs
- **Menu:** APIs › Mensagem › API Enviar Contato

---

🧩 Envia **um cartão de contato** para adicionar ou iniciar uma conversa.

**API:** Pro

##### Endpoint

```
https://api2.chatmasterveloz.com/api/messages/sendContact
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
  "number": "5511955892164",
  "ticketId": 700,
  "body": "Nome do contato",
  "optionList": {
    "phone": "5511888888888",
    "company": "Empresa do contato"
  }
}
```

➡️ **“number”:** telefone do destinatário no formato ddi ddd numero (somente números). **Obrigatório**, mesmo quando o `ticketId` é informado.

➡️ **“ticketId”:** ID do Ticket. **Opcional** — não substitui o `number`: só escolhe em qual atendimento o cartão fica gravado.

◽ É o número entre parênteses no cabeçalho da conversa. Em **João da Silva (52) | #25678**, o ticketId é o **52**.

◽ O **25678** é o protocolo, e não serve nesta chamada.

◽ Atendimento que não existe é recusado.

◽ Sem ele, o cartão fica gravado no atendimento do contato nesta conexão. Em qualquer caso, o atendimento fica como estava: o envio não reabre a conversa encerrada.

➡️ **“body”:** nome do contato que vai no cartão.

➡️ **“optionList”:** dados do contato que vai no cartão, sendo que:

◽ `phone`: telefone, com DDI e DDD (somente números). **Obrigatório** — sem ele, a chamada é recusada.

◽ `company`: empresa.

◽ A resposta traz, em `ticket`, o atendimento em que o cartão ficou gravado.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/messages/sendContact',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
  "number": "5511955892164",
  "ticketId": 700,
  "body": "Nome do contato",
  "optionList": {
    "phone": "5511888888888",
    "company": "Empresa do contato"
  }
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
curl -X POST 'https://api2.chatmasterveloz.com/api/messages/sendContact' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"number":"5511955892164","ticketId":700,"body":"Nome do contato","optionList":{"phone":"5511888888888","company":"Empresa do contato"}}'
```
