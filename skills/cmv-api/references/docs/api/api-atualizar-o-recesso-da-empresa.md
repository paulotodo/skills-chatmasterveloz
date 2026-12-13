# API Atualizar o Recesso da Empresa

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-o-recesso-da-empresa
- **Categoria:** APIs
- **Menu:** APIs › Extras › API Atualizar o Recesso da Empresa

---

🧩 Atualiza o **recesso da empresa**: programa, liga ou desliga, mudando só os campos enviados.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/recesso
```

##### Método

```
PUT
```

##### Autenticação

```
Bearer {seutokenaqui}
```

##### Payload

```javascript
{
    "ligado": false,
    "inicio": "2027-12-23",
    "volta": "2028-01-05",
    "mensagem": "Olá! Estamos em recesso e voltamos no dia 05/01. Respondemos a sua mensagem assim que voltarmos.",
    "acao": "seguir",
    "queueId": null,
    "abertos": false
}
```

➡️ **“ligado”:** `true` liga o recesso, e `false` desliga. O exemplo vai com `false`, que não responde a ninguém, mas grava as datas e o texto dele no lugar dos seus.

◽ **Só muda o que vier no corpo.** O campo que não for enviado fica como estava: só `{"ligado": false}` desliga o recesso e mantém as datas, a mensagem e as outras opções.

◽ Cada mudança fica no menu **Registro de Atividades** como *Recesso alterado pela API*, com os campos que mudaram. A chamada que não muda nada não é registrada.

⚠️ **Ligado, o recesso responde a clientes de verdade.** Do `inicio` até a véspera da `volta`, quem escrever para qualquer Conexão da empresa recebe a mensagem. Confira as datas e o texto antes de mandar `true`.

➡️ **“inicio”:** o primeiro dia do recesso, no formato `AAAA-MM-DD`, antes da `volta`, mesmo com o recesso desligado. Com `null`, ele começa assim que é ligado. Data que não existe, como `2026-02-30`, é recusada.

➡️ **“volta”:** o primeiro dia de atendimento normal, no formato `AAAA-MM-DD`. Nesse dia, o recesso desliga sozinho. **Obrigatório** com o recesso ligado. Data que não existe, como `2026-11-31`, é recusada.

➡️ **“mensagem”:** o que o cliente recebe, uma vez em cada recesso, com até 2.000 caracteres. Mensagem vazia é recusada, mesmo com o recesso desligado.

◽ Escreva `{{nome}}`, `{{volta}}` ou `{{inicio}}` no texto para pôr o nome do contato e as datas.

➡️ **“acao”:** o que acontece depois da mensagem. `seguir` deixa o cliente no fluxo normal; `setor` não aciona o chatbot e deixa o atendimento em **Aguardando** no Setor do `queueId`; e `encerrar` encerra o atendimento.

➡️ **“queueId”:** ID do Setor. **Obrigatório** com a `acao` em `setor`, mesmo com o recesso desligado.

➡️ **“abertos”:** `true` manda a mensagem também nos atendimentos em aberto, quando o cliente escrever de novo. Quem já está atendendo continua com o atendimento.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/recesso',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
    "ligado": false,
    "inicio": "2027-12-23",
    "volta": "2028-01-05",
    "mensagem": "Olá! Estamos em recesso e voltamos no dia 05/01. Respondemos a sua mensagem assim que voltarmos.",
    "acao": "seguir",
    "queueId": null,
    "abertos": false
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/recesso' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"ligado":false,"inicio":"2027-12-23","volta":"2028-01-05","mensagem":"Olá! Estamos em recesso e voltamos no dia 05/01. Respondemos a sua mensagem assim que voltarmos.","acao":"seguir","queueId":null,"abertos":false}'
```
