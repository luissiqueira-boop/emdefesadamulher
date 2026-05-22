# Revisão visual — formulário do modal administrativo ajustado

A rota `/admin` foi aberta no navegador após a execução de `pnpm check`, `pnpm test` e `pnpm build`. A tela apresenta um único modal central em fundo vermelho, com o rótulo superior **Área restrita**, o título **QUEBRANDO CICLOS** e o texto institucional preservado.

No formulário, o texto/título interno **Acessar** foi removido. O ícone de cadeado aparece em uma caixa mostarda posicionada lateralmente ao campo **Senha administrativa**. O campo de senha está com largura reduzida em relação à largura total do modal e permanece responsivo. O botão inferior agora exibe **ACESSAR** em caixa alta.

A inspeção confirma que os ajustes solicitados foram aplicados visualmente sem retornar ao layout em dois blocos.

## Complemento — contraste do botão ACESSAR

Após a revisão de acessibilidade, o botão **ACESSAR** deixou de usar fundo mostarda com texto escuro e passou a usar fundo **ink** (`#3a182d`) com texto **cream** (`#f4d8c8`), borda mostarda clara, foco visível em mostarda clara e opacidade preservada no estado desabilitado. A razão de contraste calculada para texto `cream` sobre fundo `ink` é **11,50:1**, superior ao mínimo WCAG AA para texto normal. A rota `/admin` foi reaberta no navegador e a inspeção visual confirmou que o texto do botão ficou mais legível dentro do modal vermelho, inclusive quando o campo de senha ainda está vazio.


## Verificação visual — botão mostrar/ocultar senha

Em 11/05/2026, após a implementação do controle de visibilidade da senha na rota `/admin`, a inspeção visual confirmou que o modal administrativo preserva a composição central, o cadeado à esquerda do campo reduzido e o botão **ACESSAR** abaixo. O novo botão aparece dentro do campo de senha, alinhado à direita, com rótulo acessível inicial **Mostrar senha administrativa**.

Ao acionar o controle, o campo alternou de `type="password"` para `type="text"`, o ícone foi atualizado visualmente e o rótulo acessível passou para **Ocultar senha administrativa**, confirmando a microinteração esperada. A alteração manteve o layout compacto e não deslocou o botão **ACESSAR** nem o bloco de identidade **QUEBRANDO CICLOS**.
