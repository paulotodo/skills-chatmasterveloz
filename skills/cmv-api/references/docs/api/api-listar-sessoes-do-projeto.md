# API Listar Sessões do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-sessoes-do-projeto
- **Categoria:** APIs
- **Menu:** APIs › Projetos › API Listar Sessões do Projeto

---

🧩 Obter a **lista de sessões** de um projeto.

⚠️ Esta chamada usa o **Token da Empresa**, gerado no menu **Configurações  ›  Token da Empresa**, sem informar a Conexão — o token de uma Conexão não é aceito.

**API:** Empresa

##### Endpoint

```
https://api2.chatmasterveloz.com/api/projetos/{projetoId}/sessoes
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
// sem payload — o projeto vai no endereço
```

➡️ **“projetoId”:** ID do projeto — vai no próprio endereço, no lugar de `{projetoId}`. **Obrigatório.**

◽ As sessões vêm na ordem do dia e do horário, cada uma com o `id`, a `situacao`, a `equipe` e o `checklist`.

◽ Cada pessoa da `equipe` traz o `userId`, o `papelId` e o `papelNome`, o nome do papel. Sem papel, os dois últimos vêm `null`.

◽ As canceladas também vêm na lista.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/sessoes',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'GET',
  CURLOPT_HTTPHEADER => array(
    'Content-Type: application/json',
    'Authorization: Bearer {seutokenaqui}' //Token da Empresa
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```

cURL:

```bash
curl -X GET 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/sessoes' -H 'Authorization: Bearer {seutokenaqui}'
```
