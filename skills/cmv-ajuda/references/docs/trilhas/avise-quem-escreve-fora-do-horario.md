# Avise Quem Escreve Fora do Horário

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/avise-quem-escreve-fora-do-horario
- **Categoria:** Trilhas
- **Menu:** Nenhum Cliente sem Resposta › Avise Quem Escreve Fora do Horário

---

🧩 O cliente escreve às dez da noite e a primeira resposta só chega às nove da manhã? Sem nenhum retorno, ele acha que foi ignorado e procura outra empresa. Com o horário de cada Setor preenchido, a plataforma responde na hora que o Setor está fechado — e você decide se a conversa espera a equipe ou é encerrada.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Geral** e escolha **Gerenciamento Por Setor** em **Gerenciamento de Expediente**.
>
> ➡️ No menu **Setores & Chatbot  ›  editar o Setor**, ajuste a aba **Horários**.
>
> ➡️ Na aba **Mensagens** do mesmo Setor, escreva a **Mensagem de fora de expediente** — ou deixe em branco para valer a da Conexão — e clique em **SALVAR**.
>
> ➡️ De volta ao menu **Configurações  ›  Opções  ›  Geral**, escolha o que acontece com a conversa em **Abrir Atendimentos Fora do Expediente?**.

## Ligue o horário por Setor

Acesse o menu **Configurações  ›  Opções  ›  Geral**, seção **Gerenciamento de Expediente**

🔘 **Gerenciamento de Expediente:** escolha **Gerenciamento Por Setor**. O horário passa a ser de cada Setor: não existe um horário único da empresa.

🔘 **Fuso horário da empresa** (seção **Empresa e região**, na mesma aba): o fuso em que os horários de todos os Setores são lidos.

⚠️ A opção vale para todos os Setores de uma vez, e cada Setor já vem com um horário preenchido. Antes de ligar, confira a aba **Horários** de cada Setor que recebe conversas.

## Preencha o horário e a mensagem de cada Setor

Acesse o menu **Setores & Chatbot  ›  editar o Setor**

🔘 **Horários:** uma linha por dia, com **Horário Inicial** e **Horário Final**. O **+** do dia abre um segundo turno, como das 08:00 às 12:00 e das 14:00 às 18:00. **00:00** nos dois campos fecha o dia; os dois em branco deixam o dia aberto inteiro.

🔘 **Mensagem de fora de expediente** (aba **Mensagens**): o texto que o cliente recebe quando escreve com o Setor fechado. O campo aparece na aba depois que o horário por Setor está ligado. Diga quando a equipe volta e o que o cliente pode adiantar — por exemplo: *"Olá, {{name}}! Nosso atendimento é de segunda a sexta, das 8h às 18h. Deixe a sua mensagem que respondemos assim que abrirmos."*

A mensagem aceita as variáveis das Respostas Rápidas: `{{name}}` vira o nome do cliente.

Com a **Mensagem de fora de expediente** do Setor em branco, o cliente recebe a mensagem de fora do expediente da Conexão por onde escreveu, no menu **Conexões  ›  editar a Conexão  ›  aba Mensagens**. A da Conexão serve a todos os Setores que chegam por ela; a do Setor, quando ele tem um horário ou um recado próprio.

⚠️ Deixe escrita ao menos uma das duas, a do Setor ou a da Conexão: é ela que o cliente recebe com o Setor fechado. Sem nenhuma das duas, o cliente não fica sabendo que o Setor está fechado: o atendimento segue só a escolha de **Abrir Atendimentos Fora do Expediente?**, logo abaixo, e com **Não** é encerrado na hora, sem mensagem nenhuma.

## Escolha o que acontece com a conversa

Acesse o menu **Configurações  ›  Opções  ›  Geral**, seção **Gerenciamento de Expediente**

🔘 **Abrir Atendimentos Fora do Expediente?** decide o destino da conversa depois da mensagem:

➡️ **Não:** o cliente recebe a mensagem e o atendimento é encerrado na hora. Nada fica esperando a equipe.

➡️ **Sim:** o cliente recebe a mensagem e a conversa fica em **Aguardando** no Setor, para a equipe atender quando o Setor abrir.

Com **Sim**, o aviso de chegada no WhatsApp da equipe, quando está ligado no Setor, também é enviado fora do horário.

## Pronto quando

✅ Um colega escreveu com o Setor fechado e recebeu a sua **Mensagem de fora de expediente**, com o nome dele no lugar de `{{name}}`.

✅ A conversa dele ficou em **Aguardando** ou foi encerrada, do jeito que você escolheu em **Abrir Atendimentos Fora do Expediente?**.

✅ Os outros Setores continuam atendendo no horário de cada um.
