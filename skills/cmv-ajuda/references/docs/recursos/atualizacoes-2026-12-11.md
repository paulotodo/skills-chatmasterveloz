# Atualizações 11/12/2026

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-11
- **Categoria:** Recursos
- **Menu:** Atualizações › Atualizações 12/2026 › Atualizações 11/12/2026

---

🧩 Atualizações de 11 de dezembro de 2026.

Todas as novidades abaixo estão disponíveis a partir da versão **WS-30.477.0**. Para ver a sua, clique no ícone do perfil, no fim do menu.

#### Novidades

⚡️ O **Offline por inatividade**: com uma opção nova, o atendente parado passa para Offline sozinho, sai da distribuição e volta para Online na próxima ação.

☑️ Nas Férias e afastamentos, o supervisor escolhe só os próprios Setores como destino dos atendimentos de quem se afasta.

⚡️ Nos Leads de anúncio, a seção **Leads para recuperar** mostra quem veio de um anúncio e não seguiu a conversa, e vira uma lista de contatos para a Campanha.

⚡️ Ainda nos Leads de anúncio, os leads dos formulários de anúncio podem chegar pelas integrações, e um webhook avisa cada lead novo e cada lista criada.

⚡️ Nas Chamadas, a empresa pode pedir a **autorização do cliente antes de gravar**, e a pergunta já vem ligada.

⚡️ No atendimento, a janela de transferir ganhou a **Observação**, que entra na conversa como nota interna para quem recebe.

⚡️ No FlowBuilder Nativo, o menu do card do fluxo ganhou **Ativar** e **Desativar**, e o Setor ligado a um fluxo desativado continua atendendo.

#### Melhorias

☑️ No PDV, quem tem loja no cadastro já começa a venda em **A minha loja (ou a padrão)**, o Chat Externo e o WebChat podem ser ligados a uma loja, e o saldo de cada variação aparece por loja.

◽ Ainda no PDV, a IA que vende, com a loja fechada pelo horário ou por um dia fechado, avisa o motivo e quando a loja abre, e não monta o pedido.

☑️ Nos E-mails, o que você exclui no provedor some da caixa da plataforma, e o que arquiva vai para o **Arquivo**, sem apertar **Atualizar**.

#### Correções

◽ No Chat Externo, a saudação no máximo uma vez por dia passou a valer.

◽ No WebChat, com a conversa pausada, o visitante vê a mensagem como não enviada e a caixa travada até liberar.

◽ O contato salvo sem o 9 é achado pelo celular digitado com o 9 e sem o DDD.

◽ O assistente de IA conectado à plataforma recebe avisos claros quando pede algo com valor ou data inválidos.

◽ Cada modelo de mensagem gerado com IA no mesmo formulário vem com o próprio nome.

◽ Pelas integrações, concluir tarefa que se repete avisa o conflito de agenda, e o Registro de Atividades e o histórico do projeto mostram a integração como autora da mudança.

## Offline por inatividade

O campo **Passar para Offline quem fica sem ação** fica no menu **Configurações  ›  Opções  ›  Atendimento**, seção **Conversa**, logo abaixo de **Minutos sem ação para considerar o operador inativo**, e usa esse mesmo tempo. Vem em **Não**, e só o administrador vê o campo.

➡️ **Com Sim:** o atendente que fica o tempo escolhido sem clicar, digitar, tocar ou rolar a tela passa para Offline, sai da distribuição de atendimentos e vê o aviso *"Você ficou um tempo sem ação na plataforma e passou para Offline."*

➡️ **A volta:** na próxima ação, o status volta para Online, com o aviso *"Bem-vindo de volta: seu status voltou para Online."*

➡️ **Quem estava Ausente:** também passa para Offline e volta como Online. A mensagem de ausência dele para enquanto está Offline.

➡️ **Quem escolheu ficar Offline:** continua Offline.

➡️ **Quem muda:** só o atendente. Supervisor e administrador não mudam de status sozinhos.

➡️ **Onde aparece:** na Equipe e no Meu dia, o status Offline vem com o **Inativo há** tantos minutos.

## Férias e afastamentos

No **Setor de destino** dos atendimentos de quem se afasta, o supervisor vê só **Padrão da empresa** e os Setores dele. O administrador segue escolhendo qualquer Setor.

## Leads para recuperar

No menu **CRM  ›  Leads de anúncio**, a seção **Leads para recuperar** fica no pé da página e mostra, no período escolhido no topo, quem veio de um anúncio e não seguiu a conversa. A seção é do administrador e do supervisor.

➡️ **De onde veio:** escreveu e ninguém respondeu, recebeu resposta e parou, deixou o número num formulário de lead ou se cadastrou numa página vindo do anúncio. Os filtros **Todos**, **Conversa parada**, **Formulário de lead** e **Cadastro na página** separam a lista pela origem.

➡️ **Criar lista de contatos:** leva todos os mostrados ou só os escolhidos, com o nome sugerido *Recuperar leads* e o período. A lista aparece na **Lista de Contatos** da **Nova Campanha**, para mandar uma mensagem ou iniciar um fluxo.

➡️ **Para usar a lista:** a pessoa precisa da permissão **Acesso a campanhas**, que vem desligada, até para o administrador.

➡️ **Formulários de anúncio:** os leads podem chegar à plataforma pelas integrações e viram contatos.

