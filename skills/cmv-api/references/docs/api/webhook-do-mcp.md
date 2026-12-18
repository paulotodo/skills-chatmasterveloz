# Webhook do MCP

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/webhook-do-mcp
- **Categoria:** APIs
- **Menu:** Webhooks › Webhook do MCP

---

🧩 O seu sistema precisa saber, na hora, quando alguém gera um token do MCP, quando um assistente se conecta ou quando ele responde um cliente pela empresa? O **Webhook do MCP** envia um aviso para um endereço seu a cada coisa que os assistentes de IA fazem pela empresa.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Integrações e segurança** e encontre o campo **Webhook do MCP**, no card dos webhooks.
>
> ➡️ Cole o endereço do seu sistema, começando com `https://`.
>
> ➡️ Clique em **SALVAR**. A tela confirma *"Webhook do MCP salvo."*

## O campo

🔘 **Webhook do MCP (recebe o que os assistentes de IA fazem pela empresa):** o endereço que recebe os avisos. Nas palavras da tela: *"Deixe em branco para não enviar. Avisa o token gerado ou revogado, o assistente conectado ou desconectado e cada ação do agente (a ferramenta, o alvo e quem autorizou). O aviso vai assinado com o token da empresa (cabeçalho X-Assinatura-Mcp) e nunca leva o token."*

Com `http://`, com espaço ou apontando para a rede interna, o endereço é recusado: *"Use um endereço que comece com https://, sem espaços, e que não aponte para a rede interna."*

Embaixo do botão, a linha **Eventos enviados** lista o nome de cada aviso.

## Os avisos

O **Guia do MCP** descreve cada um:

➡️ **`token-criado`:** um token foi gerado no painel (de quem é, o que pode e quem gerou).

➡️ **`token-revogado`:** um token do painel foi revogado.

➡️ **`token-limites-alterados`:** os limites de um token mudaram (Setores, Conexões, teto de mensagens, horário ou aprovação).

➡️ **`token-endereco-novo`:** um token gerado no painel foi usado de um endereço de rede que ele nunca tinha usado (o token, pelo começo, e o endereço), com o aviso de endereço novo ligado.

➡️ **`seguranca-alterada`:** um administrador mudou a segurança do MCP (só com login, validade máxima dos tokens, aviso de endereço novo): como ficou e quem mudou.

➡️ **`conexao-autorizada`:** um assistente foi conectado pelo login, com o nome dele e quem autorizou.

➡️ **`conexao-revogada`:** um assistente foi desconectado, pelo painel ou por ele mesmo.

➡️ **`acao-executada`:** o assistente fez algo pela empresa — a ferramenta, o alvo, se deu certo e quem autorizou.

➡️ **`aprovacao-pedida`:** o assistente preparou algo para o cliente e espera a aprovação de alguém da equipe.

➡️ **`aprovacao-decidida`:** alguém aprovou ou recusou o que o assistente preparou, e se deu certo.

➡️ **`ferramenta-externa-chamada`:** a IA do atendimento usou uma ferramenta de um servidor MCP da empresa — qual, em que atendimento e se deu certo.

➡️ **`plataforma-alterada`:** na gestão da plataforma, o assistente mudou uma empresa, um plano ou um usuário.

## Como o aviso chega

Pelo **Guia do MCP**, cada aviso chega em `POST`, com o corpo em JSON e o nome do evento no campo `evento`. O evento também vem no cabeçalho `X-Mcp-Evento`.

➡️ **Assinatura:** o cabeçalho `X-Assinatura-Mcp` traz `sha256=` e o HMAC-SHA256 do corpo, calculado com o **Token da Empresa**. Confira a assinatura antes de confiar no aviso.

➡️ **Sem o token:** o aviso nunca leva o token, só o começo dele, o nome, de quem é e o que pode fazer.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Como sei que o aviso do Webhook do MCP veio mesmo da plataforma?** Pela assinatura: calcule o HMAC-SHA256 do corpo com o **Token da Empresa** e compare com o valor do cabeçalho `X-Assinatura-Mcp`, depois do `sha256=`.
>
> **O aviso do Webhook do MCP traz o token do assistente?** Não. O aviso leva só o começo do token, o nome, de quem é e o que pode fazer.
>
> **Posso usar um endereço http no Webhook do MCP?** Não. O endereço precisa começar com `https://`, sem espaços, e não pode apontar para a rede interna.
