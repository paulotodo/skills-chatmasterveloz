# Webhook do Live Shopping

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/webhook-do-live-shopping
- **Categoria:** APIs
- **Menu:** Webhooks › Webhook do Live Shopping

---

🧩 Quer que o sistema da sua empresa saiba na hora que uma live começou, que alguém entrou, escreveu no chat ou tocou no botão de interesse? O **Webhook do Live Shopping** avisa o seu sistema a cada acontecimento das lives do **Live Shopping**. Nas palavras da tela, ele *"Recebe as lives, quem entrou, as mensagens, cada interesse e a mensagem do WhatsApp enviada."*

O **Webhook do Live Shopping** cobre só as lives. As conversas com os clientes são avisadas pelos webhooks da Conexão e do Setor.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Integrações e segurança**.
>
> ➡️ Em **Webhooks e integrações**, preencha **Webhook do Live Shopping** com o endereço do seu sistema.
>
> ➡️ Clique em **Salvar**.

## Onde ligar

Acesse o menu **Configurações  ›  Opções  ›  Integrações e segurança** e procure o grupo **Webhooks e integrações**. O campo também aparece pela busca de **Configurações**. Ele é do administrador.

🔘 **Webhook do Live Shopping:** o endereço que recebe os eventos das lives da empresa. Ele precisa começar com **http://** ou **https://**, sem espaços; outro endereço deixa o **Salvar** desativado e mostra *"Use um endereço http:// ou https:// sem espaços."* Ao salvar, a tela avisa *"Webhook do Live Shopping salvo."* Apagar o endereço e salvar deixa o campo vazio.

## O campo que separa um aviso do outro

Cada aviso chega por **POST**, com o corpo em JSON, e é o `acao` que diz o que aconteceu. A tela lista os mesmos eventos abaixo do campo, em **Eventos:**.                                                                                                              

| `acao` | O que aconteceu |
|---|---|
| `live-criada` · `live-alterada` · `live-removida` | uma live foi criada, mudou ou foi removida |
| `live-iniciada` · `live-pausada` · `live-retomada` · `live-encerrada` · `live-reaberta` | a live começou, foi pausada, voltou ao ar, foi encerrada ou foi reaberta, no estúdio |
| `live-transmissao-assumida` | outra pessoa da equipe assumiu a transmissão da live no ar |
| `participante-entrou` | alguém entrou pela página da live |
| `mensagem` · `interesse` | alguém do público escreveu no chat, ou tocou no botão de interesse |
| `aviso-enviado` · `aviso-nao-enviado` | a mensagem do WhatsApp a quem tocou no botão de interesse foi enviada, ou não pôde ser enviada |
| `mensagem-do-organizador` · `mensagem-desafixada` · `mensagem-apagada` | a moderação escreveu em nome da empresa, desafixou a mensagem fixada ou apagou uma mensagem |
| `participante-silenciado` · `participante-liberado` | a moderação silenciou alguém, ou tirou o silêncio |
| `participante-removido` · `participante-readmitido` | a moderação removeu alguém da live, ou a pessoa removida voltou a poder entrar |
| `moderacao-alterada` · `chat-limpo` | o modo do chat ou o bloqueio de links mudou; o chat foi limpo |
| `oferta-ativada` · `ofertas-alteradas` | uma oferta foi posta no ar; a lista de ofertas mudou |
| `oferta-reservada` · `oferta-paga` · `reserva-vencida` | na oferta que vende por ordem de pagamento, a peça ficou reservada para alguém da fila, foi paga, ou o prazo para pagar acabou |
| `oferta-esgotada` · `pagamento-devolvido` | a oferta que vende por ordem de pagamento esgotou; um pagamento foi devolvido |
| `botao-alterado` · `clique-no-link` | o segundo botão da live mudou; alguém tocou nele |
| `enquete-aberta` · `enquete-encerrada` | uma enquete foi aberta ou encerrada |
| `alerta-enviado` | um aviso a todos foi enviado pelo estúdio |
| `push-ativado` · `push-desativado` · `push-enviado` | alguém ligou ou desligou os avisos da live no navegador; um aviso foi enviado como notificação |
| `sobreposicao-alterada` | a sobreposição do vídeo mudou |
| `retransmissao-alterada` · `retransmissao-iniciada` · `retransmissao-parada` · `retransmissao-falhou` | os destinos da aba **Redes** mudaram; a transmissão para outra rede começou, parou ou falhou |
| `convite-criado` · `convite-ao-palco` · `convite-recusado` | um convidado foi chamado pelo link, alguém do público foi convidado pelo chat, ou recusou o convite |
| `convidado-autorizou-gravacao` | o convidado marcou a autorização da gravação e da transmissão |
| `convidado-entrou` · `convidado-saiu` · `convidado-removido` | o convidado subiu ao palco, saiu dele ou foi tirado pela equipe |
| `tag-no-publico` · `lista-do-publico` | a equipe pôs uma tag em quem assistiu, ou criou a lista de contatos de quem assistiu |
| `gravacao-iniciada` · `gravacao-parada` · `gravacao-pronta` | a gravação da live começou, parou ou ficou pronta |
| `modelo-criado` · `modelo-alterado` · `modelo-removido` | um modelo de live foi criado, mudou ou foi removido |

