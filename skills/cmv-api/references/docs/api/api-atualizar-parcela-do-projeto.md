# API Atualizar Parcela do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-parcela-do-projeto
- **Categoria:** APIs
- **Menu:** APIs › Projetos › API Atualizar Parcela do Projeto

---

🧩 Atualiza **uma parcela** de um projeto.

⚠️ Esta chamada usa o **Token da Empresa**, gerado no menu **Configurações  ›  Token da Empresa**, sem informar a Conexão — o token de uma Conexão não é aceito.

**API:** Empresa

##### Endpoint

```
https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}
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
    "descricao": "Saldo na entrega",
    "valor": 250,
    "vencimento": "2027-04-10",
    "observacao": "Combinado por telefone"
}
```

➡️ **“projetoId”** e **“parcelaId”:** IDs do projeto e da parcela — vão no próprio endereço, no lugar de `{projetoId}` e `{parcelaId}`. **Obrigatórios.**

➡️ **“descricao”:** descrição da parcela.

➡️ **“valor”:** valor da parcela, maior que zero.

◽ Mudar o valor desativa o link de pagamento que a parcela tiver, porque ele cobraria o valor antigo.

◽ O valor da parcela **paga** não muda, e a chamada é recusada. Para mudar, desfaça antes a baixa: pela chamada `POST /api/projetos/{projetoId}/parcelas/{parcelaId}/reabrir` ou em **Desfazer o pagamento**, na parcela, em **Parcelas a receber** do projeto. A descrição e o vencimento mudam mesmo com a parcela paga.

➡️ **“vencimento”:** data de vencimento, no formato `AAAA-MM-DD`.

➡️ **“observacao”:** observação da parcela.

◽ Os campos que você não enviar ficam como estão.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
    "descricao": "Saldo na entrega",
    "valor": 250,
    "vencimento": "2027-04-10",
    "observacao": "Combinado por telefone"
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"descricao":"Saldo na entrega","valor":250,"vencimento":"2027-04-10","observacao":"Combinado por telefone"}'
```
