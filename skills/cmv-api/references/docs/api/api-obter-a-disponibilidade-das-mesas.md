# API Obter a Disponibilidade das Mesas

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-obter-a-disponibilidade-das-mesas
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Obter a Disponibilidade das Mesas

---

🧩 Obter as **mesas livres** do PDV, agora ou em um dia e horário.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/mesas/disponibilidade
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

➡️ Esta chamada não tem payload. Os filtros são informados como **query** na URL, e todos são opcionais.

◽ **inicio:** o dia e o horário, como em `?inicio=2027-03-12T20:00`. Sem o fuso, vale o horário do servidor da plataforma. Sem o filtro, a consulta é de agora.

◽ **duracao:** por quantos minutos a mesa precisa estar livre, de 15 a 480, como em `?inicio=2027-03-12T20:00&duracao=90`. Sem o filtro, vale a **Duração da reserva (min)** da loja, no menu **PDV  ›  Cardápio digital**.

◽ **tipo:** `comanda` para as comandas, ou `todas` para as mesas e as comandas. Sem o filtro, vêm só as mesas.

◽ **mesaId:** só aquela mesa. É o `id` que vem na lista de mesas e comandas. Para uma comanda, mande também `tipo=comanda`.

◽ Valor fora desses é recusado.

➡️ **Em `livres` vêm os IDs das mesas livres no horário.** Em `mesas` vem cada mesa, com o `livre`, o `motivo`, a `contaAberta` e as `reservas` que cruzam o horário.

◽ `motivo`: `reservada`, quando uma reserva pendente ou confirmada cruza o horário, ou `ocupada`, quando a mesa está com a conta aberta. Na mesa livre, vem `null`.

◽ A conta aberta só ocupa a mesa na consulta de agora. Para um horário mais à frente, a mesa vem livre, com a `contaAberta` preenchida.

◽ A reserva que termina na hora do `inicio` não ocupa a mesa.

➡️ **Confira o `dentroDoHorario` antes de oferecer a mesa:** ele vem `false` quando o salão está fechado naquele horário, e as mesas continuam em `livres`.

◽ Ele olha o horário do salão, e não se a loja foi fechada na hora.

◽ O `inicio` e o `fim` da resposta vêm em UTC, com o `Z` no fim: 20:00 de Brasília vem como `23:00:00.000Z`.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/pdv/mesas/disponibilidade',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/pdv/mesas/disponibilidade' -H 'Authorization: Bearer {seutokenaqui}'
```
