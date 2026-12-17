# GPT Actions

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/gpt-actions
- **Categoria:** Recursos
- **Menu:** Inteligência Artificial › GPT Actions

---

🧩 Quantas sugestões, reclamações e pedidos de retorno passam pelas conversas e se perdem porque ninguém parou para anotar? Alguém precisa ler, resumir e abrir a tarefa à mão, e no meio do movimento isso fica para depois.

Com o **GPT Actions**, uma palavra combinada faz esse trabalho. Quando ela aparece numa mensagem, como **#SUGESTÃO**, a IA lê o que foi escrito, faz o que você pediu e o resultado vira ação: uma tarefa, um aviso no WhatsApp ou no chat interno, uma nota no atendimento ou um envio para outro sistema. Acontece mesmo sem ninguém da equipe com a plataforma aberta.

Ideal para:

☑️ **Sugestões e reclamações:** Transforma numa tarefa ou num aviso, já resumido, o que o cliente escreveu.

☑️ **Pedidos de retorno:** Cria a tarefa para o atendente da conversa, com o prazo definido.

☑️ **Integração com outro sistema:** Envia o resumo da mensagem e os dados do contato para o sistema da empresa.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **GPT Actions** e clique em **NOVA AÇÃO**.
>
> ➡️ Preencha o **Nome** e a **Palavra que dispara**, e marque quem escreve a mensagem que dispara.
>
> ➡️ Em **O que a IA faz com o conteúdo**, escreva a instrução para a IA.
>
> ➡️ Em **O que fazer com o resultado**, escolha uma ou mais ações.
>
> ➡️ Confira em **Testar sem efeito** e clique em **SALVAR**.

## Quem usa o GPT Actions

O menu **GPT Actions** é do administrador da empresa: o supervisor e o atendente não têm o item no menu. Quem não é administrador e abre a tela pelo endereço vê o aviso *"Você não tem permissão para acessar este recurso."*

## A palavra e quem dispara

Acesse o menu **GPT Actions  ›  NOVA AÇÃO**

🔘 **Nome:** identifica a ação na lista e no registro dos disparos.

🔘 **Palavra que dispara:** a palavra que aciona a IA. Maiúscula e acento não importam, e ela pode estar em qualquer ponto da frase, mas vale a palavra inteira: com **#SUGESTÃO** cadastrada, a mensagem *"quero deixar uma #sugestao: abrir mais cedo"* dispara; *"sugestão"* sem o **#**, ou a palavra colada em outra, não dispara.

🔘 **Ativa:** desligada, a ação não dispara e continua guardada na lista.

🔘 **Quem escreve a mensagem que dispara:** **Cliente**, **Equipe (mensagem do atendente)** e **Nota interna**. Marque pelo menos uma opção.

🔘 **Conexões** e **Setores:** a ação vale só para as conversas das Conexões e dos Setores escolhidos. Em **Todas** e **Todos**, vale para qualquer conversa.

Se o Setor ou a Conexão escolhidos na ação forem apagados, a linha da ação avisa *"O Setor (ou a conexão) desta ação foi apagado: ela não dispara em lugar nenhum. Edite e escolha de novo."* Quando ainda sobra outro Setor escolhido, o aviso é *"Um dos Setores (ou conexões) desta ação foi apagado."* Na janela da ação, o que foi apagado aparece como *"(apagado: …)"*, e a ação só salva depois que você escolhe de novo: *"Escolha o Setor: o que estava nesta ação foi apagado."*

## O que a IA faz com a mensagem

🔘 **O que a IA faz com o conteúdo:** a instrução para a IA, como *"Resuma a sugestão do cliente em uma frase e diga a que área ela se refere: produto, atendimento, preço ou entrega."* A IA recebe a mensagem sem a palavra que dispara.

🔘 **Mensagens da conversa junto:** quantas mensagens anteriores a IA lê para entender o contexto, de 0 a 30. Ela lê o que o cliente e a equipe escreveram, e também as notas internas. Com 0, a IA lê só a mensagem que disparou.

🔘 **Campos que a IA devolve (opcional):** informações que você quer receber separadas, como *area*, *urgencia* ou *produto*. Clique em **ADICIONAR CAMPO** para cada uma, até 10, e preencha **Nome do campo** e **O que a IA coloca nele**. O campo *area* vira a variável `{{ia.area}}`, para usar nas ações. Quando a mensagem não traz aquela informação, o campo fica vazio.

## O que fazer com o resultado

Cada palavra do **GPT Actions** pode fazer até 5 ações. Use **ADICIONAR AÇÃO** para incluir outra.

🔘 **Criar uma tarefa:** preencha o **Título da tarefa**, a **Descrição**, o **Responsável**, o **Prazo (dias)** e a **Prioridade**. A tarefa já nasce ligada ao contato e ao atendimento. Com **O atendente do atendimento** como responsável, ela fica com quem está atendendo a conversa; se ninguém estiver atendendo, fica sem responsável. No prazo, 0 é hoje e vazio é sem prazo.

🔘 **Enviar WhatsApp para alguém:** em **Números de WhatsApp**, escreva até 5 números com o código do país e o DDD, separados por vírgula. Em **Conexão que envia**, escolha a Conexão ou deixe **A conexão padrão dos avisos**.

