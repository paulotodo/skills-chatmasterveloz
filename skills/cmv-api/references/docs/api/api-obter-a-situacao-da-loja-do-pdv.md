# API Obter a Situação da Loja do PDV

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-obter-a-situacao-da-loja-do-pdv
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Obter a Situação da Loja do PDV

---

🧩 Saber se a **loja** do PDV está **aberta agora** e, com ela fechada, por que e quando abre.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/loja/situacao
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

◽ Para a loja da Loja digital, acrescente `?tipo=loja` ao endereço. Sem ele, vale a loja do Cardápio digital.

◽ Para o horário do salão, usado no pedido pelo QR Code da mesa, acrescente `?canal=mesa`. Sem ele, vale o horário da loja.

➡️ **“aberta”:** `true` com a loja aberta. Com `false`, o `motivo` diz por quê.

◽ `pausa`: a loja foi fechada na hora. Em `pausa` vêm o `desde`, o `ate` e o motivo escrito por quem fechou. O `ate` vem `null` quando ela fica fechada até alguém reabrir.

◽ `fora-do-horario`: a loja abre hoje, em outro horário.

◽ `dia-da-semana-fechado`: a loja não abre nesse dia da semana.

◽ `dia-fechado`: hoje é um dos **Dias fechados** da loja, e o `diaFechado` traz a data e o motivo.

➡️ **“proximaAbertura”:** quando a loja abre de novo, em UTC, com o `Z` no fim: 18:00 de Brasília vem como `21:00:00.000Z`. Vem `null` com a loja aberta ou fechada sem hora para voltar.

➡️ **“horariosDeHoje”** e **“horarios”:** os horários de hoje e os da semana. Sem horário cadastrado, vêm `null`.

➡️ **“noAr”:** `true` com a página da loja publicada. A loja pode estar no ar e fechada.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/pdv/loja/situacao',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/pdv/loja/situacao' -H 'Authorization: Bearer {seutokenaqui}'
```
