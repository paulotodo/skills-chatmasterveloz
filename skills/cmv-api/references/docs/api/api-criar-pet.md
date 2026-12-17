# API Criar Pet

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/api-criar-pet
- **Categoria:** APIs
- **Menu:** APIs › Serviços › API Criar Pet

---

🧩 Cria **um pet** na ficha de um contato, o tutor, com os dados que voltam a cada visita ao petshop.

**API:** Todas

##### Endpoint

```
https://api2.chatmasterveloz.com/api/servicos/contatos/{contactId}/itens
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
    "nome": "Thor",
    "especie": "Cão",
    "raca": "Shih-tzu",
    "sexo": "macho",
    "castrado": true,
    "nascimento": "2021-03-10",
    "porte": "pequeno",
    "pesoKg": 6.4,
    "pelagem": "longa",
    "alergias": "Shampoo com perfume",
    "temperamento": "Não gosta de secador",
    "vacinas": [
        { "nome": "V10", "venceEm": "2027-02-01" }
    ]
}
```

➡️ **“contactId”:** vai no próprio endereço, no lugar de `{contactId}`: o id do contato (o tutor) da sua empresa.

➡️ **“nome”:** o nome do pet, até 120 letras. **Obrigatório.**

➡️ **“especie”** e **“raca”:** a espécie e a raça, em texto livre, como `Cão` e `Shih-tzu`.

➡️ **“sexo”:** `macho` ou `femea`.

➡️ **“castrado”:** `true` ou `false`.

➡️ **“nascimento”:** a data de nascimento, no formato `AAAA-MM-DD`. Data que não existe é recusada.

➡️ **“porte”:** `mini`, `pequeno`, `medio`, `grande` ou `gigante`, sem acento. Outro valor é recusado.

➡️ **“pesoKg”:** o peso em quilos, com ponto nos decimais, como `6.4`. Peso negativo é recusado.

➡️ **“pelagem”:** a pelagem, em texto livre, como `longa`.

➡️ **“alergias”** e **“temperamento”:** o que a equipe precisa saber antes do banho. Os dois aparecem como alerta no atendimento do pet.

➡️ **“vacinas”:** a lista de vacinas, cada uma com o `nome` e o vencimento em `venceEm`, no formato `AAAA-MM-DD`.

◽ Opcionais: `observacao`, a observação fixa da ficha, e `fotoUrl`, o link da foto do pet, que precisa começar com `https://`.

➡️ **A resposta traz o pet** cadastrado, com o `id`, o `contactId`, os campos enviados, `ativo` e os alertas do pet em `alertas` e `temAlerta`.

#### Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://api2.chatmasterveloz.com/api/servicos/contatos/{contactId}/itens',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "nome": "Thor",
    "especie": "Cão",
    "raca": "Shih-tzu",
    "sexo": "macho",
    "castrado": true,
    "nascimento": "2021-03-10",
    "porte": "pequeno",
    "pesoKg": 6.4,
    "pelagem": "longa",
    "alergias": "Shampoo com perfume",
    "temperamento": "Não gosta de secador",
    "vacinas": [
        { "nome": "V10", "venceEm": "2027-02-01" }
    ]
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
curl -X POST 'https://api2.chatmasterveloz.com/api/servicos/contatos/{contactId}/itens' -H 'Authorization: Bearer {seutokenaqui}' -H 'Content-Type: application/json' --data '{"nome":"Thor","especie":"Cão","raca":"Shih-tzu","sexo":"macho","castrado":true,"nascimento":"2021-03-10","porte":"pequeno","pesoKg":6.4,"pelagem":"longa","alergias":"Shampoo com perfume","temperamento":"Não gosta de secador","vacinas":[{"nome":"V10","venceEm":"2027-02-01"}]}'
```
