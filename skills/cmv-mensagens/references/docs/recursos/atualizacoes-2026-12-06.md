# Atualizações 06/12/2026

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/atualizacoes-2026-12-06
- **Categoria:** Recursos
- **Menu:** Atualizações › Atualizações 12/2026 › Atualizações 06/12/2026

---

🧩 Atualizações de 6 de dezembro de 2026.

Todas as novidades abaixo estão disponíveis a partir da versão **WS-30.390.0**. Para ver a sua, clique no ícone do perfil, no fim do menu.

#### Novidades

⚡️ No Cardápio digital e na Loja digital, a opção **Pagar dentro da loja**: o cliente paga com Pix ou cartão na própria página, sem sair da loja, e o pagamento confirma sozinho.

◽ Ainda no PDV, o pack aparece com as unidades em todo lugar, como *"2 packs (6 unidades cada)"*, e o código de barras que já é de outro produto não é salvo.

#### Melhorias

☑️ No atendimento, a imagem que o cliente manda abre com uma barra de zoom e amplia até 800%.

☑️ No FlowBuilder Nativo, a nota interna das decisões da **Condição** virou uma opção de cada fluxo, **Registrar as decisões no atendimento**, e vem desligada.

#### Correções

◽ No atendimento em andamento, **Adicionar à Blacklist** bloqueia o número sem encerrar a conversa, e o visitante do Chat Externo bloqueado lê que a conversa foi pausada.

◽ O Setor fechado sem mensagem de fora do expediente, nem a dele nem a da Conexão, segue a regra **Abrir Atendimentos Fora do Expediente?** sem mandar nada.

◽ O aviso à equipe pelo WhatsApp volta a ser enviado quando o cliente chega ao Setor pelo **Mover Após**.

◽ No Chat Externo, o visitante recebe e-mails e links inteiros, sem virar itálico.

◽ Digitar o endereço do **Webhook das videochamadas sem contato** não deixa mais a página em branco.

◽ Na videochamada sem atendimento, o botão certo: **COPIAR O LINK DA SALA**.

## Pagar dentro da loja

No Cardápio digital e na Loja digital, a seção **Pedidos pela loja** ganhou a opção **Pagar dentro da loja**, logo abaixo do campo **Pagamento online**. A ajuda da tela diz: *"O cliente paga com Pix ou cartão sem sair da loja: o QR Code e o formulário do cartão aparecem na própria página, e o pagamento confirma sozinho. Desligado, a loja manda o link do provedor."*

➡️ **Quando a opção aparece:** com o **Pagamento online** da loja no Asaas, no Mercado Pago ou no PagSeguro. Sem conta de pagamento conectada, o **Pagamento online** tem só **Só o pagamento na entrega**, e a opção não aparece.

➡️ **Desligada:** a loja continua mandando o link de pagamento, como antes.

➡️ **Mercado Pago:** nas Opções do PDV, a conta do Mercado Pago ganhou o campo **Chave pública (Public Key)**, que se preenche sozinho com a conta conectada. A chave começa com APP_USR- (ou TEST-, na conta de testes).

Com a opção ligada, a sacola da loja oferece **Pagar agora pela loja**, com **Pix ou cartão**, e o pagamento na entrega ou na retirada continua ao lado:

➡️ **Pix:** o QR Code aparece na própria página, com **Copiar código** e **Já paguei**, e vale até o horário que a página mostra.

➡️ **Cartão:** à vista, na própria página. O cartão recusado mostra o motivo, como *"Cartão recusado: …"*, com o Pix na aba ao lado. Depois de muitas recusas, a página pede para pagar com Pix ou falar com a loja.

➡️ **Dados de quem paga:** o CPF ou CNPJ e o e-mail só são pedidos quando o meio de pagamento exige e o cadastro do cliente ainda não tem.

➡️ **Conta da mesa:** a mesa também paga assim, pelo celular, em **Pagar a conta online**.

Para quem integra, o **Webhook do PDV** ganhou o evento `pagamento-recusado`, com o motivo em `pagamento.observacao`.

## Pack e código de barras no PDV

O pack aparece com as unidades, como *"2 packs (6 unidades cada)"* e *"1 pack (6 unidades)"*, na janela do pedido, no card do Painel de pedidos, na nota em PDF, na impressão, na via da cozinha, na nota enviada pelo WhatsApp e no **Meus pedidos**. A nota mostra também o preço de cada pack, como *"R$ 18,00 cada pack"*.

No cadastro do produto, o **Código de barras** que já é de outro produto deixa o campo marcado com erro, e a janela continua aberta, sem salvar. O código vai até 64 caracteres.

## Zoom na imagem recebida

