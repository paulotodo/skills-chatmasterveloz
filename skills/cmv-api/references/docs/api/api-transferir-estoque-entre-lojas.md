# API Transferir Estoque entre Lojas

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-transferir-estoque-entre-lojas
- **Categoria:** APIs
- **Menu:** APIs › Produtos › API Transferir Estoque entre Lojas

---

🧩 Passa **uma quantidade do estoque de uma loja para outra**, como a **Transferência** da janela **Estoque** da tela.

⚠️ Esta chamada é exclusiva do **PDV**.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/products/{produtoId}/estoque/transferencias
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
    "de": 1,
    "para": 2,
    "quantidade": 5,
    "motivo": "Reposição da loja",
    "userId": 16
}
```

➡️ **“produtoId”:** ID do produto — vai no próprio endereço, no lugar de `{produtoId}`.

➡️ **“de”:** ID da loja de origem. **Obrigatório.**

➡️ **“para”:** ID da loja de destino. Precisa ser outra loja: a mesma loja nos dois lados é recusada. **Obrigatório.**

➡️ **“quantidade”:** até 3 casas decimais, com ponto, maior que zero. **Obrigatório.**

◽ Sem saldo suficiente na loja de origem, a transferência é recusada. A loja desativada também é recusada, seja a de origem, seja a de destino.

➡️ **“motivo”:** opcional. O porquê, com até 400 letras: acima disso, a chamada é recusada.

➡️ **“userId”:** opcional. Quem lança — o ID de um usuário da empresa.

◽ Para transferir uma variação, informe `variacaoId`. No produto com variação ativa, ele é obrigatório.

◽ A transferência não muda o total do produto: ela grava uma saída na loja de origem e uma entrada na loja de destino.

◽ A resposta traz a `transferencia` (`de` e `para`, cada uma com `id`, `nome`, `padrao` e `ativo`, a `quantidade` e o `motivo`), os dois movimentos, em `saida` e `entrada`, e o `produto`.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/products/{produtoId}/estoque/transferencias',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "de": 1,
    "para": 2,
    "quantidade": 5,
    "motivo": "Reposição da loja",
    "userId": 16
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
curl -X POST 'https://api2.chatmasterveloz.com/api/products/{produtoId}/estoque/transferencias' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"de":1,"para":2,"quantidade":5,"motivo":"Reposição da loja","userId":16}'
```
