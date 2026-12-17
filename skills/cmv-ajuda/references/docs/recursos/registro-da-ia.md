# Registro da IA

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/registro-da-ia
- **Categoria:** Recursos
- **Menu:** Inteligência Artificial › Registro da IA

---

🧩 A IA respondeu algo inesperado ao seu cliente e você não sabe de onde veio aquela resposta? Sem ver o que ela leu e o que ela seguiu, ajustar o prompt vira tentativa e erro.

O **Registro da IA** guarda cada resposta da IA que atende o cliente e cada sugestão dada ao atendente, com a lógica completa: as mensagens que a IA leu, as instruções que seguiu, as consultas que fez aos sistemas e a resposta. E, em cada linha, a própria IA explica o motivo da resposta.

Ideal para:

☑️ **Auditoria de respostas:** Mostra, resposta por resposta, o que a IA leu e o que respondeu ao cliente.

☑️ **Ajuste do prompt:** Revela a instrução que levou a uma resposta fora do esperado.

☑️ **Conferência das consultas:** Mostra o que a IA pediu a cada sistema e o que recebeu de volta.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Registro da IA**.
>
> ➡️ Use os **filtros** para achar a resposta: período, tipo, Setor, Conexão ou número do atendimento.
>
> ➡️ Clique na **linha** da resposta para ver a lógica dela.
>
> ➡️ Clique em **EXPLICAR O MOTIVO** para a IA explicar a resposta.

## Quem usa e por quanto tempo fica

O **Registro da IA** é uma tela do administrador da empresa: o item não aparece no menu do supervisor nem do atendente. Quem não é administrador e abre a tela pelo endereço vê só o aviso *"Só administradores veem o Registro da IA."*

Os registros ficam guardados por **90 dias**. As respostas da IA de antes da chegada do **Registro da IA** não aparecem na tela.

## Como encontrar uma resposta da IA

Acesse o menu **Registro da IA**

🔘 **De** e **Até:** o período das respostas.

🔘 **Tipo:** *IA que atende*, *Sugestão ao atendente*, *Melhoria de texto* ou *Agente do fluxo*, explicados abaixo.

🔘 **Situação:** *Respondeu*, *Falhou* ou *Descartada*, explicadas abaixo.

🔘 **Setor** e **Conexão:** mostram só as respostas daquele Setor ou daquela Conexão. Uma Conexão já apagada que tem respostas registradas continua na lista, com *(apagada)* depois do nome.

🔘 **Prompt:** mostra só as respostas de um prompt de IA da empresa.

🔘 **Consultas:** *Só as com consultas* mostra só as respostas em que a IA consultou algum sistema antes de responder.

🔘 **Nº do atendimento:** mostra só as respostas de um atendimento.

🔘 **Buscar na resposta:** procura um trecho no texto que a IA respondeu.

A lista do **Registro da IA** mostra, em cada linha, **Quando**, **Tipo**, **Atendimento**, **Contato**, **Setor**, **Prompt / atendente**, **Resposta**, **Consultas** (quantas a IA fez), **Tokens** e **Situação**, com 25 registros por página e os botões **ANTERIOR** e **PRÓXIMA**.

## Os tipos de registro

➡️ **IA que atende:** a resposta da IA do Setor ao cliente, com o nome do prompt na coluna **Prompt / atendente**.

➡️ **Agente do fluxo:** a resposta do agente de IA de uma etapa de fluxo do FlowBuilder Nativo, com o nome da etapa na coluna **Prompt / atendente**.

➡️ **Sugestão ao atendente:** a sugestão de resposta que o atendente pediu à IA no campo de mensagem, com o nome de quem pediu na coluna **Prompt / atendente**.

➡️ **Melhoria de texto:** o texto do atendente reescrito pela IA, com o nome de quem pediu na coluna **Prompt / atendente** e, na janela de detalhe, o texto original em **Texto do atendente para melhorar**.

## As situações de uma resposta

🟢 **Respondeu:** a IA gerou a resposta e ela foi enviada.

🔴 **Falhou:** a IA não conseguiu gerar a resposta.

🟡 **Descartada:** a IA preparou a resposta, mas o cliente mandou outra mensagem antes de ela ser enviada. A resposta preparada não vai para o cliente: a IA responde tudo junto, e essa resposta única aparece no **Registro da IA** como uma linha própria, com a situação *Respondeu*.

## A lógica de uma resposta

Clique na linha da resposta no **Registro da IA**. A janela mostra quando foi, o tipo, o contato, o Setor e a Conexão e, em **A lógica da resposta**, quatro passos:

🔘 **1. Leu as mensagens da conversa:** as mensagens que a IA leu antes de responder, cada uma marcada com o papel de quem a escreveu, como *Cliente*, *IA* ou *Atendente*.

🔘 **2. Seguiu as instruções:** de onde vieram as instruções — o prompt de IA da resposta ou, na sugestão e na melhoria de texto, as instruções do menu **Sugestão de resposta IA**. O botão **VER AS INSTRUÇÕES** mostra o texto inteiro que a IA recebeu antes de responder, com o prompt, a base de conhecimento e a data e a hora daquele momento.

🔘 **3. Fez consultas aos sistemas:** cada consulta com o nome, o sistema e o tempo que levou, o que a IA pediu (**Pediu**) e o que recebeu de volta (**Recebeu**). Sem consulta, a tela diz *"Não fez consultas: respondeu só com as instruções e a conversa."*

