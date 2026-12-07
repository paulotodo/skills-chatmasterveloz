---
name: cmv-flowbuilder
description: "Fluxo do FlowBuilder do Chat Master Veloz (chatmasterveloz, CMV) travado, mudo ou com defeito? Use esta skill: depura o fluxo, lê o .json exportado, acha o bloco onde a conversa para, a saída sem ligação, o \"Sem resposta\" vazio ou a variável perdida, e diz como corrigir no editor. Quem tem esta skill usa o CMV: pergunta sobre fluxo, bloco, robô ou chatbot que não cite outra ferramenta é do FlowBuilder; carregue-a antes de responder (blocos, variáveis e limites vêm dela), também se colarem ou anexarem um fluxo. Use também para criar fluxos de chatbot ou menu automático (triagem, lead, agendamento, cobrança, pós-venda, remarketing por tag, Instagram, sistema externo), como roteiro bloco a bloco ou .json importável, e para escolher bloco ou gatilho. Não cobre: prompt e recursos de IA (cmv-agente-ia), API e webhooks (cmv-api), textos de template, campanha e resposta rápida (cmv-mensagens), o resto do painel (cmv-ajuda), CSS/JS (cmv-painel-css-js), nem outras plataformas."
---

# FlowBuilder do Chat Master Veloz: desenhar e gerar fluxos

A pessoa descreve um atendimento que quer automatizar. Você pergunta o que falta, desenha o fluxo e entrega de um de três jeitos:

- **Roteiro de montagem no editor:** sempre possível. Lista numerada, bloco a bloco, com o nome do bloco como está na documentação, o que preencher, o texto pronto de cada mensagem e para onde vai cada saída, mais um diagrama.
- **Arquivo .json importável:** só com os blocos cujo formato foi observado (num arquivo exportado ou, no Enviar e-mail, no editor), escrito por `scripts/gerar_fluxo.py` e conferido por `scripts/validar_fluxo.py`.

- **Rascunho pelo MCP:** só quando as ferramentas `fluxo_*` do servidor MCP da plataforma estão na sessão, pelo acesso de administrador com **Pode agir**. O fluxo é criado direto na empresa, inativo, validado e simulado, para a pessoa revisar no editor; publicar, só com o sim dela. O caminho todo está em `references/mcp-fluxos.md`.

O terceiro jeito depende da **Conexão com assistentes de IA**: na tela, a seção **MCP (assistentes de IA)**, em **Configurações** › **Opções** › **Integrações e segurança**, que pede a opção do plano de mesmo nome (`references/docs/revendedor/recursos/configuracoes-planos.md`). As ferramentas, os parâmetros e o catálogo de blocos foram lidos do próprio servidor em 03/12/2026 (`atendimento-mcp` 1.0.0, acesso de operador com **Pode agir**) e mudam com o perfil, o plano e a versão: a fonte viva é o `fluxo_catalogo_blocos` do acesso da pessoa. O desenho que o MCP aceita e o arquivo .json desta skill não são o mesmo formato: não mande um no lugar do outro. Conectar o assistente continua sendo assunto da `cmv-api` (arquivo `cmv-api/references/mcp-assistentes-de-ia.md`).

Quem usa esta skill costuma ser administrador de uma empresa, sem formação técnica. A resposta final é um passo a passo com o caminho dos menus e o material pronto para colar ou importar.

## O que é de outra skill

| Pedido | Skill |
|---|---|
| Prompt, instruções e configuração do GPT Assistant e de outros recursos de IA | `cmv-agente-ia` (aqui ficam o bloco que leva a conversa até o assistente e o bloco **Agente de IA**, com os campos dele) |
| Endpoint, corpo, token, webhook, o lado do n8n; conectar um assistente de IA à empresa (MCP), os tokens, os limites e as ferramentas que não são de fluxo; copiar o mesmo fluxo para várias empresas pela API (pedido de revendedor) | `cmv-api` (aqui ficam onde chamar no fluxo, o que fazer com a resposta e, com o MCP na sessão, as ferramentas `fluxo_*`: `references/mcp-fluxos.md`. Entre elas, `fluxo_duplicar` com `empresaId` copia o fluxo para outra empresa da instalação, só para o operador da plataforma; não testado) |
| Texto de template da API Oficial, de campanha, de resposta rápida | `cmv-mensagens` (aqui ficam os textos dos blocos do fluxo) |
| Como configurar conexão, equipe, tags e o resto do painel | `cmv-ajuda` |

Se a outra skill não estiver disponível, entregue a sua parte e diga o que ficou de fora.

## Material desta pasta

| Arquivo | Para quê |
|---|---|
| `references/docs/INDICE.md` e `references/docs/recursos/` | A documentação oficial: 91 artigos (FlowBuilder Nativo, blocos, pontos de entrada, Setores & Chatbot, a tela Automações do Instagram, a aba Remarketing da tag, dois artigos do MCP e dez notas de atualização), mais o artigo da chamada que cria fluxo pela API, em `references/docs/api/api-criar-fluxo.md`. Com a linha de baixo, é a fonte de fatos sobre o produto; o que vem do servidor MCP ou de teste está marcado com a origem e a data. O índice traz o link **Fonte** de cada artigo. |
| `references/docs/revendedor/recursos/` | Dois artigos da documentação do revendedor (Super Admin, dono da instância): a opção do plano que libera o FlowBuilder Nativo e as que alguns blocos pedem. |
| `references/blocos.md` | Qual bloco usar, as armadilhas e o artigo de cada um, se ele cabe no JSON e em que canal funciona. |
| `references/receitas.md` | Esqueleto dos fluxos mais pedidos e boas práticas de conversa. |
| `references/descricao-compacta.md` | Como descrever o fluxo para o gerador. É o que se lê para gerar um arquivo. |
| `references/formato-json.md` | O formato do arquivo exportado, tipo por tipo. Para diagnosticar um arquivo exportado e para o que o gerador não cobre. |
| `references/mcp-fluxos.md` | O rascunho pelo MCP: passo a passo, formato do desenho, parâmetros das ferramentas `fluxo_*`, o `type` e as saídas de cada bloco segundo o catálogo do servidor, armadilhas e o que foi testado. |
| `scripts/gerar_fluxo.py` | Descrição compacta → arquivo .json, já validado. `--final`, `--teste`. |
| `scripts/validar_fluxo.py` | Confere a estrutura de qualquer .json de fluxo. `--final`, `--teste`. |
| `assets/descricao-exemplo.json` e `assets/exemplo-minimo.json` | Uma triagem por menu: a descrição compacta e o arquivo que ela gera. |

