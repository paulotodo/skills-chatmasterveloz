# Atualizações 02/12/2026

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-02
- **Categoria:** Recursos
- **Menu:** Atualizações › Atualizações 12/2026 › Atualizações 02/12/2026

---

🧩 Atualizações de 2 de dezembro de 2026.

Todas as novidades abaixo estão disponíveis a partir da versão **WS-30.343.0**. Para ver a sua, clique no ícone do perfil, no fim do menu.

#### Novidades

⚡️ O **Registro da IA**: uma tela com cada resposta da IA ao cliente e cada sugestão dada ao atendente, com o que a IA leu, as instruções que seguiu, as consultas que fez e a resposta, e o botão **Explicar o motivo**.

⚡️ No FlowBuilder Nativo, o bloco **Agente de IA**: a IA conversa com o cliente numa etapa do fluxo, com um mini prompt só dela, e o fluxo segue pela categoria certa ou por **Concluído** e **Não concluído**.

⚡️ Ainda no FlowBuilder Nativo, a **Estatística das saídas**: cada saída mostra a porcentagem de quem seguiu por ela, e cada bloco, quantos passaram e quantos pararam ali.

⚡️ No PDV, a **Entrega pelo iFood**: entregadores parceiros do iFood levam os pedidos do Cardápio digital, da Loja digital, do balcão e do WhatsApp, com o frete calculado na sacola e no pedido. Quando a tela avisa que a entrega ainda não está disponível, fale com o suporte. A loja também precisa do serviço Sob Demanda do iFood.

#### Melhorias

☑️ Na **Pesquisa de atendimentos**, marque vários atendimentos, a página inteira ou todos os resultados da busca, e adicione tags de uma vez, sem tirar as que eles já têm.

☑️ No Quadro de atendimentos, filtrado por Setor, a visão **Atendentes** mostra só quem tem atendimento naquele Setor.

☑️ No FlowBuilder Nativo, a legenda da imagem, do vídeo e do documento aceita o nome do cliente, a saudação do horário e as variáveis do fluxo, como a mensagem de texto.

☑️ Na IA que vende pelo catálogo do PDV, a foto do produto que a IA acabou de oferecer chega quando o cliente pede na mensagem seguinte.

☑️ No modo escuro, as dicas, as etiquetas e o editor de tarefas ficaram sem fundos claros.

#### Correções

◽ Na IA do Setor, a foto ou o PDF e a pergunta mandados em seguida recebem uma resposta só, com o arquivo lido.

◽ No PDV e nas Reservas, o cancelamento com código: o **Recusar** do pedido novo também pede o código de quem autoriza, para quem não pode cancelar sozinho; quem autoriza pode ser qualquer pessoa da equipe com código e a permissão de cancelar; o campo **Código de quem autoriza** ganhou o botão **Apagar código**; a reserva cancelada mostra quem cancelou e quem autorizou; e o pedido cancelado pela API mostra a conexão.

◽ No encerramento com venda perdida, a tela final mostra o valor e o motivo, como *"Venda perdida registrada: R$ 150,00 · Preço alto"*.

◽ Nas **Métricas da página** do Link na Bio, os acessos de robôs ficam fora dos cliques, as porcentagens vêm com vírgula, a coluna **Toques** passou a se chamar **Cliques** e a caixa **Página** abre em **Todas as páginas**.

◽ Nos Serviços, no petshop, a agenda, a configuração e a página do atendimento falam de tutor, pet e banhista ou tosador.

◽ Nas Configurações, as **Opções** voltaram a ter abas, com a busca **Pesquisar opção**, que leva direto à opção.

◽ No CRM, na oportunidade, a ajuda do campo **Contato** manda usar o **Alterar contato**.

## Registro da IA

No menu **Registro da IA**, o administrador vê cada resposta da IA que atende o cliente e cada sugestão dada ao atendente. Os registros ficam guardados por 90 dias e começam a contar a partir desta versão: as respostas de antes não aparecem.

A lista mostra **Quando**, **Tipo**, **Atendimento**, **Contato**, **Setor**, **Prompt / atendente**, **Resposta**, **Consultas**, **Tokens** e **Situação**. O tipo é um destes:

➡️ **IA que atende:** a resposta da IA do Setor ao cliente.

➡️ **Agente do fluxo:** a resposta do bloco **Agente de IA** do FlowBuilder Nativo. Em **Prompt / atendente** vai o nome da etapa.

➡️ **Sugestão ao atendente** e **Melhoria de texto:** o que a IA sugeriu ou melhorou a pedido do atendente. Em **Prompt / atendente** vai o nome de quem pediu.

Os filtros do Registro da IA são **De**, **Até**, **Tipo**, **Situação**, **Setor**, **Conexão**, **Prompt**, **Consultas**, **Nº do atendimento** e **Buscar na resposta**. O **EXPORTAR CSV** baixa todos os registros do filtro, não só a página, com a coluna **Motivo**.

Clicada uma linha, a janela mostra **A lógica da resposta** em quatro passos:

➡️ **1. Leu N mensagens da conversa:** as mensagens que a IA leu antes de responder.

➡️ **2. Seguiu as instruções:** de onde vieram as instruções, como o prompt do Setor ou o mini prompt da etapa. O **VER AS INSTRUÇÕES** mostra o texto inteiro que a IA recebeu.

