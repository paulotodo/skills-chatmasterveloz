# Importar atendimentos

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/importar-atendimentos
- **Categoria:** Recursos
- **Menu:** Importar atendimentos

---

🧩 A empresa trocou de plataforma e o histórico ficou para trás? Quando um cliente antigo escreve, ninguém vê o que ele já conversou, o que pediu nem quem atendia, e abrir a plataforma antiga para cada conversa toma o dia de alguém.

O **Importar atendimentos** traz para cá o histórico de outra plataforma: os contatos, os atendimentos, as mensagens e os arquivos. A plataforma lê a exportação direto do armazenamento onde ela está, compatível com S3, com uma chave só de leitura. Nas palavras da tela, *"nada é alterado na origem"*.

O trabalho vai em etapas, e cada uma só aparece na tela depois da anterior: a origem e o teste de acesso, a análise do que há na exportação, o de-para, que liga cada conexão, departamento e atendente da plataforma antiga aos daqui, e a importação.

## Como a seção se organiza

⚡ **Visão Geral** — onde fica a ferramenta e o caminho inteiro, do começo ao fim.

⚡ **Uma etapa por artigo** — na ordem em que a tela as mostra.

## O que decidir antes de começar

➡️ **Onde está a exportação.** A exportação da plataforma antiga precisa estar num armazenamento compatível com S3, e a empresa precisa de uma chave de acesso só de leitura para ele.

➡️ **Para onde vai cada coisa.** Cada conexão, departamento e atendente da plataforma antiga é ligado a uma Conexão, a um Setor e a um usuário daqui. Vale cadastrar antes as Conexões, os Setores e a Equipe que vão receber o histórico.

➡️ **O atendente que já saiu.** Os atendimentos de quem não está mais na plataforma antiga podem ficar sem atendente ou ir para um usuário de histórico.

➡️ **A virada.** Se a plataforma antiga segue em uso até o dia da troca, dá para deixar de fora as mensagens criadas depois de um horário escolhido.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Quem da equipe faz a importação de atendimentos?** Só o administrador da empresa: o item **Importar atendimentos** aparece apenas no menu dele, na seção **Ferramentas**. Para o supervisor e o atendente, a tela não abre.
>
> **A importação de atendimentos altera alguma coisa na plataforma antiga?** Não. A tela pede uma chave só de leitura e, nas palavras dela, *"nada é alterado na origem"*.
>
> **Dá para importar o histórico em partes?** A análise pode ser feita de novo para os atendimentos que entraram na exportação depois, e, nas palavras da tela, *"importar de novo não duplica nada"*.
