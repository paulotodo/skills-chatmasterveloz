# Chamadas de Teste no Graph API Explorer

- **Fonte:** https://revendedor.chatmasterveloz.com/docs/chamadas-de-teste-no-graph-api-explorer
- **Categoria:** Trilhas
- **Menu:** Meta › Chamadas de Teste no Graph API Explorer

---

🧩 Para pedir o **acesso avançado** de uma permissão na **Análise do app**, a Meta exige antes uma **chamada de teste**: pelo menos uma chamada à API dela, com sucesso, usando aquela permissão. Enquanto a Meta não registra essa chamada, o botão **Solicitar acesso avançado** da permissão fica bloqueado.

O caminho mais curto é o **Graph API Explorer** — com a Meta em português, **Explorador da Graph API** —, a ferramenta da Meta que faz a chamada pelo navegador, com o token do seu aplicativo. Este guia mostra como gerar o token de cada canal e traz, para cada permissão que a plataforma usa, a tabela das chamadas que dá para fazer no Explorer — ação, método e endpoint — e qual delas serve de chamada de teste.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Abra o **Graph API Explorer** e escolha o seu aplicativo em **App da Meta** (7).
>
> ➡️ Para o Facebook e o WhatsApp, gere um token de usuário com as permissões do canal.
>
> ➡️ Para o Instagram, gere o token no painel do aplicativo, cole em **Token de acesso** (5) e troque o host (2) para `graph.instagram.com`.
>
> ➡️ Em cada permissão, faça a chamada de teste indicada antes da tabela dela.
>
> ➡️ Espere até 2 dias e peça o acesso avançado na **Análise do app**.

#### ![O Explorador da Graph API com nove pontos numerados: método, host, consulta e Enviar na barra de cima; Token de acesso, Generate Access Token, App da Meta, Usuário ou Página e Permissões no painel da direita](https://revendedor.chatmasterveloz.com/docs-imagem/ed-6b0f121e4573c.png)

Os números entre parênteses nos passos deste guia — (1), (2) e assim por diante — são os pontos marcados na imagem do Explorer, com a Meta em português.

## Token do Facebook e do WhatsApp

Todas as chamadas desta parte vão no host `graph.facebook.com`.

