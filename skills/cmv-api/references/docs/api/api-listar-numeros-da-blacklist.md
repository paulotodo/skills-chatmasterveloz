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

◽ **situacao:** `bloqueados`, `desbloqueados` ou `todos` — por exemplo, `?situacao=todos`. Sem o filtro, vêm só os números bloqueados.

◽ **busca:** procura no nome e no motivo; com 3 dígitos ou mais, também no número.

◽ **pagina:** a página, a partir de `1`. Vêm 50 números por página.

➡️ **A resposta traz `resumo`, `itens`, `total`, `pagina`, `porPagina` e `temMais`.**

◽ Em `resumo`, os números da empresa: quantos estão bloqueados agora (`bloqueados`), as tentativas de contato (`tentativas`) e as mensagens ignoradas (`mensagens`).

◽ Cada número traz o `id` do bloqueio, o `numero` (só os dígitos, com o código do país), `nome`, `motivo`, `observacoes`, `validoAte`, a `situacao` — `bloqueado` (vale agora), `vencido` ou `desbloqueado` —, as `tentativas` de contato e as `mensagens` ignoradas, a última tentativa em `ultimoContatoEm`, e quando e por quem o número entrou na lista (`criadoEm`, `criadoPorId`) e foi desbloqueado (`desbloqueadoEm`, `desbloqueadoPorId`).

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
