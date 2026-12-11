# API Obter a Agenda das Mesas

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-obter-a-agenda-das-mesas
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Obter a Agenda das Mesas

---

🧩 Obter a **agenda das mesas** do PDV em um dia: as reservas e os horários livres de cada mesa.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/mesas/agenda?dia={dataDaReserva}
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

➡️ Esta chamada não tem payload. Os filtros são informados como **query** na URL.

◽ **dia:** o dia, no formato `AAAA-MM-DD`. Data em outro formato, ou que não existe, é recusada. **Obrigatório.**

◽ **tipo:** acrescente `&tipo=comanda` para as comandas, ou `&tipo=todas` para as mesas e as comandas. Sem o filtro, vêm só as mesas.

◽ **mesaId:** acrescente `&mesaId=` e o ID da mesa para ver só ela. É o `id` que vem na lista de mesas e comandas.

➡️ **Cada mesa traz as `reservas` e os horários `livres` do dia.** As reservas são as pendentes e as confirmadas; os horários livres ficam dentro do horário do salão, como `{"inicio": "18:00", "fim": "20:00"}`.

◽ `horarios`: o horário do salão naquele dia. Sem horário cadastrado, vem das `00:00` às `24:00`.

◽ `fechado`: `true` no dia em que a loja não abre, com o `motivo` `dia-fechado` (um dos **Dias fechados** da loja) ou `dia-da-semana-fechado`. Nesse dia, `livres` vem vazio.

➡️ **Na agenda de hoje, confira a `contaAberta` e a hora:** `livres` traz também os horários que já passaram, e a mesa com a conta aberta continua com os horários livres.

◽ O `inicio` e o `fim` das reservas vêm em UTC, com o `Z` no fim: 20:00 de Brasília vem como `23:00:00.000Z`. Os horários de `horarios` e `livres` já vêm na hora da loja.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/pdv/mesas/agenda?dia={dataDaReserva}',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/pdv/mesas/agenda?dia={dataDaReserva}' -H 'Authorization: Bearer {seutokenaqui}'
```
