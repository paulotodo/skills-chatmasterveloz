# Webhook Triggers

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/webhook-triggers
- **Categoria:** APIs
- **Menu:** Webhooks › Webhook Triggers

---

🧩 O **Webhook Trigger** é o caminho de entrada: um endereço nosso que um sistema de fora chama quando algo acontece lá — um pagamento aprovado, um lead cadastrado no site, uma aula concluída. Essa chamada inicia um fluxo de conversa aqui dentro, com os dados que vieram junto.

É o oposto dos outros webhooks desta seção, que saem daqui para avisar alguém.

#### Como funciona

➡️ **Algo acontece no sistema externo:** um pagamento é recebido, um lead entra, um cadastro é concluído.

➡️ **O sistema externo nos avisa:** o webhook dele aponta para o endereço do seu Webhook Trigger.

➡️ **Um fluxo começa:** o FlowBuilder Nativo inicia a conversa que você configurou nesse Trigger.

## 1. Crie o Webhook Trigger

Acesse o menu **Webhooks | Triggers  ›  + Novo Webhook | Trigger**

![Tela de criação de um novo Webhook Trigger](https://clihelper.chatmasterveloz.com/docs-imagem/ed-6abbf831525ce.png)

Depois de criado, abra o ícone de ferramenta desse Trigger para configurá-lo.

## 2. Copie o endereço que foi gerado

Esse endereço é o nosso — é ele que o sistema externo vai chamar. Copie e cole no campo de webhook do outro sistema.

![Botão de copiar o link do Webhook Trigger](https://clihelper.chatmasterveloz.com/docs-imagem/ed-6abbff0d8a5a7.png)

## 3. Ajuste o payload no sistema externo

O envio precisa ser **POST** com dados em **JSON**, e três campos são obrigatórios: `nome`, `celular` e `email`. Campos extras podem ir junto, e serão aproveitados no passo seguinte.

![Exemplo do payload que o sistema externo deve enviar](https://clihelper.chatmasterveloz.com/docs-imagem/ed-6abbffefce964.png)

## 4. Traga o payload real para dentro

Faça o sistema externo disparar uma notificação de verdade para o seu endereço Trigger e clique em **Atualizar Dados**.

O payload que chegou aparece no campo da última requisição recebida. É a partir dele que você aponta cada variável para o campo certo, no passo seguinte — sem precisar adivinhar o nome que o outro sistema usa.

![Botão Atualizar Dados exibindo a última requisição recebida](https://clihelper.chatmasterveloz.com/docs-imagem/ed-6abc01fc2e690.png)

## 5. Defina as variáveis

Em cada campo, escolha de onde vem o valor. Elas ficam disponíveis no fluxo como `%nome%`, `%celular%`, `%email%`, `%extra1%` e assim por diante.

![Tela de definição das variáveis do Webhook Trigger](https://clihelper.chatmasterveloz.com/docs-imagem/ed-6abc055abb5ab.png)

## 6. Escolha o fluxo e a Conexão

Defina qual **fluxo** começa quando o sinal chegar, e qual **Conexão** será a remetente dessa conversa. Depois, salve.

⚠️ O fluxo é alcançado pelo **Setor** que está vinculado a ele — selecione o Setor que tem o fluxo desejado, não o fluxo diretamente.

![Campos de fluxo e conexão do Webhook Trigger](https://clihelper.chatmasterveloz.com/docs-imagem/ed-6abc0489727d2.png)

## 7. Proteja o Webhook Trigger com autenticação

Abaixo da **URL do Webhook**, o bloco **🔐 Autenticação** escolhe como o sistema externo prova quem é. Nas palavras da tela, *"A requisição que não passar volta 401 e não dispara o fluxo."*

🔘 **Nenhuma (só a URL):** basta a URL. Quem tem o endereço dispara o fluxo.

🔘 **Basic Auth:** **Usuário** e **Senha**. A senha precisa de pelo menos 8 caracteres, e o usuário não pode ter dois-pontos.

🔘 **Header Auth:** **Nome do cabeçalho**, que vem preenchido com *X-Api-Key* e aceita letras, números e hífen, e **Valor (token)**, com pelo menos 16 caracteres.

🔘 **JWT Auth:** **Chave secreta**, com pelo menos 16 caracteres, e **Algoritmo**: **HS256**, **HS384** ou **HS512**. Nas palavras da tela, *"Envie Authorization: Bearer"* seguido do token; *"A assinatura e a expiração (exp) são conferidas."*

A credencial fica escondida na tela, com os botões para mostrar, copiar e **Gerar token**, que cria um valor aleatório e seguro. Cada tipo mostra um **Exemplo de chamada**, pronto para copiar. Com algum campo faltando, a tela diz o que falta e o **SALVAR AUTENTICAÇÃO** fica desativado.

Clique em **SALVAR AUTENTICAÇÃO**. A tela confirma *"Autenticação salva: só as requisições que passarem disparam o fluxo."* Em **Nenhuma**, *"Autenticação desligada: vale só a URL."*

## Troque a credencial, a URL ou desative o Webhook Trigger

🔘 **GERAR NOVO TOKEN** (Header Auth e JWT Auth) ou **GERAR NOVA SENHA** (Basic Auth): aparece depois de salvar a autenticação. Gera a credencial nova e salva na hora, e a antiga deixa de valer.

🔘 **GERAR NOVA URL:** a tela pergunta antes. Nas palavras dela, *"A URL de agora para de funcionar na hora. Atualize o endereço no sistema de origem antes de voltar a enviar."* Confirmado, *"Nova URL gerada. A antiga não funciona mais."*

🔘 **Desativar:** no topo da página. O Webhook Trigger desativado recusa a requisição e não dispara o fluxo. O botão vira **Ativar**.

⚠️ Depois de gerar um novo token, uma nova senha ou uma nova URL, atualize o sistema externo. Até lá, as chamadas dele não disparam o fluxo.

## A última requisição: aceita ou recusada

A página do Webhook Trigger mostra se a última requisição passou, com a data e a hora: *"✅ Última requisição aceita em …"* ou *"⛔ Última requisição recusada em …"*, com o motivo, como *o webhook está desativado*. Recusada pela autenticação, a linha diz se a requisição veio sem a credencial, se a credencial não confere ou se o token JWT expirou ou é inválido.

## Como usar as variáveis dentro do fluxo

Escreva `%nome%`, `%celular%`, `%email%`, `%extra1%` nos blocos do fluxo, e eles são trocados pelo valor que chegou na notificação.

Na **Msg Interna**, os nomes entre chaves também valem: `{extra1}` mostra o mesmo valor de `%extra1%`, e `{celular}`, o mesmo de `%celular%`. Em nome e e-mail há uma diferença: `{nome}` mostra o nome do cadastro do contato, e `%nome%`, o nome que chegou na chamada.

![Uso das variáveis do Webhook Trigger dentro de um fluxo do Flowbuilder](https://clihelper.chatmasterveloz.com/docs-imagem/ed-6abc052744cfb.png)

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O que acontece se o sistema externo mandar sem `nome`, `celular` ou `email`?** Os três são obrigatórios. Faltando um, a notificação não tem como virar uma conversa — não há para quem enviar nem com que nome tratar.
>
> **Como protejo o meu Webhook Trigger para só o meu sistema disparar o fluxo?** No bloco **🔐 Autenticação** da configuração do Webhook Trigger, escolha **Basic Auth**, **Header Auth** ou **JWT Auth**, preencha a credencial e clique em **SALVAR AUTENTICAÇÃO**. A requisição sem a credencial certa volta 401 e não dispara o fluxo.
>
> **A credencial do meu Webhook Trigger vazou. O que faço?** Clique em **GERAR NOVO TOKEN**, ou em **GERAR NOVA SENHA** no Basic Auth, e, se o endereço também vazou, em **GERAR NOVA URL**. A credencial ou a URL antiga deixa de valer na hora: atualize o sistema externo com a nova.
>
> **Posso ter mais de um Webhook Trigger?** Pode. Cada um gera o seu próprio endereço e aponta para o fluxo que você escolher, o que permite uma origem externa diferente por Trigger.
>
> **Cliquei em Atualizar Dados e não apareceu nada.** Nenhuma notificação chegou ainda. Faça o sistema externo disparar de verdade antes de clicar — o botão mostra a última requisição recebida, não cria uma.
