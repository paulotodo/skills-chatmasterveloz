# API Listar Descontos e Taxas das Formas de Pagamento

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-descontos-e-taxas-das-formas-de-pagamento
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Listar Descontos e Taxas das Formas de Pagamento

---

🧩 Obter o **desconto e a taxa de cada forma de pagamento** do PDV da sua empresa.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/formas-de-pagamento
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
// sem payload
```

➡️ Esta chamada não tem payload.

◽ São as regras do bloco *Desconto e taxa por forma de pagamento*, no menu **Configurações  ›  Opções  ›  Vendas**, seção **PDV**.

◽ Em `formas` vêm sempre as cinco formas, uma chave para cada: `dinheiro`, `pix`, `cartao`, `boleto` e `outro`. A `lista` traz as mesmas formas em sequência, com a chave em `forma`.

◽ `temRegra`: `true` na forma que tem desconto ou taxa. A forma sem regra vem com `false`, e o `desconto` e a `taxa` dela vêm `null`.

◽ `desconto` e `taxa`: cada um tem o `tipo` (`valor`, em reais, ou `percentual`, em %) e o `valor`. Sem desconto, ou sem taxa, vem `null`.

◽ `canais`: onde a regra vale. `balcao` são as mesas, as comandas e o balcão; `delivery` é o pedido da loja online e o de entrega. Na forma sem regra, vêm os dois.

◽ No pedido criado pela API ou na conversa, a retirada segue a regra de `balcao`, e a entrega, a de `delivery`. Quando a forma não tem regra no canal do pedido, o `ajusteDaForma` do pedido vem com o `valor` `0`.

◽ Exemplo: `"pix": { "nome": "Pix", "temRegra": true, "desconto": { "tipo": "percentual", "valor": 5 }, "taxa": null, "canais": ["delivery"] }` é 5% de desconto no Pix, sem taxa, só no delivery.

◽ O retorno, inteiro, serve de corpo para o `PUT` neste mesmo endereço, que substitui as regras de todas as formas: mandado sem mudança, nada muda. Dá para ler, mudar só o que precisa e mandar de volta.

◽ São as formas que a equipe usa para registrar o pagamento. Na sacola da loja online, o cliente escolhe entre Dinheiro, Cartão e Pix.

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
  CURLOPT_CUSTOMREQUEST => 'GET',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/pdv/formas-de-pagamento' -H 'Authorization: Bearer {seutokenaqui}'
```
