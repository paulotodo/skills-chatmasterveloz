# API Obter os Horários Livres de um Link de Agendamento

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-obter-os-horarios-livres-de-um-link-de-agendamento
- **Categoria:** APIs
- **Menu:** APIs › Links de Agendamento › API Obter os Horários Livres de um Link de Agendamento

---

🧩 Obter **os horários livres de um link de agendamento**, dia a dia, com o nome, a descrição e a duração da reunião.

⚠️ Esta chamada é **pública**: não usa token nem a Conexão — basta o código do link. Com o link **Pausado**, ela não responde.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/agendar-publico/{codigoDoLink}
```

##### Método

```
GET
```

##### Autenticação

Nenhuma: a chamada é pública.

##### Payload

```
// sem payload — os filtros vão na própria URL
```

➡️ Esta chamada não tem payload. Os filtros, todos opcionais, vão na própria URL — por exemplo, `?de=2027-01-11&ate=2027-01-17`.

➡️ **“codigoDoLink”:** vai no próprio endereço. É o fim do link `/agendar/<código>` que o **Copiar o link** copia, na lista de **Links de agendamento**.

➡️ **“de”** e **“ate”:** o primeiro e o último dia, no formato `AAAA-MM-DD`. Sem os dois, vem a semana a partir de hoje; só com o `de`, vêm 7 dias a partir dele.

◽ O período vai até **31 dias**: pedindo mais, a resposta para no 31º dia.

◽ Data que não existe, como `2027-02-31`, e `ate` antes do `de` são recusados.

◽ Os dias sem atendimento no link, os que já passaram e os que ficam além do **Até quantos dias à frente** vêm com a lista de horários vazia.

➡️ **“local”:** o ID de um dos **Locais de atendimento** do link. Traz os horários desse local e os que valem para qualquer local. Local que o link não tem é recusado.

◽ A resposta traz o `link` (`codigo`, `nome`, `descricao`, `duracaoMinutos` e `confirmarTelefone`), a `empresa`, o `fuso`, o período (`de` e `ate`), os `locais` e os `dias`, cada um com a `data` e os `horarios` livres, como `09:30`.

◽ Com `confirmarTelefone` em `true`, o link só aceita a marcação depois que o cliente confirma o número com o código enviado ao WhatsApp dele.

◽ Os horários estão no fuso da empresa, que vem em `fuso` — por exemplo, `America/Sao_Paulo`.

◽ Com **Locais de atendimento** no link, cada dia traz também `locais`, com o ID do local de cada horário; `null` é o horário que vale para qualquer local.

◽ São aceitas até **120 leituras por minuto**; passando disso, a chamada é recusada até o minuto virar.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/agendar-publico/{codigoDoLink}',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'GET',
  CURLOPT_HTTPHEADER => array(
    'Content-Type: application/json' //chamada pública, sem token
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```
