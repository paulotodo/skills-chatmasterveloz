# API Criar Oportunidade

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-criar-oportunidade
- **Categoria:** APIs
- **Menu:** APIs › CRM › API Criar Oportunidade

---

🧩 Cria **uma oportunidade** em um funil do CRM.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/crm/v2/oportunidades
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
    "pipelineId": 7,
    "laneId": 30,
    "contactId": 9,
    "userId": 4,
    "name": "Contrato ACME",
    "message": "Veio pelo formulário do site",
    "produto": "Plano Pro",
    "valor": 12000.50,
    "origemVendaId": 70,
    "previsaoFechamento": "2026-10-15",
    "tagIds": [3, 4]
}
```

➡️ **“pipelineId”:** ID do funil onde a oportunidade entra. **Obrigatório.**

➡️ **“laneId”:** opcional. ID da raia. Sem ele, a oportunidade entra na **primeira raia** do funil; com ele, a raia precisa ser desse mesmo funil.

➡️ **“contactId”:** opcional. ID do contato ligado à oportunidade.

➡️ **“userId”:** opcional. ID do responsável, que precisa ser usuário da mesma empresa.

◽ **No lugar do `userId`, um rodízio:** informe `rodizioId`, o ID de um rodízio cadastrado, e o atendimento em `ticketId` (ID do Ticket) — ou só o `contactId`, que vale pelo atendimento aberto mais recente do contato. O atendimento é distribuído com as regras do rodízio, e a oportunidade nasce com quem o recebeu. Sem ninguém disponível, ela nasce sem responsável.

◽ `userId` e `rodizioId` juntos são recusados. Também são recusados o `rodizioId` sem atendimento (nem `ticketId`, nem contato com atendimento aberto) e o rodízio que não existe.

◽ **“forcar”:** só com `rodizioId`. `true` redistribui o atendimento que já tem dono; sem ele, o atendimento e a oportunidade ficam com quem já atendia.

➡️ **“name”:** opcional. Título do card.

➡️ **“message”:** opcional. Observações.

➡️ **“produto”:** opcional. O que está sendo vendido.

➡️ **“valor”:** opcional. Valor em formato decimal, com os centavos depois do **ponto** — por exemplo, `12000.50`.

➡️ **“origemVendaId”:** opcional. ID da origem de venda.

➡️ **“previsaoFechamento”:** opcional. Data prevista, no formato `AAAA-MM-DD`.

➡️ **“tagIds”:** opcional. Lista de ids das etiquetas. Aceita `[3, 4]` e `"3,4"`.

➡️ **“wonAt”:** opcional, só na oportunidade criada direto numa raia de ganho. O dia do ganho, no formato `AAAA-MM-DD`; a data vale ao meio-dia de Brasília. Fora da raia de ganho, a chamada é recusada.

➡️ **“lostAt”:** opcional, só na oportunidade criada direto numa raia de perda. O dia da perda, no mesmo formato. Fora da raia de perda, a chamada é recusada.

◽ A oportunidade entra no **topo** da raia.

◽ A situação vem da raia: criada direto numa raia de ganho, a oportunidade já nasce ganha; numa raia de perda, já nasce perdida.

◽ Para criar direto numa raia de perda, informe o motivo em `motivoPerdaId`: sem ele, a chamada é recusada.

◽ A empresa vem do token, e todo id é conferido contra ela antes de gravar — funil, raia, motivo, origem e responsável.

⚠️ **A empresa precisa estar com o CRM novo ativado.**

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/crm/v2/oportunidades',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "pipelineId": 7,
    "laneId": 30,
    "contactId": 9,
    "userId": 4,
    "name": "Contrato ACME",
    "message": "Veio pelo formulário do site",
    "produto": "Plano Pro",
    "valor": 12000.50,
    "origemVendaId": 70,
    "previsaoFechamento": "2026-10-15",
    "tagIds": [3, 4]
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
curl -X POST 'https://api2.chatmasterveloz.com/api/crm/v2/oportunidades' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"pipelineId":7,"laneId":30,"contactId":9,"userId":4,"name":"Contrato ACME","message":"Veio pelo formulário do site","produto":"Plano Pro","valor":12000.5,"origemVendaId":70,"previsaoFechamento":"2026-10-15","tagIds":[3,4]}'
```