🔘 **Avisar no chat interno:** em **Quem recebe**, escolha até 20 pessoas da equipe. Cada uma recebe o aviso numa conversa com o título *GPT Actions:* e o nome da ação, com o link do atendimento no fim. Os avisos seguintes da mesma ação chegam nessa mesma conversa.

🔘 **Nota interna no atendimento:** o texto fica na conversa como **Comunicação Interna**, só para a equipe.

🔘 **Enviar para um sistema externo (POST):** envia o resultado para o **Endereço (URL)** do seu sistema, por POST, PUT ou PATCH. **ADICIONAR CABEÇALHO** inclui o que o sistema exigir na chamada, até 10. Com o **Corpo (opcional)** em branco, vai um JSON com tudo do disparo: a ação, a mensagem, a resposta da IA com os campos, o contato e o atendimento. Para escrever o seu próprio corpo, coloque as variáveis entre aspas, como `"texto": "{{ia}}"`.

## As variáveis dos textos

Nos textos das ações do **GPT Actions**, as variáveis são trocadas pelos dados do disparo:                                              

| Variável | O que traz |
|---|---|
| `{{ia}}` | a resposta da IA |
| `{{ia.area}}` | um dos campos que a IA devolve, pelo nome dele |
| `{{mensagem}}` | a mensagem inteira, com a palavra |
| `{{conteudo}}` | a mensagem sem a palavra |
| `{{contato}}` · `{{numero}}` · `{{email}}` | o nome, o número e o e-mail do contato |
| `{{protocolo}}` · `{{link}}` | o número do protocolo e o link para abrir o atendimento |
| `{{atendente}}` · `{{setor}}` · `{{conexao}}` | quem está atendendo, o Setor e a Conexão da conversa |
| `{{data}}` | a data e a hora |
| `{{acao}}` · `{{palavra}}` | o nome da ação e a palavra que disparou |

## Testar sem efeito

No fim da janela da ação, escreva uma **Mensagem de exemplo**, escolha quem a escreveu e clique em **TESTAR**. A tela mostra a resposta da IA e o que cada ação faria, *"sem enviar, criar nem gravar nada"*.

O resultado começa dizendo se a mensagem dispararia: *"A palavra foi encontrada: a ação dispararia."* ou *"A palavra não aparece nesta mensagem: a ação não dispararia (o resultado abaixo é só para conferir)."*

## Acompanhar os disparos

Na aba **AÇÕES**, cada linha mostra a palavra, quem dispara, o que a ação faz e, em **Disparos**, quantas vezes ela rodou em 30 dias e quantas tiveram falha. O **lápis** edita a ação e a **lixeira** apaga.

⚠️ Apagar uma ação do **GPT Actions** apaga também o registro dos disparos dela. Para só parar de usar, desligue a opção **Ativa**.

Na aba **REGISTRO** fica cada disparo, com **Quando**, **Ação**, **Contato**, **Quem escreveu** e **Situação**. Filtre por **Ação** ou por **Situação**, e clique no número embaixo do contato para abrir o atendimento. A seta no começo da linha mostra a mensagem, a resposta da IA, os campos e o resultado de cada ação. O ícone **Refazer**, no fim da linha, roda o disparo de novo. No disparo **Parcial**, ele refaz só o que falhou: o que já tinha dado certo aparece como *"(feita no disparo anterior)"*. No disparo **Concluído**, a tela pergunta antes, em **Refazer o disparo?**, porque todas as ações são feitas de novo: outra tarefa, outra nota, outro aviso.

🟢 **Concluído:** todas as ações foram feitas.

🟡 **Parcial:** uma parte das ações foi feita e outra falhou.

🔴 **Falhou:** a ação não foi feita. Abra a linha para ler o motivo.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O cliente percebe que o GPT Actions disparou?** O disparo do **GPT Actions** não envia nada ao cliente. Mas, quando é o atendente quem escreve a palavra numa mensagem ao cliente, a mensagem é enviada inteira, com a palavra. Para acionar sem o cliente ver, marque **Nota interna** na ação e escreva a palavra numa nota interna.
>
> **Duas ações do GPT Actions podem ter a mesma palavra?** Podem, e as duas disparam. Uma mensagem com as palavras de ações diferentes também dispara todas elas.
>
> **A nota que o GPT Actions grava no atendimento pode disparar a ação de novo?** Não. Mesmo com a palavra escrita no texto da nota e a opção **Nota interna** marcada, a ação dispara uma vez só.
>
> **Escrevi a palavra e o GPT Actions não disparou. O que confiro?** Confira na ação: se ela está **Ativa**; se a palavra foi escrita inteira, com o **#** quando houver; se quem escreveu está marcado em **Quem escreve a mensagem que dispara**; e se a Conexão e o Setor da conversa estão entre os escolhidos.
>
> **O GPT Actions criou a tarefa sem responsável. Por quê?** Porque o **Responsável** estava em **O atendente do atendimento** e ninguém estava atendendo a conversa naquela hora. Para a tarefa sempre ter dono, escolha uma pessoa da equipe no campo **Responsável**.
>
> **Consigo receber todos os disparos do GPT Actions no meu sistema?** Sim. Preencha o campo **Webhook do GPT Actions** no menu **Configurações  ›  Opções  ›  Integrações e segurança**: ele recebe cada disparo, de todas as ações. Para enviar os disparos de uma ação só, use nela **Enviar para um sistema externo (POST)**.
