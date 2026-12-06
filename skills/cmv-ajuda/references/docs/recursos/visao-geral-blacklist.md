# Visão Geral Blacklist

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/visao-geral-blacklist
- **Categoria:** Recursos
- **Menu:** Blacklist › Visão Geral Blacklist

---

🧩 A tela **Blacklist** reúne os números bloqueados na empresa. No topo, três contadores resumem a lista: **Números bloqueados**, **Tentativas de contato** e **Mensagens ignoradas**. É nessa tela que o número é bloqueado, um por vez ou por planilha, que o histórico de cada número é consultado e que o bloqueio é alterado ou desfeito.

A tela tem duas abas: **NÚMEROS**, com a lista dos números, e **AUDITORIA**, com o registro de quem incluiu, alterou ou desbloqueou cada um.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Blacklist**.
>
> ➡️ Clique em **BLOQUEAR NÚMERO**, preencha o **Número** e o **Motivo** e clique em **BLOQUEAR**.
>
> ➡️ Para bloquear vários números de uma vez, clique em **IMPORTAR** e envie a planilha.
>
> ➡️ No menu **Ações** de cada linha, use **Ver histórico**, **Alterar** ou **Desbloquear**.

## A lista de números

🔘 **Buscar por número, nome ou motivo:** acha o número na lista pelo número, pelo nome ou por um trecho do motivo.

🔘 **Situação:** **Bloqueados**, **Desbloqueados e vencidos** ou **Todos**.

Cada linha da lista mostra:

◽ **Contato:** o nome e o número, como *+55 (41) 90000-0001*.

◽ **Motivo:** por que o número foi bloqueado.

◽ **Tentativas:** quantas vezes o número procurou a empresa desde o bloqueio.

◽ **Última tentativa:** quando foi a mais recente.

◽ **Situação:** se o número está bloqueado ou já foi desbloqueado.

No menu **Ações** da linha ficam **Ver histórico**, **Alterar** e **Desbloquear**. No número desbloqueado, ficam **Ver histórico** e **Bloquear de novo**.

## Como bloquear um número

Clique em **BLOQUEAR NÚMERO**. A janela **Bloquear número** tem:

🔘 **Número:** o número com DDD. Nas palavras da tela, *"Número do Brasil não precisa do 55."* O 55 entra sozinho, e o número de fora do Brasil vai com o código do país. Número sem DDD é recusado: *"Use o número com DDD (e o código do país, se for de fora do Brasil)."*

🔘 **Nome:** o nome de quem usa o número, com até 120 caracteres.

🔘 **Motivo:** por que o número está sendo bloqueado, com até 200 caracteres. Nas palavras da tela, o motivo *"Aparece na lista e no histórico."*

🔘 **Observações:** detalhes do bloqueio, com até 2.000 caracteres, que aparecem no histórico do número.

🔘 **Bloqueado até:** a data em que o bloqueio termina, de hoje em diante. Nas palavras da tela, *"Vazio: bloqueado até alguém desbloquear."*

Clique em **BLOQUEAR**: aparece o aviso *"Número bloqueado."*, e o número entra na lista.

⚠️ O número que já está na **Blacklist** não entra de novo, com ou sem o 55. Para mudar o motivo ou a data, use **Alterar**.

## Como importar uma planilha

Clique em **IMPORTAR**. Nas palavras da tela: *"Envie uma planilha (CSV ou Excel) com a coluna número e, se quiser, nome, motivo, observações e validade (DD/MM/AAAA). Até 5.000 linhas."*

🔘 **BAIXAR O MODELO:** baixa a planilha com as colunas `numero`, `nome`, `motivo`, `observacoes` e `validade`, e duas linhas de exemplo.

🔘 **Motivo para as linhas sem motivo:** o motivo usado nas linhas da planilha que vieram sem motivo. Nas palavras da tela, *"Vazio: a linha sem motivo não entra."*

Clique em **IMPORTAR**. A janela mostra o resumo, como *"7 linhas: 2 bloqueados, 0 bloqueados de novo, 1 já estavam na lista."*, e lista cada linha que não entrou, com o motivo: *sem motivo*, *número inválido*, *repete a linha 2*, *validade já passou*.

## Histórico, alteração e desbloqueio

🔘 **Ver histórico:** abre o **Histórico do número**, com os totais de **Tentativas**, **Mensagens** e **Conexões procuradas**, o motivo, as observações, desde quando o número está bloqueado e até quando. Abaixo vêm as tentativas de contato, com **Protocolo**, **Conexão**, **Quando** e **Mensagens ignoradas**, e o registro de quem incluiu ou alterou o bloqueio do número.

🔘 **Alterar:** abre **Alterar bloqueio**, com os mesmos campos, menos o número. Nas palavras da tela, *"O número não muda. Para trocar, desbloqueie este e bloqueie o outro."* Apagar a data do **Bloqueado até** deixa o número bloqueado até alguém desbloquear. Ao salvar, aparece *"Bloqueio alterado."*.

🔘 **Desbloquear:** pede confirmação, *"Desbloquear o número?"*, e avisa que o número volta a falar com a empresa em todos os canais e que o histórico das tentativas continua guardado. Clique em **OK** para desbloquear.

## A aba Auditoria

A aba **AUDITORIA** tem uma linha por ação na **Blacklist** — *incluiu*, *alterou*, *desbloqueou* ou *bloqueou de novo* —, com a data, a origem, como *pela tela da Blacklist* ou *pela importação*, e o usuário que fez. Sem nenhuma ação, a aba mostra *"Nada registrado ainda."*.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Preciso digitar o 55 no Número da Blacklist?** Não, para número do Brasil: digite com o DDD, e o 55 entra sozinho. Número de fora do Brasil vai com o código do país.
>
> **Dá para bloquear um número na Blacklist só por alguns dias?** Dá. Preencha **Bloqueado até** com a data em que o bloqueio termina. Vazio, o número fica bloqueado até alguém desbloquear.
>
> **Como troco o número de um bloqueio da Blacklist?** O número não muda no **Alterar**. Desbloqueie o número antigo e bloqueie o novo.
>
> **Por que uma linha da planilha não entrou na Blacklist?** O resumo da importação lista cada linha recusada com o motivo: sem motivo (com o **Motivo para as linhas sem motivo** vazio), número inválido, linha repetida na planilha ou validade que já passou. O número que já estava bloqueado conta em *já estavam na lista*.
>
> **Agendei uma mensagem para um número da Blacklist e ela não foi enviada.** É o esperado: o agendamento é aceito, mas nada é enviado ao número bloqueado, e o agendamento fica com erro, pelo motivo *Número na Blacklist*. Para enviar, desbloqueie o número e agende de novo.
>
> **Desbloquear apaga as tentativas do número na Blacklist?** Não. O histórico das tentativas continua guardado e aparece no **Ver histórico**, também depois do desbloqueio.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Importar a planilha sem a coluna motivo:** as linhas sem motivo não entram e aparecem no resumo como *sem motivo*. **Solução:** preencha a coluna `motivo` da planilha ou o campo **Motivo para as linhas sem motivo** antes de clicar em **IMPORTAR**.
>
> **Digitar o número sem DDD:** a janela recusa e pede o número com DDD. **Solução:** digite o DDD e o número; para número de fora do Brasil, também o código do país.
