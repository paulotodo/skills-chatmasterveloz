# Recesso da empresa em Configurações

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/recesso-da-empresa-em-configuracoes
- **Categoria:** Recursos
- **Menu:** Configurações › Geral em Configurações › Recesso da empresa em Configurações

---

🧩 A seção **Recesso da empresa** avisa os clientes de que a empresa está parada, nas férias coletivas, no fim de ano ou num feriado prolongado, e diz quando o atendimento volta. Quem abre uma conversa durante o recesso recebe uma mensagem automática uma vez só, e o atendimento segue o caminho que você escolher. Quem já estava sendo atendido recebe a mensagem só se você escolher.

Funciona como o aviso na porta da loja fechada: quem chega fica sabendo quando a loja reabre, em vez de esperar uma resposta que não vem.

A seção **Recesso da empresa** fica na aba **Geral**, entre **Gerenciamento de Expediente** e **Sons e Notificações**, e só o administrador a vê.

Ideal para:

☑️ **Férias coletivas:** Avisa o dia da volta a quem escreve enquanto a equipe está fora.

☑️ **Feriado prolongado:** Responde quem escreve no feriado sem depender de alguém de plantão.

☑️ **Retorno organizado:** Deixa as conversas que chegam no recesso esperando num Setor, para a equipe atender na volta.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Geral**, seção **Recesso da empresa**.
>
> ➡️ Ligue o botão **Empresa em recesso**.
>
> ➡️ Preencha o **Dia da volta** e a **Mensagem do recesso**. Se o recesso começa em outro dia, preencha também o **Início do recesso**.
>
> ➡️ Escolha o que acontece **Depois da mensagem**.
>
> ➡️ Clique em **SALVAR**.

## Os campos, na ordem da tela

Nas palavras da tela: *"Em recesso (férias coletivas, fim de ano, feriado prolongado), quem escreve recebe a mensagem abaixo uma vez, e o atendimento segue o que você escolher. No dia da volta, o recesso desliga sozinho."*

🔘 **Empresa em recesso:** o botão que liga o recesso. Desligado, a seção mostra só ele e o **SALVAR**; ligado, abre os campos abaixo. Nada muda até você clicar em **SALVAR**.

🔘 **Início do recesso:** o primeiro dia do recesso. Nas palavras da tela, *"Vazio: começa agora."*

🔘 **Dia da volta:** nas palavras da tela, *"O primeiro dia de atendimento normal."* É obrigatório: sem ele, a tela avisa *"Informe o dia da volta."*

🔘 **Mensagem do recesso:** o texto que o cliente recebe, com até 2.000 caracteres. É obrigatória: vazia, a tela avisa *"Escreva a mensagem do recesso."* A mensagem aceita três variáveis:

◽ `{{nome}}`: o nome do contato. Quando o contato ainda não tem nome, como o visitante que não se identificou, `{{nome}}` some junto com a vírgula antes dele: *"Olá, {{nome}}!"* chega como *"Olá!"*.

◽ `{{volta}}`: o dia da volta, no formato dia/mês/ano, como *10/12/2026*.

◽ `{{inicio}}`: o primeiro dia do recesso, no mesmo formato. Com o **Início do recesso** vazio, `{{inicio}}` fica em branco na mensagem.

🔘 **Depois da mensagem:** o que acontece com o atendimento depois que a mensagem do recesso é enviada.

◽ **Deixar o cliente seguir o fluxo normal:** depois da mensagem do recesso, o atendimento segue o mesmo caminho de um dia comum, com o que a Conexão e o Setor já enviam.

◽ **Não acionar o chatbot e levar para um setor:** abre o campo **Setor**, obrigatório (*"Escolha o setor."*). O cliente recebe só a mensagem do recesso, e o atendimento fica em **Aguardando** no Setor escolhido, sem ninguém atendendo, até a equipe pegar. Nas palavras da tela: *"O atendimento fica Aguardando neste setor, sem chatbot."*

