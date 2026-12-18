# Visão Geral Importar atendimentos

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/visao-geral-importar-atendimentos
- **Categoria:** Recursos
- **Menu:** Importar atendimentos › Visão Geral Importar atendimentos

---

🧩 O menu **Importar atendimentos** abre a tela que traz o histórico de outra plataforma. Nas palavras da tela: *"Traga os atendimentos, contatos e mensagens de outra plataforma. Os dados são lidos direto do armazenamento (compatível com S3) com uma chave somente leitura; nada é alterado na origem."*

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Importar atendimentos**.
>
> ➡️ Preencha a **Origem**, clique em **Salvar** e depois em **Testar acesso**.
>
> ➡️ Clique em **Analisar**, ligue os itens no **De-para**, clique em **Salvar de-para** e, no quadro **Importação**, em **Importar**.

## As etapas da tela

Cada seção do **Importar atendimentos** aparece só quando a anterior foi feita:

➡️ **Origem:** o armazenamento onde está a exportação, com o nome, o endereço, o bucket e a chave de acesso. Salva a origem, aparecem o **Testar acesso** e a **Análise**.

➡️ **Análise:** a leitura de cada atendimento da exportação, que monta as listas da origem.

➡️ **De-para:** liga cada conexão, departamento e atendente da origem a uma Conexão, a um Setor e a um usuário daqui, com as opções da importação.

➡️ **Importação:** traz os atendimentos com o de-para salvo.

## O que a importação traz

Nas palavras do quadro **Importação**: *"Traz os contatos, os atendimentos (com o status e o atendente do de-para), as mensagens com a data original, as respostas citadas e os arquivos. Pode pausar e retomar; importar de novo não duplica nada."*

## Mais de uma importação

Depois da primeira importação salva, o topo da tela ganha um seletor com o nome de cada importação e a opção **Nova importação**, que abre a **Origem** vazia para uma importação nova.

## Apagar uma importação

O botão **Apagar**, na **Origem**, abre a janela **Apagar esta importação?**: *"Apaga a configuração e a análise. O que já foi importado continua aqui."* Ao clicar em **OK**, a tela volta ao formulário vazio.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Apagar uma importação apaga os atendimentos que ela trouxe?** A janela **Apagar esta importação?** responde: *"Apaga a configuração e a análise. O que já foi importado continua aqui."*
>
> **Como começo uma segunda importação sem perder a primeira?** No seletor do topo da tela **Importar atendimentos**, escolha **Nova importação**: a **Origem** abre vazia, e a importação anterior continua no seletor.
