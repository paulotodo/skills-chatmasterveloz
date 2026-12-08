# API Confirmar o Número do Cliente pelo Link de Agendamento

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-confirmar-o-numero-do-cliente-pelo-link-de-agendamento
- **Categoria:** APIs
- **Menu:** APIs › Links de Agendamento › API Confirmar o Número do Cliente pelo Link de Agendamento

---

🧩 Confirma **o número do cliente** com o código que chegou no WhatsApp dele e devolve a `prova`, usada para marcar o horário.

⚠️ Esta chamada é **pública**: não usa token nem a Conexão — basta o código do link. Ela só vale no link com a opção **Confirmar o número por código no WhatsApp** ligada e não responde com o link **Pausado**.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/agendar-publico/{codigoDoLink}/confirmar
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
    "codigo": "123456"
  }
```

➡️ **“codigoDoLink”:** vai no próprio endereço. É o fim do link `/agendar/<código>` que o **Copiar o link** copia, na lista de **Links de agendamento**.

➡️ **“telefone”:** o mesmo WhatsApp que recebeu o código, com ou sem o `55`. **Obrigatório.**

➡️ **“codigo”:** o código de 6 dígitos que o cliente recebeu. **Obrigatório.**

◽ A resposta traz a `prova` e o `expiraEm`, até quando ela vale. A `prova` vale **30 minutos**, só para este telefone, e serve para **uma** marcação.

◽ Código errado é recusado, e o cliente pode tentar de novo. No **quinto** erro o código é bloqueado, e nem o certo passa a valer: envie outro.

◽ Cada código confirma uma vez só. Código vencido ou já usado é recusado: envie outro.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/agendar-publico/{codigoDoLink}/confirmar',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "telefone": "5511955892164",
    "codigo": "123456"
  }',
  CURLOPT_HTTPHEADER => array(
    'Content-Type: application/json' //chamada pública, sem token
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;
```
