# Atualizações 04/12/2026

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-04
- **Categoria:** Recursos
- **Menu:** Atualizações › Atualizações 12/2026 › Atualizações 04/12/2026

---

🧩 Atualizações de 4 de dezembro de 2026.

Todas as novidades abaixo estão disponíveis a partir da versão **WS-30.361.0**. Para ver a sua, clique no ícone do perfil, no fim do menu.

#### Novidades

⚡️ No PDV, a **venda a granel**: o produto pode ser vendido por **Quilo**, **Litro** ou **Metro**. No balcão, na mesa e no pedido, digite a quantidade, como 25 g ou 1,35 kg, e o valor vem calculado.

⚡️ No Cardápio digital e na Loja digital, a venda **por peso** e **em pack**: o cliente escolhe uma porção pronta ou digita quanto quer, e o produto em pack mostra o preço de cada unidade.

⚡️ Ainda no PDV, o **link de pagamento ao confirmar**: com uma conta de pagamento configurada, o link é enviado sozinho quando o pedido é confirmado, pela equipe, pela IA ou pelo fluxo.

☑️ A foto do produto também é enviada pela conexão do WhatsApp Oficial, na consulta de estoque e pela IA.

◽ A janela de cancelar com código fala em **quem autoriza**: **Autorização para cancelar** e **Código de quem autoriza**, no Painel de pedidos, nos Pedidos e nas Reservas.

⚡️ No FlowBuilder Nativo, a **Condição** ganhou o tipo **Variável**: compara uma variável do fluxo com um texto e segue por **Verdadeiro** ou **Falso**.

⚡️ Ainda no FlowBuilder Nativo, o código de cada botão do template vira variável do fluxo.

☑️ O bloco **Menu** guarda a opção escolhida numa variável, para os blocos seguintes e para a **Condição**.

☑️ No bloco **Agente de IA**, as **Informações a coletar** chegam aos blocos seguintes por **Concluído**, **Não concluído** ou por uma categoria, vazias quando o cliente não disse.

◽ No fluxo, a legenda usa o mesmo nome do cliente que o texto; a estatística escreve *"1 passagem"* e *"1 seguiu"*, no singular; e, nas conexões que também atendem pelo celular, as mensagens do fluxo aparecem como *"Enviado automaticamente"*.

⚡️ Pela API, as conversas de outro sistema entram no histórico do atendimento, com a data original e sem enviar nada ao contato.

⚡️ Nas Configurações, uma opção envia ao webhook da conexão o status de cada mensagem do WhatsApp Oficial: enviada, entregue, lida ou falhou. O toque do cliente num botão do template também chega ao webhook.

⚡️ Chegou a **Loja de veículos**: carros, motos e caminhões com fotos, preço, quilometragem e situação, o valor da FIPE e os dados pela placa no cadastro, e a busca.

#### Melhorias

☑️ No Registro da IA, as respostas **descartadas**: o cliente escreveu de novo antes do envio, e a IA respondeu tudo junto. As conexões apagadas aparecem no filtro.

◽ Na IA do Setor, com **Interpretar imagens e arquivos** marcada, a foto e o PDF chegam à IA também no **Chat Externo**.

◽ Na IA que vende pelo catálogo do PDV, o produto é achado escrito sem acento, em maiúsculas ou por uma palavra da descrição.

☑️ Na aba **Aguardando**, o **Ordenar tickets** organiza a lista pela última mensagem do cliente: quem escreve de novo sobe.

☑️ A janela de escrever e-mail mostra a assinatura da conta, e dá para enviar sem ela.

◽ No menu **Pesquisar**, a busca por texto sem datas procura nos últimos 60 dias e diz o período usado.

◽ O atendente acha o atendimento que ele mesmo encerrou na **Busca Avançada** e no **Ctrl+K**.

◽ Nas tags em vários atendimentos, a barra conta tickets e atendimentos, e a tag apagada durante a aplicação aparece como falha.

◽ *"Atribuído a"* sem crase, copiar um e-mail ou um link da conversa vem certo, e nenhum tamanho de fonte deixa a conversa em branco.

☑️ Nas Conexões, no **WebChat**, a **Cor inicial do cabeçalho** faz um degradê até a **Cor Secundária**.

☑️ No atendimento, a explicação do custo da Meta diz quando a Meta não cobrou nenhuma das mensagens enviadas.

◽ No **NOVO TEMPLATE**, a categoria **Autenticação** abre o formulário dela, com o aviso de segurança, a validade e o botão de copiar o código.

◽ O envio pelo Telegram voltou, e o aviso de falha diz o motivo.

☑️ Na Gestão de Links, a coluna **Lead** diz se a mensagem do cliente chegou e se o Google Analytics recebeu o evento, com o motivo quando não recebeu.

