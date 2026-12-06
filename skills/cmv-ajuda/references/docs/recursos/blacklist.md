# Blacklist

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/blacklist
- **Categoria:** Recursos
- **Menu:** Blacklist

---

🧩 Um número que só manda golpe, ofensa ou propaganda volta a escrever toda semana, abre um atendimento novo a cada mensagem e ainda recebe o que a empresa envia? A **Blacklist** é a lista dos números que não podem mais falar com a empresa. Nas palavras da tela, são *números bloqueados em todos os canais: a mensagem e a ligação deles não abrem atendimento*, e nada é enviado a eles.

O bloqueio da **Blacklist** vale para a empresa inteira, em todas as Conexões, e não para uma Conexão só. Cada número entra com um motivo, para quem consultar depois saber por que ele está ali, e pode ficar bloqueado até uma data ou até alguém da equipe desbloquear.

Ideal para:

☑️ **Golpe e assédio:** Impede que o número volte a abrir atendimento, por qualquer Conexão da empresa.

☑️ **Pedido para não receber mensagens:** Garante que nada mais seja enviado ao número, nem a mensagem agendada nem o envio por integração.

☑️ **Spam e robôs:** Tira da lista de atendimentos as mensagens automáticas que só ocupam a equipe.

☑️ **Suspensão por um período:** Bloqueia o número só até uma data escolhida.

## O que acontece com o número bloqueado

➡️ **Mensagem do número:** não abre atendimento novo e não entra no atendimento que já estava aberto com ele. Esse atendimento continua como estava.

➡️ **O que a empresa envia:** nada é enviado ao número. O envio pela API é recusado, e a mensagem agendada para ele não é enviada: o agendamento fica com erro, pelo motivo *Número na Blacklist*.

➡️ **Tentativas de contato:** cada vez que o número procura a empresa, a **Blacklist** registra uma tentativa, com um protocolo próprio que começa por **BL-**, como *BL-000001*, a Conexão procurada e quantas mensagens foram ignoradas. A equipe vê quantas vezes o número tentou falar com a empresa sem que nenhum atendimento seja aberto.

➡️ **Registro de quem mexeu:** cada inclusão, alteração e desbloqueio fica guardado, com a origem e o usuário que fez.

Os bloqueios, os desbloqueios, as tentativas e as importações da **Blacklist** também podem ser enviados a um sistema da sua empresa, por um webhook que o administrador configura no menu **Configurações**.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Qual a diferença entre a Blacklist e o Ignorar Números da Conexão?** O **Ignorar Números** fica no cadastro de cada **Conexão** e vale só para ela: as mensagens recebidas daqueles números não viram atendimento por aquela Conexão. A **Blacklist** vale para a empresa inteira, em todas as Conexões, impede também o que a empresa envia ao número e registra cada tentativa de contato.
>
> **Bloquear um número na Blacklist encerra o atendimento aberto com ele?** Não. O atendimento aberto continua como estava, mas as mensagens novas do número não entram nele.
>
> **Desbloquear um número da Blacklist apaga o histórico dele?** Não. Nas palavras da tela, o número *volta a falar com a empresa em todos os canais* e *o histórico das tentativas continua guardado*.
