# Avise-me

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/avise-me
- **Categoria:** Recursos
- **Menu:** Atendimento Otimizado › Avise-me

---

🧩 Sua equipe demora a ver que um cliente chegou porque não está olhando a tela? O **Avise-me** envia um aviso para o WhatsApp pessoal dos usuários de um Setor sempre que uma conversa chega a ele e fica em **Aguardando**, venha a conversa de qualquer canal.

Ideal para:

☑️ **Agilidade:** avisa a equipe no momento em que o cliente entra em **Aguardando**.

☑️ **Visibilidade total:** garante que todos os usuários do Setor saibam que há um atendimento pendente.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Cadastre o **Telefone** de cada usuário que vai receber o aviso.
>
> ➡️ Escreva o texto do aviso em **Mensagem de Notificação Externa**, no menu **Configurações  ›  Opções  ›  Automação**, seção **Mensagens automáticas**.
>
> ➡️ Ligue **Notificar Operador no WhatsApp** no Setor, no menu **Setores & Chatbot  ›  editar o Setor**.

## Como cadastrar o telefone do usuário

Acesse o menu **Equipe  ›  editar o usuário  ›  aba Geral**

🔘 **Telefone:** o WhatsApp pessoal do usuário, só com números, sem traço nem espaço: DDI + DDD + número — por exemplo, 5511912345678.

⚠️ Para DDD acima de 30, escreva o número com **8 dígitos**; para DDD abaixo de 30, com **9 dígitos**.

Cada usuário também pode cadastrar o próprio telefone: no menu do usuário, no canto superior direito, clique em **Perfil**. Abre a mesma janela **Editar Usuário**, com o campo **Telefone** na aba **Geral**.

![Cadastro do usuário com o campo Telefone](https://clihelper.chatmasterveloz.com/docs-imagem/24946-perfil-editar.jpg)

## Como escrever o texto do aviso

Acesse o menu **Configurações  ›  Opções  ›  Automação**

🔘 **Mensagem de Notificação Externa:** na seção **Mensagens automáticas**, o texto que os usuários recebem no WhatsApp — por exemplo, *"Existe atendimento aguardando sua atenção na plataforma."* O texto vale para toda a empresa.

![Campo Mensagem de Notificação Externa em Configurações](https://clihelper.chatmasterveloz.com/docs-imagem/24946-avise-me-mensagem.jpg)

🔘 **Variáveis disponíveis:** logo abaixo do campo, as mesmas variáveis das Respostas Rápidas, como **Primeiro Nome**, **Protocolo**, **Setor** e **Conexão**. Clique na variável e ela entra no ponto do cursor.

🔘 **Incluir um resumo do atendimento feito pela IA:** a opção logo abaixo das variáveis. Nas palavras da tela: *"Quem recebe já sabe quem é o cliente e o que ele quer antes de abrir o atendimento. Use a variável Resumo do atendimento para escolher onde ele entra; sem ela, vai no fim da mensagem. Usa o provedor de IA da empresa."* Sem a variável, o resumo chega no fim do aviso, depois de uma linha em branco, com o título *Resumo do atendimento (IA):*. Com a variável no texto, o resumo entra no lugar dela.

## Como ligar o Avise-me no Setor

Acesse o menu **Setores & Chatbot  ›  editar o Setor**

🔘 **Notificar Operador no WhatsApp:** ligado. A partir daí, cada conversa que chega ao Setor e fica em **Aguardando** — o cliente que escolheu o Setor no menu, o que entrou direto pela Conexão que tem só esse Setor, a conversa que um colega transferiu para ele e o cliente que parou no menu e foi levado ao Setor pela regra **Após** e **Mover** da Conexão — gera o aviso para todos os usuários com acesso ao Setor que têm **Telefone** cadastrado. O aviso vale para os atendimentos de todos os canais: os do WhatsApp avisam pela própria Conexão; os dos outros canais, pela conexão de avisos do perfil do usuário, pela Conexão padrão do usuário ou pela Conexão padrão da empresa.

![Opção Notificar Operador no WhatsApp no cadastro do Setor](https://clihelper.chatmasterveloz.com/docs-imagem/24946-avise-me-notificar.jpg)

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Quem recebe o aviso do Avise-me?** Todos os usuários com acesso ao Setor que têm **Telefone** cadastrado — atendentes e supervisores, estejam on-line ou off-line na plataforma.
>
> **O Avise-me depende do rodízio de atendimento?** Não. O aviso é enviado quando a conversa chega ao Setor e fica em **Aguardando**. Ligado no Setor de destino de um rodízio, o **Notificar Operador no WhatsApp** também avisa quando a conversa chega ao atendente sorteado.
>
> **O Avise-me avisa a conversa transferida para o Setor, ou a que a Conexão leva para ele pelo Após e Mover?** Avisa. A conversa que um colega transfere para o Setor e a do cliente que parou no menu e foi levado ao Setor pela regra **Após** e **Mover** da Conexão geram o aviso ao chegar em **Aguardando**, como a do cliente que escolheu o Setor no menu e a que entra direto pela Conexão que tem só esse Setor.
>
> **O Avise-me avisa a conversa que chega fora do horário do Setor?** Avisa, quando a opção **Abrir Atendimentos Fora do Expediente?** está em **Sim**, no menu **Configurações  ›  Opções  ›  Geral**, seção **Gerenciamento de Expediente**: a conversa fica em **Aguardando** no Setor fechado e gera o aviso como qualquer outra — inclusive de madrugada.
>
> **Onde mudo o texto do aviso do Avise-me?** Em **Mensagem de Notificação Externa**, no menu **Configurações  ›  Opções  ›  Automação**, seção **Mensagens automáticas**.
>
> **Dá para pôr o nome do cliente e o protocolo no aviso do Avise-me?** Dá. A **Mensagem de Notificação Externa** aceita as variáveis das Respostas Rápidas, como **Primeiro Nome**, **Protocolo** e **Setor**, que ficam logo abaixo do campo, no menu **Configurações  ›  Opções  ›  Automação**, seção **Mensagens automáticas**.
>
> **O aviso do Avise-me pode trazer um resumo do atendimento?** Pode, com a opção **Incluir um resumo do atendimento feito pela IA**, logo abaixo da **Mensagem de Notificação Externa**. Nas palavras da tela, o resumo usa o provedor de IA da empresa e, sem a variável **Resumo do atendimento (IA)** no texto, vai no fim da mensagem.
>
> **O Avise-me avisa os atendimentos que chegam por outros canais, além do WhatsApp?** Avisa. O aviso vale para os atendimentos de todos os canais: os do WhatsApp avisam pela própria Conexão, e os dos outros canais, pela conexão de avisos do perfil do usuário, pela Conexão padrão do usuário ou pela Conexão padrão da empresa.
>
> **O usuário não recebeu o aviso do Avise-me. O que conferir?** Se o **Notificar Operador no WhatsApp** está ligado no Setor, se o usuário tem acesso a esse Setor e se o **Telefone** dele está preenchido só com números, no padrão DDI + DDD + número.
