# Rascunho pelo MCP: criar o fluxo direto na empresa

O terceiro jeito de entregar um fluxo. Em vez de roteiro ou arquivo .json, o fluxo é criado na conta da pessoa pelas ferramentas `fluxo_*` do servidor MCP da plataforma, inativo, validado e simulado, para ela revisar no editor.

> **Origem.** Nomes, parâmetros e catálogo de blocos: do servidor MCP, visto em 03/12/2026 (`atendimento-mcp` 1.0.0, acesso de operador com **Pode agir**). O que está marcado "teste de 02/12/2026" foi executado nesse dia, pelo mesmo tipo de acesso. A versão WS do painel nesses dias não foi anotada. **A lista de ferramentas e de blocos muda com o perfil, com o plano e com a versão:** a fonte viva é o `tools/list` e o `fluxo_catalogo_blocos` do acesso da pessoa. Em caso de diferença, vale o que o servidor dela devolver.

## Sumário

1. [Quando usar e o que precisa](#1-quando-usar-e-o-que-precisa)
2. [Passo a passo](#2-passo-a-passo)
3. [Formato do desenho](#3-formato-do-desenho)
4. [Ferramentas e parâmetros](#4-ferramentas-e-parâmetros)
5. [Tipos de bloco, saídas e fim de fluxo](#5-tipos-de-bloco-saídas-e-fim-de-fluxo)
6. [Armadilhas que o catálogo revela](#6-armadilhas-que-o-catálogo-revela)
7. [O que foi e o que não foi testado](#7-o-que-foi-e-o-que-não-foi-testado)
8. [Cuidados](#8-cuidados)

## 1. Quando usar e o que precisa

- **Quando:** as ferramentas `fluxo_criar_rascunho`, `fluxo_validar` e `fluxo_simular` aparecem na sessão e a pessoa quer o fluxo criado na conta dela. Sem elas, ou se ela prefere montar ou importar, valem o roteiro e o .json do `SKILL.md`.
- **Acesso:** montar e desativar fluxos é ferramenta só do acesso do **administrador**, e o acesso que só lê não recebe as ferramentas de ação (Permissões MCP, `references/docs/recursos/permissoes-mcp-assistentes-de-ia.md`); criar ou ajustar é ação: pede o acesso que **pode agir** (O que o Assistente Faz pelo MCP, `references/docs/recursos/o-que-o-assistente-faz-pelo-mcp.md`). Quais ferramentas `fluxo_*` o acesso que só lê enxerga não foi conferido.
- **Plano:** a opção **MCP (assistentes de IA)** (`references/docs/revendedor/recursos/configuracoes-planos.md`). Conectar o assistente, tokens e limites: skill `cmv-api`.
- **Atalho pronto:** o artigo cita o roteiro `criar_fluxo` do próprio servidor ("um fluxo novo do FlowBuilder Nativo, criado como rascunho, validado e simulado antes de publicar"), que só aparece no acesso que tem as ferramentas. O texto dele não foi lido.
- O desenho do pedido (perguntas, padrões, armadilhas, confirmação antes de gerar) é o mesmo dos passos 1 e 2 do `SKILL.md`. Muda só a entrega.

## 2. Passo a passo

1. **Catálogo.** `fluxo_catalogo_blocos` sem `tipo` lista os blocos; com `tipo`, dá os campos de `data` (obrigatório, valores, a que cadastro aponta), as saídas, um `exemploDeData` e as `observacoes`. Chame com `tipo` para **cada** bloco que vai usar: não escreva `data` de memória nem a partir de `references/formato-json.md`.
2. **Ids reais.** `listar_cadastros` com `tipo` em `setores`, `atendentes`, `tags`, `funis`, `ofertas` ou `conexoes`. Id nunca é adivinhado (instrução do servidor). Aqui não há marcador `TROCAR:`: o catálogo avisa que um Setor com `sec` vazio "não transfere para setor nenhum". Se o Setor ou a tag não existe, pergunte antes de criar. A pesquisa do bloco Avaliação do Atendimento sai de `avaliacao_criar`, que devolve o id.
3. **Criar.** `fluxo_criar_rascunho` com `nome` e `fluxo` (seção 3). A resposta traz `fluxoId`, `ativo: false`, `editor` (o caminho `/flowbuilder/<id>`) e a `validacao` (teste de 02/12/2026).
4. **Ler a validação:** `valido`, `erros`, `avisos`, `faltando` e o `resumo` (`blocos`, `ligacoes`, `alcancaveis`, `tipos`). Corrija com `fluxo_ajustar_rascunho` e repita até não haver erro; explique à pessoa cada aviso que ficar.
5. **Simular cada caminho** com `fluxo_simular`, uma chamada por caminho: cada opção do menu (`respostas: ["2"]`), uma **resposta inválida**, e a saída **Sem resposta** forçada por `escolhas: { "<id do bloco>": "semResposta" }`. Em Condição, Randomizador e Horário de Expediente, `escolhas` diz a saída (`"a"` ou `"b"`). Confira em cada resposta os `passos`, `terminou` (`fim` ou `aguardando_resposta`) e `paradoEm`: caminho que devia acabar e parou aguardando é ponta solta.
6. **Entregar para revisão.** Diga o nome do fluxo, o caminho do editor que a ferramenta devolveu, o diagrama, o que cada simulação mostrou e os padrões usados. Avise que o fluxo está **inativo** e que o editor mostra no topo o aviso do fluxo criado pelo assistente, para revisar e salvar (`references/docs/recursos/como-usar-o-editor-de-fluxos.md`). A simulação confere o desenho, não o canal: a conversa de teste do passo 6 do `SKILL.md` continua valendo.
7. **Publicar só com o sim.** Sem pedido da pessoa, pare no passo 6. Com pedido: `fluxo_publicar` sem `confirmacao` não aplica nada e devolve o resumo e um código; mostre o resumo, espere o sim e só então repita com os mesmos argumentos e o código. Segundo o artigo, o código vale 10 minutos e só para aquele pedido. Publicar ativa o fluxo, mas falta ligá-lo (passo 7 do `SKILL.md`): a descrição de `fluxo_criar_rascunho` no servidor (vista em 06/12/2026) diz que o fluxo criado "aparece no FlowBuilder para a pessoa revisar e nada o dispara até ser ligado a um setor". Se o fluxo "inativo" criado pelo assistente é o mesmo estado do **Desativado** do card, que aparece com *(inativo)* em **Fluxos de Automação** do Setor e não pode ser escolhido (`references/docs/recursos/aba-geral-em-setores-e-chatbot.md`), os artigos não dizem: se o Setor não deixar escolher o fluxo, ele precisa ser ativado (**Ativar**, no menu ⋮ do card, ou publicado).

## 3. Formato do desenho

```json
{
  "nodes": [
    { "id": "1", "type": "start", "data": { "label": "Início" } },
    { "id": "2", "type": "menu", "data": { "message": "Como podemos ajudar?", "menuType": "list", "listButtonText": "Ver opções",
        "arrayOption": [ { "number": 1, "value": "Comprar" }, { "number": 2, "value": "Suporte" } ],
        "enableElse": true, "semResposta": { "minutos": 30 } } },
    { "id": "3", "type": "queue", "data": { "sec": 1, "secName": "Comercial" } },
    { "id": "4", "type": "close", "data": { "message": "Obrigado pelo contato!" } },
    { "id": "5", "type": "singleBlock", "data": { "seq": ["message1"],
        "elements": [ { "type": "message", "number": "message1", "value": "Não entendi. Toque em uma das opções." } ] } }
  ],
  "connections": [
    { "source": "1", "target": "2", "sourceHandle": "a" },
    { "source": "2", "target": "3", "sourceHandle": "a1" },
    { "source": "2", "target": "3", "sourceHandle": "a2" },
    { "source": "2", "target": "5", "sourceHandle": "else" },
    { "source": "5", "target": "2", "sourceHandle": "a" },
    { "source": "2", "target": "4", "sourceHandle": "semResposta" }
  ]
}
```

Exemplo de forma, montado com os campos do catálogo; não foi enviado ao servidor.

- `nodes`: cada bloco com `id`, `type` e `data`; `position` é opcional (sem ela, o bloco ganha uma). O início é `type` `start` com `id` `"1"`, um só por fluxo. Os demais `id` são textos únicos no fluxo (os exemplos do catálogo usam `"2"` e `"r1"`).
- `connections`: `source`, `target` e `sourceHandle`, a saída de onde a ligação parte (seção 5). No teste de 02/12/2026, a ligação do `start` enviada sem `sourceHandle` foi gravada com `"a"`; em bloco com mais de uma saída, escreva sempre.
- `sec: 1` e `"Comercial"` são do exemplo do catálogo: use os ids de `listar_cadastros`.
- **Não é o arquivo .json desta skill.** O arquivo exportado tem `width`, `height`, `style` e ligações com `id` e `type` (`references/formato-json.md`); o esquema do MCP pede só o que está acima. Os dois coincidem em boa parte dos tipos, mas há diferenças (o catálogo dá como número o `sec` do Intervalo e o `value` do item de intervalo do Conteúdo, que no arquivo exportado são texto). Mandar o arquivo do `gerar_fluxo.py` como `fluxo` não foi testado, nem importar pela tela um desenho escrito pelo catálogo.

## 4. Ferramentas e parâmetros

Dos esquemas carregados em 03/12/2026. `fluxoId` vem de `fluxos_listar` ou da resposta da criação. `qual` é `rascunho` (padrão, quando existe) ou `publicado` (o que roda hoje).

| Ferramenta | Parâmetros | O que faz, nas palavras do servidor |
|---|---|---|
| `fluxo_catalogo_blocos` | `tipo` (opcional) | lista os blocos; com `tipo`, campos, saídas e exemplo |
| `fluxos_listar` | `busca` (opcional, parte do nome) | nome, ativo, categoria, blocos, se há rascunho esperando publicação e onde está ligado (setor, boas-vindas, campanha) |
| `fluxo_ler` | `fluxoId`, `qual` | o desenho completo, com chaves e senhas mascaradas, e a validação resumida |
| `fluxo_criar_rascunho` | `nome` (até 120 caracteres), `fluxo`, `categoriaId` (opcional) | cria um fluxo novo, inativo, e devolve a validação |
| `fluxo_ajustar_rascunho` | `fluxoId`; `operacoes` (preferível) ou o `fluxo` inteiro; `nome` (opcional) | muda o rascunho (cria um a partir do publicado, se não houver); o fluxo em uso não muda; campo mascarado (••••••) mantém o valor gravado |
| `fluxo_validar` | `fluxoId` e `qual`, ou um `fluxo` solto | confere início, ligações, blocos nunca alcançados, caminhos que terminam sem querer, campos obrigatórios e se setores, tags, conexões, usuários e fluxos apontados existem |
| `fluxo_simular` | `fluxoId` e `qual`, ou um `fluxo` solto; `respostas` (até 50 textos, em ordem); `escolhas` (`{ "<id do bloco>": "<sourceHandle>" }`) | percorre o fluxo como um contato, sem mandar nada a ninguém |
| `fluxo_publicar` | `fluxoId`, `confirmacao` | põe o rascunho no lugar do fluxo em uso, guarda a versão de antes e ativa; recusa se a validação tem erro; pede confirmação. Pelo artigo, sem rascunho, reativa o fluxo desativado com o desenho de agora |
| `fluxo_descartar_rascunho` | `fluxoId` | apaga o rascunho de um fluxo publicado; o que nasceu como rascunho continua no FlowBuilder, inativo |
| `fluxo_duplicar` | `fluxoId`, `nome`, `empresaId` (só o operador da plataforma) | copia o publicado como fluxo novo e inativo; para outra empresa, a validação diz que setores, tags e usuários não existem lá |
| `fluxo_listar_versoes` | `fluxoId` | número, rótulo, quem, quando, quantos blocos |
| `fluxo_restaurar_versao` | `fluxoId`, `versaoId`, `confirmacao` | volta o fluxo em uso a uma versão guardada (a de agora vira versão nova antes); pede confirmação |
| `fluxo_enviar_midia` | `url` (link público, sem redirecionar) ou `base64` com `nome` | sobe imagem, áudio, vídeo ou documento de até 16 MB; devolve `value` e o `elemento` pronto para o `data.elements` do Conteúdo (acrescente o `number` em `data.seq`) |
| `suporte_diagnosticar_fluxo` | `atendimentoId` ou `fluxoId` (`empresaId` só para o operador) | só lê: em que bloco o atendimento parou, o que o bloco espera, as falhas registradas e os problemas do desenho |
| `listar_cadastros` | `tipo`: `setores`, `atendentes`, `tags`, `funis`, `ofertas`, `conexoes` | os ids e nomes de que os blocos precisam |
| `avaliacao_criar` | `nome`, `pergunta`, `opcoes` (2 a 10, cada uma com `texto` e `nota`), `comoLista` | cria a pesquisa e devolve o id para o bloco Avaliação do Atendimento |

**Ferramentas do artigo que não apareceram no acesso consultado em 13/12/2026** (lista de ferramentas da sessão, acesso de operador com **Pode agir**): o artigo diz que o assistente do administrador desativa um fluxo, com confirmação e o mesmo efeito do **Desativar** do **FlowBuilder Nativo** (o fluxo para de rodar e continua ligado aos lugares em que está, como um Setor), e que o resumo avisa *"O Setor atende como Sem fluxo até você ativá-lo. Ninguém novo entra no fluxo; quem já está no meio dele termina o caminho. As ligações, o desenho e as versões ficam: ao ativar, ele volta a rodar nos mesmos lugares."*; que o fluxo desativado pelo assistente volta também pelo **Ativar** do card, e o desativado no **FlowBuilder Nativo** volta quando o assistente o publica; e que cria e edita um Setor já com as palavras-chave e o fluxo dele, o que vale na hora, sem confirmação, e só com fluxo ativo (`references/docs/recursos/o-que-o-assistente-faz-pelo-mcp.md`). Nesse acesso, nenhuma ferramenta desativa fluxo, e `setor_criar` e `setor_editar` não têm campo de fluxo. A reativação chegou na WS-30.440.0 (`references/docs/recursos/atualizacoes-2026-12-09.md`), e, pela nota de 12/12/2026 (WS-30.488.0), o assistente desativa e reativa sem tirar o fluxo do Setor (`references/docs/recursos/atualizacoes-2026-12-12.md`). O nome dessas ferramentas não foi visto: confira no `tools/list` do acesso da pessoa.

Operações de `fluxo_ajustar_rascunho`, em ordem: `{op:"adicionar_bloco", bloco:{id?, type, data}}`, `{op:"alterar_bloco", id, data, substituir?}` (sem `substituir`, mistura no `data` atual), `{op:"remover_bloco", id}`, `{op:"ligar", de, para, saida?}`, `{op:"desligar", de, para?, saida?}`.

## 5. Tipos de bloco, saídas e fim de fluxo

Do catálogo de 03/12/2026: 49 tipos; no de 13/12/2026 (mesmo tipo de acesso), 51, com `agenteIa` e `blacklist`. O `data` de cada um não está aqui: consulte `fluxo_catalogo_blocos` com o `tipo`. "Termina" é o `terminal` do catálogo: o motor encerra o fluxo no bloco. `semResposta` só existe com `data.semResposta: { minutos }` (1 a 10080) e uma ligação saindo por ela.

| `type` | Bloco | Saídas (`sourceHandle`) | Termina |
|---|---|---|---|
| `start` | Início | `a` | não |
| `singleBlock` | Conteúdo | `a` | não |
| `sticker` | Enviar Figurinha | `a` | não |
| `contact` | Contato | uma, sem id (`handle` nulo) | não |
| `location` | Enviar Localização | uma, sem id (`handle` nulo) | não |
| `externalChatLink` | Link do Chat Externo | `a` | não |
| `template` | Template | `a` | não |
| `carousel` | Carrossel de Produtos | `a` | não |
| `webview` | Webview | `a` | não |
| `commentReply` | Responder Comentário | `a` | não |
| `button` | Botões | `a`; `semResposta` | não |
| `menu` | Menu | `a1`, `a2`… (`a` + `number` da opção); `else` (com `enableElse: true`); `semResposta` | não |
| `question` | Pergunta | `a`; `semResposta` | não |
| `avaliacao` | Avaliação do Atendimento | `a`; `semResposta` | não |
| `condition` | Condição | `a` Verdadeiro; `b` Falso | não |
| `switch` | Switch (tags) | `regra-<id da regra>`; `fallback` | não |
| `randomizer` | Randomizador | `a`; `b` | não |
| `interval` | Intervalo | `a`; `janelaExpirada` | não |
| `jump` | Pular para | nenhuma (o destino vai em `data.targetId`) | não marcado |
| `variable` | Variável | `a` | não |
| `isFollower` | É Seguidor? | `a` Segue; `b` Não segue | não |
| `away` | Horário de Expediente | `a` Dentro; `b` Fora | não |
| `internal` | Msg Interna | `a` | não |
| `tag` | Tag | `a` | não |
| `removetag` | Remover Tag | `a` | não |
| `queue` | Setor | nenhuma | sim |
| `user` | Operador | nenhuma | sim |
| `rodizio` | Rodízio | nenhuma | sim |
| `retornaAtendimento` | Retornar último atendimento | `a`, só para quem não tem atendimento anterior | sim |
| `newflow` | Trocar Fluxo | nenhuma | sim |
| `newgpt` | GPT Assistant (OpenAI) | `semResposta` | sim |
| `newtypebot` | Typebot | `semResposta` | sim |
| `wbh` | Execução de Código JS | `a` | não |
| `httpRequest` | HTTP Request | `a` Sucesso (status 2xx/3xx); `b` Erro (4xx/5xx ou falha de rede) | não |
| `email` | Enviar e-mail | `a` Enviado; `b` Não enviado | não |
| `blacklist` | Blacklist (visto em 13/12/2026) | `a` Adicionado ou removido; `b` Já estava ou não estava; `c` Erro | não |
| `pixel` | Pixel META | `a`; `b` Não elegível, só no formato `mensagens` | não |
| `asaas` | Asaas | `a` Sucesso e `b` Erro "no desenho" (seção 6) | não |
| `ixc` | IXC | `a` Sucesso; `b` Erro | não |
| `oportunidade` | Oportunidade | `a` | não |
| `pdv` | PDV (pedido no fluxo) | `a` Pedido confirmado; `b` Desistiu; `semResposta` | não |
| `reservas` | Reservas (agendar no fluxo) | `a` Reservou; `b` Não reservou; `semResposta` | não |
| `close` | Encerrar | nenhuma | sim |
| `closeQuick` | Encerrar Mensagem Rápida | nenhuma | sim |
| `message`, `img`, `audio`, `video` | Mensagem, Imagem, Áudio, Vídeo (tipos antigos) | `a` | não |
| `doc`, `input` | Documento, Entrada de dados (só do motor) | uma, sem id | não |

- **Esperam a resposta** (`esperaResposta`): `menu`, `question`, `avaliacao`, `pdv`, `reservas`, `newgpt`, `newtypebot`, `agenteIa` (no catálogo relido em 16/12/2026, mesmo tipo de acesso); `button`, só com botão de resposta rápida; `wbh`, só com `condition` 1 (MENU).
- **Sem artigo na cópia desta skill:** `ixc` ("Integração com o IXC Provedor: 2ª via de boleto/PIX ou religue").
- **Fora do catálogo de 03/12/2026:** o bloco **Agente de IA** (`references/docs/recursos/bloco-agente-de-ia.md`). No catálogo do servidor MCP visto em 07/12/2026 (`atendimento-mcp` 1.0.0, acesso de operador com **Pode agir**), aparece como `agenteIa`, categoria atendimento. Campos de `data`: `nome` (o nome da etapa), `prompt` (o mini prompt, o único obrigatório), `primeiraMensagem`, `categorias` (até 8, `[{ id, nome, descricao }]`), `mensagemDeSaida`, `variaveis` (até 10, `[{ nome, descricao }]`), `limiteDeMensagens` ("padrão 10, máximo 50") e `semResposta` (`{ minutos }`, 1 a 10080). Saídas: `sucesso` (Concluído), `falha` (Não concluído: "a IA desistiu, passou do limite de mensagens ou não respondeu"), `cat_<id>` (uma por categoria) e `semResposta`. "Saída escolhida sem conexão: o fluxo termina ali." O catálogo, relido em 13/12/2026, ainda diz que as `variaveis` "ao concluir, viram variáveis do fluxo"; o artigo do bloco diz que chegam também pela **Não concluído** e pelas categorias, e a janela do bloco (vista na tela em 06/12/2026, versão WS-30.388.0), por qualquer saída. A opção **Dividir a resposta em várias mensagens**, que o artigo do bloco e a nota de 12/12/2026 trazem (`references/docs/recursos/atualizacoes-2026-12-12.md`), não tem campo no catálogo de 13/12/2026 nem no relido em 16/12/2026. Nada disso foi testado: consulte `fluxo_catalogo_blocos` com esse `tipo` no acesso da pessoa e não escreva o `data` de memória.
- **Vistos em 06/12/2026 (`atendimento-mcp` 1.0.0, acesso de operador com **Pode agir**):** o tipo **Variável** da Condição é a `key` 13 com o objeto `variavel { nome, operador, valor }` (`operador`: `igual`, `diferente`, `contem` ou `naoContem`; grave `condition` 1, que o motor ignora), e o campo do Menu que guarda a opção é `variavelDaOpcao`. Os dois chegaram ao painel na nota de 04/12/2026 (`references/docs/recursos/atualizacoes-2026-12-04.md`). Confirme com `fluxo_catalogo_blocos` (`tipo` `condition` ou `menu`) no acesso da pessoa; o detalhe está em `references/formato-json.md`, seção 6. Teste de 06/12/2026: o `fluxo_validar` aceitou um desenho com os dois campos, mas aceitou também a `key` 13 sem o objeto `variavel` e um nome de variável com espaço, e o `fluxo_simular` não avalia a Condição por variável (segue a saída `a`; a outra, só com `escolhas`). Nenhum dos dois prova o formato: a prova é a conversa de teste, com a opção do fluxo **Registrar as decisões no atendimento** ligada, que desde a WS-30.390.0 vem desligada e é o que faz a Condição deixar na conversa a linha interna da decisão (`references/docs/recursos/bloco-condicao.md`, `references/docs/recursos/atualizacoes-2026-12-06.md`). Ela fica no painel, na janela **Editar Fluxo**; nenhum parâmetro das ferramentas `fluxo_*` vistas em 13/12/2026 a liga. As `observacoes` do catálogo de 13/12/2026 ainda dizem "O resultado vira nota interna no atendimento", sem a opção: vale o artigo.
- **Visto em 13/12/2026 (acesso de operador com **Pode agir**):** o bloco **Blacklist** (`references/docs/recursos/bloco-blacklist.md`) é o `type` `blacklist`, com `data` `{ acao: "adicionar"|"remover", tipo: "disparos"|"personalizado"|"total", itens: ["campanhas","remarketing","agendadas","automacoes"] (só no personalizado), motivo, observacoes, dias }`; sem `acao` e sem `tipo`, o catálogo dá `adicionar` e `disparos`. Saídas `a`, `b` e `c`, como na tabela; "Saída escolhida sem conexão: o fluxo termina ali (a mudança na lista vale)". A Condição **Contato está na blacklist?** é a `key` 14 com o objeto `blacklist { tipo: qualquer|total|disparos|personalizado }` ("Grupo é sempre Falso. Grave condition 1"). Teste de 13/12/2026: o `fluxo_validar`, com o `fluxo` solto, aceitou um desenho com os dois (0 erros) e avisou da saída `c` sem ligação. Nada foi gravado nem conversado: confirme com `fluxo_catalogo_blocos` no acesso da pessoa.

## 6. Armadilhas que o catálogo revela

Frases entre aspas são das `observacoes` do servidor.

- **O que derruba um bloco.** Conteúdo: "um item de `seq` sem elemento correspondente derruba o bloco". Pergunta: "a saída "a" é obrigatória", sem ela "o bloco quebra". Condição, Randomizador e Horário de Expediente: "as duas saídas devem estar ligadas". Template sem `templateName` ou `language`, ou fora do WhatsApp da API oficial: "lança erro e o fluxo para". Carrossel fora de conexão `whatsapp_meta`: idem.
- **Saída que o motor nunca segue.** Em Setor, Operador, Trocar Fluxo, Encerrar, Encerrar Mensagem Rápida, GPT Assistant e Typebot, "o cartão tem a saída "a", mas o motor" não a segue: não ligue nada depois deles. No Pular para, o motor "ignora qualquer seta desenhada saindo dele".
- **Saída que não é escolhida como o desenho sugere.** Asaas: "o motor NÃO escolhe saída: segue a primeira conexão que sai do bloco, seja ela "a" ou "b"" (o artigo do bloco descreve Sucesso e Erro como caminhos distintos: divergência não resolvida; ligue as duas e mande testar o erro numa conversa de verdade). HTTP Request: status de erro sem a `b` ligada "segue pela "a""; falha de rede sem a `b`, "o fluxo termina". IXC: saída escolhida sem conexão segue a primeira ligação.
- **Saída escolhida sem ligação termina o fluxo:** Switch, É Seguidor?, Enviar e-mail, Pixel META no formato `mensagens`, PDV, Reservas.
- **`semResposta` e `janelaExpirada` são seguidas "só pelo job das esperas, nunca no caminho normal":** na simulação, só aparecem forçadas por `escolhas`. Teste de 07/12/2026: o `fluxo_validar` avisou "saída solta" na `janelaExpirada` de um Intervalo de 1 segundo, embora o artigo dê essa saída só ao bloco com mais de 2 minutos (`references/docs/recursos/bloco-intervalo.md`); no Intervalo curto, o aviso pode ser ignorado.
- **Bloco que parece esperar e não espera.** Botões "só espera a resposta quando há ao menos um botão de resposta rápida". Execução de Código JS só espera com `condition` 1; com 2 segue na hora; "tempo máximo de 2 s". Template e Webview seguem na hora.
- **Menu.** A saída é `a` + `number`: "renumerar as opções sem remapear as conexões quebra o fluxo". Até 24 opções. `menuType`: `""` ou `"text"`, `"list"`, `"buttons"`. Duas divergências com o artigo do Menu (`references/docs/recursos/bloco-menu.md`), não resolvidas: com `"buttons"` e mais de 3 opções, o catálogo diz que "vira lista", o artigo diz que o menu não chega ao cliente; sem `enableElse`, o catálogo diz que o motor responde "Opção inválida", o artigo diz que o menu é reenviado sem mensagem de erro (na simulação de 02/12/2026: "o bloco repete a pergunta"). Não prometa nenhum dos dois lados: ligue o `else` e fique em até 3 botões.
- **Campos que enganam.** Operador: `sec` é o operador e `secB` é o Setor. Trocar Fluxo: `sec` é o Setor de destino, não um id de fluxo; "setor sem fluxo vinculado: o atendimento só muda de setor". Condição de tag (`key` 2) compara pelo **nome** da tag; o Switch, pelos ids. Remover Tag: `sec` `"DEL"` remove todas. Horário de Expediente: `sec` vazio vale o Setor atual do atendimento.
- **Variável.** A descrição do campo no catálogo diz "depois, use {{nome}} nas mensagens"; o artigo do bloco diz que a variável do fluxo só é trocada entre porcentagens e que com chaves fica em branco (`references/docs/recursos/bloco-variavel.md`). Divergência não resolvida: escreva `%nome%`, como o artigo, e mande conferir na conversa de teste.
- **Tipos antigos.** `message`, `img`, `audio` e `video` estão "sem lugar na paleta": o editor atual usa o Conteúdo. `doc` e `input` existem "só no motor", e "um fluxo com este tipo não desenha o bloco". Em fluxo novo, use `singleBlock`.
- **Credenciais dentro do `data`** (código do `wbh`, autenticação do `httpRequest`, token do `asaas`, do `ixc` e do `pixel`): `fluxo_ler` devolve mascarado, e o ajuste mantém o valor gravado quando o campo volta mascarado. Não peça a credencial na conversa: deixe o campo para a pessoa preencher no editor.
- **Mídia.** `fluxo_enviar_midia` aceita até 16 MB; o artigo do Conteúdo avisa que mídia acima de 5 MB pode falhar no envio (`references/docs/recursos/bloco-conteudo.md`).

## 7. O que foi e o que não foi testado

- **Teste de 02/12/2026:** `fluxo_criar_rascunho` com 7 blocos (`start`, `singleBlock`, `menu` com 3 opções e `semResposta` de 30 minutos, três `queue`, um `close`); `fluxo_simular` com resposta válida (seguiu `a2` até o Setor e terminou), resposta que não é opção (parou aguardando), sem respostas (parou no menu) e `escolhas` forçando `semResposta` (chegou ao Encerrar), sempre com `simulacao: true` e `nadaFoiEnviado: true`; `fluxo_ler` e `fluxos_listar`.
- **Lido, não executado:** todos os outros tipos de bloco, `fluxo_ajustar_rascunho` (por operações ou inteiro), `fluxo_validar` isolado, `fluxo_publicar`, `fluxo_restaurar_versao`, `fluxo_duplicar`, `fluxo_descartar_rascunho`, `fluxo_listar_versoes`, `fluxo_enviar_midia`, `suporte_diagnosticar_fluxo`, `avaliacao_criar`. Apresente como "segundo o servidor", não como testado.
- **Não encontrado:** ferramenta que exclua um fluxo. O que for criado só sai pelo painel: não crie fluxo "para experimentar" na conta da pessoa; para ensaiar um desenho sem gravar, o esquema de `fluxo_validar` e de `fluxo_simular` aceita o `fluxo` solto (não testado).

## 8. Cuidados

- **O fluxo nasce inativo**, e mesmo publicado nada o dispara até ser ligado a um Setor ou a outro ponto de entrada.
- **Ligar o fluxo a um Setor não pede confirmação**, onde o acesso tem essa ferramenta: pelo artigo, vale na hora para quem chega pelo Setor, e o artigo manda pedir ao assistente que mostre a mudança antes (`references/docs/recursos/o-que-o-assistente-faz-pelo-mcp.md`). Trate como publicar: só com o sim da pessoa.
- **Fluxo em uso só se ajusta no rascunho** (`fluxo_ajustar_rascunho`): o que atende os clientes continua igual até alguém salvar o rascunho no editor ou confirmar a publicação. No editor, o fluxo ajustado mostra **ABRIR O RASCUNHO** e **DESCARTAR**.
- **Nunca publique, restaure versão nem desative fluxo sem o sim da pessoa**, dado depois de ver o resumo. Quem repete a chamada com o código é o próprio assistente: a confirmação só protege se a pergunta for feita.
- **As outras ferramentas do mesmo acesso falam com clientes e mudam cadastros.** Para um fluxo, use só as desta página; ler conversa, enviar mensagem e mexer em Setor, tag ou usuário não fazem parte da entrega.
- **Cada ação fica registrada** na **Atividade do MCP**, com o token e a pessoa em nome de quem o assistente agiu.
- **Separe na entrega** o que a simulação mostrou, o que é do catálogo e o que só a conversa de teste confirma.
