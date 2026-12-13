# Campanhas de E-mail

- **Fonte:** https://clihelper.chatmasterveloz.com/docs/campanhas-de-e-mail
- **Categoria:** Recursos
- **Menu:** Mail Marketing › Campanhas de E-mail

---

🧩 A campanha é o envio do **Mail Marketing**: junta o modelo do e-mail, uma ou mais listas e a conta de e-mail ou o provedor de envio da empresa, e manda na hora ou no dia e na hora marcados, no ritmo escolhido. É na campanha que se decide quem recebe, o que recebe, de quem e quando.

> **[RESUMO]**
>
> #### Resumo Prático
>
> ➡️ Acesse o menu **Mail Marketing** e, na aba **Campanhas**, clique em **Nova campanha**.
>
> ➡️ Preencha o **Nome da campanha** e escolha a **Conta de e-mail que envia**, o **Modelo** e as **Listas**.
>
> ➡️ Para enviar já, deixe **Enviar assim que agendar** marcada e clique em **Enviar agora**.
>
> ➡️ Para outro dia, desmarque **Enviar assim que agendar**, escolha a **Data e hora do envio** e clique em **Agendar**.
>
> ➡️ Acompanhe na aba **Campanhas**: a campanha passa por **Agendada**, **Enviando** e **Concluída**.

## A aba Campanhas

A aba **Campanhas** lista os envios do **Mail Marketing** com o **Nome da campanha**, a **Situação**, o **Quando** (a data e a hora do envio, como *"01/03/27 10:00"*), o **Progresso** (como *"4 de 4"*) e a porcentagem de **Abertos** e de **Clicaram**. O menu ⋮ de cada linha reúne as ações da campanha.

➡️ **Rascunho:** a campanha está salva, sem envio programado.

➡️ **Agendada:** o envio está programado para a data e a hora do **Quando**.

➡️ **Enviando:** os e-mails estão sendo enviados, no ritmo da campanha.

➡️ **Pausada:** o envio está parado até alguém retomar.

➡️ **Concluída:** todos os e-mails da campanha foram processados, enviados ou com falha.

➡️ **Cancelada:** a campanha foi encerrada, e quem ainda não tinha recebido não recebe mais.

## A janela Nova campanha

Acesse o menu **Mail Marketing  ›  Campanhas  ›  Nova campanha**

🔘 **Nome da campanha:** o nome que aparece na aba **Campanhas**. Sem ele, os botões de salvar e de enviar ficam desativados.

🔘 **E-mails por minuto:** o ritmo do envio, de 1 a 600. A janela já abre com o ritmo definido nas configurações do **Mail Marketing**. Nas palavras da tela, *"O ritmo protege a reputação da sua conta de e-mail."*

🔘 **Conta de e-mail que envia:** por onde a campanha é enviada. Com um provedor de envio por API ativo, a lista se divide em **Contas de e-mail (SMTP)**, as contas de e-mail ativas da empresa, e **Provedores por API**; sem provedor ativo, mostra só as contas de e-mail, com o nome e o endereço. Na conta de e-mail, o cliente vê esse endereço como remetente. As contas de e-mail e os provedores são cadastrados no menu **Contas de E-mail**, e o provedor desligado some da lista.

🔘 **Modelo:** o e-mail que vai ser enviado, escolhido entre os modelos da aba **Modelos**.

🔘 **Listas:** uma ou mais listas, cada uma com o número de contatos. Nas palavras da tela, *"Escolha uma ou mais listas. Quem está em mais de uma recebe uma vez só."* Com as listas escolhidas, a ajuda mostra *"Calculando o alcance…"* e, em seguida, até quantas pessoas a campanha alcança, como *"Até 3 pessoas (sem repetidos e sem descadastrados)."*

🔘 **Assunto:** o assunto do e-mail. Nas palavras da tela, *"Em branco, vale o assunto do modelo."*, e o campo mostra o assunto do modelo como exemplo.

🔘 **Nome do remetente:** o nome que o cliente vê junto do endereço da conta de e-mail.

