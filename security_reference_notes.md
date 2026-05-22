# Notas de referências de segurança — A Ponte

Autor: Manus AI

## Referências consultadas até agora

| Referência | Achado útil para a auditoria |
|---|---|
| Neurobyte / Medium — “9 tests that catch prompt injection without breaking UX” | A página visível confirma a tese de que aplicações LLM devem ter testes repetíveis contra prompt injection, com foco em segurança de tool calling, isolamento de contexto, validação de output e falhas silenciosas para não transformar a experiência em CAPTCHA. O conteúdo integral está atrás de paywall, então a auditoria usa apenas o resumo público disponível. |
| Databricks — “Passing the Security Vibe Check: The Dangers of Vibe Coding” | A referência documenta que código gerado por IA pode “funcionar” e ainda assim conter vulnerabilidades graves, como desserialização insegura com `pickle`, bounds checking insuficiente, type confusion e integer overflow em parsers binários. A estratégia de mitigação descrita inclui prompts gerais de segurança, prompts específicos por linguagem/aplicação e uma etapa de self-reflection para revisar segurança após a geração de código. |

## Critérios extraídos para este projeto

A auditoria do projeto deve priorizar autenticação, autorização, segredos, injeção em banco, headers HTTP, dependências, tratamento de erros e eventuais superfícies LLM. Como o projeto é React, Express, tRPC, Drizzle e MySQL/TiDB, a revisão deve procurar rotas tRPC expostas, procedimentos administrativos, uso de cookies/JWT, consultas SQL manuais, variáveis de ambiente expostas no cliente, políticas de headers e scripts de build que possam vazar source maps em produção.

## Referências

[1]: https://medium.com/@kaushalsinh73/9-tests-that-catch-prompt-injection-without-breaking-ux-2926d8c0ccf3 "9 tests that catch prompt injection without breaking UX"
[2]: https://www.databricks.com/blog/passing-security-vibe-check-dangers-vibe-coding "Passing the Security Vibe Check: The Dangers of Vibe Coding"

## Referências adicionais consultadas

| Referência | Achado útil para a auditoria |
|---|---|
| Sherlock Forensics — “7 Security Prompts Every Vibe Coder Needs Before They Ship” | A página organiza sete frentes de revisão: autenticação, autorização, segredos hardcoded, SQL injection, configuração de deploy/headers, dependências e tratamento de erros. Os prompts publicados orientam a procurar hash de senha robusto, rate limiting, expiração de JWT, CSRF, escalonamento horizontal/vertical, segredos em código, queries com concatenação de input, HSTS/CSP/X-Frame-Options/X-Content-Type-Options/Referrer-Policy, `npm audit` e vazamento de stack traces. |
| VibeWrench/dev.to — “I Tested 50 AI App Prompts for Injection Attacks. 90% Scored CRITICAL” | A referência lista dez categorias de ataque de prompt injection: extração de system prompt, role override, delimiter escape, indirect injection, output manipulation, tool/function abuse, context window overflow, encoding bypass, social engineering e multi-turn escalation. Ela reforça defesas como role anchoring, hierarquia explícita de instruções, fronteiras de input/output, padrões de recusa e validação de output antes de chamar tools ou APIs. |

## Complemento de critérios para este projeto

Como a aplicação atual não aparenta ter uma funcionalidade LLM pública descrita no escopo, a camada LLM deve ser verificada por busca de imports/uso de `invokeLLM`, chamadas a helpers de IA, prompts persistidos e passagem de input de usuário para ferramentas. Caso não exista esse uso, a conclusão correta será “não aplicável no produto atual”, mantendo recomendações preventivas para releases futuros.

[3]: https://www.sherlockforensics.com/blog/security-prompts-every-vibe-coder-needs.html "7 Security Prompts Every Vibe Coder Needs Before They Ship"
[4]: https://dev.to/vibewrench/i-tested-50-ai-app-prompts-for-injection-attacks-90-scored-critical-17aj "I Tested 50 AI App Prompts for Injection Attacks. 90% Scored CRITICAL"
