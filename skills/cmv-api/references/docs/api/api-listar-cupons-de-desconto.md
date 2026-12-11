# API Listar Cupons de Desconto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-cupons-de-desconto
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Listar Cupons de Desconto

---

🧩 Obter a **lista de cupons de desconto** do Cardápio digital, com os ativos primeiro.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/cupons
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

➡️ **Cada cupom traz o `id`, o `codigo`, o `tipo`, a `descricao`, o desconto, a validade, os limites e os `usos`.** O `tipo` é `codigo`, `boas-vindas`, `aniversario` ou `fidelidade`.

◽ `descontoTipo` e `descontoValor`: no `percentual`, o valor vem multiplicado por 100, e 10% é `1000`. No `valor`, vem em centavos, e R$ 5,50 é `550`.

◽ `pedidoMinimo`: em centavos. R$ 30,00 é `3000`.

◽ `limiteDeUsos`: quantas vezes o cupom pode ser usado no total. Sem limite, vem `null`. Os `usos` são os que já aconteceram.

◽ `ativo`: `false` no cupom desligado.

◽ `clientes`: os IDs dos contatos que podem usar o cupom. Quando ele vale para todos, vem `null`.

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
curl -X GET 'https://api2.chatmasterveloz.com/api/pdv/cupons' -H 'Authorization: Bearer {seutokenaqui}'
```
