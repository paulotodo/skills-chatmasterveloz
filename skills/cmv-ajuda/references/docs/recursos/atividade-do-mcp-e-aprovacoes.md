# - Atividade do MCP e Aprovações

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/atividade-do-mcp-e-aprovacoes
- **Categoria:** Recursos
- **Menu:** Configurações › Integrações e segurança em Configurações › - Atividade do MCP e Aprovações

---

🧩 O que os assistentes fizeram pela empresa fica numa página só, a **Atividade do MCP**. E, quando um acesso exige aprovação, o que o assistente preparou para o cliente espera ali até alguém da equipe aprovar ou recusar.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Integrações e segurança**, desça até a seção **MCP (assistentes de IA)** e clique em **Ver a atividade e as aprovações**.
>
> ➡️ Na aba **ATIVIDADE**, filtre por **Token**, **Ferramenta** e período.
>
> ➡️ Na aba **AGUARDANDO APROVAÇÃO**, confira cada pedido e clique em **APROVAR E ENVIAR** ou **RECUSAR**.

## A aba Atividade

Cada linha é uma ação feita por um assistente, da mais nova para a mais antiga:

🔘 **Quando:** a data e a hora.

🔘 **O que foi:** a ferramenta usada, como `enviar_mensagem` ou `encerrar_atendimento`, ou o que mudou no acesso — **limites alterados**, **token gerado**, **token revogado**, **assistente conectado**, **segurança alterada**. A decisão de uma aprovação aparece como *enviar_mensagem (aprovada)* ou *enviar_mensagem (recusada)*.

🔘 **Onde:** o alvo da ação, como o número do atendimento. Na **segurança alterada**, o que mudou, como *Validade máxima: 30 dias*, *Aviso de endereço novo: ligado* ou *Só com login: desligado*.

🔘 **Token:** o acesso que o assistente usou.

🔘 **Em nome de:** a pessoa dona do acesso. Na decisão de uma aprovação, quem aprovou ou recusou. Na **segurança alterada**, o administrador que mudou.

🔘 **Resultado:** **Deu certo** ou **Recusado**.

Os filtros **Token**, **Ferramenta**, **De** e **Até** se somam. As consultas do assistente, como ler uma conversa ou contar atendimentos, não entram na lista: ela mostra o que foi feito. Nas ações que pedem confirmação, como excluir um Setor ou desativar um fluxo, o primeiro pedido também não entra: a linha aparece quando a ação é confirmada e feita. Sem nada no período, a tela diz *"Nenhuma atividade no período."*

O uso de um token de um endereço novo não entra na **Atividade do MCP**: com **Avisar quando um token for usado de um endereço novo** ligado, o aviso vai para o sino dos administradores.

## A aba Aguardando aprovação

O número ao lado do nome da aba é quantos pedidos esperam. A tela explica: *"O que o assistente preparou para o cliente e espera a sua aprovação."* Cada pedido mostra:

🔘 **O que e onde:** a ferramenta e o atendimento, como *"enviar_mensagem · atendimento 473"*.

🔘 **Quem preparou:** *"Preparado por [token] (em nome de [usuário]) em [data e hora]"*.

🔘 **O conteúdo:** o texto da mensagem, ou o template, ou a data do agendamento.

🔘 **APROVAR E ENVIAR:** envia ao cliente como se o assistente tivesse enviado, com as permissões do usuário do token. A tela confirma *"Aprovado: enviado."*

🔘 **RECUSAR:** descarta o pedido, e nada vai ao cliente. A tela confirma *"Recusado."*

O filtro **Situação** mostra os pedidos **Aguardando**, **Aprovada**, **Recusada** ou **Não saiu**. Quando não há nada pendente, a aba diz *"Nada aguardando aprovação."* A lista se atualiza sozinha quando chega um pedido novo.

## Também na Auditoria

O que o assistente faz também entra no **Registro de Atividades**, ao lado do que a equipe faz no painel.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Quem pode aprovar o que o assistente preparou na Atividade do MCP?** O administrador e o supervisor. Na Atividade, a decisão fica registrada com o nome de quem aprovou ou recusou.
>
> **Aprovei uma mensagem na Atividade do MCP. Em nome de quem o cliente recebe?** Do assistente, com as permissões do usuário dono do token, como se o assistente tivesse enviado sem a aprovação.
>
> **A leitura de uma conversa pelo assistente aparece na Atividade do MCP?** Não. A Atividade mostra as ações; as consultas do assistente não entram na lista.
>
> **Pedi ao assistente para excluir um Setor e a Atividade do MCP não mostra nada. Por quê?** Porque a exclusão ainda espera o seu sim. Excluir um Setor pede confirmação, e a **Atividade do MCP** só mostra a ação depois de confirmada e feita.
>
> **O assistente repete o pedido quando a aprovação demora?** Não deveria. Com a aprovação ligada, o assistente recebe o aviso de que o pedido espera alguém da equipe e de que não deve repetir.

> **[ERROS]**
>
> #### Erros Comuns
>
> **"Aprovado, mas não saiu":** a aprovação foi registrada, mas o envio ao cliente falhou. **Solução:** abra o pedido no filtro **Situação**, opção **Não saiu**, e veja o motivo no próprio item.
>
> **"Este pedido já foi aprovado ou recusado por outra pessoa":** alguém da equipe decidiu antes de você. **Solução:** nada a fazer; a decisão dessa pessoa vale e aparece na aba **ATIVIDADE**.
