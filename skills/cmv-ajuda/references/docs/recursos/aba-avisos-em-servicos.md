# Aba Avisos em Serviços

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/aba-avisos-em-servicos
- **Categoria:** Recursos
- **Menu:** Serviços › Aba Avisos em Serviços

---

🧩 A aba **Avisos** monta as mensagens automáticas ao cliente pelo WhatsApp, uma para cada etapa da ordem de serviço: o equipamento recebido, o orçamento enviado, o serviço pronto para retirada, a entrega. Cada aviso ligado é enviado sozinho quando a ordem muda de etapa.

Os avisos começam desligados: ligue os que a assistência quer mandar e ajuste o texto de cada um.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Serviços** e abra a aba **Avisos**.
>
> ➡️ Escolha a conexão em **Conexão que envia**.
>
> ➡️ Ligue os avisos que quiser, ajuste o texto de cada um e clique em **Salvar**.

## Por onde os avisos são enviados

🔘 **Conexão que envia:** a **Conexão** por onde as mensagens vão. A opção **A da conversa do cliente** usa a conversa que o cliente já tem; as outras opções são as conexões de WhatsApp da empresa.

O aviso vai para o telefone da ordem de serviço. Ordem sem telefone não recebe aviso.

## Os avisos de cada etapa

Cada aviso ligado é enviado quando a ordem de serviço chega à etapa dele. Ao ligar, aparece o texto padrão, que pode ser trocado:

🔘 **Equipamento recebido:** quando a ordem é aberta. *"Olá, {{cliente}}! Recebemos o seu {{equipamento}}. A sua ordem de serviço é a {{os}}. Acompanhe por aqui: {{link}}"*

🔘 **Em análise:** *"Olá, {{cliente}}! O seu {{equipamento}} ({{os}}) já está em análise com o nosso técnico."*

🔘 **Orçamento enviado:** *"Olá, {{cliente}}! O orçamento da {{os}} ficou em {{total}}. Veja os detalhes e aprove por aqui: {{link}}"* O mesmo aviso é enviado de novo, com o total novo, quando a equipe muda um item ou o desconto de um orçamento já enviado.

🔘 **Orçamento aprovado:** *"Obrigado, {{cliente}}! O orçamento da {{os}} foi aprovado e o serviço vai começar."*

🔘 **Orçamento recusado:** *"Tudo bem, {{cliente}}. O orçamento da {{os}} foi recusado e o seu {{equipamento}} fica disponível para retirada."*

🔘 **Aguardando peça:** *"Olá, {{cliente}}! A {{os}} está aguardando a chegada de uma peça. Avisamos assim que ela chegar."*

🔘 **Serviço iniciado:** *"Olá, {{cliente}}! O serviço da {{os}} começou."*

🔘 **Pronto para retirada:** quando o serviço é concluído. *"Boa notícia, {{cliente}}! O seu {{equipamento}} ({{os}}) está pronto para retirada. Falta pagar: {{saldo}}."*

🔘 **Equipamento entregue:** *"Obrigado pela confiança, {{cliente}}! A {{os}} foi entregue. Garantia até {{garantia}}."*

🔘 **Ordem cancelada:** *"Olá, {{cliente}}. A {{os}} foi cancelada. {{motivo}}"*

Cada texto aceita até 1000 letras. Aviso ligado com o texto vazio não salva: a tela pede *"Escreva o texto do aviso ligado."*, e o botão **Voltar ao texto padrão** devolve o texto original.

## No tipo Gráfica

No **Tipo de negócio** da gráfica, escolhido na aba **Configuração**, os avisos acompanham as etapas do pedido, cada um com o nome e o texto padrão da gráfica:                                                  

| Na assistência | Na gráfica |
|---|---|
| Equipamento recebido | **Pedido recebido** |
| Em análise | **Criação da arte** |
| Orçamento enviado | **Orçamento enviado** |
| Orçamento aprovado | **Orçamento aprovado** |
| Orçamento recusado | **Orçamento recusado** |
| Aguardando peça | **Aguardando material** |
| Serviço iniciado | **Produção iniciada** |
| Pronto para retirada | **Pronto para retirada** |
| Equipamento entregue | **Pedido entregue** |
| Ordem cancelada | **Pedido cancelado** |

No **Histórico** do pedido, o aviso aparece com o nome da etapa da gráfica, como *"Aviso enviado: Criação da arte"*.

Na gráfica, a lista de variáveis é a mesma da assistência, e a ajuda dela fala do pedido: *"Cada variável vira o dado do pedido: os é o número do pedido; equipamento, o que entrou."*

## No tipo Petshop

No **Tipo de negócio** *Petshop, banho e tosa*, a ajuda da aba diz *"As mensagens que saem sozinhas pelo WhatsApp a cada etapa do atendimento. Todas começam desligadas: ligue as que o seu petshop quer mandar."*, e os avisos ganham os nomes do petshop:                                                  

