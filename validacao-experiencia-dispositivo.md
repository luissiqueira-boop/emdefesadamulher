# Validação — experiência por dispositivo

A versão atual da página principal foi ajustada para diferenciar a navegação por **computador** e por **celular/smartphone**. Na prévia em layout desktop, a faixa superior informa: “Navegação segura — no computador, pressione ESC ou SAIR para abandonar a página rapidamente”. O texto principal também identifica que o acesso está sendo feito por computador e orienta a manter um celular ou telefone físico próximo para emergências.

O botão fixo antes rotulado apenas como **POLÍCIA (190)** aparece no desktop como **190: USE TELEFONE**, com função de abrir orientação em modal em vez de prometer uma ligação direta. O card **RISCO À VIDA** no desktop orienta explicitamente: “No computador, use um telefone próximo para ligar 190 agora”.

O modal **Ajuda agora** também foi validado em desktop: ele explica que o computador pode não conseguir completar ligações e recomenda usar um celular ou telefone físico para discar 190 em risco imediato. A tecla **ESC** foi testada no navegador e executou a saída rápida para o Google, conforme a orientação exibida.

As seções de segurança digital foram reorganizadas para orientar limpeza de rastros no computador, incluindo histórico, cache, cookies e downloads recentes, além da limpeza local do portal. O build e a verificação TypeScript foram executados com sucesso após as alterações.

## Validação final após encurtamento de textos

A faixa superior de navegação segura foi encurtada para evitar corte em smartphones estreitos. No celular, ela exibe **“Celular: SAIR + limpar rastros”**, mantendo a orientação essencial sem ocupar largura excessiva. No computador, exibe **“Computador: ESC ou SAIR”**, reforçando a saída rápida por teclado e botão.

A experiência foi reorganizada para distinguir claramente os contextos: em **celular/smartphone**, o botão **LIGAR 190** permanece como ação direta de chamada; em **computador**, a interface informa que o usuário deve usar um telefone físico ou celular próximo para ligar 190, pois o desktop pode não realizar chamadas. A tecla **ESC** foi testada e redirecionou para a página de saída rápida.

Foram executados `pnpm check` e `pnpm build` após os ajustes finais. Ambos passaram sem erros. A captura mobile final confirmou que a faixa superior curta e os CTAs principais cabem melhor em largura de smartphone, preservando a estética editorial do projeto.
