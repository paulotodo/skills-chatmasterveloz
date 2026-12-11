# API Obter a Loja do PDV

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-obter-a-loja-do-pdv
- **Categoria:** APIs
- **Menu:** APIs › PDV › API Obter a Loja do PDV

---

🧩 Obter a **loja** do PDV: os dados, os horários, se ela está aberta agora e os descontos que valem.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/pdv/loja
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

◽ Para a loja da Loja digital, acrescente `?tipo=loja` ao endereço. Sem ele, vale a loja do Cardápio digital.

◽ Para receber também o código da página própria da loja (`html`, `css` e `js`), acrescente `?codigo=true`. O `frontProprio` diz se a loja tem uma.

➡️ **Em `loja` vêm os dados do cadastro**, como o `nome`, o `link`, o `endereco`, o `whatsapp`, o `aceitaEntrega`, o `aceitaRetirada` e os `diasFechados`.

◽ `ativo`: `true` com a loja no ar.

◽ `tempoMinimo` e `tempoMaximo` vêm em minutos, e o `pedidoMinimo`, em reais.

◽ `horarios`: o horário da semana, um item por dia. Com `null`, a loja não tem horário e fica sempre aberta. O `horariosDaMesa` é o horário próprio da mesa.

◽ `conexaoDaLoja`: o ID da **Conexão do código e do atendimento** da loja, a que envia ao cliente o código de entrada. O `whatsappId` vem com o mesmo ID.

➡️ **Em `situacao` vem se a loja está aberta agora:** `aberta` com `true` ou `false` e, com ela fechada, o `motivo` e a `proximaAbertura`.

➡️ **Em `descontos` vêm as regras que valem agora:** as `formasDePagamento` que têm desconto ou taxa, os `cupons` ativos e o `cashback`.

◽ Nos cupons, o `descontoValor` vem multiplicado por 100, e o `pedidoMinimo`, em centavos: 10% vem como `1000`, e R$ 30,00, como `3000`.

➡️ **“configurada”:** `false` quando a loja ainda não foi criada.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/pdv/loja',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/pdv/loja' -H 'Authorization: Bearer {seutokenaqui}'
```
