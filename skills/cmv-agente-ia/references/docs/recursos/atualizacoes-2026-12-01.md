# Atualizações 01/12/2026

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-01
- **Categoria:** Recursos
- **Menu:** Atualizações › Atualizações 12/2026 › Atualizações 01/12/2026

---

🧩 Atualizações de 1 de dezembro de 2026.

Todas as novidades abaixo estão disponíveis a partir da versão **WS-30.322.0**. Para ver a sua, clique no ícone do perfil, no fim do menu.

#### Novidades

⚡️ Na tag de encerramento, a opção **Registrar como venda perdida**: o encerramento pede o motivo da perda, e a **Pesquisa de atendimentos** mostra quantas vendas se perderam, o valor e os motivos.

⚡️ No PDV e nas Reservas, cancelar pode exigir o código de um supervisor: o cadastro do usuário ganhou as permissões **Pode cancelar pedidos do PDV** e **Pode cancelar reservas** e o campo **Código de autorização (supervisor)**.

⚡️ Nos Prompts OPEN.AI, a opção **Interpretar imagens e arquivos**: a IA do Setor lê as fotos, os PDFs, os documentos do Word, as planilhas e os arquivos de texto que o cliente envia e responde sobre eles.

⚡️ No CRM, a oportunidade ganhou o **Acompanhamento para quem indicou**: um link sem login, com a etapa e o histórico da venda, para enviar a quem indicou o cliente.

☑️ Ainda no CRM, o **Alterar contato** troca o contato da oportunidade quando a negociação passa para outra pessoa.

◽ Na página do acompanhamento, a negociação que não avançou mostra **Encerrada em**.

⚡️ No Link na Bio, as **Métricas da página**: visitantes únicos, acessos, cliques e a taxa de cliques, com a origem das visitas, o aparelho, as cidades e os horários de pico.

⚡️ No template enviado pela API, o **Reenvio automático**: o template que não chega ao cliente pela conexão oficial do WhatsApp é enviado de novo sozinho, até duas vezes.

☑️ Ainda nos templates, criar um template começa com os campos vazios, a prévia muda com a categoria e o fim é um botão só, **ENVIAR PARA APROVAÇÃO**.

☑️ Na conversa, o arquivo do cabeçalho do template enviado pela API aparece para baixar, e o balão da falha reenvia o template até no atendimento encerrado.

☑️ Na conversa pela conexão oficial do WhatsApp, o **Custo Meta** fica abaixo do nome do atendente.

⚡️ Nos Projetos, o **Roteiro do Evento** ganhou item no menu: o que está acontecendo, o próximo e os atrasados.

#### Melhorias

☑️ No Meu dia, cada tarefa mostra com quem é: o contato, a oportunidade e o projeto. O administrador e o supervisor podem ver o dia de outra pessoa da equipe, só para consultar.

◽ Ainda no Meu dia, o supervisor vê só as pessoas que gerencia, sem os administradores, e os títulos levam o nome da pessoa.

☑️ Nos avisos das tarefas pelo WhatsApp, o lembrete e o resumo dizem com quem é cada tarefa, e a tela explica até quando o resumo ainda chega no mesmo dia.

#### Correções

◽ Na busca da barra de cima e do **Ctrl+K**, aparecem os atendimentos que aguardam nos seus Setores, a situação do projeto é a mesma da tela dos Projetos, e quem tem **Acesso Limitado** não vê os contatos.

◽ Na recuperação de senha, a tela responde igual para qualquer e-mail, sem revelar quem tem acesso, e o aviso ao administrador no sino chega no máximo a cada 6 horas para a mesma pessoa e o mesmo motivo.

◽ Nos Serviços, no petshop, mais telas falam de atendimento, tutor e produtos, como **CANCELAR ATENDIMENTO** e **AVISAR O TUTOR**, e o **Novo atendimento** pede o contato ou o nome do tutor.

◽ Nos Chats, com um menu aberto, o **Esc** fecha só o menu; com texto digitado, o Esc não fecha a conversa.

