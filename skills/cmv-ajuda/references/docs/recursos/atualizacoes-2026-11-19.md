# Atualizações 19/11/2026

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-19
- **Categoria:** Recursos
- **Menu:** Atualizações › Atualizações 11/2026 › Atualizações 19/11/2026

---

🧩 Atualizações de 19 de novembro de 2026.

Todas as novidades abaixo estão disponíveis a partir da versão **WS-30.125.0**. Para ver a sua, clique no ícone do perfil, no topo da tela: a versão aparece no fim do menu.

#### Novidades

⚡️ **Ações do topo do ticket:** no Atendimento, uma opção nova deixa à mostra só **Resolver** e **Transferir**, e o resto vai para o botão **Mais**, organizado por grupo, com uma linha de ajuda em cada ação e uma busca.

◽ **Busca pelo cadastro:** ainda no Atendimento, a busca da lista de atendimentos, o **Filtro por Contato** de **Pesquisar** e o **Novo Agendamento** acham o contato pelo CPF ou CNPJ, pelo e-mail e pelas informações adicionais.

◽ **Nota de reabertura:** diz em qual Setor o atendimento voltou.

◽ **Despedida e pesquisa de satisfação:** são enviadas de novo, sozinhas, quando a entrega falha depois do encerramento.

⚡️ **Setor de transbordo:** nos Setores, o **Retornar ao mesmo atendente** ganhou um campo: quando o cliente responde logo depois do encerramento e quem o atendia está offline, o atendimento vai para o Setor de transbordo, sem passar pelo fluxo.

⚡️ **Vendas perdidas:** na **Avaliação pela IA**, a avaliação anota cada produto que o atendente disse não ter, e a aba **Vendas perdidas** mostra os produtos, quantas vezes faltaram, para quantos clientes e a fala do atendente. O **Assistente de IA** responde sobre eles.

◽ **Assistente de IA:** acerta as reservas canceladas no mês, as diárias e as turmas, as oportunidades ganhas no mês e as tarefas vencidas, e a tabela não encolhe mais numa conversa longa.

⚡️ **Respostas do fluxo da nota:** nas Avaliações, a resposta que o cliente dá no fluxo depois da nota, e que o fluxo grava numa variável, fica guardada na avaliação.

⚡️ **Preço na conversa:** no PDV, a consulta de preço e estoque envia o preço do produto na conversa, com a foto se você quiser.

⚡️ **Notas e encerramento pela API:** o sistema da empresa passa a receber as notas e os registros internos do atendimento, e o aviso de encerramento também quando a própria integração encerra.

⚡️ **Retorno ao mesmo atendente pela API:** ao encerrar um atendimento, a integração define o retorno daquele atendimento, os minutos e o Setor de transbordo, e recebe um aviso quando o atendimento volta, quando vai para o transbordo ou quando o cliente responde depois do prazo.

◽ **Botões e listas no Instagram e no Messenger:** pela API, o toque do cliente aparece na conversa, e a mensagem fica uma vez só.

◽ **WebChat pela API:** o texto enviado pela integração chega ao visitante, e o envio para um contato de outro canal é recusado.

⚡️ **Mail Marketing:** um módulo novo para campanhas de e-mail em massa, com listas, modelos montados em blocos, personalização, agendamento, ritmo de envio por minuto, e-mail de teste e o relatório de entregas, aberturas e cliques.

⚡️ **Conexão oficial:** nas Conexões, o card da conexão oficial do WhatsApp mostra o nome verificado e os dados da conta, com o botão **Copiar o ID**.

#### Melhorias

☑️ **Meus números:** no Dashboard, o **Meus números** aparece no menu também do atendente com **Acesso Limitado**, quando a empresa libera.

◽ **Links do Dashboard:** o link copiado em **Visões** abre o Dashboard com o mesmo período e o mesmo Setor, e o link do **Aviso dos alertas**, no WhatsApp e no sino, abre a lista do alerta.

◽ **Resumo automático:** mostra um traço onde não há dado e avisa quando não houve atendimento no período, em vez de mostrar zeros.

#### Correções