## Como trabalhar

### 1. Entenda o pedido e pergunte só o que falta

Leia o que a pessoa já disse e pergunte, numa mensagem só, o que falta desta lista e muda o desenho. Quatro ou cinco perguntas bem escolhidas rendem mais do que dez; para o resto, use o padrão da tabela abaixo e diga que usou.

1. **Canal e tipo de conexão** (WhatsApp Oficial, WhatsApp QRCode, Instagram, Facebook, Telegram, canal do HUB): decide blocos e o tipo de menu (passo 2).
2. **Como o fluxo começa:** o cliente escreve, comenta no Instagram, cai numa automação do Instagram (comentário, palavra no Direct ou resposta ao story: armadilha 17), o atendente chama por resposta rápida, uma tag dispara depois de um tempo, uma campanha, um sistema externo, a nota da avaliação (`references/docs/recursos/pontos-de-entrada.md` e os artigos `gatilho-via-…`).
3. **Setores:** quais existem, o nome de cada um e se há gente cadastrada neles.
4. **Tags:** se a empresa já usa, quais o fluxo deve marcar.
5. **Horário:** dias e horas, e o que acontece com quem escreve fora deles.
6. **Quem não responde** e **quem responde algo inválido:** o que fazer.
7. **Quando passa para uma pessoa:** em quais opções, para qual Setor, e o que dizer sobre o tempo de resposta.
8. **Textos:** nome da empresa, tom de voz, respostas que já usam.
9. **Formato:** roteiro, arquivo para importar ou, com as ferramentas `fluxo_*` na sessão, rascunho criado direto na empresa.

**Padrões quando a pessoa não diz.** São recomendações desta skill, não regras da plataforma. Declare na entrega cada padrão que usou, para a pessoa poder mudar.

| Decisão | Padrão |
|---|---|
| Tipo de menu | Menu em Lista, com opções de até 20 caracteres |
| Quem não responde ao menu | **Sem resposta** em 30 minutos → Encerrar, avisando que basta mandar nova mensagem. Se o cliente já informou dados, em vez de encerrar: Msg Interna com o que ele disse → Setor |
| Resposta inválida | **Caminho alternativo (ELSE)** marcado → um texto curto de "não entendi" → volta ao mesmo Menu |
| Passagem para a equipe | uma opção "Falar com atendente" no menu principal; antes de cada Setor, um texto avisando da passagem e uma Msg Interna com o que o cliente escolheu |
| Fora do horário | se a pessoa não falou de horário, não ponha bloco de horário: escreva o aviso da passagem sem prometer resposta imediata ("assim que possível, dentro do nosso horário"). Se falou: **Horário de Expediente** antes do menu; na saída **Fora do Horário**, aviso com o horário e bloco **Setor**, onde a conversa fica para a equipe responder na volta. Qual Setor, nos dois blocos (o que dá o horário e o que recebe a conversa): o que a pessoa indicou; se não indicou, não pergunte: cada bloco vai com marcador (linha abaixo) e ela escolhe no editor |
| Setor sem ID informado | na descrição, `"nome"` com o nome que a pessoa usou ou, sem nome, o papel do Setor **sem a palavra Setor** (`"nome": "que recebe fora do horário"`). O gerador acrescenta `TROCAR: Setor` e o bloco sai como `TROCAR: Setor que recebe fora do horário` |
| Dado do negócio que a pessoa não deu (cardápio, preços, endereço, link) | no texto do bloco, `TROCAR: <o que entra>` (por exemplo `TROCAR: cardápio com os preços`), para o validador listar em VALORES A TROCAR e o `--final` barrar. Nunca exemplo inventado (sabores, `R$ 00,00`) nem colchetes |
| Tags | só se a pessoa já usa tags |
| Entre dois textos seguidos | Intervalo de 2 segundos |

### 2. Desenhe antes de escrever

1. Parta do esqueleto mais próximo em `references/receitas.md`.
2. Para cada bloco, abra o artigo dele (`references/blocos.md` dá o caminho) e confira campos, limites e saídas. Não descreva um campo de memória.
3. Respeite `references/docs/recursos/como-o-fluxo-roda.md` (blocos que esperam, saídas, voltas) e passe o desenho pela lista de armadilhas mais abaixo.
4. **Menu e canal.** O artigo do Menu descreve três tipos (Texto, Lista, Botões) e **não diz em quais canais a lista e os botões chegam como tal**, salvo o **WebChat**, onde o **Menu em Lista** abre no chat do site pelo botão da lista; o que há sobre botões por canal é do bloco Botões, que é outro. Então:
   - No arquivo .json, o menu vai sempre como **Menu em Lista**, o único tipo com formato observado. Menu em Texto e Menu em Botões não podem ser gerados.
   - Diga à pessoa, em qualquer canal que não seja o WebChat, que a documentação não garante a lista naquele canal e que o teste (passo 6) é que mostra. Plano B, sem refazer nada: abrir o Menu no editor e trocar o **Tipo de Menu** para **Menu em Texto**; as opções criadas continuam, e a plataforma numera sozinha.
   - No roteiro de montagem, deixe a pessoa escolher o tipo; se ela não souber, Lista com o mesmo plano B.
   - Para os demais blocos, o quadro "Onde cada bloco funciona" de `references/blocos.md` tem o que os artigos afirmam.
5. **Confirmar antes ou entregar direto?** Conte os pontos de decisão (Menu, Condição, Switch, Horário de Expediente, Agente de IA), não os blocos. Um ponto de decisão só, como uma triagem com um menu de qualquer tamanho: entregue direto, com os padrões declarados. Um **Horário de Expediente** na frente desse menu, com a saída **Fora do Horário** no padrão do passo 1 (aviso e Setor), não conta como segundo ponto: triagem por menu com aviso para quem escrever fora do horário também é entrega direta. Dois ou mais, ou algo assumido que muda o caminho: mostre o diagrama, uma linha por caminho, e confirme antes de gerar. Setor ou tag sem ID não muda o caminho: vai com marcador.

