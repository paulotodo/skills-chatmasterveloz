# Excluir Agendamento

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/excluir-agendamento
- **Categoria:** Recursos
- **Menu:** Agendamentos › Excluir Agendamento

---

🧩 **A Exclusão de Agendamentos** é a sua ferramenta de segurança e controle. Se um cliente cancelou o serviço, adiantou um pagamento ou pediu para não receber mais notificações, você precisa interromper o envio automático antes que a mensagem seja enviada.

☑️ **Prevenção de Erros:** Evite enviar cobranças indevidas ou mensagens desatualizadas para os seus clientes.

☑️ **Interrupção de Ciclos:** Com apenas um clique, encerre completamente automações de longo prazo (recorrências) que não são mais necessárias.

☑️ **Organização:** Mantenha a lista de envios **Pendentes** limpa, focando apenas no que realmente precisa ser disparado.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Agendamentos** e clique em **Excluir** no card do agendamento.
>
> ➡️ Confirme em **OK**.

## Como excluir um Agendamento

Acesse o menu **Agendamentos** e clique em **Excluir** no card do agendamento que não deve mais ser enviado.

![Pergunta de confirmação antes de excluir](https://clihelper.chatmasterveloz.com/docs-imagem/29376-tags-excluir-1.jpg)

A tela pergunta *"Você tem certeza que quer excluir este Agendamento?"* e avisa: *"Esta ação não pode ser revertida."* Clique em **OK** para excluir ou em **CANCELAR** para desistir. Excluído, aparece o aviso *"Agendamento excluído com sucesso."*

⚠️ **Atenção**: essa ação não poderá ser desfeita.

#### O Efeito na Recorrência (Cuidado!)

Se a mensagem que você está excluindo faz parte de um ciclo contínuo (ex: uma cobrança programada para **Repetir todo mês**):  
- Ao excluir o agendamento atual que está **Pendente**, você **quebra o ciclo completo**.
- O sistema não apenas cancela o envio deste mês, mas também **anula todos os envios futuros** previstos para essa automação. O robô para de trabalhar para essa regra definitivamente.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Excluí um agendamento por acidente. Consigo recuperá-lo na lixeira?** Não. A ação de excluir é irreversível. Se você apagou um disparo importante por engano, será necessário criar um **Novo Agendamento** do zero, preenchendo todos os dados novamente.
>
> **Ao excluir um agendamento, as mensagens antigas que ele já gerou somem do WhatsApp?** Não. O cancelamento afeta única e exclusivamente o futuro (os disparos que ainda estavam na fila). Tudo o que já foi processado e entregue (o filtro **Enviadas** do **Histórico**) permanece intacto no histórico do chat do cliente.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Excluir o agendamento quando queria apenas mudar o texto:** Se você notou um erro de digitação na mensagem ou quer apenas mudar a data de terça para quarta, **não exclua o agendamento**. Use o botão **Editar**, no card do agendamento. A exclusão deve ser usada apenas quando você não quer *de jeito nenhum* que aquela ação aconteça.
>
> **Tentar excluir em cima da hora:** Agendar uma mensagem para as 15h00 e decidir cancelar às 14h59. Pouco antes da hora marcada, o status passa de **Pendente** para **Agendada**, e a mensagem é enviada em seguida — às vezes antes do minuto marcado. Depois de enviada, excluir o agendamento não tira a mensagem da conversa. Cancele sempre com antecedência.
