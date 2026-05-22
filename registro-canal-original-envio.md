# Registro do canal original de envio dos formulários

Antes de qualquer alteração temporária para teste, foi verificado que os formulários **Apoio psicológico** e **Apoio jurídico** chamam a mutation `contact.submitSupportRequest` em `server/routers.ts`. Essa mutation monta o conteúdo com os assuntos institucionais `[A PONTE][FALA DEBORA][APOIO PSICOLÓGICO]` e `[A PONTE][FALA DEBORA][APOIO JURÍDICO]` e encaminha a solicitação por meio da função `notifyOwner`.

A função `notifyOwner`, definida em `server/_core/notification.ts`, envia uma notificação pelo **Manus Notification Service** ao proprietário do projeto. No estado atual do código, não há um destinatário de e-mail explícito configurável nos formulários nem uma dependência de SMTP, Resend, SendGrid, Mailgun, Postmark ou equivalente. Portanto, o canal original preservado é: **notificação segura ao proprietário do projeto via `notifyOwner`**, sem endereço de e-mail hardcoded na interface ou no roteador de formulário.

Este registro deve ser usado como referência para restaurar a configuração final após qualquer teste temporário.
