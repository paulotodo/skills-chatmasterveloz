# Janela de Atendimento

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/janela-de-atendimento
- **Categoria:** Recursos
- **Menu:** Conexões › WhatsApp Oficial › Janela de Atendimento

---

🧩 A **janela de atendimento** é o prazo que a Meta abre quando o seu cliente escreve para você. Dentro dele, a conversa corre como qualquer outra: você responde o que quiser, na hora que quiser. Fora dele, só é permitido o envio de mensagem em um modelo aprovado previamente.

É o conceito que mais confunde quem vem do WhatsApp comum, porque lá não existe prazo nenhum.

![image.png](https://clihelper.chatmasterveloz.com/docs-imagem/ed-6abc275ad0d07.png)

## Como a janela abre, renova e fecha

⏳ **Abre** toda vez que a plataforma **recebe** uma mensagem do cliente. Uma ligação recebida também abre.

🔄 **Renova** a cada nova mensagem recebida. O relógio volta ao começo, não acumula.

⚠️ **Fecha** vinte e quatro horas depois da **última mensagem que o cliente enviou**. A partir daí, só modelo aprovado até que ele escreva de novo.

🕒 **O anúncio abre uma janela grátis, à parte.** Quando o cliente chega por um anúncio de clique para o WhatsApp e a empresa responde dentro das vinte e quatro horas, a Meta deixa de cobrar as mensagens daquela conversa por até **sete dias**. É uma janela de cobrança: o prazo para mensagem livre continua de vinte e quatro horas.

Repare no detalhe que engana: o relógio conta a partir da mensagem **dele**, não da sua. Responder não renova nada.

Na conversa, a barra acima das mensagens mostra **Janela de Atendimento ao Cliente** com o tempo que falta. Fechada, mostra **Janela de Atendimento ao Cliente Expirada** e o botão **ENVIAR TEMPLATE**.

## O que a janela decide, e o que ela não decide mais

**Ela decide o que você pode enviar.** Aberta, qualquer mensagem. Fechada, só um modelo aprovado pela Meta.

**Ela não decide mais se você paga.** Até setembro de 2026, responder dentro da janela era gratuito. Desde **1º de outubro de 2026**, a Meta cobra pelas mensagens que a sua empresa envia, inclusive o texto que um atendente escreve com a janela aberta.

O que continua sem custo é o que o **cliente** manda, e as mensagens da janela grátis aberta por anúncio, que pode durar até sete dias.

📌 A Meta oferece uma franquia mensal de 1.000 mensagens de serviço por número. A cobrança começa depois dela, e o que sobra não passa para o mês seguinte.

## Quando a janela fecha e alguém tenta escrever

A nossa Conexão de API Oficial tem uma opção que decide o que acontece nesse momento, na aba **Geral** do cadastro: **Bloquear mensagem comum fora da janela de 24h**.

🔘 **Desligada:** a mensagem é enviada pela plataforma, chega à Meta e volta recusada. O atendente vê o erro, muitas vezes em inglês.

🔘 **Ligada:** a plataforma recusa antes de enviar e avisa na própria conversa, em português, que a janela fechou e que é preciso um modelo para retomar.

⚠️ Nos dois casos **a mensagem não é entregue**. A opção muda a qualidade do aviso, não o resultado. Ela também não economiza nada: o que não é entregue não é cobrado, de um jeito nem do outro.

## Abrir o atendimento com a janela fechada

Às vezes a equipe precisa abrir o atendimento de um contato com a janela fechada só para encaminhá-lo ao Setor ou ao atendente certo, sem escrever a ele ainda. Para isso, a Conexão de API Oficial tem a opção **Permitir abrir ticket sem template**, na aba **Geral** do cadastro. A tela explica: *"Com a janela de 24h fechada, a equipe abre e direciona o atendimento sem enviar template. Nada é enviado ao cliente; para falar com ele fora da janela, continua sendo preciso um template."*

Com a opção ligada, quem abre um **Novo Ticket** nessa conexão para um contato com a janela fechada vê, além do aviso *"Janela de Atendimento Expirada"* e do caminho do template, o botão **Abrir sem template**, com a dica *"O atendimento abre sem mensagem ao cliente. Para falar com ele fora da janela de 24h, use um template."*

⚠️ Abrir o atendimento sem template não abre a janela: ela só abre quando o cliente escreve ou liga. Para escrever a ele antes disso, continua valendo o modelo aprovado.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Respondi o cliente. A janela renovou?** Não. Só a mensagem **recebida** renova o prazo. O que você envia não mexe no relógio.
>
> **A janela de 24 horas é por conversa ou por número?** Por contato. Cada cliente tem a própria janela, contada a partir da última mensagem que ele mandou para a sua empresa.
>
> **O cliente sumiu há três dias. Como falo com ele?** Só por um modelo aprovado (template). Quando ele responder ao modelo, a janela abre de novo e a conversa volta ao normal.
>
> **Dá para abrir o atendimento na API Oficial com a janela fechada, sem enviar template?** A conexão tem a opção **Permitir abrir ticket sem template**, na aba **Geral** do cadastro, que a tela descreve assim: *"a equipe abre e direciona o atendimento sem enviar template. Nada é enviado ao cliente."* Com ela ligada, o **Novo Ticket** mostra o botão **Abrir sem template** para o contato com a janela fechada. Para falar com ele, continua sendo preciso um modelo aprovado.
>
> **Dentro da janela ainda é de graça?** Não desde 1º de outubro de 2026. A janela continua definindo **o que** pode ser enviado, e deixou de definir **se** você paga.
>
> **A conversa que veio de um anúncio tem prazo maior?** Para mensagem livre, não: continuam as vinte e quatro horas. O que muda é a cobrança — a Meta não cobra as mensagens dessa conversa por até sete dias, se a empresa responder dentro das primeiras vinte e quatro horas.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Contar com a janela como período gratuito:** era verdade até 30 de setembro de 2026, e deixou de ser. **Solução:** planeje o atendimento pelo número de mensagens que a equipe envia, não pelo relógio.
>
> **Achar que responder mantém a conversa aberta:** o prazo é do cliente, e a sua resposta não o renova. **Solução:** se precisa de uma resposta dele, peça-a enquanto a janela ainda está de pé.
