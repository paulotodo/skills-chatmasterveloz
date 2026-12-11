# API Criar Cupom de Desconto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-criar-cupom-de-desconto
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Criar Cupom de Desconto

---

🧩 Cria **um cupom de desconto** do Cardápio digital.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/cupons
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
    "codigo": "BEMVINDO10",
    "tipo": "codigo",
    "descricao": "10% na sua compra",
    "descontoTipo": "percentual",
    "descontoValor": "10",
    "pedidoMinimo": "30,00",
    "validoDe": "2027-01-01",
    "validoAte": "2027-12-31",
    "limiteDeUsos": 100,
    "usosPorCliente": 1,
    "ativo": true
}
```

➡️ **“codigo”:** o código que o cliente digita, com 3 a 30 letras, números, `-` ou `_`. **Obrigatório.**

◽ Ele é gravado em maiúsculas e sem espaços. O código de outro cupom é recusado.

➡️ **“tipo”:** quem pode usar. `codigo` é para quem digitar o código; `boas-vindas`, para quem ainda não fez pedido na loja; `aniversario`, para usar perto do aniversário do cliente; e `fidelidade`, para usar a cada tantos pedidos entregues. Sem o campo, fica `codigo`.

◽ Com `fidelidade`, mande também o **`pedidosParaFidelidade`**, com quantos pedidos entregues o cliente precisa completar. Sem ele, a chamada é recusada.

◽ Com `aniversario`, o **`diasDoAniversario`** diz quantos dias antes e depois da data o cupom vale. Sem ele, são 7.

➡️ **“descricao”:** o texto do cupom, que o cliente vê.

➡️ **“descontoTipo”:** `percentual` ou `valor`, em reais. Sem o campo, fica `percentual`.

➡️ **“descontoValor”:** o tamanho do desconto: `"10"` para 10%, até 100, ou `"5,50"` para R$ 5,50. **Obrigatório.**

◽ No desconto em porcentagem, o **`descontoMaximo`** é o teto do desconto, em reais.

➡️ **“pedidoMinimo”:** o valor que o pedido precisa alcançar, em reais, como `"30,00"`.

➡️ **“validoDe”** e **“validoAte”:** o primeiro e o último dia do cupom, no formato `AAAA-MM-DD`. O início não pode passar do fim.

➡️ **“limiteDeUsos”:** quantas vezes o cupom pode ser usado, somando todos os clientes. Sem o campo, não há limite.

➡️ **“usosPorCliente”:** quantas vezes cada cliente pode usar. Sem o campo, é 1.

➡️ **“ativo”:** `false` cria o cupom desligado. Sem o campo, ele nasce ativo.

➡️ **“noCarrinho”:** opcional. `true` mostra o cupom pronto na sacola de quem pode usar.

➡️ **“clientes”:** opcional. Os IDs dos contatos que podem usar o cupom, como `[12, 15]`. ID que não existe é recusado. Sem o campo, vale para todos.

➡️ **Na resposta, o desconto vem multiplicado por 100, e o `pedidoMinimo`, em centavos:** 10% vem como `1000`, R$ 5,50 como `550` e o pedido mínimo de R$ 30,00 como `3000`.

◽ A loja aceita até 200 cupons.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/pdv/cupons',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "codigo": "BEMVINDO10",
    "tipo": "codigo",
    "descricao": "10% na sua compra",
    "descontoTipo": "percentual",
    "descontoValor": "10",
    "pedidoMinimo": "30,00",
    "validoDe": "2027-01-01",
    "validoAte": "2027-12-31",
    "limiteDeUsos": 100,
    "usosPorCliente": 1,
    "ativo": true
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
curl -X POST 'https://api2.chatmasterveloz.com/api/pdv/cupons' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"codigo":"BEMVINDO10","tipo":"codigo","descricao":"10% na sua compra","descontoTipo":"percentual","descontoValor":"10","pedidoMinimo":"30,00","validoDe":"2027-01-01","validoAte":"2027-12-31","limiteDeUsos":100,"usosPorCliente":1,"ativo":true}'
```