### 3. Escolha o formato

| Situação | Entrega |
|---|---|
| Todos os blocos estão em `references/descricao-compacta.md` | .json |
| Faltam poucos blocos de **uma saída só**: segundo o artigo, Botões, Template, Oportunidade, Contato, Enviar Localização e Link do Chat Externo; segundo o catálogo do servidor MCP (03/12/2026), que completa o que os artigos não dizem, também Remover Tag, Webview e Carrossel de Produtos | .json com o tipo `marcador` no lugar de cada um, mais a instrução de troca |
| Falta um bloco **com mais de uma saída** (Condição de horário ou de dia, Randomizador, Asaas, PDV, Reservas, Agente de IA; e o HTTP Request, que pelo catálogo tem Sucesso e Erro), ou a maior parte do fluxo | roteiro de montagem |
| A pessoa quer aprender a montar, ou vai só ajustar um fluxo que já existe | roteiro de montagem |
| Não há terminal para rodar os scripts | roteiro de montagem |
| As ferramentas `fluxo_*` do MCP estão na sessão e a pessoa quer o fluxo criado na conta dela (ofereça; não crie sem ela pedir) | rascunho pelo MCP (`references/mcp-fluxos.md`). Alcança os blocos que o .json não gera (o Agente de IA, fora do catálogo de 03/12/2026, aparece como `agenteIa` no do servidor MCP, visto em 07/12/2026, `atendimento-mcp` 1.0.0, acesso de operador com **Pode agir**); fora Início, Conteúdo, Menu, Setor e Encerrar, nenhum bloco foi testado por esse caminho: diga isso |

Na dúvida, roteiro: ele funciona sempre. O .json poupa trabalho, mas o formato dele é observado, não oficial. O rascunho pelo MCP poupa mais, mas grava na conta da pessoa.

### 4. Roteiro de montagem

O nome de cada bloco e de cada campo é o do artigo, em negrito. Todo bloco com mais de uma saída lista **todas** as saídas e o destino de cada uma.

```markdown
## Fluxo: <nome>
**Para que serve:** … **Começa por:** <ponto de entrada>
**Antes de montar:** Setores e tags que precisam existir, horários a cadastrar, opção do plano que algum bloco pede.

### Diagrama
(Mermaid `flowchart LR`, ou texto com setas; uma linha por saída)

### Montagem
Menu **FlowBuilder Nativo** › **Adicionar Fluxo** › ícone de ferramenta do card. Em cada bloco: botão **+**, escolha o bloco, preencha, **Adicionar**.

1. **Conteúdo** (ligado à saída do **Início**)
   - **Texto:** `Olá! Aqui é o atendimento da …`
   - **Intervalo:** 2 segundos
   - **Texto:** `…`
   - Saída → bloco 2
2. **Menu**: **Tipo de Menu:** Menu em Lista
   - **Texto Principal da Lista:** `…` · **Texto do Botão da Lista:** `Ver opções`
   - Opções: 1 `Comprar` · 2 `Suporte` · 3 `Falar com atendente`
   - **Caminho alternativo (ELSE):** marcado · **Sem resposta:** 30 minutos
   - Saída 1 → bloco 3 · Saída 2 → bloco 5 · **Resposta inválida** → bloco 7 · **Sem resposta** → bloco 8
…

### Conferir e salvar · Testar · Ligar o fluxo   (passo 6)
```

### 5. Arquivo .json

1. Leia `references/descricao-compacta.md` e copie `assets/descricao-exemplo.json` como ponto de partida. Não é preciso ler `references/formato-json.md` para um fluxo comum, nem escrever script próprio.
2. **IDs de Setor e de tag são da conta de cada empresa.** Se a pessoa quiser o arquivo já apontando para os Setores e tags dela, peça os números e diga onde ficam: o **ID** de cada tag, no menu **Tags** (`references/docs/recursos/visao-geral-tags.md`); o número com cerquilha de cada Setor, como *#9*, no card do menu **Setores & Chatbot** (`references/docs/recursos/visao-geral-setores-e-chatbot.md`). Que esses sejam os números que o arquivo guarda é dedução; por isso a entrega sempre manda conferir o nome que aparece no bloco.
3. **Sem os IDs, não pergunte de novo: deixe sem `id`.** O gerador põe o marcador `TROCAR: Setor …`, e a pessoa escolhe o Setor ou a tag em cada bloco marcado, pelo editor. É o caminho mais simples para quem não é técnico.
4. Gere e confira. Grave a descrição e o `.json` na pasta de trabalho da pessoa (o diretório atual, ou a pasta em que o ambiente entrega arquivos), com um nome que diga o que é, como `fluxo-triagem.json`. O `.json` é a entrega: pasta temporária, só para rascunho.
   ```bash
   python3 scripts/gerar_fluxo.py descricao.json fluxo.json           # com marcadores para trocar no editor
   python3 scripts/gerar_fluxo.py descricao.json fluxo.json --final   # quando a pessoa informou todos os IDs
   ```
   Descrição recusada: corrija o que a mensagem aponta. ERROS do validador: corrija a descrição e gere de novo. AVISOS: corrija, ou explique à pessoa por que ficaram.
5. Monte a resposta com o molde abaixo, a partir do que o gerador imprimiu (VALORES A TROCAR, CONFERIR NO EDITOR e, com Horário de Expediente, CONFIGURAR NA EMPRESA), em linguagem de quem não é técnico: nome do bloco e do campo, nunca o ID de 30 caracteres. A resposta começa pela linha **Arquivo:**, sem frase antes.