🔘 **4. Respondeu:** o texto que a IA respondeu. Na resposta **Descartada**, o passo traz antes do texto o aviso *"Esta resposta não foi enviada: o cliente mandou outra mensagem antes de ela sair, e a IA respondeu tudo junto."*

Logo abaixo do texto da resposta ficam o modelo de IA, o provedor, os tokens lidos e escritos e o tempo da resposta.

Quando há algo a saber sobre a resposta, a janela mostra, depois do passo **4. Respondeu**, a caixa **Aviso da plataforma**, num campo próprio. É ali que aparece, por exemplo, a resposta cortada pelo limite do campo **Tokens** do prompt: *"A resposta bateu no limite de tokens do prompt (campo Tokens) e foi cortada: o pedaço que ficou pela metade não foi enviado. Aumente o campo Tokens para respostas longas, como a lista do catálogo."* Ou o arquivo que o Mistral OCR não leu: *"O Mistral OCR não leu o arquivo "…" (não há chave da Mistral configurada); a leitura foi a de sempre."* No Chat Externo e no WebChat, esse aviso cita o arquivo pelo nome com que o cliente o enviou.

Nas respostas do tipo **Agente do fluxo**, no mesmo lugar, a caixa **Decisão da etapa** mostra o que a etapa decidiu: *"Continuou a conversa"*, enquanto a conversa segue, ou *"Concluiu a etapa"*, na resposta que decidiu a saída, às vezes com o motivo, como *"Concluiu a etapa: Cliente pediu para falar com uma pessoa."*

## Explicar o motivo da resposta

Na janela de detalhe do **Registro da IA**, em **Por que a IA respondeu isso?**, o botão **EXPLICAR O MOTIVO** pede à IA configurada no menu **Integrações** que leia o registro e explique a resposta: o pedido que ela atendeu, a instrução que seguiu e as consultas que usou.

A explicação fica guardada no registro, com a data e a hora em que foi feita, e o botão passa a ser **EXPLICAR DE NOVO**. A caixa **Aviso da plataforma** continua na janela depois da explicação. Nas respostas do tipo **Agente do fluxo**, o **EXPLICAR O MOTIVO** explica a resposta em texto claro, como nos outros tipos, e a caixa **Decisão da etapa** continua na janela.

## Exportar e abrir o atendimento

**EXPORTAR CSV** baixa uma planilha com **todos** os registros do filtro, não só os da página, separada por ponto e vírgula. As colunas são Quando, Tipo, Situação, Atendimento, Contato, Setor, Conexão, Prompt, Atendente, Modelo, Tokens lidos, Tokens escritos, Duração (ms), Última mensagem do cliente, Consultas, Resposta, Erro, Motivo e Aviso. A coluna **Motivo** traz a explicação quando ela já foi pedida; a coluna **Aviso**, o **Aviso da plataforma** e, no **Agente do fluxo**, a decisão da etapa.

**ABRIR O ATENDIMENTO**, na janela de detalhe do **Registro da IA**, abre a conversa daquela resposta.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Quem pode ver o Registro da IA?** Só o administrador da empresa: o supervisor e o atendente não têm o item **Registro da IA** no menu e, se abrirem a tela pelo endereço, veem o aviso *"Só administradores veem o Registro da IA."*
>
> **Por quanto tempo o Registro da IA guarda as respostas?** Por 90 dias. As respostas de antes da chegada do **Registro da IA** não aparecem na tela.
>
> **Como vejo o que a IA consultou antes de responder?** Clique na linha da resposta no **Registro da IA**: o passo **3. Fez consultas aos sistemas** mostra cada consulta, com o que a IA pediu e o que recebeu. Para listar só as respostas com consulta, use o filtro **Consultas** em *Só as com consultas*.
>
> **Onde vejo as sugestões que um atendente pediu à IA?** No **Registro da IA**, com o filtro **Tipo** em *Sugestão ao atendente* ou *Melhoria de texto*. A coluna **Prompt / atendente** mostra o nome de quem pediu.
>
> **A explicação do botão EXPLICAR O MOTIVO é gerada de novo a cada vez?** Não. A explicação fica guardada no registro, com a data e a hora, e aparece de novo quando você abre a mesma resposta. Para outra explicação, clique em **EXPLICAR DE NOVO**.
>
> **O que é o Aviso da plataforma no Registro da IA?** É a caixa que a janela da resposta mostra depois do passo **4. Respondeu** quando há algo a saber sobre ela, como a resposta cortada pelo limite do campo **Tokens** do prompt ou o arquivo que o Mistral OCR não leu. A caixa **Aviso da plataforma** continua na janela depois de **EXPLICAR O MOTIVO**.
>
> **O EXPORTAR CSV do Registro da IA leva só a página que estou vendo?** Não. A planilha leva todos os registros do filtro, de todas as páginas.
>
> **O que quer dizer a situação Descartada no Registro da IA?** Que a IA preparou aquela resposta, mas o cliente escreveu de novo antes de ela ser enviada. Ela não chegou ao cliente: a IA respondeu as mensagens juntas numa resposta só, que aparece em outra linha com a situação *Respondeu*. Para listar só essas, use o filtro **Situação** em *Descartada*; na planilha do **EXPORTAR CSV**, a coluna **Situação** traz *Descartada* também.
>
> **A Conexão que eu apaguei some do filtro do Registro da IA?** Não, enquanto houver respostas registradas dela: a Conexão apagada aparece no filtro **Conexão** com *(apagada)* depois do nome, e as respostas dela continuam na lista.
