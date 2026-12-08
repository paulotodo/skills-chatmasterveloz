# API Conferir Conflitos da Sessão do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-conferir-conflitos-da-sessao-do-projeto
- **Categoria:** APIs
- **Menu:** APIs › Projetos › API Conferir Conflitos da Sessão do Projeto

---

🧩 Obter os **conflitos de horário** da equipe antes de salvar uma sessão. Nada é gravado.

⚠️ Esta chamada usa o **Token da Empresa**, gerado no menu **Configurações  ›  Token da Empresa**, sem informar a Conexão — o token de uma Conexão não é aceito.

**API:** Empresa

##### Endpoint

```
https://api2.chatmasterveloz.com/api/projetos/{projetoId}/sessoes/conflitos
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
    "data": "2027-05-20",
    "inicio": "16:00",
    "fim": "18:00",
    "equipe": [
        {
            "userId": 4,
            "papelId": 1
        },
        {
            "userId": 7
        }
    ]
}
```

➡️ **“projetoId”:** ID do projeto — vai no próprio endereço, no lugar de `{projetoId}`. **Obrigatório.**

➡️ **“data”:** dia da sessão, no formato `AAAA-MM-DD`. **Obrigatório.**

➡️ **“inicio”:** horário de início, no formato `HH:MM`. **Obrigatório.**

➡️ **“fim”:** horário de término, no formato `HH:MM`.

➡️ **“equipe”:** as pessoas a conferir. Cada uma leva o **userId** e, se quiser, o **papelId**.

➡️ **“sessaoId”:** opcional — ID da sessão, quando ela já existe. Sem ele, a própria sessão aparece como conflito.

◽ A resposta traz em `choques` quem já está ocupado e com qual compromisso, e em `papeisQueFaltam` os papéis do modelo que ainda estão sem pessoa.

◽ O conflito é só um aviso: a sessão pode ser salva mesmo assim.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/sessoes/conflitos',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "data": "2027-05-20",
    "inicio": "16:00",
    "fim": "18:00",
    "equipe": [
        {
            "userId": 4,
            "papelId": 1
        },
        {
            "userId": 7
        }
    ]
}',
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
curl -X POST 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/sessoes/conflitos' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"data":"2027-05-20","inicio":"16:00","fim":"18:00","equipe":[{"userId":4,"papelId":1},{"userId":7}]}'
```
