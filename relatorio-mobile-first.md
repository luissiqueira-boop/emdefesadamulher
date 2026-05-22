# Relatório de revisão mobile-first — Projeto A Ponte

Autoria: **Manus AI**  
Data: **09 de maio de 2026**

## Síntese executiva

A revisão avaliou o portal **A Ponte** a partir da abordagem mobile-first descrita pela Figma, que recomenda começar a experiência por telas pequenas, priorizar o conteúdo essencial e expandir a interface de forma progressiva para telas maiores.[1] Como o portal atende pessoas em situação potencialmente sensível, a análise também adotou como critério complementar o tamanho mínimo de alvos de interação recomendado pela W3C/WAI para controles personalizados em telas de toque, isto é, **44 × 44 pixels CSS**.[2]

O site já apresentava uma base coerente com mobile-first: ações críticas aparecem cedo, a barra de emergência é persistente, os cards se organizam em uma coluna no celular, os formulários são acionados por ação explícita e a navegação não depende exclusivamente de hover. Foram implementados ajustes pontuais para reforçar a experiência em smartphones sem alterar a paleta visual existente de **marfim, sálvia e argila**.

## Critérios usados na auditoria

| Critério | Aplicação prática no portal | Resultado |
|---|---|---|
| Priorização do conteúdo essencial | Ações como **AGORA**, **POLÍCIA (190)**, **OCULTAR** e **SAIR** devem permanecer imediatamente disponíveis. | Atendido e reforçado pela barra inferior fixa. |
| Pequenas telas primeiro | A interface deve funcionar em uma coluna e expandir progressivamente em telas maiores. | Atendido, com ajuste de largura fluida em telas pequenas. |
| Alvos de toque confortáveis | Botões, links, sumários de acordeão e controles de modal devem respeitar pelo menos 44 px CSS. | Reforçado com regra global específica. |
| Área segura em celulares | A barra inferior não deve colidir com a área de gesto do sistema operacional. | Reforçado com `env(safe-area-inset-bottom)`. |
| Ausência de dependência de hover | Interações importantes devem funcionar por toque, teclado e clique. | Atendido; efeitos de hover foram neutralizados em dispositivos sem hover. |
| Modais em viewport móvel | Modais devem respeitar a altura útil do navegador móvel. | Reforçado com `svh` para altura visual estável. |
| Identidade visual | Ajustes técnicos não devem descaracterizar a estética editorial do portal. | Atendido; não houve troca de cores, tipografia principal ou composição visual. |

## Ajustes implementados

Foram acrescentadas regras CSS finais de consolidação mobile-first em `client/src/index.css`. Essas regras garantem que os principais controles acionáveis tenham **mínimo de 44 px**, incluindo barra crítica, botões de modais, ação de limpar rastros, botões de apoio e cabeçalhos de acordeão. A barra inferior passou a considerar `env(safe-area-inset-bottom, 0px)`, reduzindo o risco de conflito com a área de gestos de iOS e Android.

Também foi removido o cap artificial antigo de `360px` para blocos principais em telas até 640 px. A nova regra usa largura fluida baseada em `100vw` com margens responsivas, preservando boa leitura em celulares pequenos e aproveitando melhor telas de celulares grandes, dobráveis estreitos e tablets pequenos. Além disso, os modais de apoio usam `svh`, mais adequado para navegadores móveis com barras dinâmicas.

## Validação realizada

| Validação | Resultado |
|---|---|
| `pnpm check` | Sem erros de TypeScript. |
| `pnpm test` | 3 arquivos de teste aprovados; 12 testes aprovados. |
| `pnpm build` | Build de produção concluído. Houve apenas aviso de chunk acima de 500 kB, sem falha de build. |
| Captura mobile 390 × 844 | Hierarquia do hero preservada, cards em coluna, barra crítica em grade de duas colunas e sem estouro horizontal. |
| Captura desktop 1280 × 900 | Hierarquia editorial preservada e barra crítica em linha. |
| Estado do servidor de desenvolvimento | Servidor em execução, dependências OK, sem erros TypeScript reportados. |

As capturas headless exibiram um banner próprio do ambiente de preview informando que a página ainda não está publicada. Esse banner não pertence ao código do site e pode sobrepor parcialmente a barra inferior durante a validação em preview, mas não representa um comportamento implementado na interface.

## Observações finais

A revisão não alterou o conteúdo sensível dos fluxos de apoio nem a lógica de saída rápida, ocultação, formulários ou encaminhamento. O foco foi fortalecer fundamentos mobile-first: **toque confortável**, **largura responsiva**, **área segura inferior**, **viewport móvel estável** e **interações previsíveis em dispositivos sem hover**.

## References

[1]: https://www.figma.com/resource-library/mobile-first-design/ "Mobile-First Design: Examples + Strategies | Figma"  
[2]: https://www.w3.org/WAI/WCAG21/Understanding/target-size "Understanding Success Criterion 2.5.5: Target Size | WAI | W3C"
