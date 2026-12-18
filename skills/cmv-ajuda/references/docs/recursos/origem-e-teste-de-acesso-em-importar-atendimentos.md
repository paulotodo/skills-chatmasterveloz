# Origem e teste de acesso em Importar atendimentos

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/origem-e-teste-de-acesso-em-importar-atendimentos
- **Categoria:** Recursos
- **Menu:** Importar atendimentos › Origem e teste de acesso em Importar atendimentos

---

🧩 A **Origem** é a primeira etapa do **Importar atendimentos**: o armazenamento compatível com S3 onde está a exportação da plataforma antiga, e a chave que a plataforma usa para ler. Depois de salva, o **Testar acesso** confere se a plataforma alcança a exportação e mostra quantos atendimentos, atendentes e departamentos há nela.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Importar atendimentos**.
>
> ➡️ Preencha os campos da **Origem** e clique em **Salvar**.
>
> ➡️ Clique em **Testar acesso** e confira os totais da origem.

## Os campos da Origem

🔘 **Nome da importação:** o nome que identifica a importação no seletor do topo da tela.

🔘 **Endpoint (https://…):** o endereço do armazenamento, começando por `https://`. Outro começo dá o aviso *"Use um endpoint https:// válido."*

🔘 **Bucket:** o bucket onde está a exportação. Um nome fora do padrão dos buckets dá o aviso *"Nome de bucket inválido."*

🔘 **Região:** a região do armazenamento. A tela traz **auto** no campo.

🔘 **Chave de acesso (Access Key ID)** e **Segredo (Secret Access Key):** a chave do armazenamento. Nas palavras da tela: *"Fica guardado cifrado e nunca volta para a tela. Use uma chave somente leitura."*

⚠️ O **Salvar** da **Origem** precisa só do **Nome da importação**: com o nome vazio, ele fica desativado. O endpoint, o bucket, a chave e o segredo são cobrados no **Testar acesso**, com o aviso *"Preencha endpoint, bucket, chave e segredo da origem."*

## A chave e o segredo depois de salvos

Depois do **Salvar**, a chave e o segredo saem dos campos. No lugar, a tela mostra *"Guardada (termina em …9K7Q) — deixe vazio para manter"*, com os quatro últimos caracteres da chave, e *"Guardado — deixe vazio para manter"*.

Para mudar o endpoint ou o bucket sem digitar a chave de novo, deixe a chave e o segredo vazios e salve: os guardados continuam valendo.

## Testar acesso

Com a **Origem** salva, aparecem os botões **Testar acesso** e **Apagar** e a seção **Análise**. O **Testar acesso** lê a lista dos atendimentos da exportação.

Quando dá certo, a tela avisa *"Acesso conferido."* e mostra os totais da origem, como *"120 atendimentos, 8 atendentes e 5 departamentos na origem."*, com a contagem por situação: **Em atendimento**, **Aguardando** e **Finalizados**.

## Os avisos do teste                              

| Aviso | O que fazer |
|---|---|
| *"Preencha endpoint, bucket, chave e segredo da origem."* | Preencha os quatro campos, clique em **Salvar** e teste de novo. |
| *"A origem recusou a chave. Confira a chave, o segredo e o bucket."* | Confira a chave, o segredo e o bucket e se a chave tem acesso de leitura ao bucket. |
| *"Arquivo não encontrado na origem."* | Confira o bucket e se a exportação está nele. |
| *"Arquivo da origem em formato inválido."* | Confira se o bucket tem a exportação da plataforma antiga como ela foi gerada. |
| *"A lista de atendimentos da origem está vazia."* | A exportação ainda não tem atendimentos listados. Confira a exportação e teste de novo. |

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Preciso de uma chave com permissão de escrita para importar atendimentos?** Não. A tela pede uma chave somente leitura, e, nas palavras dela, *"nada é alterado na origem"*.
>
> **A chave e o segredo da Origem ficam visíveis depois de salvos?** Não. A tela mostra só os quatro últimos caracteres da chave e avisa que o segredo está guardado. Nas palavras da tela, o segredo *"nunca volta para a tela"*.
>
> **Salvei a Origem só com o nome. Está certo?** Está: o **Salvar** aceita a **Origem** só com o **Nome da importação**. Antes do **Testar acesso**, preencha o endpoint, o bucket, a chave e o segredo e salve de novo.
