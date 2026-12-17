# Webhooks e integrações em Configurações

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/webhooks-e-integracoes-em-configuracoes
- **Categoria:** Recursos
- **Menu:** Configurações › Integrações e segurança em Configurações › Webhooks e integrações em Configurações

---

🧩 A seção **Webhooks e integrações** guarda os endereços que recebem, por webhook, os avisos do que acontece na empresa. A primeira opção decide se o status das mensagens vai ao webhook da conexão; cada campo seguinte recebe um tipo de evento, e alguns só aparecem quando o recurso correspondente está disponível no seu plano.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Integrações e segurança**, seção **Webhooks e integrações**.
>
> ➡️ Na primeira opção, escolha **Sim** ou **Não** para o envio do status das mensagens ao webhook da conexão.
>
> ➡️ Cole, no campo do tipo de evento que interessa, o endereço do seu sistema que vai receber os avisos.
>
> ➡️ Nos campos que têm o botão **SALVAR** logo abaixo, clique nele para gravar o endereço.

## Os campos, na ordem da tela

🔘 **Enviar o status das mensagens (enviada, entregue, lida, falhou) ao webhook da conexão?** **Sim** ou **Não**. Nas palavras da tela: *"Sim: a cada mudança de status de uma mensagem da API Oficial, o webhook e o webhook B da conexão recebem o evento message.update, com o mesmo messageId que a API devolveu no envio e, na falha, o erro da Meta. Não: nada muda para quem já usa o webhook."*

🔘 **Eventos de Mensagens Internas**, **Eventos de Usuários**, **Eventos de TAG** e **Eventos de CRM:** os endereços que recebem, por webhook, os eventos de cada tipo.

🔘 **Webhook do PDV (recebe os eventos de pedidos, pagamentos, caixa e estoque):** se disponível no seu plano, o endereço que recebe os eventos do PDV. Nas palavras da tela: *"Deixe em branco para não enviar. O aviso vai assinado com o token da empresa (cabeçalho X-Assinatura-Pdv)."* Grave o endereço no botão **SALVAR**, logo abaixo. Embaixo do botão, a linha **Eventos enviados** lista o nome de cada evento que o endereço recebe, a começar por `pedido-criado`, `pedido-alterado` e `pedido-confirmado`.

🔘 **Webhook de Projetos (recebe os eventos dos projetos, colunas, tarefas e modelos):** se disponível no seu plano, o endereço que recebe os eventos dos projetos. Nas palavras da tela: *"Deixe em branco para não enviar. O aviso vai assinado com o token da empresa (cabeçalho X-Assinatura-Projetos)."* Grave o endereço no botão **SALVAR**, logo abaixo. Embaixo do botão, a linha **Eventos enviados** lista o nome de cada evento que o endereço recebe, a começar por `projeto-criado`, `projeto-alterado` e `projeto-removido`.

🔘 **Webhook de e-mail (recebe o e-mail que chega e o que sai pelas contas da empresa):** se disponível no seu plano, o endereço que recebe os eventos dos e-mails das contas da empresa. Nas palavras da tela: *"Deixe em branco para não enviar. Só avisa o e-mail recebido com até 48 horas (a caixa antiga não dispara a automação). O aviso vai assinado com o token da empresa (cabeçalho X-Assinatura-Email)."* Grave o endereço no botão **SALVAR**, logo abaixo. Embaixo do botão, a tela lista: *"Eventos enviados: email-recebido, email-enviado, email-excluido, email-arquivado, email-lido, email-nao-lido."*

🔘 **Webhook do MCP (recebe o que os assistentes de IA fazem pela empresa):** se disponível no seu plano, o endereço que recebe os avisos do que os assistentes de IA fazem pela empresa. Nas palavras da tela: *"Deixe em branco para não enviar. Avisa o token gerado ou revogado, o assistente conectado ou desconectado e cada ação do agente (a ferramenta, o alvo e quem autorizou). O aviso vai assinado com o token da empresa (cabeçalho X-Assinatura-Mcp) e nunca leva o token."* Grave o endereço no botão **SALVAR**, logo abaixo. Embaixo do botão, a tela lista: *"Eventos enviados: token-criado, token-revogado, conexao-autorizada, conexao-revogada, acao-executada, plataforma-alterada, token-limites-alterados, aprovacao-pedida, aprovacao-decidida, ferramenta-externa-chamada."*

🔘 **Webhook do Live Shopping:** se disponível no seu plano, o endereço que recebe os avisos das lives do **Live Shopping**. Nas palavras da tela: *"Recebe as lives, quem entrou, as mensagens, cada interesse e a mensagem do WhatsApp enviada."* Grave o endereço no botão **SALVAR** do campo, e a tela confirma *"Webhook do Live Shopping salvo."* Embaixo, a linha **Eventos:** lista o nome de cada evento que o endereço recebe, a começar por `live-criada`, `live-alterada` e `live-removida`.

