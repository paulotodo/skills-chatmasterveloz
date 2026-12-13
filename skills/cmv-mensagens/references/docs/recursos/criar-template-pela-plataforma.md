# Criar Template pela Plataforma

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/criar-template-pela-plataforma
- **Categoria:** Recursos
- **Menu:** Conexões › WhatsApp Oficial › Criar Template pela Plataforma

---

🧩 Template é a mensagem aprovada pela Meta que a conexão oficial usa para iniciar uma conversa ou falar com o cliente fora da janela de atendimento. Ele pode ser criado sem sair da plataforma: o botão **NOVO TEMPLATE**, na **Gestão de Templates**, abre um assistente em três passos que monta o template e o envia para a análise da Meta.

Ideal para:

☑️ **Criação no mesmo lugar do atendimento:** O template nasce na conexão em que vai ser usado, sem abrir o Gerenciador do WhatsApp na Meta.

☑️ **Prévia antes do envio:** A **Prévia do modelo** mostra, ao lado dos campos, como a mensagem vai chegar ao cliente.

☑️ **Rascunho pela IA:** O **Sugerir com IA** monta o template a partir da descrição da mensagem, nas regras da Meta, para revisar antes do envio.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Conexões** e, no card da conexão oficial, clique em **Gestão de Templates**.
>
> ➡️ Clique em **NOVO TEMPLATE**, escolha a categoria e o tipo, e clique em **PRÓXIMO**.
>
> ➡️ Escreva o seu template nos campos, que começam vazios, ou descreva a mensagem em **Sugerir com IA**, e clique em **PRÓXIMO**.
>
> ➡️ Confira o resumo e clique em **ENVIAR PARA APROVAÇÃO**.

## Passo 1: Configurar modelo

Acesse o menu **Conexões**, clique em **Gestão de Templates** no card da conexão oficial e depois em **NOVO TEMPLATE**.

🔘 **Conexão WABA:** a conexão oficial onde o template vai existir. Cada conexão tem os seus templates: o mesmo texto precisa ser aprovado em cada número.

🔘 **MARKETING, UTILIDADE e AUTENTICAÇÃO:** as três abas são as categorias da Meta. **Utilidade** avisa sobre algo que o cliente já espera porque fez alguma coisa antes, como pedido confirmado ou fatura a vencer. **Marketing** chama a atenção para algo que a empresa quer mostrar, como promoção e novidade. **Autenticação** é o código de verificação.

🔘 **Tipo de mensagem:** dentro de cada aba, a tela pede o tipo. **Padrão** existe nas três abas: em Marketing e em Utilidade, é a mensagem com texto, mídia e botões; em Autenticação, é a mensagem do código de verificação. **Solicitação de permissões para ligação** pergunta ao cliente se a empresa pode ligar para ele pelo WhatsApp, em Marketing e em Utilidade. Só em Marketing aparecem **Catálogo**, que liga a mensagem ao catálogo de produtos, e **Detalhes do pedido**, para o cliente fazer o pagamento.

## Passo 2: Editar modelo

Em **Marketing** e em **Utilidade**, os campos deste passo começam vazios. O exemplo da categoria escolhida aparece só como dica dentro de **Cabeçalho**, **Corpo da mensagem** e **Rodapé**, e nenhum botão vem pronto. Enquanto os campos estão vazios, a **Prévia do modelo** mostra esse exemplo, com o aviso *"Exemplo desta categoria. Os campos começam vazios: preencha com a sua mensagem."*

A **Prévia do modelo** e o quadro **Este modelo é ideal para** acompanham a categoria escolhida no passo 1: em **Marketing**, *"Mensagens de boas-vindas, promoções, ofertas, cupons, boletins informativos, anúncios"*; em **Utilidade**, *"Notificações, lembretes, confirmações, atualizações de status"*; em **Autenticação**, *"Códigos de verificação, confirmações de login, alertas de segurança"*.

🔘 **Nome do template:** a identificação do template na lista e na hora de enviar. A tela converte o nome enquanto você digita: letra maiúscula vira minúscula, o acento sai e espaço vira sublinhado, então `Confirmação Pedido` vira `confirmacao_pedido`. O **PRÓXIMO** só libera com o nome e o **Corpo da mensagem** preenchidos.

🔘 **Idioma:** o idioma em que o texto foi escrito.

🔘 **Amostra de mídia:** opcional. **Nenhum**, **Imagem**, **Vídeo**, **Documento** ou **Localização**. Com **Imagem**, por exemplo, aparece o botão para escolher o arquivo, e o **Cabeçalho** passa a ser a imagem, no lugar do texto.

