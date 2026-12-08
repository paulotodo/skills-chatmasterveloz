# API Enviar o Código de Confirmação pelo Link de Agendamento

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-enviar-o-codigo-de-confirmacao-pelo-link-de-agendamento
- **Categoria:** APIs
- **Menu:** APIs › Links de Agendamento › API Enviar o Código de Confirmação pelo Link de Agendamento

---

🧩 Envia **um código de confirmação** de 6 dígitos ao WhatsApp do cliente, antes de marcar o horário.

⚠️ Esta chamada é **pública**: não usa token nem a Conexão — basta o código do link. Ela só vale no link com a opção **Confirmar o número por código no WhatsApp** ligada e não responde com o link **Pausado**.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/agendar-publico/{codigoDoLink}/codigo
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
    "telefone": "5511955892164",
    "nome": "João da Silva",
    "idioma": "pt"
  }
```

➡️ **“codigoDoLink”:** vai no próprio endereço. É o fim do link `/agendar/<código>` que o **Copiar o link** copia, na lista de **Links de agendamento**.

➡️ **“telefone”:** WhatsApp do cliente, com o DDD, com ou sem o `55` — a pontuação, como `(41) 99999-8888`, também é aceita. **Obrigatório.**

➡️ **“nome”:** nome do cliente, até 120 caracteres, opcional. Quando o número ainda não é um contato, ele é criado com este nome.

➡️ **“idioma”:** o idioma da mensagem do código, opcional: `pt`, `pt-PT`, `en`, `es`, `fr` ou `de`. Sem ele, a mensagem vai em português.

◽ A mensagem é enviada pela **Conexão dos avisos** do link e leva o nome do link e o código.

◽ O código vale **10 minutos**. Outro código só pode ser pedido depois de **1 minuto**, e cada número recebe até **5 códigos por hora** no mesmo link.

◽ A resposta traz `enviado`, `final` (os 4 últimos dígitos do número, para mostrar ao cliente) e `minutos` (por quanto tempo o código vale).

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/agendar-publico/{codigoDoLink}/codigo',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "telefone": "5511955892164",
    "nome": "João da Silva",
    "idioma": "pt"
  }',
  CURLOPT_HTTPHEADER => array(
    'Content-Type: application/json' //chamada pública, sem token
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```
