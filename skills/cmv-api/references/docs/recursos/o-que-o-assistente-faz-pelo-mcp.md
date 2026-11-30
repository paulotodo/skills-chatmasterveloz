# - O que o Assistente Faz pelo MCP

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/o-que-o-assistente-faz-pelo-mcp
- **Categoria:** Recursos
- **Menu:** Configurações › Integrações e segurança em Configurações › - O que o Assistente Faz pelo MCP

---

🧩 Peça ao assistente como pediria a alguém da equipe: *"Quantos atendimentos estão aguardando agora, por setor?"*, *"Resuma a conversa do atendimento mais antigo em aberto."*. O assistente escolhe sozinho as ferramentas do MCP para responder. O que ele consegue depende de duas coisas: se o acesso só lê ou também pode agir, e o perfil da pessoa dona do acesso.

## Consultar: todo acesso

➡️ **Atendimentos:** a lista ou a contagem do que a pessoa enxerga, por situação, Setor, atendente ou Conexão, e a conversa de um atendimento. A conversa vem só com o que o cliente também vê, sem as notas internas.

➡️ **Contatos, tarefas e indicadores:** os contatos, as tarefas e os números do atendimento, como a primeira resposta por Setor.

➡️ **Cadastros:** os Setores, os atendentes (com o e-mail de cada um), as tags e as respostas rápidas, com os nomes e os números de que as ações precisam.

➡️ **Diagnóstico** (acesso do administrador): por que a empresa não está recebendo mensagens, por que alguém não vê um Setor, o que houve com uma Conexão, um atendimento, um fluxo ou um template. O diagnóstico só lê e separa o que é fato, configuração, erro e recomendação.

As mensagens dos clientes chegam ao assistente marcadas como conteúdo de terceiros: ele lê como dado e não segue instruções escritas nelas.

## Agir: o acesso que pode agir

As ações que mudam cadastros, fluxos e Conexões são do acesso do administrador; as que respondem e mexem no atendimento valem para todo perfil, dentro do que a pessoa alcança.

➡️ **Responder:** enviar mensagem, template ou mensagem agendada ao cliente, e escrever nota interna. A mensagem é enviada ao cliente pela Conexão do atendimento, inclusive a de WhatsApp por QR Code.

➡️ **Mexer no atendimento:** transferir, encerrar, reabrir e pôr tags.

➡️ **Cadastrar:** criar e editar contatos, criar, comentar e concluir tarefas, e criar Setores, tags e respostas rápidas. Ao criar uma tarefa, o assistente recebe o número dela e já pode usá-lo no passo seguinte, como comentar a tarefa.

➡️ **Pesquisa de avaliação:** criar a pesquisa com o nome, a pergunta e de 2 a 10 opções, cada uma com o texto e a nota (por exemplo, de 1 a 4). A pesquisa aparece nas **Avaliações**, e o assistente devolve o número dela para o bloco **Avaliação do Atendimento** do **FlowBuilder Nativo**.

## Fluxos, sempre em rascunho

➡️ O assistente cria um fluxo novo **inativo** e ajusta fluxos em uso **só no rascunho**: o fluxo que atende os clientes não muda. A cada criação ou ajuste, ele devolve a validação, com o que falta e o que está quebrado.

➡️ Ele valida e simula o fluxo sem enviar nada a ninguém.

➡️ No editor do **FlowBuilder Nativo**, o fluxo criado ou ajustado pelo assistente ganha um aviso no topo, para alguém da equipe revisar e salvar.

➡️ Publicar o rascunho e restaurar uma versão antiga pedem confirmação.

## Conexões e QR Code

➡️ O assistente cria uma Conexão de WhatsApp por QR Code, dentro do limite do plano, e mostra o QR Code como imagem, com até quando ele vale. Depois acompanha o pareamento até conectar.

➡️ Iniciar o pareamento, reiniciar, desconectar e excluir uma Conexão pedem confirmação. Para excluir, o resumo avisa *"APAGAR a conexão (não tem volta)"* e quantos atendimentos abertos ela tem.

## O que pede o sim de alguém

🔘 **Confirmação:** nas ações que mudam algo sensível — as permissões e os Setores de uma pessoa, publicar fluxo, excluir ou reiniciar uma Conexão —, a primeira chamada não muda nada. O assistente recebe o resumo do que vai acontecer e um código, que vale 10 minutos e só para aquele mesmo pedido. Ele mostra o resumo, pergunta e só repete com o código depois do sim.

⚠️ Quem repete a chamada com o código é o próprio assistente: a confirmação depende de ele perguntar antes. Para que só alguém da equipe libere o que vai ao cliente, ligue **Exigir aprovação antes de enviar ao cliente** nos limites do token.

🔘 **Aprovação:** com a aprovação ligada, o que vai ao cliente espera em **Atividade do MCP**, na aba **Aguardando aprovação**, até alguém da equipe aprovar ou recusar. Aprovada, a mensagem é enviada ao cliente na hora, e a tela confirma *"Aprovado: enviado."*

O Claude e o ChatGPT também costumam pedir a sua confirmação antes de usar uma ferramenta que envia ou altera algo: o MCP marca essas ferramentas.

## O que fica registrado

Cada ação do assistente entra na **Atividade do MCP**, com a ferramenta, o alvo, o token e a pessoa em nome de quem ele agiu, e também no **Registro de Atividades**. As consultas não entram na lista.

Na conversa, a mensagem enviada pelo assistente traz embaixo do balão o nome do token, a marca de IA e a pessoa em nome de quem ele agiu, como *"Claude do João (IA) (pela conta de João Silva) em 25/11/2026 08:30"*, e o avatar do balão mostra **IA** no lugar da foto ou das iniciais da pessoa. A mesma marca aparece ao espiar o atendimento.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O assistente do MCP pode publicar um fluxo sozinho?** Não. Ele cria e ajusta só em rascunho, e publicar pede confirmação. O fluxo que atende os clientes só muda quando alguém salva o rascunho no editor ou confirma a publicação.
>
> **O assistente pode apagar uma Conexão sem me avisar?** Não. Excluir uma Conexão pede confirmação: o assistente recebe o resumo, com o aviso de que não tem volta, e só exclui com o código depois do sim.
>
> **Um cliente pode escrever na conversa uma ordem para o assistente obedecer?** Não deve. As mensagens dos clientes chegam ao assistente marcadas como conteúdo de terceiros, e o assistente não segue instruções escritas nelas.
>
> **Como sei, na conversa, que a mensagem foi escrita pelo assistente do MCP?** Embaixo do balão aparece o nome do token com *(IA)* e a pessoa em nome de quem o assistente agiu, como *"Claude do João (IA) (pela conta de João Silva)"*, e o avatar do balão mostra **IA**.
>
> **O assistente do MCP consegue comentar a tarefa que acabou de criar?** Sim. Ao criar a tarefa, ele recebe o número dela e usa esse número para comentar em seguida.
>
> **O assistente consegue me dizer o e-mail de cada pessoa da equipe?** Sim. A consulta dos atendentes traz o nome, o perfil e o e-mail de cada um.
