# API Listar Auditoria da Blacklist

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-auditoria-da-blacklist
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Listar Auditoria da Blacklist

---

🧩 Obter a **auditoria da Blacklist**: quem bloqueou, alterou ou desbloqueou cada número, os prazos que venceram e o que foi ignorado, com a data e a origem.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/blacklist/auditoria
```

##### Método

```
GET
```

##### Autenticação

```
Bearer {seutokenaqui}
```

##### Payload

```
// sem payload — os filtros vão na própria URL
```

➡️ Esta chamada não tem payload. Os filtros são informados como **query** na URL, e todos são opcionais.

◽ **numero:** só os eventos de um número, com DDD: com ou sem o 55 e com ou sem o nono dígito. Número incompleto, como `0089`, é recusado.

◽ **blacklistId:** só os eventos de um bloqueio, pelo `id` dele, como em `?blacklistId=12`.

◽ **acao:** `bloqueou`, `editou`, `desbloqueou`, `expirou` (o prazo venceu), `envio_ignorado` (um envio barrado) ou `contato_ignorado` (uma tentativa de contato ignorada). Para mais de uma, separe por vírgula: `?acao=bloqueou,desbloqueou`. Ação que não existe é recusada, mesmo junto de outras.

◽ **origem:** `painel` (a tela da Blacklist), `atendimento`, `importacao` (a planilha), `api`, `fluxo` (um fluxo do FlowBuilder Nativo) ou `sistema` (prazo vencido, envio barrado e tentativa ignorada).

◽ **desde** e **ate:** o período dos eventos, em `AAAA-MM-DD` ou `DD/MM/AAAA`. Os dois dias entram inteiros, no fuso da empresa, e dá para informar só um deles. Com o `ate` antes do `desde`, a chamada é recusada.

◽ **pagina:** a página, a partir de `1`.

◽ **porPagina:** quantos eventos por página, de `1` a `200`. Sem ele, vêm 50.

➡️ **A resposta traz `eventos`, do mais novo para o mais antigo, `total`, `pagina`, `porPagina` e `temMais`.**

◽ Cada evento traz quando foi (`em`), o `numero`, o `blacklistId`, a `origem`, o `usuario` que fez, com `id` e `nome` (`null` quando não foi uma pessoa), e o que aconteceu em `evento`, com os mesmos nomes do filtro **acao**.

◽ O campo `acao` da resposta separa o `bloqueou` em dois: `incluido` (a primeira vez) e `rebloqueado` (bloqueado de novo).

◽ Em `detalhes` vem o que mudou: no `editou`, os campos em `alterado`, com `antes` e `depois`; no `desbloqueou`, o `motivo`, quando informado; no `envio_ignorado`, o `envio` barrado; no `contato_ignorado`, o `protocolo`, a `conexao` e o `canal`. No que foi feito por um fluxo, vêm o `fluxo` e o `ticketId`.

◽ O endereço `/api/blacklist/eventos` responde igual, com os mesmos filtros.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/blacklist/auditoria',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'GET',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/blacklist/auditoria' -H 'Authorization: Bearer {seutokenaqui}'
```
