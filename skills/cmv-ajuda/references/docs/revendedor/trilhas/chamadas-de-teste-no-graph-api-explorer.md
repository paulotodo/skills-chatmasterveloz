# Chamadas de Teste no Graph API Explorer

- **Fonte:** https://revendedor.chatmasterveloz.com/docs/chamadas-de-teste-no-graph-api-explorer
- **Categoria:** Trilhas
- **Menu:** Meta › Chamadas de Teste no Graph API Explorer

---

🧩 Para pedir o **acesso avançado** de uma permissão na **Análise do app**, a Meta exige antes uma **chamada de teste**: pelo menos uma chamada à API dela, com sucesso, usando aquela permissão. Enquanto a Meta não registra essa chamada, o botão **Solicitar acesso avançado** da permissão fica bloqueado.

O caminho mais curto é o **Graph API Explorer**, a ferramenta da Meta que envia uma chamada pelo navegador, com o token do seu aplicativo. Este guia mostra como gerar o token de cada canal e qual chamada fazer para cada permissão que a plataforma usa.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Abra o **Graph API Explorer** e escolha o seu aplicativo.
>
> ➡️ Para o Facebook e o WhatsApp, gere um token de usuário com as permissões do canal.
>
> ➡️ Para o Instagram, gere o token no painel do aplicativo e troque o host do Explorer para `graph.instagram.com`.
>
> ➡️ Faça uma chamada com sucesso para cada permissão.
>
> ➡️ Espere até 2 dias e peça o acesso avançado na **Análise do app**.

## Como a Meta libera uma permissão

◽ **Acesso padrão:** a permissão funciona só com as contas e os ativos de quem tem função no aplicativo — administrador, desenvolvedor ou testador. É o que basta para as chamadas de teste.

◽ **Acesso avançado:** a permissão funciona com as contas dos seus clientes. Exige a **Análise do app** aprovada e o portfólio empresarial verificado.

◽ **Chamada de teste:** vale a chamada com sucesso feita com um token do **mesmo aplicativo** que vai para a análise, nos 30 dias antes do envio. A Meta leva até 2 dias para registrá-la.

◽ **Dois hosts:** o Facebook e o WhatsApp usam o host `graph.facebook.com`, com token do Facebook, que começa com `EAA`. O Instagram da plataforma usa o **Login do Instagram**: permissões `instagram_business_*`, host `graph.instagram.com` e token do Instagram, que começa com `IGAA`, sem precisar de Página do Facebook.

⚠️ Um aplicativo usa um login do Instagram ou o outro, nunca os dois. Peça só as permissões `instagram_business_*`: as `instagram_*` sem o `business` são do Instagram pelo Facebook Login, que a plataforma não usa.

## Antes de começar

◽ Função de **administrador** ou **desenvolvedor** no aplicativo.

◽ Uma **Página do Facebook**, uma conta **profissional do Instagram** e uma **conta do WhatsApp Business (WABA)** em que você tenha acesso. As do seu próprio portfólio servem.

◽ Para as chamadas que enviam mensagem, uma segunda conta do Facebook e outra do Instagram, com função no aplicativo, que mandem antes uma mensagem para a sua Página e para o seu perfil.

## Token do Facebook e do WhatsApp

Todas as chamadas desta parte vão no host `graph.facebook.com`.

