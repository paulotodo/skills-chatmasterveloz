# API Desfazer a Baixa da Parcela do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-desfazer-a-baixa-da-parcela-do-projeto
- **Categoria:** APIs
- **Menu:** APIs › Projetos › API Desfazer a Baixa da Parcela do Projeto

---

🧩 Desfaz **a baixa de uma parcela** de um projeto: a parcela marcada como paga volta a pendente.

⚠️ Esta chamada usa o **Token da Empresa**, gerado no menu **Configurações  ›  Token da Empresa**, sem informar a Conexão — o token de uma Conexão não é aceito.

**API:** Empresa

##### Endpoint

```
https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}/reabrir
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

```
// sem payload — o projeto e a parcela vão no endereço
```

➡️ **“projetoId”** e **“parcelaId”:** IDs do projeto e da parcela — vão no próprio endereço, no lugar de `{projetoId}` e `{parcelaId}`. **Obrigatórios.**

◽ A parcela volta a pendente: o dia do pagamento, o valor recebido e a forma de pagamento são apagados, e o valor da parcela fica como estava.

◽ Depois de desfeita a baixa, o valor da parcela pode mudar de novo, e ela pode receber outra baixa.

◽ É o mesmo que o botão **Desfazer o pagamento** da parcela, em **Parcelas a receber** do projeto.

◽ O desfazer fica registrado no **Histórico** do projeto, com o nome da parcela e, no lugar de quem fez, **API (Token da Empresa)**.

◽ A parcela que não está paga é recusada.

◽ A parcela paga pelo link de pagamento não volta: o dinheiro já entrou na conta de pagamento.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}/reabrir',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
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
curl -X POST 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}/reabrir' -H 'Authorization: Bearer {seutokenaqui}'
```
