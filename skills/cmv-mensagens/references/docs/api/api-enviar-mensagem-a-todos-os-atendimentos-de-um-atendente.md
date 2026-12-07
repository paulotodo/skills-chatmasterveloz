# API Enviar Mensagem a Todos os Atendimentos de um Atendente

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-enviar-mensagem-a-todos-os-atendimentos-de-um-atendente
- **Categoria:** APIs
- **Menu:** APIs › Quadro de atendimentos › API Enviar Mensagem a Todos os Atendimentos de um Atendente

---

🧩 Envia **uma mensagem a todos os atendimentos abertos de um atendente** numa Conexão, um contato depois do outro, na conversa que já está aberta.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/ticket-quadros/{quadroId}/atendentes/{atendenteId}/disparo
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
    "whatsappId": "{connectionId}",
    "body": "Olá! Seu pedido já está separado e pode ser retirado hoje.",
    "intervalo": 30
  }
```

➡️ **“whatsappId”:** ID da Conexão do envio: vão só os atendimentos do atendente que estão nela. **Obrigatório.**

➡️ **“body”:** o texto da mensagem. Para o nome de cada contato, escreva `{{name}}` ou `{{firstName}}` no texto. **Obrigatório**, salvo na API Oficial.

➡️ **“intervalo”:** quantos segundos entre um envio e o próximo — `15`, `30`, `60`, `120` ou `300`. Sem ele, `30`.

◽ Na API Oficial do WhatsApp, no lugar do `body` vai o `template`, com `name`, `language` e `components` de um template aprovado, e as variáveis em `templateVariables`, como `{"1": "Maria"}`.

◽ Para mandar só a uma parte dos atendimentos, acrescente `"filtros"` com os filtros da barra do quadro — `searchParam`, `semResposta`, `queueIds` e `whatsappIds` —, como `"filtros": {"searchParam": "Maria"}`. Sem eles, vão todos os atendimentos abertos do atendente na Conexão.

◽ O `quadroId` e o `atendenteId` vão no próprio endereço: o `id` do quadro e o ID do usuário da coluna.

➡️ **Cada contato vira um agendamento**, um depois do outro no intervalo, começando em 1 minuto. Eles aparecem em **Agendamentos**, onde podem ser editados ou excluídos antes do envio.

◽ A mensagem cai na conversa que já está aberta com o atendente. Só recebem os atendimentos **abertos** — os que estão aguardando ficam de fora —, os grupos ficam de fora, e quem aparece em mais de um atendimento recebe uma vez.

◽ A resposta traz os `agendados`, o `primeiroEnvio`, o `ultimoEnvio` e os `pulados`, com o motivo.

◽ Mensagem vazia, ou só com espaços, é recusada, e o envio a mais de 5.000 contatos também: use os filtros para dividir.

◽ Mandar a mensagem a todos é da gestão. Para enviar em nome de uma pessoa da equipe, acrescente `userId` com o ID dela, um administrador ou supervisor: vão os atendimentos que ela enxerga no quadro. Com um atendente, a chamada é recusada. Sem ele, vale a empresa.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/ticket-quadros/{quadroId}/atendentes/{atendenteId}/disparo',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "whatsappId": "{connectionId}",
    "body": "Olá! Seu pedido já está separado e pode ser retirado hoje.",
    "intervalo": 30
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
curl -X POST 'https://api2.chatmasterveloz.com/api/ticket-quadros/{quadroId}/atendentes/{atendenteId}/disparo' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"whatsappId":"{connectionId}","body":"Olá! Seu pedido já está separado e pode ser retirado hoje.","intervalo":30}'
```
