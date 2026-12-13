# API Listar Leads para Recuperar

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-leads-para-recuperar
- **Categoria:** APIs
- **Menu:** APIs › CRM › API Listar Leads para Recuperar

---

🧩 Obter a **lista de leads para recuperar**: quem veio de um anúncio e não seguiu a conversa.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/anuncios/recuperar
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
// sem payload — os filtros vão na própria URL
```

➡️ Esta chamada não tem payload. Os filtros são informados como **query** na URL, por exemplo `?fonte=formulario&dataInicio=2026-12-01&dataFim=2026-12-10`.

◽ **“fonte”:** uma origem só: `conversa` (quem escreveu pelo anúncio e ninguém respondeu, ou recebeu resposta e parou), `formulario` (quem deixou o número num formulário de lead) ou `pagina` (quem se cadastrou numa página vindo do anúncio). Sem ela, ou com `todas`, vêm as três. Escreva em minúsculas: outro valor é recusado.

◽ **“dataInicio”** e **“dataFim”:** período de chegada do lead, no formato `AAAA-MM-DD` ou `DD/MM/AAAA`. Sem as duas, valem os últimos 30 dias. Data que não se lê é recusada.

◽ Cada contato vem uma vez, com os dados do lead mais recente: o `contatoId`, o nome, o número, o e-mail, a origem (`fonte`), a situação, o anúncio e a data de chegada. A resposta traz também o total de cada origem.

◽ A consulta traz até 2.000 contatos, os mais recentes. Acima disso a resposta avisa que veio cortada: estreite o período ou escolha uma origem.

◽ Quem só clicou no anúncio e desistiu antes de escrever não chega à plataforma e não aparece aqui.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/anuncios/recuperar',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/anuncios/recuperar' -H 'Authorization: Bearer {seutokenaqui}'
```
