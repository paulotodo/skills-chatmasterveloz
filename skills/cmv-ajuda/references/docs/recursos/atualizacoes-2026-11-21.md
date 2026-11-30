# Atualizações 21/11/2026

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-11-21
- **Categoria:** Recursos
- **Menu:** Atualizações › Atualizações 11/2026 › Atualizações 21/11/2026

---

🧩 Atualizações de 21 de novembro de 2026.

Todas as novidades abaixo estão disponíveis a partir da versão **WS-30.149.0**. Para ver a sua, clique no ícone do perfil, no topo da tela: a versão aparece no fim do menu.

#### Novidades

⚡️ **Mensagem a todos os atendimentos:** no Atendimento, o **Quadro de atendimentos** ganhou, na coluna de cada pessoa, o envio de uma mensagem a todos os atendimentos dela, com os envios em **Agendamentos**.

☑️ **Transferir pelo Quadro:** arrastar o card até a coluna de alguém pergunta antes e, confirmado, o card vai na hora para a coluna da pessoa, com o selo **Aguardando aceitar**.

☑️ **Finalizar pelo card:** o **FINALIZAR** do card abre o mesmo pop-up de encerrar do atendimento, com despedida, sem despedida ou com avaliação.

☑️ **Menu do atendimento no celular:** todas as ações aparecem com nome, e o **Ver Arquivos** abre os arquivos da conversa.

◽ **PDF da conversa:** em **Pesquisar**, o PDF vem sem os rótulos técnicos acima das mensagens.

⚡️ **Menção com @:** nas Tarefas, o @ em qualquer campo de comentário da tarefa chama um colega, que recebe o aviso na hora.

☑️ **Comentário na tarefa aberta:** ainda nas Tarefas, o comentário ganhou a mesma formatação, a tela cheia e o anexo da lista de tarefas.

☑️ **Conexão dos avisos das tarefas:** no perfil, os avisos das tarefas no WhatsApp ganharam a **Conexão que envia**.

◽ **Tarefa sem acesso:** quem não tem acesso a uma tarefa não abre nem altera a tarefa, nem pelo link copiado, e vê o aviso de sem acesso.

◽ **Tela cheia e tempo somado:** a tela cheia da descrição não derruba mais a página, e o tempo somado das tarefas em execução cresce ao vivo.

⚡️ **Rodízio que aguarda na fila:** nos Rodízios, a opção **Aguardar na mesma fila e redistribuir assim que um desocupa** deixa o atendimento esperando a vez no mesmo Setor quando ninguém está disponível.

◽ **Prazo do retorno:** nos Setores com o **Retornar ao mesmo atendente**, o aviso de prazo esgotado é enviado ao webhook quando o prazo acaba sem resposta do cliente.

#### Melhorias

☑️ **Vendas perdidas:** na **Avaliação pela IA**, o aviso da aba desligada diz o caminho completo até **Produtos em falta (vendas perdidas)**, e o botão **Abrir a configuração** leva direto à opção.

◽ **Assistente de IA:** responde com os nomes da tela, inclusive o do canal.

#### Correções

◽ **Status pelo expediente:** com o **Status automático pelo expediente** ligado, o atendente fica offline sozinho no fim do expediente e volta a online no começo.

◽ **Reabrir no Chat Externo:** o **Reabrir** volta o atendimento no mesmo Setor em que estava.

◽ **Dashboard:** o bloco **API Oficial: envios e custo** só aparece para quem tem conexão oficial do WhatsApp, e o **Resumo automático** mostra as duas médias com a mesma regra.

◽ **Link na Bio:** cada toque num botão conta como **Lead** no Pixel da Meta e no Google Analytics.

◽ **Conversa privada:** no Chat Interno, quem é de fora não consegue mais escrever na conversa privada.

◽ **Bloco Enviar e-mail:** no FlowBuilder Nativo, a ajuda do campo **Para** volta a mostrar o exemplo de variável.

◽ **Mail Marketing:** é só da gestão, e o atendente que tenta abrir vê o aviso.

## Mensagem a todos os atendimentos

