# - Servidores MCP da Empresa

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/servidores-mcp-da-empresa
- **Categoria:** Recursos
- **Menu:** Configurações › Integrações e segurança em Configurações › - Servidores MCP da Empresa

---

🧩 A IA que responde os seus clientes pode consultar os sistemas da empresa — um ERP, uma agenda, um estoque — por um servidor MCP que esses sistemas oferecem. Com o servidor cadastrado, a IA busca a resposta no sistema na hora da conversa, em vez de depender só do que está escrito no prompt.

Ideal para:

☑️ **Consulta de estoque e preço:** a IA responde se o produto tem e quanto custa, pelo sistema da loja.

☑️ **Agenda de horários:** a IA consulta os horários livres no sistema de agenda da empresa.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Integrações e segurança** e desça até **Servidores MCP da empresa (para a IA do atendimento)**.
>
> ➡️ Clique em **Adicionar servidor**, preencha **Nome**, **Endereço do servidor MCP** e **Token de acesso**, escolha os prompts e clique em **SALVAR**.
>
> ➡️ No card do servidor, clique em **Testar**; depois, em **Editar**, marque as ferramentas que a IA pode usar e clique em **SALVAR**.

## Como cadastrar um servidor

🔘 **Nome:** o nome que identifica o sistema, por exemplo *"ERP da loja"*.

🔘 **Endereço do servidor MCP:** *"O endereço que o seu sistema informa para conectar por MCP (transporte HTTP)."* Precisa começar com `https://`, sem espaços, e não pode apontar para a rede interna.

🔘 **Token de acesso:** *"Vai no cabeçalho Authorization: Bearer. Fica guardado e nunca é mostrado de novo."* Ao editar, o campo mostra *"•••••••• (guardado — deixe em branco para manter)"*.

🔘 **Usar só nestes prompts de IA:** os prompts que usam o servidor. *"Em branco: todos os prompts de IA da empresa usam este servidor."*

🔘 **Ligado:** desmarcado, a IA deixa de usar o servidor, e o card mostra **(desligado)** ao lado do nome.

## Testar e escolher as ferramentas

O botão **Testar** fica no card do servidor, depois de salvar. O resultado aparece no card: *"Último teste: conectado, 47 ferramenta(s)."*, com o número que o servidor ofereceu, ou *"Último teste falhou:"* com o motivo. Antes do primeiro teste, o card diz *"Ainda não testado."*

Testado o servidor, o botão **Editar** passa a mostrar a lista **Ferramentas que a IA pode usar**, cada uma com o nome e a descrição que o sistema informa. *"Marque as que a IA pode usar. Nenhuma marcada: todas valem."*

⚠️ **Sem ferramenta marcada, a IA pode usar todas.** Marque só as que fazem sentido para o atendimento: o card passa a mostrar quantas foram permitidas, como *"1 ferramenta(s) permitida(s)"*.

## A IA usando o servidor

Com o servidor ligado e o prompt escolhido, a IA usa as ferramentas permitidas quando a pergunta do cliente pede um dado do sistema, e responde com o que a ferramenta devolveu. O que nenhuma ferramenta cobre, a IA responde que não tem a informação. Cada consulta da IA ao servidor fica registrada no **Registro de Atividades**.

## Remover um servidor

Clique em **Remover** no card. A janela pergunta *"Remover o servidor «nome»?"* e avisa: *"A IA deixa de usar as ferramentas dele na hora."* Com **OK**, a tela confirma *"Servidor removido."*

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Posso cadastrar o Claude ou o ChatGPT nos Servidores MCP da empresa?** Não. Os **Servidores MCP da empresa** são os sistemas que a IA do atendimento consulta. Para ligar o Claude ou o ChatGPT aos dados da empresa, o caminho é o contrário: o assistente se conecta ao **Endereço do servidor MCP** da seção.
>
> **Testei o servidor MCP e não aparece a lista de ferramentas na janela.** A lista aparece ao clicar em **Editar** depois do teste. O **Testar** fica no card, fora da janela.
>
> **O token do meu sistema aparece de novo ao editar o servidor?** Não. O token fica guardado e nunca é mostrado; deixe o campo em branco para manter o mesmo.
>
> **Quantos servidores MCP a empresa pode cadastrar?** Até 10. Com 10 cadastrados, a tela pede para remover um antes de adicionar outro.

> **[ERROS]**
>
> #### Erros Comuns
>
> **"O endereço do servidor MCP precisa ser https:// e de fora da rede interna":** o endereço começa com `http://` ou aponta para a rede interna. **Solução:** use o endereço `https://` que o seu sistema publica na internet.
>
> **"Último teste falhou: o servidor MCP não respondeu":** o endereço está errado ou o sistema está fora do ar. **Solução:** confira o endereço com quem cuida do sistema e teste de novo.