☑️ Nas Gravações, a gravação que não chegou ao armazenamento ganha o selo **Só no servidor** e o botão **Baixar agora**.

☑️ No menu **Campanhas**, a mensagem da campanha entra no atendimento que já está aberto, e os envios ganharam busca.

☑️ Nos horários de pico, mais atendimentos são processados ao mesmo tempo.

#### Correções

◽ Nos Agendamentos, o agendamento que não tem como chegar pelo canal escolhido, como uma conexão de WhatsApp para um contato do Messenger, fica marcado com **Erro**, em vez de parecer enviado.

## Venda a granel no PDV

No cadastro do produto do PDV, o campo **Vendido por** tem **Unidade (o de sempre)**, **Quilo (kg)**, **Litro (L)** e **Metro (m)**. Com **Quilo**, o preço, o custo e o estoque passam a ser por kg, e o **Preço** ganha o "/ kg". Com **Litro** e **Metro**, a venda a granel funciona do mesmo jeito, por L e por m.

🔘 **Embalagem de compra (opcional):** informe a **Quantidade na embalagem** e o **Custo da embalagem**, e o custo por kg é calculado sozinho. Com 5 kg por R$ 100,00, o **Custo** vira R$ 20,00. Preencha os dois campos juntos, ou deixe os dois em branco.

🔘 **Estoque:** o **Estoque inicial** e o **Estoque mínimo** ficam na mesma medida do produto, e cada venda baixa a quantidade vendida, como 0,025 kg.

No Balcão, nas Mesas e Comandas e no pedido da conversa, a quantidade do produto a granel se digita em g ou em kg (em ml ou L no litro, em cm ou m no metro), e o valor vem calculado: 1,35 kg a R$ 39,90 o quilo dá R$ 53,87. A medida aparece na conta da mesa, no Painel de pedidos e no Relatório do PDV.

## Granel e pack no Cardápio digital e na Loja digital

No produto a granel, a seção **Na loja online (Cardápio e Loja Digital)** define como o cliente escolhe quanto quer:

🔘 **Frações prontas:** até 8, separadas por vírgula, como 250, 500, 1000. Com elas, o cliente só escolhe uma, e o mínimo e o múltiplo não valem.

🔘 **Pedido mínimo:** a menor quantidade aceita. Em branco, sem mínimo.

🔘 **De quanto em quanto:** o passo da quantidade. Com 50, a loja aceita 150 e 200, mas não 170.

Na loja, o card do produto a granel mostra o preço por quilo, como *"R$ 80,00 / kg"*. Com frações, a página do produto mostra um botão para cada uma. Sem frações, mostra o campo **Quantidade (g)**, que já abre no pedido mínimo, com a regra ao lado do preço, como *"R$ 60,00 / kg · mínimo de 200 g · de 50 g em 50 g"*. O botão **Adicionar à sacola** mostra o valor, e o pedido chega ao Painel de pedidos com o peso e o valor.

Para vender em pack, informe as **Unidades no pack** no cadastro e ponha o preço do pack no **Preço**. A loja mostra o preço de cada unidade, como *"R$ 3,00 / unidade"*, com *"Pack com 6 unidades por R$ 18,00"* logo abaixo, e a sacola cobra o pack inteiro. A IA que vende pelo catálogo do PDV também diz o preço da unidade e o do pack. O campo **Unidades no pack** não aparece no produto a granel.

## Link de pagamento ao confirmar o pedido

Nas Opções do PDV, com uma conta de pagamento configurada, a opção **Enviar o link de pagamento ao confirmar o pedido** escolhe a conta que gera o link. Confirmado o pedido, pela equipe, pela IA ou pelo fluxo, o link de pagamento é enviado sozinho para a conversa do cliente. Em **Não enviar (pelo botão Gerar link)**, o link continua sendo gerado só pelo botão.

O link de pagamento ao confirmar não é enviado quando o pedido prevê pagar na entrega ou já está pago.

Com o Asaas configurado, as caixas **Formas de pagamento aceitas no Asaas** escolhem entre **PIX**, **Cartão de crédito** e **Boleto**, e pelo menos uma fica marcada. A página de pagamento já vem preenchida, e o link vencido é trocado por um novo.

⚠️ Se o link de pagamento não for gerado, o pedido fica confirmado, e a tela avisa para usar o botão **Gerar link**.

## Condição por variável no FlowBuilder Nativo

No bloco **Condição**, o **Tipo** ganhou **Variável**: compara o valor de uma variável do fluxo com um texto e segue pela saída **Verdadeiro** ou **Falso**.

🔘 **Variável:** o nome da variável, com ou sem %, como `%botaoOk%`. A variável que não existe conta como vazia.

