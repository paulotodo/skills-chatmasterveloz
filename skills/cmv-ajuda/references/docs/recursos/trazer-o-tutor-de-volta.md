# Trazer o Tutor de Volta

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/trazer-o-tutor-de-volta
- **Categoria:** Recursos
- **Menu:** Serviços › Trazer o Tutor de Volta

---

🧩 O banho do Rex foi há quarenta dias e ninguém lembrou de chamar o tutor? O cliente que vinha toda semana some sem aviso, a vacina vence sem lembrete, e a agenda da semana seguinte fica vazia enquanto o tutor espera alguém mandar mensagem.

No tipo de negócio **Petshop, banho e tosa**, os **Serviços** têm um caminho para o pet voltar: o intervalo de retorno de cada serviço, o próximo horário marcado na hora da entrega, os avisos de retorno da aba **Avisos** e, no **Relatório**, a lista dos pets que não voltam.

Ideal para:

☑️ **Próximo banho marcado na saída:** a entrega do pet já abre a marcação do próximo horário, com o dia sugerido.

☑️ **Retorno pelo intervalo do serviço:** cada serviço diz de quantos em quantos dias o pet costuma voltar.

☑️ **Pets sumidos à vista:** o **Relatório** separa os pets sem visita há 30 dias ou mais e sem horário marcado.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Serviços**, abra a aba **Produtos e serviços** e preencha o **Retorno em (dias)** de cada serviço.
>
> ➡️ Na aba **Avisos**, na seção **Trazer o tutor de volta**, ligue os avisos que quiser, ajuste o texto e clique em **Salvar**.
>
> ➡️ Na entrega, **Entregar ao tutor** abre **Marcar o próximo horário**: escolha o horário e clique em **Marcar**.

## O intervalo de retorno

🔘 **Retorno em (dias):** no **Novo serviço** da aba **Produtos e serviços**, só no petshop. Nas palavras da tela, *"O aviso do próximo banho sai depois desses dias. Vazio: sem aviso."*

🔘 **Próximo banho em (dias):** na ficha do pet, para o pet que volta num ritmo diferente do serviço. Nas palavras da tela, *"Vazio: o intervalo do serviço."*

## Marcar o próximo horário na entrega

Ao clicar em **Entregar ao tutor**, o atendimento passa a **Entregue ao tutor** e a janela **Marcar o próximo horário** abre na hora. Ela mostra o **Pet**, o **Serviço** e o **Profissional** do atendimento e o intervalo, como *"Volta a cada 7 dias."*

🔘 **Dia:** já vem com a data da entrega mais o intervalo de retorno, e os horários livres do dia aparecem como botões.

🔘 **Marcar:** marca o próximo horário com o mesmo serviço, o mesmo porte e o mesmo profissional; a tela avisa *"Próximo horário marcado."*

🔘 **Agora não:** fecha a janela sem marcar.

Depois da entrega, o botão **Marcar o próximo**, no atendimento, abre a mesma janela. Se o pet já tem horário, a tela avisa, como *"Este pet já tem horário marcado para 22/12/2026 10:00."*

Sem serviço do catálogo no atendimento, a janela mostra *"Serviço: Sem serviço do catálogo"*, *"Profissional: Qualquer profissional"* e *"Sem intervalo de retorno: escolha o dia."*

## Os avisos de retorno

Só no petshop, a aba **Avisos** tem a seção **Trazer o tutor de volta**, com três avisos. Cada um tem o interruptor, o texto e as variáveis:

🔘 **Hora do próximo banho:** nas palavras da tela, *"Passado o intervalo do serviço (ou da ficha do pet) desde a última entrega, sem horário marcado."* O texto padrão: *"Olá, {{cliente}}! Já faz {{dias}} dias do último banho do {{pet}}. Vamos marcar? {{link}}"*

🔘 **Vacina e antipulgas vencendo:** *"Alguns dias antes do vencimento que está na ficha do pet."*, com quantos dias antes. O texto padrão: *"Olá, {{cliente}}! A {{vacina}} do {{pet}} vence em {{data}}. Que tal já deixar agendado? {{link}}"*

🔘 **Aniversário do pet:** *"No dia do aniversário (pela data de nascimento da ficha)."* O texto padrão: *"Olá, {{cliente}}! Hoje é aniversário do {{pet}}! Toda a equipe da {{empresa}} deseja muitas felicidades."*

As variáveis da seção são `{{cliente}}`, `{{pet}}`, `{{dias}}`, `{{link}}`, `{{servico}}`, `{{vacina}}`, `{{data}}`, `{{idade}}` e `{{empresa}}`.

O vencimento das vacinas e a data de nascimento vêm da ficha do pet: sem eles preenchidos, o aviso da vacina e o do aniversário não têm de onde partir.

## As fotos que o tutor vê

No atendimento, cada arquivo de **Fotos e arquivos** tem a caixa **O cliente vê**. Marcada, a foto aparece no bloco **Fotos** da página que o tutor abre pelo link do atendimento.

Na aba **Avisos**, o aviso **Pet pronto** e o de entrega têm a opção **Mandar junto as fotos que o cliente vê**.

## O Relatório

A aba **Relatório** só existe no petshop, e só o administrador a vê. Nas palavras da tela, *"Os atendimentos entregues no período, as faltas da agenda e os pets que não voltam. Só o administrador vê."*

🔘 **De** e **Até:** o período do relatório.

🔘 **Os números do período:** **Atendimentos**, **Faturamento**, **Recebido**, **Ticket médio**, **Tempo médio** e **Faltas**, como *1 / 2 (50%)*.

🔘 **Por profissional**, **Por serviço** e **Por porte:** os atendimentos do período divididos de cada jeito.

🔘 **Pets que não voltam:** separados em **30 a 59**, **60 a 89** e **90 dias ou mais**. Nas palavras da tela, *"A última visita foi há 30 dias ou mais e não há horário marcado."* A faixa sem nenhum pet mostra *"Nenhum pet nesta faixa."*

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O Marcar o próximo horário não sugere o dia. Por quê?** O serviço do atendimento não tem **Retorno em (dias)**, ou o atendimento não tem serviço do catálogo: a janela pede *"Sem intervalo de retorno: escolha o dia."* Preencha o **Retorno em (dias)** do serviço na aba **Produtos e serviços**.
>
> **O tutor pediu para não receber os avisos de retorno. Onde marco?** Na ficha do pet, na opção **Não enviar os avisos de retorno (o tutor pediu)**. Nas palavras da aba **Avisos**, os avisos de retorno *"Não vão a quem pediu para não receber (na ficha do pet)."*
>
> **Um pet volta a cada 15 dias e o serviço está com 30. Mudo o serviço?** Não precisa. Preencha o **Próximo banho em (dias)** na ficha desse pet: vazio, vale o intervalo do serviço.
>
> **O atendente não vê a aba Relatório.** É o esperado: a aba **Relatório** é só do administrador.
