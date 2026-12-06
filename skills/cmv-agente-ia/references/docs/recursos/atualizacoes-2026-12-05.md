# Atualizações 05/12/2026

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-05
- **Categoria:** Recursos
- **Menu:** Atualizações › Atualizações 12/2026 › Atualizações 05/12/2026

---

🧩 Atualizações de 5 de dezembro de 2026.

Todas as novidades abaixo estão disponíveis a partir da versão **WS-30.383.0**. Para ver a sua, clique no ícone do perfil, no fim do menu.

#### Novidades

⚡️ Novo: Blacklist, para bloquear um número em todos os canais. A mensagem e a ligação dele não abrem atendimento, e nada é enviado a ele, nem pela API nem por agendamento.

⚡️ Novo: Videochamadas e vídeos, para uma videochamada com quem você quiser, sem abrir atendimento e sem ter um contato, e para gravar um vídeo seu, com a tela, para tutorial, treinamento ou demonstração.

☑️ Nas Gravações, o filtro **Origem** ganhou **Sala livre**, para o que foi feito nas Videochamadas e vídeos.

⚡️ No PDV, o **código de barras**: o produto ganhou o campo, e no Balcão o leitor põe o item na venda com um Enter.

⚡️ No atendimento, a consulta de preço e estoque acha o produto pelo código de barras, mostra a foto e envia na conversa o nome e o preço, com ou sem a foto.

☑️ Ainda no PDV, o comprovante mostra o preço por quilo do produto a granel, o estoque mostra a quantidade vendida na medida do produto, e o **Meus pedidos** mostra o peso e as unidades do pack.

⚡️ Os **Atalhos de teclado**: iniciar um atendimento, criar tarefa, oportunidade ou projeto e ir às telas principais, sem o mouse. Aperte **?** para ver a lista, e personalize as teclas.

⚡️ No Relatório de vendas e no Ranking, a venda registrada no encerramento do atendimento entra na conta, mesmo sem oportunidade.

☑️ No CRM, a oportunidade pode nascer sem contato, e você escolhe o contato depois.

◽ Nos Cadastros do CRM, o nome repetido é recusado; a conversão aparece com vírgula, como 42,9%; o supervisor sem funil lê o aviso para pedir acesso; e o **Quem acessa** do funil lista só quem está ativo e vende.

⚡️ No FlowBuilder Nativo, cada **Condição** do tipo **Variável** deixa uma linha interna na conversa, com a comparação e o caminho que o fluxo seguiu. O cliente não vê.

⚡️ O assistente de IA conectado à empresa publica no Instagram (post, carrossel, Reels e Story, na hora ou agendado) e consulta as campanhas e os envios.

#### Melhorias

☑️ Nas Conexões, o **Encerrar Tickets com Filtros** ganhou o filtro **Operador sem mandar mensagem há**, e a prévia mostra a **Última mensagem enviada**.

☑️ No atendimento, a explicação do custo da Meta diz que cada número tem uma franquia grátis por mês e que a conversa que começa por um anúncio não é cobrada.

☑️ O **Informativo** aceita até 10 imagens, e quem recebe vê as imagens lado a lado.

☑️ O card da lista mostra a última mensagem que não é nota interna, do cliente ou do atendente.

◽ A prévia da lista mostra o e-mail e o link inteiros; o **DOWNLOAD** do arquivo da conversa baixa direto, sem abrir aba; e o **Esc** fecha só a imagem ampliada.

☑️ A lista de atendimentos, as abas e as tags respondem mais rápido.

#### Correções

◽ O Setor fechado sem mensagem própria envia a mensagem da conexão.

◽ O aviso ao atendente vai também na transferência e na conexão de Setor único.

◽ A **Mensagem de Ausência** é enviada mesmo com o atendente sem **Telefone** no cadastro, e não conta mais para a Inatividade.

◽ Na IA que vende pelo catálogo do PDV, o produto é achado com as palavras em qualquer ordem.

## Blacklist: bloquear um número na empresa inteira

Acesse o menu **Blacklist**. A página mostra os contadores **Números bloqueados**, **Tentativas de contato** e **Mensagens ignoradas**, e as abas **NÚMEROS** e **AUDITORIA**.

Em **BLOQUEAR NÚMERO**:

🔘 **Número:** com DDD. Número do Brasil não precisa do 55.

🔘 **Nome**, **Motivo** e **Observações:** para a equipe saber de quem é o número e por que foi bloqueado.

