# Atualizações 12/12/2026

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-12
- **Categoria:** Recursos
- **Menu:** Atualizações › Atualizações 12/2026 › Atualizações 12/12/2026

---

🧩 Atualizações de 12 de dezembro de 2026.

Todas as novidades abaixo estão disponíveis a partir da versão **WS-30.488.0**. Para ver a sua, clique no ícone do perfil, no fim do menu.

#### Novidades

⚡️ A **IA do atendimento em várias mensagens**: com uma opção nova no Prompt, ela responde em mensagens curtas, em vez de um bloco de texto.

◽ Ainda na automação, com a saudação no máximo uma vez por dia, quem responde fora das opções do menu recebe só as opções, sem a saudação de novo.

⚡️ Na API, a integração com o sistema de gestão atualiza o produto pelo **SKU** ou pelo **código de barras**, cria o que ainda não existe e manda a categoria pelo nome.

⚡️ Ainda na API, a atualização do produto pode mandar o saldo, que entra no histórico do estoque quando muda.

◽ Ainda na API, ao configurar uma conexão, o erro diz o campo a corrigir, e um Setor errado não apaga mais os Setores da conexão.

#### Melhorias

☑️ No Relatório de vendas, o topo de todas as abas ganhou dois números: **Novas oportunidades** e **Conversão**.

◽ Nos Leads de anúncio, quem não tem acesso a Campanhas também cria a lista de **Leads para recuperar**, e um aviso diz o que falta para usá-la.

☑️ Nas Gravações, o **Assistir** mostra quem autorizou cada gravação, quando e o texto que leu, também nas gravações de antes.

☑️ Na Equipe, responder ao cliente conta como atividade, e o selo de atividade em **Usuários** se atualiza sozinho.

◽ Ainda na Equipe, a **Restrição por IP** de cada usuário passou a valer.

☑️ No PDV, o nome do produto vai até 120 caracteres, e as conexões de Instagram e Facebook escolhem a loja que baixa o estoque.

◽ Ainda no PDV, a IA que vende avisa a loja fechada já na primeira resposta, e o pedido salvo mostra o estoque da loja escolhida.

☑️ Na conexão oficial do WhatsApp, o detalhe do custo de cada atendimento mostra todas as categorias cobradas.

☑️ No Telegram, chegam só os avisos que importam, sem um alerta a cada confirmação de entrega.

#### Correções

◽ No Dashboard, o **Ranking de Agentes** dá os mesmos números com e sem o filtro de atendente.

◽ Ao abrir um novo atendimento, o contato é achado pelo número digitado com ou sem máscara.

◽ O texto enviado por visitantes nunca vira código na tela, e o mapa recebido abre numa aba separada.

◽ No FlowBuilder Nativo, quem não pode ativar um fluxo desativado vê o aviso para pedir ao administrador, e um assistente de IA de fora desativa e reativa um fluxo sem tirá-lo do Setor.

◽ No aplicativo do celular, a nota de voz pela conexão oficial do WhatsApp não é mais recusada.

## IA em várias mensagens

A opção **Dividir a resposta em várias mensagens** fica na configuração do Prompt, no menu **Prompts OPEN.AI**, e também no bloco **Agente de IA** do FlowBuilder Nativo.

➡️ **Ligada:** a IA escreve parágrafos curtos, e cada um é enviado numa mensagem, até seis, com um intervalo no ritmo de quem digita.

➡️ **O que fica inteiro:** as frases não são cortadas, e a lista com marcadores vai inteira numa mensagem só.

➡️ **IA que vende no PDV:** segue a mesma opção, a do Prompt do Setor.

➡️ **Por Prompt:** a opção é de cada Prompt. Para ter em todos os Setores, ligue no Prompt de cada um.

## Menu sem repetir a saudação

No menu de opções do atendimento, com **Enviar a saudação no máximo uma vez por dia para o contato?** em **Sim**, quem responde algo que não é uma das opções recebe só as opções de novo, sem a saudação. Em **Não**, a saudação volta junto com as opções.

## Produtos e conexões pela API

➡️ **Produto pelo SKU ou pelo código de barras:** a integração com o sistema de gestão acha o produto pelo SKU ou pelo código de barras, sem o código interno da plataforma. O que ainda não existe é criado, com o nome e o preço.

➡️ **Categoria pelo nome:** a que não existe é criada na hora, e a que já existe é reaproveitada, mesmo escrita com outra maiúscula, acento ou espaço, sem duplicar. Com **Pai › Filho**, as duas são criadas.

➡️ **Saldo na atualização:** quando o saldo enviado é diferente do atual, a mudança entra no **Histórico do estoque** como **Ajuste (contagem)**, com o motivo *Sincronização pela API*. Saldo igual não gera movimento. Sem dizer a loja, vale a loja padrão.

➡️ **Nome do produto:** aceita até 120 caracteres.

➡️ **Configurar uma conexão:** o erro diz o campo a corrigir, como *"markasread: use 0 ou 1."*, e um Setor errado na lista é recusado sem apagar os Setores que a conexão já tem.

## Novas oportunidades e Conversão no Relatório de vendas

No topo do Relatório de vendas, em todas as abas, a fileira de cards passou a ter cinco números: **Novas oportunidades**, **Vendas**, **Conversão**, **Valor total** e **Ticket médio**.