| Na assistência | No petshop |
|---|---|
| Equipamento recebido | **Pet recebido** |
| Em análise | **Em avaliação** |
| Orçamento enviado | **Orçamento enviado** |
| Orçamento aprovado | **Orçamento aprovado** |
| Orçamento recusado | **Orçamento recusado** |
| Aguardando peça | **Aguardando produto** |
| Serviço iniciado | **Banho e tosa iniciado** |
| Pronto para retirada | **Pet pronto** |
| Equipamento entregue | **Entregue ao tutor** |
| Ordem cancelada | **Atendimento cancelado** |

Só no petshop, a lista de variáveis traz também `{{pet}}`, o pet do atendimento, o mesmo que `{{equipamento}}`. Nas palavras da tela, *"Cada variável vira o dado do atendimento: os é o número do atendimento; pet (ou equipamento), o pet."*

No aviso **Pet pronto** e no de entrega, a opção **Mandar junto as fotos que o cliente vê** junta ao aviso as fotos que a equipe marcou com **O cliente vê** no atendimento.

## Trazer o tutor de volta

Só no petshop, a aba **Avisos** tem a seção **Trazer o tutor de volta**. Nas palavras da tela, *"Avisos que saem sozinhos depois da entrega, uma vez só por pet e por período, no horário de atendimento da agenda. Não vão a quem pediu para não receber (na ficha do pet). Todos começam desligados."*

🔘 **Hora do próximo banho:** *"Passado o intervalo do serviço (ou da ficha do pet) desde a última entrega, sem horário marcado."* O texto padrão: *"Olá, {{cliente}}! Já faz {{dias}} dias do último banho do {{pet}}. Vamos marcar? {{link}}"*

🔘 **Vacina e antipulgas vencendo:** *"Alguns dias antes do vencimento que está na ficha do pet."*, com quantos dias antes. O texto padrão: *"Olá, {{cliente}}! A {{vacina}} do {{pet}} vence em {{data}}. Que tal já deixar agendado? {{link}}"*

🔘 **Aniversário do pet:** *"No dia do aniversário (pela data de nascimento da ficha)."* O texto padrão: *"Olá, {{cliente}}! Hoje é aniversário do {{pet}}! Toda a equipe da {{empresa}} deseja muitas felicidades."*

As variáveis da seção são `{{cliente}}`, `{{pet}}`, `{{dias}}`, `{{link}}`, `{{servico}}`, `{{vacina}}`, `{{data}}`, `{{idade}}` e `{{empresa}}`. O intervalo do **Hora do próximo banho** vem do **Retorno em (dias)** do serviço, na aba **Produtos e serviços**, ou do **Próximo banho em (dias)** da ficha do pet.

## As variáveis

O texto de cada aviso aceita variáveis, trocadas pelos dados da ordem de serviço na hora do envio. Nas palavras da tela, *"Cada variável vira o dado da ordem: os é o número da ordem; equipamento, o que entrou."*

◽ `{{cliente}}` — o nome do cliente.

◽ `{{os}}` — o código da ordem, como **OS-000001**.

◽ `{{equipamento}}` — o equipamento da ordem.

◽ `{{situacao}}` — a situação da ordem.

◽ `{{total}}` e `{{saldo}}` — o total da ordem e o que falta pagar.

◽ `{{previsao}}` — a previsão de entrega.

◽ `{{garantia}}` — a data até quando vale a garantia.

◽ `{{link}}` — o link da página em que o cliente acompanha a ordem.

◽ `{{motivo}}` — o motivo do cancelamento.

A lista da tela traz também `{{empresa}}` e `{{pagamento}}`.

Ao salvar, a tela avisa *"Avisos salvos."*

## O que foi enviado

Na página de cada ordem de serviço, o **Histórico** registra cada aviso com a etapa: *"Aviso enviado: Recebido"*, ou *"Aviso não enviado (Recebido)"* com o motivo, como *"O cliente não tem telefone na ordem."*

O botão **Avisar o cliente**, na página da ordem, envia na hora o aviso da etapa em que a ordem está, mesmo que o aviso daquela etapa esteja desligado.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Liguei os avisos e o cliente não recebeu nada.** Abra a ordem de serviço e confira o **Histórico**. Uma ordem sem telefone aparece como *"Aviso não enviado"*, com o motivo *"O cliente não tem telefone na ordem."*: preencha o telefone em **Editar** e use **Avisar o cliente**. Confira também, no menu **Conexões**, se a conexão que envia os avisos está conectada: desconectada, nenhum aviso chega ao cliente.
>
> **O cliente recebeu de novo a mensagem do orçamento, com outro total.** Com o aviso **Orçamento enviado** ligado, mudar um item ou o desconto de um orçamento já enviado envia o aviso de novo, com o total novo, para o cliente aprovar.
>
> **O cliente pediu o aviso de novo.** Na página da ordem de serviço, clique em **Avisar o cliente**: o aviso da etapa em que a ordem está é enviado na hora.
>
> **Apaguei o texto de um aviso e não consigo salvar.** Aviso ligado precisa de texto. Escreva um texto novo ou clique em **Voltar ao texto padrão**, e salve.
