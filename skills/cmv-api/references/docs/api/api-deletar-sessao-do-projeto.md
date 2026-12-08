# API Deletar Sessão do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-deletar-sessao-do-projeto
- **Categoria:** APIs
- **Menu:** APIs › Projetos › API Deletar Sessão do Projeto

---

🧩 Apaga **uma sessão** de um projeto.

⚠️ Esta chamada usa o **Token da Empresa**, gerado no menu **Configurações  ›  Token da Empresa**, sem informar a Conexão — o token de uma Conexão não é aceito.

**API:** Empresa

##### Endpoint

```
https://api2.chatmasterveloz.com/api/projetos/{projetoId}/sessoes/{sessaoId}
```

##### Método

```
DELETE
```

##### Autenticação

```
Bearer {seutokenaqui}
```

##### Payload

```
// sem payload — o projeto e a sessão vão no endereço
```

➡️ **“projetoId”** e **“sessaoId”:** IDs do projeto e da sessão — vão no próprio endereço, no lugar de `{projetoId}` e `{sessaoId}`. **Obrigatórios.**

⚠️ **Não há como desfazer.**

◽ A sessão apagada também é retirada do Google Agenda.

◽ Para manter o registro no projeto, cancele a sessão em vez de apagar: a cancelada continua na lista.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/sessoes/{sessaoId}',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'DELETE',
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
curl -X DELETE 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/sessoes/{sessaoId}' -H 'Authorization: Bearer {seutokenaqui}'
```
