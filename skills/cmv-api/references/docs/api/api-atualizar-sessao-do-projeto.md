# API Atualizar Sessão do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-atualizar-sessao-do-projeto
- **Categoria:** APIs
- **Menu:** APIs › Projetos › API Atualizar Sessão do Projeto

---

🧩 Atualiza **uma sessão** de um projeto: remarca, confirma, cancela ou troca a equipe.

⚠️ Esta chamada usa o **Token da Empresa**, gerado no menu **Configurações  ›  Token da Empresa**, sem informar a Conexão — o token de uma Conexão não é aceito.

**API:** Empresa

##### Endpoint

```
https://api2.chatmasterveloz.com/api/projetos/{projetoId}/sessoes/{sessaoId}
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
    "data": "2027-05-22",
    "inicio": "17:00",
    "fim": "19:00"
}
```

➡️ **“projetoId”** e **“sessaoId”:** IDs do projeto e da sessão — vão no próprio endereço, no lugar de `{projetoId}` e `{sessaoId}`. **Obrigatórios.**

➡️ **“data”:** novo dia, no formato `AAAA-MM-DD`.

➡️ **“inicio”** e **“fim”:** novo horário, no formato `HH:MM`.

◽ Ao mudar o início, mande também o `fim`. Sem ele, o término é recalculado pela duração do modelo do projeto, ou por 1 hora quando não há modelo.

◽ A sessão que muda de dia ou de horário passa para `remarcada`.

➡️ **“situacao”:** opcional — `agendada`, `confirmada`, `realizada`, `remarcada` ou `cancelada`. Para cancelar a sessão, mande `cancelada`.

➡️ **“equipe”:** opcional — a equipe **inteira**, que substitui a anterior. Cada pessoa leva o **userId** e, se quiser, o **papelId**.

◽ Na resposta, cada pessoa da equipe traz também o `papelNome`, o nome do papel dela.

➡️ **“checklist”:** opcional — a lista **inteira** de itens, um texto por item, que substitui a anterior.

◽ Também valem aqui os outros campos da criação: `titulo`, `local`, `descricao`, `aviso` e `sincronizarAgenda`.

◽ Os campos que você não enviar ficam como estão.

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
  CURLOPT_CUSTOMREQUEST => 'PUT',
  CURLOPT_POSTFIELDS =>'{
    "data": "2027-05-22",
    "inicio": "17:00",
    "fim": "19:00"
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
curl -X PUT 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/sessoes/{sessaoId}' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"data":"2027-05-22","inicio":"17:00","fim":"19:00"}'
```
