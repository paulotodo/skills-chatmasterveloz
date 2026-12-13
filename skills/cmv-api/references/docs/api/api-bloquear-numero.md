# API Bloquear Número

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-bloquear-numero
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Bloquear Número

---

🧩 Bloqueia **um número** na Blacklist da empresa, por completo ou só para os envios automáticos.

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
    "motivo": "Não quer receber promoções",
    "tipo": "personalizado",
    "itens": ["campanhas", "remarketing"],
    "observacoes": "Pedido feito por telefone.",
    "validoAte": "2027-12-31",
    "userId": 4
}
```

➡️ **“numero”:** o número, com DDD. O do Brasil não precisa do 55, e a pontuação é aceita: `(11) 98888-7777` também vale. **Obrigatório.**

◽ O número é gravado só com os dígitos e com o código do país: `11988887777` vira `5511988887777`.

➡️ **“nome”:** de quem é o número, com até 120 caracteres.

➡️ **“motivo”:** por que o número foi bloqueado, com até 200 caracteres. Aparece na lista e no histórico do número. **Obrigatório.**

➡️ **“tipo”:** o que o bloqueio barra. Sem o campo, vale `total`; um valor fora dos três abaixo é recusado.

◽ `total`: o número não fala com a empresa. A mensagem e a ligação dele não abrem atendimento, e nada é enviado a ele.

◽ `disparos`: a pessoa continua sendo atendida, mas não recebe campanhas, remarketing, mensagens agendadas nem automações que iniciam conversa.

◽ `personalizado`: a pessoa continua sendo atendida e só não recebe o que estiver em `itens`.

➡️ **“itens”:** o que o número deixa de receber no `personalizado`: `campanhas` (campanhas e disparos em massa), `remarketing`, `agendadas` (mensagens agendadas) e `automacoes` (automações que iniciam conversa, como a de aniversário). **Obrigatório** no `personalizado`, com pelo menos um.

◽ Escreva os nomes exatamente como estão aqui. No `personalizado`, item que não existe, como `sms`, é recusado, e a resposta lista os aceitos. Com os quatro, o bloqueio é gravado como `disparos`.

◽ Com os `itens` e sem o `tipo`, o bloqueio fica `personalizado`. No `total` e no `disparos`, os `itens` não são usados.

➡️ **“observacoes”:** observações, com até 2.000 caracteres.

➡️ **“validoAte”:** até quando o bloqueio vale: o dia, no formato `AAAA-MM-DD`, que vale até o fim do dia no fuso da empresa, ou a data e a hora em ISO 8601 — por exemplo, `2027-12-31T18:00:00-03:00`.

◽ Sem o campo, ou com `null`, o número fica bloqueado até alguém desbloquear.

◽ Data que já passou é recusada.

◽ Passada a data, o bloqueio vence e deixa de valer.

➡️ **“userId”:** o usuário da empresa que aparece como autor na auditoria. Sem ele, o autor é a empresa.

➡️ **O bloqueio vale na hora, em todas as conexões.** A resposta traz o bloqueio, com o `id` dele.

◽ Número que já está bloqueado é recusado, e a resposta traz o bloqueio atual em `registro`.

◽ Para atualizar o número já bloqueado em vez de receber a recusa, acrescente `?atualizar=1` ao endereço: muda o que foi enviado e, sem o `tipo` e os `itens`, o tipo continua o mesmo.

◽ Número que já esteve na lista, desbloqueado ou vencido, volta a ser bloqueado no mesmo registro, com o histórico. Sem o `tipo` e os `itens`, ele volta como `total`, mesmo que antes fosse outro.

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
    "motivo": "Não quer receber promoções",
    "tipo": "personalizado",
    "itens": ["campanhas", "remarketing"],
    "observacoes": "Pedido feito por telefone.",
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
curl -X POST 'https://api2.chatmasterveloz.com/api/blacklist' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"numero":"5511988887777","nome":"Carlos Pereira","motivo":"Não quer receber promoções","tipo":"personalizado","itens":["campanhas","remarketing"],"observacoes":"Pedido feito por telefone.","validoAte":"2027-12-31","userId":4}'
```
