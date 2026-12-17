# API Atualizar o Desconto e a Taxa de uma Forma de Pagamento

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-o-desconto-e-a-taxa-de-uma-forma-de-pagamento
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Atualizar o Desconto e a Taxa de uma Forma de Pagamento

---

🧩 Atualiza **o desconto e a taxa de uma forma de pagamento** do PDV, sem mexer nas outras formas.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/formas-de-pagamento/{formaDePagamento}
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
    "desconto": {
        "tipo": "percentual",
        "valor": 5
    },
    "taxa": null,
    "canais": [
        "balcao",
        "delivery"
    ]
}
```

➡️ **“formaDePagamento”:** a forma de pagamento, no próprio endereço, no lugar de `{formaDePagamento}`: `dinheiro`, `pix`, `cartao`, `boleto` ou `outro`, em minúsculas.

◽ Forma fora da lista, ou em maiúsculas, como `PIX`, é recusada.

◽ As outras formas ficam como estão.

➡️ **“desconto”:** o desconto da forma, com o `tipo` e o `valor`. O `tipo` é `percentual` (em %) ou `valor` (em reais).

◽ O `valor` vai em formato decimal, com até duas casas depois do **ponto**, como `5.5` ou `2.50`. Em texto, a vírgula também vale, como `"5,5"`.

◽ O percentual vai até `100`, e o valor em reais, até `99999.99`. Valor negativo, com três casas ou acima disso é recusado, e nada é gravado.

◽ `null`, `{}` ou `0` é o mesmo que não ter desconto.

➡️ **“taxa”:** a taxa da forma, no mesmo formato e com as mesmas regras do `desconto`. No exemplo, `null`: sem taxa.

◽ Desconto e taxa podem ir juntos na mesma forma.

◽ Sem desconto nem taxa, como num corpo `{}`, a forma fica sem regra.

➡️ **“canais”:** onde a regra vale, numa lista e em minúsculas: `balcao` (as mesas, as comandas e o balcão) e `delivery` (o pedido da loja online e o de entrega).

◽ Sem o `canais`, a regra vale nos dois. Lista vazia ou outro valor é recusado.

◽ No pedido criado pela API ou na conversa, a retirada segue a regra de `balcao`, e a entrega, a de `delivery`. Quando a forma não tem regra no canal do pedido, o `ajusteDaForma` do pedido vem com o `valor` `0`.

➡️ **A resposta traz as cinco formas**, com e sem regra, em `formas` e em `lista`.

◽ A regra gravada aparece no bloco *Desconto e taxa por forma de pagamento*, no menu **Configurações  ›  Opções  ›  Vendas**, seção **PDV**.

◽ Os pedidos criados depois já levam a regra. O pedido que já existe não muda.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/pdv/formas-de-pagamento/{formaDePagamento}',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
    "desconto": {
        "tipo": "percentual",
        "valor": 5
    },
    "taxa": null,
    "canais": [
        "balcao",
        "delivery"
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/pdv/formas-de-pagamento/{formaDePagamento}' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"desconto":{"tipo":"percentual","valor":5},"taxa":null,"canais":["balcao","delivery"]}'
```
