# Mensagens automáticas em Configurações

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/mensagens-automaticas-em-configuracoes
- **Categoria:** Recursos
- **Menu:** Configurações › Automação em Configurações › Mensagens automáticas em Configurações

---

🧩 A seção **Mensagens automáticas** guarda os textos que a plataforma envia sozinha em situações específicas: quando o atendimento é encerrado pelo sistema, quando a conversa é encaminhada a um atendente, no aviso que o atendente recebe no WhatsApp pessoal e no aniversário do contato. Para as conexões da API Oficial, a seção também decide se a plataforma envia de novo, sozinha, as mensagens que a Meta recusa ou não entrega.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Automação**, seção **Mensagens automáticas**.
>
> ➡️ Escolha **Habilitado** ou **Desabilitado** nos reenvios automáticos, se a empresa usa a API Oficial.
>
> ➡️ Escreva em cada campo o texto da mensagem correspondente.

## Os campos, na ordem da tela

🔘 **Reenvio automático da despedida e da avaliação recusadas:** vale para as conexões da API Oficial. Nas palavras da tela: *"Na API Oficial, quando a Meta recusa a mensagem de despedida ou a avaliação de um atendimento já encerrado, ela é enviada de novo sozinha (até 2 vezes, em 2 e 15 minutos). Desabilitado: a recusa fica registrada no atendimento e nada é reenviado."*

🔘 **Reenvio automático do template enviado pela API:** também das conexões da API Oficial, para o template que um sistema da empresa envia pela API de mensagens. Nas palavras da tela: *"Na API Oficial, quando a Meta não entrega um template enviado pela API de mensagens, o mesmo template é enviado de novo sozinho (até 2 vezes, em 30 segundos e em 3 minutos). Desabilitado: a falha fica registrada no atendimento e nada é reenviado."* As opções são **Habilitado** e **Desabilitado**, e a escolha grava na hora.

🔘 **Mensagem Saída Forçada:** enviada quando o atendimento é encerrado pelo sistema, não pelo atendente.

🔘 **Mensagem de Encaminhamento:** enviada ao cliente quando a conversa é encaminhada a um atendente — por exemplo, quando o rodízio de atendimento passa a conversa para o atendente sorteado. O texto aceita `{{ms}}`, que vira a saudação do horário (Bom dia, Boa tarde…), e `{{name}}`, o nome do cliente: com `{{ms}} *{{name}}*, em alguns instantes um atendente irá prosseguir com seu atendimento.`, a cliente Maria recebe pela manhã *"Bom dia Maria, em alguns instantes um atendente irá prosseguir com seu atendimento."*

🔘 **Conexões que enviam a mensagem de encaminhamento:** escolhe por quais Conexões a **Mensagem de Encaminhamento** é enviada. Nas palavras da tela: *"Nenhuma marcada: todas enviam. Marque só as conexões em que o cliente deve receber a mensagem quando o atendimento é movido."* Sem nenhuma marcada, o campo mostra **Todas as conexões**. Cada marcação grava na hora.

🔘 **Mensagem de Notificação Externa:** o texto do aviso que o **atendente** recebe no WhatsApp pessoal quando o Setor tem **Notificar Operador no WhatsApp** ligado — por exemplo, quando o rodízio de atendimento entrega uma conversa a ele. Um exemplo de texto: *"Existe atendimento aguardando sua atenção na plataforma."* O aviso vai para o telefone cadastrado no usuário, no menu **Equipe**. O aviso vale para os atendimentos de todos os canais: os do WhatsApp avisam pela própria Conexão; os dos outros canais, pela conexão de avisos do perfil do usuário, pela Conexão padrão do usuário ou pela Conexão padrão da empresa.

🔘 **Variáveis disponíveis:** logo abaixo da **Mensagem de Notificação Externa**, as mesmas variáveis das Respostas Rápidas, como **Primeiro Nome**, **Protocolo**, **Setor** e **Conexão**: clique na variável e ela entra no ponto do cursor. Só aqui aparece a variável **Resumo do atendimento (IA)**.

🔘 **Incluir um resumo do atendimento feito pela IA:** a opção logo abaixo das variáveis. Nas palavras da tela: *"Quem recebe já sabe quem é o cliente e o que ele quer antes de abrir o atendimento. Use a variável Resumo do atendimento para escolher onde ele entra; sem ela, vai no fim da mensagem. Usa o provedor de IA da empresa."* A opção grava na hora em que é ligada ou desligada. Sem a variável, o resumo chega no fim do aviso, depois de uma linha em branco, com o título *Resumo do atendimento (IA):*. Com a variável no texto, o resumo entra no lugar dela.

🔘 **Mensagem de Aniversário (enviada todos os dias às 10 horas, no fuso da empresa):** o texto da felicitação que a plataforma envia sozinha no dia do aniversário de cada contato com data de nascimento preenchida. Vazio, nada é enviado. O fuso é o escolhido em **Fuso horário da empresa**, no menu **Configurações  ›  Opções  ›  Geral**, seção **Empresa e região**.

⚠️ A **Mensagem de Aniversário** depende de o contato ter a **data de nascimento** preenchida na ficha, no menu **Contatos  ›  editar o contato**. Sem a data, o contato não entra na rotina.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Escrevi a Mensagem de Aniversário e ninguém recebeu.** Confira se os contatos têm data de nascimento cadastrada, e lembre que o envio acontece só às 10 horas, no fuso da empresa — não na hora em que você salva.
>
> **Onde mudo a mensagem que o cliente recebe quando o rodízio passa a conversa para um atendente?** Em **Mensagem de Encaminhamento**, nesta seção. O texto vale para toda a empresa.
>
> **Quero que a Mensagem de Encaminhamento seja enviada só por algumas Conexões. Como faço?** Em **Conexões que enviam a mensagem de encaminhamento**, logo abaixo da **Mensagem de Encaminhamento**, marque só as Conexões em que o cliente deve receber a mensagem. Sem nenhuma marcada, ela vale para todas.
>
> **Onde mudo o texto do aviso que o atendente recebe no WhatsApp?** Em **Mensagem de Notificação Externa**, nesta seção. O aviso só é enviado quando o Setor tem **Notificar Operador no WhatsApp** ligado e o usuário tem telefone cadastrado no menu **Equipe**, no padrão DDI + DDD + número. O texto aceita as variáveis das Respostas Rápidas, como o nome do cliente e o protocolo.
>
> **Como ponho um resumo do atendimento na Mensagem de Notificação Externa?** Ligue **Incluir um resumo do atendimento feito pela IA**, logo abaixo das variáveis. Para escolher onde o resumo entra, use a variável **Resumo do atendimento (IA)** no texto; sem ela, o resumo chega no fim do aviso, depois de uma linha em branco, com o título *Resumo do atendimento (IA):*.
>
> **O template que o nosso sistema envia pela API não chegou ao cliente. A plataforma tenta de novo?** Na API Oficial, com **Reenvio automático do template enviado pela API** em **Habilitado**, o template que a Meta não entrega é enviado de novo sozinho, até 2 vezes, em 30 segundos e em 3 minutos. Em **Desabilitado**, a falha fica registrada no atendimento e nada é reenviado.
