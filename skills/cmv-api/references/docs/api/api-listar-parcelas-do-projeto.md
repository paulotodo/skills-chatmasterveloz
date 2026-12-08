# API Listar Parcelas do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-parcelas-do-projeto
- **Categoria:** APIs
- **Menu:** APIs › Projetos › API Listar Parcelas do Projeto

---

🧩 Obter a **lista de parcelas** de um projeto, com o que já foi recebido e o que falta receber.

⚠️ Esta chamada usa o **Token da Empresa**, gerado no menu **Configurações  ›  Token da Empresa**, sem informar a Conexão — o token de uma Conexão não é aceito.

**API:** Empresa

##### Endpoint

```
https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas
```

##### Método

```
GET
```

##### Autenticação

```
Bearer {seutokenaqui}
```

##### Payload

```
// sem payload — o projeto vai no endereço
```

➡️ **“projetoId”:** ID do projeto — vai no próprio endereço, no lugar de `{projetoId}`. **Obrigatório.**

◽ As parcelas vêm na ordem do vencimento, cada uma com `id`, `descricao`, `valor`, `vencimento`, `situacao` (`pendente` ou `paga`) e `atrasada`. Na paga, `pagoEm`, `valorPago` e `formaDePagamento` dizem quando, quanto e como.

◽ O `resumo` traz o `total`, o `recebido`, o `aReceber`, o `atrasado` e a `proxima`, a parcela pendente de vencimento mais antigo.

◽ Em `provedores`, `true` marca as contas de pagamento conectadas, que podem gerar link: `asaas`, `mercadopago`, `pagseguro` e `paggpix`.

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
  CURLOPT_CUSTOMREQUEST => 'GET',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas' -H 'Authorization: Bearer {seutokenaqui}'
```
