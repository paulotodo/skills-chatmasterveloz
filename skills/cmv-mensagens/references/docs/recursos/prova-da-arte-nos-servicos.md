# Prova da Arte nos Serviços

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/prova-da-arte-nos-servicos
- **Categoria:** Recursos
- **Menu:** Serviços › Prova da Arte nos Serviços

---

🧩 A arte do pedido ficou pronta e agora vai e volta pela conversa: o cliente pede para trocar a cor, a equipe manda de novo, e no fim ninguém sabe qual versão foi aprovada? A **prova da arte** manda a arte pronta ao cliente pelo link do pedido: ele confere no celular, aprova ou pede ajustes ali mesmo, e cada versão fica guardada no pedido com a resposta dele.

A prova da arte faz parte do pedido quando o **Tipo de negócio** dos **Serviços**, na aba **Configuração**, é *Gráfica, comunicação visual e personalizados*.

Ideal para:

☑️ **Aprovação registrada:** a resposta do cliente fica gravada no pedido, com a versão aprovada, em vez de se perder numa mensagem.

☑️ **Ajuste por escrito:** o pedido de ajuste chega escrito pelo cliente, e a versão corrigida vai pelo mesmo link.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Serviços**, abra a aba **Pedidos** e clique no pedido.
>
> ➡️ No bloco **Prova da arte**, clique em **Enviar prova da arte** e escolha o arquivo.
>
> ➡️ Confira a **Mensagem** do aviso e clique em **Enviar**.

## Enviar a prova da arte

O bloco **Prova da arte** fica na página do pedido. Nas palavras da tela, *"Envie a arte pronta (PDF ou imagem) para o cliente conferir. Ele aprova ou pede ajustes pelo link do pedido, e tudo fica no histórico."*

**Enviar prova da arte** abre direto a escolha do arquivo: PDF ou imagem em PNG, JPG, WEBP ou GIF, com até 25 MB. Escolhido o arquivo, abre a janela **Enviar a prova da arte**, com o número da versão no título:

🔘 **Avisar o cliente pelo WhatsApp com o link:** manda ao cliente a **Mensagem**, com o link do pedido. A caixa abre marcada. Desmarcada, a prova fica na página do pedido sem aviso, e o campo **Mensagem** some.

🔘 **Mensagem:** o texto do aviso. O texto padrão é *"Olá, {{cliente}}! A prova da arte do pedido {{os}} está pronta (versão {{versao}}). Confira e aprove por aqui: {{link}}"*.

As variáveis da **Mensagem** da prova da arte:

◽ `{{cliente}}`: o nome do cliente do pedido.

◽ `{{os}}`: o número do pedido.

◽ `{{versao}}`: o número da versão da prova.

◽ `{{link}}`: a página do pedido, onde o cliente vê a prova.

◽ `{{empresa}}`: o **Nome da gráfica**, da aba **Configuração**.

A mudança na **Mensagem** vale só para aquela prova: na versão seguinte, a janela volta com o texto padrão.

Ao clicar em **Enviar**, a tela avisa *"Prova enviada, e o cliente foi avisado pelo WhatsApp."*, ou só *"Prova enviada."* quando o aviso estava desmarcado.

## O que o cliente vê

O cliente abre o link do pedido sem login, no celular ou no computador. O bloco **Prova da arte** da página mostra a situação da prova e:

➡️ **Abrir a prova (PDF)**, quando a prova é um PDF.

➡️ A imagem, com **Ver em tamanho real**, quando a prova é uma imagem.

➡️ O número da versão, a partir da segunda.

➡️ O recado *"Confira com atenção os textos, as cores e as medidas: depois da aprovação, a arte vai para a produção."*

➡️ Os botões **Aprovar a arte** e **Pedir ajustes**.

### Aprovar a arte

**Aprovar a arte** pede a confirmação na própria página: *"Confirma a aprovação desta arte? Ela segue para a produção."*, com o campo **Recado (opcional)**. Confirmada, a página diz *"Arte aprovada. Obrigado! A equipe já foi avisada."* O recado do cliente aparece para a equipe no bloco **Prova da arte** do pedido, como *"Recado do cliente: pode imprimir."*

### Pedir ajustes

**Pedir ajustes** abre o campo **O que precisa mudar?**, de até 1000 letras, com a dica *"Descreva o ajuste: o texto a trocar, a cor, a posição…"*. O botão **Enviar o pedido de ajuste** só libera com o campo preenchido. Enviado, a página diz *"Pedido de ajuste enviado. A nova versão chega por este mesmo link."* e passa a mostrar o que o cliente pediu.

