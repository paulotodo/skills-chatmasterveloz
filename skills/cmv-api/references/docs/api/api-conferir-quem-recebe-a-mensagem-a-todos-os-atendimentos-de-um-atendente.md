# API Conferir Quem Recebe a Mensagem a Todos os Atendimentos de um Atendente

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-conferir-quem-recebe-a-mensagem-a-todos-os-atendimentos-de-um-atendente
- **Categoria:** APIs
- **Menu:** APIs › Quadro de atendimentos › API Conferir Quem Recebe a Mensagem a Todos os Atendimentos de um Atendente

---

🧩 Obter **quantos atendimentos e contatos** recebem a mensagem a todos os atendimentos de um atendente, e em quais Conexões eles estão, antes de enviar.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/ticket-quadros/{quadroId}/atendentes/{atendenteId}/disparo/previa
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

➡️ Esta chamada não tem payload. Os filtros são informados como **query** na URL, e todos são opcionais.

◽ O `quadroId` vai no próprio endereço: é o `id` do quadro.

◽ O `atendenteId` também vai no endereço: é o ID do usuário da coluna, a pessoa cujos atendimentos recebem a mensagem.

◽ **queueIds** e **whatsappIds:** só os atendimentos destes Setores ou Conexões. A lista vai entre colchetes, como `queueIds=[32]`.

⚠️ Fora dos colchetes o filtro é ignorado, e contam todos os atendimentos: `queueIds=32` não filtra.

◽ **searchParam:** busca no nome ou no número do contato.

◽ **semResposta:** `true` conta só os atendimentos sem resposta, como o filtro da tela.

➡️ **A resposta traz** os `atendimentos` abertos do atendente, os `contatos` — quem aparece em mais de um atendimento conta uma vez —, os `grupos`, que ficam de fora, e o `maximo` de contatos por envio, 5.000.

◽ Em `conexoes`, cada Conexão em que o atendente tem atendimento aberto, com `id`, `name`, `channel`, `atendimentos` e `contatos`. A mensagem vai por uma Conexão por vez: é o `id` dela que vai no `whatsappId` do envio.

◽ Só contam os atendimentos **abertos** com a pessoa: os que estão aguardando, mesmo com ela, ficam de fora.

◽ Mandar a mensagem a todos é da gestão. Para conferir como uma pessoa da equipe vê, acrescente `userId` com o ID dela: com um administrador ou supervisor, contam os atendimentos que ela enxerga no quadro; com um atendente, a chamada é recusada. Sem ele, vale a empresa, com o alcance do administrador.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/ticket-quadros/{quadroId}/atendentes/{atendenteId}/disparo/previa',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/ticket-quadros/{quadroId}/atendentes/{atendenteId}/disparo/previa' -H 'Authorization: Bearer {seutokenaqui}'
```
