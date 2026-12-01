# Autenticação em Dois Fatores (2FA)

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/autenticacao-em-dois-fatores-2fa
- **Categoria:** Recursos
- **Menu:** Meu Perfil › Autenticação em Dois Fatores (2FA)

---

🧩 Senha vazada, anotada num papel ou repetida em outro site deixa a conta aberta para quem a descobrir. A **autenticação em dois fatores (2FA)** fecha essa porta: depois da senha, o login pede um código de 6 dígitos que só o aplicativo autenticador do seu celular mostra, e que muda a cada poucos segundos.

Quem libera a 2FA é a empresa; quem liga, cada pessoa, para si. Com a opção da empresa ligada, o item **2FA** aparece no menu **Minha conta** de todos, e só passa a pedir código no login de quem ativou.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Instale no celular um aplicativo autenticador, como o Google Authenticator ou o Authy.
>
> ➡️ Acesse o menu **Minha conta  ›  2FA** e clique em **GERAR QR CODE**.
>
> ➡️ Escaneie o QR Code com o aplicativo, digite o código de 6 dígitos e clique em **VERIFICAR E ATIVAR**.

## Quando o item 2FA aparece

O item **2FA** do menu **Minha conta** só aparece quando a empresa libera a autenticação em dois fatores, na opção **Habilitar 2FA na empresa**, que o administrador encontra no menu **Configurações  ›  Opções  ›  Integrações e segurança**. Liberada, ele aparece para o administrador, o supervisor e o atendente.

Liberar não obriga ninguém: o login só pede o código de quem ativou a 2FA para si.

## Como ativar

Acesse o menu **Minha conta  ›  2FA**

A janela **Autenticação 2FA** mostra três passos — **Gerar QR Code**, **Escanear** e **Verificar** — e avisa: *"Você vai precisar de um aplicativo autenticador, como o Google Authenticator ou o Authy."*

🔘 **GERAR QR CODE:** mostra o QR Code e, logo abaixo, *"Ou digite esta chave no aplicativo:"*, com a chave para quem prefere digitar em vez de escanear.

🔘 **O código:** depois de escanear, o aplicativo mostra um código de 6 dígitos; digite-o no campo de *"Digite o código de 6 dígitos gerado pelo aplicativo:"*.

🔘 **VERIFICAR E ATIVAR:** com o código certo, aparece *"2FA ativado com sucesso!"* e a janela passa a mostrar **2FA ativo**. Com o código errado, aparece *"Código inválido. Confira o código do aplicativo e tente de novo."*: a janela continua aberta e você continua conectado.

⚠️ Fechou a janela antes de verificar? Ao gerar de novo, a chave muda: apague do aplicativo a conta que você tinha escaneado e escaneie o QR Code novo.

## O login com a 2FA

Com a 2FA ativa, depois do e-mail e da senha a tela de login mostra **Verificação em Dois Fatores**: *"Digite o código de 6 dígitos do seu aplicativo autenticador"*. Digite o código que o aplicativo mostra naquele momento no campo **Código 2FA** e clique em **Verificar**. Com o código errado, aparece *"Código 2FA inválido"* e você tenta de novo.

## Como desativar

Acesse o menu **Minha conta  ›  2FA**

Com a 2FA ativa, a janela mostra **2FA ativo** e pede: *"Para desativar, digite o código do seu aplicativo autenticador:"*. Digite o código e clique em **DESABILITAR 2FA**: aparece *"2FA desativado com sucesso!"* e o login deixa de pedir o código. Com o código errado, a janela avisa *"Código inválido. Confira o código do aplicativo e tente de novo."* e continua aberta.

Depois de muitas tentativas seguidas, ao ativar ou ao desativar, a janela avisa *"Muitas tentativas. Espere alguns minutos."*: espere uns 15 minutos e tente de novo.

## Quando a empresa desliga a opção

Com **Habilitar 2FA na empresa** desligada, o item **2FA** some do menu **Minha conta** de todos, e o login deixa de pedir o código, inclusive de quem tinha ativado. Ligada de novo, quem tinha ativado volta a ver **2FA ativo** na janela.

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Não acho o item 2FA no menu Minha conta.** O item **2FA** só aparece quando a empresa libera a autenticação em dois fatores, na opção **Habilitar 2FA na empresa** do menu **Configurações  ›  Opções  ›  Integrações e segurança**. Fale com o administrador da sua empresa.
>
> **A empresa liberou a 2FA. Sou obrigado a ativar?** Não. Liberar só faz o item **2FA** aparecer no menu **Minha conta**; o login pede o código apenas de quem ativou a 2FA para si.
>
> **O login diz "Código 2FA inválido". O que faço?** Confira se o código é o da conta certa no aplicativo autenticador e digite o que aparece naquele momento: o código muda a cada poucos segundos. Confira também se o relógio do celular está no horário automático.
>
> **Troquei de celular. Como fico com a 2FA?** Antes de trocar, desative a 2FA no menu **Minha conta  ›  2FA**, com o código do celular antigo, e ative de novo no celular novo. Sem o celular antigo, fale com o administrador da sua empresa.