🔘 **Responder para (opcional):** o endereço que recebe as respostas dos clientes, quando não deve ser o da própria conta de e-mail.

🔘 **Data e hora do envio:** quando a campanha começa. Nas palavras da tela, *"Em branco, a campanha começa no próximo minuto."*

🔘 **Enviar assim que agendar:** marcada, a campanha começa no próximo minuto. Ao desmarcar, a **Data e hora do envio** é preenchida com uma hora depois de agora, para você ajustar.

🔘 **Enviar o teste para** e **Enviar teste:** enviam um exemplo da campanha para um endereço, antes do envio de verdade.

Enquanto falta alguma coisa para enviar, a janela mostra a linha *"Falta para agendar:"* com o que falta: a conta de e-mail, o modelo, o assunto ou listas com contatos. A linha some quando está tudo preenchido.

Embaixo ficam os botões **Fechar**, **Salvar** e **Enviar agora**, que vira **Agendar** quando há uma data.

## Enviar agora, agendar ou salvar

➡️ **Enviar agora:** com **Enviar assim que agendar** marcada e a data em branco. A tela confirma com o número de pessoas, como *"Campanha programada para 4 pessoas."*; a campanha fica **Agendada** e começa no minuto seguinte.

➡️ **Agendar:** com uma data e hora no campo. A campanha fica **Agendada** até a hora marcada, que aparece na coluna **Quando**.

➡️ **Salvar:** guarda a campanha como **Rascunho**, sem programar o envio. Um rascunho pode ser salvo só com o nome e completado depois em **Editar campanha**.

Na hora do envio, a campanha do **Mail Marketing** junta as listas, conta cada endereço uma vez só, deixa de fora quem está nos **Descadastros** e envia um e-mail para cada pessoa, com as variáveis trocadas pelos dados dela, juntando as informações de todas as listas da campanha em que ela está.

## O teste da campanha

Digite um endereço em **Enviar o teste para** e clique em **Enviar teste**: a campanha é salva e o teste é enviado para esse endereço, com o **Nome do remetente** e o **Responder para** da campanha. O **Enviar teste** fica desativado sem um endereço e precisa do nome da campanha, do modelo e da conta de e-mail ou do provedor.

A cada teste, a tela confirma com *"Teste enviado para"* e o endereço. Com um provedor de envio por API, o teste é enviado por ele, e o teste recusado mostra o motivo que o provedor devolveu, como *"O teste não saiu: a chave do provedor foi recusada: …"*. Depois do primeiro teste, a janela passa a se chamar **Editar campanha**: os testes seguintes e o **Salvar** atualizam a mesma campanha, sem criar outra.

O e-mail de teste chega com **[Teste]** na frente do assunto e com um exemplo no lugar das variáveis, como **Maria** no `{{primeiro_nome}}`.

## As ações de cada campanha

O menu ⋮ de cada campanha muda com a situação:                              

| Situação | Ações no menu ⋮ |
|---|---|
| **Rascunho** | Relatório, Editar campanha, Agendar, Duplicar, Cancelar campanha, Remover |
| **Agendada** | Relatório, Editar campanha, Agendar, Pausar, Duplicar, Cancelar campanha |
| **Pausada** | Relatório, Editar campanha, Agendar, Retomar, Duplicar, Cancelar campanha |
| **Concluída** com falhas | Relatório, Reenviar as falhas, Duplicar, Remover |
| **Cancelada** | Relatório, Duplicar, Remover |

🔘 **Relatório:** abre os números da campanha.

🔘 **Editar campanha:** abre a mesma janela, com os campos preenchidos.

🔘 **Pausar** e **Retomar:** param e retomam o envio. A campanha pausada antes de começar continua toda editável.

🔘 **Reenviar as falhas:** devolve para a fila os e-mails que falharam, e a tela confirma, por exemplo, *"3 e-mails voltaram para a fila."*

