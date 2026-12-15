# API Finalizar Tarefa

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-finalizar-tarefa
- **Categoria:** APIs
- **Menu:** APIs › Tarefas › API Finalizar Tarefa

---

🧩 Marca **uma tarefa como concluída**.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/tasks/{tarefaId}/complete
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

```
// sem payload — a tarefa vai no endereço
```

➡️ **“tarefaId”:** ID da tarefa — vai no próprio endereço, no lugar de `{tarefaId}`. **Obrigatório.**

◽ Concluir pela API é o mesmo que concluir pela tela: a tarefa sai da agenda do Google, quando estava lá.

◽ A resposta traz a tarefa com quem criou e quem é o responsável.

◽ Na tarefa que se repete, concluir cria a próxima ocorrência, que volta em `proximaTarefa`, com o `id` e o dia (`dueDate`). O mesmo `id` vem também sozinho, em `proximaTarefaId`, que fica `null` na tarefa que não se repete.

◽ Em `conflitosDeAgenda`, a resposta lista os compromissos de quem é responsável que a próxima ocorrência cobre (`sobreposicao`) ou deixa mais perto do que o **Intervalo mínimo entre compromissos** da empresa (`intervalo`). É só aviso: a próxima é criada mesmo assim. Sem próxima, ou com a agenda livre, vem `[]`.

◽ Cada compromisso da lista traz a tarefa (`tarefaId` e `titulo`), o `tipo`, o dia e o horário (`data`, `inicio` e `fim`), de quem é (`userId` e `nome`) e o `motivo`.

◽ Tarefa que não existe, ou de outra empresa, responde **não encontrada**.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/tasks/{tarefaId}/complete',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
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
curl -X POST 'https://api2.chatmasterveloz.com/api/tasks/{tarefaId}/complete' -H 'Authorization: Bearer {seutokenaqui}'
```
