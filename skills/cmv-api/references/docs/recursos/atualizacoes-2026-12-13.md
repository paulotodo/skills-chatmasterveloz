# Atualizações 13/12/2026

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-13
- **Categoria:** Recursos
- **Menu:** Atualizações › Atualizações 12/2026 › Atualizações 13/12/2026

---

🧩 Atualizações de 13 de dezembro de 2026.

Todas as novidades abaixo estão disponíveis a partir da versão **WS-30.499.0**. Para ver a sua, clique no ícone do perfil, no fim do menu.

#### Novidades

⚡️ No atendimento, **encaminhar uma mensagem para vários contatos** de uma vez, escolhidos entre os seus atendimentos abertos ou pela busca.

◽ Ainda no atendimento, o local e o IP de quem acessa, como o visitante do WebChat, passam a ser os reais.

⚡️ No PDV, o cadastro do produto ganhou **Outros códigos de barras**: até 20 a mais, e o leitor do Balcão acha o produto por qualquer um deles.

⚡️ Ainda no PDV, o pedido enviado ao sistema de gestão mostra o número da pré-venda, a situação e a mensagem de erro que o sistema devolveu.

☑️ Ainda no PDV, os campos **Nome**, **SKU** e **Marca** do produto mostram quantos caracteres já foram e o limite.

⚡️ Na API, a integração com o sistema de gestão grava o desconto e a taxa de cada forma de pagamento, uma de cada vez ou todas juntas.

⚡️ Nos Prompts OPEN.AI, o Prompt ganhou o campo **Quem lê os arquivos**: o próprio modelo do prompt ou o **Mistral OCR**, para PDFs e fotos.

☑️ Ainda no Prompt, com **Dividir a resposta em várias mensagens** ligado, as partes que faltam param quando o cliente escreve no meio ou quando o atendente assume.

◽ Ainda no Prompt, a **Temperatura** aceita casa decimal, de 0 a 2, e só o administrador abre e edita os Prompts.

#### Melhorias

☑️ No Dashboard, o card **Fechados** virou **Encerrados hoje**: o número grande é só do dia, e o clique abre só os atendimentos encerrados hoje.

☑️ Ainda no Dashboard, o **Ranking de Agentes** ganhou a coluna **Contatos**, com quantas pessoas diferentes cada um atendeu.

☑️ Nas videochamadas, dá para parar e gravar de novo na mesma chamada, sem pedir de novo a autorização de quem já autorizou.

☑️ No FlowBuilder Nativo, a cópia de um fluxo duplicado nasce desativada e sem Setor.

☑️ Na Equipe, em **Usuários**, o status de quem fica **Ausente** ou **Online** muda sem recarregar a página.

◽ Ainda na Equipe, quem está respondendo clientes não cai mais para **Offline** por falta de ação, nem com o tempo de 1 minuto.

☑️ No PABX, o **Agente de IA** diz a **Primeira Mensagem** assim que atende, sem esperar o cliente falar.

#### Correções

◽ No Relatório de vendas, com a **Fonte da venda** em **Só encerramentos de atendimento**, ficam só **Vendas**, **Valor total** e **Ticket médio**.

◽ Nas Tarefas, o horário dos comentários aparece também quando a tarefa é aberta pela notificação, e a dica do Meu dia não cobre mais a lista de nomes.

## Encaminhar para vários contatos

No atendimento, escolha **Encaminhar** no menu da mensagem, marque as mensagens e clique na seta: abre a janela **Encaminhar mensagem**.

➡️ **Seus atendimentos abertos:** a lista dos seus atendimentos, com a foto de cada contato (ou as iniciais), o nome, o número e uma caixa para marcar. A conversa aberta aparece sempre.

➡️ **Quem aparece na lista:** o atendente vê só os atendimentos dos Setores dele, como na aba **ATENDENDO**. Administrador e supervisor veem também os atendimentos sem Setor.

➡️ **Buscar outro contato:** acha o contato pelo nome ou pelo número, a partir de três letras. O contato achado entra no topo da lista, já marcado.

➡️ **O botão conta os marcados:** **ENCAMINHAR** vira, por exemplo, **ENCAMINHAR PARA 3 CONTATOS**.

➡️ **Um contato por vez:** a janela encaminha para um contato de cada vez, mostrando *"Enviando para Maria..."*. Para quem não recebeu, aparece um aviso com o nome da pessoa, como *"Não foi possível encaminhar para Maria."*