🔘 **Duplicar:** cria uma cópia em **Rascunho**, com *"(cópia)"* no fim do nome e sem data. A cópia vem com o mesmo modelo, o mesmo assunto, as mesmas listas e a mesma **Conta de e-mail que envia**, seja ela uma conta de e-mail ou um provedor de envio por API.

🔘 **Cancelar campanha:** pede confirmação e avisa que quem ainda não recebeu não vai receber e que o que já foi enviado continua no relatório.

🔘 **Remover:** pede confirmação e apaga a campanha junto com o relatório. Nas palavras da tela, *"A campanha e o relatório dela somem de vez."*

> **[DUVIDAS]**
>
> #### Dúvidas Comuns
>
> **Quantas pessoas recebem a campanha do Mail Marketing?** Antes do envio, a ajuda das **Listas** mostra o alcance, como *"Até 3 pessoas (sem repetidos e sem descadastrados)."*, e a confirmação do envio traz o número, como *"Campanha programada para 3 pessoas."* A campanha junta as listas escolhidas, conta cada endereço uma vez só e deixa de fora quem está nos **Descadastros**.
>
> **Enviei o teste da campanha do Mail Marketing várias vezes. Criei várias campanhas?** Não. O primeiro **Enviar teste** salva a campanha, e a janela passa a **Editar campanha**: os testes seguintes e o **Salvar** atualizam a mesma campanha.
>
> **Qual ritmo usar na campanha do Mail Marketing?** O campo **E-mails por minuto** vai de 1 a 600. Nas configurações do **Mail Marketing**, a orientação é começar devagar com uma conta de e-mail nova e aumentar aos poucos.
>
> **Como paro uma campanha agendada do Mail Marketing?** No menu ⋮ da campanha, clique em **Pausar** para segurar o envio e, depois, em **Retomar**; ou em **Cancelar campanha** para encerrar de vez.
>
> **A campanha do Mail Marketing ficou em Rascunho. Por que não foi enviada?** O **Salvar** só guarda a campanha. Para enviar, abra **Editar campanha** no menu ⋮ e clique em **Enviar agora** ou em **Agendar**.
>
> **Posso reaproveitar uma campanha do Mail Marketing que já foi enviada?** Pode. No menu ⋮, clique em **Duplicar**: a cópia nasce em **Rascunho**, com as mesmas listas e a mesma **Conta de e-mail que envia**, também quando é um provedor de envio por API, para ajustar e enviar.
>
> **Posso enviar a campanha do Mail Marketing por um provedor de envio por API?** Pode. Em **Conta de e-mail que envia**, escolha o provedor no grupo **Provedores por API**: o teste e o envio da campanha vão por ele. O provedor é cadastrado no menu **Contas de E-mail**, no painel **Provedores de envio por API**, e só aparece na campanha enquanto está ativo.
>
> **A campanha do Mail Marketing usa o assunto do modelo ou o da campanha?** O da campanha, quando o campo **Assunto** está preenchido. Em branco, vale o assunto do modelo.

> **[ERROS]**
>
> #### Erros Comuns
>
> **E-mails com falha na campanha:** o relatório mostra os e-mails como **Falhou**, com o motivo embaixo, e a campanha termina como **Concluída**. Na campanha enviada por um provedor de envio por API, o motivo é o que o provedor devolveu, como a chave recusada. **Solução:** confira a conta de e-mail ou o provedor que envia no menu **Contas de E-mail** e, com o problema resolvido, use **Reenviar as falhas** no menu ⋮ da campanha.
>
> **Provedor desligado:** a campanha que usava o provedor abre com a **Conta de e-mail que envia** em branco, e o **Enviar teste** e o **Enviar agora** avisam *"Escolha um provedor de e-mail ativo da empresa (Contas de e-mail → Provedores de envio por API)."* **Solução:** religue o provedor, marcando **Ativo** no painel **Provedores de envio por API** do menu **Contas de E-mail**, ou escolha outra opção em **Conta de e-mail que envia**.
>
> **Ritmo fora do limite:** a tela recusa com *"Escolha de 1 a 600 e-mails por minuto."* **Solução:** use um número de 1 a 600 em **E-mails por minuto**.