No menu **Quadro de atendimentos**, na visão **Atendentes**, a coluna de cada pessoa com atendimento ganhou o ícone do avião de papel, **Enviar mensagem a todos os atendimentos deste atendente**.

➡️ O ícone abre a janela **Mensagem a todos os atendimentos**. A prévia diz quantos atendimentos abertos são e de quantos contatos: quem aparece em mais de um atendimento recebe a mensagem uma vez.

➡️ Em **Enviar pela conexão**, escolha a conexão; cada opção mostra quantos contatos vão por ela.

➡️ A **Mensagem** aceita o nome de cada contato: escreva `{{name}}` ou `{{firstName}}` no texto.

➡️ Em **Intervalo entre os envios**, escolha de 15 segundos a 5 minutos. Cada contato vira um agendamento, um depois do outro, começando em 1 minuto, e o botão **Agendar para N contato(s)** confirma.

➡️ Os envios aparecem no menu **Agendamentos**, onde dá para acompanhar cada um e, com **Excluir**, cancelar.

➡️ Os filtros do Quadro valem para quem recebe a mensagem a todos: com a busca do Quadro, só entram os atendimentos que ela mostra. Atendimento que ainda aguarda a pessoa aceitar não recebe.

➡️ Só administrador e supervisor veem o botão da mensagem a todos.

## Transferir pelo Quadro

➡️ Na visão **Atendentes** do **Quadro de atendimentos**, arrastar o card até a coluna de alguém abre a pergunta **Transferir para …?**: o atendimento passa para a pessoa, no mesmo Setor, e fica aguardando que ela aceite, como o **Transferir** da conversa quando a empresa liga **Aguardando com dono: só ele vê?** e **Transferência para operador deixa no Aguardando (MEUS)?**.

➡️ Confirmado, o card vai na hora para a coluna da pessoa, com o selo **Aguardando aceitar**.

➡️ A pessoa vê o atendimento em **Aguardando (MEUS)**, a aba que aparece com **Aguardando com dono: só ele vê?** ligada; sem essa opção, ele fica no **Aguardando** dela. Ao aceitar, o atendimento abre com ela, e o selo some. Nada é enviado ao cliente na transferência pelo Quadro.

## Finalizar pelo card

➡️ Com **Mostrar o botão de encerrar nos cards** ligado no **Quadro de atendimentos**, o **FINALIZAR** do card abre a janela do atendimento com o mesmo pop-up de encerrar do topo da conversa: **Encerrar com despedida**, **Encerrar sem despedida** ou **Encerrar com avaliação**.

## Menu do atendimento no celular

➡️ No celular, com as ações **Todas à mostra**, o menu do atendimento mostra todas as ações com nome, de **Resolver** a **Deletar Ticket**.

➡️ **Ver Arquivos** abre a janela **Arquivos da Conversa**, com os arquivos trocados na conversa. Com as ações **Agrupadas**, o **Ver Arquivos** fica no **Mais**, no grupo **Organização**.

## PDF da conversa

➡️ No menu **Pesquisar**, o **Exportar PDF** do atendimento e o **PDF de toda a conversa com o contato** vêm sem os rótulos técnicos que apareciam acima das mensagens.

## Menção com @ nas Tarefas

➡️ Em qualquer campo de comentário da tarefa (a aba **Comentários** da tarefa aberta, os comentários na lateral e a janela **Comentários** da lista), o **@** abre a lista de nomes para chamar um colega.

➡️ Quem foi mencionado recebe na hora, no sino, o aviso **Você foi mencionado em uma tarefa**, e o clique abre os comentários da tarefa.

## Comentário na tarefa aberta

➡️ Na janela **Editar Tarefa**, a aba **Comentários** ganhou o mesmo editor da lista de tarefas: a barra de formatação, a **Tela cheia** e o **Anexar arquivo**.

## Conexão dos avisos das tarefas

➡️ Em **Minha conta**, no **Perfil**, o bloco **Avisos das minhas tarefas no WhatsApp** ganhou o campo **Conexão que envia**: a **Automática**, que usa a conexão padrão do usuário ou a da empresa, ou uma conexão de WhatsApp da empresa escolhida na lista.

