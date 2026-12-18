# - Visão Geral MCP (assistentes de IA)

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/visao-geral-mcp-assistentes-de-ia
- **Categoria:** Recursos
- **Menu:** Configurações › Integrações e segurança em Configurações › - Visão Geral MCP (assistentes de IA)

---

🧩 A seção **MCP (assistentes de IA)** reúne o que liga assistentes de IA aos dados da empresa: o endereço que se cola no assistente, os acessos de cada pessoa e os servidores MCP que a IA do atendimento consulta. Duas páginas completam a seção, o **Guia do MCP** e a **Atividade do MCP**.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Integrações e segurança**.
>
> ➡️ Desça até a seção **MCP (assistentes de IA)**.
>
> ➡️ Clique em **Abrir o guia do MCP** para os passos de cada assistente, ou em **Ver a atividade e as aprovações** para acompanhar o que os assistentes fizeram.

## O que a seção mostra, de cima para baixo

🔘 **Apresentação:** explica que cada token age como um usuário e o que ele faz com e sem **Pode agir**: *"Sem "Pode agir", o token só lê: atendimentos, conversas, contatos, tarefas, oportunidades e reservas. Com "Pode agir", ele também responde clientes e cuida dos cadastros."* Explica também que, para conectar pelo login, basta adicionar um conector personalizado com o endereço do servidor MCP.

🔘 **Abrir o guia do MCP** e **Ver a atividade e as aprovações:** abrem as duas páginas da seção.

🔘 **Endereço do servidor MCP:** o endereço que se cola no assistente, com o botão de copiar ao lado. É o mesmo para toda a equipe: quem define o que o assistente vê é o login ou o token de cada pessoa.

🔘 **Segurança:** as opções que protegem o acesso dos assistentes, **Só aceitar o MCP conectado com login**, **Validade máxima dos tokens novos** e **Avisar quando um token for usado de um endereço novo**, explicadas logo abaixo.

🔘 **Gerar token:** o formulário que cria um acesso para um usuário da equipe, com **Nome do token**, **Usuário**, **Pode agir**, **Definir limites para este token** e **Validade**.

🔘 **A lista de acessos:** cada token e cada assistente conectado pelo login, com as colunas **Nome**, **Usuário**, **Origem**, **Pode**, **Limites**, **Token**, **Último uso**, **Usos** e **Situação**, e os botões **Limites** e **Revogar** em cada linha.

🔘 **Servidores MCP da empresa (para a IA do atendimento):** os servidores que a IA que responde os clientes consulta, cada um com **Testar**, **Editar** e **Remover**, e o botão **Adicionar servidor**.

No mesmo filtro **Integrações e segurança**, no card dos webhooks, fica o campo **Webhook do MCP**, que avisa o seu sistema do que os assistentes fazem.

## A Segurança do MCP

O bloco **Segurança** fica entre o **Endereço do servidor MCP** e o formulário do token. Nas palavras da tela: *"Camadas a mais de proteção para o acesso dos assistentes de IA. Tudo vem desligado: o que já está em uso continua igual até você ligar."* Cada mudança grava na hora, sem botão de salvar, e a tela confirma *"Segurança do MCP salva."*

🔘 **Só aceitar o MCP conectado com login:** os tokens gerados na seção param de valer, e cada pessoa conecta o assistente pelo login. Antes de ligar, a janela **Só aceitar o MCP conectado com login?** diz quantos tokens param na hora e pede para reconectar os assistentes pelo login de cada pessoa. Ligada, a **Situação** de cada token mostra *"Sem efeito: a empresa só aceita o MCP com login"*, e o assistente conectado pelo login continua **Ativo**. Desligada, os tokens voltam a valer.

🔘 **Validade máxima dos tokens novos:** **Sem máximo**, **30 dias**, **60 dias**, **90 dias**, **180 dias** ou **365 dias**. O token gerado depois da escolha nasce com validade, e os que já existem não mudam. Sem nada escolhido, o campo mostra **Sem máximo**.

🔘 **Avisar quando um token for usado de um endereço novo:** quando um token gerado na seção é usado de um endereço de rede que ele nunca tinha usado, os administradores recebem no sino **MCP: token usado de um endereço novo**. O primeiro uso de um token não gera aviso. Nas palavras da tela: *"O conector com login não entra: ele vem dos servidores do Claude e do ChatGPT, que trocam de endereço."*

## O Guia do MCP

A página **Guia do MCP: assistentes de IA na sua empresa** explica o MCP para quem vai usar: o endereço do servidor, como conectar em cada assistente, o que cada acesso permite, as ferramentas, exemplos de pedidos, como combinar com outros conectores, o webhook e a segurança. O guia não tem item no menu: abre pelo botão **Abrir o guia do MCP**.

## A Atividade do MCP

A página **Atividade do MCP** tem duas abas: **Atividade**, com o que os assistentes fizeram pela empresa, e **Aguardando aprovação**, com o que eles prepararam para o cliente e espera alguém da equipe. A página também não tem item no menu: abre pelo botão **Ver a atividade e as aprovações**.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Não acho o Guia do MCP nem a Atividade do MCP no menu. Onde ficam?** As duas páginas não têm item no menu. Abra pelos botões **Abrir o guia do MCP** e **Ver a atividade e as aprovações**, na seção **MCP (assistentes de IA)**, no menu **Configurações  ›  Opções  ›  Integrações e segurança**.
>
> **Abri as Opções e a seção MCP (assistentes de IA) não aparece.** A seção só aparece com o filtro **Integrações e segurança** escolhido no topo das Opções. Escolha o filtro e desça a página.
>
> **O Endereço do servidor MCP muda de uma pessoa para outra?** Não. O **Endereço do servidor MCP** é o mesmo para toda a equipe; o login ou o token de cada pessoa é que decide o que o assistente vê e faz.
>
> **Quem recebe o aviso de token do MCP usado de um endereço novo?** Os administradores da empresa, no sino, com o título **MCP: token usado de um endereço novo**, o nome do token, o começo dele e o endereço. O aviso só existe com **Avisar quando um token for usado de um endereço novo** ligado, no bloco **Segurança**.