➡️ Abra o [**Graph API Explorer**](https://developers.facebook.com/tools/explorer) com a mesma conta do Facebook que administra o aplicativo.

➡️ Em **Meta App**, escolha o seu aplicativo — o mesmo que vai para a análise. A chamada só conta para o aplicativo dono do token.

➡️ Em **Permissions**, adicione as permissões do canal que você vai testar e clique em **Generate Access Token**.

➡️ Na janela de login da Meta, clique em **Editar configurações** e marque a Página e a conta do WhatsApp Business que vai usar. O Explorer recebe o token de usuário, que começa com `EAA`.

➡️ Confira o token com `GET debug_token?input_token={TOKEN}`, com o próprio token no lugar de `{TOKEN}`. Em `granular_scopes`, cada permissão lista em `target_ids` os IDs dos ativos liberados: é ali que aparece o `{WABA_ID}`.

➡️ Pegue o ID da Página com `GET me/accounts?fields=id,name`, com o token de usuário. Para as chamadas com **token da Página**, troque, no seletor de token do Explorer, o token de usuário pelo da Página.

## Token do Instagram

➡️ No painel do aplicativo, abra o menu **Funções do app  ›  Funções** e adicione a conta do Instagram como **Testador do Instagram**.

➡️ A conta aceita o convite pelo navegador, em [instagram.com/accounts/manage_access](https://www.instagram.com/accounts/manage_access/), aba **Convites de testador**. No aplicativo do Instagram o convite não aparece; no celular, se as abas não aparecerem, ative a versão para computador do navegador.

➡️ Em **Casos de uso**, no caso de uso de mensagens e conteúdo do Instagram, clique em **Personalizar**, abra **Permissões** e confira que as permissões estão adicionadas. Faça isso **antes** de gerar o token.

➡️ No menu **Configuração da API com login empresarial no Instagram**, na seção **Gerar tokens de acesso**, clique em **Adicionar conta**, entre com a conta testadora e clique em **Gerar token**. O token começa com `IGAA`.

➡️ No Explorer, cole o token no campo do token de acesso e troque o host da consulta de `graph.facebook.com` para `graph.instagram.com`.

➡️ Confira a conta com `GET me?fields=user_id,username`. O `user_id` é o `{IG_ID}` das próximas chamadas.

⚠️ O token `IGAA` só funciona no host `graph.instagram.com`, e o token `EAA` só no `graph.facebook.com`.

## Chamada de teste de cada permissão

Nas chamadas `POST`, troque o método no Explorer e adicione cada campo como parâmetro. Os IDs entre chaves — `{PAGE_ID}`, `{IG_ID}`, `{WABA_ID}` — vêm das chamadas de preparo acima.

⚠️ As chamadas marcadas com ⚠️ agem na conta de verdade: enviam mensagem, publicam post ou respondem comentário. Use contas suas.

### WhatsApp: host `graph.facebook.com`, token de usuário

**`public_profile`** — `GET me?fields=id,name`, a consulta que o Explorer já abre. Devolve o seu ID e o seu nome.

**`whatsapp_business_management`** — `GET {WABA_ID}/message_templates?fields=name,status`. Devolve os templates da conta. A chamada `GET {WABA_ID}/phone_numbers`, que usa a mesma permissão, devolve o `{PHONE_NUMBER_ID}` de cada número.

**`whatsapp_business_messaging`** ⚠️ — `POST {PHONE_NUMBER_ID}/messages`, com os parâmetros abaixo. Envia o template `hello_world` de verdade: mande para o seu próprio número. Devolve o `id` da mensagem em `messages`.  
- `messaging_product` = `whatsapp`
- `to` = o número de destino, com DDI e DDD, só dígitos
- `type` = `template`
- `template` = `{"name":"hello_world","language":{"code":"en_US"}}`

Se a conta não tiver o template `hello_world`, use qualquer template aprovado dela, com o nome e o idioma dele.

### Facebook (Messenger): host `graph.facebook.com`

**`pages_show_list`** — `GET me/accounts?fields=id,name`, com o **token de usuário**. Devolve as suas Páginas; o `id` é o `{PAGE_ID}`.

**`business_management`** — `GET me/businesses`, com o **token de usuário**. Devolve os seus portfólios empresariais.

**`pages_read_engagement`** — `GET {PAGE_ID}?fields=name,followers_count`, com o **token da Página**. Devolve o nome e o número de seguidores da Página.

**`pages_manage_metadata`** — `POST {PAGE_ID}/subscribed_apps`, com o parâmetro `subscribed_fields` = `messages` e o **token da Página**. Devolve `success: true`: a Página passa a avisar o seu aplicativo das mensagens novas. Nada é publicado nem enviado.

**`pages_messaging`** ⚠️ — `POST {PAGE_ID}/messages`, com o **token da Página** e os parâmetros abaixo. Envia uma mensagem de verdade e só funciona com conversa aberta nas últimas 24 horas. O `{PSID}` de quem mandou a mensagem para a Página aparece em `GET {PAGE_ID}/conversations?fields=participants`.  
- `recipient` = `{"id":"{PSID}"}`
- `messaging_type` = `RESPONSE`
- `message` = `{"text":"Teste"}`

### Instagram: host `graph.instagram.com`, token `IGAA`

**`instagram_business_basic`** — `GET me?fields=user_id,username`. Devolve o `user_id`, que é o `{IG_ID}`, e o nome de usuário.

**`instagram_business_manage_messages`** ⚠️ — `POST {IG_ID}/messages`, com os parâmetros abaixo. Envia uma mensagem de verdade e só funciona com conversa aberta nas últimas 24 horas. O `{IGSID}` de quem mandou a mensagem no Direct aparece em `GET me/conversations?platform=instagram&fields=participants`.  
- `recipient` = `{"id":"{IGSID}"}`
- `message` = `{"text":"Teste"}`

**`instagram_business_manage_comments`** — `GET {MEDIA_ID}/comments?fields=id,text,username,timestamp`. O `{MEDIA_ID}` de um post aparece em `GET me/media?fields=id,caption`. Devolve os comentários do post; se o campo `username` não vier, o token está sem essa permissão. Para testar a resposta ⚠️, `POST {COMMENT_ID}/replies` com o parâmetro `message` = `Obrigado` publica a resposta embaixo do comentário, à vista de todos.

**`instagram_business_content_publish`** — sem publicar nada: `GET {IG_ID}/content_publishing_limit?fields=quota_usage,config`, que devolve o uso da cota de publicações da conta. Se o pedido continuar bloqueado depois do prazo, faça o teste completo ⚠️, que publica de verdade:

➡️ `POST {IG_ID}/media`, com `image_url` = o endereço público de uma imagem JPG e `caption` = `Teste`. Devolve o `id` do contêiner, o `{ID_DO_CONTAINER}`.

➡️ `POST {IG_ID}/media_publish`, com `creation_id` = `{ID_DO_CONTAINER}`. O post aparece no perfil.

**`instagram_business_manage_insights`** — `GET {IG_ID}/insights?metric=reach&period=day`, para a conta, ou `GET {MEDIA_ID}/insights?metric=reach,likes,comments`, para um post. Valores zerados num post novo são normais.

### Human Agent

O **Human Agent** é um recurso, não uma permissão, e o pedido dele **não espera chamada de teste**. Ele depende da permissão de mensagens do canal — `pages_messaging` ou `instagram_business_manage_messages` —, que vai no mesmo pedido.

Antes da aprovação, a Meta recusa toda mensagem enviada com a tag `HUMAN_AGENT` e responde *"To use 'Human Agent', your use of this endpoint must be reviewed and approved"*. A recusa é esperada e pode aparecer no vídeo da análise.

### Fora deste guia

`ads_read`, `ads_management`, `pages_manage_ads`, `leads_retrieval`, `catalog_management` e `whatsapp_business_manage_events` cuidam de anúncios, Lead Ads, catálogo e eventos de conversão, e não entram nas permissões que a plataforma usa.

## Depois das chamadas

➡️ Espere até 2 dias e volte ao menu **Análise do app  ›  Permissões e recursos**: o botão **Solicitar acesso avançado** de cada permissão testada fica liberado.

➡️ Limpe o que o teste criou: o post de teste se apaga pelo aplicativo do Instagram, e cada resposta de comentário com `DELETE {COMMENT_ID}`, no mesmo host e com o mesmo token que a criou.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **A chamada de teste precisa ser feita pelo Graph API Explorer?** Não. Vale qualquer chamada com sucesso feita com um token do aplicativo que vai para a análise; o Explorer é só o caminho mais curto.
>
> **As chamadas de teste mexem na conta de verdade?** As de leitura (`GET`) não mudam nada. As marcadas com ⚠️ enviam mensagem, publicam post ou respondem comentário de verdade — por isso, use contas suas.
>
> **Não tenho Página do Facebook para testar. Posso usar a de um cliente?** Pode. O cliente compartilha a Página com o seu portfólio nas definições do portfólio dele, no menu **Usuários  ›  Parceiros**; depois, no seu portfólio, no menu **Contas  ›  Páginas**, em **Atribuir pessoas**, você atribui a Página a você. No Instagram, é a conta do cliente que aceita o convite de **Testador do Instagram**.
>
> **A janela de 7 dias da conversa que vem de anúncio é o Human Agent?** Não. A conversa que começa por um anúncio de clique para o Messenger ou para o Direct ganha da Meta uma janela de até 7 dias. O **Human Agent** deixa o atendente responder à mão, sem conteúdo promocional, até 7 dias depois da última mensagem do cliente, e só depois de aprovado.

> **[ERROS]**
>
> #### Erros Comuns
>
> **A Página não aparece no `me/accounts`:** a lista volta sem a Página que você quer usar. **Solução:** gere o token de novo e, na janela de login, clique em **Editar configurações** para marcar a Página. Se a Página é de outro portfólio, confira se ela foi atribuída a você.
>
> **O `me/media` do Instagram volta vazio:** a conta não tem posts. **Solução:** publique um post de teste, de preferência pelo teste completo do `instagram_business_content_publish`.
>
> **O post não tem comentário para testar:** o `{MEDIA_ID}/comments` volta vazio. **Solução:** comente o post com outra conta do Instagram e chame de novo.
>
> **Insufficient developer role ao gerar o token do Instagram:** a Meta recusa gerar o token. **Solução:** a conta ainda não é **Testador do Instagram** do aplicativo ou não aceitou o convite.
>
> **O botão Solicitar acesso avançado continua bloqueado:** a chamada foi feita e o pedido não libera. **Solução:** espere até 2 dias depois da chamada e confira se ela foi feita com um token do mesmo aplicativo, nos últimos 30 dias.
>
> **Erro de código 200 na conta do WhatsApp de um cliente:** a plataforma não acessa a conta do WhatsApp Business de outra empresa. **Solução:** é a falta do acesso avançado do `whatsapp_business_management`; o erro some com a aprovação.
