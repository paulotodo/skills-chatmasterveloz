# API Criar Lead de Formulário

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-criar-lead-de-formulario
- **Categoria:** APIs
- **Menu:** APIs › CRM › API Criar Lead de Formulário

---

🧩 Cria um **lead de formulário de anúncio** na sua empresa, com o contato dele.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/anuncios/leads-de-formulario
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
    "numero": "5511955892164",
    "nome": "Maria Silva",
    "email": "maria@exemplo.com",
    "externoId": "1234567890",
    "origem": "instagram",
    "anuncioId": "120253174066980111",
    "anuncio": "Promoção de verão",
    "campanha": "Verão 2026",
    "formulario": "Quero desconto",
    "campos": {
      "cidade": "Campinas"
    }
  }
```

➡️ **“numero”:** telefone do lead com DDI e DDD, de 10 a 15 dígitos. A máscara, como `+55 (11) 99999-0000`, é aceita.

◽ O telefone também pode vir dentro de `campos`, no lugar do `numero`. Sem telefone em nenhum dos dois, o lead é recusado.

➡️ **“nome”** e **“email”:** o nome e o e-mail do lead. Um número novo cria o contato com eles. Num número que já é de um contato, o contato fica com o nome e o e-mail que já tinha; um e-mail em branco no contato é preenchido com o do lead.

➡️ **“externoId”:** o id do lead na Meta (`leadgen_id`). O mesmo `externoId` enviado de novo devolve o lead que já existe, sem gravar outro. Sem ele, cada envio grava um lead novo para o contato.

➡️ **“origem”:** de onde veio o lead: `facebook` ou `instagram`. Maiúsculas valem e são gravadas em minúsculas. Vazio, ou sem o campo, o lead fica sem origem. Outro valor é recusado, e nada é gravado.

➡️ **“anuncioId”**, **“anuncio”**, **“campanha”** e **“formulario”:** de qual anúncio, campanha e formulário o lead veio. O nome em `anuncio` aparece na coluna **Anúncio** de **Leads para recuperar**.

➡️ **“campos”:** as respostas do formulário, num objeto, como `{"cidade": "Campinas"}`, ou no formato que a Meta entrega, como `[{"name": "phone_number", "values": ["+5511999990000"]}]`. Um campo de telefone ali (`phone_number` ou `telefone`) vale como o `numero`.

◽ O lead aparece em **Leads para recuperar**, na tela **Leads de anúncio**, com a situação *Ainda sem conversa*.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/anuncios/leads-de-formulario',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "numero": "5511955892164",
    "nome": "Maria Silva",
    "email": "maria@exemplo.com",
    "externoId": "1234567890",
    "origem": "instagram",
    "anuncioId": "120253174066980111",
    "anuncio": "Promoção de verão",
    "campanha": "Verão 2026",
    "formulario": "Quero desconto",
    "campos": {
      "cidade": "Campinas"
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
curl -X POST 'https://api2.chatmasterveloz.com/api/anuncios/leads-de-formulario' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"numero":"5511955892164","nome":"Maria Silva","email":"maria@exemplo.com","externoId":"1234567890","origem":"instagram","anuncioId":"120253174066980111","anuncio":"Promoção de verão","campanha":"Verão 2026","formulario":"Quero desconto","campos":{"cidade":"Campinas"}}'
```
