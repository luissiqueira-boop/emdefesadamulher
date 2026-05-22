# Registro do teste temporário de envio

O canal original dos formulários **Apoio Psicológico** e **Apoio Jurídico** permanece sendo a função `notifyOwner()` em `server/routers.ts`, que chama o serviço interno de notificação do projeto por meio de `server/_core/notification.ts`. Esse canal não expõe nem aceita um destinatário de e-mail configurável no formulário ou no roteador; ele notifica a responsável do projeto pelo mecanismo interno já integrado ao ambiente.

A alternativa temporária verificada para teste sem credenciais SMTP é o endpoint AJAX do FormSubmit, documentado como `https://formsubmit.co/ajax/your@email.com`. A documentação informa que formulários AJAX podem submeter dados via POST sem que o usuário deixe a página, e que o serviço encaminha as submissões para a caixa de entrada configurada. Também há menção a confirmação e recursos associados ao endereço de e-mail, de modo que o primeiro envio para `contato@tancisimoes.com` pode gerar uma mensagem de ativação que precisará ser confirmada pelo destinatário antes de as submissões chegarem normalmente.

A implementação planejada é estritamente temporária: manter `notifyOwner()` ativo e adicionar uma chamada paralela de teste para `https://formsubmit.co/ajax/contato@tancisimoes.com`. Após a confirmação de recebimento pelo usuário, a chamada temporária deverá ser removida integralmente, preservando apenas o canal original `notifyOwner()`.

## Referências

[1]: https://formsubmit.co/documentation "FormSubmit Documentation"

## Falha reportada no recebimento — 2026-05-09

Após a execução técnica inicial dos dois fluxos, o usuário informou: **“Não recebi.”** Portanto, a resposta de sucesso observada no endpoint da aplicação não deve ser tratada como confirmação de entrega real na caixa de entrada `contato@tancisimoes.com`.

A hipótese principal a investigar é que o serviço temporário usado para teste pode exigir ativação ou confirmação inicial do destinatário, ou pode retornar aceite da requisição sem garantir entrega final. Até que haja confirmação do recebimento pelo destinatário, o teste deve permanecer classificado como **não comprovado**.

## Evidência documental sobre ativação do FormSubmit

Na página pública de ajuda do FormSubmit, a resposta da FAQ **“I have missed several submissions because I forgot to activate my form”** informa que o serviço mantém as submissões até que o formulário seja confirmado: “FormSubmit keeps your submissions until you confirm your form. All you have to do is confirm your form and then we'll send the submissions directly into your mailbox.” A mesma resposta informa que as submissões são retidas por 30 dias, mas arquivos enviados não são retidos.[1]

Essa evidência reforça que a ausência de recebimento imediato em `contato@tancisimoes.com` é compatível com um estado de **formulário ainda não confirmado**. Nesse cenário, a requisição pode ter sido aceita tecnicamente, mas a entrega final fica condicionada à confirmação enviada pelo próprio FormSubmit ao destinatário.

## Evidência documental sobre ausência do e-mail de confirmação

A FAQ **“I'm not receiving the confirmation email”** recomenda verificar se o servidor de e-mail do destinatário está recebendo mensagens normalmente, considerar atrasos do provedor de hospedagem, conferir a pasta de spam e submeter o formulário novamente caso a confirmação não tenha chegado. Essa recomendação é relevante porque `contato@tancisimoes.com` pode não ter recebido nem a confirmação inicial necessária para liberar as submissões retidas.[1]

## Evidência documental sobre o formato AJAX do FormSubmit

A documentação AJAX oficial do FormSubmit mostra o envio por `fetch("https://formsubmit.co/ajax/your@email.com", { method: "POST", headers: { "Content-Type": "application/json", "Accept": "application/json" }, body: JSON.stringify(...) })`, seguido de leitura da resposta JSON. A implementação temporária no backend segue esse padrão geral de POST JSON com cabeçalhos `Content-Type` e `Accept`, o que reduz a probabilidade de falha por formato de requisição.[2]

A investigação até aqui aponta mais fortemente para uma limitação operacional do serviço temporário: a entrega pode depender da confirmação inicial do formulário pelo destinatário, e essa confirmação pode não ter chegado ou pode estar retida em spam/filtro do domínio.

Referências provisórias:

[1]: https://formsubmit.co/help
[2]: https://formsubmit.co/ajax-documentation

## Diagnóstico após relato de não recebimento

Depois que o destinatário informou não ter recebido os e-mails, a implementação temporária foi ajustada para capturar e registrar o corpo textual da resposta do FormSubmit em novos testes autorizados. A validação automatizada confirma que o backend agora lê a resposta do serviço temporário tanto em sucesso HTTP quanto em rejeição, preservando evidência técnica em log.

A causa mais provável continua sendo operacional: o FormSubmit exige ativação/confirmação inicial do endereço destinatário antes de entregar mensagens. Assim, uma resposta HTTP aceita pelo serviço não deve ser interpretada como prova de entrega em caixa de entrada. Para um teste realmente comprovável sem depender dessa ativação, a alternativa técnica adequada é configurar **SMTP temporário** com credenciais reais de uma conta/remetente autorizado.

### Alternativa comprovável recomendada

A alternativa formal é usar SMTP temporário com variáveis seguras gerenciadas fora do código-fonte. O fluxo recomendado é: receber as credenciais SMTP por mecanismo seguro; validar variáveis por teste automatizado; enviar uma única mensagem de teste para `contato@tancisimoes.com` com o conteúdo `Este e-mail é um teste.`; confirmar recebimento com o destinatário; e remover integralmente o desvio temporário, retornando ao canal original `notifyOwner`.

Variáveis mínimas previstas: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`. Nenhuma dessas credenciais deve ser escrita em arquivos do projeto ou em mensagens visíveis; a configuração deve passar pelo mecanismo seguro de segredos do ambiente.