◽ No Quadro de atendimentos, o selo da regra fica só nos cards que ela organizou, e a janela de regras explica as fases e onde chega cada aviso.

◽ Os grupos vão direto ao Setor escolhido também nas conexões WhatsApp PRO.

◽ No webhook da conexão, a transferência que deixa o atendimento em **Aguardando** chega com o estado certo.

## Venda perdida no encerramento

No menu **Tags  ›  editar a tag**, aba **Geral**, o bloco **Venda** ganhou a opção **Registrar como venda perdida**. Com ela, o encerramento com aquela tag registra que a venda não aconteceu e pede o motivo da perda. Marcada, a opção mostra mais duas:

🔘 **Motivo da perda obrigatório:** o encerramento não segue sem o motivo.

🔘 **Motivos sugeridos:** um por linha. Eles aparecem para o atendente escolher com um toque, e ele também pode escrever outro.

A venda perdida não anda junto com o **Contar como venda no ranking**: a tag é uma ou outra. O **Solicitar valor de venda ao encerrar** continua valendo com ela.

No **Resolver**, a tag aparece com o selo **Venda perdida**, e o passo **Perda** pergunta *"Por que a venda foi perdida?"*, com os motivos sugeridos em botões e o campo para escrever outro, de até 200 caracteres. Quando a tag pede o valor, o mesmo passo pergunta *"Qual era o valor da venda?"*. Com o motivo obrigatório e o campo vazio, a tela avisa *"Esta tag pede o motivo da perda."* e o **PRÓXIMO** não libera.

Na **Pesquisa de atendimentos**, o administrador e o supervisor veem no rodapé quantas vendas se perderam, o valor somado e os motivos, com quantas vezes cada um apareceu. A coluna **VALOR** mostra *Venda perdida* com o motivo, e a planilha baixada ganha a coluna **Motivo da perda**. O atendente não vê o rodapé nem a planilha.

No ranking de vendas, a venda perdida não soma venda nem valor, mas conta como encerramento.

## Código do supervisor para cancelar no PDV e nas Reservas

No menu **Equipe  ›  editar o usuário**, o cadastro ganhou três campos:

🔘 **Código de autorização (supervisor):** na aba **Geral**, de 4 a 8 números. Com ele, a pessoa autoriza o cancelamento de quem não pode cancelar sozinho. O campo aparece para todos os perfis e, depois de gravado, volta vazio: deixar em branco mantém o código atual.

🔘 **Pode cancelar pedidos do PDV:** na aba **Permissões**. Vale para o pedido, o Painel de pedidos e o item da comanda.

🔘 **Pode cancelar reservas:** também na aba **Permissões**.

As duas permissões chegaram em **Sim** para todos: nada muda até a empresa pôr **Não** em alguém.

Com **Não**, cancelar abre a janela **Autorização do supervisor**: escolha quem autoriza em **Supervisor**, digite o **Código do supervisor** e clique em **Autorizar e cancelar**. Quando o motivo do cancelamento ainda não foi pedido, a janela pede também o motivo. **Voltar** não cancela.

O pedido cancelado mostra quem cancelou e quem autorizou, como *"Cancelado por Ana · Autorizado por Carla — Cliente desistiu"*.

O código errado mostra *"Código do supervisor incorreto."*. Depois de várias tentativas erradas, o código fica bloqueado por 15 minutos, no PDV e nas Reservas juntos.

## A IA do Setor lê fotos e arquivos

No menu **Prompts OPEN.AI  ›  Editar**, a **Configuração do Prompt** ganhou a opção **Interpretar imagens e arquivos**, logo abaixo do campo **Prompt**. Ligada, a IA do Setor lê as fotos, os PDFs, os documentos do Word, as planilhas e os arquivos de texto que o cliente envia e responde sobre eles.

Os prompts criados a partir de agora já vêm com a opção ligada. Os que já existiam ficam com ela desligada: para usar, ligue a opção em cada prompt.

O cliente manda a foto do pedido e depois pergunta: a resposta vem com o que está na foto, e a IA lembra da foto nas respostas seguintes. Com a opção desligada, a IA não lê o arquivo.

