# API Marcar um Horário pelo Link de Agendamento

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-marcar-um-horario-pelo-link-de-agendamento
- **Categoria:** APIs
- **Menu:** APIs › Links de Agendamento › API Marcar um Horário pelo Link de Agendamento

---

🧩 Marca **uma reunião** num horário livre do link de agendamento, na agenda de quem atende.

⚠️ Esta chamada é **pública**: não usa token nem a Conexão — basta o código do link. Com o link **Pausado**, ela não responde.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/agendar-publico/{codigoDoLink}
```

##### Método

```
POST
```

##### Autenticação

Nenhuma: a chamada é pública.

##### Payload

```javascript
{
    "nome": "João da Silva",
    "telefone": "5511955892164",
    "email": "joao@exemplo.com.br",
    "observacao": "Quero falar sobre o orçamento.",
    "data": "2027-01-12",
    "hora": "09:30"
  }
```

➡️ **“codigoDoLink”:** vai no próprio endereço. É o fim do link `/agendar/<código>` que o **Copiar o link** copia, na lista de **Links de agendamento**.

➡️ **“nome”:** nome do cliente, até 120 caracteres. **Obrigatório.**

➡️ **“telefone”:** WhatsApp do cliente, com o DDD, com ou sem o `55` — a pontuação, como `(41) 99999-8888`, também é aceita. **Obrigatório.**

◽ Os avisos ao cliente que o link manda pelo WhatsApp vão para este número, como na página do link.

➡️ **“email”:** e-mail do cliente, opcional. E-mail inválido é recusado.

➡️ **“observacao”:** o que o cliente quer adiantar, opcional. Vai para a descrição da reunião.

➡️ **“data”:** o dia, no formato `AAAA-MM-DD`. **Obrigatório.**

➡️ **“hora”:** o horário, no formato `HH:MM`, um dos livres do dia. **Obrigatório.**

◽ Horário fora dos livres — já ocupado, no passado ou além do **Até quantos dias à frente** — é recusado: peça os horários de novo e escolha outro.

➡️ **“local”:** opcional, fora do exemplo — o ID do local escolhido, quando o link tem **Locais de atendimento**. Sem ele, vale o local do horário. Local que o link não tem é recusado.

➡️ **“prova”:** fora do exemplo — **obrigatória** no link com **Confirmar o número por código no WhatsApp** ligado. É a `prova` devolvida quando o cliente confirma o número com o código.

◽ Ela vale **30 minutos**, para o mesmo `telefone`, e serve para uma marcação. Se o horário for recusado, a mesma `prova` vale para tentar outro.

◽ A resposta traz a reunião marcada: `data`, `hora`, `duracaoMinutos`, `nome` (o nome do link), `sala` (o link da videochamada; `null` no atendimento presencial) e `local`.

◽ A reunião entra nas **Tarefas** de quem atende, com o título *nome do link · nome do cliente*, e a descrição traz o nome, o telefone e a `observacao`.

◽ Cada telefone pode ter até **3 reuniões marcadas** pelo link; a quarta é recusada. O mesmo número com outra pontuação, com ou sem o `55` ou sem o nono dígito conta como o mesmo. Apagada uma das reuniões, o telefone volta a marcar.

◽ São aceitas até **10 marcações por minuto** e **20 por hora** do mesmo endereço de rede, e até **60 por hora** no mesmo link.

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
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "nome": "João da Silva",
    "telefone": "5511955892164",
    "email": "joao@exemplo.com.br",
    "observacao": "Quero falar sobre o orçamento.",
    "data": "2027-01-12",
    "hora": "09:30"
  }',
  CURLOPT_HTTPHEADER => array(
    'Content-Type: application/json' //chamada pública, sem token
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```
