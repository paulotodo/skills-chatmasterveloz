# Loja de Veículos

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/loja-de-veiculos
- **Categoria:** Recursos
- **Menu:** Loja de Veículos

---

🧩 O estoque da loja está numa planilha, as fotos de cada carro estão no celular de quem atende e, para dizer o valor da Tabela FIPE, alguém abre outro site no meio da conversa? E, quando o cliente pergunta se o carro ainda está disponível, ninguém tem certeza se ele já foi vendido?

A **Loja de Veículos** guarda o estoque de carros, motos e caminhões dentro da plataforma, no menu **Veículos**. Cada veículo tem as fotos, o preço, a quilometragem, os opcionais e a situação (disponível, reservado, vendido ou inativo), e o valor da Tabela FIPE entra no cadastro sem sair da tela. Com um provedor de consulta de placa contratado pela loja, a busca pela placa fica no próprio cadastro.

A equipe inteira consulta e atualiza o mesmo estoque, e as mudanças podem ser enviadas a um sistema da loja por um webhook.

## Como a Loja de Veículos se organiza

⚡ **Visão Geral e Permissões** — a lista do estoque e o que cada pessoa da equipe pode fazer nela.

⚡ **Cadastrar** — o cadastro do veículo, a Tabela FIPE e a consulta de placa, e as fotos.

⚡ **Configurar** — as opções da loja, com o webhook e o provedor da consulta de placa.

## O que decidir antes de começar

➡️ **Quem cuida do estoque.** Administrador, supervisor e atendente cadastram, editam e removem veículos, inclusive os que outra pessoa cadastrou. Combine com a equipe quem muda a situação do veículo vendido ou reservado, para a lista dizer a verdade a quem atende.

➡️ **A consulta de placa.** Ela depende de um provedor contratado pela loja, com o endereço e o token dele. Sem o provedor, o cadastro funciona do mesmo jeito, com os dados digitados e a Tabela FIPE.

➡️ **Um sistema que recebe as mudanças.** Se a loja tem site ou sistema próprio de estoque, ele pode receber pelo webhook os veículos cadastrados, alterados e removidos e as trocas de situação.

➡️ **Quais veículos destacar.** O veículo marcado como destaque ganha uma estrela e aparece no topo da lista.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Os clientes veem o estoque da Loja de Veículos?** Não. O menu **Veículos** é o estoque interno da equipe: a plataforma não tem uma página pública com os veículos.
>
> **Preciso contratar a consulta de placa para usar a Loja de Veículos?** Não. A consulta de placa é opcional: sem ela, os dados do veículo são digitados, e o valor da Tabela FIPE continua no cadastro.