➡️ **Só para WhatsApp:** o encaminhar chega só a contatos de WhatsApp e é enviado pela conexão de WhatsApp da conversa. Para os outros contatos, o aviso explica isso.

## Local e IP reais

O local e o IP de quem acessa passam a ser os reais, mesmo quando alguém tenta disfarçá-los. Vale para o visitante do WebChat e para os **Logs de Auditoria**.

## Outros códigos de barras no produto

No PDV, o cadastro do produto ganhou o campo **Outros códigos de barras**, logo depois de **Código de barras**. Ele serve para outra embalagem ou outro fabricante do mesmo produto.

➡️ **Um por linha:** dá para bipar um código atrás do outro. São até 20 códigos a mais no mesmo produto.

➡️ **No card do produto:** aparece quantos outros códigos ele tem, como *"(+2 outros)"*.

➡️ **Onde o código a mais acha o produto:** no leitor do Balcão, no **Pesquisar produtos** e no **Consultar preço e estoque** da conversa. A vitrine não busca por código.

➡️ **Código repetido:** um código não se repete entre produtos, nem com maiúscula e minúscula trocadas. O código que já é de outro produto é recusado, e o aviso diz de qual produto ele é.

➡️ **Planilha:** ganhou a coluna dos outros códigos, a última, com os códigos separados por ponto e vírgula.

➡️ **Duplicar:** a cópia do produto nasce sem os outros códigos.

➡️ **Pela integração:** a API grava os outros códigos do produto e acha o produto por qualquer um deles, também no pedido.

## Retorno do sistema de gestão no pedido

No PDV, o pedido enviado ao sistema de gestão mostra, na janela do pedido, o bloco **Sistema de gestão**: o número da pré-venda, a situação, quando chegou o retorno e, quando há erro, a mensagem que o sistema devolveu.

➡️ **Na lista de pedidos:** o pedido ganha o selo da situação, ao lado do número: **Enviado**, **Faturado** ou **Erro**.

➡️ **Quem informa:** o próprio sistema de gestão, pela integração, com a situação, o número e a mensagem.

## Contador nos campos do produto

No PDV, no cadastro do produto, o **Nome** mostra quantos caracteres já foram, até 120. Passou disso, o aviso diz *"Pode ter até 120 caracteres (tem 121)."*

➡️ **SKU e Marca:** mostram a conta ao lado do rótulo, até 64 e 60 caracteres, e param no limite.

## Formas de pagamento pela API

Na API, a integração com o sistema de gestão grava o desconto e a taxa de cada forma de pagamento.

➡️ **Uma de cada vez ou todas juntas:** a chamada de uma forma mexe só nela. A chamada de todas substitui as regras de uma vez, e uma forma inválida faz recusar tudo.

➡️ **Limites:** a porcentagem vai até 100, e o valor, até 99.999,99.

➡️ **Onde aparece:** nas Opções do PDV e no Balcão, que já mostra, por exemplo, *Pix · 5% de desconto*.

➡️ **Pedido já feito:** não muda quando a regra muda.

## Quem lê os arquivos

Nos Prompts OPEN.AI, na configuração do Prompt, o campo **Quem lê os arquivos** fica logo abaixo de **Interpretar imagens e arquivos** e só aparece com essa opção ligada. Ele tem duas opções: **O próprio modelo do prompt**, como sempre, e **Mistral OCR (PDFs e fotos)**.

➡️ **Mistral OCR:** lê também o PDF digitalizado e o texto das fotos, e entrega esse texto ao modelo, que não precisa aceitar imagens.

➡️ **A chave:** o Mistral OCR usa a chave da Mistral da empresa, gravada no campo **Chave de API da Mistral**, pelo botão **GRAVAR CHAVE**. A chave vale para todos os Prompts da empresa.

➡️ **Sem a chave:** os arquivos seguem lidos como de costume, e o Prompt avisa *"Falta a chave da Mistral: sem ela, os arquivos são lidos como de costume."*

## IA em várias mensagens, sem sobra

Com **Dividir a resposta em várias mensagens** ligado, a IA ficou mais atenta à conversa enquanto envia as partes.

➡️ **Cliente escreve no meio ou atendente assume:** as partes que faltam param.

➡️ **Lista:** vem inteira numa mensagem só.