```markdown
**Arquivo:** <caminho do .json gravado>

**O que este arquivo faz:** <uma frase>.

**Caminho da conversa**
<diagrama curto em texto, uma linha por opção>

**Depois de importar, troque no editor**
| Bloco | O que fazer |
|---|---|
| Setor "TROCAR: Setor Comercial" | duplo clique › escolha o seu Setor de vendas |

**Confira no editor** (só se houver Condição, Horário de Expediente, Execução de Código JS, Switch ou Pergunta)
- <bloco>: <o que deve estar escolhido, ou o que preencher>

**Como importar** (5 passos curtos, do passo 6, sem pular o ícone de ferramenta do card nem o **Resumo do fluxo**)
**Como testar** (3 ou 4 passos, do passo 6: o fluxo no Setor de entrada, a Conexão só para esse Setor, a conversa de teste e uma mensagem a mais depois da passagem; em fluxo que a empresa inicia, o teste é pelo próprio gatilho, sem apontar a Conexão)

**Avisos**
- O menu vai em lista; se não chegar bem no seu canal, troque o **Tipo de Menu** para **Menu em Texto**.
- Deixe vazia a **Mensagem de saudação** do Setor do robô.
- (só se houver Horário de Expediente) O arquivo não leva o horário: o bloco usa o da aba **Horários** do Setor escolhido nele, e essa aba só aparece com o **Gerenciamento de Expediente** em **Gerenciamento Por Setor** (menu **Configurações** › **Opções** › **Geral**). Ligar isso vale para a empresa inteira: todos os Setores passam a seguir o horário que já está na aba de cada um; confira a de todos.
- O arquivo segue um formato observado em fluxos exportados, não um formato oficial. Se a importação falhar ou um bloco vier estranho, me avise: entrego o roteiro para montar no editor.
- Padrões que usei: <lista curta>.

**Fonte:** <título e link dos artigos em que os avisos se apoiam>
```

### 6. Importar, conferir, testar, ligar

Escreva estes passos na resposta, adaptados ao caso. Os nomes de tela já estão aqui, com o artigo de origem entre parênteses (todos em `references/docs/recursos/`); abra o artigo só se precisar de um detalhe.

1. **Importar:** menu **FlowBuilder Nativo** › **Importar** › escolha o arquivo. Ele entra como *Fluxo Importado* seguido de um número; renomeie em **Mais opções** (três pontos do card) › **Editar Nome**. O menu só aparece para o administrador (`visao-geral-flowbuilder.md`).
2. **Abrir:** ícone de ferramenta do card. Blocos amontoados: **Organizar automaticamente**, na barra do editor (`como-usar-o-editor-de-fluxos.md`).
3. **Trocar e conferir:** duplo clique no bloco abre a janela **Editar bloco**; escolha o Setor ou a tag e confirme. O artigo não diz o nome do botão que confirma essa janela: escreva "confirme a janela", sem inventar o nome (`como-usar-o-editor-de-fluxos.md`).
4. **Verificar** deve mostrar *Todos conectados!*; **Resumo do fluxo** mostra os avisos de estrutura. Um não substitui o outro (`verificar-e-resumo-do-fluxo.md`).
5. **SALVAR FLUXO**, ou Ctrl+S. Sair sem salvar não grava nada; a partir da WS-30.236.0, com alteração não salva, o ícone **Voltar à lista de fluxos** pergunta *"Há alterações não salvas neste fluxo. Sair mesmo assim?"*: **Cancelar** fica no editor, **OK** volta à lista sem gravar (`como-usar-o-editor-de-fluxos.md`, `atualizacoes-2026-11-27.md`).
6. **Testar antes de atender clientes.** Fluxo importado não roda enquanto não for ligado a um ponto de entrada, então importar não muda nada para quem está sendo atendido. Os artigos não descrevem um simulador no editor: o teste é uma conversa de verdade. Com as ferramentas do MCP na sessão, `fluxo_simular` percorre o fluxo com as respostas dadas, sem enviar nada a ninguém (`references/mcp-fluxos.md`); ele confere o desenho, não o canal nem a conexão, e não dispensa a conversa de teste.
   - **Robô novo:** o Setor de teste é o próprio Setor de entrada do robô. Crie esse Setor (menu **Setores & Chatbot**), escolha o fluxo em **Fluxos de Automação**, na aba **Geral**, e deixe a **Mensagem de saudação** vazia (`setor-unico-com-fluxo-automatico.md`).
   - **Como a conversa de teste chega ao Setor, pelo que os artigos sustentam:** uma Conexão apontando **só** para esse Setor (menu **Conexões** › editar a Conexão › aba **Setores & Tempos** › **Setores**). O artigo manda testar "mandando uma mensagem pela Conexão". Se a empresa tem uma conexão que não atende clientes, use-a. Se só tem a de produção, apontar a conexão já é pôr o robô no ar: anote o que está no campo **Setores**, faça a troca num horário de pouco movimento, teste na hora com o seu número e, se algo falhar, volte o campo ao que era.
   - **O número de teste precisa começar um atendimento novo.** Segundo `gatilho-via-conexao.md`, é ao retomar uma conversa encerrada que o atendimento vai para o Setor da Conexão e dispara o fluxo. Se o seu número tem atendimento aberto, encerre antes. Com **Retornar ao mesmo atendente** ligado no Setor em que ele foi encerrado, a resposta dentro de **Minutos para o retorno** (vazio vale 30 minutos, a partir da WS-30.165.0: `atualizacoes-2026-11-22.md`) volta para quem atendia (ou, com a pessoa offline ou em **Ausente**, vai para o Setor de transbordo ou fica na fila do próprio Setor), sem passar pelo fluxo (`aba-geral-em-setores-e-chatbot.md`): espere o prazo ou teste com outro número. Visto na tela em 25/11/2026, WS-30.215.0: a aba **Geral** do Setor tem **Retornar ao mesmo atendente** e **Criar grupo no chat interno com o mesmo nome**; com a primeira desligada, o campo **Minutos para o retorno** não aparece.
   - **Fluxo que a empresa inicia** (remarketing por tag, pós-venda, campanha): não aponte a Conexão para o Setor desse fluxo, porque todo cliente que abrisse um atendimento novo receberia a mensagem (`gatilho-via-conexao.md`). Teste pelo próprio gatilho, com o seu número: no remarketing, ponha a tag no seu atendimento com o **Quando?** no menor prazo, **A partir de 5 minutos** (`gatilho-via-remarketing-de-tag.md`).
   - **Outros caminhos documentados**, para quem tem apoio técnico: o **Gatilho via API** e os **Webhooks | Triggers** iniciam o fluxo de um Setor para um número (`gatilho-via-api.md`, `gatilho-via-webhooks-trigger.md`; a chamada é da `cmv-api`). Trigger que não inicia o fluxo: a partir da WS-30.289.0, o webhook do menu **Webhooks | Triggers** tem o campo **Autenticação** (**Nenhuma (só a URL)**, **Basic Auth**, **Header Auth** ou **JWT Auth**), e com autenticação a requisição sem a credencial certa volta 401 e não dispara o fluxo (`gatilho-via-webhooks-trigger.md`); a linha da última requisição diz se ela foi aceita ou recusada, e por quê; com o **DESATIVAR**, o webhook não dispara mais nenhum fluxo (`atualizacoes-2026-11-29.md`).
   - **A documentação não fecha:** testar transferindo um atendimento do próprio número para o Setor do robô. Um artigo diz que, quando a conversa chega ao Setor transferida por um atendente, o fluxo do Setor começa na próxima mensagem do cliente (`setor-unico-com-fluxo-automatico.md`). Já o artigo da transferência manda escolher um atendente (`transferir-ticket.md`), e com atendente o atendimento fica em **Atendendo** ou, com **Aguardando com dono: só ele vê?** e **Transferência para operador deixa no Aguardando (MEUS)?** ligadas, no **Aguardando (MEUS)** de quem recebe, até a pessoa aceitar; o fluxo atende no **Aguardando**, antes de uma pessoa assumir (`como-o-fluxo-roda.md`, `aguardando-x-atendendo.md`). Não proponha esse caminho como certo.
   - **Fluxo com Horário de Expediente:** um Setor recém-criado já vem com horário na aba **Horários** (em 22/11/2026: segunda a sexta das 08:00 às 18:00, sábado das 08:00 às 12:00, domingo fechado). Teste feito fora desse horário cai na saída **Fora do Horário** e nunca chega ao menu: avise isso a quem vai testar e, para ver os dois caminhos, mande ajustar o horário do dia no Setor de teste.
   - **O que percorrer:** cada opção, uma resposta inválida, ficar sem responder até o prazo, mandar mais uma mensagem depois da passagem para o Setor (armadilha 3) e mandar mais uma mensagem depois do **Encerrar**. Num teste de 22/11/2026, a mensagem enviada 9 minutos depois do Encerrar, sem o cliente ter mandado **SAIR** antes, não recomeçou o fluxo: o atendimento voltou para **Aguardando** sem resposta do robô. Depois do **SAIR**, a mensagem seguinte recomeçou. Se a mensagem do Encerrar promete que basta escrever de novo, confira esse caminho na conta do cliente.
   - **Como reconhecer, na conversa do painel, o que o robô mandou:** a partir da WS-30.214.0, os avisos que a plataforma manda sozinha (a nota cita, entre outros, o fluxo, a posição na fila e a despedida) aparecem como **Enviado automaticamente**, com a data e a hora; **Enviado externamente** fica só para o que saiu pelo celular da conexão ou por uma integração. Vale para as mensagens a partir da mudança: as de antes continuam como estavam (`atualizacoes-2026-11-25.md`). A partir da WS-30.361.0, nas conexões que também atendem pelo celular, as mensagens do fluxo aparecem como **Enviado automaticamente** (`atualizacoes-2026-12-04.md`). A partir da WS-30.383.0, cada **Condição** do tipo **Variável** deixa na conversa uma linha interna, que o cliente não vê, com a comparação, o caminho seguido e o valor lido, como *"Condição: %var% igual a "sim" → Verdadeiro (valor: "SIM")"*: é onde ver por que o fluxo foi por um lado (`atualizacoes-2026-12-05.md`).