➡️ **Webhook dos leads de anúncio:** no menu **Configurações  ›  Opções  ›  Integrações e segurança**, o administrador informa o endereço que recebe o aviso de cada lead novo de formulário e de cada lista de recuperação criada.

## Autorização para gravar as chamadas

Os campos ficam no menu **Configurações  ›  Opções  ›  Chamadas**, abaixo da gravação das videochamadas, e só o administrador os vê.

➡️ **Pedir a autorização do cliente antes de gravar:** vem em **Sim, pedir a autorização**. Para não perguntar, escolha **Não pedir**.

➡️ **Se o cliente não autorizar:** **Seguir a chamada sem gravar** ou **O cliente não entra na chamada**.

➡️ **Texto da autorização (opcional):** o texto da pergunta, quando a empresa quiser trocar o padrão.

➡️ **O convidado:** lê *"Esta chamada pode ser gravada. Você autoriza a gravação da sua imagem e da sua voz?"*, no idioma dele, responde **Autorizo a gravação** ou **Não autorizo**, e só entra depois de responder.

➡️ **Não autorizou:** com **Seguir a chamada sem gravar**, a chamada segue, a equipe vê *Cliente não autorizou a gravação* e o botão **Gravar** fica bloqueado. Com **O cliente não entra na chamada**, ele não entra.

➡️ **Vários convidados:** a equipe vê *Aguardando a autorização de* e os nomes, com o **Desistir de gravar**, e a gravação começa sozinha quando todos autorizam.

⚠️ Como a opção já vem em Sim, sem a empresa mexer em nada o convidado da videochamada criada fora de um atendimento já responde antes de entrar. Na videochamada do atendimento, a pergunta só aparece quando a empresa grava.

## Observação ao transferir

Na janela **Transferir Ticket**, a caixa **Observação (nota interna)** aceita até 1000 caracteres e não é obrigatória.

➡️ **Na conversa:** a observação entra como nota interna, *"Nota de transferência"*, com o Setor e o atendente que recebem.

➡️ **O cliente:** não recebe nada.

## Ativar e desativar fluxo no FlowBuilder Nativo

➡️ **Ativar e Desativar:** ficam no menu **⋮** do card do fluxo, só para o administrador.

➡️ **O fluxo desativado:** o card ganha o selo **Desativado** e mostra *"Desativado: não roda nestes lugares."*, com os Setores e as conexões ligados a ele.

➡️ **O Setor ligado ao fluxo desativado:** continua atendendo, como **Sem fluxo**, até o fluxo ser ativado, e o cliente recebe a posição dele na espera.

## Estoques por loja no PDV

➡️ **A minha loja:** quem tem loja no cadastro já começa a venda no Balcão e o pedido novo em **A minha loja (ou a padrão)**, e o estoque baixa dela, sem escolher toda vez.

➡️ **Chat Externo e WebChat:** na primeira aba da janela da conexão, abaixo dos Setores, o campo **Loja (estoque) desta conexão** liga a conexão à loja que atende.

➡️ **Saldo por variação:** o saldo de cada variação aparece por loja, e a janela de estoque ganhou o campo **Variação**.

➡️ **Loja fora do cadastro da pessoa:** a tela avisa *"Você não vê esta loja. Peça ao administrador para incluí-la no seu cadastro."*

➡️ **Motivo da transferência:** aceita até 400 caracteres.

## IA que vende com a loja fechada

Fora do horário da loja ou num dia fechado, a IA que vende avisa o cliente do motivo e de quando a loja abre, como *"…estamos fora do horário de funcionamento. Retornamos às 18:00."*, e não monta o pedido.

## E-mails

O que você exclui no provedor some da **Caixa de entrada** da plataforma, e o que arquiva vai para o **Arquivo**, em cerca de um minuto, sem apertar **Atualizar**.

## Chat Externo, WebChat e busca

➡️ **Saudação no Chat Externo:** quem volta no mesmo dia não recebe a saudação de novo, só o menu ou a posição na espera.

➡️ **WebChat pausado:** o visitante vê a faixa *"O atendimento pausou esta conversa por enquanto. Quando ela for liberada, você poderá escrever de novo por aqui."*, a mensagem com **! Não enviada** e a caixa travada. Ela destrava sozinha quando a conversa é liberada.

➡️ **Busca pelo celular:** o contato salvo sem o 9 é achado pelo número digitado com o 9 e sem o DDD, nos Contatos, nas Reservas (na **Nova reserva** e no **Vender pacote**), no **Novo agendamento** e no **Pesquisar**.

## Assistente de IA, modelos de mensagem e integrações

➡️ **Assistente de IA conectado à plataforma:** o pedido com valor ou data inválidos volta com um aviso claro, que diz o campo e o que ele aceita.

➡️ **Modelo de mensagem gerado com IA:** cada sugestão do mesmo formulário vem com o próprio nome, e o nome digitado fica.

➡️ **Concluir tarefa pelas integrações:** a tarefa que se repete devolve os conflitos de agenda da próxima.

➡️ **Autor da mudança:** o Registro de Atividades e o histórico do projeto mostram a integração como autora.

#### O que você precisa fazer

➡️ **Se você administra:** confira no menu **Configurações  ›  Opções** o **Passar para Offline quem fica sem ação**, em **Atendimento**, seção **Conversa**, que vem em Não, e a **autorização do cliente antes de gravar**, em **Chamadas**, que vem em Sim.
