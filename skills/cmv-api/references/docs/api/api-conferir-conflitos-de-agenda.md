# API Conferir Conflitos de Agenda

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-conferir-conflitos-de-agenda
- **Categoria:** APIs
- **Menu:** APIs › Tarefas › API Conferir Conflitos de Agenda

---

🧩 Confere **os conflitos de agenda** de uma tarefa antes de salvá-la: os compromissos de quem é responsável que batem com o dia e o horário.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/tasks/conflitos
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
    "dueDate": "2028-12-30",
    "startTime": "09:00",
    "endTime": "10:30",
    "assignedTo": 4,
    "responsaveis": [5]
}
```

➡️ **“dueDate”:** o dia, no formato `AAAA-MM-DD`. Sem ele, a lista vem vazia.

➡️ **“startTime”:** horário de início, `HH:MM`. Sem ele, a lista vem vazia.

➡️ **“endTime”:** horário de fim, no mesmo formato. Sem ele, o horário conta 60 minutos a partir do início.

➡️ **“assignedTo”:** ID do atendente responsável.

➡️ **“responsaveis”:** os IDs dos outros responsáveis. A agenda de cada um também é conferida.

➡️ **“tarefaId”:** fora do exemplo. Ao editar uma tarefa, o ID dela: a própria tarefa fica fora da conferência.

◽ A chamada só confere: não grava nada e não impede de salvar a tarefa.

◽ A resposta traz `intervalo`, os minutos do **Intervalo mínimo entre compromissos** da empresa, em **Configurações → Opções**, aba **Geral**, e `conflitos`, a lista dos compromissos pendentes do mesmo dia que batem com o horário.

◽ Cada compromisso traz a tarefa (`tarefaId` e `titulo`), o `tipo`, o dia e o horário (`data`, `inicio` e `fim`), de quem é (`userId` e `nome`) e o `motivo`: `sobreposicao`, quando os horários se cobrem, ou `intervalo`, quando ficam mais perto do que o intervalo mínimo.

◽ Com a agenda livre nesse horário, `conflitos` vem `[]`.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/tasks/conflitos',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "dueDate": "2028-12-30",
    "startTime": "09:00",
    "endTime": "10:30",
    "assignedTo": 4,
    "responsaveis": [5]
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
curl -X POST 'https://api2.chatmasterveloz.com/api/tasks/conflitos' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"dueDate":"2028-12-30","startTime":"09:00","endTime":"10:30","assignedTo":4,"responsaveis":[5]}'
```