7. **Ligar** (se o teste já não fez isso): o fluxo no Setor de entrada e a Conexão com **apenas** esse Setor, como no item 6. Outros pontos de entrada: o artigo do gatilho. **Para conferir onde o fluxo está ligado** (também quando ele "não dispara"): a partir da WS-30.236.0, o card do fluxo, no menu **FlowBuilder Nativo**, mostra abaixo do nome o selo **Setor:** com o nome do Setor e de cada Conexão que tem esse Setor (um selo para cada Setor, se o fluxo está em mais de um), *setor sem conexão* ou *Não está ligado a nenhum setor*, e **Buscar fluxos** acha o fluxo também pelo nome do Setor e da Conexão (`visao-geral-flowbuilder.md`, `atualizacoes-2026-11-27.md`). O card mostra ainda os selos **Boas-vindas da empresa** e **Quando nenhuma palavra-chave casa** no fluxo escolhido como **Fluxo de Boas-vindas** e como **Fluxo de Resposta Padrão** na tela **Fluxo Padrão** (`visao-geral-flowbuilder.md`). O artigo fala só disso: se tag, resposta rápida ou campanha aparecem no card, não documentado.
8. **Acompanhar:** no card do fluxo, **Ver erros deste fluxo** mostra onde ele tropeçou com clientes de verdade (`erros-do-fluxo.md`). A partir da WS-30.343.0, o ícone **Estatística das saídas**, na barra do editor, mostra por período (**Hoje**, **7 dias**, **30 dias**, **90 dias**) a porcentagem de quem seguiu por cada saída e, em cada bloco, quantos passaram e quantos pararam ali; num bloco do meio do caminho, muita gente parada aponta onde os contatos deixam de responder. Ligar e desligar não altera o fluxo; a contagem acompanha a ligação, e o **ZERAR**, que pede confirmação, apaga os quatro períodos: use depois de mudar o caminho (`como-usar-o-editor-de-fluxos.md`, `atualizacoes-2026-12-02.md`). Com as ferramentas do MCP na sessão, `suporte_diagnosticar_fluxo` recebe o `atendimentoId` ou o `fluxoId` e só lê: em que bloco o atendimento parou, o que o bloco espera, as falhas registradas e os problemas do desenho (`references/mcp-fluxos.md`; não testado).

Quando o fluxo novo substitui um que já atende, não mexa no antigo: importe o novo, teste, e só então troque o fluxo no campo **Fluxos de Automação** do Setor; para voltar atrás, escolha o antigo de novo. Quando a mudança for dentro de um fluxo que já atende, mande usar **Duplicar** antes (**Mais opções** do card) e lembre que **Versões** guarda os salvamentos anteriores (`visao-geral-flowbuilder.md`, `como-usar-o-editor-de-fluxos.md`).

## Armadilhas que a documentação registra

Confira o desenho contra cada uma. Os artigos entre parênteses ficam em `references/docs/recursos/`.

