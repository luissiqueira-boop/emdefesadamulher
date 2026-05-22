# Critérios de auditoria responsiva para `/` e `/admin`

As referências indicadas pelo usuário foram consultadas em 11/05/2026 e serão usadas como base prática para a revisão das páginas do projeto.

| Fonte | Critérios aplicáveis ao projeto |
| --- | --- |
| UXPin — Responsive Design: Best Practices & Examples | Priorizar uma abordagem mobile-first; usar grades fluidas com `auto-fit`/`minmax` quando adequado; aplicar tipografia fluida com `clamp()`; garantir que imagens e vídeos não ultrapassem o contêiner; escolher breakpoints conforme o conteúdo começa a quebrar, com atenção a 360–480, 481–767, 768–1023, 1024–1279 e 1280+; usar divulgação progressiva para conteúdo secundário; manter alvos de toque com pelo menos 44–48px; testar em múltiplas larguras e orientações. |
| Figma — Responsive Website Design: Key Components | Garantir que layout, conteúdo, design e texto se adaptem ao tamanho da tela; preservar hierarquia visual consistente; usar layouts flexíveis, grades, media queries, navegação responsiva, mídia responsiva e texto responsivo; tratar acessibilidade como parte da responsividade; testar e iterar com foco em experiência sem pinça/zoom e sem rolagem horizontal indevida. |

## Checklist operacional

A auditoria das rotas `/` e `/admin` deve confirmar que o conteúdo essencial aparece primeiro no celular, que botões críticos mantêm área de toque suficiente, que títulos não estouram em 320–390px, que cartões e tabelas alternam para padrões adequados ao espaço disponível, que filtros não criam rolagem horizontal, que textos têm contraste e espaçamento legíveis, e que a experiência mantém a identidade visual atual sem alterar a paleta existente.

## Referências

[1]: https://www.uxpin.com/studio/blog/best-practices-examples-of-excellent-responsive-design/ "Responsive Design: Best Practices & Examples | UXPin"
[2]: https://www.figma.com/resource-library/responsive-website-design/ "Responsive Website Design: Key Components - Figma"