🔘 **Bloqueado até:** a data em que o bloqueio termina. Vazio, o número fica bloqueado até alguém desbloquear.

Com o número bloqueado:

➡️ **Mensagem e ligação:** não abrem atendimento. Cada contato vira uma tentativa, com protocolo próprio.

➡️ **Envio:** nada é enviado ao número. O envio pela API é recusado, e o agendamento para ele fica com **ERRO** e o motivo *"Número na Blacklist"*.

➡️ **Histórico do número:** mostra as **Tentativas**, as **Mensagens** e as **Conexões procuradas**, e cada tentativa com o protocolo, a conexão, quando foi e as mensagens ignoradas.

Em **IMPORTAR**, envie uma planilha CSV ou Excel com a coluna do número e, se quiser, nome, motivo, observações e validade, até 5.000 linhas. O botão **BAIXAR O MODELO** traz a planilha pronta. No fim, a janela diz quantas linhas não entraram e o motivo de cada uma.

Na Equipe, em **Permissões**, a permissão da Blacklist se define por pessoa: **Padrão do perfil**, **Gerenciar (bloquear e desbloquear)**, **Só consultar** ou **Sem acesso**. Por padrão, o administrador e o supervisor gerenciam, e o atendente fica sem acesso.

Para quem integra, nas Configurações, em **Opções**, aba **Integrações e segurança**, a seção **Webhooks e integrações** tem o webhook da Blacklist, e a API tem rotas próprias para a Blacklist.

## Videochamadas e vídeos

Acesse o menu **Videochamadas e vídeos**. A página tem dois botões: **NOVA VIDEOCHAMADA** e **GRAVAR UM VÍDEO**.

🔘 **NOVA VIDEOCHAMADA:** dê um nome à sala e mande o link a quem você quiser. Cada pessoa digita o nome e pede para entrar, e quem abriu a sala aceita ou recusa. Na chamada, **CONVIDAR** chama os colegas ou alguém de fora.

🔘 **GRAVAR UM VÍDEO:** a gravação começa assim que a sala abre. Para mostrar a tela, use o botão de compartilhar a tela na janela.

Em **Meus vídeos**, cada pessoa vê só os vídeos dela, com assistir, baixar e o **Link público**, que deixa quem não tem acesso ao sistema assistir.

Nas Gravações, o filtro **Origem** tem **Todas**, **Atendimento**, **Chat interno**, **Tarefa** e **Sala livre**. A **Sala livre** reúne o que foi feito nas Videochamadas e vídeos.

## Código de barras no PDV

No cadastro do produto do PDV, o campo **Código de barras** fica entre **SKU** e **Marca**: opcional e único na empresa (EAN, GTIN ou o código da etiqueta). O código aceita letras, números e os sinais - . / +, e o código que já existe em outro produto é recusado. A planilha de produtos ganhou a coluna do código de barras, no modelo e no exportar.

⚠️ Na planilha, formate a coluna do código de barras como Texto, para os zeros da frente não sumirem.

No Balcão, o campo **Produto ou código** aceita o nome do produto ou o leitor de código de barras:

➡️ **Código e Enter:** o produto entra na venda. Passar o mesmo código de novo soma a quantidade.

➡️ **SKU:** o produto também é achado pelo SKU. O código exato vence.

Pela API, a rota `GET /api/products/codigo-de-barras/{codigoDeBarras}` acha o produto pelo código, e o campo `codigoDeBarras` vale no cadastro e na busca de produtos.

## Consulta de preço e estoque no atendimento

No atendimento, a consulta procura o produto pelo nome, pelo SKU ou pelo código de barras, e mostra a **Foto**, o **Produto**, o **Preço** e o **Estoque**. Com a foto aberta:

🔘 **COPIAR NOME E PREÇO:** copia o texto para você colar.

🔘 **ENVIAR SÓ O TEXTO:** envia o nome e o preço na conversa.

🔘 **ENVIAR NA CONVERSA, COM A FOTO:** envia a foto com o nome e o preço.

Produto sem foto envia só o valor.

## Granel e pack: comprovante, estoque e Meus pedidos

O comprovante mostra o preço por quilo do produto a granel, como *"R$ 39,90 / kg"*. No estoque, a venda aparece na medida do produto, como *"-0,25 kg"*, com o saldo e o pedido. No **Meus pedidos**, o produto a granel aparece com o peso, como *"500 g"*, e o pack com as unidades, como *"2 packs (6 unidades)"*.

