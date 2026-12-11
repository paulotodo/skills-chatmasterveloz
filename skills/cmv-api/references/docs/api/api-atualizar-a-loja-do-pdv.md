# API Atualizar a Loja do PDV

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-a-loja-do-pdv
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Atualizar a Loja do PDV

---

🧩 Atualiza a **loja** do PDV: os horários, a entrega, a retirada, o pedido mínimo e os outros dados. Só o que vier no corpo muda.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/loja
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
    "pedidoMinimo": "40,00",
    "tempoMinimo": 30,
    "tempoMaximo": 50,
    "aceitaEntrega": true,
    "aceitaRetirada": true,
    "horarios": [
        {"weekday": "Segunda-feira", "weekdayEn": "monday", "startTime": "18:00", "endTime": "23:00", "fechado": true},
        {"weekday": "Terça-feira", "weekdayEn": "tuesday", "startTime": "18:00", "endTime": "23:00"},
        {"weekday": "Quarta-feira", "weekdayEn": "wednesday", "startTime": "18:00", "endTime": "23:00"},
        {"weekday": "Quinta-feira", "weekdayEn": "thursday", "startTime": "18:00", "endTime": "23:00"},
        {"weekday": "Sexta-feira", "weekdayEn": "friday", "startTime": "18:00", "endTime": "23:00"},
        {"weekday": "Sábado", "weekdayEn": "saturday", "startTime": "11:00", "endTime": "15:00", "outrosHorarios": [{"startTime": "18:00", "endTime": "23:00"}]},
        {"weekday": "Domingo", "weekdayEn": "sunday", "startTime": "18:00", "endTime": "23:00"}
    ],
    "diasFechados": [
        {"data": "2027-12-25", "motivo": "Natal"}
    ]
}
```

➡️ **“pedidoMinimo”:** o valor mínimo do pedido, em reais: `40` ou `"40,00"`.

➡️ **“tempoMinimo”** e **“tempoMaximo”:** o tempo de preparo e entrega que a loja mostra, em minutos. O mínimo não pode passar do máximo.

➡️ **“aceitaEntrega”** e **“aceitaRetirada”:** `true` ou `false`.

➡️ **“horarios”:** o horário da semana **inteira**, um item por dia. `null` tira os horários, e a loja fica sempre aberta.

⚠️ **Mande os sete dias.** A lista substitui a anterior, e o dia que não vem nela fica aberto o dia todo. Para a loja não abrir num dia, mande o dia com `"fechado": true`.

◽ **“weekdayEn”:** o dia em inglês e em minúsculas: `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday` ou `sunday`. O `weekday` é o nome do dia em português. O dia sem o `weekdayEn`, ou com outro valor, é recusado.

◽ **“startTime”** e **“endTime”:** a abertura e o fechamento, no formato `HH:MM`, de `00:00` a `23:59`. Hora fora desse formato, como `24:00`, é recusada, e nada é gravado.

◽ O fechamento pode passar da meia-noite: com `18:00` e `02:00`, a loja fica aberta até as 2h do dia seguinte.

◽ **“outrosHorarios”:** os outros turnos do mesmo dia. No exemplo, o sábado abre das 11:00 às 15:00 e das 18:00 às 23:00.

➡️ **“diasFechados”:** os feriados e as folgas em que a loja não abre, cada um com a `data`, no formato `AAAA-MM-DD`, e o `motivo`. Mande a lista inteira.

➡️ **“horariosDaMesa”:** opcional. O horário próprio da mesa, no mesmo formato de `horarios`. Com `null`, a mesa segue o horário da loja.

➡️ **“ativo”:** opcional. `true` põe a loja no ar, e `false` tira.

➡️ **“nome”**, **“descricao”**, **“endereco”** e **“whatsapp”:** opcionais. O nome, a descrição, o endereço e o telefone da loja (somente números).

➡️ **“logoUrl”**, **“capaUrl”** e **“cor”:** opcionais. O endereço público do logotipo e da capa, e a cor da loja.

➡️ **“slug”:** opcional. O final do link da loja, com 3 a 60 letras minúsculas, números e hífen. O endereço de outra loja é recusado.

➡️ **“pedidoOnline”:** opcional. `true` para o cliente fazer o pedido pela própria página.

➡️ **“exemploDaObservacao”:** opcional. O exemplo que aparece no campo de observação do produto, como *Ex.: sem cebola, bem passado*.

➡️ **“reservas”:** opcional. As regras da reserva de mesa pela loja, com os cinco campos: `{"online": true, "duracao": 120, "antecedencia": 60, "maxPessoas": 20, "maxDias": 30}`. A `duracao` e a `antecedencia` vão em minutos.

➡️ **“conexaoDaLoja”:** opcional. O ID da **Conexão do código e do atendimento**, a que envia ao cliente o código de entrada na loja.

◽ O `whatsappId` não muda essa Conexão: no corpo ou no endereço, ele só diz por qual Conexão a chamada é feita.

◽ Para a loja da Loja digital, acrescente `tipo=loja` ao endereço, como em `/api/pdv/loja?tipo=loja`. Sem ele, muda a loja do Cardápio digital.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/pdv/loja',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
    "pedidoMinimo": "40,00",
    "tempoMinimo": 30,
    "tempoMaximo": 50,
    "aceitaEntrega": true,
    "aceitaRetirada": true,
    "horarios": [
        {"weekday": "Segunda-feira", "weekdayEn": "monday", "startTime": "18:00", "endTime": "23:00", "fechado": true},
        {"weekday": "Terça-feira", "weekdayEn": "tuesday", "startTime": "18:00", "endTime": "23:00"},
        {"weekday": "Quarta-feira", "weekdayEn": "wednesday", "startTime": "18:00", "endTime": "23:00"},
        {"weekday": "Quinta-feira", "weekdayEn": "thursday", "startTime": "18:00", "endTime": "23:00"},
        {"weekday": "Sexta-feira", "weekdayEn": "friday", "startTime": "18:00", "endTime": "23:00"},
        {"weekday": "Sábado", "weekdayEn": "saturday", "startTime": "11:00", "endTime": "15:00", "outrosHorarios": [{"startTime": "18:00", "endTime": "23:00"}]},
        {"weekday": "Domingo", "weekdayEn": "sunday", "startTime": "18:00", "endTime": "23:00"}
    ],
    "diasFechados": [
        {"data": "2027-12-25", "motivo": "Natal"}
    ]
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/pdv/loja' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"pedidoMinimo":"40,00","tempoMinimo":30,"tempoMaximo":50,"aceitaEntrega":true,"aceitaRetirada":true,"horarios":[{"weekday":"Segunda-feira","weekdayEn":"monday","startTime":"18:00","endTime":"23:00","fechado":true},{"weekday":"Terça-feira","weekdayEn":"tuesday","startTime":"18:00","endTime":"23:00"},{"weekday":"Quarta-feira","weekdayEn":"wednesday","startTime":"18:00","endTime":"23:00"},{"weekday":"Quinta-feira","weekdayEn":"thursday","startTime":"18:00","endTime":"23:00"},{"weekday":"Sexta-feira","weekdayEn":"friday","startTime":"18:00","endTime":"23:00"},{"weekday":"Sábado","weekdayEn":"saturday","startTime":"11:00","endTime":"15:00","outrosHorarios":[{"startTime":"18:00","endTime":"23:00"}]},{"weekday":"Domingo","weekdayEn":"sunday","startTime":"18:00","endTime":"23:00"}],"diasFechados":[{"data":"2027-12-25","motivo":"Natal"}]}'
```