1. **Fluxo salvo não roda sozinho.** Precisa de ponto de entrada. Pela conexão são três amarrações: o fluxo, o fluxo escolhido no Setor, e a Conexão apontando para **um único** Setor; com dois ou mais, quem recebe o cliente é o menu de Setores (`setor-unico-com-fluxo-automatico.md`). **Rascunho** não é um estado que os artigos descrevam para o fluxo montado no editor ou importado. A palavra aparece nas **Automações rápidas**, que criam um fluxo e um Setor já ligados, sem responder enquanto a conexão não aponta para esse Setor (`automacoes-rapidas.md`), e na **Conexão com assistentes de IA** (MCP): nas notas de 23 e 25/11/2026, o assistente de IA conectado à empresa "monta um fluxo como rascunho, para você revisar e publicar" e cria a pesquisa de avaliação para usar no fluxo (`atualizacoes-2026-11-23.md`, `atualizacoes-2026-11-25.md`). As ferramentas desse assistente (`fluxo_criar_rascunho`, `fluxo_ajustar_rascunho`, `fluxo_publicar`, `fluxo_descartar_rascunho`, `fluxos_listar`), com os parâmetros lidos do servidor em 03/12/2026, estão em `references/mcp-fluxos.md`: o fluxo novo nasce inativo, o ajuste de um fluxo em uso fica no rascunho, e publicar pede confirmação (`o-que-o-assistente-faz-pelo-mcp.md`). Ou seja: rascunho e publicação existem para quem usa essa conexão. No editor, o aviso fica no topo: no fluxo criado pelo assistente, *"Este fluxo foi criado pelo assistente em [data e hora] e está inativo. Revise e salve; para valer, ligue-o a um setor."*; no fluxo em uso que ele ajustou, o aviso de que o fluxo em uso não mudou, com os botões **ABRIR O RASCUNHO** e **DESCARTAR**. Enquanto ninguém salva, o fluxo que atende os clientes continua o mesmo (`como-usar-o-editor-de-fluxos.md`). Como o rascunho aparece na lista de fluxos do painel: não documentado (pelo MCP, `fluxos_listar` diz se há rascunho esperando publicação).
2. **Boas-vindas em dobro.** A **Mensagem de saudação** do Setor de entrada soma com a primeira mensagem do fluxo. Deixe a do Setor vazia; com a Conexão apontando para um único Setor, **Mensagem de Saudação para setor único?** em **Não** também evita o envio (menu **Configurações** › **Opções** › **Automação**, seção **Bot e FlowBuilder**, que o artigo escreve "Bot e FlowBuilder Nativo": nome visto na tela em 25/11/2026, WS-30.215.0; `bot-e-flowbuilder-em-configuracoes.md`). No Setor de comentários do Instagram, ela ainda responde o comentário em público (`gatilho-via-comentario-do-instagram.md`).
3. **Robô que recomeça depois de passar a conversa.** O fluxo de um Setor começa quando chega mensagem do cliente com a conversa naquele Setor (`setor-unico-com-fluxo-automatico.md`), e o artigo da Oportunidade descreve um fluxo rodando de novo a cada mensagem enquanto o atendimento espera no Setor (`bloco-oportunidade.md`). Já o artigo do bloco Setor diz que ele deixa o atendimento esperando a equipe mesmo que o Setor tenha fluxo (`bloco-setor.md`). A documentação não fecha o caso. Por isso: use um Setor de entrada só para o robô e passe a conversa a Setores **sem** o selo **FlowBuilder** no card (o artigo escreve "FlowBuilder Nativo"; na tela, em 25/11/2026, WS-30.215.0, o selo é **FlowBuilder**; `visao-geral-setores-e-chatbot.md`). **No teste, observe:** depois da mensagem de passagem, mande mais uma mensagem. Se as boas-vindas ou o menu voltarem, o Setor de destino tem fluxo ligado (ou é o próprio Setor do robô): troque o destino por um Setor sem fluxo, ou tire o fluxo dele em **Fluxos de Automação**.
4. **Saída sem ligação para a conversa** (`como-o-fluxo-roda.md`). Os artigos dos blocos dizem quais: **Falso** da Condição (`bloco-condicao.md`), **Nenhuma condição atendida** do Switch (`bloco-switch-tags.md`), **Resposta inválida** e **Sem resposta** do Menu (`bloco-menu.md`), **Erro** do Asaas (`bloco-asaas.md`), **Não elegível** do Pixel META (`bloco-pixel-meta.md`), as duas do Randomizador (`bloco-randomizador.md`), **Não reservou** das Reservas (`reservas-agendar-no-fluxo.md`), **Não enviado** do Enviar e-mail (`bloco-enviar-e-mail.md`), **Janela expirada** do Intervalo com mais de 2 minutos (`bloco-intervalo.md`).
5. **Bloco que espera sem "Sem resposta" fica esperando.** Na Pergunta, depende também de **Mover de setor por inatividade**: ligado, o cliente parado entra na regra de inatividade da Conexão (`bloco-pergunta.md`). Preencha o campo no Menu, na Pergunta, nos Botões e na Avaliação, e ligue a saída (`como-o-fluxo-roda.md`).
6. **Variável longe da fonte perde o dado.** Ela vem logo depois da Pergunta, do Menu ou da Execução de Código JS; no meio, só um Intervalo (`bloco-variavel.md`). A partir da WS-30.361.0, o Menu também guarda a opção sozinho, no campo **Guardar a opção escolhida na variável (opcional)**: o número da opção, não o texto (`atualizacoes-2026-12-04.md`).
7. **`{{firstName}}` e `%nome%` não são a mesma coisa.** Chaves para dados do contato, porcentagens para variáveis do fluxo. Variável usada antes de ser guardada aparece escrita para o cliente (`bloco-variavel.md`).
8. **Voltar sem esperar interrompe o fluxo.** O caminho de volta tem de passar por um bloco que espera o cliente, como um Menu ou uma Pergunta; senão é ciclo sem espera (`bloco-pular-para.md`).
9. **Menu:** em texto, a plataforma numera sozinha; em lista e botões, opção com até 20 caracteres; em botões, no máximo 3 (`bloco-menu.md`).
10. **Condição de texto:** **Igual** compara a resposta inteira e o acento conta; lista com vírgula só no **Contém** (`bloco-condicao.md`). Para comparar uma variável guardada antes, a partir da WS-30.361.0 há o tipo **Variável**, que nos artigos ainda está só na nota e que o gerador grava pelo catálogo do servidor MCP de 06/12/2026 (`compara` `variavel`, em `references/descricao-compacta.md`): campos e cuidados em `references/blocos.md` (`atualizacoes-2026-12-04.md`).
11. **Setor, Trocar Fluxo e Tag são coisas diferentes.** Setor deixa a conversa esperando a equipe; Trocar Fluxo inicia o fluxo de outro Setor; Tag só marca (`bloco-setor.md`, `bloco-trocar-fluxo.md`, `bloco-tags.md`).
12. **Fluxo iniciado pela empresa:** em remarketing, campanha e resposta rápida, alguns blocos só funcionam no **Aguardando**, e o remarketing pode atropelar uma conversa com atendente. Fluxo de resposta rápida termina em **Encerrar Mensagem Rápida** (`gatilho-via-remarketing-de-tag.md`, `gatilho-via-campanha.md`, `gatilho-via-resposta-rapida.md`).
13. **Horário de Expediente depende de configuração da empresa.** Ligar o **Gerenciamento Por Setor** faz todos os Setores seguirem o horário que já está na aba de cada um (`aba-horarios-em-setores-e-chatbot.md`).
14. **Salvar não muda a conversa em andamento.** Quem já entrou segue na versão anterior até o atendimento encerrar (`como-o-fluxo-roda.md`). **Restaurar** uma versão grava na hora (`como-usar-o-editor-de-fluxos.md`).
15. **Fluxo que para de responder a um contato, ou responde cada pedaço de frase.** Em **Configurações** › **Opções** › **Automação**, seção **Bot e FlowBuilder** (no artigo, "Bot e FlowBuilder Nativo"): com **Limitar as mensagens que o fluxo responde ao mesmo contato?** em **Sim**, quem passa do limite fica sem resposta do fluxo pelo tempo escolhido, em **Aguardando** para a equipe (o cadastro do contato tem **Retomar o robô agora**); **Concatenação no Flowbuilder?** (no artigo, "Concatenação no FlowBuilder Nativo?") junta as mensagens que o cliente manda em sequência antes de o fluxo responder (`bot-e-flowbuilder-em-configuracoes.md`; os dois nomes de tela vistos em 25/11/2026, WS-30.215.0). Um Intervalo também para o fluxo se o atendimento for aceito, transferido para um atendente ou encerrado durante a espera (`bloco-intervalo.md`). Robô mudo para um número só: a partir da WS-30.383.0, a mensagem de um número posto na **Blacklist** (menu **Blacklist**) não abre atendimento, e nada é enviado a ele (`atualizacoes-2026-12-05.md`); a nota não fala em fluxo. Mande conferir essa lista; a tela é da `cmv-ajuda`.
16. **Bloco que não aparece no editor pode ser opção do plano.** **FLOW** libera o FlowBuilder Nativo, e alguns blocos dependem de outra opção: **CRM**, **Automação Instagram**, **Botões**, **GPT Assistant**, **Typebot / Flowise** ou **WPW** (qual bloco pede qual: `references/blocos.md`). Quem marca é quem fornece a plataforma; a quem dizer o quê está em "Como consultar a documentação" (`references/docs/revendedor/recursos/como-habilitar-flowbuilder.md`).
17. **Automações do Instagram é outra tela, não o gatilho por comentário, e também inicia fluxo.** A tela **Automações do Instagram** responde sozinha a partir de um modelo pronto (**Comentário no post**, **Palavra no Direct** ou **Resposta ao story**), em três passos (**Quando**, **Faça**, **Ajustes**). Ela sorteia entre várias respostas públicas, manda Direct com botão e imagem, exige que a pessoa siga a conta e abre o atendimento no Setor, com tags; é salva ligada ou desligada; fica no menu do administrador e do supervisor e no botão **AUTOMAÇÕES** da tela **Posts do Instagram** (`automacoes-do-instagram.md`). Sem conta do Instagram conectada, a tela manda conectar em **Conexões** (visto na tela em 25/11/2026, WS-30.215.0).
    - **Como ela inicia um fluxo** (`automacoes-do-instagram.md`; chegou na WS-30.225.0: `atualizacoes-2026-11-26.md`): no passo **Faça** dos três modelos, a opção **Executar fluxo do FlowBuilder**; ligada, escolhe-se o **Fluxo** e, se quiser, **Permitir que o mesmo contato acione o fluxo de novo**. No Direct e no story, o fluxo começa no atendimento do Direct, logo depois da resposta automática. No comentário, o Instagram só permite a resposta privada: o fluxo começa quando a pessoa responde o Direct, em até 7 dias, e por isso pede **Enviar um Direct** ligado; sem ele, a tela avisa *"No comentário, o fluxo começa quando a pessoa responde o Direct: ligue o Direct também."*
    - **Variáveis que chegam ao fluxo:** `%instagram_palavra%` traz a palavra-chave; `%instagram_usuario%`, o @ de quem interagiu, sem o "@"; `%instagram_post_id%`, o número do post; `%instagram_texto%`, o texto que a pessoa escreveu; `%instagram_gatilho%`, de onde veio, como `comentario` no comentário. O valor de `%instagram_gatilho%` no Direct e no story o artigo não dá: mande testar antes de pôr numa Condição.
    - **Respostas rápidas no Direct** (`automacoes-do-instagram.md`; chegaram na WS-30.289.0: `atualizacoes-2026-11-29.md`): com **Enviar um Direct** ligado, o **Tipo de botão** tem **Link (abre um site)**, com até 3 botões, ou **Respostas rápidas**, com até 13. Cada resposta rápida tem **Responder com (opcional)**, **Iniciar o fluxo**, **Enviar para o setor** e **Etiquetas**, e o toque chega ao fluxo como `%instagram_resposta_payload%` e `%instagram_resposta_titulo%`, para uma Condição levar cada resposta a um caminho; quem escreve o texto do botão em vez de tocar também conta. No comentário, a resposta privada leva o botão de link, mas não as respostas rápidas: vai o **Convite na resposta privada**, e as opções aparecem quando a pessoa responde o Direct.
    - O artigo do gatilho por comentário diz que esse caminho existe "quando o menu **Automações do Instagram** faz parte do seu plano" (`gatilho-via-comentario-do-instagram.md`). Não documentado: o nome da opção do plano que libera esse menu, se **Responder Comentário** e **É Seguidor?** funcionam no fluxo iniciado pela tela, e o que acontece quando ela e o gatilho por comentário servem para o mesmo comentário.
    - Continua sendo outra coisa o que esta skill já montava: o Setor de comentários com palavra-chave e o fluxo com **Responder Comentário** e **É Seguidor?** (`gatilho-via-comentario-do-instagram.md`), ou as **Automações rápidas** do menu **FlowBuilder Nativo** (`automacoes-rapidas.md`); e **Automação Instagram** é o nome da opção do plano. Se a pessoa falar em "Automações do Instagram", pergunte qual das telas é antes de responder.

