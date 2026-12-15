# Webhook dos Leads de anúncio

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/webhook-dos-leads-de-anuncio
- **Categoria:** APIs
- **Menu:** Webhooks › Webhook dos Leads de anúncio

---

🧩 O seu sistema precisa saber, na hora, quando chega um lead de formulário de anúncio ou quando alguém cria uma lista com os leads para recuperar? O **Webhook dos Leads de anúncio** envia um aviso para um endereço seu a cada um desses momentos.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Configurações  ›  Opções  ›  Integrações e segurança** e encontre o campo **Webhook dos leads de anúncio**, no card **Webhooks e integrações**.
>
> ➡️ Cole o endereço do seu sistema, começando com `http://` ou `https://`.
>
> ➡️ Clique em **SALVAR**. A tela confirma *"Webhook dos leads de anúncio salvo."*

## O campo

🔘 **Webhook dos leads de anúncio:** o endereço que recebe os avisos de cada lead de formulário de anúncio que chega e de cada lista criada em **Leads para recuperar**, na tela **Leads de anúncio**. Só o administrador vê e altera o campo.

Com espaço ou sem `http://` ou `https://` no começo, a tela avisa *"Use um endereço http:// ou https:// sem espaços."* e o **SALVAR** fica apagado. Um endereço da rede interna é recusado ao salvar: *"Endereço do webhook inválido. Use http:// ou https://, sem espaços, fora da rede interna."*

Embaixo do botão, a linha **Eventos** lista o nome de cada aviso.

## Os avisos

➡️ **`lead-de-formulario-recebido`:** chegou um lead de formulário de anúncio. O mesmo lead enviado de novo, com o mesmo id da Meta, não gera outro aviso.

➡️ **`lista-de-recuperacao-criada`:** alguém criou uma lista com os leads para recuperar, pela tela ou pela API.

## Como o aviso chega

Cada aviso do **Webhook dos Leads de anúncio** chega em `POST`, com o corpo em JSON e o nome do evento no campo `acao`. O evento também vem no cabeçalho `X-Leads-De-Anuncio-Evento`.

➡️ **Assinatura:** o cabeçalho `X-Assinatura-Leads-De-Anuncio` traz `sha256=` e o HMAC-SHA256 do corpo, calculado com o **Token da Empresa**. Confira a assinatura antes de confiar no aviso.

## Exemplo de payload do lead recebido

```json
{
  "acao": "lead-de-formulario-recebido",
  "companyId": 12,
  "lead": {
    "id": 40,
    "externoId": "1234567890",
    "origem": "instagram",
    "anuncioId": "120253174066980111",
    "anuncio": "Promoção de verão",
    "campanha": "Verão 2026",
    "formulario": "Quero desconto",
    "campos": {
      "full_name": "Maria Silva",
      "phone_number": "+5511999990000",
      "cidade": "Campinas"
    },
    "recebidoEm": "2026-12-11T14:32:53.260Z"
  },
  "contato": {
    "id": 55,
    "nome": "Maria Silva",
    "numero": "5511999990000",
    "email": "maria@exemplo.com"
  },
  "origem": "api",
  "enviadoEm": "2026-12-11T14:32:53.512Z",
  "backendURL": "https://api2.chatmasterveloz.com"
}
```

◽ **`acao`:** o nome do evento.

◽ **`companyId`** e **`backendURL`:** a empresa e o endereço da plataforma que enviou o aviso.

◽ **`lead`:** o lead que chegou, com o id dele aqui (`id`), o id na Meta (`externoId`), a origem, o anúncio, a campanha, o formulário, as respostas do formulário (`campos`) e a hora em que chegou (`recebidoEm`).

◽ **`contato`:** o contato do lead, criado na hora ou já existente, com o id, o nome, o número e o e-mail.

◽ **`origem`:** de onde veio a ação, `api` (por uma chamada à API) ou `painel` (pela tela).

◽ **`enviadoEm`:** a hora em que o aviso foi enviado.

No aviso `lista-de-recuperacao-criada`, no lugar de `lead` e `contato` vem `lista`, com o `id`, o `nome`, `quantos` contatos entraram e quantos ficaram de fora (`ignorados`).

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Como sei que o aviso do Webhook dos Leads de anúncio veio mesmo da plataforma?** Pela assinatura: calcule o HMAC-SHA256 do corpo com o **Token da Empresa** e compare com o valor do cabeçalho `X-Assinatura-Leads-De-Anuncio`, depois do `sha256=`.
>
> **O aviso da lista criada traz os contatos da lista?** Não. O aviso `lista-de-recuperacao-criada` traz só o id, o nome, quantos contatos entraram e quantos ficaram de fora.
