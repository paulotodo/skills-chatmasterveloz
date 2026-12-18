# Análise e de-para em Importar atendimentos

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/analise-e-de-para-em-importar-atendimentos
- **Categoria:** Recursos
- **Menu:** Importar atendimentos › Análise e de-para em Importar atendimentos

---

🧩 Com o acesso conferido, a **Análise** do **Importar atendimentos** lê cada atendimento da exportação e monta as listas da origem: as conexões, os departamentos e os atendentes. O **De-para** liga cada item dessas listas a uma Conexão, a um Setor e a um usuário daqui, e é ele que decide onde cada atendimento importado entra.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Depois do **Testar acesso**, clique em **Analisar** e espere o fim da leitura.
>
> ➡️ No **De-para**, escolha o destino de cada conexão, departamento e atendente da origem.
>
> ➡️ Ajuste as opções e clique em **Salvar de-para**.

## Análise

Antes do teste de acesso, o **Analisar** fica desativado, e a tela avisa *"Teste o acesso antes de analisar."* e mostra *"Ainda não analisada."*

Depois do teste, o **Analisar** lê os atendimentos da exportação. A tela mostra quantos foram lidos, como *"120 de 120 atendimentos lidos (100%)"*, e, no fim, *"Análise concluída. Confira o de-para abaixo."*

Analisada a origem, o botão passa a **Analisar de novo (novos atendimentos)**, para ler os atendimentos que entraram na exportação depois.

## De-para

Nas palavras da tela: *"Ligue cada item da origem ao correspondente daqui. As sugestões vêm pelo nome (conexões e Setores) e pelo e-mail (atendentes)."*

🔘 **Conexões:** cada conexão da origem e a Conexão daqui que recebe os atendimentos dela.

🔘 **Conexão padrão:** nas palavras da tela, *"Para os atendimentos de conexões sem destino."*

🔘 **Departamentos:** cada departamento da origem e o Setor daqui, no quadro de título *Departamentos → Setores*.

🔘 **Atendentes:** cada atendente da origem e o usuário daqui.

O título de cada quadro mostra quantos itens ainda estão sem destino, como *(2 sem destino)*. Antes da análise, os quadros avisam *"Nada ainda: a análise preenche esta lista."*

## As opções

🔘 **Atendente que não existe mais:** *Sem atendente (o aberto vai para o Aguardando do Setor)* ou *Para um usuário de histórico*, que abre a lista **Usuário de histórico** para escolher quem recebe esses atendimentos.

🔘 **Mensagens de sistema (abertura, encerramento, transferência):** *Importar como evento no histórico* ou *Não importar*.

🔘 **Horário de corte (opcional):** a data e a hora da virada. Nas palavras da tela: *"Mensagens criadas depois deste horário não entram (para a virada)."*

Ao clicar em **Salvar de-para**, a tela confirma *"De-para salvo."*

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O botão Analisar do Importar atendimentos está desativado.** A análise só começa depois de um **Testar acesso** que deu certo. Teste o acesso da **Origem** e clique em **Analisar** de novo.
>
> **A exportação recebeu atendimentos novos depois da análise.** Clique em **Analisar de novo (novos atendimentos)**: a análise lê os atendimentos que entraram na exportação depois.
>
> **Uma conexão da plataforma antiga não existe aqui. O que faço no de-para?** Deixe a conexão sem destino e escolha a **Conexão padrão**: nas palavras da tela, ela vale *"Para os atendimentos de conexões sem destino."*
>
> **Para que serve o Horário de corte do de-para?** Para a virada: se a plataforma antiga segue em uso até o dia da troca, as mensagens criadas depois do horário escolhido ficam de fora. Nas palavras da tela: *"Mensagens criadas depois deste horário não entram (para a virada)."*
