# Notas de revisão visual

A prévia do portal carregou corretamente com o título **Portal de Apoio à Mulher**. A barra fixa de emergência exibe os botões **180**, **190** e **Sair rápido** no topo. A seção hero apresenta a mensagem principal com contraste adequado sobre a ilustração clara, seguindo a regra de texto escuro em imagem high-key.

A rolagem até o final confirmou que a seção de **QR Code gerado a partir da URL atual** aparece com QR Code renderizado, botões de download em **SVG** e **PNG**, e opção de impressão. A seção de uso recomendado para adesivos também aparece com imagem editorial discreta. O link de aconselhamento pastoral permanece como pendência operacional porque a URL exata do app Ponte não foi fornecida no PRD.

## Validação das funcionalidades “Agora” e “Sair” — 2026-05-09

A prévia atualizada exibiu a barra superior com aviso de navegação segura, botão **Agora**, telefones **180** e **190** e botão **Sair rápido**. Ao acionar **Agora**, foi aberto um modal de emergência com canais imediatos: Polícia Militar 190, Central 180, WhatsApp do Ligue 180 e busca por Casa da Mulher Brasileira. O layout manteve a identidade visual editorial e apresentou botões grandes, legíveis e navegáveis.

O botão **Sair rápido** dentro do modal redirecionou imediatamente para `https://www.google.com/`, reproduzindo o comportamento observado no site de referência. O atalho global **ESC** foi implementado no código para executar a mesma saída rápida.

A validação adicional confirmou que pressionar **ESC** a partir do portal também redireciona imediatamente para `https://www.google.com/`, mantendo o mesmo comportamento de saída rápida observado no site de referência.

## Validação — Ocultar tela

A funcionalidade **Ocultar tela** foi validada na prévia do portal em 09/05/2026. O botão aparece na barra superior de segurança junto às ações **Agora**, **180**, **190** e **Sair rápido**. Ao ser acionado, uma camada escura cobre imediatamente o conteúdo principal, exibindo apenas um painel discreto com a mensagem “Conteúdo protegido”, além dos controles **Mostrar novamente** e **Sair rápido**. O controle de revelação remove a camada e restaura a visualização normal da página. O botão **Sair rápido** dentro da camada redireciona corretamente para `https://www.google.com/`.

A verificação `pnpm check` e o build de produção `pnpm build` foram executados com sucesso após a implementação. O build reportou apenas o aviso padrão de chunk acima de 500 kB, sem impedir a geração da versão de produção.

## Ajustes de saída rápida e remoção de seções — 2026-05-09

A função **Sair rápido** foi ajustada para acionar uma ocultação visual imediata da página e, em seguida, navegar para `https://www.google.com/` usando substituição do item atual no histórico do navegador. O comportamento foi validado na prévia: após clicar em **Sair rápido**, o navegador abriu o Google e o comando de voltar não retornou ao portal.

As seções **Rede em formação**, **Material para evento e adesivos** e **Uso recomendado** foram removidas do componente principal. A busca no código-fonte não encontrou mais esses títulos nem os componentes/ativos diretamente associados a essas áreas.

A verificação TypeScript e o build de produção foram executados com sucesso. O build emitiu apenas o aviso padrão de tamanho de chunk, sem erro de compilação.

## Ajuste dos botões da barra superior — validação

A barra superior foi revisada na prévia do portal e passou a exibir quatro ações: **AGORA**, **POLÍCIA (190)**, **OCULTAR** e **SAIR**. O botão **180** não aparece mais na barra. O botão **OCULTAR** foi acionado e a camada escura de privacidade apareceu imediatamente, mantendo os controles discretos de revelar novamente e sair rápido.

A verificação TypeScript e o build de produção foram executados com sucesso após o ajuste dos rótulos e da quantidade de botões. O build manteve apenas o aviso padrão de chunk acima de 500 kB, sem erro de compilação.
