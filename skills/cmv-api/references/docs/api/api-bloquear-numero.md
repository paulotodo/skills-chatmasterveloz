# API Bloquear Número

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-bloquear-numero
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Bloquear Número

---

🧩 Bloqueia **um número** na Blacklist da empresa, em todos os canais.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/blacklist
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
    "numero": "5511988887777",
    "nome": "Carlos Pereira",
    "motivo": "Mensagens ofensivas",
    "observacoes": "Pediu para não receber mais contato.",
    "validoAte": "2027-12-31",
    "userId": 4
}
```

➡️ **“numero”:** o número, com DDD. O do Brasil não precisa do 55, e a pontuação é aceita: `(11) 98888-7777` também vale. **Obrigatório.**

◽ O número é gravado só com os dígitos e com o código do país: `11988887777` vira `5511988887777`.

➡️ **“nome”:** de quem é o número, com até 120 caracteres.

➡️ **“motivo”:** por que o número foi bloqueado, com até 200 caracteres. Aparece na lista e no histórico do número. **Obrigatório.**

➡️ **“observacoes”:** observações, com até 2.000 caracteres.

➡️ **“validoAte”:** até quando o bloqueio vale: o dia, no formato `AAAA-MM-DD`, que vale até o fim do dia no fuso da empresa, ou a data e a hora em ISO 8601 — por exemplo, `2027-12-31T18:00:00-03:00`.

◽ Sem o campo, ou com `null`, o número fica bloqueado até alguém desbloquear.

◽ Data que já passou é recusada.

◽ Passada a data, o bloqueio vence e o número volta a falar com a empresa.

➡️ **“userId”:** o usuário da empresa que aparece como autor na auditoria. Sem ele, o autor é a empresa.

◽ O bloqueio vale na hora, em todas as conexões: a mensagem e a ligação do número não abrem atendimento, e nada é enviado a ele.

◽ Número que já está bloqueado é recusado. O que já esteve na lista, desbloqueado ou vencido, volta a ser bloqueado no mesmo registro, com o histórico.

◽ A resposta traz o bloqueio, com o `id` dele.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/blacklist',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "numero": "5511988887777",
    "nome": "Carlos Pereira",
    "motivo": "Mensagens ofensivas",
    "observacoes": "Pediu para não receber mais contato.",
    "validoAte": "2027-12-31",
    "userId": 4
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
curl -X POST 'https://api2.chatmasterveloz.com/api/blacklist' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"numero":"5511988887777","nome":"Carlos Pereira","motivo":"Mensagens ofensivas","observacoes":"Pediu para não receber mais contato.","validoAte":"2027-12-31","userId":4}'
```