No atendimento, um clique na imagem que o cliente mandou abre a imagem em tela cheia, com a barra **Diminuir o zoom**, a porcentagem, **Aumentar o zoom**, **Caber na tela**, **Baixar** e **Fechar**.

➡️ **Botões:** cada **Aumentar o zoom** amplia um passo, até **800%**. **Caber na tela** volta a 100%, e a imagem não fica menor que 100%.

➡️ **Roda do mouse:** amplia onde o ponteiro está.

➡️ **Duplo clique:** aproxima o ponto clicado. Outro duplo clique volta a 100%.

➡️ **Arrastar:** com a imagem ampliada, arraste para ver o detalhe de um comprovante ou de uma etiqueta.

➡️ **Teclado:** **+** aumenta, **-** diminui e **0** volta a 100%.

➡️ **Tela de toque:** abra ou feche dois dedos sobre a imagem.

## Registrar as decisões no atendimento no FlowBuilder Nativo

A nota interna que cada **Condição** do tipo **Variável** deixa na conversa, com o valor da variável e o caminho seguido, como *"Condição: %resposta% igual a "sim" → Verdadeiro (valor: "SIM")"*, passou a depender da opção **Registrar as decisões no atendimento**, de cada fluxo.

A opção fica na janela do fluxo, seção **INFORMAÇÕES DO FLUXO**, depois de **Nome do Fluxo** e **Categoria (opcional)**. No fluxo novo, pelo **ADICIONAR FLUXO**. No fluxo que já existe, pelo **Mais opções** do card do fluxo, em **Editar Nome**, que abre a janela **Editar Fluxo**.

➡️ **Vem desligada**, também nos fluxos que já existiam. Desligada, a conversa não recebe a nota.

➡️ **Ligue** enquanto monta e testa o fluxo, e **desligue** quando ele estiver pronto.

➡️ **O cliente nunca vê** essas notas: elas são só para a equipe.

## Blacklist pelo atendimento

No atendimento em andamento, o **Mais ações** tem **Adicionar à Blacklist**, entre **Permitir Áudio?** e **Deletar Ticket**. O item abre a janela **Bloquear número**, com o **Número** e o **Nome** do contato já preenchidos e o **Motivo** obrigatório. O aviso da janela diz: *"A partir de agora, as mensagens e as ligações deste número são ignoradas em todas as conexões, e nada é enviado a ele. O atendimento aberto continua como está."*

➡️ **A conversa aberta continua:** bloquear pelo atendimento não encerra o atendimento, e a aba **AUDITORIA** da Blacklist registra a inclusão pelo atendimento.

➡️ **Quem pode:** quem gerencia a Blacklist, com a permissão **Gerenciar (bloquear e desbloquear)**.

➡️ **Só no atendimento em andamento:** no **Aguardando**, o item não aparece. O número que já está na lista recebe o aviso *"Este número já está na Blacklist."*.

➡️ **Visitante do Chat Externo sem telefone:** não entra na Blacklist, e o item não aparece no atendimento dele. Para ele, use o **Bloquear conversa** do **Mais ações**.

➡️ **Visitante do Chat Externo com telefone bloqueado:** lê *"O atendimento pausou esta conversa por enquanto. Quando ela for liberada, você poderá escrever de novo por aqui."*

## Setor fechado sem mensagem e aviso pelo Mover Após

Com o **Gerenciamento Por Setor** ligado, o Setor fechado sem **Mensagem de fora de expediente**, nem a do Setor nem a da Conexão, agora segue a regra **Abrir Atendimentos Fora do Expediente?**, sem mandar mensagem ao cliente:

➡️ **Não:** o atendimento é encerrado.

➡️ **Sim:** o cliente fica em **Aguardando** no Setor.

A regra fica no menu **Configurações  ›  Opções  ›  Geral**, seção **Gerenciamento de Expediente**. No menu **Setores & Chatbot  ›  editar o Setor**, aba **Mensagens**, o campo **Mensagem de fora de expediente** ganhou a ajuda: *"Vazia, vale a Mensagem de fora do expediente da conexão. Sem nenhuma das duas, o Setor fechado segue a regra "Abrir Atendimentos Fora do Expediente?" sem mandar mensagem."*

O **Notificar Operador no WhatsApp** do Setor volta a avisar a equipe quando o **Mover Após** da Conexão leva o cliente ao Setor, depois do tempo de espera.

#### O que você precisa fazer

➡️ **Para receber dentro da loja:** conecte o Asaas, o Mercado Pago ou o PagSeguro nas Opções do PDV, escolha a conta no **Pagamento online** da loja e ligue **Pagar dentro da loja**.

➡️ **Para testar o fluxo pelas notas da Condição:** ligue **Registrar as decisões no atendimento** na janela do fluxo. A opção veio desligada, também nos fluxos que já existiam.
