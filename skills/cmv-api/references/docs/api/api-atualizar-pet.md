# API Atualizar Pet

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-pet
- **Categoria:** APIs
- **Menu:** APIs › Serviços › API Atualizar Pet

---

🧩 Atualiza **a ficha de um pet**: só os campos enviados mudam.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/servicos/itens-do-cliente/{petId}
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
    "porte": "medio",
    "pesoKg": 12.5,
    "alergias": "Shampoo com perfume e coleira de couro"
}
```

➡️ **Só o que vier no payload muda.** O id do pet vai no endereço, no lugar de `{petId}`: é o `id` que a lista de pets do contato traz.

➡️ **“porte”:** `mini`, `pequeno`, `medio`, `grande` ou `gigante`, sem acento. Outro valor é recusado.

➡️ **“pesoKg”:** o peso em quilos, com ponto nos decimais. Peso negativo é recusado.

➡️ **“alergias”:** o que o pet não pode receber. Aparece como alerta no atendimento do pet.

◽ Também mudam: `nome`, `especie`, `raca`, `sexo` (`macho` ou `femea`), `castrado`, `nascimento` (`AAAA-MM-DD`), `pelagem`, `temperamento`, `observacao`, `fotoUrl` (só `https://`) e `vacinas`, com os mesmos formatos do cadastro.

➡️ **A resposta traz o pet** como ficou.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/servicos/itens-do-cliente/{petId}',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
    "porte": "medio",
    "pesoKg": 12.5,
    "alergias": "Shampoo com perfume e coleira de couro"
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/servicos/itens-do-cliente/{petId}' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"porte":"medio","pesoKg":12.5,"alergias":"Shampoo com perfume e coleira de couro"}'
```
