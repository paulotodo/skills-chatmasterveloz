# Webhook dos Serviços

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/webhook-dos-servicos
- **Categoria:** APIs
- **Menu:** Webhooks › Webhook dos Serviços

---

🧩 Quer que o sistema da sua empresa saiba na hora que uma ordem de serviço foi aberta, que o orçamento foi aprovado, que um pagamento entrou ou que um cliente marcou horário? O **Webhook dos Serviços** avisa o seu sistema a cada mudança nos **Serviços**. Nas palavras da tela, *"Avisamos o seu sistema a cada mudança nos Serviços, com os dados completos. Só endereços https:// e sempre assinados com o token da empresa."*

O **Webhook dos Serviços** cobre só os **Serviços**. As conversas com os clientes são avisadas pelos webhooks da Conexão e do Setor.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Serviços** e abra a aba **Webhook**.
>
> ➡️ Preencha a **URL do webhook** com o endereço do seu sistema e clique em **Salvar**.

## Onde ligar

🔘 **URL do webhook:** o endereço que recebe todos os eventos dos **Serviços** da empresa. Ele precisa começar com **https://**; outro endereço é recusado com *"O webhook precisa ser um endereço https:// fora deste servidor."* Ao salvar, a tela avisa *"Webhook salvo."* Apagar o endereço e salvar desliga os avisos.

## O nome do evento

Tudo chega no mesmo endereço, e o nome do evento vai no cabeçalho `X-Servicos-Evento`.                                                                                              

| Evento | O que aconteceu |
|---|---|
| `configuracao-alterada` | a configuração dos Serviços mudou |
| `item-criado` · `item-alterado` · `item-removido` | uma peça ou um serviço do catálogo foi criado, mudou ou foi removido |
| `estoque-baixo` | uma peça chegou ao estoque mínimo |
| `ordem-criada` · `ordem-alterada` · `ordem-reaberta` | uma ordem de serviço foi aberta, teve o cadastro alterado ou foi reaberta |
| `ordem-em-analise` · `orcamento-enviado` · `orcamento-aprovado` · `orcamento-recusado` | a ordem entrou em análise, ou o orçamento foi enviado, aprovado ou recusado |
| `aguardando-peca` · `servico-iniciado` · `servico-concluido` · `equipamento-entregue` · `ordem-cancelada` | a ordem passou a aguardar peça, o serviço começou ou terminou, o equipamento foi entregue ou a ordem foi cancelada |
| `item-da-ordem-adicionado` · `item-da-ordem-alterado` · `item-da-ordem-removido` | uma peça ou um serviço foi acrescentado ao orçamento da ordem, mudou ou foi removido |
| `pagamento-registrado` · `pagamento-estornado` · `ordem-paga` | um pagamento entrou ou foi estornado, ou a ordem ficou paga |
| `nota-adicionada` · `anexo-adicionado` · `anexo-alterado` · `anexo-removido` | uma nota da equipe foi escrita, ou um arquivo foi anexado, mudou (como a caixa **O cliente vê**) ou foi removido |
| `prova-da-arte-enviada` · `prova-da-arte-aprovada` · `prova-da-arte-ajustes` | uma prova da arte foi enviada ao cliente, ou o cliente aprovou a arte ou pediu ajustes |
| `aviso-enviado` · `aviso-nao-enviado` · `avisos-alterados` | um aviso ao cliente foi enviado ou não pôde ser enviado, ou os avisos da aba **Avisos** mudaram |
| `cobranca-gerada` · `cobranca-cancelada` · `cobranca-paga` | um link de pagamento foi gerado, cancelado ou pago |
| `agenda-alterada` | a configuração da agenda mudou |
| `agendamento-criado` · `agendamento-alterado` · `agendamento-confirmado` · `agendamento-concluido` · `agendamento-faltou` · `agendamento-cancelado` | um horário foi marcado, mudou, foi confirmado ou concluído, teve a falta registrada ou foi cancelado |
| `agendamento-virou-ordem` | um horário virou ordem de serviço |
| `agendamento-remarcacao-pedida` | o cliente pediu para remarcar o horário |
| `proximo-marcado` | o próximo horário do pet foi marcado na entrega |
| `item-do-cliente-criado` · `item-do-cliente-alterado` · `item-do-cliente-removido` | um pet foi cadastrado na ficha do tutor, mudou ou foi removido |
| `retorno-alterado` · `retorno-enviado` · `retorno-nao-enviado` | os avisos de retorno do petshop mudaram, ou um aviso de retorno foi enviado ou não pôde ser enviado |
| `retorno-do-relatorio` | a mensagem de retorno foi enviada pelo **Relatório** |
| `aviso-do-agendamento-enviado` · `aviso-do-agendamento-nao-enviado` | um aviso de horário foi enviado ou não pôde ser enviado |

## Como saber que o aviso veio daqui

Todo aviso do **Webhook dos Serviços** vai assinado com o **Token da Empresa**. Nas palavras da tela: *"O nome do evento vai no cabeçalho X-Servicos-Evento e a assinatura (sha256= e o HMAC do corpo com o token da empresa) em X-Assinatura-Servicos."*                  

| Cabeçalho | O que leva |
|---|---|
| `X-Servicos-Evento` | o nome do evento |
| `X-Assinatura-Servicos` | `sha256=` e a assinatura do corpo, em HMAC com o **Token da Empresa** |

Para conferir, calcule o HMAC-SHA256 do corpo recebido com o seu **Token da Empresa** e compare com o valor depois de `sha256=`.

Sem o **Token da Empresa**, os avisos ficam parados, e a aba avisa *"Os avisos estão parados: gere o token da empresa em Configurações para assinar os envios."* Gere o token no menu **Configurações  ›  Token da Empresa**.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O Webhook dos Serviços avisa as mensagens dos clientes?** Não. Ele cobre só os eventos dos **Serviços**: as ordens, os orçamentos, a prova da arte, os pagamentos, o catálogo, os avisos e a agenda. As mensagens são avisadas pelos webhooks da Conexão e do Setor.
>
> **Como sei qual evento chegou no Webhook dos Serviços?** Pelo cabeçalho `X-Servicos-Evento`, que leva o nome do evento, como `orcamento-aprovado`.

> **[ERROS]**
>
> #### Erros Comuns
>
> **Endereço recusado ao salvar:** a tela avisa *"O webhook precisa ser um endereço https:// fora deste servidor."* **Solução:** use um endereço do seu sistema que comece com **https://**.
>
> **Avisos parados:** a aba **Webhook** avisa que os avisos estão parados por falta do token. **Solução:** gere o **Token da Empresa** no menu **Configurações  ›  Token da Empresa**.
