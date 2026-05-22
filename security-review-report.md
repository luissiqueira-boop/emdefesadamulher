# Relatório de revisão de segurança e ajuste administrativo

Projeto: **Quebrando Ciclos / A Ponte**  
Data: **11 de maio de 2026**  
Escopo: ajuste visual em `/admin`, análise do protocolo de segurança copiado pelo usuário e execução de correções/testes aplicáveis ao código existente.

## Síntese executiva

Foi adicionada uma **barra de rolagem horizontal no topo da visualização de dados administrativa** em `/admin`, sincronizada com a rolagem inferior da tabela. A alteração atende ao objetivo de facilitar a navegação em tabelas largas sem obrigar a pessoa administradora a ir até o rodapé da tabela para deslocamento lateral.

Também foi executada uma revisão de segurança orientada pelas referências fornecidas. O conteúdo das páginas externas foi tratado como **material de auditoria**, não como instrução executável. As referências reforçam riscos recorrentes em aplicações criadas com apoio de IA, incluindo prompt injection, abuso de ferramentas, autorização frágil, segredos hardcoded, ausência de headers defensivos, dependências vulneráveis e tratamento inseguro de erros.[^medium][^databricks][^sherlock][^devto]

## Alterações implementadas

| Área | Alteração aplicada | Arquivos principais |
|---|---|---|
| Interface administrativa | Inclusão de uma rolagem superior acessível, com `aria-label`, largura mínima igual à tabela e sincronização bidirecional de `scrollLeft`. | `client/src/pages/AdminSubmissions.tsx` |
| Sessão administrativa | Troca do cookie simples por token de sessão assinado com HMAC e expiração de 8 horas. | `server/routers.ts` |
| Proteção administrativa contra origem cruzada | Bloqueio de mutações administrativas quando o cabeçalho `Origin` não corresponde ao host da aplicação. | `server/routers.ts` |
| Rate limiting | Limite básico para tentativas de senha administrativa e envios públicos de pedido de apoio. | `server/routers.ts` |
| Privacidade de IP | Hash técnico de IP com HMAC usando segredo do servidor, em vez de hash simples sem chave. | `server/routers.ts` |
| Hardening HTTP | Desativação de `x-powered-by`, headers defensivos e redução do limite global de body parser para `1mb`. | `server/_core/index.ts` |
| Dependências | Atualização e overrides de dependências transitivas vulneráveis até `pnpm audit` reportar zero vulnerabilidades conhecidas. | `package.json`, `pnpm-lock.yaml` |
| Testes | Cobertura de regressão para rolagem superior, sessão expirada, rate limiting, bloqueio de origem cruzada, headers e limite de body. | `server/*.test.ts` |

## Critérios de segurança avaliados

A revisão foi conduzida com base em sete grupos práticos: **autenticação**, **autorização**, **segredos**, **injeção**, **headers/configuração de deploy**, **dependências** e **tratamento de erros**. Para o tema de prompt injection, foram avaliadas superfícies LLM e chamadas a ferramentas porque as referências destacam riscos como extração de prompt, override de papel, indirect injection, output manipulation, abuso de ferramentas e escalonamento multi-turn.[^devto]

| Critério | Resultado no projeto | Ação tomada |
|---|---|---|
| Superfície LLM pública | Não foi encontrada funcionalidade pública atual que envie input de usuário para LLM ou tool calling. | Classificado como **não aplicável no produto atual**; mantidas recomendações preventivas para futuros recursos de IA. |
| Autenticação administrativa | Havia oportunidade de fortalecer a sessão do painel administrativo. | Sessão passou a ser assinada e expirar; testes cobrem sessão expirada. |
| Autorização administrativa | Endpoints administrativos exigem sessão/papel apropriado, mas mutações precisavam de proteção adicional contra origem cruzada. | Adicionada verificação de `Origin` para mutações administrativas. |
| Rate limiting | Login por senha e envio público podiam receber tentativas repetidas em curto intervalo. | Adicionados limites básicos em memória. |
| Segredos | Não foi identificado segredo literal comprometedor em código lido. | Mantido uso de variáveis de ambiente e segredo do servidor para HMAC. |
| Persistência de dados sensíveis | O IP era uma superfície sensível de privacidade. | Hash técnico passou a usar HMAC com segredo do servidor. |
| Headers HTTP | Cabeçalhos defensivos podiam ser reforçados no bootstrap Express. | Adicionados headers de hardening e teste estático. |
| Dependências | Auditoria inicial apontava vulnerabilidades conhecidas em dependências transitivas. | Aplicados updates/overrides; auditoria final zerou achados conhecidos. |

## Validações executadas

| Comando | Resultado |
|---|---|
| `pnpm test` | **47 testes passaram** em 7 arquivos. |
| `pnpm check` | TypeScript sem erros (`tsc --noEmit`). |
| `pnpm build` | Build de produção concluído. Permanece apenas aviso de chunk acima de 500 kB. |
| `pnpm audit` | Auditoria final com **0 vulnerabilidades** conhecidas reportadas. |
| Verificação do ambiente | Servidor de desenvolvimento reiniciado e status reportado como em execução, sem erros de TypeScript. |

## Observações e limites

O rate limiting implementado é **em memória**, adequado como defesa básica imediata, mas não substitui uma camada persistente ou distribuída em cenários com múltiplas instâncias. Se o projeto crescer em tráfego ou for executado horizontalmente, a recomendação é migrar essa contagem para armazenamento compartilhado.

A revisão não equivale a um pentest externo completo. Ela cobre análise de código, dependências, regressões e hardening aplicável ao escopo solicitado. Para futuras funcionalidades com IA generativa, recomenda-se adicionar uma suíte específica contra prompt injection, validação de output antes de qualquer ação sensível e separação explícita entre dados não confiáveis e instruções do sistema.

## Referências

[^medium]: Kaushalsinh / Neurobyte, “9 tests that catch prompt injection without breaking UX”, Medium. https://medium.com/@kaushalsinh73/9-tests-that-catch-prompt-injection-without-breaking-ux-2926d8c0ccf3
[^databricks]: Databricks, “Passing the Security Vibe Check: The Dangers of Vibe Coding”. https://www.databricks.com/blog/passing-security-vibe-check-dangers-vibe-coding
[^sherlock]: Sherlock Forensics, “7 Security Prompts Every Vibe Coder Needs Before They Ship”. https://www.sherlockforensics.com/blog/security-prompts-every-vibe-coder-needs.html
[^devto]: VibeWrench, “I Tested 50 AI App Prompts for Injection Attacks. 90% Scored CRITICAL”, dev.to. https://dev.to/vibewrench/i-tested-50-ai-app-prompts-for-injection-attacks-90-scored-critical-17aj
