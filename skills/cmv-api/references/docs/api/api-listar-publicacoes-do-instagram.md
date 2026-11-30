# API Listar Publicações do Instagram

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-publicacoes-do-instagram
- **Categoria:** APIs
- **Menu:** APIs › Publicações › API Listar Publicações do Instagram

---

🧩 Obter a **lista de publicações do Instagram** da sua empresa: rascunhos, agendadas, as que estão sendo publicadas, as publicadas e as que falharam.

**API:** Instagram

##### Endpoint

```
https://api2.chatmasterveloz.com/api/instagram/publicacoes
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

➡️ Esta chamada não tem payload. Os filtros são informados como **query** na URL, e os dois são opcionais.

◽ **status:** só as publicações neste estado — `rascunho`, `agendada`, `publicando`, `publicada` ou `falhou`. Por exemplo, `?status=agendada`.

◽ **conta:** só as publicações desta conta do Instagram, pelo ID que a lista de contas devolve. Por exemplo, `?conta=31`.

◽ Sem filtro, vêm as publicações de todas as contas da empresa.

➡️ **A resposta traz até 200 publicações**, das mais recentes às mais antigas, cada uma com `id`, `tipo`, `status`, `legenda`, `midias`, `agendadaPara`, `publicadaEm`, `igMediaId`, `permalink`, `erro`, `whatsappId` e `userId`.

◽ O `whatsappId` é a Conexão da conta em que a publicação está.

◽ O `userId` é quem criou a publicação pelo painel. Vem `null` quando ela foi criada pela API.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/instagram/publicacoes',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/instagram/publicacoes' -H 'Authorization: Bearer {seutokenaqui}'
```
