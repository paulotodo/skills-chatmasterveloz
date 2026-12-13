# Remarketing em Tags

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/remarketing-em-tags
- **Categoria:** Recursos
- **Menu:** Tags › Remarketing em Tags

---

🧩 **Remarketing em Tag (Automação)** permite agendar o disparo automático de um fluxo de mensagens — ou de um template aprovado da API oficial do WhatsApp — sempre que uma tag for vinculada. É ideal para fazer cobranças, lembretes, follow-ups ou recuperação de vendas sem ação manual.

☑️ **Recuperação de Vendas:** configure o sistema para enviar uma mensagem "E aí, ficou alguma dúvida?" automaticamente 30 minutos após o cliente parar de responder (basta adicionar uma tag como "10min" ou "Aguardando").

☑️ **Follow-up Programado:** envie materiais complementares ou pesquisas de satisfação horas ou dias depois, mesmo com o atendimento já encerrado.

☑️ **Respeito aos Horários:** defina janelas de envio para garantir que sua automação não mande mensagens de remarketing de madrugada ou em finais de semana indesejados.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Tags**.
>
> ➡️ Ao adicionar ou editar uma tag, na aba **Remarketing**, escolha **O que enviar** — um fluxo ou um template aprovado — e defina **quando** e as restrições de envio.

## Como configurar uma automação de Remarketing de Tag

Acesse o menu **Tags  ›  ícone Lápis da tag  ›  aba Remarketing**

