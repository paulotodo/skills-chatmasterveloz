# API Deletar Parcela do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-deletar-parcela-do-projeto
- **Categoria:** APIs
- **Menu:** APIs › Projetos › API Deletar Parcela do Projeto

---

🧩 Apaga **uma parcela** de um projeto.

⚠️ Esta chamada usa o **Token da Empresa**, gerado no menu **Configurações  ›  Token da Empresa**, sem informar a Conexão — o token de uma Conexão não é aceito.

**API:** Empresa

##### Endpoint

```
https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}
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
// sem payload — o projeto e a parcela vão no endereço
```

➡️ **“projetoId”** e **“parcelaId”:** IDs do projeto e da parcela — vão no próprio endereço, no lugar de `{projetoId}` e `{parcelaId}`. **Obrigatórios.**

⚠️ **Não há como desfazer.**

◽ Só a parcela pendente pode ser apagada: a que já foi paga é recusada.

◽ O link de pagamento da parcela apagada deixa de valer.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}',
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
curl -X DELETE 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/parcelas/{parcelaId}' -H 'Authorization: Bearer {seutokenaqui}'
```