🔘 **Cabeçalho:** a linha de destaque no topo da mensagem. O campo aceita até 60 caracteres.

🔘 **Corpo da mensagem:** o texto principal, com até 1.024 caracteres. As variáveis `{{1}}`, `{{2}}` marcam o que muda a cada envio, como o nome do cliente ou o número do pedido.

🔘 **Exemplo para variável:** para cada variável escrita no corpo, a tela abre um campo de exemplo, e é esse exemplo que a Meta lê na aprovação. Use um valor realista e inventado, como um nome ou um número de pedido, nunca o dado de um cliente de verdade.

🔘 **Rodapé:** uma linha discreta no fim da mensagem, com até 60 caracteres.

🔘 **Botões:** nenhum botão vem pronto, e **ADICIONAR BOTÃO** inclui cada um. Cada botão tem um **Tipo** (**Resposta rápida**, **URL** ou **Telefone**) e o **Texto do botão**. O tipo **URL** pede também o endereço, e o tipo **Telefone**, o número. O **Texto do botão** aceita até 25 caracteres, e o contador logo abaixo do campo mostra quantos já foram usados, como *"0/25 caracteres"*.

### Sugerir com IA

No topo do passo **Editar modelo**, o bloco **Sugerir com IA** monta o template a partir de uma descrição da mensagem. A tela explica: *"Escreva o que você quer mandar e a IA da empresa monta o template nas regras da Meta: categoria, cabeçalho, corpo, rodapé e botões."* O bloco aparece em **Marketing** e em **Utilidade**, se disponível no seu plano; na **Autenticação**, não.

Descreva no campo do bloco o que a mensagem precisa dizer, como no exemplo da tela: *"avisar o cliente que o pedido saiu para entrega, com o número do pedido e um botão para falar com a gente"*. Clique em **SUGERIR TEMPLATE**, que só libera com o campo preenchido. Em alguns segundos, a tela avisa *"Template sugerido. Revise e ajuste antes de enviar."* e preenche o formulário.

O **Sugerir com IA** preenche o **Nome do template**, a categoria, o **Cabeçalho**, o **Corpo da mensagem** com as variáveis e o exemplo de cada uma, o **Rodapé** e os **Botões**. Abaixo do bloco, a IA deixa uma observação curta sobre a mensagem. A categoria pode mudar: um pedido de promoção vem como **Marketing**, mesmo com o passo 1 em **Utilidade**.

Nos botões de **Telefone** e de **URL**, a sugestão escreve o texto do botão e deixa o número e o endereço em branco, para você preencher com os da empresa.

A sugestão vem no idioma escolhido no campo **Idioma**, do mesmo passo: para um template em inglês, escolha o idioma antes de clicar em **SUGERIR TEMPLATE**. Um novo pedido no mesmo formulário traz outro modelo, com nome próprio, no lugar do anterior.

O **Sugerir com IA** não envia nada para a Meta: ele só preenche os campos. Como diz a tela, *"Revise tudo antes de enviar para aprovação."* Ajuste o que precisar e siga com **PRÓXIMO**.

### Na categoria Autenticação

Na **Autenticação**, o passo 2 tem um formulário próprio, e a tela avisa: *"Na Autenticação, a Meta escreve o texto: o código no corpo, o aviso de segurança e a validade. Cabeçalho, mídia e botões de resposta não são aceitos nesta categoria."* Ainda no passo 1, a recomendação da categoria resume o que dá para mudar: *"Aviso de segurança, validade do código e texto do botão de copiar o código"*.

Além do **Nome do template** e do **Idioma**, o formulário traz:

🔘 **Corpo da mensagem:** fixo, *"{{1}} é o seu código de verificação."* O `{{1}}` é o lugar do código, que a **Prévia do modelo** mostra como *123456*.

🔘 **Incluir o aviso de segurança:** vem marcada e acrescenta ao corpo *"Para sua segurança, não o compartilhe."* Desmarcada, a frase sai da prévia.

🔘 **Validade do código (minutos):** opcional, de 1 a 90 minutos, e aparece no rodapé. Com 10, a prévia mostra *"Este código expira em 10 minutos."*

🔘 **Texto do botão de copiar o código:** opcional, até 25 caracteres. Vazio, a Meta usa o texto padrão; o texto escrito aparece no botão da prévia, como *Copiar código*.