🔘 **Comparação:** **Igual a**, **Diferente de**, **Contém** ou **Não contém**.

🔘 **Texto:** o valor comparado. Maiúsculas e espaços nas pontas não contam; em **Contém**, separe alternativas por vírgula. O **Texto** aceita %variáveis%.

No bloco **Menu**, o campo **Guardar a opção escolhida na variável (opcional)** guarda a opção que o cliente escolheu, para usar como `%nome%` nos blocos seguintes. O caminho do fluxo não muda. O nome aceita letras, números, _, - e ., sem espaços, até 60 caracteres.

⚠️ O **Menu** guarda o número da opção, não o texto. Na **Condição**, compare com o número: `%var_plano%` **Igual a** `1`.

## Conversas de outro sistema no histórico, pela API

Pela API, a rota `POST /api/tickets/{ticketId}/insertMessage` traz para o histórico do atendimento as mensagens de outro sistema, sem enviar nada ao contato e sem disparar webhook nem robô.

➡️ **Data original:** cada mensagem entra com a data e a hora em que aconteceu.

➡️ **Fotos e PDFs:** vão por endereço público e ficam guardados com a conversa.

➡️ **Sem repetir:** com o mesmo identificador externo, a mensagem não entra duas vezes.

No atendimento, as mensagens inseridas pela API aparecem como *"Enviado externamente em…"*, e as mais antigas ficam em **CARREGAR MAIS MENSAGENS**.

## Status das mensagens no webhook

Nas Configurações, em **Opções**, aba **Integrações e segurança**, a seção **Webhooks e integrações** abre com a opção **Enviar o status das mensagens (enviada, entregue, lida, falhou) ao webhook da conexão?**.

Com **Sim**, a cada mudança de status de uma mensagem do WhatsApp Oficial, o webhook e o webhook B da conexão recebem o evento `message.update`, com o mesmo `messageId` que a API devolveu no envio e, na falha, o erro da Meta. Com **Não**, nada muda para quem já usa o webhook.

## Registro da IA: respostas descartadas

No Registro da IA, a **Situação** ganhou **Descartada**: a resposta que a IA preparou e não enviou porque o cliente mandou outra mensagem antes, e a IA respondeu tudo junto. A situação **Descartada** aparece na coluna, no filtro **Situação** (**Todos**, **Respondeu**, **Falhou** e **Descartada**) e no **EXPORTAR CSV**, e o detalhe da resposta avisa que ela não foi enviada. As respostas de antes desta versão continuam como **Respondeu**.

O filtro **Conexão** do Registro da IA lista as conexões que existem e as apagadas que têm registro, marcadas *(apagada)*. Só administradores veem o Registro da IA: para os outros perfis, a tela avisa.

## Ordem do Aguardando

Na aba **Aguardando**, o **Ordenar tickets** organiza a lista pela última mensagem do cliente. Em **Mais recentes primeiro**, quem escreveu por último fica em cima, e quem escreve de novo sobe. Em **Mais antigos primeiro**, a ordem se inverte.

## Assinatura no e-mail

Na janela de escrever e-mail, a assinatura da conta aparece numa prévia, com a caixa **Incluir a assinatura desta conta**. Desmarcada, o e-mail é enviado sem a assinatura.

## Pesquisa por texto sem datas

No menu **Pesquisar**, o **Texto na mensagem** sem **Data Inicial** e **Data Final** procura nos últimos 60 dias e avisa o período usado, como *"Sem datas, o texto foi procurado de 05/10/2026 a 04/12/2026 (os últimos 60 dias)."*. Para outro período, preencha as duas datas.

## Cor inicial do cabeçalho do WebChat

Nas Conexões, na edição do **WebChat**, a aba **Aparência** ganhou a **Cor inicial do cabeçalho**: o cabeçalho do chat vira um degradê desta cor até a **Cor Secundária**. Vazia, vale a **Cor Primária**. O botão flutuante e o **Iniciar Conversa** continuam na **Cor Primária** até a **Cor Secundária**.

## Template de Autenticação

No **NOVO TEMPLATE**, a categoria **Autenticação** abre o formulário dela. O corpo é fixo, *"{{1}} é o seu código de verificação."*, com **Incluir o aviso de segurança**, **Validade do código** e o texto do botão de copiar o código, como **Copiar código**. Cabeçalho, mídia e botões de resposta não são aceitos nesta categoria.

## Coluna Lead na Gestão de Links

Na Gestão de Links, em **Ver Detalhes**, a aba **ANALYTICS** ganhou a coluna **Lead**, clique a clique: **Aguardando a mensagem** enquanto o cliente não envia, **Mensagem recebida** quando a mensagem chega, e **GA4 enviado** ou **GA4 não enviado**, com o motivo, para o evento do Google Analytics.