➡️ Assim, os avisos das tarefas são enviados sempre pelo mesmo número da empresa.

## Tarefa sem acesso

➡️ Quem não tem acesso a uma tarefa não abre nem altera a tarefa, nem pelo link copiado, e vê o aviso: "Você não tem acesso a esta tarefa. Peça a quem criou para compartilhá-la com você."

➡️ Quem criou a tarefa, o responsável, quem está em **Compartilhar**, o supervisor e o administrador seguem abrindo a tarefa.

## Rodízio que aguarda na fila

No menu **Rodízios**, no cadastro do rodízio, a primeira opção de **Se não encontrar operador disponível (offline ou no limite de atendimentos), mover para** é **Aguardar na mesma fila e redistribuir assim que um desocupa**.

➡️ Quando ninguém do rodízio está disponível, offline ou no limite de atendimentos, o atendimento fica em **Aguardando**, no mesmo Setor, sem ir para outro Setor.

➡️ O rodízio entrega, na ordem de chegada, assim que alguém fica online ou desocupa, em poucos segundos.

➡️ O atendimento encerrado, assumido ou movido para outro Setor sai da espera do rodízio. Nos **Logs (24h)** do rodízio, a espera aparece com o tipo **Espera**, a posição de cada atendimento e quanto tempo ele esperou.

➡️ Com a opção **Aguardar na mesma fila e redistribuir assim que um desocupa** desligada, quem estava esperando segue para o transbordo do rodízio.

## Vendas perdidas

➡️ Na **Avaliação pela IA**, com o registro dos produtos em falta desligado, o aviso da aba **Vendas perdidas** diz o caminho completo: Configurações, Opções, Automação, Avaliações, Avaliação pela IA, **Produtos em falta (vendas perdidas)**.

➡️ O botão **Abrir a configuração** leva direto ao bloco **Produtos em falta (vendas perdidas)**, em destaque, com a opção **Registrar os produtos em falta** à vista. O botão aparece para o administrador; o supervisor vê o aviso.

## Assistente de IA

➡️ O **Assistente de IA** responde com os nomes da tela: a situação do atendimento, como **Aguardando** ou **Encerrado**, e o canal, como **Chat Externo**, no texto e na tabela.

## Status pelo expediente

No menu **Configurações  ›  Opções**, aba **Geral**, seção **Gerenciamento de Expediente**, está a opção **Status automático pelo expediente**.

➡️ Com o **Status automático pelo expediente** ligado, o atendente fica offline sozinho fora do expediente (no fim do dia, no intervalo e na folga) e volta a online no começo do expediente, se estiver com o painel aberto, sem recarregar a tela.

➡️ Vale o horário próprio do cadastro de cada usuário ou o **Horário padrão para todos os usuários**.

## Reabrir no Chat Externo

➡️ No Chat Externo, o **Reabrir** da conversa encerrada volta o atendimento no mesmo Setor em que estava, com quem reabriu.

## Dashboard

➡️ No **Dashboard**, o bloco **API Oficial: envios e custo** só aparece para quem tem conexão oficial do WhatsApp, e conta só o que foi enviado por ela.

➡️ No **Resumo automático**, as duas médias seguem a mesma regra: a primeira resposta e a resolução aparecem em horas quando passam de uma hora, e a diferença vem na mesma unidade.

## Link na Bio

➡️ Com o Pixel da Meta e o Google Analytics ligados para o **Link na Bio**, cada toque num botão conta como **Lead**, com o nome do botão.

#### O que você precisa fazer

➡️ No menu **Rodízios**, no cadastro do rodízio, escolha **Aguardar na mesma fila e redistribuir assim que um desocupa** se quiser que o atendimento espere em vez de ir para outro Setor.

➡️ No menu **Configurações  ›  Opções**, aba **Geral**, ligue o **Status automático pelo expediente** para o status seguir o horário de cada um.

➡️ Cada pessoa pode escolher, em **Minha conta**, no **Perfil**, a **Conexão que envia** os avisos das tarefas.

O resto não exige ação.
