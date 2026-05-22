# Validação visual — adaptação inspirada em oidebora.lovable.app

A prévia atual apresenta a nova direção **Editorial de Protocolo de Emergência**: fundo pêssego com grade sutil, faixa superior vermelha de navegação segura, título grande em caixa alta, cards retangulares numerados e tipografia pesada semelhante à referência. A estrutura ficou mais próxima de uma página de protocolo/ação imediata do que de uma landing page editorial acolhedora.

A barra crítica continua presente com os quatro controles exigidos: **AGORA**, **POLÍCIA (190)**, **OCULTAR** e **SAIR**. Na prévia do ambiente de desenvolvimento, há uma tarja amarela de “preview mode” sobreposta na parte inferior da tela, o que pode atrapalhar cliques visuais nos botões fixos durante a inspeção. Essa tarja pertence ao ambiente de prévia e não ao código do site.

A validação técnica foi executada com sucesso por `pnpm check` e `pnpm build`. O build produziu apenas o aviso padrão de chunk JavaScript acima de 500 kB, sem impedir a compilação.

## Validação do modal AGORA

O botão **AGORA** foi acionado programaticamente porque a tarja do ambiente de prévia estava sobreposta à barra fixa inferior. O modal abriu corretamente, com o novo visual de protocolo, mantendo canais imediatos como Polícia Militar 190, Central 180, WhatsApp do Ligue 180 e Casa da Mulher Brasileira.
