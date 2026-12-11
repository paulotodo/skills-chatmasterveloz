# API Atualizar Cupom de Desconto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-cupom-de-desconto
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Atualizar Cupom de Desconto

---

🧩 Atualiza **um cupom de desconto** do Cardápio digital. Só o que vier no corpo muda.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/cupons/{cupomId}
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
    "descontoValor": "15",
    "pedidoMinimo": "50,00",
    "validoAte": "2027-12-31",
    "ativo": true
}
```

➡️ **“cupomId”:** ID do cupom, que vem na lista de cupons e na resposta da criação. Vai no próprio endereço, no lugar de `{cupomId}`. **Obrigatório.**

➡️ **“descontoValor”:** o novo desconto: `"15"` para 15%, até 100, ou `"5,50"` para R$ 5,50, conforme o `descontoTipo` do cupom.

⚠️ **Não devolva aqui o número que veio na consulta.** Na resposta, o desconto vem multiplicado por 100, e o pedido mínimo, em centavos. No corpo, R$ 5,50 é `"5,50"`, e não `550`.

➡️ **“pedidoMinimo”:** o novo valor que o pedido precisa alcançar, em reais, como `"50,00"`.

➡️ **“validoAte”:** o último dia do cupom, no formato `AAAA-MM-DD`.

➡️ **“ativo”:** `false` desliga o cupom sem apagar, e `true` liga de novo.

◽ Também valem aqui os outros campos da criação: `codigo`, `tipo`, `descricao`, `descontoTipo`, `descontoMaximo`, `validoDe`, `limiteDeUsos`, `usosPorCliente`, `pedidosParaFidelidade`, `diasDoAniversario`, `noCarrinho` e `clientes`.

◽ O código de outro cupom é recusado.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/pdv/cupons/{cupomId}',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
    "descontoValor": "15",
    "pedidoMinimo": "50,00",
    "validoAte": "2027-12-31",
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/pdv/cupons/{cupomId}' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"descontoValor":"15","pedidoMinimo":"50,00","validoAte":"2027-12-31","ativo":true}'
```
