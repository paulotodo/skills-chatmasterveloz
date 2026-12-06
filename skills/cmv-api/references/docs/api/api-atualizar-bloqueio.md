# API Atualizar Bloqueio

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-bloqueio
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Atualizar Bloqueio

---

🧩 Atualiza **um bloqueio** da Blacklist: o nome, o motivo, as observações ou a validade.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}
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
    "nome": "Carlos Pereira",
    "motivo": "Mensagens ofensivas repetidas",
    "observacoes": "Voltou a escrever por outra conexão.",
    "validoAte": "2027-12-31",
    "userId": 4
}
```

➡️ **“nome”:** de quem é o número, com até 120 caracteres.

➡️ **“motivo”:** por que o número foi bloqueado, com até 200 caracteres.

➡️ **“observacoes”:** observações, com até 2.000 caracteres.

➡️ **“validoAte”:** até quando o bloqueio vale: o dia, no formato `AAAA-MM-DD`, que vale até o fim do dia no fuso da empresa, ou a data e a hora em ISO 8601 — por exemplo, `2027-12-31T18:00:00-03:00`.

◽ `null` tira o prazo: o número fica bloqueado até alguém desbloquear.

◽ Data que já passou é recusada.

➡️ **“userId”:** o usuário da empresa que aparece como autor na auditoria. Sem ele, o autor é a empresa.

◽ O `bloqueioId` vai no próprio endereço: é o `id` que vem na lista da Blacklist e na resposta do bloqueio. Bloqueio que não existe na empresa é recusado.

◽ Só os campos enviados mudam; os outros ficam como estão.

◽ O número não muda. Para trocar, desbloqueie este e bloqueie o outro.

◽ Bloqueio já desbloqueado é recusado: para voltar a bloquear, bloqueie o número de novo.

◽ A resposta traz o bloqueio atualizado.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
    "nome": "Carlos Pereira",
    "motivo": "Mensagens ofensivas repetidas",
    "observacoes": "Voltou a escrever por outra conexão.",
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"nome":"Carlos Pereira","motivo":"Mensagens ofensivas repetidas","observacoes":"Voltou a escrever por outra conexão.","validoAte":"2027-12-31","userId":4}'
```