## Atalhos de teclado

Aperte **?** em qualquer tela para ver a lista, ou abra **Atalhos de teclado** no menu do usuário. No Windows, os atalhos usam **Alt + Shift**; no Mac, **⌥⇧**.

➡️ **Alt + Shift + N:** iniciar um atendimento.

➡️ **Alt + Shift + T**, **O** e **P:** criar tarefa, oportunidade e projeto.

➡️ **Alt + Shift + 1 a 5:** ir para Atendimentos, Meu dia, Tarefas, o CRM e Contatos.

➡️ **Ctrl + K:** buscar em tudo.

Em **PERSONALIZAR**, **GRAVAR** troca a tecla de um atalho, e dá para desligar um atalho ou voltar ao padrão. A escolha fica na sua conta e vale em outro computador. O **Ctrl + K** e o **?** são fixos.

⚠️ O atalho precisa de Alt ou Ctrl junto da tecla, e a combinação que já é de outro atalho é recusada.

## Venda do encerramento no Relatório de vendas

No Relatório de vendas, o filtro **Fonte da venda** tem **Todas**, **Só oportunidades ganhas** e **Só encerramentos de atendimento**. A venda registrada no encerramento do atendimento aparece com o selo **Sem oportunidade vinculada**, e um aviso no topo diz quantas são e quanto somam. No **Por origem**, ela aparece como *"Encerramento de atendimento"*, e o CSV ganhou a coluna **Oportunidade vinculada**.

➡️ **Uma venda por atendimento:** quando o mesmo atendimento tem a oportunidade ganha e a venda do encerramento, conta uma vez, pelo valor da oportunidade.

No Ranking, as vendas do encerramento também contam, e quem só vendeu no encerramento entra no pódio.

## Oportunidade sem contato no CRM

Ao criar a oportunidade, o **Contato** é opcional: a oportunidade nasce sem contato, e você escolhe o contato depois, em **Dados Gerais**, quando souber de quem é a venda.

Também no CRM:

◽ Nos Cadastros do CRM, o nome que já existe é recusado, como *"Já existe uma origem com esse nome."*.

◽ O supervisor sem nenhum funil lê *"Você ainda não tem acesso a nenhum funil. Peça ao administrador."*.

◽ No **Quem acessa** do funil, a lista mostra só quem está ativo e vende.

## Linha da Condição na conversa

No FlowBuilder Nativo, cada **Condição** do tipo **Variável** deixa uma linha interna na conversa, com a variável, a comparação, o caminho seguido e o valor que o fluxo leu, como *"Condição: %var% igual a "sim" → Verdadeiro (valor: "SIM")"*. A linha é só para a equipe: o cliente não vê.

## Instagram e campanhas pelo assistente de IA

O assistente de IA conectado à empresa ganhou ferramentas novas:

➡️ **Instagram:** lista as contas e as publicações, mostra uma publicação e publica post, carrossel de 2 a 10 mídias, Reels e Story. As mídias vão por link https, a publicação pode ser agendada, e o assistente devolve o link do post.

➡️ **Envios:** lista as campanhas e mostra os envios de cada uma.

## Encerrar Tickets com Filtros: o tempo sem mensagem do operador

Nas Conexões, em **Ações**, o **Encerrar Tickets com Filtros** ganhou o filtro **Operador sem mandar mensagem há**: conta a última mensagem enviada ao cliente, pelo operador, pelo bot ou por automação. Comentário interno não conta, e em branco o filtro não vale. A prévia ganhou a coluna **Última mensagem enviada**.

⚠️ A saudação automática conta como mensagem enviada.

## Informativos com mais imagens

No **Informativo**, **Mais imagens** junta até 10 imagens no total, além do anexo principal, em PNG, JPG, GIF ou WEBP, e várias de uma vez. A 11ª fica de fora, com aviso. Sem anexo, a primeira imagem vira o anexo principal. Quem recebe vê o anexo grande e as outras imagens lado a lado.

## Expediente do Setor, aviso ao atendente e Mensagem de Ausência

➡️ **Setor fechado:** sem mensagem própria, o Setor fora do horário envia a mensagem de fora do expediente da conexão.

➡️ **Aviso ao atendente:** o aviso vai para o **Telefone** do cadastro do usuário, também na transferência e na conexão de Setor único.

➡️ **Mensagem de Ausência:** é enviada mesmo com o atendente sem **Telefone** no cadastro, e não conta mais para a Inatividade.