➡️ **Bloco Agente de IA do FlowBuilder Nativo:** responde a pergunta que o cliente fez no meio.

➡️ **Catálogo:** quando o cliente pede o catálogo, a IA que vende no PDV mostra alguns produtos e as categorias, e a categoria escolhida vira a busca.

➡️ **Tokens:** a ajuda do campo **Tokens** recomenda 800 ou mais para a lista de produtos. A resposta que chega no limite é enviada sem o pedaço quebrado, e o Registro da IA marca isso.

## Temperatura e quem edita os Prompts

➡️ **Temperatura:** aceita casa decimal, de 0 a 2, como 0,3. Fora da faixa, o aviso diz *"Use um número de 0 a 2 (pode ter casa decimal, como 0,3)."*

➡️ **Quem edita:** só o administrador abre e edita os Prompts. Supervisor e atendente não entram mais, nem pelo endereço da página.

## Encerrados hoje

No Dashboard, o card **Fechados** virou **Encerrados hoje**. O número grande é só do dia, e o **Total acumulado** de atendimentos fechados fica embaixo, no próprio card.

➡️ **O clique no card:** abre só os atendimentos encerrados hoje, do mais recente ao mais antigo, com o atendente, o Setor e a coluna **Encerrado há**.

➡️ **Filtros:** a lista respeita o filtro de Setor e o período do Dashboard, e o número dela é o mesmo do card.

## Contatos no Ranking de Agentes

No Dashboard, o **Ranking de Agentes** ganhou a coluna **Contatos**, entre **Agente** e **Qtd. de atendimentos**: quantas pessoas diferentes cada um atendeu no período. O mesmo contato em vários atendimentos conta uma vez.

➡️ **PDF e Excel:** também trazem a coluna **Contatos**.

## Gravar de novo na mesma chamada

Nas videochamadas, depois de **Parar a gravação**, o **Gravar a chamada** grava de novo na hora, sem pedir de novo a autorização de quem já autorizou.

➡️ **Quem ainda não autorizou:** é chamado pelo nome, e só essa pessoa recebe a pergunta *Posso gravar a chamada?*

➡️ **Quem entra com a gravação em andamento:** lê *"Esta chamada já está sendo gravada."*, autoriza e já conta na gravação em curso.

➡️ **O idioma de cada autorização:** nas Gravações, ao clicar em **Assistir**, o bloco **Autorização da gravação** diz em que idioma cada pessoa leu o aviso, como *"Leu o texto padrão da plataforma, em inglês."*

➡️ **Pela integração:** a consulta de uma gravação traz o idioma de cada autorização.

## Cópia de fluxo desativada

No FlowBuilder Nativo, ao duplicar um fluxo, a cópia nasce **desativada** e sem Setor, com o nome do fluxo seguido de *"- cópia"*.

➡️ **O aviso:** o administrador lê *"Cópia criada desativada: ative-a no menu ⋮ quando estiver pronta."* Supervisor e atendente leem que devem pedir ao administrador para ativá-la.

## Status da equipe

Na Equipe, em **Usuários**, quando alguém escolhe **Ausente** ou **Online**, o status muda na tela sem recarregar a página.

➡️ **Passar para Offline quem fica sem ação:** quem está respondendo clientes não cai mais para **Offline**, nem com o tempo de 1 minuto. Quem para de agir cai para **Offline** e volta para **Online** na próxima ação, com o aviso *"Você ficou um tempo sem ação na plataforma e passou para Offline. Na próxima ação, seu status volta para Online."*

## Correções no Relatório de vendas e nas tarefas

➡️ **Só encerramentos de atendimento:** no Relatório de vendas, com a **Fonte da venda** nessa opção, o topo fica só com **Vendas**, **Valor total** e **Ticket médio**. Sem oportunidade nova, aparece *"Nenhuma oportunidade nova no período."*

➡️ **Horário dos comentários:** nas Tarefas, o comentário mostra a data e a hora também quando a tarefa é aberta pelo aviso, pelo sino ou pela lista.

➡️ **Dica do Meu dia:** não cobre mais a lista de nomes quando o seletor está aberto.

#### O que você precisa fazer

➡️ **Se você quer que a IA leia PDFs digitalizados e fotos:** escolha **Mistral OCR** em **Quem lê os arquivos**, na configuração do Prompt, no menu **Prompts OPEN.AI**, e grave a chave da Mistral da empresa.