## Exemplos de pedido e entrega

**"Quero um robô no WhatsApp por QR Code que pergunte se é compra ou suporte e mande pro setor certo. Me manda o arquivo pronto."**
Um ponto de decisão só: entregue direto, sem rodada de perguntas, com os padrões declarados. Descrição compacta igual à de `assets/descricao-exemplo.json`: Início → Conteúdo → Menu em Lista (as opções, mais "Falar com atendente"; resposta inválida; sem resposta em 30 minutos) → em cada ramo, aviso, Msg Interna e Setor com marcador; sem Tag. Rode o gerador e responda com o molde do passo 5, incluindo o aviso de que a documentação não diz como a lista chega na conexão por QR Code e o plano B de trocar para Menu em Texto.

**"Meu fluxo para de responder depois que o cliente escolhe a opção 2."**
Não gere fluxo novo. Entregue o diagnóstico em passos: abrir o fluxo, **Verificar**, olhar a lista **Sem conexão de saída (o fluxo para neste bloco)**; conferir o bloco ligado à opção 2 e as saídas dele; **Ver erros deste fluxo** com o nível **Parou o fluxo**. Cite *Verificar e Resumo do Fluxo* e *Erros do Fluxo*. Com o arquivo de **Exportar Fluxo** em mãos, a ordem é: (1) rode `scripts/validar_fluxo.py` nele, sempre; (2) aponte o bloco pelo nome e pelo começo do texto, sem ID nem nome interno de saída; (3) mande corrigir no fluxo que já está no painel (ícone de ferramenta do card, ligar a saída solta, **Verificar**, **SALVAR FLUXO**), e não reimportar: arquivo importado entra como *Fluxo Importado* novo, que não roda enquanto não for ligado a um ponto de entrada, e a correção cairia na cópia; (4) feche com a Fonte, título e link. O resultado do validador é para você: na resposta, diga o que o arquivo mostra ("a opção 2 do Menu está sem ligação"), sem citar validador, script nem "REPROVADO", e não ofereça um arquivo corrigido para importar.

