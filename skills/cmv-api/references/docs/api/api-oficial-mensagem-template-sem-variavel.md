# API Oficial Mensagem Template sem variável

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-oficial-mensagem-template-sem-variavel
- **Categoria:** APIs
- **Menu:** APIs › Mensagem › API Oficial Mensagem Template sem variável

---

🧩 Envia uma **mensagem template pela API oficial,** estando previamente aprovada.

**API:** Oficial

##### Endpoint

```
https://api2.chatmasterveloz.com/api/messages/sendMetaCustom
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
    "name": "vars_001",
    "language": "pt_BR",
    "openTicket": 1,
    "queueId": 100,
    "template": []
}
```

➡️ **“number”:** telefone do destinatário no formato ddi ddd numero (somente números).

➡️ **“name”:** nome do template.

➡️ **“language”:** idioma.

➡️ **“openTicket”:** `0` não abre ticket e `1` abre. Para abrir é obrigatório informar um Setor em `queueId`, e a conversa vai para **Aguardando** mesmo que já esteja em atendimento.

➡️ **“queueId”:** ID do Setor desejado (só funciona quando `"openTicket": "1"`).

➡️ **“template”:** `array vazio`, porque este template não tem variável.

➡️ **“assinaturaIa”:** opcional — acrescente ao corpo quando quem envia é a sua IA. Mande o nome da IA, com até 100 caracteres, ou `true`, que assina como **Assistente IA**. A mensagem fica marcada como enviada pela IA e aparece na conversa com o nome dela. Sem o campo, ou com `false`, o envio fica como sempre.

➡️ **“aguardarConfirmacao”:** opcional — acrescente ao corpo para a chamada esperar a resposta da Meta sobre a entrega. Mande `true`, que espera até 30 segundos, ou um número de segundos, de 1 a 60.

◽ A resposta traz `confirmacao`, e nela a `situacao`: `entregue`, `lida`, `enviada` (a Meta enviou e o aparelho ainda não confirmou), `aguardando` (a Meta não respondeu no tempo da espera) ou `falhou`, com o `motivo`.

◽ Sem o campo, a chamada responde logo depois do envio, antes de se saber se a mensagem foi entregue.

➡️ **“reenviarSeFalhar”:** opcional — mande `false` para este envio não ser repetido. Sem o campo, o template que a Meta recusa depois do envio, por um motivo que um novo envio resolve, é reenviado sozinho até 2 vezes: em 30 segundos e em 3 minutos.

◽ Para desligar o reenvio em toda a empresa, acesse o menu **Configurações  ›  Opções  ›  Automação**.

➡️ **“flowVariable”:** opcional — nome da variável do FlowBuilder Nativo que guarda o `payload` do botão que o cliente tocar neste template, como `%agendamento%`. O nome aceita letras, números, `_`, `-` e `.`, com ou sem o `%`.

◽ Mesmo sem o campo, o fluxo recebe o `payload` do botão em `%buttonPayload%` e o texto dele em `%buttonText%`.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/messages/sendMetaCustom',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "number": "5511955892164",
    "name": "vars_001",
    "language": "pt_BR",
    "openTicket": 1,
    "queueId": 100,
    "template": []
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
curl -X POST 'https://api2.chatmasterveloz.com/api/messages/sendMetaCustom' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"number":"5511955892164","name":"vars_001","language":"pt_BR","openTicket":1,"queueId":100,"template":[]}'
```
