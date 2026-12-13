# Permissões Reservas

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/permissoes-reservas
- **Categoria:** Recursos
- **Menu:** Reservas › Permissões Reservas

---

🧩 As Reservas não mostram a mesma coisa para todo mundo. A equipe inteira trabalha na **Agenda de reservas**; montar as Reservas, ler os números do relatório e ligar o webhook ficam com o administrador.

## O que cada perfil faz                                                

| Nas Reservas | Administrador | Supervisor | Atendente |
|---|---|---|---|
| Itens do menu | **Agenda de reservas** e **Reservas** | **Agenda de reservas** | **Agenda de reservas** |
| Salvar no menu **Reservas** (página, recursos, ofertas, pacotes, horários, bloqueios, avisos e webhook) | sim | não | não |
| Ver os números da aba **Relatório** | sim | não | não |
| Botões **Nova reserva** e **Pacotes** na **Agenda de reservas** | sim | sim | sim |
| **Vender pacote** e **Cancelar** na janela **Pacotes dos clientes** | sim | aparecem | aparecem |
| Seção **Reservas** no painel **Informações** do atendimento, com **Nova reserva**, **Abrir**, **Remarcar** e **Cancelar** | sim | aparecem | aparecem |

O **Gestor** da **Agenda de reservas** — as abas do dia, o mapa do mês, a entrada e a saída do hóspede — é usado pelo administrador e pelo supervisor. O atendente também abre o **Gestor** e cancela reservas por ele. O aviso de pedido de cancelamento do cliente chega no sino de notificações do administrador e do supervisor.

A seção **Reservas** do atendimento não tem permissão própria: ela aparece em todo atendimento que a pessoa consegue abrir.

Com **Acesso Limitado** ligado no cadastro da pessoa, a **Agenda de reservas** não aparece no menu dela.

## O recurso ligado a um usuário

No menu **Reservas**, na aba **Recursos**, o campo **Usuário do sistema** liga um recurso a uma pessoa da equipe, como o profissional que atende. A **Agenda de reservas** continua abrindo igual para essa pessoa: com **Todos os recursos** no filtro e uma coluna para cada recurso ativo.

## Cancelar com o código de quem autoriza

Na aba **Permissões** do cadastro de cada pessoa, no menu **Equipe**, a opção **Pode cancelar reservas** decide se ela cancela uma reserva sozinha. Com **Não**, cancelar pela Agenda de reservas ou pelo atendimento abre a janela de autorização: em **Quem autoriza**, escolha quem vai liberar o cancelamento, e essa pessoa digita o código dela. A reserva cancelada assim mostra quem cancelou e quem autorizou.

Quem autoriza pode ser qualquer pessoa da equipe — administrador, supervisor ou atendente — que tenha o **Código de quem autoriza** gravado na aba **Geral** do cadastro e **Pode cancelar reservas** em **Sim**.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O supervisor não encontra o menu Reservas.** É o esperado: o menu **Reservas**, onde as Reservas são montadas, é do administrador. O supervisor e o atendente trabalham na **Agenda de reservas**.
>
> **A Agenda de reservas sumiu do menu de um atendente.** Confira o cadastro dele no menu **Equipe**: com **Acesso Limitado** ligado, a **Agenda de reservas** não aparece no menu.
>
> **O atendente ligado a um recurso vê só a coluna dele na Agenda de reservas?** Não. A agenda abre com **Todos os recursos** para ele também; para ver só um recurso, escolha no filtro **Recurso**.
>
> **O atendente vai cancelar uma reserva e a plataforma pede um código.** **Pode cancelar reservas** está em **Não** no cadastro dele. Quem autoriza digita o código ali mesmo, na janela de autorização; com **Sim**, o atendente volta a cancelar sozinho.
>
> **Só o supervisor pode autorizar o cancelamento de uma reserva?** Não. Autoriza qualquer pessoa da equipe — administrador, supervisor ou atendente — com o **Código de quem autoriza** gravado na aba **Geral** e **Pode cancelar reservas** em **Sim**.
