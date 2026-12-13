# API Criar Lista de Leads para Recuperar

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-criar-lista-de-leads-para-recuperar
- **Categoria:** APIs
- **Menu:** APIs › CRM › API Criar Lista de Leads para Recuperar

---

🧩 Cria uma **Lista de Contatos** com leads para recuperar.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/anuncios/recuperar/lista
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
    "nome": "Recuperar leads de dezembro",
    "contatoIds": [55, 56, 57]
  }
```

➡️ **“nome”:** o nome da lista.

➡️ **“contatoIds”:** os IDs dos contatos que entram na lista, como o `contatoId` de cada lead para recuperar. Até 20.000 por lista.

◽ ID que não existe na empresa fica de fora e é contado em `ignorados` na resposta, ao lado de `quantos`, os contatos que entraram.

◽ A lista nasce como uma **Lista de Contatos** comum, com uma cópia dos contatos, e pode ser escolhida numa campanha.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/anuncios/recuperar/lista',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "nome": "Recuperar leads de dezembro",
    "contatoIds": [55, 56, 57]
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
curl -X POST 'https://api2.chatmasterveloz.com/api/anuncios/recuperar/lista' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"nome":"Recuperar leads de dezembro","contatoIds":[55,56,57]}'
```
