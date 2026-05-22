# Análise do site de referência — funcionalidades “Agora” e “Sair”

## Observações iniciais

No site `https://teste-siteaponte.lovable.app`, a interface usa uma faixa superior de segurança com o texto “Navegação Segura — Seu histórico não está sendo gravado nesta página · Pressione ESC para sair”. Há dois controles persistentes no topo/rodapé visual da tela: **AGORA** e **SAIR AGORA ×**.

## Funcionalidade “Agora”

Ao acionar **AGORA**, a página não navega para outra URL. Ela abre um modal central com sobreposição escura sobre o conteúdo e título **“EMERGÊNCIA ATIVA — AJUDA AGORA.”**. O modal apresenta canais imediatos em formato de lista clicável: **Polícia Militar 190**, **Central de Atendimento à Mulher 180**, **Ligue 180 — WhatsApp (61) 99610-1180** e **Casa da Mulher Brasileira / Rede de proteção**. Há botão de fechar no canto superior direito e um botão destacado **“Sair rápido ×”** dentro do próprio modal. A mensagem inferior informa que “Tudo aqui é gratuito e sigiloso”.

## Funcionalidade “Sair”

Ao acionar **Sair rápido** dentro do modal, a página redireciona imediatamente para `https://www.google.com/`. O comportamento observado é uma saída rápida de segurança, destinada a substituir a tela do portal por uma página neutra. O site também comunica no topo que a tecla **ESC** deve acionar a saída, o que será implementado no portal como atalho global. O botão persistente **SAIR AGORA ×** no canto inferior direito/área fixa aparenta cumprir a mesma função de redirecionamento imediato.

## Atalho de teclado

O teste com a tecla **ESC** confirmou que o site de referência redireciona diretamente para `https://www.google.com/`. A implementação no portal deve, portanto, incluir um listener global de teclado para acionar a mesma saída rápida, além dos botões visíveis.