◽ **Botões do fluxo no WebChat:** no FlowBuilder Nativo, os avisos de que o visitante entrou no site ou preencheu o formulário não contam mais como resposta aos botões do fluxo, e só a última mensagem com opções aceita o toque.

◽ **Aviso ao cliente das Tarefas:** o aviso que não pode ser enviado diz o motivo na tarefa, e **Atualizar** tenta de novo sem repetir o aviso já enviado.

◽ **Logs de Auditoria:** no **Registro de Atividades**, os **Logs de Auditoria** mostram a reabertura sem detalhes técnicos internos.

## Ações do topo do ticket

No menu **Configurações  ›  Opções**, aba **Atendimento**, a seção **Conversa** ganhou a opção **Ações do topo do ticket**, com duas escolhas.

➡️ **Todas à mostra (o que não couber vai para o ⋯):** as ações ficam em ícones no topo da conversa, e o que não cabe vai para os três pontinhos.

➡️ **Agrupadas: Resolver e Transferir à mostra, o resto no Mais:** no topo da conversa ficam só **Resolver**, **Transferir** e o botão **Mais**.

➡️ No **Mais**, as ações vêm em grupos (**Atendimento**, **Comunicação**, **IA e resumos** e **Organização**), cada uma com uma linha de ajuda. O campo **Buscar ação** acha a ação pelo nome ou pela ajuda: digite "resumo", e aparecem as ações de resumo.

➡️ As **Ações do topo do ticket** valem também na janela do **Quadro de atendimentos**. No celular, o **Mais** abre como uma gaveta embaixo da tela.

## Busca pelo cadastro do contato

➡️ A busca da lista de atendimentos (**Nome, número, CPF ou e-mail...**), o **Filtro por Contato** de **Pesquisar** e as **Informações do Contato** do **Novo Agendamento** acham o contato pelo CPF ou CNPJ, com ou sem pontuação, pelo e-mail, inteiro ou em parte, e pelas informações adicionais, sem diferença de maiúscula.

➡️ A busca pelo cadastro vale para administrador, supervisor e atendente.

## Setor de transbordo

No menu **Setores & Chatbot**, na janela do Setor, aba **Geral**, com **Retornar ao mesmo atendente** ligado, chegou o campo **Setor de transbordo (atendente offline)**, logo abaixo de **Minutos para o retorno**.

➡️ Se o cliente responde dentro do tempo e quem o atendia está online, o atendimento volta para essa pessoa, como já era.

➡️ Se quem o atendia está offline, o atendimento vai para o Setor escolhido no campo **Setor de transbordo**, em **Aguardando**, sem passar pelo fluxo, e a conversa ganha uma nota dizendo para onde ele foi.

➡️ Com **Nenhum — fica na fila deste Setor**, o atendimento espera no próprio Setor, sem atendente. A lista do campo traz os outros Setores da empresa.

## Vendas perdidas

No menu **Configurações  ›  Opções**, aba **Automação**, seção **Avaliações**, o bloco **Produtos em falta (vendas perdidas)** tem a opção **Registrar os produtos em falta**. Ligada, a **Avaliação pela IA** registra cada produto que o atendente disse não ter em estoque, com a fala dele.

➡️ No menu **Avaliação pela IA**, a aba **Vendas perdidas** mostra **Produto**, **Vezes**, **Clientes** e **Última vez**, com filtro de período, **Atendente** e **Setor**.

➡️ **Ver exemplos** abre a fala do atendente, com o link **abrir o atendimento**.

➡️ Só entram nas vendas perdidas as avaliações feitas com **Registrar os produtos em falta** ligado. A opção é do administrador; a aba aparece para administrador e supervisor.

➡️ O **Assistente de IA** responde sobre os produtos em falta: pergunte, por exemplo, "Quais produtos estão perdendo venda?".

## Assistente de IA

➡️ O **Assistente de IA** acerta as reservas canceladas no mês, as diárias e as turmas, as oportunidades ganhas no mês e as tarefas vencidas.

➡️ Numa conversa longa com o **Assistente de IA**, cada tabela fica com todas as linhas, sem encolher, e a conversa rola.

