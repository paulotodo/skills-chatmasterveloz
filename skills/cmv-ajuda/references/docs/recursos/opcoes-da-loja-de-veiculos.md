# Opções da Loja de Veículos

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/opcoes-da-loja-de-veiculos
- **Categoria:** Recursos
- **Menu:** Loja de Veículos › Opções da Loja de Veículos

---

🧩 A seção **Loja de veículos**, nas Opções, liga o estoque do menu **Veículos** a dois serviços de fora: o webhook, que leva as mudanças do estoque a um sistema da loja, e o provedor da consulta de placa. A seção é do administrador da empresa.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Integrações e segurança** e vá até a seção **Loja de veículos**.
>
> ➡️ Para o webhook, preencha **Webhook da loja de veículos** e clique no **Salvar** do webhook.
>
> ➡️ Para a consulta de placa, preencha **Endereço da consulta de placa** e **Token do provedor** e clique no **Salvar** da consulta de placa.

## Webhook da loja de veículos

🔘 **Webhook da loja de veículos:** o endereço do sistema que recebe as mudanças do estoque. Nas palavras da tela, ele *"Recebe o veículo cadastrado, alterado ou removido e a troca de situação (disponível, reservado, vendido)."*

O endereço começa com `http://` ou `https://`, sem espaços. Fora disso, a tela avisa *"Use um endereço http:// ou https:// sem espaços."* e o **Salvar** fica desativado. Ao salvar, a tela confirma *"Salvo."*

Para desligar o webhook, apague o endereço e clique em **Salvar**.

## Consulta de placa

🔘 **Endereço da consulta de placa:** o endereço do provedor que a loja contratou, com `{placa}` no lugar da placa e, se o provedor pedir, `{token}` no lugar do token. Nas palavras da tela: *"O endereço do provedor que a sua loja contratou, com {placa} e, se ele pedir, {token}."*

🔘 **Token do provedor:** o token que o provedor entrega à loja. Nas palavras da tela: *"Fica guardado em segredo. Vazio mantém o atual."*

O endereço precisa começar com `https://` e ter `{placa}`. Fora disso, a tela avisa *"Use um endereço https:// com {placa}."* e o **Salvar** fica desativado. Os dois campos são gravados pelo mesmo **Salvar**.

Para desligar a consulta de placa, apague o endereço e clique em **Salvar**. Sem o endereço, o botão **Consultar a placa** do cadastro do veículo avisa *"Configure a consulta de placa em Configurações → Integrações e segurança."*

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Onde consigo o endereço e o token da consulta de placa?** Com o provedor de consulta de placa que a loja contratou: o endereço e o token vêm dele. No endereço, troque a placa por `{placa}` e o token por `{token}`.
>
> **Deixei o Token do provedor vazio ao salvar. Perdi o token?** Não. Nas palavras da tela, *"Vazio mantém o atual."* Para trocar o token, digite o novo e salve.
>
> **O supervisor não vê a seção Loja de veículos nas Opções.** É o esperado: a seção **Loja de veículos**, com o webhook e a consulta de placa, é só do administrador da empresa.
