# API Listar Números da Blacklist

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-listar-numeros-da-blacklist
- **Categoria:** APIs
- **Menu:** APIs › Blacklist › API Listar Números da Blacklist

---

🧩 Obter a **lista de números da Blacklist** da sua empresa, com o resumo das tentativas de contato.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/blacklist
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

◽ **situacao:** `bloqueados` (valendo agora), `desbloqueados` (os desbloqueados à mão e os de prazo vencido), `removidos` (só os desbloqueados à mão), `expirados` (só os de prazo vencido) ou `todos`. Sem o filtro, vêm os `bloqueados`: quando o prazo vence, o número sai dessa lista sozinho e passa para `desbloqueados`.

◽ Escreva a `situacao` em minúsculas: um valor que a chamada não conhece, como `Bloqueados`, é recusado, e a resposta lista os aceitos.

◽ **tipo:** `total`, `disparos` ou `personalizado`; outro valor é recusado. Para juntar filtros, use `&`: `?situacao=todos&tipo=disparos`.

◽ **origem:** por onde o número foi bloqueado da última vez: `painel` (a tela da Blacklist), `atendimento`, `importacao` (a planilha), `api`, `fluxo` (um fluxo do FlowBuilder Nativo) ou `sistema`.

◽ **desde** e **ate:** o período em que o número entrou na lista pela primeira vez, em `AAAA-MM-DD` ou `DD/MM/AAAA`. Os dois dias entram inteiros, no fuso da empresa, e dá para informar só um deles.

◽ **busca:** procura no nome e no motivo; com 3 dígitos ou mais, também no número.

◽ **pagina:** a página, a partir de `1`.

◽ **porPagina:** quantos números por página, de `1` a `200`. Sem ele, vêm 50.

➡️ **A resposta traz `resumo`, `itens`, `total`, `pagina`, `porPagina` e `temMais`.**

◽ Em `resumo`, os números da empresa: quantos estão bloqueados agora (`bloqueados`), as tentativas de contato (`tentativas`) e as mensagens ignoradas (`mensagens`).

◽ Cada número traz o `id` do bloqueio, o `numero` (só os dígitos, com o código do país), `nome`, `motivo`, o `tipo`, os `itens`, `observacoes`, `validoAte`, a `situacao` — `bloqueado` (vale agora), `vencido` ou `desbloqueado` —, as `tentativas` de contato e as `mensagens` ignoradas (os envios barrados entram na conta), a última tentativa em `ultimoContatoEm`, e quando e por quem o número entrou na lista (`criadoEm`, `criadoPorId`) e foi desbloqueado (`desbloqueadoEm`, `desbloqueadoPorId`). A `origem` diz por onde ele foi bloqueado.

◽ O `tipo` diz o que está barrado: `total` (o número não fala com a empresa e nada é enviado a ele), `disparos` (a pessoa continua sendo atendida, mas não recebe nenhum envio automático) ou `personalizado` (ela continua sendo atendida e só não recebe o que está em `itens`: `campanhas`, `remarketing`, `agendadas` ou `automacoes`).

◽ A lista vem da última tentativa de contato para a mais antiga.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/blacklist',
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
curl -X GET 'https://api2.chatmasterveloz.com/api/blacklist' -H 'Authorization: Bearer {seutokenaqui}'
```