## Respostas do fluxo da nota

➡️ Quando a avaliação leva o cliente a um fluxo depois da nota, a resposta que ele dá a uma pergunta do fluxo, e que o fluxo grava numa variável, fica guardada na avaliação.

➡️ No **Relatório de Avaliações**, a coluna **Nota** mostra quantas respostas a avaliação tem, e **Detalhes da avaliação** traz o bloco **Respostas do fluxo da nota**, com cada pergunta, a variável e a resposta.

➡️ O arquivo exportado do **Relatório de Avaliações** ganha a coluna **Respostas do fluxo**.

## Preço na conversa

➡️ No atendimento, a janela **Preço e estoque** ganhou, em cada produto, o botão **Enviar na conversa**. O cliente recebe o nome do produto e o preço.

➡️ Com a caixa **Enviar com a foto do produto** marcada, o cliente recebe a foto, com o nome e o preço na legenda. Produto sem foto vai só com o texto, e a caixa fica lembrada no navegador.

## Notas, encerramento e retorno pela API

➡️ O sistema da empresa passa a receber as notas e os registros internos do atendimento, feitos pela tela ou pela API.

➡️ O aviso de encerramento também chega quando a própria integração encerra o atendimento.

➡️ Ao encerrar um atendimento pela API, a integração define, só para aquele atendimento, se o retorno ao mesmo atendente fica ligado, por quantos minutos e para qual Setor de transbordo.

➡️ O sistema da empresa recebe um aviso quando o atendimento volta para quem o atendia, quando vai para o transbordo e quando o cliente responde depois do prazo.

## Botões e listas no Instagram e no Messenger

➡️ Nos botões e nas listas enviados pela API ao Instagram e ao Messenger, o toque do cliente aparece na conversa como mensagem dele, e a mensagem com as opções fica gravada uma vez só.

## Meus números

➡️ Com a opção **Atendente vê os próprios números** ligada, no menu **Configurações  ›  Opções**, aba **Atendimento**, o atendente com **Acesso Limitado** também tem **Meus números** no menu, junto de **Chats**.

## Links do Dashboard

➡️ Em **Visões**, **Copiar o link com os filtros** gera um link que abre o Dashboard com o mesmo período e o mesmo Setor.

➡️ O **Aviso dos alertas**, no WhatsApp pelo link **Ver a lista** e no sino, abre a lista do alerta.

## Resumo automático

➡️ Onde não há dado, o **Resumo automático** mostra um traço (—) no lugar do zero.

➡️ Quando não houve atendimento no período, a mensagem diz "Sem atendimentos no período." e, sem alertas, "Nenhum alerta aberto.".

➡️ Com atendimentos nos dois períodos, cada número do **Resumo automático** traz o valor anterior e a diferença.

## Botões do fluxo no WebChat

➡️ No WebChat, os avisos "🌐 Visitante acessou o site" e "📝 Visitante preencheu o formulário" ficam como nota interna e não contam mais como resposta aos botões do fluxo: os botões esperam o toque do visitante.

➡️ Só a última mensagem com opções aceita o toque, e as opções das mensagens anteriores ficam desativadas.

## Aviso ao cliente das Tarefas

➡️ O aviso ao cliente que não pode ser enviado diz o motivo na janela da tarefa, por exemplo quando o contato não é de WhatsApp: "Não foi enviado: o cliente é um contato do Messenger e não tem número de WhatsApp — escolha na tarefa um contato de WhatsApp".

➡️ Com **Avisar ao salvar (se ainda não avisou)** marcado, o botão **Atualizar** tenta de novo, sem repetir o aviso que já foi enviado.

#### O que você precisa fazer

➡️ No menu **Configurações  ›  Opções**, aba **Atendimento**, seção **Conversa**, escolha as **Ações do topo do ticket**.

➡️ Nos Setores que usam o **Retornar ao mesmo atendente**, escolha na aba **Geral** o **Setor de transbordo**.

➡️ Para ver as vendas perdidas, ligue **Registrar os produtos em falta**, no menu **Configurações  ›  Opções**, aba **Automação**, seção **Avaliações**.

O resto não exige ação.
