# Resposta Rápida de Fluxo

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/resposta-rapida-de-fluxo
- **Categoria:** Recursos
- **Menu:** Respostas Rápidas › Resposta Rápida de Fluxo

---

## Adicionar Resposta Rápida para envio de Fluxo

⚠️ O campo **Fluxos de Automação** aparece no cadastro do administrador e do supervisor. No cadastro do atendente, ele não aparece.

Para adicionar uma resposta rápida para envio de **fluxo de automação**, acesse o menu **Respostas Rápidas**, clique em **ADICIONAR**, escolha **Texto** e clique em **Continuar**.

➡️ Preencha um nome de **Atalho** para utilizar essa Resposta Rápida.

➡️ A **Categoria** é opcional e serve para agrupar e achar a resposta rápida mais rápido.

➡️ No campo **Mensagem** (para envio de fluxo), coloque o mesmo nome definido em **Atalho**, só que **entre colchetes**. Por exemplo, o atalho `fluxo apresentação` com a mensagem `[fluxo apresentação]`, ou o atalho `/fluxo apresentação` com a mensagem `[/fluxo apresentação]`.

![Cadastro da resposta rápida de fluxo com o Atalho /fluxo apresentação, a Mensagem entre colchetes e o fluxo escolhido em Fluxos de Automação](https://clihelper.chatmasterveloz.com/docs-imagem/24568-resposta-rapida-fluxo.jpg)

#### Tipo de Visibilidade

➡️ Em **Configurações Avançadas**, o **Tipo de Visibilidade** define quem pode usar essa resposta rápida:

🔘 **Individual (apenas você):** só quem cadastrou.

🔘 **Por Setor (equipe específica):** a resposta rápida fica ligada ao Setor escolhido em **Selecione o Setor**.

🔘 **Global (todos os usuários):** toda a equipe.

A opção **Global** aparece só no cadastro do administrador; o supervisor escolhe entre **Individual** e **Por Setor**.

➡️ Por último, ainda em **Configurações Avançadas**, escolha em **Fluxos de Automação** o fluxo que será iniciado ao utilizar essa resposta rápida.

#### Fluxo de Resposta Rápida

O fluxo de Resposta Rápida precisa seguir alguns conceitos para funcionar corretamente.

➡️ Alguns blocos não funcionam no fluxo de resposta rápida. São eles: “Menu”, “Pergunta”, “Http Request”

➡️ O fluxo deve ser finalizado com um bloco Finalizador como qualquer outro fluxo. O bloco **Encerrar Fluxo [Resposta Rápida]** finaliza o fluxo de resposta rápida sem encerrar o ticket.

## Como usar uma Resposta Rápida

Para utilizar uma Resposta Rápida, na conversa digite a tecla **/** seguida de qualquer pedaço do **Atalho**, de uma palavra da **Mensagem** ou do nome da **Categoria**, sem diferença entre maiúsculas e minúsculas. Uma lista suspensa aparecerá para que você selecione a resposta rápida desejada.

Uma dica valiosa é definir o nome do seu atalho sempre precedido de **/**

Exemplo: **/fluxo apresentação**

Dessa forma, quando estiver no chat digite // para listar todos os atalhos que você cadastrou tendo o / como “primeira letra”.

![Lista de respostas rápidas de fluxo aberta ao digitar // na conversa](https://clihelper.chatmasterveloz.com/docs-imagem/24568-resposta-rapida-usar-fluxo.jpg)
