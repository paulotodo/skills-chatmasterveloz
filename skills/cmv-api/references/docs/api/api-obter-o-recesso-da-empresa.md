# API Obter o Recesso da Empresa

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-obter-o-recesso-da-empresa
- **Categoria:** APIs
- **Menu:** APIs › Extras › API Obter o Recesso da Empresa

---

🧩 Obter o **recesso da empresa**: as datas, a mensagem, o que acontece com o atendimento e se ele está valendo hoje.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/recesso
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

◽ É a configuração do menu **Configurações  ›  Opções  ›  Geral**, seção **Recesso da empresa**.

➡️ **“situacao”:** como o recesso está hoje: `desligado`, `agendado` (ainda vai começar), `em-recesso` ou `encerrado` (a volta já passou).

◽ `ligado`: `true` com o recesso ligado.

◽ `inicio` e `volta`: as datas, no formato `AAAA-MM-DD`. A `volta` é o primeiro dia de atendimento normal.

◽ `mensagem`: o que o cliente recebe.

◽ `acao`: o que acontece depois da mensagem. `seguir` deixa o cliente no fluxo normal, `setor` leva o atendimento ao Setor do `queueId`, sem chatbot, e `encerrar` encerra o atendimento.

◽ `abertos`: `true` quando a mensagem também vai para os atendimentos em aberto.

◽ `contatosAvisados`: quantos contatos já receberam a mensagem neste recesso.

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
curl -X GET 'https://api2.chatmasterveloz.com/api/recesso' -H 'Authorization: Bearer {seutokenaqui}'
```