➡️ Abra o **[Graph API Explorer](https://developers.facebook.com/tools/explorer)** com a mesma conta do Facebook que administra o aplicativo.

➡️ Em **App da Meta** (7), escolha o seu aplicativo — o mesmo que vai para a análise. A chamada só conta para o aplicativo dono do token.

➡️ Na aba **Permissions**, em **Adicionar uma permissão** (9), adicione as permissões do canal que você vai testar e clique em **Generate Access Token** (6).

➡️ Na janela de login da Meta, clique em **Editar configurações** e marque a Página e a conta do WhatsApp Business que vai usar. O Explorer recebe o token de usuário, que começa com `EAA`.

➡️ Confira o token com `GET debug_token?input_token={TOKEN}`, com o próprio token no lugar de `{TOKEN}`. Em `granular_scopes`, cada permissão lista em `target_ids` os IDs dos ativos liberados: é ali que aparece o `{WABA_ID}`.

➡️ Pegue o ID da Página com `GET me/accounts?fields=id,name`, com o token de usuário. Para as chamadas com **token da Página**, troque, em **Usuário ou Página** (8), o **Token do usuário** pela sua Página.

## Token do Instagram

➡️ No painel do aplicativo, abra o menu **Funções do app  ›  Funções** e adicione a conta do Instagram como **Testador do Instagram**.

➡️ A conta aceita o convite pelo navegador, em [instagram.com/accounts/manage_access](https://www.instagram.com/accounts/manage_access/), aba **Convites de testador**. No aplicativo do Instagram o convite não aparece; no celular, se as abas não aparecerem, ative a versão para computador do navegador.

➡️ Em **Casos de uso**, no caso de uso de mensagens e conteúdo do Instagram, clique em **Personalizar**, abra **Permissões** e confira que as permissões estão adicionadas. Faça isso **antes** de gerar o token.

➡️ No menu **Configuração da API com login empresarial no Instagram**, na seção **Gerar tokens de acesso**, clique em **Adicionar conta**, entre com a conta testadora e clique em **Gerar token**. O token começa com `IGAA`.

➡️ No Explorer, cole o token em **Token de acesso** (5) e troque o host (2) de `graph.facebook.com` para `graph.instagram.com`.

➡️ Confira a conta com `GET me?fields=user_id,username`. O `user_id` é o `{IG_ID}` das próximas chamadas.

⚠️ O token `IGAA` só funciona no host `graph.instagram.com`, e o token `EAA` só no `graph.facebook.com`.

## Como fazer uma chamada no Explorer

➡️ No seletor do método (1), escolha o método da tabela: `GET`, `POST` ou `DELETE`.

➡️ No campo da consulta (3), cole o endpoint da tabela no lugar do que está lá e troque cada ID entre chaves pelo seu.

➡️ Parâmetro simples vai no próprio endpoint, depois do `?`, como em `{COMMENT_ID}/replies?message=Obrigado`. Parâmetro com JSON — `recipient`, `message`, `template`, `text` — vai como parâmetro do `POST`: o nome de um lado, o valor do outro. Os parâmetros de cada chamada vêm logo depois da tabela dela.

➡️ Clique em **Enviar** (4). A resposta com um `id`, com uma lista em `data` ou com `success: true` é a chamada com sucesso.

⚠️ As linhas marcadas com ⚠️ agem na conta de verdade: enviam mensagem, publicam post, respondem, ocultam ou excluem comentário. Use contas suas.

📌 **Dica:** para liberar o pedido, basta uma chamada com sucesso por permissão. As outras linhas de cada tabela servem para usar a permissão de verdade ou para mostrar o uso dela no vídeo da análise.

## WhatsApp

As permissões do WhatsApp usam o host `graph.facebook.com` e o token de usuário, que começa com `EAA`. O `{WABA_ID}` vem do `debug_token`, e o `{PHONE_NUMBER_ID}`, da lista de números da conta do WhatsApp Business.

### public_profile

A permissão `public_profile` lê o seu próprio perfil do Facebook. A chamada de teste é **Identificar você**, a consulta que o Explorer já abre preenchida.                     

| Ação | Método | Endpoint |
|---|---|---|
| Identificar você | GET | `me?fields=id,name` |
| Ver as permissões do token | GET | `me/permissions` |

### whatsapp_business_management

A permissão `whatsapp_business_management` lê e administra a conta do WhatsApp Business: números, templates e a inscrição do aplicativo nos avisos da conta. A chamada de teste mais segura é **Listar templates**, que só lê.                                              

| Ação | Método | Endpoint |
|---|---|---|
| Ver a conta | GET | `{WABA_ID}?fields=id,name,currency,timezone_id` |
| Listar números | GET | `{WABA_ID}/phone_numbers?fields=id,display_phone_number,verified_name,quality_rating` |
| Listar templates | GET | `{WABA_ID}/message_templates?fields=name,status,category,language` |
| Criar template ⚠️ | POST | `{WABA_ID}/message_templates` |
| Excluir template ⚠️ | DELETE | `{WABA_ID}/message_templates?name={NOME_DO_TEMPLATE}` |
| Ver os aplicativos inscritos | GET | `{WABA_ID}/subscribed_apps` |
| Inscrever o aplicativo nos avisos | POST | `{WABA_ID}/subscribed_apps` |

O `id` de cada número no **Listar números** é o `{PHONE_NUMBER_ID}`. O **Criar template** leva os parâmetros abaixo, e o template novo vai para a aprovação da Meta:  
- `name` = `teste_chamada`, só letras minúsculas, números e sublinhado
- `category` = `UTILITY`
- `language` = `pt_BR`
- `components` = `[{"type":"BODY","text":"Esta é uma mensagem de teste."}]`

### whatsapp_business_messaging

A permissão `whatsapp_business_messaging` envia mensagens pelo número da conta do WhatsApp Business. Toda linha desta tabela envia de verdade: a chamada de teste é **Enviar template** para o seu próprio número.                          

| Ação | Método | Endpoint |
|---|---|---|
| Enviar template ⚠️ | POST | `{PHONE_NUMBER_ID}/messages` |
| Enviar texto ⚠️ | POST | `{PHONE_NUMBER_ID}/messages` |
| Enviar imagem por link ⚠️ | POST | `{PHONE_NUMBER_ID}/messages` |

As três chamadas usam o mesmo endpoint e mudam só os parâmetros. Em todas, `messaging_product` = `whatsapp` e `to` = o número de destino, com DDI e DDD, só dígitos.  
- **Enviar template:** `type` = `template` e `template` = `{"name":"hello_world","language":{"code":"en_US"}}`. Se a conta não tiver o `hello_world`, use qualquer template aprovado dela, com o nome e o idioma dele.
- **Enviar texto:** `type` = `text` e `text` = `{"body":"Teste"}`.
- **Enviar imagem por link:** `type` = `image` e `image` = `{"link":"{URL_DA_IMAGEM}"}`, com o endereço público de uma imagem JPG ou PNG.

O texto e a imagem só são aceitos nas 24 horas depois da última mensagem do destino: mande antes uma mensagem do seu celular para o número. A resposta traz o `id` da mensagem em `messages`.

## Facebook (Messenger)

As permissões do Facebook usam o host `graph.facebook.com`. Umas pedem o **token de usuário**, outras o **token da Página**, e o texto antes de cada tabela diz qual. O `{PAGE_ID}` vem do **Listar suas Páginas**.

### pages_show_list

A permissão `pages_show_list` lista as Páginas que você administra, com o **token de usuário**. A chamada de teste é **Listar suas Páginas**.                     

| Ação | Método | Endpoint |
|---|---|---|
| Listar suas Páginas | GET | `me/accounts?fields=id,name,category` |
| Ver o que você pode fazer em cada Página | GET | `me/accounts?fields=name,tasks` |

O `id` de cada Página é o `{PAGE_ID}`. Para as permissões seguintes que pedem o token da Página, troque o **Token do usuário** pela sua Página em **Usuário ou Página** (8).

### business_management

A permissão `business_management` lê os seus portfólios empresariais e o que há neles, com o **token de usuário**. A chamada de teste é **Listar portfólios**.                               

| Ação | Método | Endpoint |
|---|---|---|
| Listar portfólios | GET | `me/businesses?fields=id,name` |
| Páginas do portfólio | GET | `{BUSINESS_ID}/owned_pages?fields=id,name` |
| Contas do WhatsApp do portfólio | GET | `{BUSINESS_ID}/owned_whatsapp_business_accounts?fields=id,name` |
| Contas do WhatsApp compartilhadas pelos clientes | GET | `{BUSINESS_ID}/client_whatsapp_business_accounts?fields=id,name` |

O `id` de cada portfólio no **Listar portfólios** é o `{BUSINESS_ID}`.

### pages_read_engagement

A permissão `pages_read_engagement` lê os dados e os posts da Página, com o **token da Página**. A chamada de teste é **Ver os dados da Página**.                     

| Ação | Método | Endpoint |
|---|---|---|
| Ver os dados da Página | GET | `{PAGE_ID}?fields=name,about,followers_count,fan_count` |
| Listar os posts da Página | GET | `{PAGE_ID}/posts?fields=id,message,created_time` |

### pages_manage_metadata

A permissão `pages_manage_metadata` cuida da inscrição do aplicativo nos avisos da Página — é por esses avisos que o aplicativo fica sabendo das mensagens novas. Ela usa o **token da Página**, e a chamada de teste é **Ver os avisos inscritos**, que só lê.                     

| Ação | Método | Endpoint |
|---|---|---|
| Ver os avisos inscritos | GET | `{PAGE_ID}/subscribed_apps` |
| Inscrever o aplicativo nos avisos | POST | `{PAGE_ID}/subscribed_apps?subscribed_fields=messages` |

⚠️ Se a Página já está ligada a uma conexão da plataforma por este aplicativo, rode antes o **Ver os avisos inscritos** e, no `POST`, repita em `subscribed_fields` todos os campos que ele devolveu para o seu aplicativo, separados por vírgula. Nunca faça `DELETE` nesse endpoint: o aplicativo deixa de receber os avisos da Página.

### pages_messaging

A permissão `pages_messaging` lê as conversas do Messenger da Página e responde, com o **token da Página**. A chamada de teste é **Responder**, que envia de verdade: mande antes uma mensagem para a Página de outra conta do Facebook, com função no aplicativo, e responda em até 24 horas.                                              

| Ação | Método | Endpoint |
|---|---|---|
| Listar conversas | GET | `{PAGE_ID}/conversations?fields=participants,updated_time` |
| Listar as mensagens de uma conversa | GET | `{CONVERSATION_ID}?fields=messages` |
| Ler uma mensagem | GET | `{MESSAGE_ID}?fields=id,created_time,from,to,message` |
| Ver o perfil de quem escreveu | GET | `{PSID}?fields=first_name,last_name,profile_pic` |
| Responder ⚠️ | POST | `{PAGE_ID}/messages` |
| Mostrar "digitando" ⚠️ | POST | `{PAGE_ID}/messages` |
| Marcar como vista ⚠️ | POST | `{PAGE_ID}/messages` |

O `{CONVERSATION_ID}` é o `id` de cada conversa, e o `{PSID}` de quem escreveu para a Página aparece em `participants`. Os parâmetros dos envios:  
- **Responder:** `recipient` = `{"id":"{PSID}"}`, `messaging_type` = `RESPONSE` e `message` = `{"text":"Teste"}`.
- **Mostrar "digitando":** `recipient` = `{"id":"{PSID}"}` e `sender_action` = `typing_on`.
- **Marcar como vista:** `recipient` = `{"id":"{PSID}"}` e `sender_action` = `mark_seen`.

## Instagram

As permissões do Instagram usam o host `graph.instagram.com` e o token do Instagram, que começa com `IGAA`. O `{IG_ID}` é o `user_id` da conta, e no lugar dele também vale `me`.

### instagram_business_basic

A permissão `instagram_business_basic` lê o perfil e os posts da conta, e todas as outras permissões do Instagram pedem ela junto. A chamada de teste é **Identificar a conta**.                               

| Ação | Método | Endpoint |
|---|---|---|
| Identificar a conta | GET | `me?fields=user_id,username` |
| Ver o perfil completo | GET | `me?fields=user_id,username,name,account_type,profile_picture_url,followers_count,media_count` |
| Listar posts | GET | `me/media?fields=id,caption,media_type,permalink,timestamp` |
| Ver um post | GET | `{MEDIA_ID}?fields=id,caption,like_count,comments_count,permalink` |

O `id` de cada post no **Listar posts** é o `{MEDIA_ID}`.

### instagram_business_manage_comments

A permissão `instagram_business_manage_comments` lê, responde, oculta e exclui os comentários dos posts da conta do Instagram. A chamada de teste mais segura é **Listar comentários**, que só lê; se o campo `username` não vier na resposta, o token está sem essa permissão.                                                                  

| Ação | Método | Endpoint |
|---|---|---|
| Identificar a conta | GET | `me?fields=user_id,username` |
| Listar posts | GET | `{IG_ID}/media?fields=id,caption,comments_count,timestamp` |
| Listar comentários | GET | `{MEDIA_ID}/comments?fields=id,text,username,timestamp,replies{id,text,username}` |
| Listar as respostas de um comentário | GET | `{COMMENT_ID}/replies?fields=id,text,username,timestamp` |
| Responder ⚠️ | POST | `{COMMENT_ID}/replies?message=Obrigado` |
| Ocultar ou mostrar ⚠️ | POST | `{COMMENT_ID}?hide=true` (ou `false`) |
| Excluir ⚠️ | DELETE | `{COMMENT_ID}` |
| Desativar os comentários do post ⚠️ | POST | `{MEDIA_ID}?comment_enabled=false` |
| Responder no Direct quem comentou ⚠️ | POST | `{IG_ID}/messages` |
| Ver os avisos inscritos | GET | `me/subscribed_apps` |
| Inscrever nos avisos de comentário | POST | `me/subscribed_apps?subscribed_fields=comments` |

O `id` de cada comentário é o `{COMMENT_ID}`. A resposta do **Responder** aparece embaixo do comentário, à vista de todos, e `comment_enabled=true` liga de novo os comentários do post.

O **Responder no Direct quem comentou** é a resposta privada a um comentário, com os parâmetros `recipient` = `{"comment_id":"{COMMENT_ID}"}` e `message` = `{"text":"Teste"}`. Vale uma resposta privada por comentário, até 7 dias depois dele.

⚠️ Se a conta do Instagram já está ligada a uma conexão da plataforma por este aplicativo, rode antes o **Ver os avisos inscritos** e, no `POST`, repita em `subscribed_fields` todos os campos que ele devolveu — como `messages` —, mais o `comments`. Nunca faça `DELETE` nesse endpoint: o aplicativo deixa de receber os avisos da conta.

### instagram_business_manage_messages

A permissão `instagram_business_manage_messages` lê as conversas do Direct da conta do Instagram e responde. A chamada de teste é **Responder**, que envia de verdade: mande antes uma mensagem para o perfil de outra conta do Instagram, com função no aplicativo, e responda em até 24 horas.                                                   

| Ação | Método | Endpoint |
|---|---|---|
| Listar conversas | GET | `me/conversations?platform=instagram&fields=participants,updated_time` |
| Listar as mensagens de uma conversa | GET | `{CONVERSATION_ID}?fields=messages` |
| Ler uma mensagem | GET | `{MESSAGE_ID}?fields=id,created_time,from,to,message` |
| Ver o perfil de quem escreveu | GET | `{IGSID}?fields=name,username,profile_pic,follower_count,is_user_follow_business` |
| Responder ⚠️ | POST | `{IG_ID}/messages` |
| Mostrar "digitando" ⚠️ | POST | `{IG_ID}/messages` |
| Marcar como vista ⚠️ | POST | `{IG_ID}/messages` |
| Inscrever nos avisos de mensagem | POST | `me/subscribed_apps?subscribed_fields=messages` |

O `{CONVERSATION_ID}` é o `id` de cada conversa, e o `{IGSID}` de quem escreveu no Direct aparece em `participants` e no `from` de cada mensagem. Só as 20 mensagens mais recentes de cada conversa trazem o conteúdo. Os parâmetros dos envios:  
- **Responder:** `recipient` = `{"id":"{IGSID}"}` e `message` = `{"text":"Teste"}`.
- **Mostrar "digitando":** `recipient` = `{"id":"{IGSID}"}` e `sender_action` = `typing_on`.
- **Marcar como vista:** `recipient` = `{"id":"{IGSID}"}` e `sender_action` = `mark_seen`.

⚠️ No **Inscrever nos avisos de mensagem** vale o mesmo cuidado dos avisos de comentário: em conta já ligada a uma conexão da plataforma por este aplicativo, repita no `POST` todos os campos que o `GET me/subscribed_apps` devolver, e nunca faça `DELETE` nesse endpoint.

### instagram_business_content_publish

A permissão `instagram_business_content_publish` publica no perfil do Instagram em duas etapas: cria um contêiner com a mídia e depois publica o contêiner. Criar o contêiner não publica nada. A chamada de teste mais segura é **Ver a cota de publicação**; se o pedido continuar bloqueado depois de 2 dias, faça **Criar contêiner de imagem** e **Publicar**, que publica de verdade.                                         

| Ação | Método | Endpoint |
|---|---|---|
| Ver a cota de publicação | GET | `{IG_ID}/content_publishing_limit?fields=quota_usage,config` |
| Criar contêiner de imagem | POST | `{IG_ID}/media?image_url={URL_DA_IMAGEM}&caption=Teste` |
| Criar contêiner de Reels | POST | `{IG_ID}/media?media_type=REELS&video_url={URL_DO_VIDEO}&caption=Teste` |
| Criar contêiner de story | POST | `{IG_ID}/media?media_type=STORIES&image_url={URL_DA_IMAGEM}` |
| Ver se o contêiner está pronto | GET | `{ID_DO_CONTAINER}?fields=status_code` |
| Publicar ⚠️ | POST | `{IG_ID}/media_publish?creation_id={ID_DO_CONTAINER}` |

O `id` devolvido na criação é o `{ID_DO_CONTAINER}`, e ele só pode ser publicado quando o `status_code` é `FINISHED` — o vídeo demora mais para ficar pronto. A imagem tem que ser JPG, num endereço público. Se o endereço tiver `?` ou `&`, passe o `image_url` como parâmetro do `POST`, não no endpoint.

### instagram_business_manage_insights

A permissão `instagram_business_manage_insights` lê as métricas da conta do Instagram e dos posts. A chamada de teste é **Alcance da conta**. Lista vazia numa conta nova é normal: a Meta devolve vazio quando ainda não há dado, e algumas métricas só existem em conta com 100 seguidores ou mais.                               

| Ação | Método | Endpoint |
|---|---|---|
| Alcance da conta | GET | `{IG_ID}/insights?metric=reach&period=day` |
| Interações da conta | GET | `{IG_ID}/insights?metric=accounts_engaged,likes,comments,saves,shares&period=day&metric_type=total_value` |
| Seguidores por cidade | GET | `{IG_ID}/insights?metric=follower_demographics&period=lifetime&timeframe=this_month&breakdown=city&metric_type=total_value` |
| Métricas de um post | GET | `{MEDIA_ID}/insights?metric=reach,likes,comments,saved,shares` |

A métrica `impressions` não existe mais: a Meta a desligou em 2025, e a chamada que pede `impressions` volta com erro.

## Human Agent

O **Human Agent** é um recurso, não uma permissão, e o pedido dele **não espera chamada de teste**. Ele depende da permissão de mensagens do canal — `pages_messaging` ou `instagram_business_manage_messages` —, que vai no mesmo pedido.                     

| Ação | Método | Endpoint |
|---|---|---|
| Responder com a tag Human Agent no Messenger ⚠️ | POST | `{PAGE_ID}/messages` |
| Responder com a tag Human Agent no Instagram ⚠️ | POST | `{IG_ID}/messages` |

Os parâmetros são os do **Responder** do canal, com `messaging_type` = `MESSAGE_TAG` e `tag` = `HUMAN_AGENT`. Antes da aprovação, a Meta recusa toda mensagem enviada com a tag `HUMAN_AGENT` e responde *"To use 'Human Agent', your use of this endpoint must be reviewed and approved"*. A recusa é esperada e pode aparecer no vídeo da análise.

## Fora deste guia

`ads_read`, `ads_management`, `pages_manage_ads`, `leads_retrieval`, `catalog_management` e `whatsapp_business_manage_events` cuidam de anúncios, Lead Ads, catálogo e eventos de conversão, e não entram nas permissões que a plataforma usa.

## Depois das chamadas

➡️ Espere até 2 dias e volte ao menu **Análise do app  ›  Permissões e recursos**: o botão **Solicitar acesso avançado** de cada permissão testada fica liberado.

➡️ Desfaça o que o teste mudou: o post de teste se apaga pelo aplicativo do Instagram; a resposta de comentário, com `DELETE {COMMENT_ID}`; o comentário oculto volta com `hide=false`; os comentários do post voltam com `comment_enabled=true`; e o template de teste se apaga com o **Excluir template**.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **A chamada de teste precisa ser feita pelo Graph API Explorer?** Não. Vale qualquer chamada com sucesso feita com um token do aplicativo que vai para a análise; o Explorer é só o caminho mais curto.
>
> **Preciso fazer todas as chamadas da tabela de cada permissão?** Não. Para liberar o pedido de acesso avançado, basta uma chamada com sucesso por permissão, a indicada antes da tabela. As outras linhas servem para usar a permissão de verdade ou para mostrar o uso dela no vídeo da análise.
>
> **As chamadas de teste mexem na conta de verdade?** As de leitura (`GET`) não mudam nada. As marcadas com ⚠️ enviam mensagem, publicam post, respondem, ocultam ou excluem comentário de verdade — por isso, use contas suas.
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
> **A page access token is required to request this resource:** a chamada da Página foi feita com o token de usuário. **Solução:** troque, em **Usuário ou Página** (8), o **Token do usuário** pela sua Página e chame de novo.
>
> **Mensagem recusada por estar fora da janela permitida:** o envio volta com erro, mesmo com o token certo. **Solução:** mande uma mensagem nova da outra conta para a Página, para o perfil ou para o número, e responda em até 24 horas.
>
> **O `me/media` do Instagram volta vazio:** a conta não tem posts. **Solução:** publique um post de teste, de preferência pelo **Criar contêiner de imagem** e **Publicar** do `instagram_business_content_publish`.
>
> **O post não tem comentário para testar:** o `{MEDIA_ID}/comments` volta vazio. **Solução:** comente o post com outra conta do Instagram e chame de novo.
>
> **Insufficient developer role ao gerar o token do Instagram:** a Meta recusa gerar o token. **Solução:** a conta ainda não é **Testador do Instagram** do aplicativo ou não aceitou o convite.
>
> **O botão Solicitar acesso avançado continua bloqueado:** a chamada foi feita e o pedido não libera. **Solução:** espere até 2 dias depois da chamada e confira se ela foi feita com um token do mesmo aplicativo, nos últimos 30 dias.
>
> **Erro de código 200 na conta do WhatsApp de um cliente:** a plataforma não acessa a conta do WhatsApp Business de outra empresa. **Solução:** é a falta do acesso avançado do `whatsapp_business_management`; o erro some com a aprovação.
