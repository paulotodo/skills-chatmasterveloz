# Propostas e Contratos do Projeto

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/propostas-e-contratos-do-projeto
- **Categoria:** Recursos
- **Menu:** Projetos › Propostas e Contratos do Projeto

---

🧩 O contrato do evento vai por e-mail, volta assinado dias depois e ninguém sabe se o cliente leu? As **propostas e contratos** do projeto nascem dentro do projeto, com os dados do cliente e das parcelas já preenchidos, e vão ao cliente por um link. O cliente lê pelo celular e aceita com o nome, o CPF ou CNPJ e um código que chega no WhatsApp.

O bloco **Propostas e contratos** mostra a situação de cada documento: se o cliente já abriu, se aceitou e quem assinou, ou o motivo da recusa.

Ideal para:

☑️ **Contrato sem papel:** o cliente aceita pelo link, com um código de confirmação no WhatsApp.

☑️ **Contrato padrão da empresa:** o texto vem do modelo, com o cliente, o projeto, o valor e as parcelas trocados sozinhos.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Projetos** e abra o projeto.
>
> ➡️ No bloco **Propostas e contratos**, clique em **Novo documento**.
>
> ➡️ Escolha o **Tipo**, o modelo, e confira o **Título** e o **Texto**.
>
> ➡️ Salve e clique em **Enviar o link ao cliente**.

## Os modelos de contrato

Clique em **Modelos de contrato**, no bloco **Propostas e contratos**. Nas palavras da tela: *"Os textos que a equipe usa para criar os contratos. As variáveis entre chaves são trocadas pelos dados do projeto."*

Cada modelo tem o **Nome do modelo** e o **Texto**. Os modelos são da empresa e servem para todos os projetos. Só o administrador e o supervisor cuidam dos modelos de contrato.

## Como criar o documento

Clique em **Novo documento**.

🔘 **Tipo:** **Contrato** ou **Proposta**.

🔘 **Modelo de contrato:** no contrato, um dos modelos da empresa, ou **Sem modelo (texto livre)**. Nas palavras da tela: *"As variáveis do projeto já entram preenchidas."*

🔘 **Proposta do CRM:** na proposta, aparece quando o projeto veio de uma venda com proposta. Nas palavras da tela: *"Os itens, o desconto e o total da proposta viram o texto."*

🔘 **Título:** com modelo, vazio usa o nome do modelo.

🔘 **Texto:** até 30 mil caracteres.

Ao criar o documento, e de novo ao salvar a edição do rascunho, as variáveis do texto são trocadas pelos dados do projeto:

➡️ `{{cliente}}`, `{{projeto}}`, `{{empresa}}`, `{{data}}`, `{{responsavel}}` e `{{prazo}}`.

➡️ `{{valorTotal}}`: a soma das parcelas a receber do projeto. Sem parcelas, a variável fica vazia: gere as parcelas antes de criar o documento.

➡️ `{{parcelas}}`: uma linha por parcela, como *"• Parcela 1/3 — R$ 33,33 — vence em 05/12/2026"*.

➡️ `{{campo_...}}`: as respostas das informações do projeto, pela variável que cada pergunta mostra no modelo do projeto.

Clique em **Salvar**. O documento nasce como **Rascunho**.

## As situações e os botões do documento

Cada documento mostra o tipo, o título e a situação: **Rascunho**, **Enviado**, **Aceito**, **Recusado** ou **Cancelado**. Embaixo, *"O cliente já abriu o link."*, o *"Motivo: …"* da recusa ou *"Assinado por … em …"*.

🔘 **Enviar o link ao cliente:** envia o link pelo WhatsApp ao cliente do projeto. A tela confirma *"Link enviado ao cliente pelo WhatsApp."*, e o documento passa a **Enviado**. No documento enviado, o mesmo botão manda o link de novo.

🔘 **Copiar o link:** copia o link do documento enviado.

🔘 **Baixar o PDF:** baixa o documento em PDF, em qualquer situação.

🔘 **Editar documento:** só no **Rascunho**. Depois de enviado, o texto não muda.

🔘 **Cancelar o documento:** no documento enviado. Nas palavras da tela: *"Cancelar este documento? O link deixa de valer e o cliente não poderá mais aceitar."*

🔘 **Apagar documento:** só no **Rascunho** e no **Cancelado**.

O cliente recebe uma mensagem como *"Olá, Maria! Segue a proposta "Casamento Ana e Bruno" para você ler e responder:"*, com o link.

## O que o cliente vê no link

A página mostra a empresa, o título e o texto do documento, e *"Para aceitar, informe seu nome, seu CPF ou CNPJ e o código que vamos mandar para o seu WhatsApp."* Quando o cliente abre a página, o documento já mostra *"O cliente já abriu o link."*

➡️ **Aceitar e assinar:** o cliente preenche o **Nome completo** e o **CPF ou CNPJ**, clica em **Receber o código no WhatsApp**, digita o **Código** de 6 dígitos e clica em **Confirmar o aceite**. O código vale 10 minutos, e um novo código só pode ser pedido depois de um minuto.

➡️ **Recusar:** o cliente escreve o **Motivo (opcional)** e clica em **Confirmar a recusa**.

O documento aceito mostra quem assinou e quando. Depois do aceite ou da recusa, o documento não recebe outra resposta.

## A página própria do documento

Clique em **Página própria**, no bloco **Propostas e contratos**, para trocar a aparência da página que o cliente abre. Nas palavras da tela: *"A página que o cliente abre para ler e assinar. Troque o HTML, o CSS e o JS, ou só o CSS; vazio, fica a nossa página."* Só o administrador usa a página própria.

## Quem vê as propostas e contratos

O bloco **Propostas e contratos** aparece para quem vê o valor do projeto. Quem não vê o valor do projeto não vê o bloco.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Como o cliente aceita o contrato do projeto?** Pelo link: ele informa o nome completo e o CPF ou CNPJ, recebe um código de 6 dígitos no WhatsApp e confirma o aceite. O código vale 10 minutos.
>
> **Posso mudar o contrato depois de enviado?** Não. Só o **Rascunho** se edita: depois de enviado, o texto não muda. Para trocar, cancele o documento e crie outro.
>
> **Quando as variáveis do contrato são trocadas pelos dados do projeto?** Ao criar o documento e ao salvar a edição do rascunho: o texto já fica com o cliente, o projeto, o valor e as parcelas preenchidos.
>
> **O que o `{{valorTotal}}` do contrato traz?** A soma das parcelas a receber do projeto. Sem parcelas, a variável fica vazia: o preço do modelo do projeto não entra nela.
>
> **O cliente recusou o documento. Onde vejo o motivo?** Na linha do documento, no bloco **Propostas e contratos**: o documento fica **Recusado**, com o *"Motivo: …"* que o cliente escreveu.
>
> **Cancelei o documento. O link ainda funciona?** Não. O link abre o documento com o aviso *"Este documento foi cancelado."*, e o cliente não pode mais aceitar.
>
> **Apaguei o documento. O que o cliente vê no link?** Uma página com o título **Página indisponível**, com a frase *"Esta página não está mais disponível. Se recebeu o link de uma empresa, peça a ela um link novo."*