**"Preciso mandar mensagem um dia depois pra quem pediu orçamento e não fechou. Uso a API Oficial."**
Dois pontos de decisão e um gatilho que não é a conexão: confirme o desenho antes. Entregue o roteiro: a tag e a aba **Remarketing** dela (fluxo, prazo, Setor do atendimento reaberto); Menu com **Sem resposta**; Remover Tag; passagem ao Setor. Avise que o remarketing pode disparar no meio de uma conversa com atendente. Sobre a primeira mensagem, diga o que é dedução: o artigo do Template afirma que ele é o único jeito de o fluxo falar com quem não escreveu nas últimas 24 horas (`references/docs/recursos/bloco-template.md`), o artigo do remarketing não trata do assunto, então o provável é começar por um bloco **Template**, cobrado pela Meta a cada envio; mande testar. Se a pessoa só quer a mensagem, sem menu nem passagem, há um caminho sem fluxo desde a WS-30.225.0: na aba **Remarketing** da tag, o campo **O que enviar** tem **Um fluxo de automação** ou **Um template aprovado (API Oficial)**, e o template sai pela conexão WhatsApp Oficial também fora da janela de 24 horas (`references/docs/recursos/remarketing-em-tags.md`; o artigo do gatilho ainda não traz o campo). O texto do template é da `cmv-mensagens`.

## Como consultar a documentação

- Ache o artigo pelo índice (`references/docs/INDICE.md`) ou por busca: `grep -il 'sem resposta' references/docs/recursos/*.md`. Sem terminal, leia o índice e abra o artigo pelo nome.
- Leia só o artigo de que precisa, e responda com base nele. As imagens e os vídeos não foram transcritos: não deduza o que só aparece neles.
- Ao afirmar algo sobre o produto, cite o artigo pelo título e pelo link da linha **Fonte** (está no cabeçalho do artigo e no índice). O nome do arquivo (`bloco-menu.md`) não vai na resposta, porque a pessoa não tem esses arquivos; o link de cada artigo é `https://clihelper.chatmasterveloz.com/docs/` seguido do nome do arquivo sem `.md`.
- Não leve para um canal o que o artigo afirma sobre outro, nem para um bloco o que o artigo afirma sobre outro bloco.
- Separe na resposta o que é do artigo, o que é dedução e o que é recomendação desta skill. Se a documentação não cobre o que a pessoa perguntou, diga isso com clareza; não cite preço. O que esta skill sabe do arquivo .json vem de observação, e o que sabe das ferramentas e do catálogo do MCP vem do servidor em 03/12/2026: apresente cada um assim.
- **Opção do plano: dois públicos.** O nome da opção pode ser citado, sempre o literal; preço continua fora. O padrão é quem pede ser cliente, administrador de uma empresa, que não tem a tela **Configurações** › **Planos**: diga o nome da opção que o bloco pede e que quem liga é quem fornece a plataforma (o suporte). Revendedor (Super Admin, dono da instância) é quem diz que é, ou fala em "meus clientes", "liberar para a empresa", plano ou instância: para ele, aponte FlowBuilder Nativo (`references/docs/revendedor/recursos/como-habilitar-flowbuilder.md`) e cite o título e o link da linha **Fonte**, que é do site do revendedor: `https://revendedor.chatmasterveloz.com/docs/` seguido do nome do arquivo sem `.md`.