🔘 **Webhook das videochamadas sem contato:** se disponível no seu plano, o endereço que recebe os avisos das salas da página **Videochamadas e vídeos**, as videochamadas e os vídeos gravados sem atendimento. Nas palavras da tela: *"Recebe a sala aberta e encerrada, a gravação concluída com o endereço do vídeo, a transcrição e o link público."* Logo abaixo, a tela completa: *"Os mesmos eventos da videochamada do atendimento, com o nome da sala."* Grave o endereço no botão **SALVAR** do campo, e a tela confirma *"Salvo."*

🔘 **Webhook da Blacklist:** se disponível no seu plano, o endereço que recebe os avisos da **Blacklist**, a lista de números bloqueados da empresa. Nas palavras da tela: *"Recebe os números bloqueados, alterados e desbloqueados, cada tentativa de contato ignorada e as importações."* Grave o endereço no botão **SALVAR** do campo, e a tela confirma *"Webhook da Blacklist salvo."* Embaixo, a tela lista: *"Eventos: numero-bloqueado, bloqueio-alterado, numero-desbloqueado, tentativa-ignorada, importacao-concluida, envio-ignorado, bloqueio-expirado, lote-concluido"*. Os três últimos são o envio automático que o bloqueio barrou, o bloqueio que chegou ao fim do prazo e o lote de números bloqueados ou desbloqueados pela API.

🔘 **Webhook do atendente afastado:** o endereço que recebe os avisos das férias e dos afastamentos da equipe. Nas palavras da tela: *"Recebe o afastamento marcado, alterado, encerrado e excluído, e cada atendimento que a plataforma tratou sozinha (nota, resposta, transferência, aviso e falhas)."* Grave o endereço no botão **SALVAR** do campo, e a tela confirma *"Webhook do atendente afastado salvo."* Embaixo, a tela lista: *"Eventos: afastamento-marcado, afastamento-alterado, afastamento-encerrado, afastamento-excluido, atendimento-tratado, atendimentos-transferidos"*.

🔘 **Webhook do recesso:** o endereço que recebe os avisos do **Recesso da empresa**, a mensagem automática das férias coletivas, do fim de ano e dos feriados prolongados. Nas palavras da tela: *"Recebe o recesso ligado, alterado ou desligado e cada mensagem de recesso enviada a um cliente."* Grave o endereço no botão **SALVAR** do campo. Embaixo, a tela lista: *"Eventos: recesso-alterado, recesso-mensagem-enviada"*.

🔘 **Webhook do GPT Actions:** se disponível no seu plano, o endereço que recebe cada disparo do **GPT Actions**, o recurso em que a IA trabalha uma mensagem enviada pela equipe e entrega o resultado onde a ação manda. Nas palavras da tela: *"Recebe cada disparo do GPT Actions: a mensagem, o que a IA respondeu e o que cada ação fez."* Grave o endereço no botão **SALVAR** do campo, e a tela confirma *"Webhook do GPT Actions salvo."* Embaixo, a tela lista: *"Eventos: gpt-action-executada"*.

🔘 **Webhook da avaliação:** se disponível no seu plano, o endereço que recebe os avisos da avaliação dos atendimentos pela IA. Nas palavras da tela: *"Recebe: atendimento-avaliado, avaliacao-falhou, aula-gerada, alerta-da-avaliacao, contato-fora-da-avaliacao, contato-de-volta-na-avaliacao"*. Grave o endereço no botão **SALVAR**, logo abaixo.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Os avisos do Webhook do PDV, do Webhook de Projetos, do Webhook de e-mail e do Webhook do MCP chegam assinados?** Sim. Pela própria tela, eles vão assinados com o token da empresa, cada um no seu cabeçalho: `X-Assinatura-Pdv`, `X-Assinatura-Projetos`, `X-Assinatura-Email` e `X-Assinatura-Mcp`.
>
> **O botão SALVAR do Webhook do Live Shopping, do Webhook das videochamadas sem contato, do Webhook da Blacklist, do Webhook do atendente afastado, do Webhook do recesso ou do Webhook do GPT Actions fica desativado. Por quê?** O endereço precisa começar com `http://` ou `https://` e não pode ter espaço. Enquanto não estiver assim, o campo fica em vermelho e a tela avisa *"Use um endereço http:// ou https:// sem espaços."* Para tirar o endereço, apague o campo e clique em **SALVAR**.
>
> **Onde fica o Token de Validação, que incorpora a tela de um atendimento em outro sistema?** Na mesma aba, seção **Segurança**: menu **Configurações  ›  Opções  ›  Integrações e segurança**.
