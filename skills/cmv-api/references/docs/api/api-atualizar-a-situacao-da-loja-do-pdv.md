# API Atualizar a Situação da Loja do PDV

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-a-situacao-da-loja-do-pdv
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Atualizar a Situação da Loja do PDV

---

🧩 Atualiza a **situação da loja** do PDV: fecha a loja agora ou reabre, sem mexer no horário da semana.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/loja/situacao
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
    "aberta": false,
    "minutos": 60,
    "motivo": "Cozinha lotada"
}
```

➡️ **“aberta”:** `false` fecha a loja, e `true` reabre. **Obrigatório.**

⚠️ **A loja fecha na hora.** O cliente vê **Fechado** e não consegue fazer o pedido, nem pela página nem pelo QR Code da mesa. A equipe continua vendendo pelo painel.

➡️ **“minutos”:** por quantos minutos a loja fica fechada, de 1 a 43200 (30 dias). No fim do tempo, ela reabre sozinha.

◽ Em vez dos minutos, dá para mandar o **`ate`**, com o dia e a hora da volta, como `"2027-03-12T20:00"`. Sem o fuso, vale o horário do servidor da plataforma. Os dois juntos são recusados.

◽ Sem `minutos` e sem `ate`, a loja fica fechada até alguém reabrir.

➡️ **“motivo”:** opcional, com até 120 caracteres. Fica no painel e na consulta da situação da loja.

◽ Fechar de novo troca o prazo e o motivo: mande os dois outra vez.

◽ Para reabrir, mande só `{"aberta": true}`. O horário da semana volta a valer.

◽ A reserva de mesa para outro dia continua sendo aceita.

◽ Para fechar a loja da Loja digital, acrescente `?tipo=loja` ao endereço. Sem ele, fecha a loja do Cardápio digital. Cada uma fecha e reabre separada.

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
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
    "aberta": false,
    "minutos": 60,
    "motivo": "Cozinha lotada"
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/pdv/loja/situacao' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"aberta":false,"minutos":60,"motivo":"Cozinha lotada"}'
```
