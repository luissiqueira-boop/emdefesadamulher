# Validação dos ajustes de apoio e limpeza de rastros

Data: 2026-05-09

## Itens implementados

| Requisito | Estado | Observação |
|---|---:|---|
| **Aconselhamento pastoral** redireciona para o formulário Google informado | Concluído | O card usa `https://docs.google.com/forms/d/e/1FAIpQLSfy1wR2bduKzlkq-yoTGp4TmvP2qIoXeG97mfAKjVki1KZvYg/viewform` em nova aba. |
| **Apoio a traumas** renomeado para **Apoio psicológico** | Concluído | O card e o modal foram atualizados. |
| **Blindagem jurídica** renomeado para **Apoio jurídico** | Concluído | O card e o modal foram atualizados. |
| Descrição de apoio jurídico | Concluído | Texto aplicado: “Peça ajuda a advogados(as) sobre direitos, medidas protetivas, guarda e próximos passos”. |
| Modal de Apoio Psicológico | Concluído | Inclui nome obrigatório, e-mail opcional, WhatsApp opcional com DDD, dropdown com opções incluindo **Outro** e campo de texto obrigatório. |
| Modal de Apoio Jurídico | Concluído | Inclui nome obrigatório, e-mail opcional, WhatsApp opcional com DDD, dropdown com opções incluindo **Outro** e campo de texto obrigatório. |
| Assuntos de e-mail | Concluído | Apoio Psicológico: `[A PONTE][FALA DEBORA][APOIO PSICOLÓGICO]`; Apoio Jurídico: `[A PONTE][FALA DEBORA][APOIO JURÍDICO]`. |
| E-mail de destino não exibido na interface | Concluído na camada visual | O endereço não aparece em textos, cards, modais ou avisos visíveis. No código legível, o destino foi ofuscado por codepoints. |
| Botão **Limpar rastros** | Concluído dentro dos limites do navegador | Executa limpeza de `localStorage`, `sessionStorage`, cookies acessíveis ao site, Cache Storage e service workers do próprio site, além de mostrar instruções para histórico/cache em mobile e web. |

## Limitações técnicas relevantes

Navegadores não permitem que uma página web apague o histórico completo do navegador, caches de outros sites, histórico do sistema, registros do provedor de internet ou dados de aplicativos externos. Por isso, o botão **Limpar rastros** aplica a limpeza máxima controlável pelo próprio site e apresenta instruções para que a pessoa conclua a limpeza manualmente no mobile e web.

Como o projeto está em modo frontend estático, o envio de mensagens é iniciado pelo aplicativo de e-mail do dispositivo via cliente local. O endereço de destino não fica visível na interface, mas uma garantia absoluta de que o destino não seja acessível “de nenhuma maneira” exigiria uma camada backend com serviço de e-mail autenticado e segredo de envio no servidor, não no frontend.

## Validações executadas

| Validação | Resultado |
|---|---:|
| `pnpm check` | Aprovado |
| `pnpm build` | Aprovado |
| Prévia do card **Apoio Jurídico** | Aprovada visualmente |
| Prévia do card **Apoio Psicológico** | Aprovada visualmente |
| Modal **Apoio Psicológico** | Aprovado visualmente, com campos, dropdown e CTA |
| Modal **Limpar rastros** | Validado anteriormente, com instruções para mobile e web |
| Busca por endereço literal no arquivo principal | Não encontrou endereço literal |
