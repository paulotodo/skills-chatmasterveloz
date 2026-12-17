# API Atualizar os Descontos e Taxas das Formas de Pagamento

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-os-descontos-e-taxas-das-formas-de-pagamento
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Atualizar os Descontos e Taxas das Formas de Pagamento

---

🧩 Atualiza **o desconto e a taxa de todas as formas de pagamento** do PDV de uma vez: a forma que não vier no corpo fica sem regra.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/formas-de-pagamento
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
    "formas": {
        "pix": {
            "desconto": {
                "tipo": "percentual",
                "valor": 5
            },
            "canais": [
                "balcao",
                "delivery"
            ]
        },
        "dinheiro": {
            "desconto": {
                "tipo": "valor",
                "valor": 2.50
            },
            "canais": [
                "delivery"
            ]
        },
        "cartao": {
            "taxa": {
                "tipo": "valor",
                "valor": 1.50
            },
            "canais": [
                "balcao"
            ]
        }
    }
}
```

➡️ **“formas”:** as regras, com uma chave para cada forma: `dinheiro`, `pix`, `cartao`, `boleto` ou `outro`, em minúsculas.

⚠️ Esta chamada **substitui** todas as regras: a forma que não vier, ou vier sem desconto nem taxa, fica sem regra. Para manter uma regra, mande-a junto.

◽ `"formas": {}` tira todas as regras. Corpo vazio, sem `formas` nem `lista`, é recusado.

◽ No lugar de `formas`, o corpo pode trazer a `lista`: as regras em sequência, cada uma com a forma em `forma`, como `{ "forma": "pix", "desconto": { "tipo": "percentual", "valor": 5 } }`. Com as duas chaves no corpo, vale a `formas`, e a `lista` é ignorada. A mesma forma duas vezes na `lista` é recusada.

◽ O retorno inteiro da consulta das formas, com `GET` neste mesmo endereço, pode voltar como corpo: o `nome` e o `temRegra` são ignorados, e as regras ficam como estão. Dá para ler, mudar só o que precisa e mandar de volta.

◽ Uma regra inválida recusa a chamada inteira: nada é gravado, nem as formas certas que vieram junto.

➡️ **“desconto”:** o desconto de cada forma, com o `tipo` e o `valor`. O `tipo` é `percentual` (em %) ou `valor` (em reais).

◽ O `valor` vai em formato decimal, com até duas casas depois do **ponto**, como `5.5` ou `2.50`. Em texto, a vírgula também vale, como `"5,5"`.

◽ O percentual vai até `100`, e o valor em reais, até `99999.99`. Valor negativo, com três casas ou acima disso é recusado, e nada é gravado.

◽ `null`, `{}` ou `0` é o mesmo que não ter desconto.

➡️ **“taxa”:** a taxa de cada forma, no mesmo formato e com as mesmas regras do `desconto`.

◽ Desconto e taxa podem ir juntos na mesma forma.

➡️ **“canais”:** onde a regra vale, numa lista e em minúsculas: `balcao` (as mesas, as comandas e o balcão) e `delivery` (o pedido da loja online e o de entrega).

◽ Sem o `canais`, a regra vale nos dois. Lista vazia ou outro valor é recusado.

◽ No pedido criado pela API ou na conversa, a retirada segue a regra de `balcao`, e a entrega, a de `delivery`. Quando a forma não tem regra no canal do pedido, o `ajusteDaForma` do pedido vem com o `valor` `0`.

➡️ **A resposta traz as cinco formas**, com e sem regra, em `formas` e em `lista`.

◽ São as mesmas regras do bloco *Desconto e taxa por forma de pagamento*, no menu **Configurações  ›  Opções  ›  Vendas**, seção **PDV**: o que a API grava aparece ali, e o que a equipe salva ali substitui as regras gravadas.

◽ Os pedidos criados depois já levam a regra. O pedido que já existe não muda.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/pdv/formas-de-pagamento',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
    "formas": {
        "pix": {
            "desconto": {
                "tipo": "percentual",
                "valor": 5
            },
            "canais": [
                "balcao",
                "delivery"
            ]
        },
        "dinheiro": {
            "desconto": {
                "tipo": "valor",
                "valor": 2.50
            },
            "canais": [
                "delivery"
            ]
        },
        "cartao": {
            "taxa": {
                "tipo": "valor",
                "valor": 1.50
            },
            "canais": [
                "balcao"
            ]
        }
    }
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/pdv/formas-de-pagamento' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"formas":{"pix":{"desconto":{"tipo":"percentual","valor":5},"canais":["balcao","delivery"]},"dinheiro":{"desconto":{"tipo":"valor","valor":2.5},"canais":["delivery"]},"cartao":{"taxa":{"tipo":"valor","valor":1.5},"canais":["balcao"]}}}'
```