⚠️ Para as fotos, o modelo escolhido no prompt precisa aceitar imagens.

## Acompanhamento para quem indicou e troca de contato no CRM

Na oportunidade, aba **Dados Gerais**, entre os anexos e as propostas, o bloco **Acompanhamento para quem indicou** gera o link para enviar a quem indicou a venda. A página abre sem login e mostra a etapa atual e o histórico da venda, com só o primeiro nome do cliente e do responsável.

➡️ **Gerar link**, **Copiar link** e **Abrir a página:** criam, copiam e abrem o link do acompanhamento.

➡️ **Mostrar o valor da venda:** o valor só aparece na página com essa opção ligada.

➡️ **Revogar link:** quem recebeu não consegue mais abrir, e um link novo terá outro endereço.

O bloco mostra quando o link foi aberto pela primeira vez, e o **Histórico** da oportunidade registra o link gerado, o link revogado e a primeira abertura. A negociação que não avançou mostra **Encerrada em** na página do acompanhamento.

O **Alterar contato**, ao lado do contato, no alto de **Dados Gerais**, troca o contato da oportunidade quando a negociação passa para outra pessoa. O valor, a etapa, o responsável, os produtos, os comentários e as atividades continuam, e o **Histórico** registra *"Mudou de contato"*, com o contato antigo e o novo.

Na conexão de WhatsApp, a oportunidade passa para a conversa do contato novo na mesma conexão. No Chat Externo, a oportunidade fica sem conversa vinculada.

## Métricas do Link na Bio

No menu **Link na Bio**, o painel **Métricas da página** mostra **Visitantes únicos**, **Acessos**, **Cliques** e a taxa de cliques, por dia ou por semana, em 7, 30 ou 90 dias, em gráfico ou em tabela.

➡️ **Origem das visitas:** Instagram, WhatsApp, Facebook, Google, acesso direto e outros sites.

➡️ **Dispositivo**, **Localização aproximada**, com a cidade e o estado, e **Horários de pico**.

➡️ **Cliques por botão:** os cliques de cada botão da página e quantos viraram conversa.

Só o administrador vê as métricas. Os acessos passam a contar a partir desta versão.

## Reenvio automático e criar template

No menu **Configurações  ›  Opções**, aba **Automação**, seção **Mensagens automáticas**, a opção **Reenvio automático do template enviado pela API** envia de novo o template que não chega ao cliente pela conexão oficial do WhatsApp: até 2 vezes, em 30 segundos e em 3 minutos.

A opção vem em **Habilitado**. Em **Desabilitado**, a falha fica registrada no atendimento e nada é reenviado.

Na **Gestão de Templates**, o **NOVO TEMPLATE** começa com os campos vazios: o exemplo de cada categoria aparece só como dica, e a prévia muda com a categoria escolhida. Cada botão mostra quantos caracteres cabem no texto, e o fim é um botão só, **ENVIAR PARA APROVAÇÃO**.

## Com quem é cada tarefa e o dia da equipe no Meu dia

No Meu dia, a linha abaixo do título de cada tarefa diz com quem ela é: o contato, a oportunidade e o projeto, com a hora.

O administrador e o supervisor têm, no alto da tela, o seletor que abre em **Meu dia**: escolhida uma pessoa, a tela mostra o dia dela, com os números, as tarefas, as menções e as oportunidades dela, e os títulos levam o nome da pessoa, como *"Tarefas de Ana"*. É só para consultar: no dia de outra pessoa não dá para concluir tarefa, marcar menção como lida nem criar tarefa. O atendente não tem o seletor.

O supervisor vê só as pessoas que gerencia, sem os administradores. Com **Restringir acesso apenas aos setores específicos** ligado no cadastro dele, aparecem só as pessoas dos Setores dele.

Nos avisos das tarefas pelo WhatsApp, o lembrete e o resumo do dia trazem com quem é cada tarefa. A tela dos avisos explica: ligado ou mudado até 3 horas depois do horário escolhido, o resumo ainda chega no mesmo dia; depois disso, ele começa no dia seguinte.