◽ **Encerrar o atendimento:** o atendimento é encerrado depois da mensagem do recesso.

🔘 **Mandar também para os atendimentos em aberto quando o cliente mandar nova mensagem:** desligada, quem já estava sendo atendido não recebe a mensagem do recesso. Ligada, o cliente recebe a mensagem na próxima vez que escrever, e o atendimento continua com o mesmo atendente. Nas palavras da tela: *"Quem já está atendendo continua com o atendimento; o cliente só recebe o aviso."*

🔘 **SALVAR:** grava o recesso, com o aviso *"Recesso salvo."* O botão fica apagado quando algum campo tem erro ou quando não há nada para gravar.

⚠️ O início precisa vir antes da volta. Com o **Início do recesso** no mesmo dia ou depois do **Dia da volta**, a tela avisa *"O início precisa ser antes da volta."* e o **SALVAR** fica apagado.

## Com o recesso ligado

➡️ A mensagem do recesso é enviada logo na primeira mensagem do cliente, **uma vez por recesso**: se ele escrever de novo, não recebe outra.

➡️ A mensagem do recesso fica na conversa como mensagem enviada, e quem abrir o atendimento depois vê o que o cliente recebeu.

➡️ A seção **Recesso da empresa** mostra quantos contatos já receberam a mensagem neste recesso.

➡️ O recesso é da empresa inteira: não há como escolher uma Conexão.

➡️ Nas palavras da tela, no **Dia da volta** o recesso desliga sozinho.

## Próximo Passo

🧭 Para que outro sistema seja avisado a cada mensagem de recesso enviada, cadastre o endereço dele no **Webhook do recesso**, no menu **Configurações  ›  Opções  ›  Integrações e segurança**.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O cliente que escreve várias vezes durante o Recesso da empresa recebe a mensagem a cada vez?** Não. A mensagem do recesso vai uma vez por recesso, na primeira mensagem do cliente; as seguintes chegam normalmente, sem nova resposta automática.
>
> **Quem já estava sendo atendido antes do recesso recebe a mensagem do recesso?** Só com a opção **Mandar também para os atendimentos em aberto quando o cliente mandar nova mensagem** ligada. Aí o cliente recebe a mensagem na próxima vez que escrever, e o atendimento continua com o mesmo atendente.
>
> **Preciso lembrar de desligar o Recesso da empresa na volta?** Não. Nas palavras da tela, no **Dia da volta** o recesso desliga sozinho. Para encerrar antes, desligue o botão **Empresa em recesso** e clique em **SALVAR**.
>
> **Posso deixar o Recesso da empresa preenchido para o próximo recesso?** Sim. Com o botão **Empresa em recesso** desligado, o **SALVAR** guarda as datas, a mensagem e as opções, e nada é enviado aos clientes.
>
> **Onde a equipe vê que o cliente recebeu a mensagem do recesso?** Na própria conversa do atendimento: a mensagem do recesso aparece como mensagem enviada.
>
> **O supervisor ou o atendente consegue ligar o Recesso da empresa?** Não. Só o administrador vê a seção **Recesso da empresa** e pode gravá-la.
>
> **Onde fica registrada a mudança do Recesso da empresa feita por outro sistema, pela API?** No menu **Registro de Atividades**, nos **Logs de Auditoria**: cada mudança feita pela API aparece como *Recesso alterado pela API*.

> **[ERROS]**
>
> #### Erros Comuns
>
> **A data fica em branco na mensagem do recesso:** o texto usa `{{inicio}}` e o **Início do recesso** ficou vazio. **Solução:** preencha o **Início do recesso** ou tire `{{inicio}}` da **Mensagem do recesso**.
>
> **O SALVAR do Recesso da empresa não acende:** falta o **Dia da volta**, a **Mensagem do recesso** ou o **Setor** (na opção de levar para um setor), ou o início não vem antes da volta. **Solução:** leia o aviso do campo e corrija o que ele pede.
