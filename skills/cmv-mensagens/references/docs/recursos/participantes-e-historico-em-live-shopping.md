# Participantes e Histórico em Live Shopping

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/participantes-e-historico-em-live-shopping
- **Categoria:** Recursos
- **Menu:** Live Shopping › Participantes e Histórico em Live Shopping

---

🧩 Depois da live, duas janelas contam o que aconteceu. **Participantes** é a lista de quem entrou, com o WhatsApp e o interesse de cada um, e é dela que sai o contato com quem assistiu. **Histórico do chat** é o registro de tudo o que passou pelo chat, na ordem, inclusive o que a moderação apagou ou limpou da tela de quem assiste.

As duas abrem pela linha da live, no menu **Live Shopping**, durante e depois da transmissão.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Live Shopping** e, na linha da live, clique em **Participantes**.
>
> ➡️ Use **Adicionar tag** ou **Criar campanha** para falar com quem assistiu, ou **Exportar CSV** para levar a lista.
>
> ➡️ Para rever o chat, clique em **Histórico do chat**, na mesma linha.

## Participantes

Acesse o menu **Live Shopping** e clique em **Participantes**, na linha da live.

🔘 **Nome:** o nome que a pessoa digitou ao entrar.

🔘 **WhatsApp** e **E-mail:** o que a página da live pediu na entrada.

🔘 **Interesse em:** o dia e a hora em que a pessoa apertou o botão de interesse, como *13/12/2026, 17:12:24*.

🔘 **Mensagem:** *Enviado* quando a mensagem da aba **WhatsApp** foi enviada a ela.

### Quem assistiu

No topo da janela, o bloco **Quem assistiu** age sobre o público inteiro de uma vez: *"Ponha uma tag ou mande uma campanha para todos de uma vez."* **Para quem** mostra quantas pessoas entram na ação, como *Todos que assistiram (N)*. Sem nenhuma pessoa com WhatsApp no grupo, a tela avisa *"Ninguém com WhatsApp neste grupo ainda."*

🔘 **Adicionar tag:** põe a tag escolhida na conversa de cada pessoa. A tela explica: *"A tag vai para a conversa de cada pessoa na conexão da live, sem abrir atendimento nem mudar quem atende."*

🔘 **Criar campanha:** cria a lista de contatos **Live: <título da live> (data)**, com quem assistiu, e avisa *"Lista com N contato(s) criada. Agora escolha a mensagem da campanha."*

O mesmo bloco aparece no estúdio da live encerrada.

### A planilha

🔘 **Exportar CSV:** baixa a planilha `live-<código da live>.csv`, separada por ponto e vírgula, com as colunas **Nome**, **WhatsApp**, **E-mail**, **Entrou em**, **Interesse em**, **Mensagem enviada em** e **Motivo do não envio**.

⚠️ As datas da planilha vêm em UTC, três horas à frente do horário de Brasília: o interesse das 17:12 na janela aparece como 20:12 na planilha.

## Histórico do chat

Clique em **Histórico do chat**, na linha da live. Quem modera abre o mesmo histórico pelo botão **Histórico**, na moderação. A janela explica: *"Tudo o que passou pelo chat, na ordem, com cada transmissão e cada limpeza. O que saiu do chat de quem assiste continua aqui."*

Cada linha traz a data, quem escreveu, o telefone e o texto. Entre as mensagens ficam os momentos da live, com o nome de quem agiu, como:

➡️ *Live começou · 13/12/2026, 17:11:59 · Ana*

➡️ *Tocou no botão de interesse*

➡️ *Chat limpo (só as de quem assiste) · … · Ana*

A mensagem que a moderação apagou continua no histórico com a marca **apagada**, e a que saiu numa limpeza, com a marca **fora do chat**.

🔘 **Baixar planilha:** baixa o histórico em planilha, com as colunas `id`, `quando`, `tipo`, `autor`, `telefone`, `texto`, `apagada` e `limpa_do_chat`. A coluna `tipo` separa as mensagens (`mensagem`), as do organizador (`organizador`), os interesses (`interesse`), as limpezas (`limpeza`) e o começo e o fim de cada transmissão (`transmissao`). As datas também vêm em UTC.

## Quem vê

O atendente e o supervisor abrem **Participantes**. O atendente vê as colunas e o **Exportar CSV**, sem o bloco **Quem assistiu**. O **Histórico do chat**, na linha da live, é do administrador; quem modera a live chega a ele pela moderação.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Limpei o chat durante a live. Dá para ver o que foi dito?** Sim. Tudo continua no **Histórico do chat**, com a marca **fora do chat** nas mensagens que saíram da tela de quem assiste.
>
> **Quero mandar uma oferta só para quem assistiu.** Na janela **Participantes**, clique em **Criar campanha**: a lista **Live: <título da live> (data)** é criada com quem assistiu, e a campanha segue a partir dela.
>
> **As horas da planilha não batem com as da tela.** A planilha usa UTC, três horas à frente do horário de Brasília. Subtraia 3 horas para comparar.
