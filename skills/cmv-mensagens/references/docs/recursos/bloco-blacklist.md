# Blacklist

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/bloco-blacklist
- **Categoria:** Recursos
- **Menu:** FlowBuilder Nativo › Blocos › Blacklist

---

🧩 O bloco **Blacklist** põe o contato na lista de números bloqueados da empresa, ou tira o contato dela, no meio do fluxo. É o que atende o cliente que responde *SAIR*: ele deixa de receber os envios na mesma hora, sem ninguém da equipe precisar anotar o pedido.

O bloco decide também o alcance do bloqueio: parar só os envios automáticos, e continuar atendendo o cliente, ou encerrar de vez a conversa entre o número e a empresa.

**🏷️ Categoria: Dados - Roteador**

Ideal para:

☑️ **Pedido para sair da lista:** para os envios automáticos ao cliente que não quer mais recebê-los, sem deixar de atendê-lo quando ele escreve.

☑️ **Pausa por um período:** suspende os envios por um número de dias.

☑️ **Volta aos envios:** desbloqueia o cliente que pediu para receber de novo.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **FlowBuilder Nativo** e abra o fluxo no editor.
>
> ➡️ Clique no **+** e escolha **Blacklist**.
>
> ➡️ Em **Ação**, escolha **Adicionar à blacklist** ou **Remover da blacklist**.
>
> ➡️ Para adicionar, escolha o **Tipo de bloqueio** e, se quiser, preencha o motivo e o prazo. Clique em **Adicionar**.
>
> ➡️ Ligue as três saídas do bloco aos próximos passos.

## Como adicionar o contato à Blacklist pelo fluxo

Acesse o menu **FlowBuilder Nativo  ›  editar fluxo  ›  +  ›  Blacklist**

🔘 **Ação:** **Adicionar à blacklist**.

🔘 **Tipo de bloqueio:** o que o contato deixa de receber.

◽ **Só disparos:** o contato continua sendo atendido e só deixa de receber campanhas, remarketing, mensagens agendadas e automações.

◽ **Personalizado:** o contato continua sendo atendido e só deixa de receber o que for marcado: **Campanhas e disparos em massa**, **Remarketing**, **Mensagens agendadas** ou **Automações que iniciam conversa (ex.: aniversário)**. Sem nenhum item, a janela avisa *"Marque pelo menos um item."*, e o botão **Adicionar** fica desativado.

◽ **Bloqueio total:** o contato não fala mais com a empresa. As mensagens e as ligações dele são ignoradas.

🔘 **Motivo:** por que o contato entrou na lista, com até 200 caracteres. Aceita variáveis, e `{{fluxo}}` vira o nome do fluxo. Vazio, o motivo gravado é *"Pedido do lead pelo fluxo"*, com o nome do fluxo em seguida.

🔘 **Observações (opcional):** detalhes do bloqueio, com até 2.000 caracteres. Também aceita variáveis.

🔘 **Bloqueado por (dias):** por quantos dias o bloqueio vale, de 1 a 3650. Nas palavras da tela, *"Vazio: sem prazo."* Cada dia são 24 horas a partir da passagem pelo bloco: com 7, o bloqueio feito numa segunda às 15h termina na segunda seguinte, às 15h.

🔲 Para finalizar, clique em **Adicionar**.

⚠️ Com o **Bloqueio total**, o contato não consegue mais escrever para a empresa, nem para pedir o desbloqueio. A janela avisa que *"o fluxo ainda tem 2 minutos para mandar a mensagem de confirmação"*: ponha essa mensagem logo depois do bloco. Para quem só não quer receber os envios, use **Só disparos**.

## Como tirar o contato da Blacklist pelo fluxo

Em **Ação**, escolha **Remover da blacklist** e clique em **Adicionar**. Não há outro campo. Nas palavras da tela: *"Tira o contato do atendimento da blacklist. O histórico do número continua guardado."*

## As saídas do bloco

No desenho, o bloco mostra a ação e o tipo de bloqueio e tem três saídas, que mudam com a **Ação**:

🔘 **Adicionado** ou **Removido:** o bloco fez o que foi pedido.

🔘 **Já estava:** ao adicionar, o contato já estava na lista. Nada muda, nem o tipo de bloqueio dele.

🔘 **Não estava:** ao remover, o contato não estava na lista.

🔘 **Erro:** o contato não tem número de telefone, como o visitante do Chat Externo que entrou sem informar o telefone.

⚠️ Ligue as três saídas. Saída sem ligação faz o fluxo parar ali.

O bloco usa o número e o nome do contato do atendimento, e grupos não entram. Cada passagem pelo bloco deixa uma mensagem interna na conversa, que só a equipe lê, como *🚫 Contato adicionado à blacklist (só disparos) pelo fluxo "Sair da lista".*

## Exemplo: o cliente pede para não receber mais mensagens

➡️ Um bloco **Menu** com a opção *Não quero mais receber novidades*.

➡️ Na saída dessa opção, o bloco **Blacklist** com **Adicionar à blacklist** e **Só disparos**.

➡️ Na saída **Adicionado**, um bloco **Conteúdo** com a confirmação: *Pronto! Você não vai mais receber as nossas novidades. Quando precisar, é só escrever por aqui.*

➡️ Nas saídas **Já estava** e **Erro**, um bloco **Setor**, para alguém da equipe conferir o pedido.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O contato que entrou na Blacklist pelo fluxo continua sendo atendido?** Depende do **Tipo de bloqueio** escolhido no bloco. No **Só disparos** e no **Personalizado**, ele escreve e é atendido normalmente. No **Bloqueio total**, as mensagens dele são ignoradas.
>
> **O bloco Blacklist troca o tipo de bloqueio de quem já está na lista?** Não. O fluxo segue pela saída **Já estava**, e o bloqueio continua como estava. Para trocar o tipo pelo fluxo, ponha um bloco com **Remover da blacklist** antes do bloco com **Adicionar à blacklist**.
>
> **Como o fluxo sabe se o contato já está na Blacklist?** Com o bloco **Condição**, no tipo **Contato está na blacklist?**, que confere qualquer tipo de bloqueio ou um tipo específico.
>
> **Como a equipe desbloqueia quem entrou na Blacklist pelo fluxo?** No menu **Blacklist**, em **Ações** na linha do número, com **Desbloquear**. A aba **AUDITORIA** mostra que a inclusão veio *"pelo fluxo"*.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Usar o Bloqueio total para quem só não quer receber campanhas:** o cliente some, porque as mensagens dele passam a ser ignoradas. **Solução:** escolha **Só disparos** no bloco e, para quem já foi bloqueado, troque o tipo em **Alterar**, no menu **Blacklist**.
>
> **O fluxo sempre segue pelo Erro no Chat Externo:** o visitante entrou sem informar o telefone, e não há número para bloquear. **Solução:** leve a saída **Erro** a um Setor, para a equipe cuidar do pedido.
