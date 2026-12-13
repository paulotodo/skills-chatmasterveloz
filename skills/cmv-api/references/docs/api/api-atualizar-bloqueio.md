# API Atualizar Bloqueio

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-bloqueio
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Atualizar Bloqueio

---

🧩 Atualiza **um bloqueio** da Blacklist: o nome, o motivo, o tipo, as observações ou a validade.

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
    "motivo": "Só não quer receber promoções",
    "tipo": "personalizado",
    "itens": ["campanhas"],
    "observacoes": "Pedido confirmado por telefone.",
    "validoAte": "2027-12-31",
    "userId": 4
}
```

➡️ **“nome”:** de quem é o número, com até 120 caracteres.

➡️ **“motivo”:** por que o número foi bloqueado, com até 200 caracteres.

➡️ **“tipo”:** o que o bloqueio barra. Sem o `tipo` e os `itens`, ele não muda.

◽ `total`: o número não fala com a empresa, e nada é enviado a ele.

◽ `disparos`: a pessoa continua sendo atendida, mas não recebe campanhas, remarketing, mensagens agendadas nem automações que iniciam conversa.

◽ `personalizado`: a pessoa continua sendo atendida e só não recebe o que estiver em `itens`.

➡️ **“itens”:** o que o número deixa de receber no `personalizado`: `campanhas` (campanhas e disparos em massa), `remarketing`, `agendadas` (mensagens agendadas) e `automacoes` (automações que iniciam conversa, como a de aniversário). **Obrigatório** quando o `tipo` enviado é `personalizado`, mesmo que o bloqueio já seja desse tipo.

◽ Escreva os nomes exatamente como estão aqui. No `personalizado`, item que não existe, como `sms`, é recusado, a resposta lista os aceitos e o bloqueio fica como estava. Com os `itens` e sem o `tipo`, o bloqueio passa a `personalizado`.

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
    "motivo": "Só não quer receber promoções",
    "tipo": "personalizado",
    "itens": ["campanhas"],
    "observacoes": "Pedido confirmado por telefone.",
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/blacklist/{bloqueioId}' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"nome":"Carlos Pereira","motivo":"Só não quer receber promoções","tipo":"personalizado","itens":["campanhas"],"observacoes":"Pedido confirmado por telefone.","validoAte":"2027-12-31","userId":4}'
```
