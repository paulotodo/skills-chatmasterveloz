# Tabela FIPE e Consulta de Placa

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/tabela-fipe-e-consulta-de-placa
- **Categoria:** Recursos
- **Menu:** Loja de Veículos › Tabela FIPE e Consulta de Placa

---

🧩 Dois atalhos do cadastro do veículo trazem dados prontos: a **Tabela FIPE**, que preenche o valor de referência do mercado e os dados do modelo, e a **consulta de placa**, que busca a placa no provedor que a loja contratou. Os dois ficam no topo da janela **Novo veículo** e **Editar veículo**, no menu **Veículos**.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Na janela do veículo, escolha o **Tipo**.
>
> ➡️ Na **Tabela FIPE**, escolha a **Marca**, o **Modelo** e o **Ano do modelo**, e clique em **Usar FIPE**.
>
> ➡️ Confira os campos preenchidos, digite o **Preço** e clique em **Salvar**.

## Tabela FIPE

As três listas abrem uma depois da outra: o **Modelo** só depois da **Marca**, e o **Ano do modelo** só depois do **Modelo**. As marcas mudam com o **Tipo** do veículo, e o **Usar FIPE** fica disponível depois do ano escolhido.

Ao clicar em **Usar FIPE**, a tela avisa *"Valor da FIPE preenchido. Confira antes de salvar."*

🔘 **O que o Usar FIPE preenche:** o **Valor FIPE**, o **Ano do modelo** e o **Combustível**, e a **Marca** e o **Modelo** do veículo quando estão vazios.

🔘 **O que ele não preenche:** o **Preço**, a **Versão** e o **Ano de fabricação**.

🔘 **A linha da FIPE:** abaixo do preço, a tela mostra o código do veículo na tabela e o mês da consulta, como *FIPE 005490-9 · tabela de dezembro de 2026*.

Ao abrir o veículo de novo, as listas da **Tabela FIPE** voltam vazias, e a linha com o código e o mês continua.

## Consulta de placa

A consulta de placa usa o provedor que a loja contratou, configurado pelo administrador no menu **Configurações  ›  Opções  ›  Integrações e segurança**, seção **Loja de veículos**.

O botão **Consultar a placa** fica disponível quando a **Placa** tem os sete caracteres. Sem o provedor configurado, a tela avisa *"Configure a consulta de placa em Configurações → Integrações e segurança."*

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O valor da Tabela FIPE entra no preço do veículo?** Não. O **Usar FIPE** preenche o **Valor FIPE**; o **Preço** é sempre digitado pela loja.
>
> **Por que as listas da Tabela FIPE aparecem vazias quando abro um veículo salvo?** As listas servem só para a consulta e voltam vazias a cada abertura. O que a consulta preencheu continua nos campos do veículo, e a linha *FIPE … · tabela de …* mostra o código e o mês.
>
> **Cliquei em Consultar a placa e a tela pediu para configurar a consulta.** A loja ainda não tem o provedor da consulta de placa configurado. Quem configura é o administrador da empresa, no menu **Configurações  ›  Opções  ›  Integrações e segurança**, seção **Loja de veículos**.
>
> **Não acho a marca da moto na Tabela FIPE.** Confira o **Tipo** do veículo: as marcas da **Tabela FIPE** mudam com ele. Escolha **Moto** e abra a lista **Marca** de novo.
