# Orçamento da Ordem de Serviço

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/orcamento-da-ordem-de-servico
- **Categoria:** Recursos
- **Menu:** Serviços › Orçamento da Ordem de Serviço

---

🧩 O **orçamento** da ordem de serviço é a lista de peças e serviços que o conserto pede, com o preço de cada um e o total. A equipe monta o orçamento na própria ordem, envia ao cliente e registra a resposta: aprovado, o serviço segue; recusado, o equipamento fica disponível para retirada.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Serviços**, abra a aba **Ordens de serviço** e clique na ordem.
>
> ➡️ Escreva o **Laudo técnico** e acrescente as peças e os serviços no bloco **Peças e serviços**.
>
> ➡️ Na **Próxima etapa**, clique em **Enviar orçamento**.

## Laudo técnico

🔘 **Laudo técnico:** nas palavras da tela, *"O que foi encontrado e o que precisa ser feito."* Clique em **Salvar**; a tela avisa *"Laudo salvo."* O laudo aparece para o cliente na página da ordem e no orçamento impresso.

## Peças e serviços

🔘 **Buscar peça ou serviço no catálogo:** acha o item cadastrado na aba **Peças e serviços** e abre a janela **Adicionar à ordem** com ele.

🔘 **Item avulso:** lança uma peça ou um serviço que não está no catálogo.

A janela **Adicionar à ordem** tem:

🔘 **Descrição**, **Qtd.** e **Preço un.:** o item, a quantidade e o preço de cada unidade. O preço do catálogo é o sugerido e pode ser ajustado na ordem.

🔘 **Desconto:** o desconto do item, que não pode passar do valor dele.

🔘 **Garantia:** a garantia do item, em dias.

O **Total do item** aparece embaixo, já com o desconto. Cada linha do orçamento tem **Editar item** e **Remover item**. Remover pergunta antes, com o aviso *"O item sai da ordem. Se a peça já tinha saído do estoque, ela volta."*

🔘 **Desconto** da ordem: um desconto sobre o total, com **Salvar**; a tela avisa *"Desconto salvo."*

O bloco **Peças e serviços** mostra três totais: o das peças, o dos serviços e o **Total** da ordem. Nas palavras da tela, *"A ordem aceita no máximo 200 itens."* Quando a ordem chega a **Pronto para retirada**, **Entregue** ou **Cancelado**, a busca do catálogo deixa de aparecer.

## Enviar o orçamento

**Enviar orçamento**, na **Próxima etapa**, leva a ordem de serviço para **Aguardando aprovação**, e a tela avisa *"Orçamento marcado como enviado."* Sem nenhuma peça ou serviço, a tela recusa: *"Acrescente peças ou serviços antes de enviar o orçamento."*

Ao enviar, a ordem ganha o **Orçamento válido até**: o dia do envio somado à **Validade do orçamento** da aba **Configuração**. O cliente vê o orçamento, com a validade, na página da ordem, pelo link do bloco **Atendimento**.

## Mudar o orçamento já enviado

Com a ordem de serviço em **Aguardando aprovação**, o bloco **Peças e serviços** avisa, acima da busca do catálogo: *"O orçamento já foi enviado: mudar um item revisa o orçamento, com nova validade, e o cliente é avisado do novo total."*

Acrescentar um item ou mudar o **Desconto** da ordem revisa o orçamento:

➡️ O **Histórico** ganha a linha *"Orçamento revisado: o cliente recebe o novo total para aprovar"*.

➡️ O **Orçamento válido até** recomeça a contar do dia da revisão, com a **Validade do orçamento** da aba **Configuração**.

➡️ A ordem continua em **Aguardando aprovação**, e a página da ordem mostra ao cliente o total e a validade novos.

O cliente é avisado do novo total pelo aviso **Orçamento enviado**, quando ele está ligado na aba **Avisos**: o texto é o mesmo desse aviso, já com o total novo, e o **Histórico** registra *"Aviso enviado: Aguardando aprovação"*. Com o aviso **Orçamento enviado** desligado, a revisão do orçamento não avisa o cliente.

## A resposta do cliente

➡️ **Pela página da ordem:** com **Cliente aprova pelo link** ligado na aba **Configuração**, o cliente aprova ou recusa ali mesmo. A ordem muda de situação sozinha, e o **Histórico** registra a mudança com **Cliente** como autor.

➡️ **Pela equipe:** quando o cliente responde na conversa ou no balcão, a equipe clica em **Cliente aprovou** ou **Cliente recusou**, na **Próxima etapa**. **Cliente recusou** abre uma janela com o **Motivo (opcional)**: **Confirmar** registra a recusa, e a tela avisa *"Orçamento recusado."*; **Voltar** fecha a janela, e a ordem segue em **Aguardando aprovação**.

Aprovado, a ordem de serviço passa a ter **Iniciar serviço** e **Aguardar peça**. Recusado, ela fica em **Orçamento recusado**, com o **Motivo da recusa** quando o cliente escreveu um, e os botões **Entregar ao cliente** e **Enviar orçamento**.

## A peça no estoque

A baixa das peças do orçamento segue a opção **Baixa das peças no estoque**, da aba **Configuração**:

➡️ **Na aprovação do orçamento:** nas palavras da tela, *"A peça fica separada para o cliente assim que ele aprova."*

➡️ **Na conclusão do serviço:** *"A peça sai do estoque quando o serviço fica pronto."*

➡️ **Não dar baixa:** o estoque não muda pelas ordens.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O cliente pediu desconto no orçamento da ordem de serviço. Onde lanço?** No **Desconto** do bloco **Peças e serviços**, para a ordem inteira, ou no **Desconto** de um item, em **Editar item**.
>
> **Posso mudar o preço que veio do catálogo de Peças e serviços?** Sim. O preço do catálogo é o sugerido: ajuste o **Preço un.** ao acrescentar o item ou em **Editar item**.
>
> **Acrescentei uma peça ao orçamento já enviado. Preciso enviar o orçamento de novo?** Não. Com o orçamento enviado, acrescentar um item ou mudar o desconto revisa o orçamento da ordem de serviço: a validade recomeça, a ordem segue em **Aguardando aprovação** e, com o aviso **Orçamento enviado** ligado, o cliente recebe o novo total.
>
> **O cliente aprovou o orçamento por telefone. Como registro?** Abra a ordem de serviço e clique em **Cliente aprovou**, na **Próxima etapa**.
>
> **Por que o Enviar orçamento foi recusado?** A ordem de serviço não tem nenhuma peça nem serviço. Acrescente ao menos um item no bloco **Peças e serviços** e clique em **Enviar orçamento** de novo.
