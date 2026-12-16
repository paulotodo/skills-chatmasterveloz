# Aba WhatsApp em Live Shopping

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/aba-whatsapp-em-live-shopping
- **Categoria:** Recursos
- **Menu:** Live Shopping › Aba WhatsApp em Live Shopping

---

🧩 A aba **WhatsApp** decide o que acontece quando o cliente aperta o botão de interesse: ele recebe uma mensagem, na hora, pela conexão escolhida. É também nesta aba que se liga a confirmação do número de quem entra.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Live Shopping**, abra a live em **Editar** e vá à aba **WhatsApp**.
>
> ➡️ Escolha a **Conexão** e escreva a **Mensagem**.
>
> ➡️ Clique em **Salvar**.

## Os campos da aba

🔘 **Conexão:** a conexão por onde a mensagem é enviada. A lista traz só as conexões de WhatsApp ativas, por QR Code ou da API Oficial. Na API Oficial, a conversa começa com um modelo aprovado. Sem conexão, a live não salva, e a linha de pendências diz *"Escolha a conexão do WhatsApp."*

🔘 **Mensagem:** o texto que o cliente recebe ao apertar o botão, de até 2.000 caracteres. O campo aparece depois de escolher a conexão. Vazio, vale a mensagem padrão.

🔘 **Confirmar o número de quem entra:** com a opção ligada, quem entra recebe no WhatsApp um código de 6 dígitos, que vale por 10 minutos, e só assiste depois de digitá-lo. Assim ninguém entra com o número de outra pessoa. Com a opção desligada, a pessoa entra direto pelo botão **Entrar na live**.

## As variáveis da mensagem

A ajuda do campo lista as variáveis aceitas: `{{nome}}`, `{{telefone}}`, `{{email}}`, `{{live}}`, `{{botao}}`, `{{link}}`, `{{produto}}` e `{{codigo}}`. O `{{nome}}` é trocado pelo nome que a pessoa digitou ao entrar na live.

O exemplo que a tela mostra no campo usa três delas:

```
Olá, {{nome}}! Vimos que você clicou em "{{botao}}" na nossa live "{{live}}". Já vamos te passar todas as informações por aqui.
```

## O que o cliente vê

Ao apertar o botão de interesse, o botão vira *"Pronto! Vamos falar com você pelo WhatsApp."* e a mensagem chega em segundos, com o nome já trocado. Ela fica numa conversa fechada do contato que tem o nome e o WhatsApp digitados na entrada.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O cliente apertou o botão e diz que não recebeu nada. Onde confiro?** Na linha da live, clique em **Participantes**: a coluna **Mensagem** mostra *Enviado* quando a mensagem foi enviada. A planilha de **Exportar CSV** traz também o motivo do não envio.
>
> **Dá para usar uma conexão de Instagram ou de outro canal?** Não. A lista **Conexão** mostra só conexões de WhatsApp.
>
> **O código de entrada vale por quanto tempo?** Por 10 minutos. Se passar, a pessoa pede outro em **Enviar outro código**, na própria página da live.