![Formulário da aba Remarketing em Tags](https://clihelper.chatmasterveloz.com/docs-imagem/21117-tags-remarketing-formulario.jpg)

⚡ Na aba **REMARKETING**

**“Automação e Remarketing”:**

🔘 **O que enviar:** **Um fluxo de automação** ou **Um template aprovado (API Oficial)**.

🔘 **Fluxos de Automação:** com **Um fluxo de automação**, selecione qual fluxo será disparado. *Pré-requisito: o fluxo já deve ter sido criado anteriormente no menu de FlowBuilder Nativo.*

🔘 **Template:** com **Um template aprovado (API Oficial)**, o botão **ESCOLHER TEMPLATE** abre a mesma janela do bloco **Template** do fluxo, a partir da **Conexão WhatsApp Oficial**. Escolhido, o template aparece com o idioma e o botão **TROCAR TEMPLATE**. Nas palavras da tela: *"Sai pela API oficial do WhatsApp (Meta ou Gupshup), mesmo fora da janela de 24 horas. Nas outras conexões não há template: o envio não sai e o registro do remarketing diz por quê."*

🔘 **Quando?:** defina o tempo de espera (delay) entre a marcação da tag e o disparo da mensagem. *Exemplo: "A partir de 10 minutos" significa que o sistema contará 10 minutos após você colocar a tag antes de enviar o fluxo.* O menor prazo é **A partir de 5 minutos**, e as opções sobem de 5 em 5 minutos.

🔘 **Pausar Automaticamente / Reiniciar:** (Janela de Envio) Defina um intervalo de horário permitido para o envio. *Exemplo: Pausar às 22:00 e Reiniciar às 08:00. Se o tempo do disparo cair às 23h, o sistema segura a mensagem e só envia às 08h do dia seguinte.*

🔘 **Enviar em Finais de Semana e Feriados Nacionais:**  
- **Habilitado:** envia a mensagem em qualquer dia.
- **Desabilitado:** se o disparo cair num sábado ou domingo, o sistema aguarda até o próximo dia útil.

🔘 **Setor do atendimento reaberto:** o Setor em que o atendimento encerrado volta quando o cliente responde ao remarketing. A lista traz os Setores da empresa e a opção **O da conexão (ou o de antes)**. Nas palavras da tela: *"Se a tag vencer com o atendimento encerrado, o fluxo é enviado e o atendimento continua encerrado; quando o cliente responder, ele volta ao Aguardando neste Setor."*

🔲 Para finalizar, clique em **Salvar**.

## O remarketing no atendimento encerrado

Quando o prazo da tag vence com o atendimento já encerrado, o fluxo do remarketing é enviado ao cliente e o atendimento **continua encerrado**: ele não volta para o **Aguardando** só por causa do remarketing.

O atendimento volta ao **Aguardando**, sem atendente, quando o cliente responde à mensagem do remarketing, no Setor escolhido em **Setor do atendimento reaberto**.

No envio, a conversa ganha uma nota, só para a equipe, que conta o que aconteceu: qual tag venceu, qual fluxo foi enviado e em que Setor o atendimento volta quando o cliente responder. Por exemplo: *"🏷️ Remarketing: a tag "Aguardando retorno" venceu e o fluxo "Recuperação" foi enviado ao cliente. O atendimento continua encerrado; quando o cliente responder, ele volta ao Aguardando no Setor "Vendas"."* A nota aparece mesmo com **Registrar Logs de Ação dos Atendimentos?** em **Não**.

O administrador acompanha cada remarketing no menu **Logs de Remarketing**. O envio aparece como **Disparado**, e o envio para um atendimento encerrado traz a explicação *"Disparo silencioso: o atendimento … fica encerrado até o contato responder."* O remarketing que não foi enviado aparece com o motivo, que também dá para escolher no filtro **Motivo**: com o template numa conexão que não é da API oficial, **Conexão sem template (não é da API oficial)**; com o contato bloqueado para o remarketing na **Blacklist**, **Contato na blacklist**. Nas palavras da tela, *"Os registros são apagados automaticamente depois de 48 horas."*

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Se remover a tag antes do tempo, o fluxo é enviado?** Não. Se você adicionar a tag "10min" e removê-la após 5 minutos, o gatilho é cancelado e o fluxo não é ativado.
>
> **Tirei a tag e coloquei de novo. O prazo recomeça?** Sim. O prazo conta da última vez que a tag foi colocada, e o fluxo é enviado uma vez só.
>
> **Isso funciona para tags marcadas manualmente ou por automação?** Funciona para qualquer marcação, seja manualmente pelo atendente ou automaticamente por outro processo do sistema, com o atendimento aberto ou já encerrado.
>
> **O atendimento foi encerrado antes do prazo do remarketing. O fluxo é enviado?** Sim. A tag de atendimento, colocada à mão pelo atendente ou pelo fluxo, dispara mesmo com o atendimento encerrado: o fluxo do remarketing é enviado e o atendimento continua encerrado até o cliente responder. Com a resposta, ele volta ao **Aguardando**, sem atendente, no Setor escolhido em **Setor do atendimento reaberto**. A tag do tipo **Encerramento**, escolhida na hora de encerrar, também dispara: o fluxo do remarketing é enviado e o atendimento continua encerrado.
>
> **Em que Setor o atendimento volta quando o cliente responde ao remarketing?** No Setor escolhido no campo **Setor do atendimento reaberto**, na aba **Remarketing** da tag. Escolha o Setor da equipe que deve receber o cliente de volta.
>
> **O remarketing num atendimento encerrado traz a conversa de volta para a equipe?** Não na hora do envio. O fluxo do remarketing é enviado e o atendimento continua encerrado; ele volta ao **Aguardando** quando o cliente responde.
>
> **Como a equipe sabe que o remarketing foi enviado para um atendimento encerrado?** Pela nota que a conversa ganha no envio, só para a equipe: ela diz qual tag venceu, qual fluxo foi enviado e em que Setor o atendimento volta quando o cliente responder. O menu **Logs de Remarketing** também registra o envio como **Disparado**.
>
> **O remarketing da tag pode enviar um template da API oficial do WhatsApp?** Pode: na aba **Remarketing** da tag, em **O que enviar**, escolha **Um template aprovado (API Oficial)** e o template em **ESCOLHER TEMPLATE**. Nas palavras da tela, ele é enviado pela API oficial do WhatsApp mesmo fora da janela de 24 horas; nas outras conexões, não é enviado, e o registro do remarketing diz por quê.
>
> **O remarketing da tag não foi enviado e o motivo é Contato na blacklist. Por quê?** O contato está na **Blacklist** com um bloqueio que inclui o remarketing, e o fluxo não é enviado a ele. A linha do menu **Logs de Remarketing** diz o tipo do bloqueio, como *Ignorado – blacklist (só disparos)*. Para o contato voltar a receber, o bloqueio precisa ser alterado ou desfeito no menu **Blacklist**.
>
> **Posso ter vários remarketings ao mesmo tempo?** Sim. Um mesmo cliente pode ter a tag "Boleto Pendente" (que dispara em 1 dia) e a tag "Cliente VIP" (que dispara em 1 mês). Os cronômetros rodam em paralelo.
>
> **O fluxo substitui o atendimento atual?** Sim. Se o cliente estiver conversando com um atendente e o remarketing disparar, o robô pode “atropelar” a conversa. Porém o atendimento continua em **Atendendo**.
>
> **Por que alguns blocos não funcionam no fluxo do Remarketing de Tag?** Alguns blocos só funcionam com a conversa no **Aguardando**. Se o Remarketing de Tag for acionado com o atendimento em **Atendendo**, esses blocos podem travar a automação.
>
> Você pode utilizar o bloco **Trocar Fluxo** em seu fluxo atual, para que a conversa seja direcionada para o **Aguardando**, onde os blocos funcionam corretamente. **Atenção**: tenha em mente que a conversa sairá do atendimento de sua equipe.

> **[ERROS]**
>
> #### Erros Comuns
>
> **"Escolha o template que o remarketing envia.":** a tag está com **Um template aprovado (API Oficial)** em **O que enviar**, sem template escolhido. **Solução:** clique em **ESCOLHER TEMPLATE** e escolha o template, ou volte para **Um fluxo de automação**.
>
> **"Nenhuma conexão WhatsApp Oficial disponível!":** a janela do template não acha conexão da API oficial do WhatsApp na empresa. **Solução:** o template só é enviado por uma conexão da API oficial; sem ela, use **Um fluxo de automação**.
