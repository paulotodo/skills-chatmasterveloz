# Canais e e-mail em Plataforma

- **Fonte:** https://revendedor.chatmasterveloz.com/docs/canais-e-e-mail-em-plataforma
- **Categoria:** Recursos
- **Menu:** Configurações › Plataforma em Configurações › Canais e e-mail em Plataforma

---

🧩 O grupo **Canais e e-mail** guarda as chaves e versões dos canais que a plataforma conecta — o aplicativo da Meta, para a **API Oficial**, o **Instagram** e o **Facebook**, e a versão do WhatsApp não oficial — o serviço que envia os e-mails da plataforma e a liberação da agenda do Google para as empresas. Tudo aqui vale para todas as empresas da instância.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Plataforma**, grupo **Canais e e-mail**.
>
> ➡️ Cada campo grava assim que você muda o valor. Não há botão Salvar.

## ⚡ WABA

A seção **WABA** guarda as chaves do seu aplicativo na Meta — as que permitem instalar números de **API Oficial** e contas de **Instagram e Facebook** pela plataforma, em nome da sua empresa. No fim da seção ficam o prazo que cada envio pela **API Oficial** espera a Meta responder e os **Preços da API Oficial**.

➡️ Crie e aprove o aplicativo na Meta.

➡️ Preencha as chaves e escolha se novas conexões nascem com coexistência.

🔘 **APP ID:** o ID do aplicativo da Meta.

🔘 **CONFIG ID:** o ID da configuração de login do cadastro incorporado.

🔘 **SECRET:** a chave secreta do aplicativo.

🔘 **META IG APP ID (Instagram Login)** e **META IG APP SECRET (Instagram Login):** o ID e a chave secreta do aplicativo usado para o login do Instagram.

🔘 **FB_SDK:** a versão da API da Meta que a plataforma usa. Ex: formato `v25.0`.

🔘 **Habilitar COEX para novas conexões?:** com **Sim**, as conexões oficiais criadas a partir de então podem ser instaladas em modo de coexistência — o número continua funcionando no aplicativo do WhatsApp Business ao mesmo tempo.

🔘 **Prazo de resposta da Meta (segundos):** quanto tempo cada envio pela **API Oficial** espera a Meta responder antes do aviso de que ela não respondeu a tempo. Vai de 5 a 120 segundos e vale para todas as empresas.

⚠️ Estas chaves valem para todas as empresas: cada número oficial instalado pela plataforma entra na sua conta de provedor na Meta. Trocar o **SECRET** ou o **APP ID** com números já instalados exige reinstalar.

### Preços da API Oficial

Os **Preços da API Oficial**, no fim da seção **WABA**, são os valores que a plataforma usa para calcular o custo estimado no **Dashboard** de todas as empresas. Nas palavras da tela, *"Em branco, o custo não aparece (só as contagens)."*

Os quatro preços são em reais (**R$**), no formato *0,0000*. As mensagens grátis são um número inteiro.

🔘 **Por mensagem de conversa:** o preço de cada mensagem enviada pela **API Oficial** fora de template.

🔘 **Por template de utilidade:** o preço de cada template da categoria utilidade enviado.

🔘 **Por template de marketing:** o preço de cada template de marketing enviado. Nas palavras da tela, vale também para *"os de categoria desconhecida"*.

🔘 **Por template de autenticação:** o preço de cada template de autenticação enviado.

🔘 **Mensagens grátis por ciclo:** quantas mensagens de conversa não têm custo. Nas palavras da tela, *"Mensagens de conversa sem custo em cada ciclo de cada conexão (o dia de corte do limite de envio)."*

## ⚡ VERSÃO BAILEYS - FORÇADO

A seção **VERSÃO BAILEYS - FORÇADO** fixa a versão do protocolo usada pelas conexões de WhatsApp não oficial. Em branco, a plataforma escolhe sozinha — e é assim que ela deve ficar no dia a dia.

➡️ Preencha **Versão Forçada da Baileys** apenas quando uma versão específica for necessária para as conexões voltarem a funcionar. Depois, limpe.

🔘 **Versão Forçada da Baileys:** a versão a ser usada por todas as conexões Baileys (básica) da instância. Vazio é o normal.

⚠️ A Baileys foi descontinuada na plataforma, migre os clientes que a utilizam para a Pro.

## ⚡ SMTP API (RESEND)

A seção **SMTP API (RESEND)** define por onde a plataforma envia o e-mail com o código de recuperação de senha; os demais avisos por e-mail também são enviados por aqui.