➡️ **Novas oportunidades:** as oportunidades criadas no período, comparadas ao período anterior em porcentagem.

➡️ **Conversão:** quantas das oportunidades novas do período já viraram venda, comparada ao período anterior em pontos (p.p.). O mouse sobre o card mostra a conta, como *"9 de 40 oportunidades novas do período já viraram venda"*.

➡️ **Como a Conversão conta:** olha só as oportunidades que nasceram no período. Por isso, não é o número de Vendas dividido pelas Novas oportunidades.

## Leads para recuperar

Nos Leads de anúncio, na seção **Leads para recuperar**, quem não tem a permissão **Acesso a campanhas** também cria a lista de contatos pelo botão **Criar lista de contatos**.

➡️ **O aviso:** diz quantos contatos entraram na lista e o que falta para usá-la: *"Para usá-la numa Campanha, peça ao administrador o Acesso a campanhas."*

## Quem autorizou cada gravação

Nas Gravações, ao clicar em **Assistir**, o bloco **Autorização da gravação** aparece abaixo do **Link público**.

➡️ **Cada pessoa de fora que autorizou:** uma linha com o nome, o dia e a hora, como *"Maria autorizou em 12/12/2026 08:02"*, e o texto que ela leu: o padrão da plataforma ou o da empresa.

➡️ **Sem ninguém de fora na sala:** o bloco avisa que ninguém precisou autorizar a gravação.

➡️ **Gravações de antes:** também mostram o bloco.

➡️ **Pela integração:** a consulta de uma gravação traz o mesmo dado.

## Atividade da equipe

➡️ **Responder ao cliente:** conta como atividade, em qualquer tela, inclusive pela janela do Quadro de atendimentos. Aceitar, transferir, encerrar e mandar mensagem interna também contam.

➡️ **Selo de atividade:** na Equipe, em **Usuários**, o selo de cada pessoa, como *Ativo agora* ou *Inativo há* tantos minutos, se atualiza sozinho, sem recarregar a página.

➡️ **Passar para Offline quem fica sem ação:** para essa opção, responder ao cliente também conta como ação.

## Restrição por IP

A **Restrição por IP (CIDR)** fica no menu **Equipe**, na janela do usuário, aba **Permissões**, e vale para cada usuário.

➡️ **Endereços:** só IPv4.

➡️ **Quem entra de fora da lista:** é barrado com o aviso *"Acesso negado. Seu IP não está autorizado para este usuário."*

➡️ **Registro:** a tentativa fica no Registro de Atividades, como **LOGIN_BLOCKED**.

## Nome e loja no PDV

➡️ **Nome do produto:** vai até 120 caracteres, e cabe o medicamento com a dosagem e a apresentação. O nome aparece inteiro no card, no Balcão, no pedido e na vitrine.

➡️ **Instagram e Facebook:** as janelas **Editar Instagram Direct** e **Editar Facebook Messenger** ganharam o campo **Loja (estoque) desta conexão**, que escolhe a loja que baixa o estoque.

➡️ **Loja fechada:** a IA que vende avisa o motivo e a hora da volta já na primeira resposta a quem procura um produto, antes de qualquer pedido.

➡️ **Pedido salvo:** reaberto, mostra o estoque da loja escolhida e, quando a quantidade passa do saldo, avisa *"Há item com quantidade maior que o estoque. Ajuste a quantidade para confirmar."*

➡️ **Motivo do lançamento de estoque:** pela integração, o motivo acima de 500 caracteres é recusado, em vez de ser cortado sem aviso. Na tela, o campo para em 500.

## Custo do atendimento e Telegram

➡️ **Custo do atendimento:** na conexão oficial do WhatsApp, o detalhe do custo de cada atendimento mostra todas as categorias cobradas, com a linha **Outras categorias** para as que fogem das principais.

➡️ **Telegram:** chegam só os avisos que importam, sem um alerta a cada confirmação de entrega.

## Correções no Dashboard, no atendimento e nos fluxos

➡️ **Ranking de Agentes:** no Dashboard, os números são os mesmos com e sem o filtro de atendente, e cada mensagem conta para quem a enviou, também no atendimento de um colega e no transferido.

➡️ **Novo atendimento:** na janela **Criar Ticket**, o contato é achado pelo número digitado com ou sem máscara, e o contato achado vem antes da opção de adicionar um novo.

➡️ **Visitantes:** o texto enviado por visitantes aparece como texto, nunca como código, e o mapa recebido abre numa aba separada.

➡️ **Fluxo desativado:** no FlowBuilder Nativo, supervisor e atendente veem *"Peça ao administrador para ativá-lo."*, sem o botão de ativar.

➡️ **IA de fora, conectada à plataforma:** desativa e reativa um fluxo sem tirá-lo do Setor.

➡️ **Aplicativo do celular:** a nota de voz pela conexão oficial do WhatsApp não é mais recusada.

#### O que você precisa fazer

➡️ **Se você quer a IA respondendo em mensagens curtas:** ligue **Dividir a resposta em várias mensagens** na configuração de cada Prompt, no menu **Prompts OPEN.AI**, e no bloco **Agente de IA** dos fluxos que usam a IA.
