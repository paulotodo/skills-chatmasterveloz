# - Limites do Token do MCP

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/limites-do-token-do-mcp
- **Categoria:** Recursos
- **Menu:** Configurações › Integrações e segurança em Configurações › - Limites do Token do MCP

---

🧩 Sem limites, o assistente alcança tudo o que o usuário do token alcança, a qualquer hora. Os **limites** estreitam isso: Setores e Conexões, mensagens ao cliente por dia, dias e horários, a aprovação antes de enviar e os endereços de rede de onde o token vale. Nas palavras da tela: *"Deixe em branco o que não quiser limitar. Os limites valem também para quem conectou pelo login."*

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Integrações e segurança** e desça até a seção **MCP (assistentes de IA)**.
>
> ➡️ Na lista, clique em **Limites** na linha do acesso, ou marque **Definir limites para este token** ao gerar um token novo.
>
> ➡️ Preencha os limites e clique em **SALVAR**. A tela confirma *"Limites salvos."*

## Só nestes setores e Só nestas conexões

🔘 **Só nestes setores:** o assistente só vê e age nos atendimentos dos Setores escolhidos.

🔘 **Só nestas conexões:** o assistente só vê e age nos atendimentos das Conexões escolhidas.

⚠️ **Escolhidos os dois, valem juntos.** Com Setores e Conexões escolhidos, o assistente só alcança o atendimento que está num dos Setores **e** numa das Conexões. Atendimento sem Setor fica de fora sempre que houver Setor escolhido.

Fora do recorte, o assistente recebe *"Atendimento não encontrado, ou fora do que o usuário deste token enxerga."*

## Mensagens ao cliente por dia

🔘 **Mensagens ao cliente por dia:** o teto de envios do assistente no dia. Em branco, fica **Sem teto**. A tela explica: *"Conta as mensagens, os templates e os agendamentos que o assistente manda."* O teto é um número inteiro, de 1 a 100.000.

Atingido o teto, o pedido seguinte é recusado com *"O teto deste token é de 2 mensagens ao cliente por dia, e ele foi atingido hoje. Amanhã volta, ou o administrador aumenta o teto."* (com o número do teto daquele token). A nota interna não entra na conta.

## Só funciona em dias e horários definidos

🔘 **Só funciona em dias e horários definidos:** marcada, a tela sugere de segunda a sexta, das 08:00 às 18:00. Toque nos dias para tirar ou pôr, e ajuste **Das** e **Até**. O horário é o fuso da empresa.

Fora da janela, o token não consulta nem age. O assistente recebe, por exemplo, *"Este token só funciona ter, das 03:00 às 04:00 (fuso da empresa). Tente no horário, ou peça a uma pessoa da equipe."*

## Exigir aprovação antes de enviar ao cliente

🔘 **Exigir aprovação antes de enviar ao cliente:** o assistente prepara a mensagem, o template, o agendamento ou o link de pagamento, e alguém da equipe aprova em **Atividade do MCP** antes de o cliente receber. O assistente recebe o aviso de que o pedido espera aprovação e de que não deve repetir o pedido.

A aprovação vale para o que vai ao cliente. A nota interna, que só a equipe vê, é escrita na hora.

## Endereços de rede permitidos

🔘 **Endereços de rede permitidos (opcional):** um IP ou uma faixa por linha, como *203.0.113.10* ou *203.0.113.0/24*, até 20. Nas palavras da tela: *"O token gerado aqui só vale a partir destes IPs (ou faixas). Bom para integrações de servidor, que saem sempre do mesmo endereço. Vazio: de qualquer endereço. Até 20."* O campo aceita também endereços IPv6. Na lista, a coluna **Limites** resume, como *"1 endereço(s)"*.

De um endereço fora da lista, o assistente recebe *"Não autorizado: este token não vale a partir deste endereço de rede."* A troca dos endereços pelo botão **Limites** vale na hora.

## Chamadas por minuto

Além dos limites escolhidos pelo administrador, cada token tem um teto fixo de chamadas. Nas palavras do **Guia do MCP**: *"Até 120 chamadas por minuto por token. Passou disso, a resposta é HTTP 429 — espere o minuto virar e tente de novo."*

## Quando o limite está errado

Com um limite inválido, a tela avisa *"Confira os limites: o teto é um número inteiro, e o horário precisa de ao menos um dia e começar antes de terminar."*, e os botões **Gerar token** e **SALVAR** ficam desligados até corrigir.

Com um endereço inválido, ou com mais de 20 linhas, em **Endereços de rede permitidos**, o campo fica vermelho e a tela avisa *"Confira os endereços: um IP ou faixa por linha (ex.: 203.0.113.0/24), até 20."* O **Gerar token** só liga depois de corrigir.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Escolhi um Setor e uma Conexão nos limites do token e o assistente não acha nenhum atendimento.** Com os dois escolhidos, o atendimento precisa estar no Setor **e** na Conexão ao mesmo tempo. Se o que você quer é um ou outro, deixe só um dos dois campos preenchido.
>
> **O assistente parou de responder às 18h. O que houve?** O token está com **Só funciona em dias e horários definidos** marcado. Fora da janela, ele não consulta nem age; ajuste **Das** e **Até** no botão **Limites**.
>
> **O assistente do MCP recebeu um erro 429. O que houve?** O token passou de 120 chamadas no minuto. Espere o minuto virar e tente de novo; o teto vale para cada token.
>
> **A nota interna conta nas Mensagens ao cliente por dia?** Não. O teto conta o que vai ao cliente: mensagens, templates e agendamentos.
>
> **Os limites valem para quem conectou o assistente pelo login?** Sim. A linha do assistente conectado pelo login também tem o botão **Limites**, e a tela avisa que os limites valem para ele.
>
> **O assistente recebe "Não autorizado: este token não vale a partir deste endereço de rede." O que houve?** O token tem **Endereços de rede permitidos**, e a chamada veio de um endereço fora da lista. Acrescente o endereço pelo botão **Limites**, na linha do token: a troca vale na hora.