◽ No `aviso-enviado`, `ticketId` traz o atendimento em que a mensagem do WhatsApp ficou, e `participante.contactId`, o contato da pessoa.

◽ No `live-encerrada`, `resumo` traz o total de `participantes`, `interesses`, `mensagens` e `reacoes` da live.

📌 **Os campos abaixo não são a lista completa do aviso.** O objeto `live` traz também a configuração da live, e os campos mudam de uma versão da plataforma para outra.

## Exemplo de payload de interesse

Quem toca no botão de interesse durante a live gera um aviso `interesse`, com a pessoa em `participante`:

```json
{
  "acao": "interesse",
  "companyId": 2,
  "live": {
    "id": 4,
    "titulo": "Coleção de verão",
    "link": "https://painel.exemplo.com.br/live/AbC123xYz789",
    "situacao": "ao_vivo",
    "botaoTexto": "Eu quero",
    "whatsappId": 11,
    "iniciadaEm": "2026-12-14T13:36:11.089Z",
    "encerradaEm": null
  },
  "participante": {
    "id": 4,
    "nome": "Maria Souza",
    "telefone": "5541999999999",
    "email": null,
    "contactId": null,
    "interesseEm": "2026-12-14T13:36:37.675Z",
    "entrouEm": "2026-12-14T13:36:25.134Z"
  },
  "origem": "pagina",
  "enviadoEm": "2026-12-14T13:36:37.695Z",
  "backendURL": "https://api.exemplo.com.br"
}
```

◽ `live.situacao`: `rascunho` antes de começar, `ao_vivo` durante a live e `encerrada` no fim.

◽ `live.whatsappId`: a Conexão que envia a mensagem do WhatsApp da live.

◽ `participante.telefone` e `participante.email`: o que a pessoa informou ao entrar na live.

◽ `participante.contactId`: o contato da pessoa na plataforma. Pode vir vazio (`null`) no `interesse` e já vem preenchido no `aviso-enviado`.

◽ `origem`: `pagina` quando foi alguém do público, `painel` quando foi a equipe e `sistema` quando foi a própria plataforma, como no `aviso-enviado`.

◽ `enviadoEm`: a hora do envio, em UTC.

◽ `backendURL`: o endereço da plataforma.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O Salvar não libera com o endereço do meu sistema.** O **Webhook do Live Shopping** aceita só endereço que começa com **http://** ou **https://**, sem espaços. Confira se não sobrou espaço no começo ou no fim do endereço colado.