➡️ Crie uma conta na **[Resend](https://resend.com)**, verifique o seu domínio e gere uma chave de API.

➡️ Cole a chave em **API RESEND** e informe o **Remetente de E-Mail**.

### Como preparar o Resend

Faça o cadastro em [resend.com/signup](https://resend.com/signup) usando como login o próprio endereço que será o remetente.

#### ➡️ Validar o domínio

🔘 No Resend, acesse **Domains** e clique em **+ Add Domain**.

🔘 Informe o domínio do e-mail e valide o DNS. Em provedores como a Cloudflare a validação é automática; nos demais, os registros são configurados um a um.

#### ➡️ Criar a chave de API

🔘 No Resend, acesse **Api Key** e clique em **+ Create Api Key**.

🔘 Dê um nome à chave — por exemplo, `Recuperar Senha Chat Master Veloz`.

🔘 Copie a chave: ela vai no campo **API RESEND** desta seção.

### Os campos, na ordem da tela

Por onde o usuário recebe o código (e-mail, WhatsApp ou os dois) se escolhe no **Modo de Recuperação de Senha**, no menu **Configurações  ›  Opções  ›  Integrações e segurança**, seção **Segurança**.

🔘 **API RESEND:** a chave de API gerada na Resend. Vale para a instância inteira.

🔘 **Remetente de E-Mail:** o endereço que aparece como remetente. Precisa ser de um domínio verificado na Resend; de outro domínio, o envio é recusado.

⚠️ Sem esta seção preenchida, a recuperação de senha por e-mail não funciona. Empresa que usa **Somente WhatsApp** em **Modo de Recuperação de Senha** não depende dela.

⚠️ Dois envios do **Dashboard** de cada empresa também usam o e-mail desta seção: o **Resumo automático**, que a empresa programa para receber os números do atendimento, e o **Aviso dos alertas**, que avisa quando um alerta do painel abre. Sem a seção preenchida, nenhum dos dois é enviado por e-mail — os outros canais, como o WhatsApp, seguem —, e a janela do resumo mostra o motivo: *o e-mail da plataforma não está configurado (Configurações da Plataforma)*.

## ⚡ Google Calendar (todas as empresas)

A seção **Google Calendar (todas as empresas)** libera a agenda do Google para todas as empresas de uma vez. Com ela preenchida, a empresa não cria nada no Google: só escolhe de quem é a agenda e conecta. Nas palavras da tela: *"Valem para todas as empresas: elas não veem nem preenchem estes campos, só conectam a agenda. A empresa que já tinha os seus continua com eles."*

➡️ No **Google Cloud Console**, ative a **Google Calendar API** e crie um **OAuth 2.0 Client ID** do tipo **Aplicativo da Web**.

➡️ Cadastre nele, como URL de redirecionamento autorizada, o endereço que a seção mostra.

➡️ Cole o **Client ID** e o **Client Secret** nos campos da seção.

🔘 **Client ID:** o ID do cliente OAuth criado no Google Cloud Console, no formato `000000000000-xxxxxxxx.apps.googleusercontent.com`.

🔘 **Client Secret:** a chave secreta do mesmo cliente OAuth. O campo esconde o valor.

🔘 **URL de redirecionamento:** a seção mostra o endereço logo abaixo de *"Cadastre esta URL de redirecionamento autorizada no Google Cloud Console, exatamente assim:"*. Ele termina em `/google/calendar/callback`; copie da tela, sem mudar nada.

🔘 **Situação:** a última linha da seção. Com um dos campos vazio, *"Desligado: preencha os dois campos para as empresas conectarem a agenda do Google."*; com os dois, *"Ligado: as empresas já podem conectar a agenda do Google."*

⚠️ Enquanto a seção **Google Calendar (todas as empresas)** está desligada, a empresa que não tem credencial própria lê, nas **Integrações** e no recurso das **Reservas**, que a agenda do Google ainda não foi liberada e que deve falar com o suporte.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Preenchi a seção WABA e o botão de adicionar WhatsApp Oficial não aparece nas conexões.** As chaves sozinhas não bastam. A empresa precisa ter **WABA WL** no plano, no menu **Configurações  ›  Planos**, e as conexões podem precisar de reinício.
>
> **Habilito COEX ou não?** Com coexistência, o cliente mantém o número no aplicativo do celular. Sem ela, o número passa a existir só na plataforma. É uma decisão comercial sua, e vale para as conexões novas a partir da mudança.
>
> **Os Preços da API Oficial valem para uma empresa só?** Não. Os **Preços da API Oficial** da seção **WABA** são usados no custo estimado do **Dashboard** de todas as empresas da instância. Em branco, o Dashboard das empresas mostra só as contagens, sem o custo.
>
> **Preciso preencher a Versão Forçada da Baileys para conectar um número?** Não. Somente em casos de emergência.
>
> **Preenchi a Versão Forçada da Baileys e as conexões caíram.** Reinicie as conexões da instância.
>
> **O usuário não recebe o e-mail de recuperação.** Confira, nesta ordem: a **API RESEND** está preenchida; o **Remetente de E-Mail** é de um domínio verificado na Resend; o e-mail do usuário está certo no cadastro dele.
>
> **As empresas não recebem o Resumo automático ou o Aviso dos alertas do Dashboard por e-mail.** Confira a seção **SMTP API (RESEND)**: os dois usam o mesmo envio de e-mail da plataforma. Sem a **API RESEND** e o **Remetente de E-Mail**, a janela do resumo, no Dashboard da empresa, mostra *o e-mail da plataforma não está configurado (Configurações da Plataforma)*.
>
> **Posso usar outro provedor de e-mail?** A plataforma envia pela API da Resend. Não há campo para servidor SMTP genérico nesta tela.
>
> **Como sei se o e-mail enviado pela SMTP API (RESEND) foi entregue?** Acompanhe pelo menu **Logs** dentro do painel do Resend. Ele mostra se a mensagem foi entregue ou rejeitada.
>
> **As empresas veem que a agenda do Google ainda não foi liberada. O que falta?** Preencher o **Client ID** e o **Client Secret** na seção **Google Calendar (todas as empresas)**. Com os dois, a seção diz *"Ligado: as empresas já podem conectar a agenda do Google."*
>
> **Uma empresa que já usava o Client ID e o Client Secret dela perde a agenda do Google?** Não. Nas palavras da seção **Google Calendar (todas as empresas)**, *"A empresa que já tinha os seus continua com eles."*