Não aparecem **Amostra de mídia**, **Cabeçalho** nem **ADICIONAR BOTÃO**. O **PRÓXIMO** libera com o nome preenchido, e o passo 3 mostra *"Categoria: Autenticação"* no resumo.

## Passo 3: Enviar para análise

A tela resume **Nome**, **Categoria** e **Idioma** e avisa que o template será enviado para aprovação da Meta, num processo que pode levar até 24 horas. Para corrigir algo, use **VOLTAR**. Estando certo, clique em **ENVIAR PARA APROVAÇÃO**.

A situação de cada template aparece no card dele, na lista da **Gestão de Templates**, e o filtro **Status** mostra só os templates numa situação, como aprovado ou rejeitado.

## Editar um template

No card do template, na lista da **Gestão de Templates**, clique no ícone **Editar**. Abre o mesmo assistente, com o título **Editar Template** e os campos já preenchidos com o que o template tem hoje. Corrija o que precisar e avance com **PRÓXIMO**.

No último passo, o botão é **ATUALIZAR**, no lugar de **ENVIAR PARA APROVAÇÃO**, e a tela avisa que o template será enviado para aprovação da Meta, num processo que pode levar até 24 horas. Para sair sem mudar nada, clique em **CANCELAR**.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Quanto tempo a Meta leva para aprovar um template criado na plataforma?** O passo **Enviar para análise** avisa que a aprovação pode levar até 24 horas.
>
> **Editar um template aprovado manda ele de novo para a Meta?** A tela avisa que sim: no último passo da edição, o botão é **ATUALIZAR** e o resumo diz que o template será enviado para aprovação da Meta.
>
> **Por que o Nome do template muda enquanto eu digito?** A tela converte o nome para letras minúsculas, sem acento, com sublinhado no lugar dos espaços. É com esse nome que o template aparece na lista da **Gestão de Templates**.
>
> **Por que a Prévia do modelo mostra uma mensagem que eu não escrevi?** Enquanto os campos do passo **Editar modelo** estão vazios, a **Prévia do modelo** mostra o exemplo da categoria escolhida, com o aviso *"Exemplo desta categoria. Os campos começam vazios: preencha com a sua mensagem."* O exemplo é só uma dica: o template leva o que você escrever nos campos.
>
> **O Sugerir com IA já envia o template para a aprovação da Meta?** Não. O **Sugerir com IA** só preenche os campos do passo **Editar modelo**. O template vai para a Meta quando você clica em **ENVIAR PARA APROVAÇÃO**, no passo 3, depois de revisar o que a IA escreveu.
>
> **Por que o botão de telefone ou de site veio sem número depois do Sugerir com IA?** A sugestão escreve o texto dos botões de **Telefone** e de **URL** e deixa o número e o endereço em branco, para você preencher com o contato da empresa antes de avançar.
>
> **Não encontro o Sugerir com IA no NOVO TEMPLATE. Onde ele fica?** No topo do passo **Editar modelo**, em Marketing e em Utilidade, se disponível no seu plano. Na **Autenticação**, o bloco não aparece.
>
> **Qual categoria escolher no NOVO TEMPLATE, Marketing ou Utilidade?** Pergunte se o cliente está esperando aquela mensagem porque fez alguma coisa antes. Se sim, é **Utilidade**. Se é a empresa querendo mostrar algo, é **Marketing**. Uma única frase de oferta dentro de um template de Utilidade faz a Meta tratar o template inteiro como Marketing.
>
> **Dá para pôr cabeçalho, imagem ou botão de resposta num template de Autenticação?** Não. Na **Autenticação**, a Meta escreve o texto: o corpo é fixo, *"{{1}} é o seu código de verificação."*, e o formulário deixa mudar só o aviso de segurança, a validade do código e o texto do botão de copiar o código.
>
> **O que escrevo no Exemplo para variável?** Um valor que mostre à Meta o que a variável vai receber: um nome para a variável do nome, um número para a do pedido. É o exemplo que a Meta lê para aprovar, e ele não pode ser o dado de um cliente real.
>
> **Criei o template no Gerenciador da Meta. Preciso criar de novo na plataforma?** Não. Na **Gestão de Templates**, clique em **SINCRONIZAR** para trazer da Meta os templates que ainda não apareceram na lista.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Escolher Utilidade para uma mensagem com oferta:** o texto vendedor faz a Meta tratar o template como Marketing. **Solução:** no template de Utilidade, informe e pare; a oferta vai num template de Marketing.
