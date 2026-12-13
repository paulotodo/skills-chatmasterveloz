# API Dar Baixa na Parcela do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-dar-baixa-na-parcela-do-projeto
- **Categoria:** APIs
- **Menu:** APIs › Projetos › API Dar Baixa na Parcela do Projeto

---

🧩 Marca **uma parcela como paga**, quando o cliente pagou por fora do link de pagamento.

⚠️ Esta chamada usa o **Token da Empresa**, gerado no menu **Configurações  ›  Token da Empresa**, sem informar a Conexão — o token de uma Conexão não é aceito.

**API:** Empresa

##### Endpoint

```
https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}/pagar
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
    "forma": "pix",
    "valorPago": 250,
    "pagoEm": "2026-12-05"
}
```

➡️ **“projetoId”** e **“parcelaId”:** IDs do projeto e da parcela — vão no próprio endereço, no lugar de `{projetoId}` e `{parcelaId}`. **Obrigatórios.**

➡️ **“forma”:** como o cliente pagou — `pix`, `dinheiro`, `cartao`, `transferencia`, `boleto` ou `outro`. Sem informar, fica `outro`.

➡️ **“valorPago”:** valor recebido. Sem informar, é o valor da parcela.

◽ Com um valor menor, a parcela também fica paga, e a diferença não continua a receber.

➡️ **“pagoEm”:** dia do pagamento, no formato `AAAA-MM-DD`. Sem informar, é hoje.

◽ Data depois de hoje é recusada.

◽ A parcela que já está paga é recusada.

◽ A baixa fica registrada no **Histórico** do projeto, com o nome da parcela e, no lugar de quem fez, **API (Token da Empresa)**.

◽ A baixa feita por engano se desfaz: a parcela volta a pendente pela chamada `POST /api/projetos/{projetoId}/parcelas/{parcelaId}/reabrir` ou em **Desfazer o pagamento**, na parcela, em **Parcelas a receber** do projeto.

◽ O link de pagamento que a parcela tiver deixa de valer.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}/pagar',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "forma": "pix",
    "valorPago": 250,
    "pagoEm": "2026-12-05"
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
curl -X POST 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}/pagar' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"forma":"pix","valorPago":250,"pagoEm":"2026-12-05"}'
```