➡️ **3. Fez N consultas aos sistemas:** cada consulta, com o que a IA pediu e o que recebeu.

➡️ **4. Respondeu:** a resposta da IA.

No fim da janela, **Por que a IA respondeu isso?** tem o botão **EXPLICAR O MOTIVO**: a IA configurada nas Integrações lê o registro e explica, em palavras simples, o pedido que atendeu, a instrução que seguiu e as consultas que usou. A explicação fica guardada, com a data, e o botão vira **EXPLICAR DE NOVO**. Na resposta do **Agente de IA** que decidiu a saída do fluxo, o motivo já vem preenchido. O **ABRIR O ATENDIMENTO** abre a conversa.

## Agente de IA no FlowBuilder Nativo

No editor do fluxo, o **+** abre **Escolha uma Ação**, com o card **Agente de IA**. A janela **Adicionar bloco: Agente de IA** tem:

🔘 **Nome da etapa:** o nome que aparece no bloco e no **Registro da IA**.

🔘 **Mini prompt da etapa:** o objetivo e as instruções da IA nesta etapa. Sem ele, a janela avisa *"Escreva o mini prompt da etapa."*.

🔘 **Primeira mensagem (opcional):** enviada ao chegar à etapa. Vazia, a IA abre a conversa seguindo o mini prompt.

🔘 **Categorias (saídas):** cada categoria, com o **Quando sair por ela**, vira uma saída no bloco. Até 8.

🔘 **Mensagem ao sair por uma categoria:** enviada quando o fluxo segue por uma categoria. Vazia, a própria IA responde.

🔘 **Informações a coletar:** a IA pergunta o que faltar e, ao concluir a etapa, grava cada informação como variável do fluxo, para usar como `%nome%` nos blocos seguintes. Até 10.

🔘 **Limite de mensagens do cliente:** passou do limite sem concluir, o fluxo segue por **Não concluído**. Começa em 10.

🔘 **Sem resposta: seguir pela saída depois de (minutos):** com minutos, o bloco ganha a saída **Sem resposta**, para quem não responder nesse tempo.

O bloco **Agente de IA** tem as saídas **Concluído**, **Não concluído**, uma por categoria e, com minutos, **Sem resposta**. Quem conversa é a IA configurada nas Integrações, e cada decisão fica no **Registro da IA**, com o motivo.

⚠️ O mini prompt diz o objetivo da etapa. Se ele mandar concluir num caso que é de uma categoria, a IA conclui, e a categoria não é usada.

## Estatística das saídas do FlowBuilder Nativo

No editor do fluxo, o ícone **Estatística das saídas**, na barra de cima, liga e desliga a estatística, sem deixar alteração por salvar. Ligada, a barra mostra **Hoje**, **7 dias**, **30 dias** e **90 dias**, quantas entradas o fluxo teve no período, **ATUALIZAR** e **ZERAR**.

➡️ **Em cada saída:** a porcentagem e o total de quem seguiu por ela entre os que passaram pelo bloco, como *"33,3% · 4"*.

➡️ **Em cada bloco:** quantas passagens teve no período e quantos pararam ali, porque o fluxo terminou ou o contato não respondeu, como *"12 passagens · 16,7% pararam"*.

O **ZERAR** pede confirmação e recomeça a contagem do zero, nos quatro períodos. Use depois de mudar o fluxo: a contagem é por saída e por destino, e uma ligação nova começa do zero.

## Tags em vários atendimentos

No menu **Pesquisar**, depois de **BUSCAR ATENDIMENTOS**, cada linha ganha uma caixa para marcar, e o cabeçalho, a caixa **Selecionar todos desta página**. Com a página inteira marcada e mais resultados na busca, o **SELECIONAR TODOS OS RESULTADOS DA BUSCA** marca todos.

A barra da seleção tem **LIMPAR SELEÇÃO** e **ADICIONAR TAGS**. A janela **Adicionar tags em N atendimento(s)** recebe as tags escolhidas e avisa: *"As que eles já têm continuam; nenhuma é retirada."*. O andamento aparece como *"Adicionando… 4 de 10"*: mantenha a janela aberta até o **Pronto**. O **PARAR** interrompe, e o que já foi adicionado fica.

As tags em vários atendimentos valem para atendimentos encerrados e em **Aguardando**. Quem não tem a permissão de atribuir tag não vê as caixas de seleção.

## Quadro de atendimentos por Setor

No Quadro de atendimentos, na visão **ATENDENTES**, o **Filtrar por Setores** lista os Setores de quem olha. Com um Setor marcado, ficam a coluna **Pendentes** e uma coluna para cada pessoa com atendimento daquele Setor, só com os cards dele, mesmo quando a pessoa é de outro Setor.

Quem é do Setor e não tem atendimento nele não ganha coluna. Sem o filtro, a visão **ATENDENTES** volta a mostrar todas as colunas.

## Legenda com variáveis no FlowBuilder Nativo

No bloco **Conteúdo**, a legenda da imagem e do documento aceita as variáveis do sistema, como `{{firstName}}` e a saudação do horário, `{{ms}}`, e as variáveis do fluxo, como `%produto%`, do mesmo jeito que a mensagem de texto.
