# API Bloquear e Desbloquear Números em Massa

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-bloquear-e-desbloquear-numeros-em-massa
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Bloquear e Desbloquear Números em Massa

---

🧩 Bloqueia ou desbloqueia **vários números** da Blacklist de uma vez, até 1.000 por chamada.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/blacklist/lote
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
    "acao": "bloquear",
    "atualizar": false,
    "userId": 4,
    "registros": [
        {
            "numero": "5511988887777",
            "nome": "Carlos Pereira",
            "motivo": "Não quer receber promoções",
            "tipo": "personalizado",
            "itens": ["campanhas", "remarketing"],
            "observacoes": "Pedido feito por telefone."
        },
        {
            "numero": "5511988886666",
            "motivo": "Mensagens ofensivas",
            "tipo": "total",
            "validoAte": "2027-12-31"
        }
    ]
}
```

➡️ **“acao”:** `bloquear` ou `desbloquear`. Vale para todos os registros da chamada. **Obrigatório.**

➡️ **“atualizar”:** ao bloquear, `true` atualiza o número que já está bloqueado com o que foi enviado. Sem ele, ou com `false`, esse número fica como está.

➡️ **“userId”:** o usuário da empresa que aparece como autor na auditoria. Sem ele, o autor é a empresa. Usuário que não existe na empresa faz a chamada inteira ser recusada.

➡️ **“registros”:** os números, de 1 a 1.000. **Obrigatório.**

◽ **numero:** com DDD. O do Brasil não precisa do 55, e a pontuação é aceita. **Obrigatório** ao bloquear.

◽ **motivo:** até 200 caracteres. **Obrigatório** ao bloquear.

◽ **nome:** de quem é o número, com até 120 caracteres.

◽ **tipo:** `total` (o número não fala com a empresa e nada é enviado a ele), `disparos` (a pessoa continua sendo atendida, mas não recebe nenhum envio automático) ou `personalizado` (ela continua sendo atendida e só não recebe o que estiver em `itens`). Sem o `tipo` e os `itens`, o bloqueio novo é `total`.

◽ **itens:** `campanhas` (campanhas e disparos em massa), `remarketing`, `agendadas` (mensagens agendadas) e `automacoes` (automações que iniciam conversa, como a de aniversário). Escreva os nomes exatamente como estão aqui. **Obrigatório** no `personalizado`, com pelo menos um.

◽ **observacoes:** até 2.000 caracteres.

◽ **validoAte:** até quando o bloqueio vale: o dia, no formato `AAAA-MM-DD`, ou a data e a hora em ISO 8601. Sem ele, o número fica bloqueado até alguém desbloquear. Data que já passou é recusada.

◽ Para desbloquear, cada registro leva só o `numero`, ou o `id` do bloqueio, e o `motivo`, que é opcional: `{ "numero": "5511988887777", "motivo": "Quer voltar a receber" }`.

◽ Mande cada número uma vez só: o repetido na mesma chamada volta com erro, mesmo escrito sem o nono dígito.

➡️ **A resposta traz a contagem de cada resultado e a lista `resultados`, na mesma ordem dos registros.**

◽ Ao bloquear, o `resultado` de cada um é `criado`, `atualizado`, `ja_existia` (já estava bloqueado e ficou como estava) ou `erro`. O `criado` com `reativado` em `true` é o número que já esteve na lista e voltou no mesmo registro.

◽ Ao desbloquear, é `removido`, `nao_estava` ou `erro`.

◽ Um registro com erro não impede os outros: ele volta com o `erro` e o `campo` a corrigir.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/blacklist/lote',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "acao": "bloquear",
    "atualizar": false,
    "userId": 4,
    "registros": [
        {
            "numero": "5511988887777",
            "nome": "Carlos Pereira",
            "motivo": "Não quer receber promoções",
            "tipo": "personalizado",
            "itens": ["campanhas", "remarketing"],
            "observacoes": "Pedido feito por telefone."
        },
        {
            "numero": "5511988886666",
            "motivo": "Mensagens ofensivas",
            "tipo": "total",
            "validoAte": "2027-12-31"
        }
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
curl -X POST 'https://api2.chatmasterveloz.com/api/blacklist/lote' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"acao":"bloquear","atualizar":false,"userId":4,"registros":[{"numero":"5511988887777","nome":"Carlos Pereira","motivo":"Não quer receber promoções","tipo":"personalizado","itens":["campanhas","remarketing"],"observacoes":"Pedido feito por telefone."},{"numero":"5511988886666","motivo":"Mensagens ofensivas","tipo":"total","validoAte":"2027-12-31"}]}'
```
