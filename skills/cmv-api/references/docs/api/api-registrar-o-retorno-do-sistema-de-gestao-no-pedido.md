# API Registrar o Retorno do Sistema de Gestão no Pedido

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-registrar-o-retorno-do-sistema-de-gestao-no-pedido
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Registrar o Retorno do Sistema de Gestão no Pedido

---

🧩 Registra no pedido o **retorno do seu sistema de gestão**: a situação, o número da pré-venda e a mensagem de erro.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/pedidos/{pedidoId}/erp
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
    "situacao": "erro",
    "numero": "PV-48213",
    "mensagem": "Cliente sem CPF cadastrado."
}
```

➡️ **“pedidoId”:** ID do pedido, no próprio endereço, no lugar de `{pedidoId}`. Vem na listagem dos pedidos e na resposta da criação.

◽ Vale em qualquer situação do pedido, inclusive no cancelado.

◽ Pedido que não existe na empresa é recusado.

➡️ **“situacao”:** `enviado`, `faturado` ou `erro`. **Obrigatório.**

◽ Outra situação, ou sem a `situacao`, é recusada, e nada muda.

◽ A equipe vê o retorno na janela do pedido, no bloco **Sistema de gestão**, e na lista de pedidos, num selo ao lado do número: **Enviado**, **Faturado** ou **Erro**. Os dois mudam na hora, também com a janela ou a lista já abertas, sem atualizar a tela.

➡️ **“numero”:** o número da pré-venda no seu sistema de gestão, com até 64 caracteres. Com mais, a chamada é recusada, e nada é gravado.

◽ Sem o `numero`, fica o de antes: mande no `enviado`, e não precisa repetir no `faturado`. `null` ou `""` apaga o número.

➡️ **“mensagem”:** a mensagem de erro, ou um recado do seu sistema de gestão, com até 2000 caracteres. Com mais, a chamada é recusada, e nada é gravado.

◽ A quebra de linha é guardada.

◽ Sem a `mensagem`, a de antes fica só enquanto a situação continua `erro`: um `faturado` depois do erro apaga a mensagem. `null` também apaga.

➡️ **A resposta é o pedido inteiro**, com o retorno em `erp`: `situacao`, `numero`, `mensagem` e `atualizadoEm`, a hora em que foi gravado.

◽ O pedido sem retorno vem com `erp` `null`, também na resposta da criação.

◽ Depois, o `erp` vem em toda leitura do pedido, inclusive na lista.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/pdv/pedidos/{pedidoId}/erp',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
    "situacao": "erro",
    "numero": "PV-48213",
    "mensagem": "Cliente sem CPF cadastrado."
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/pdv/pedidos/{pedidoId}/erp' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"situacao":"erro","numero":"PV-48213","mensagem":"Cliente sem CPF cadastrado."}'
```
