# API Gerar Link de Pagamento da Parcela do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-gerar-link-de-pagamento-da-parcela-do-projeto
- **Categoria:** APIs
- **Menu:** APIs › Projetos › API Gerar Link de Pagamento da Parcela do Projeto

---

🧩 Gera o **link de pagamento** de uma parcela, com a opção de enviá-lo ao cliente do projeto pelo WhatsApp.

⚠️ Esta chamada usa o **Token da Empresa**, gerado no menu **Configurações  ›  Token da Empresa**, sem informar a Conexão — o token de uma Conexão não é aceito.

**API:** Empresa

##### Endpoint

```
https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}/link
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
    "forma": "asaas",
    "enviar": false
}
```

➡️ **“projetoId”** e **“parcelaId”:** IDs do projeto e da parcela — vão no próprio endereço, no lugar de `{projetoId}` e `{parcelaId}`. **Obrigatórios.**

➡️ **“forma”:** conta de pagamento que gera o link — `asaas`, `mercadopago`, `pagseguro` ou `paggpix`.

◽ A conta precisa estar conectada no PDV.

➡️ **“enviar”:** `true` envia o link ao cliente do projeto pelo WhatsApp; `false` só gera o link.

◽ Quando o cliente paga pelo link, a baixa da parcela é automática.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}/link',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "forma": "asaas",
    "enviar": false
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
curl -X POST 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}/link' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"forma":"asaas","enviar":false}'
```
