# Atendente afastado em Configurações

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/atendente-afastado-em-configuracoes
- **Categoria:** Recursos
- **Menu:** Configurações › Automação em Configurações › Atendente afastado em Configurações

---

🧩 A seção **Atendente afastado** decide o que a plataforma faz quando o cliente escreve num atendimento que está com alguém de férias, de licença, de folga ou afastado. Você liga só o que quiser: uma nota para a equipe, uma resposta ao cliente, a transferência para um Setor e um aviso a quem coordena. Ou deixa a ação desligada aqui e preenche a resposta ou o Setor só no afastamento de quem precisar.

O período de cada pessoa é marcado no menu **Férias e afastamentos**, pelo botão **FÉRIAS / AFASTAMENTO** na linha dela, ou pelo guarda-sol, no card dela no menu **Equipe**. A seção **Atendente afastado** guarda a regra da empresa, que vale para todos os períodos.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Automação**, seção **Atendente afastado**.
>
> ➡️ Ligue as ações que a plataforma deve fazer e ajuste os textos.
>
> ➡️ Clique em **SALVAR**. A tela confirma *"Atendente afastado salvo."*

## As ações, na ordem em que acontecem

🔘 **Nota interna no atendimento:** deixa na conversa um recado que só a equipe lê, com o **Texto da nota**.

🔘 **Responder o cliente:** envia ao cliente o **Texto ao cliente**.

🔘 **Transferir para um setor (Aguardando, sem atendente):** tira o atendimento de quem está fora e o deixa no **Aguardando** do **Setor de destino**, para outra pessoa aceitar.

🔘 **Avisar no Chat Interno:** se disponível no seu plano, manda uma mensagem com o link do atendimento para os **Administradores**, os **Supervisores do setor** e quem mais você escolher em **E também estas pessoas**. Na conversa e na lista de conversas, o autor da mensagem é **Sistema**.

O aviso da ação **Avisar no Chat Interno** diz quem escreveu, o protocolo do atendimento, com quem ele está e até quando a pessoa fica fora. Logo abaixo vem o card do atendimento, com o protocolo, o cliente e a situação; o olho do card, **Espiar a conversa**, abre a conversa do cliente numa janela por cima. Cada afastamento ganha uma conversa própria, com o nome da pessoa e a data da volta.

## As variáveis dos textos

Use as variáveis no **Texto da nota** e no **Texto ao cliente**. A linha **Variáveis nos textos**, no alto da seção, lista as quatro, e a plataforma troca cada uma pelo valor na hora do envio.

◽ `{{nome}}`: o nome do cliente, ou *Visitante* quando ele escreve sem informar o nome.

◽ `{{atendente}}`: o nome de quem está afastado.

◽ `{{volta}}`: a data e a hora da volta, como *07/12 às 12:40*.

◽ `{{setor}}`: o Setor de destino.

Um texto apagado volta ao texto original da plataforma quando você salva.

## Quando as ações acontecem

As ações da seção **Atendente afastado** acontecem quando o cliente escreve num atendimento que está com a pessoa afastada, em **Atendendo** ou em **Aguardando**.

Em cada afastamento, as ações acontecem uma vez por protocolo. Se o cliente mandar várias mensagens seguidas, recebe uma resposta só. Se o atendimento for encerrado e o cliente voltar, o protocolo novo que ficar com a pessoa afastada é tratado de novo.

📌 Cada afastamento pode ter o próprio **Setor de destino** e os próprios textos, que valem no lugar dos que estão na seção **Atendente afastado**; com **Padrão da empresa** no **Setor de destino** do afastamento, vale o Setor desta seção. No afastamento que o supervisor marca, o **Setor de destino** só pode ser um dos Setores dele.

A janela do afastamento avisa: *"Preenchido, vale para esta pessoa mesmo com a opção desligada nas Opções; em branco, vale o padrão da empresa."* Com a **Resposta ao cliente** preenchida no afastamento, o cliente recebe essa resposta mesmo com **Responder o cliente** desligado aqui; com o **Setor de destino** do afastamento, o atendimento vai para o **Aguardando** desse Setor, sem atendente, mesmo com **Transferir para um setor** desligado.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O cliente recebe uma resposta automática quando o atendente está de férias?** Recebe com **Responder o cliente** ligado, na seção **Atendente afastado**, ou quando o afastamento da pessoa tem a **Resposta ao cliente** preenchida, mesmo com a ação desligada na seção. A resposta é enviada quando ele escreve num atendimento que está com essa pessoa, em **Atendendo** ou em **Aguardando**, uma vez em cada protocolo.
>
> **Liguei só Responder o cliente, sem Transferir para um setor. O que acontece com o atendimento?** Quando o afastamento da pessoa não tem **Setor de destino** próprio, o atendimento continua com quem está afastado. Para outra pessoa atender, ligue também **Transferir para um setor (Aguardando, sem atendente)**, ou escolha o **Setor de destino** no afastamento: com ele, o atendimento vai para o **Aguardando** desse Setor.
>
> **Posso usar um texto diferente para as férias de uma pessoa?** Pode. No menu **Férias e afastamentos**, abra **FÉRIAS / AFASTAMENTO** na linha da pessoa e preencha **Resposta ao cliente** ou **Nota interna** nos ajustes daquele período. A **Resposta ao cliente** preenchida ali é enviada mesmo com **Responder o cliente** desligado na seção **Atendente afastado**.
>
> **Como abro a conversa do cliente pelo aviso de atendente afastado?** Pelo link da mensagem, ou pelo olho **Espiar a conversa**, no card do atendimento logo abaixo do aviso. O número depois do `#` no aviso é o protocolo do atendimento.
>
> **O botão SALVAR da seção Atendente afastado fica desativado. Por quê?** Falta completar uma ação ligada: **Transferir para um setor** pede o **Setor de destino**, e **Avisar no Chat Interno** pede quem recebe o aviso.

> **[ERROS]**
>
> #### Erros Comuns
>
> **O cliente recebe "outro atendente já vai te responder" e ninguém responde:** a resposta está ligada, mas o atendimento continua com quem está fora. **Solução:** ligue **Transferir para um setor (Aguardando, sem atendente)** e escolha um Setor com gente atendendo, ou escolha o **Setor de destino** no afastamento da pessoa.
