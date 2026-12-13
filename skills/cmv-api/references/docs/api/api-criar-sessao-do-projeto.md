# API Criar Sessão do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-criar-sessao-do-projeto
- **Categoria:** APIs
- **Menu:** APIs › Projetos › API Criar Sessão do Projeto

---

🧩 Cria **uma sessão** em um projeto, com o dia, o horário, o local e a equipe.

⚠️ Esta chamada usa o **Token da Empresa**, gerado no menu **Configurações  ›  Token da Empresa**, sem informar a Conexão — o token de uma Conexão não é aceito.

**API:** Empresa

##### Endpoint

```
https://api2.chatmasterveloz.com/api/projetos/{projetoId}/sessoes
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
    "titulo": "Ensaio externo",
    "data": "2027-05-20",
    "inicio": "16:00",
    "fim": "18:00",
    "local": "Parque Central",
    "descricao": "Levar a segunda câmera",
    "situacao": "agendada",
    "equipe": [
        {
            "userId": 4,
            "papelId": 1
        },
        {
            "userId": 7
        }
    ],
    "checklist": [
        "Bateria carregada",
        "Cartão de memória"
    ]
}
```

➡️ **“projetoId”:** ID do projeto — vai no próprio endereço, no lugar de `{projetoId}`. **Obrigatório.**

➡️ **“titulo”:** título da sessão. **Obrigatório.**

➡️ **“data”:** dia da sessão, no formato `AAAA-MM-DD`. **Obrigatório.**

➡️ **“inicio”:** horário de início, no formato `HH:MM`. **Obrigatório.**

➡️ **“fim”:** horário de término, no formato `HH:MM`, depois do início.

◽ Sem informar, a sessão dura o tempo definido no modelo do projeto, ou 1 hora quando o projeto não tem modelo.

➡️ **“local”:** local da sessão.

➡️ **“descricao”:** observações da sessão.

➡️ **“situacao”:** `agendada`, `confirmada`, `realizada`, `remarcada` ou `cancelada`. Sem informar, é `agendada`.

➡️ **“equipe”:** quem participa da sessão, até 30 pessoas. Cada uma leva o **userId** e, se quiser, o **papelId**, o papel dela na sessão.

◽ Os papéis previstos no modelo vêm em `sessao.papeis`, na consulta do projeto, cada um com o `papelId` e o `nome`.

◽ Na resposta, cada pessoa da equipe traz também o `papelNome`, o nome do papel dela.

◽ Usuário ou papel que não existe é recusado.

➡️ **“checklist”:** itens a conferir, um texto por item. Sem informar, valem os do modelo do projeto.

➡️ **“aviso”:** opcional — os avisos ao cliente do projeto: `aoCriar` avisa quando a sessão é agendada, `antes` liga o lembrete e `minutosAntes` diz quanto tempo antes ele é enviado. Por exemplo, `{"aoCriar": true, "antes": true, "minutosAntes": 1440}`.

◽ Sem informar, valem os avisos do modelo do projeto.

➡️ **“sincronizarAgenda”:** opcional — com `false`, a sessão não vai para o Google Agenda. Sem informar, ela vai.

➡️ **“userId”:** opcional — ID do usuário em nome de quem a sessão é criada.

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
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "titulo": "Ensaio externo",
    "data": "2027-05-20",
    "inicio": "16:00",
    "fim": "18:00",
    "local": "Parque Central",
    "descricao": "Levar a segunda câmera",
    "situacao": "agendada",
    "equipe": [
        {
            "userId": 4,
            "papelId": 1
        },
        {
            "userId": 7
        }
    ],
    "checklist": [
        "Bateria carregada",
        "Cartão de memória"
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
curl -X POST 'https://api2.chatmasterveloz.com/api/projetos/{projetoId}/sessoes' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"titulo":"Ensaio externo","data":"2027-05-20","inicio":"16:00","fim":"18:00","local":"Parque Central","descricao":"Levar a segunda câmera","situacao":"agendada","equipe":[{"userId":4,"papelId":1},{"userId":7}],"checklist":["Bateria carregada","Cartão de memória"]}'
```
