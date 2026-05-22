# Achados visuais da auditoria responsiva

As referências da UXPin e da Figma foram traduzidas para critérios práticos de **mobile-first**, adaptação por breakpoints, prevenção de overflow horizontal, hierarquia legível, alvos de toque confortáveis e conteúdo prioritário acima da dobra.

Na rota `/`, a captura em 360 px mostra uma experiência coerente: não há overflow horizontal, os cartões críticos aparecem em coluna, os botões mantêm área de toque suficiente e a hierarquia editorial permanece legível. O aviso de preview do ambiente Manus aparece no rodapé da captura, mas não pertence ao código do site.

Na rota `/admin`, a auditoria automatizada não encontrou overflow no documento, mas a inspeção visual da captura em 360 px revelou dois pontos de melhoria. Primeiro, o título grande do cartão de login fica visualmente cortado à direita por ser muito largo para o painel mobile. Segundo, o botão de mostrar/ocultar senha mede 40 × 40 px, abaixo do alvo recomendado de 44 × 44 px. Esses pontos devem ser corrigidos para aproximar o login administrativo de uma experiência responsiva de excelência.
