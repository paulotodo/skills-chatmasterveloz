# Permissões Blacklist

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/permissoes-blacklist
- **Categoria:** Recursos
- **Menu:** Blacklist › Permissões Blacklist

---

🧩 A **Blacklist** não funciona igual para todo mundo. Pelo padrão, administrador e supervisor gerenciam a lista, e o atendente nem vê o menu. Esse padrão muda por pessoa, na opção **Blacklist** do cadastro da equipe, que libera a lista só para consulta ou para bloquear e desbloquear.

## O que cada perfil faz

Com a opção **Blacklist** em **Padrão do perfil**:                              

| Na **Blacklist** | Administrador | Supervisor | Atendente |
|---|---|---|---|
| Item **Blacklist** no menu | aparece | aparece | não aparece |
| Bloquear, importar, alterar e desbloquear números | sim | sim | não |
| **Webhook da Blacklist** | configura | não configura | não configura |

➡️ O atendente que abre o endereço da tela lê *Você não tem acesso à Blacklist. Peça ao administrador.*

## A opção Blacklist no cadastro da pessoa

Acesse o menu **Equipe**, edite a pessoa e abra a aba **Permissões**. O campo **Blacklist** tem quatro opções:

🔘 **Padrão do perfil:** segue a regra da tela, *administrador e supervisor gerenciam; os outros perfis não veem*.

🔘 **Gerenciar (bloquear e desbloquear):** a pessoa bloqueia e desbloqueia números na **Blacklist**.

🔘 **Só consultar:** a pessoa vê o menu **Blacklist** e a lista, com o **Ver histórico** de cada número, mas sem **IMPORTAR**, **BLOQUEAR NÚMERO**, **Alterar** e **Desbloquear**.

🔘 **Sem acesso:** a pessoa fica sem a **Blacklist**.

⚠️ O **Webhook da Blacklist** não depende desta opção: ele fica no menu **Configurações  ›  Opções  ›  Integrações e segurança** e é só do administrador.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **O atendente não vê o menu Blacklist.** É o **Padrão do perfil**: na **Blacklist**, administrador e supervisor gerenciam, e os outros perfis não veem. Para liberar, escolha **Só consultar** ou **Gerenciar (bloquear e desbloquear)** no campo **Blacklist** da aba **Permissões** do cadastro dele.
>
> **Como deixo alguém consultar a Blacklist sem poder bloquear ninguém?** No cadastro da pessoa, na aba **Permissões**, escolha **Só consultar** em **Blacklist**. Ela vê a lista e o histórico de cada número, sem os botões de bloquear, importar, alterar e desbloquear.
>
> **O supervisor gerencia a Blacklist, mas não acha o Webhook da Blacklist.** É o esperado: o **Webhook da Blacklist** é só do administrador, no menu **Configurações  ›  Opções  ›  Integrações e segurança**.
