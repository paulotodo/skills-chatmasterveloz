# Blocos do FlowBuilder: quando usar e onde tropeçam

Guia rápido para escolher o bloco. Os campos, os limites e as mensagens de tela estão no artigo de cada bloco, em `references/docs/recursos/`: **abra o artigo antes de escrever o que preencher**. A coluna JSON diz o `type` do bloco no arquivo exportado, quando o formato foi observado (ver `references/formato-json.md`); "não" quer dizer que o bloco não entra no arquivo: vai pelo roteiro de montagem ou, com as ferramentas do MCP na sessão, pelo rascunho (`references/mcp-fluxos.md`, que traz o `type` e as saídas de todos os blocos). Onde esta página diz **catálogo**, a origem é o `fluxo_catalogo_blocos` do servidor MCP, visto em 03/12/2026 (`atendimento-mcp` 1.0.0, acesso de operador com **Pode agir**): ele completa o que os artigos não dizem e pode mudar com a versão.

## Sumário

- [Qual bloco para qual necessidade](#qual-bloco-para-qual-necessidade)
- [Regras que valem para todos](#regras-que-valem-para-todos)
- [Falar com o cliente](#falar-com-o-cliente)
- [Guardar e marcar](#guardar-e-marcar)
- [Decidir o caminho](#decidir-o-caminho)
- [Conversar com outros sistemas](#conversar-com-outros-sistemas)
- [Entregar a conversa ou terminar](#entregar-a-conversa-ou-terminar)
- [Onde cada bloco funciona](#onde-cada-bloco-funciona)

## Qual bloco para qual necessidade

| Preciso de… | Bloco |
|---|---|
| mandar texto, imagem, áudio, vídeo ou arquivo | Conteúdo |
| oferecer opções, cada uma com um caminho | Menu |
| botões de link, de copiar código ou de resposta pronta, todos seguindo pelo mesmo caminho | Botões |
| pedir um dado (nome, CPF, e-mail) | Pergunta, e logo depois Variável |
| decidir por texto, variável do fluxo, tag, horário, dia, conexão, anúncio, Blacklist | Condição |
| decidir por tags com vários caminhos de uma vez | Switch (tags) |
| separar dentro e fora do expediente de um Setor | Horário de Expediente |
| passar para a equipe | Setor (quem estiver livre), Operador (pessoa certa) ou Rodízio (distribuição) |
| passar para outro fluxo | Trocar Fluxo |
| voltar a um ponto do mesmo fluxo | Pular para |
| passar para a IA | GPT Assistant (OpenAI) |
| a IA conversar só numa etapa (triagem por assunto, coleta de dados) e devolver a conversa ao fluxo | Agente de IA |
| falar com quem não escreveu nas últimas 24 horas, no WhatsApp Oficial | Template |
| consultar ou avisar outro sistema | HTTP Request (por campos) ou Execução de Código JS (por código) |
| segunda via de cobrança | Asaas |
| registrar o negócio no CRM | Oportunidade |
| o cliente reservar sozinho a oferta, o dia e o horário livre | Reservas (agendar no fluxo) |
| mandar um e-mail (confirmação ao cliente, aviso à equipe) | Enviar e-mail |
| o cliente sair dos envios automáticos (campanha, remarketing) ou voltar a eles | Blacklist |
| deixar um resumo para o atendente | Msg Interna |
| terminar o atendimento | Encerrar |
| terminar um fluxo chamado por resposta rápida | Encerrar Mensagem Rápida |

## Regras que valem para todos

Lidas em Como o Fluxo Roda (`references/docs/recursos/como-o-fluxo-roda.md`) e Blocos (`references/docs/recursos/blocos.md`):

- **Saída sem ligação é conversa que para.** Todo bloco com duas ou mais saídas precisa de todas ligadas.
- **Blocos que esperam o cliente:** o artigo lista Pergunta, Menu, Botões e Avaliação do Atendimento. Neles, e também no GPT Assistant e no Typebot, o campo **Sem resposta** cria a saída de quem não respondeu. Sem ele, o fluxo fica esperando. O Agente de IA também espera o cliente e tem o campo **Sem resposta: seguir pela saída depois de (minutos)** (vazio ou 0 desliga essa saída), e quem chega ao **Limite de mensagens do cliente** sem concluir segue por **Não concluído** (`references/docs/recursos/bloco-agente-de-ia.md`).
- **Blocos sem saída:** o artigo lista Setor, Operador, Trocar Fluxo, Encerrar e Encerrar Mensagem Rápida. Depois deles, o fluxo acabou.
- **O catálogo completa as duas listas.** Também terminam o fluxo o Rodízio, o Retornar último atendimento (salvo a saída de quem não tem atendimento anterior), o GPT Assistant e o Typebot (salvo **Sem resposta**). Também esperam o cliente o PDV, as Reservas, a Execução de Código JS no tipo **MENU** e, no catálogo do servidor MCP relido em 16/12/2026, o Agente de IA (`agenteIa`); Botões só espera quando tem botão de resposta rápida. A saída **Sem resposta** aceita de 1 a 10080 minutos.
- **Dois jeitos de escrever dados no texto:** `{{firstName}}` para dados do contato e do atendimento; `%nome%` para variáveis guardadas pelo fluxo. Trocar um pelo outro deixa o lugar em branco ou mostra o código escrito.
- **Bloco que depende do plano.** Alguns blocos pedem uma opção marcada no plano da empresa; o nome literal dela está, em negrito, no **Cuidado** de cada um. A lista vem de FlowBuilder Nativo, da documentação do revendedor (`references/docs/revendedor/recursos/como-habilitar-flowbuilder.md`), que diz "dependem"; que o bloco some da lista sem a opção está escrito só para a Oportunidade. Quem marca a opção é quem fornece a plataforma, não o administrador da empresa: ao cliente, diga o nome da opção para ele pedir ao suporte; ao revendedor, aponte o menu **Configurações** › **Planos**.

## Falar com o cliente

**Conteúdo** · `references/docs/recursos/bloco-conteudo.md` · JSON: `singleBlock` (só Texto, Intervalo e Imagem observados)
- Use para: mensagens e mídia, vários itens no mesmo bloco, enviados em ordem.
- Cuidado: ponha um **Intervalo** entre textos, para não chegarem colados. Mídia acima de 5 MB pode falhar. Imagem não vai dentro do JSON: é incluída no editor.
- A partir da WS-30.343.0, a **Legenda (Caption)** da **Imagem** e do **Arquivo** aceita os dados do contato e as variáveis do fluxo, como o **Texto** (a nota de 02/12/2026 cita também a legenda do vídeo; o artigo, não: `references/docs/recursos/atualizacoes-2026-12-02.md`).

**Menu** · `references/docs/recursos/bloco-menu.md` · JSON: `menu` (só Menu em Lista observado)
- Use para: a triagem. Uma saída por opção, mais **Resposta inválida** (com o **Caminho alternativo (ELSE)** marcado) e **Sem resposta** (com os minutos preenchidos).
- Cuidado: o artigo não diz em quais canais a lista e os botões do Menu chegam como lista e como botões, salvo o **WebChat**, onde o **Menu em Lista** abre pelo botão da lista e só a última mensagem com opções aceita o toque (ver o quadro no fim desta página). No **Menu em Texto**, não numere as opções na mensagem, porque a plataforma já numera. Na lista e nos botões, opção com até 20 caracteres. **Menu em Botões** vai até 3 opções; com mais, o menu não chega ao cliente. Sem ELSE, a resposta fora das opções só reenvia o menu. Áudio em resposta a um Menu em Texto não conta como escolha. O rodapé da lista pode não aparecer, conforme o canal.
- Catálogo: até 24 opções. Em dois pontos ele diverge do artigo, sem desempate: sem ELSE, diz que o motor responde "Opção inválida"; no Menu em Botões com mais de 3 opções, diz que o menu "vira lista". Fique com o que vale nos dois: ELSE marcado e até 3 botões.
- A partir da WS-30.361.0, o campo **Guardar a opção escolhida na variável (opcional)** guarda a opção para usar como `%nome%` nos blocos seguintes, sem mudar o caminho do fluxo. O nome aceita letras, números, `_`, `-` e `.`, sem espaços, até 60 caracteres. Guarda o **número** da opção, não o texto: numa Condição do tipo **Variável**, compare com o número. Escrita entre chaves (`{{var_plano}}`), a variável fica em branco na mensagem (`references/docs/recursos/bloco-menu.md`; chegou na nota de 04/12/2026: `references/docs/recursos/atualizacoes-2026-12-04.md`). Na descrição compacta do gerador é o `variavel` do Menu; o catálogo do servidor MCP de 06/12/2026 chama o campo de `variavelDaOpcao` e o data da WS-30.346.0.

**Pergunta** · `references/docs/recursos/bloco-pergunta.md` · JSON: `question` (sem os campos de inatividade)
- Use para: pedir um dado e esperar. Para guardar a resposta, **Variável logo depois**.
- Cuidado: a Pergunta aceita qualquer texto; validação é com Condição ou Execução de Código JS. **Sem resposta** e **Mover de setor por inatividade** fazem coisas diferentes: leia o artigo antes de escolher.

**Botões** · `references/docs/recursos/bloco-botoes.md` · JSON: não
- Use para: link, ligação, copiar e colar (cupom, PIX) e resposta rápida. **Uma saída só**; para um caminho por botão, é Menu em Botões.
- Cuidado: a quantidade e os tipos mudam por canal (quadro no artigo). No WhatsApp Oficial, o primeiro botão manda na mensagem inteira. Texto do botão com até 20 caracteres. No WhatsApp QRCode depende do recurso de botões liberado no plano (opção **Botões**). Catálogo: o bloco só espera a resposta quando há botão de resposta rápida; sem ele, envia e segue na hora.

**Template** · `references/docs/recursos/bloco-template.md` · JSON: não
- Use para: mensagem aprovada pela Meta; é o único jeito de o fluxo falar com quem não escreveu nas últimas 24 horas.
- Cuidado: só conexão do WhatsApp Oficial; só templates aprovados aparecem; todo envio é cobrado pela Meta. O texto do template é assunto da skill `cmv-mensagens`. Catálogo: sem template escolhido, ou fora do WhatsApp da API oficial, o bloco dá erro e o fluxo para ali.
- A partir da WS-30.361.0, o código de cada botão do template vira variável do fluxo (nota de 04/12/2026, numa linha só: `references/docs/recursos/atualizacoes-2026-12-04.md`). A nota não diz o nome da variável nem onde ele aparece, e o artigo do bloco ainda não traz: mande conferir na conversa de teste antes de pôr numa Condição.

**Avaliação do Atendimento** · `references/docs/recursos/bloco-avaliacao-do-atendimento.md` · JSON: não
- Use para: pesquisa de satisfação no meio do fluxo, com uma pesquisa do menu **Avaliações**.
- Cuidado: o bloco **não encerra** o atendimento; ligue a saída a um Encerrar. Preencha **Sem resposta**.

**PDV (pedido no fluxo)** · `references/docs/recursos/pdv-pedido-no-fluxo.md` · JSON: não
- Use para: o cliente montar e confirmar um pedido pela conversa. Saídas **Pedido confirmado**, **Desistiu** e **Sem resposta**.
- Cuidado: o bloco confirma o pedido, mas não envia a nota nem registra o pagamento. A partir da WS-30.361.0, com a opção **Enviar o link de pagamento ao confirmar o pedido** das Opções do PDV apontando para uma conta de pagamento, o link vai sozinho para a conversa quando o pedido é confirmado, também pelo fluxo; não vai quando o pedido prevê pagar na entrega ou já está pago (nota de 04/12/2026: `references/docs/recursos/atualizacoes-2026-12-04.md`).

**Reservas (agendar no fluxo)** · `references/docs/recursos/reservas-agendar-no-fluxo.md` · JSON: não
- Use para: o cliente escolher pelo número a oferta, o dia e o horário livre e confirmar a reserva pela conversa. Saídas **Reservou** e **Não reservou**, mais **Sem resposta** com os minutos preenchidos.
- Cuidado: o **0** desiste em qualquer passo e segue pela **Não reservou** sem outra mensagem ao cliente; ligue essa saída. O bloco só cria a reserva: remarcar e cancelar é com a equipe, na **Agenda de reservas**.

**Contato**, **Enviar Localização**, **Enviar Figurinha** · Contato (`references/docs/recursos/bloco-contato.md`), Localização (`references/docs/recursos/bloco-enviar-localizacao.md`), Figurinha (`references/docs/recursos/bloco-enviar-figurinha.md`) · JSON: não
- Use para: cartão de contato, ponto no mapa, figurinha da biblioteca da empresa. Contato e Enviar Localização têm uma saída cada; o artigo da Figurinha não descreve as saídas do bloco (diz só que, quando o bloco é pulado, o fluxo segue para o próximo passo), e o catálogo dá uma.
- Cuidado: a Figurinha só é enviada no WhatsApp QRCode e no Oficial; nos outros canais o bloco é pulado e o fluxo segue.

**Webview** · `references/docs/recursos/bloco-webview.md` · JSON: não
- Use para: abrir uma página dentro do WhatsApp.
- Cuidado: só WhatsApp QRCode com botões liberados. Em outros canais, use Botões com Botão URL.
- Catálogo: uma saída, e o bloco não espera resposta. Fora da conexão em que a webview funciona, a mensagem vai como texto com o link, com uma nota interna.

**Carrossel de Produtos** · `references/docs/recursos/bloco-carrossel-de-produtos.md` · JSON: não
- Use para: vitrine com produtos do catálogo da Meta.
- Cuidado: só WhatsApp Oficial com catálogo vinculado; até 10 seções e 30 produtos.
- Catálogo do servidor MCP: uma saída, sem esperar resposta. Fora dessa conexão, o bloco dá erro e o fluxo para ali.

**Link do Chat Externo** · `references/docs/recursos/bloco-link-do-chat-externo.md` · JSON: não
- Use para: levar a conversa à página do chat externo por link.
- Cuidado: com **Continuar o fluxo no chat externo** ligado, o que o cliente escreve no WhatsApp não faz o fluxo andar.

**Responder Comentário** · `references/docs/recursos/bloco-responder-comentario.md` · JSON: não
- Use para: responder em público o comentário do Instagram; a mensagem no Direct é o bloco seguinte.
- Cuidado: escreva várias frases, separadas por vírgula e **sem vírgula dentro da frase**. Depende da opção **Automação Instagram** do plano. A tela **Automações do Instagram** é outra coisa, e também pode iniciar um fluxo: armadilha 17 do `SKILL.md`.

## Guardar e marcar

**Variável** · `references/docs/recursos/bloco-variavel.md` · JSON: `variable`
- Use para: guardar a resposta de uma Pergunta, a opção de um Menu, a nota de uma Avaliação, o `return` de um código ou a última mensagem antes do Início.
- Cuidado: a Variável vem **logo depois** da fonte do dado; a única peça que pode ficar no meio é um Intervalo. Depois do HTTP Request ela não é necessária (e guardaria outra coisa). Usar a variável antes de guardá-la mostra `%nome%` escrito para o cliente.
- Variáveis que chegam ao fluxo sem Pergunta nem bloco Variável: as da automação do Instagram que iniciou o fluxo, como `%instagram_texto%` (armadilha 17 do `SKILL.md`), e, no **WebChat**, os campos extras do formulário inicial (até 8, criados em **ADICIONAR CAMPO**, na aba **Geral** da conexão, em **Campos do formulário inicial**). Cada linha mostra a variável, como *No fluxo: %cnpj%*: o nome do campo sem acento, em minúsculas e com `_` no lugar do espaço (*ID do cliente* vira `%id_do_cliente%`). Campo opcional em branco: a mensagem leva a variável escrita, sem o valor (a regra do nome está no artigo do bloco; o resto é da nota de 28/11/2026, WS-30.242.0: `references/docs/recursos/atualizacoes-2026-11-28.md`). Também as **Informações a coletar** do bloco **Agente de IA**, que chegam por qualquer saída, inclusive **Sem resposta**, vazias quando o cliente não disse, e a opção que o **Menu** guarda no campo próprio (artigo do bloco Variável), e, pela nota de 04/12/2026 (WS-30.361.0), o código de cada botão do **Template** (`references/docs/recursos/atualizacoes-2026-12-04.md`).

**Tag** e **Remover Tag** · Tag (`references/docs/recursos/bloco-tags.md`), Remover Tag (`references/docs/recursos/bloco-remover-tag.md`) · JSON: `tag`; Remover Tag não
- Use para: marcar interesse ou etapa, e limpar a marca anterior. É a tag que dispara o remarketing.
- Cuidado: um bloco, uma tag. A tag precisa existir no menu **Tags**. Tag marca, não move: para mudar de Setor é o bloco Setor. **Remover Todas as Tags** tira também as que a equipe pôs à mão. O artigo do Remover Tag não diz quantas saídas o bloco tem; o catálogo dá uma.

**Blacklist** · `references/docs/recursos/bloco-blacklist.md` · JSON: não (no catálogo do servidor MCP visto em 13/12/2026, acesso de operador com **Pode agir**: `blacklist`, saídas `a`, `b` e `c`; detalhes em `references/mcp-fluxos.md`)
- Use para: o cliente que pede para não receber mais os envios, por exemplo numa opção do Menu, deixar de recebê-los na hora; pausar os envios por alguns dias; desbloquear quem pediu para voltar. Chegou na WS-30.425.0 (`references/docs/recursos/atualizacoes-2026-12-08.md`).
- Campos: **Ação** (**Adicionar à blacklist** ou **Remover da blacklist**, que não tem outro campo). Para adicionar, **Tipo de bloqueio**: **Só disparos** (o padrão, pela nota de 08/12/2026: a pessoa continua sendo atendida e só deixa de receber campanhas, remarketing, mensagens agendadas e automações), **Personalizado** (só os envios marcados; sem nenhum, o **Adicionar** fica desativado) ou **Bloqueio total** (as mensagens e as ligações dele passam a ser ignoradas). E, se quiser, **Motivo** (até 200 caracteres; vazio, grava *"Pedido do lead pelo fluxo"* com o nome do fluxo), **Observações (opcional)** e **Bloqueado por (dias)** (1 a 3650; vazio, sem prazo).
- Saídas: **Adicionado** ou **Removido**; **Já estava** (ao adicionar; nada muda, nem o tipo) ou **Não estava** (ao remover); **Erro** (contato sem telefone, como o visitante do Chat Externo que não informou o número). Ligue as três: saída sem ligação faz o fluxo parar ali.
- Cuidado: para quem só não quer as ofertas, **Só disparos**; o **Bloqueio total** impede o cliente de escrever, até para pedir o desbloqueio, e o fluxo ainda tem 2 minutos para mandar a confirmação: ponha a mensagem logo depois do bloco. Para trocar o tipo de quem já está na lista, um bloco com **Remover da blacklist** antes. Cada passagem deixa uma nota interna na conversa. Grupos não entram. Para separar quem já está na lista, a Condição **Contato está na blacklist?** (abaixo). A tela **Blacklist** é da `cmv-ajuda`.

**Msg Interna** · `references/docs/recursos/bloco-msg-interna.md` · JSON: `internal`
- Use para: nota que só a equipe vê, com o resumo antes da passagem para uma pessoa. Aceita `%variavel%`.
- A partir da WS-30.242.0, abaixo do **Comentário Interno** ficam os botões **{nome}**, **{celular}**, **{email}** e **{extra1}** a **{extra4}** (estes, para os Campos Adicionais do Webhook | Trigger), que inserem a variável onde está o cursor. Valem também os campos do cadastro do contato, entre chaves e com a mesma grafia do cadastro, acentos e espaços incluídos, como **{CNPJ}**; esses e as variáveis do fluxo não têm botão: escreva à mão. O artigo escreve com uma chave só; se `{{firstName}}` também vale na Msg Interna, não documentado.

**Intervalo** · `references/docs/recursos/bloco-intervalo.md` · JSON: `interval`
- Use para: pausa entre dois blocos, folga depois de uma consulta externa ou retorno programado. De 1 segundo a 24 horas, em **Segundos**, **Minutos** ou **Horas**; no arquivo, só até 120 segundos.
- Cuidado: com mais de 2 minutos o bloco ganha a saída **Janela expirada**; ligue-a. Se o atendimento for aceito, transferido para um atendente ou encerrado durante a espera, o fluxo não continua. **Se o cliente responder durante a espera** decide entre **Continuar esperando** e **Cancelar a espera (o fluxo para aqui)**. Para pausar entre mensagens do mesmo Conteúdo, é o item Intervalo de dentro dele (de 1 a 120 segundos).

**Oportunidade** · `references/docs/recursos/bloco-oportunidade.md` · JSON: não
- Use para: criar o negócio no CRM para o contato da conversa.
- Cuidado: **cada passagem cria uma oportunidade nova**; ponha num trecho que o cliente atravessa uma vez, como depois de uma escolha do Menu. Com **Operador fixo**, o bloco não entrega a conversa ao operador escolhido. Só aparece com a opção **CRM** no plano.
- Responsável por rodízio: a partir da WS-30.225.0, o campo **Responsável** tem **Operador fixo**, com o **Operador**, ou **Rodízio**, com o **Rodízio cadastrado** (um do menu **Rodízios**; o desligado aparece com *(desativado)*). Com **Rodízio**, o atendimento da conversa é distribuído pelas regras desse rodízio, e a oportunidade fica com quem recebeu: conversa e oportunidade com a mesma pessoa. Sem ninguém disponível, ela nasce sem responsável e, nas palavras da tela, "passa para quem receber, se o rodízio aguarda na fila". O artigo diz que o bloco tem uma saída e que o fluxo continua depois dele, sem dizer o que acontece com os blocos seguintes depois que o rodízio entrega o atendimento: mande testar antes de pôr Setor ou Rodízio depois da Oportunidade.

**Pixel META** · `references/docs/recursos/bloco-pixel-meta.md` · JSON: não
- Use para: avisar a Meta de um evento (lead, compra).
- Cuidado: no formato **Mensagens do WhatsApp** há duas saídas, **Elegível** e **Não elegível**; sem a segunda ligada, quem não veio de anúncio para ali. Depende da opção **WPW** do plano.

## Decidir o caminho

**Condição** · `references/docs/recursos/bloco-condicao.md` · JSON: `condition` (só três combinações observadas, mais o tipo **Variável**, pelo catálogo de 06/12/2026)
- Use para: uma pergunta de sim ou não sobre a resposta, uma variável do fluxo, uma tag, o horário, o dia, a conexão, o status, o tempo desde o último encerramento, o anúncio, a publicação ou se o contato está na Blacklist. Saídas **Verdadeiro** e **Falso**.
- Cuidado: **Igual** compara a resposta inteira e o acento conta (*nao* não é *Não*). Lista separada por vírgula só funciona no **Contém**. **Contém** aceita resposta maior do que você queria (*Não realizei* contém *realizei*); para resposta exata, Expressão Regular. Logo depois de uma Variável, a Condição compara o valor da Variável; sem Variável, compara a resposta da Pergunta ou a opção do Menu que veio antes. **É Dia Útil?** não conta o sábado. Horário é o de Brasília. Ligue sempre o **Falso**.
- Tipo **Variável**, a partir da WS-30.361.0 (`references/docs/recursos/bloco-condicao.md`; nota de 04/12/2026: `references/docs/recursos/atualizacoes-2026-12-04.md`): compara o valor de uma variável do fluxo com um texto, em qualquer ponto do fluxo, sem precisar vir logo depois do bloco que guardou o valor. Campos **Variável** (o nome, com ou sem `%`, como `%botaoOk%`; a que não existe conta como vazia), **Comparação** (**Igual a**, **Diferente de**, **Contém** ou **Não contém**) e **Texto** (aceita `%variáveis%`; maiúsculas e espaços nas pontas não contam; no **Contém**, alternativas separadas por vírgula). Com a opção guardada pelo Menu, compare com o número: `%var_plano%` **Igual a** `1`. A variável ainda não guardada, comparada com **Texto** vazio no **Igual a**, segue pelo **Verdadeiro**. Se o acento conta nesse tipo, o artigo não diz. A janela do bloco confere com a nota: os onze tipos da lista **Tipo**, com **Variável** por último, e os três campos, com as quatro comparações (visto na tela em 06/12/2026, versão WS-30.388.0, antes do tipo **Contato está na blacklist?**).
- Cada Condição do tipo **Variável** pode deixar na conversa uma linha interna, só para a equipe, com a variável, a comparação, o caminho seguido e o valor que o fluxo leu, como *"Condição: %var% igual a "sim" → Verdadeiro (valor: "SIM")"* (nota de 05/12/2026: `references/docs/recursos/atualizacoes-2026-12-05.md`). A partir da WS-30.390.0, só com a opção do fluxo **Registrar as decisões no atendimento** ligada, que vem desligada, também nos fluxos antigos. Ela fica na janela **Editar Fluxo**, seção **INFORMAÇÕES DO FLUXO**: card do fluxo › **Mais opções** › **Editar nome e opções**, ou, no editor, o botão **Opções do fluxo**. Ligue para testar e desligue quando o fluxo estiver pronto (`references/docs/recursos/bloco-condicao.md`, `references/docs/recursos/atualizacoes-2026-12-06.md`). No catálogo do servidor MCP de 06/12/2026, o tipo **Variável** é a `key` 13 com o objeto `variavel`; em arquivo exportado não foi observado. O gerador grava pelo catálogo (`compara` `variavel`, em `references/descricao-compacta.md`), com conferência no editor.
- Tipo **Contato está na blacklist?**, a partir da WS-30.425.0 (`references/docs/recursos/bloco-condicao.md`): confere se o número do contato está na **Blacklist** na hora. **Tipo de bloqueio**: **Qualquer tipo**, **Bloqueio total**, **Só disparos** ou **Personalizado**; com **Só disparos**, quem está em **Personalizado** segue pelo **Falso**. Fora da lista ou sem telefone (o visitante do Chat Externo que não informou), **Falso**. Quem está em **Bloqueio total** nem aciona o fluxo. No catálogo do servidor MCP de 13/12/2026, é a `key` 14 com o objeto `blacklist`; sem formato observado em arquivo: roteiro.

**Switch (tags)** · `references/docs/recursos/bloco-switch-tags.md` · JSON: `switch` (só **possui a tag** observado)
- Use para: vários caminhos por tag num bloco só. Uma saída por regra, mais **Nenhuma condição atendida**.
- Cuidado: a ordem das regras é a prioridade; regra genérica no topo engole as de baixo. Confere as tags do atendimento. Ligue **Nenhuma condição atendida**.

**Horário de Expediente** · `references/docs/recursos/bloco-horario-de-expediente.md` · JSON: `away` (saída `a` = Dentro do Horário, `b` = Fora do Horário, visto numa conversa de teste em 22/11/2026)
- Use para: separar **Dentro do Horário** e **Fora do Horário** pelo expediente cadastrado no Setor.
- Cuidado: o horário não fica no bloco. Ele vem da aba **Horários** do Setor, que só existe com o **Gerenciamento de Expediente** em **Gerenciamento Por Setor**. Ligar esse gerenciamento faz **todos** os Setores passarem a seguir o horário que já está na aba de cada um: leia Aba Horários (`references/docs/recursos/aba-horarios-em-setores-e-chatbot.md`) antes de mandar ligar. Com ele ligado, o Setor fechado sem nenhuma **Mensagem de fora de expediente** (nem a do Setor nem a da Conexão) segue **Abrir Atendimentos Fora do Expediente?** sem mandar nada e, em **Não**, encerra o atendimento (`references/docs/recursos/aba-mensagens-em-setores-e-chatbot.md`; WS-30.390.0). Dedução, não teste: com o Setor de entrada do robô fechado, a saída **Fora do Horário** pode nunca rodar (armadilha 13 do `SKILL.md`).

**Randomizador** · `references/docs/recursos/bloco-randomizador.md` · JSON: não
- Use para: teste A/B ou divisão por sorteio em dois caminhos.
- Cuidado: é chance, não cota exata. Ligue as duas saídas.

**É Seguidor?** · `references/docs/recursos/bloco-e-seguidor.md` · JSON: não
- Use para: "siga para receber" no Instagram. Saídas **Segue** e **Não segue**, sem janela de configuração.
- Cuidado: depende da opção **Automação Instagram** do plano.

**Agente de IA** · `references/docs/recursos/bloco-agente-de-ia.md` · JSON: não; fora do catálogo de 03/12/2026, no de 07/12/2026 aparece como `agenteIa` (do servidor MCP, `atendimento-mcp` 1.0.0, acesso de operador com **Pode agir**), com os campos e as saídas em `references/mcp-fluxos.md`, sem teste
- Use para: a IA conversar com o cliente numa etapa, seguindo o **Mini prompt da etapa**, e decidir a saída: **Concluído**, **Não concluído** (o cliente chegou ao **Limite de mensagens do cliente**, que começa em 10), uma por **Categoria** (até 8) e, com minutos preenchidos, **Sem resposta**. As **Informações a coletar** (até 10) viram variáveis `%nome%` sem bloco Variável e chegam aos blocos seguintes por qualquer saída, inclusive **Sem resposta**, vazias quando o cliente não disse (artigo do bloco; a janela, vista na tela em 06/12/2026, versão WS-30.388.0, diz o mesmo). Chegou na WS-30.343.0 (`references/docs/recursos/atualizacoes-2026-12-02.md`); as outras saídas, na WS-30.361.0 (`references/docs/recursos/atualizacoes-2026-12-04.md`).
- **Dividir a resposta em várias mensagens** (artigo do bloco; chegou na WS-30.488.0: `references/docs/recursos/atualizacoes-2026-12-12.md`): ligada, a IA escreve parágrafos curtos nesta etapa, e cada um vai numa mensagem, com uma pausa entre elas, sem o *digitando…* na conversa, sem cortar frase, e a lista fica inteira numa mensagem, junto da frase que a apresenta (correção da nota de 15/12/2026: `references/docs/recursos/atualizacoes-2026-12-15.md`); desligada, cada resposta chega numa mensagem só. A opção vale só para este bloco. Pela nota de 12/12/2026, são até seis mensagens. Na janela: *"Se o cliente escrever no meio, as partes que faltam não são enviadas e a mensagem dele é respondida."* (artigo do bloco; nota de 13/12/2026, WS-30.499.0: `references/docs/recursos/atualizacoes-2026-12-13.md`). Se ela vem ligada ou desligada no bloco novo, nem o artigo nem as notas dizem. A nota de 13/12 diz também que as partes param quando o atendente assume, numa parte que fala da opção em geral; que isso vale no bloco é dedução, não teste (o artigo do bloco não diz). O catálogo do servidor MCP, de 13/12/2026 e relido em 16/12/2026, não tem campo para ela.
- **Depois de Botões e no WebChat** (artigo do bloco): quando o **Agente de IA** vem logo depois do bloco **Botões**, a IA recebe a pergunta, as opções e a escolha do cliente e já responde sobre o botão tocado, sem o cliente escrever (correção da nota de 15/12/2026, WS-30.517.0: `references/docs/recursos/atualizacoes-2026-12-15.md`). No WebChat, a nota *"Visitante preencheu o formulário"* não conta como mensagem do cliente: o **Agente de IA** não responde a ela (a nota de 16/12/2026, WS-30.551.0, diz que a IA do chat do site não responde mais ao formulário: `references/docs/recursos/atualizacoes-2026-12-16.md`).
- Cuidado: ligue todas as saídas. Não dê ao mini prompt, como objetivo, o que uma categoria decide: se ele manda concluir num caso que é de uma categoria, a conversa sai por **Concluído**; em triagem, mini prompt neutro. Com **Informações a coletar**, a IA pode perguntar o que falta antes de sair pela categoria, até o limite, e sair por **Não concluído**: se a categoria deve valer assim que o caso aparece, diga isso no mini prompt (artigo do bloco). A **Mensagem ao sair por uma categoria**, preenchida, substitui a resposta da IA. O nome da **Variável** aceita só letras, números e `_`. Quem conversa é a IA configurada no menu **Integrações** (configurá-la é da `cmv-agente-ia`). O texto do **Mini prompt da etapa** se escreve com a `cmv-agente-ia`; o desenho da etapa, as saídas e as **Informações a coletar** são desta skill. Cada resposta da IA na etapa fica no menu **Registro da IA**, do administrador, com o tipo **Agente do fluxo** e o **Nome da etapa**. Ao abrir a resposta, a caixa **Decisão da etapa** mostra *"Continuou a conversa"*, enquanto a conversa segue, ou *"Concluiu a etapa"*, na resposta que decidiu a saída, às vezes com o motivo, como *"Concluiu a etapa: O cliente só queria tirar uma dúvida sobre um produto."*; o botão **EXPLICAR O MOTIVO** explica a resposta em texto claro. Não é o GPT Assistant: aquele entrega a conversa à IA do Setor dali em diante; este devolve ao fluxo. Se o bloco depende de opção do plano, o artigo não diz.

**Pular para** · `references/docs/recursos/bloco-pular-para.md` · JSON: não (no arquivo, voltar a um bloco é uma ligação comum)
- Use para: voltar ao menu ou repetir uma etapa sem linha atravessando o desenho. O destino é um bloco do mesmo fluxo.
- Cuidado: o caminho de volta precisa passar por um bloco que espera o cliente; senão é **ciclo sem espera** e o fluxo é interrompido. Na janela, sem destino escolhido o botão **Adicionar** fica desativado; e um **Pular para** que ficou sem destino válido (o bloco de destino foi apagado, por exemplo) impede de salvar o fluxo.

## Conversar com outros sistemas

**HTTP Request** · `references/docs/recursos/bloco-http-request.md` · JSON: não
- Use para: chamar uma API pelos campos da janela e guardar a resposta em variáveis, na aba **Resposta**.
- Cuidado: a resposta se usa com `%nome%`, não com chaves. Não precisa de Variável depois. Teste com **Testar Requisição**. O desenho da chamada (endpoint, corpo, token) é assunto da `cmv-api`.
- Saídas: o artigo não diz; o catálogo dá duas, que descreve como **Sucesso** (status 2xx ou 3xx) e **Erro** (4xx, 5xx ou falha de rede). Ligue as duas: sem a de erro, o status de erro segue pela de sucesso e a falha de rede termina o fluxo. Ainda do catálogo: a chamada espera até 30 segundos e grava sempre a variável `_httpStatus` (e `_httpError` no erro). O nome das saídas na tela não foi conferido.

**Execução de Código JS** · `references/docs/recursos/bloco-execucao-de-codigo-js.md` · JSON: `wbh`
- Use para: tratar um dado (limpar CPF, pegar o DDD) ou escrever a chamada à mão. O `return` é o resultado; **Variável logo depois** para guardar.
- Cuidado: devolva texto ou número; objeto vira *[object Object]*. O campo **Tipo** tem **MENU** e **REQUISIÇÃO**; para chamar endereço externo, o artigo manda usar **REQUISIÇÃO**. Catálogo: **MENU** roda o código e para esperando o cliente; **REQUISIÇÃO** roda e segue na hora; o código tem no máximo 2 segundos, e erro nele vira nota interna, com o fluxo seguindo.

**Asaas** · `references/docs/recursos/bloco-asaas.md` · JSON: não
- Use para: segunda via. Peça CPF ou CNPJ numa Pergunta antes; saídas **Sucesso** e **Erro**.
- Cuidado: só números no documento. O bloco envia o link da fatura mais recente, não de todas. Ligue a saída **Erro**.
- Divergência sem desempate: o artigo descreve **Sucesso** e **Erro** como caminhos distintos; o catálogo diz que o editor desenha as duas, mas o motor não escolhe a saída e segue a primeira ligação que sai do bloco. Ligue as duas e mande testar o caminho do erro (um documento inválido) antes de confiar nele.

**Enviar e-mail** · `references/docs/recursos/bloco-enviar-e-mail.md` · JSON: `email` (só o envio por conta de e-mail observado)
- Use para: mandar um e-mail no meio do fluxo, por uma conta de e-mail da empresa ou por um provedor de envio por API. Com o **Para** vazio, vai para o e-mail do contato. **Assunto** e **Mensagem** aceitam as variáveis do contato e do fluxo; o **Para** aceita variáveis, como `{{email}}`. Saídas **Enviado** e **Não enviado**; ligue as duas.
- Cuidado: a empresa precisa de uma conta ativa no menu **Contas de E-mail** ou de um provedor cadastrado na mesma tela. Contato sem e-mail com o **Para** vazio segue por **Não enviado**. O e-mail não fica registrado na conversa nem na pasta **Enviadas**: para o cliente saber, ligue **Enviado** a um bloco de mensagem.

O artigo n8n via FlowBuilder Nativo (`references/docs/recursos/n8n-via-flowbuilder.md`) fala em bloco HTTP Request, mas o exemplo dele é código JavaScript, igual ao do artigo da Execução de Código JS, e termina mandando guardar a resposta numa Variável. Código vai em **Execução de Código JS**, seguido de Variável; no **HTTP Request**, a chamada é montada pelos campos e a resposta é guardada pela aba **Resposta**. Avise a pessoa dessa diferença.

## Entregar a conversa ou terminar

**Setor** · `references/docs/recursos/bloco-setor.md` · JSON: `queue`
- Use para: deixar o atendimento no **Aguardando** do Setor, para quem estiver livre.
- Cuidado: o Setor precisa ter gente cadastrada. Avise o cliente, antes do bloco, do que vai acontecer e de quando alguém responde.

**Operador** · `references/docs/recursos/bloco-operador.md` · JSON: não
- Use para: entregar a uma pessoa específica. Chega em **Atendendo**, ou em **Aguardando (MEUS)** conforme as configurações da empresa.

**Rodízio** · `references/docs/recursos/bloco-rodizio.md` · JSON: não
- Use para: distribuir entre atendentes, por percentual ou por rodada sorteada. O artigo não descreve as saídas do bloco; pelo catálogo, ele não tem saída e o fluxo termina nele.
- Cuidado: no modo equilibrado, as porcentagens somam exatamente 100. Preencha sempre **Se não encontrar operador disponível**, com um Setor ou com a primeira opção da lista, **Aguardar na mesma fila e redistribuir assim que um desocupa**: o atendimento espera a vez em **Aguardando**, no Setor em que está, e o rodízio entrega na ordem de chegada assim que alguém fica disponível; a espera aparece nos **Logs (24h)** do menu **Rodízios**, com o tipo **Espera**. Com um Setor de transbordo escolhido, **Dividir o transbordo entre mais filas** reparte o transbordo entre vários Setores, cada um com o seu percentual; com a espera na mesma fila, essa opção não aparece.
- Rodízio desativado: quem estava esperando fica na fila e volta a ser distribuído quando o rodízio é reativado (nota de 23/11/2026, WS-30.189.0: `references/docs/recursos/atualizacoes-2026-11-23.md`), e o registro do rodízio mostra todos os atendimentos que esperavam quando ele foi desativado (nota de 25/11/2026, WS-30.214.0: `references/docs/recursos/atualizacoes-2026-11-25.md`). A nota de 23/11 diz "nos Setores" e não nomeia a tela: se vale para o rodízio do menu **Rodízios**, para o configurado no bloco ou para o **Rodízio de Atendentes** do Setor, não documentado.

**Retornar último atendimento** · `references/docs/recursos/bloco-retornar-ultimo-atendimento.md` · JSON: não
- Use para: devolver ao mesmo Setor e atendente quem voltou logo, junto com a Condição **Protocolo fechado**. Ligue a saída **Sem atendimento anterior**.

**GPT Assistant (OpenAI)** · `references/docs/recursos/bloco-gpt-assistant-openai.md` · JSON: não
- Use para: passar a conversa ao assistente de IA ligado a um Setor.
- Cuidado: o bloco não cria nem configura o assistente; isso é a skill `cmv-agente-ia`. Sem **Sem resposta**, o bloco não tem saída. Depende da opção **GPT Assistant** do plano.
- Botão tocado: pelo artigo Tipo Prompt (da `cmv-agente-ia`), a IA do Setor só começa quando o cliente escreve depois da troca de Setor; a exceção é o toque numa opção do bloco **Botões**: quando o fluxo passa o atendimento ao Setor da IA, ela responde logo ao que foi tocado, sem o cliente escrever de novo (correção da nota de 15/12/2026: `references/docs/recursos/atualizacoes-2026-12-15.md`).

**Typebot** · `references/docs/recursos/bloco-typebot.md` · JSON: não
- Use para: passar a conversa a um robô do Typebot ligado a um Setor.
- Cuidado: depende da opção **Typebot / Flowise** do plano.

**Trocar Fluxo** · `references/docs/recursos/bloco-trocar-fluxo.md` · JSON: não
- Use para: dividir um fluxo grande em vários, ou levar a conversa ao **Aguardando** em fluxos disparados por resposta rápida, remarketing ou campanha.
- Cuidado: pede um Setor **com fluxo ligado** (pelo catálogo, com Setor sem fluxo o atendimento só muda de Setor). Não há volta automática. A manda para B e B manda para A sem condição de parada é laço infinito. Não confunda com o bloco Setor, que deixa a conversa esperando a equipe.

**Encerrar** · `references/docs/recursos/bloco-encerrar.md` · JSON: `close`
- Use para: terminar o fluxo e fechar o atendimento, com mensagem final opcional.
- Visto numa conversa de teste em 22/11/2026: ligado à saída **Sem resposta** de um Menu com 2 minutos, a mensagem do bloco chegou cerca de 3 minutos depois do menu. A mensagem que o cliente mandou 9 minutos depois, sem **SAIR** antes, não recomeçou o fluxo; depois do **SAIR**, a mensagem seguinte recomeçou.

**Encerrar Mensagem Rápida** · `references/docs/recursos/bloco-encerrar-mensagem-rapida.md` · JSON: não
- Use para: terminar o fluxo chamado por uma resposta rápida e devolver a conversa ao atendente. Um Encerrar comum fecharia o atendimento no meio da conversa da equipe.

## Onde cada bloco funciona

Só o que os artigos dizem; para os demais blocos, a documentação não restringe o canal.

| Bloco | Onde |
|---|---|
| Template, Carrossel de Produtos | só conexão do WhatsApp Oficial |
| Webview | só WhatsApp QRCode, com botões liberados |
| Enviar Figurinha | WhatsApp QRCode e WhatsApp Oficial; nos outros o bloco é pulado |
| Botões | todos os canais, com quantidades e tipos diferentes; nos canais do HUB as opções chegam numeradas em texto; no WhatsApp QRCode, depende do recurso de botões liberado no plano (opção **Botões**); no WebChat, os de **Quick Reply** chegam clicáveis |
| Menu (Texto, Lista, Botões) | **não documentado por canal.** O artigo descreve os três tipos sem dizer onde cada um funciona; as únicas menções a canal são que o **Rodapé da Lista** pode não aparecer e que, no **WebChat**, o **Menu em Lista** abre no chat do site pelo botão da lista. O que os artigos dizem sobre botões por canal é do bloco **Botões**, não do Menu. O **Menu em Texto** é só texto com as opções numeradas, e o cliente responde com o número. |
| É Seguidor?, Responder Comentário, Condição de Postagem e de Tipo de Postagem | conversas do Instagram |
| Pixel META no formato Mensagens do WhatsApp | elegível só no WhatsApp Oficial, para quem veio de anúncio |
| Condição de Anúncio | qualquer conexão de WhatsApp |
| Blacklist e Condição **Contato está na blacklist?** | contato com número de telefone; sem número (visitante do Chat Externo que não informou), o bloco segue por **Erro** e a Condição por **Falso**; grupos não entram no bloco, e na Condição, pelo catálogo, dão **Falso** |
