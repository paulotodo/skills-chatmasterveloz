# Telegram

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/telegram
- **Categoria:** Recursos
- **Menu:** Conexões › Telegram

---

🧩 No **Telegram**, quem atende é um bot: você cria o bot no próprio Telegram, cola o token dele aqui, e as conversas que chegam ao bot caem na tela de atendimento como qualquer outro canal.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ No Telegram, procure **@BotFather**, envie **/newbot** e siga as instruções. Copie o token que ele devolver.
>
> ➡️ Acesse o menu **Conexões**, abra **Ações** e escolha **Adicionar Telegram**.
>
> ➡️ Preencha o **Nome da Conexão**, cole o **Token do Bot** e marque um Setor. Clique em **Criar Conexão**.

## Aba Geral

A própria aba ensina, em três passos: *abra o Telegram e pesquise por @BotFather; envie o comando /newbot e siga as instruções; copie o Token HTTP API gerado e cole abaixo*.

🔘 **Nome da Conexão:** nas palavras da tela, *nome interno para identificar esta conexão*.

🔘 **Token do Bot (BotFather):** o token que o BotFather entregou. Nas palavras da tela: *Token HTTP API fornecido pelo @BotFather*. Trate como senha.

🔘 **Setores:** para onde as conversas vão.

## Modo Secretária (Telegram Business)

Com uma conta **Telegram Premium**, o bot da conexão pode responder pela própria conta da empresa. Nas palavras da tela: *"Com uma conta Telegram Premium, o bot desta conexão responde pela própria conta da empresa: o cliente conversa com o @ da empresa e o atendimento acontece aqui."*

O quadro **Modo Secretária (Telegram Business)** fica na aba **Geral** da janela **Editar Telegram**, entre o **Token do Bot** e os **Setores**. Na janela **Novo Telegram Bot**, de criar a conexão, ele não aparece: crie a conexão e depois abra a edição dela.

Enquanto nenhuma conta está ligada, o quadro diz *"Ainda nenhuma conta ligou este bot."* e mostra os três passos, feitos no próprio Telegram:

➡️ *"No @BotFather, abra o bot → Bot Settings → Business Mode e ligue."*

➡️ *"Na conta da empresa (Telegram Premium): Configurações → Telegram Business → Chatbots, e escolha este bot."*

➡️ *"Marque as conversas que o bot atende e permita que ele responda. As conversas da conta passam a chegar aqui, e as respostas saem como a conta."*

Com uma conta ligada, o quadro mostra a situação dela, com o nome e o @ da conta: *"Conectado à conta [conta]: as respostas saem pela conta."* quando o bot pode responder; *"Conectado à conta [conta], mas sem permissão para responder. No Telegram Business → Chatbots, permita que o bot responda às mensagens."* quando falta a permissão; e *"A conta [conta] desligou o bot. As conversas dela não chegam mais aqui."* quando a conta desliga o bot.

## Abas Mensagens e Integrações

As mensagens automáticas e os endereços de integração, no mesmo molde das outras conexões.

A conexão de Telegram começa a funcionar assim que é criada, sem reiniciar nada.

⚠️ O token dá controle do bot. Quem tem o token responde em nome dele. Se vazar, gere outro no BotFather com **/revoke** e atualize aqui.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O cliente precisa de algo especial?** Não. Ele procura o nome do bot no Telegram e escreve, como para qualquer contato.
>
> **Posso usar a minha conta pessoal do Telegram?** O atendimento é sempre por um bot, criado no **@BotFather**. Com uma conta **Telegram Premium**, o **Modo Secretária (Telegram Business)** liga o bot à conta da empresa: o cliente conversa com o @ da conta, e as respostas são enviadas como a conta. O quadro fica na aba **Geral** da janela de editar a conexão.
>
> **Criei e nada chega.** Confira o Setor. E confirme, no BotFather, que o token colado é o do bot certo.
>
> **O quadro Modo Secretária não aparece na conexão de Telegram.** Ele fica só na janela **Editar Telegram**, na aba **Geral**. Na janela **Novo Telegram Bot**, de criar a conexão, ele não aparece: crie a conexão e abra a edição dela.
