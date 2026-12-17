# API Listar os Pets do Contato

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-os-pets-do-contato
- **Categoria:** APIs
- **Menu:** APIs › Serviços › API Listar os Pets do Contato

---

🧩 Obter a **lista de pets de um contato**, o tutor, por nome, com os alertas de cada um.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/servicos/contatos/{contactId}/itens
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

➡️ Esta chamada não tem payload. O id do contato (o tutor) vai no endereço, no lugar de `{contactId}`.

◽ Acrescente `?todos=true` ao endereço para trazer também os pets removidos.

➡️ **A resposta traz `itens`**, um por pet, com o `id`, o `nome`, a `especie`, a `raca`, o `sexo`, `castrado`, o `nascimento`, o `porte`, o `pesoKg`, a `pelagem`, a `fotoUrl`, as `alergias`, o `temperamento`, a `observacao`, as `vacinas` e `ativo`.

◽ Cada pet traz também `alertas`, com a alergia, o temperamento e as vacinas vencidas ou vencendo, e `temAlerta`, que diz se há algum.

◽ O `id` de cada pet é o que vai no endereço das chamadas de um pet só.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/servicos/contatos/{contactId}/itens',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/servicos/contatos/{contactId}/itens' -H 'Authorization: Bearer {seutokenaqui}'
```
