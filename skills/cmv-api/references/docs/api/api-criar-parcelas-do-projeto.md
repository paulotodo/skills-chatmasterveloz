# API Criar Parcelas do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-criar-parcelas-do-projeto
- **Categoria:** APIs
- **Menu:** APIs › Projetos › API Criar Parcelas do Projeto

---

🧩 Cria as **parcelas a receber** de um projeto: o plano inteiro, com o total dividido, ou uma parcela só.

⚠️ Esta chamada usa o **Token da Empresa**, gerado no menu **Configurações  ›  Token da Empresa**, sem informar a Conexão — o token de uma Conexão não é aceito.

**API:** Empresa

##### Endpoint

```
https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas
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
    "total": 3000,
    "quantidade": 5,
    "entrada": 600,
    "primeiroVencimento": "2027-01-10",
    "intervalo": "mensal"
}
```

➡️ **“projetoId”:** ID do projeto — vai no próprio endereço, no lugar de `{projetoId}`. **Obrigatório.**

➡️ **“total”:** valor a dividir. **Obrigatório.**

➡️ **“quantidade”:** número de parcelas, de 1 a 60, já contando a entrada. **Obrigatório.**

◽ Os centavos que sobram da divisão ficam na última parcela: 100 em 3 vezes vira 33,33, 33,33 e 33,34.

➡️ **“entrada”:** valor da primeira parcela; o restante é dividido nas demais.

◽ A entrada precisa ser menor que o total, com `quantidade` de 2 ou mais.

➡️ **“primeiroVencimento”:** vencimento da primeira parcela (a entrada, quando houver), no formato `AAAA-MM-DD`. **Obrigatório.**

➡️ **“intervalo”:** `mensal`, `quinzenal` (15 dias) ou `semanal`. Sem informar, é `mensal`.

◽ No mensal, quando o dia não existe no mês, vale o último dia dele: depois de 31 de janeiro, 28 de fevereiro.

➡️ **“substituir”:** opcional — com `true`, as parcelas pendentes que o projeto já tinha são apagadas e ficam só as pagas. Sem o campo, as novas somam às que existem.

➡️ **“descricao”**, **“valor”** e **“vencimento”:** para criar **uma parcela só**, mande estes três no lugar dos campos do exemplo. Os três são obrigatórios nesse caso.

◽ O `valor` é maior que zero e o `vencimento` vai no formato `AAAA-MM-DD`.

◽ A parcela única também aceita `observacao`.

➡️ **“userId”:** opcional — ID do usuário em nome de quem as parcelas são criadas.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "total": 3000,
    "quantidade": 5,
    "entrada": 600,
    "primeiroVencimento": "2027-01-10",
    "intervalo": "mensal"
}',
  CURLOPT_HTTPHEADER => array(
    'Content-Type: application/json',
    'Authorization: Bearer {seutokenaqui}' //Token da Empresa
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```

cURL:

```bash
curl -X POST 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"total":3000,"quantidade":5,"entrada":600,"primeiroVencimento":"2027-01-10","intervalo":"mensal"}'
```