## Enviar nova versão

Depois da primeira prova, o bloco **Prova da arte** ganha o botão **Enviar nova versão**, que abre a mesma escolha do arquivo e a mesma janela, com o número da versão seguinte. A versão nova vai pelo mesmo link do pedido. Uma arte já aprovada também aceita versão nova, e a versão aprovada continua registrada como **Aprovada**.

Cada versão aparece no bloco **Prova da arte** com o arquivo, a data do envio, a data da resposta, quando o cliente já respondeu, e uma destas situações:

➡️ **Aguardando o cliente:** a prova foi enviada e espera a resposta.

➡️ **Ajustes pedidos:** o cliente pediu ajuste, e o bloco mostra o que ele escreveu, depois de *"O cliente pediu:"*.

➡️ **Aprovada:** o cliente aprovou essa versão.

➡️ **Substituída:** uma versão nova foi enviada antes de o cliente responder a esta.

## O histórico do pedido

O **Histórico** do pedido registra cada passo da prova da arte: *"Prova da arte enviada (versão 1)"*, com o nome de quem enviou, e as respostas *"O cliente pediu ajustes na arte (versão 1): …"* e *"O cliente aprovou a arte (versão 2)"*, com **Cliente** como autor.

Quando o aviso ao cliente não pôde ser enviado, a linha da prova diz o motivo, como *"Prova da arte enviada (versão 2) — aviso não enviado: O cliente não tem telefone no pedido."* A prova enviada sem marcar o aviso fica só como *"Prova da arte enviada (versão 2)"*.

⚠️ Aprovar a arte não muda a situação do pedido. O pedido continua na mesma etapa, e quem avança é a equipe, pelos botões da **Próxima etapa**, como **Iniciar produção**.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O cliente pediu ajuste na prova da arte. Como mando a versão corrigida?** No bloco **Prova da arte** do pedido, clique em **Enviar nova versão** e escolha o arquivo corrigido. A versão nova vai pelo mesmo link, e a página mostra ao cliente o número dela.
>
> **O cliente aprovou a prova da arte. O pedido já vai para a produção?** Não sozinho. A aprovação da arte fica registrada no pedido, mas a situação do pedido só muda pelos botões da **Próxima etapa**.
>
> **Enviei a prova da arte sem marcar Avisar o cliente pelo WhatsApp com o link. O cliente vê a prova?** Vê, quando abre o link do pedido: a prova fica na página mesmo sem aviso. Para avisar, mande o link do pedido ao cliente pela conversa.
>
> **Como sei, depois, se o cliente foi avisado da prova da arte?** No **Histórico** do pedido: a prova cujo aviso não foi enviado aparece com *"— aviso não enviado:"* e o motivo, como *"O cliente não tem telefone no pedido."*
>
> **Quais arquivos a prova da arte aceita?** PDF ou imagem em PNG, JPG, WEBP ou GIF, com até 25 MB. São os formatos que o cliente abre no celular: arte em outro formato precisa ser exportada para um deles.
>
> **Quem vê o botão Enviar prova da arte no pedido?** O administrador, o supervisor e o atendente, no bloco **Prova da arte** da página do pedido.

> **[ERROS]**
>
> #### Erros Comuns
>
> **"Envie a prova em PDF ou imagem (PNG, JPG, WEBP ou GIF), que o cliente abre no celular.":** o arquivo escolhido é de outro tipo, e o **Enviar** fica desativado. **Solução:** exporte a arte em PDF ou numa dessas imagens e escolha o arquivo de novo.
>
> **"A prova passa de 25 MB. Exporte uma versão mais leve para o cliente conferir.":** o arquivo da prova da arte é grande demais. **Solução:** exporte uma versão mais leve da arte e envie de novo.
>
> **"Prova enviada, mas o aviso não saiu: O cliente não tem telefone no pedido. Copie o link e mande ao cliente.":** a prova foi para a página do pedido, mas o pedido não tem o telefone do cliente. **Solução:** copie o link do pedido e mande ao cliente pela conversa, ou preencha o **Telefone** em **Editar** antes da próxima versão. O **Histórico** do pedido guarda essa prova com *"— aviso não enviado: O cliente não tem telefone no pedido."*
