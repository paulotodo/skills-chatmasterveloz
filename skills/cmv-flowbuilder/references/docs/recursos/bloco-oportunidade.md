# Oportunidade

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/bloco-oportunidade
- **Categoria:** Recursos
- **Menu:** FlowBuilder Nativo › Blocos › Oportunidade

---

🧩 O bloco **Oportunidade** registra o negócio no CRM sem ninguém digitar nada: quando o fluxo passa por ele, nasce uma oportunidade para o contato da conversa, no funil e na etapa escolhidos, já com produto, valor e origem.

Ideal para:

☑️ **Captação pelo robô:** o cliente escolheu *Quero um orçamento* no menu, e a negociação já aparece no Board para a equipe de vendas.

☑️ **Distribuir negócios:** cada fluxo pode deixar a oportunidade com um vendedor diferente.

☑️ **Vendedor da vez:** com o **Rodízio**, o atendimento vai para o próximo da vez e a oportunidade fica com a mesma pessoa.

**🏷️ Categoria: Dados**

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **FlowBuilder Nativo** e edite o fluxo.
>
> ➡️ Clique no **+** e escolha **Oportunidade**.
>
> ➡️ Em **Responsável**, escolha **Operador fixo** e o **Operador**, ou **Rodízio** e o **Rodízio cadastrado**.
>
> ➡️ Escolha o **Funil do CRM** e a **Etapa do Funil**, preencha o resto e clique em **Adicionar**.
>
> ➡️ Ligue o bloco ao fluxo e clique em **Salvar Fluxo**.

## Os campos do bloco

🔘 **Responsável:** como o bloco escolhe quem fica com a oportunidade. **Operador fixo** deixa a oportunidade sempre com a mesma pessoa; **Rodízio** deixa a escolha com um rodízio cadastrado.

🔘 **Operador:** aparece com **Operador fixo**. É quem fica como **responsável** pela oportunidade. É obrigatório: sem ele, a tela avisa *"Escolha um operador!"*.

🔘 **Rodízio cadastrado:** aparece com **Rodízio**, no lugar do **Operador**. A lista traz os rodízios do menu **Rodízios**; o que está desligado aparece com *(desativado)* depois do nome. É obrigatório: sem ele, a tela avisa *"Escolha um rodízio!"*. Nas palavras da tela: *"O rodízio distribui o atendimento com as regras dele, e a oportunidade fica com quem recebeu. Sem ninguém disponível, ela nasce sem responsável e passa para quem receber, se o rodízio aguarda na fila."*

🔘 **Funil do CRM:** o funil em que a oportunidade nasce. Também é obrigatório.

🔘 **Etapa do Funil:** a etapa de entrada. Sem escolha, vale a **Primeira etapa do funil**. A lista traz também as etapas de ganho e de perda.

🔘 **Produto / Serviço:** escolha um produto do catálogo ou digite um nome.

🔘 **Valor da Oportunidade:** o valor do negócio, em reais.

🔘 **Origem da venda:** de onde veio o negócio, entre as origens cadastradas no menu **CRM  ›  Cadastros do CRM**. O campo aparece quando há origem cadastrada.

🔘 **Unidades responsáveis:** as unidades da empresa que respondem pela venda, cadastradas no menu **CRM  ›  Minha evolução**, no ícone **Unidades e equipes**. Dá para marcar várias; **Selecionar todas** marca todas e vira **Limpar** quando todas estão marcadas.

🔘 **Mensagem da Oportunidade:** opcional. O texto vai para o campo **Informações adicionais** da oportunidade.

No desenho do fluxo, o bloco mostra o operador (com **Rodízio**, *Rodízio:* e o nome do rodízio), a etapa, a origem e o começo da mensagem. Ele tem uma saída: o fluxo continua depois dele.

## O que acontece quando o fluxo passa pelo bloco

🔘 Nasce uma oportunidade para o **contato da conversa**, ligada a ela — no Board, o card ganha o botão **Abrir conversa**.

🔘 Com **Operador fixo**, o **Operador** fica como responsável pela oportunidade. **A conversa não vai para ele:** o atendimento continua onde estava, no mesmo setor e com o mesmo atendente, ou sem nenhum.

🔘 Com **Rodízio**, o atendimento da conversa é distribuído pelas regras do rodízio escolhido, e a oportunidade nasce com quem recebeu o atendimento como responsável: a conversa e a oportunidade ficam com a mesma pessoa. Sem ninguém disponível, a oportunidade nasce sem responsável.

🔘 A oportunidade nasce com as **Unidades responsáveis** marcadas no bloco. Com mais de uma, a venda conta em cada unidade do jeito escolhido no menu **Configurações  ›  Opções  ›  Vendas**, seção **CRM**, em **Venda em várias unidades conta**.

🔘 A oportunidade nasce sem nome próprio. No Board, o card mostra o nome do contato.

⚠️ **O bloco não confere se o contato já tem oportunidade.** Cada passagem do fluxo pelo bloco cria uma nova. Um fluxo que tem só este bloco, ligado a um setor, cria uma oportunidade a cada mensagem que o cliente manda enquanto o atendimento espera no setor. Coloque o bloco num trecho que o cliente atravessa uma vez só — por exemplo, depois de uma escolha no **Menu**.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O bloco Oportunidade não aparece na lista de blocos.** Ele faz parte do CRM: aparece quando o plano da empresa inclui o CRM.
>
> **Quem fica com a conversa depois do bloco Oportunidade?** Depende do **Responsável**. Com **Operador fixo**, ninguém novo: o bloco não mexe no atendimento, e para mandar a conversa a alguém use depois dele o bloco **Operador** ou o bloco **Setor**. Com **Rodízio**, a conversa vai para quem o rodízio escolheu, e a oportunidade fica com a mesma pessoa.
>
> **O Rodízio do bloco Oportunidade segue as regras do rodízio?** Sim. A pessoa da vez sai das regras do rodízio cadastrado no menu **Rodízios**, as mesmas que ele usa para distribuir os atendimentos. Sem ninguém disponível, a oportunidade nasce sem responsável.
>
> **Onde vejo a mensagem que o bloco gravou?** Na oportunidade, no campo **Informações adicionais**.
>
> **Dá para escolher um produto cadastrado?** Sim. O campo **Produto / Serviço** lista os produtos do catálogo e também aceita um nome digitado.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Oportunidades repetidas no Board:** o fluxo passou várias vezes pelo bloco para o mesmo contato. **Solução:** mude o bloco para um trecho do fluxo que roda uma vez por atendimento, como depois de uma escolha do cliente.
