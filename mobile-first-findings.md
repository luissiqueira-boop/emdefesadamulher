# Critérios de auditoria mobile-first — referência Figma

Fonte principal: [Figma Resource Library — Mobile-first design](https://www.figma.com/resource-library/mobile-first-design/).

A referência define **mobile-first design** como uma abordagem que começa pela experiência em telas pequenas, priorizando conexões mais lentas, usuários em movimento e necessidades essenciais antes de expandir a interface para tablets e desktops. Para o Projeto A Ponte, isso é especialmente relevante porque uma usuária em risco pode acessar o portal por celular, com pouco tempo, baixa privacidade e necessidade de ações imediatas.

| Critério | Interpretação prática para o portal |
|---|---|
| Inventário e priorização de conteúdo | As ações críticas devem aparecer primeiro: risco à vida, AGORA, POLÍCIA (190), OCULTAR e SAIR. Conteúdos explicativos devem apoiar, não competir com, o fluxo emergencial. |
| Pequenas telas primeiro | O CSS deve partir de layouts de uma coluna e escalar com `min-width`, evitando depender de versões desktop reduzidas. |
| Navegação simplificada | A barra crítica precisa ser previsível, alcançável pelo polegar e estável no mobile, sem menus escondendo ações de segurança. |
| Elementos amigáveis ao toque | Botões, links, summaries de acordeões, fechamentos de modal e campos de formulário devem ter alvos de toque confortáveis e espaçamento suficiente. |
| Performance otimizada | A página deve evitar assets pesados, scripts desnecessários e interações que bloqueiem o carregamento inicial; conteúdo crítico deve estar no HTML/React principal. |
| Tipografia escalável | Títulos, parágrafos, rótulos e campos devem usar tamanhos legíveis e `line-height` confortável desde telas pequenas, com escala progressiva em telas maiores. |
| Teste e iteração | Devem ser verificados viewports pequenos e grandes, inclusive modais, barra crítica, formulários e conteúdo de privacidade. |
| Acessibilidade | Deve haver contraste suficiente, foco visível, navegação por teclado, textos de apoio, labels de formulário e ausência de interações exclusivamente por hover. |
| Pop-ups | Modais só devem aparecer por ação explícita e ser fáceis de fechar, sem obstruir informações críticas de emergência. |
| Consistência de marca | Ajustes não devem alterar a paleta de marfim, sálvia e argila nem diluir o tom editorial humanizado e discreto. |

## Referência

[1]: https://www.figma.com/resource-library/mobile-first-design/ "Mobile-First Design: Examples + Strategies | Figma"

## Critério complementar de acessibilidade

A documentação da W3C/WAI para o critério WCAG 2.5.5 recomenda que alvos personalizados de interação sejam de pelo menos **44 × 44 pixels CSS**, especialmente em telas sensíveis ao toque. Esse critério será usado para auditar botões críticos, links, controles de modais, campos e cabeçalhos de acordeões do portal.

[2]: https://www.w3.org/WAI/WCAG21/Understanding/target-size "Understanding Success Criterion 2.5.5: Target Size | WAI | W3C"


## Validação visual pós-ajuste

As capturas iniciais em 390 × 844 e 1280 × 900 confirmaram que a barra crítica permanece fixa e acessível na parte inferior, com quatro ações em grade no mobile e em linha no desktop. A captura headless registrou o conteúdo editorial em estado visual muito claro/fadeado, provavelmente por tempo de renderização/animação ou estado de carregamento da sessão; por isso, a validação visual deve considerar também a captura do ambiente de desenvolvimento, que exibiu o hero com contraste normal, e uma nova captura com atraso de renderização se necessário. Não houve sinal de estouro horizontal da barra inferior nas capturas analisadas.


## Validação visual com atraso de renderização

As capturas com atraso de renderização confirmaram o estado visual final do portal: no mobile 390 × 844, o hero aparece com contraste adequado, o conteúdo crítico surge antes das seções secundárias, os cards permanecem em uma coluna e a barra inferior fixa mantém os quatro controles em grade de duas colunas. No desktop 1280 × 900, a hierarquia editorial e a barra inferior em linha continuam preservadas. As capturas feitas pelo navegador headless exibem um banner próprio do ambiente de preview (“This page is not live...”) sobre a parte inferior; esse banner não pertence ao código do site e pode cobrir parcialmente a barra crítica apenas durante a validação em preview, não como comportamento da interface implementada.
