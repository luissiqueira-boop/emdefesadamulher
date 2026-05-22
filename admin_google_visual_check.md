# Verificação visual do login Google administrativo

Rota verificada: `/admin` na pré-visualização do projeto.

Resultado inicial: o modal administrativo exibia o botão **ENTRAR COM GOOGLE**, mas uma sessão OAuth persistida e não autorizada disparava mensagem de bloqueio automaticamente ao abrir a rota. O fluxo foi ajustado para verificar a allowlist apenas quando o usuário retorna explicitamente do botão de login Google por meio do parâmetro `?google=1`.

Resultado final: ao abrir `/admin` diretamente, o modal apresenta a identidade visual **QUEBRANDO CICLOS**, o campo **Senha administrativa**, o botão **ACESSAR** e o botão **ENTRAR COM GOOGLE** sem mostrar alerta automático de e-mail não autorizado. A tela também informa a conta Google conectada quando há sessão OAuth existente, mas não libera acesso enquanto o e-mail não estiver cadastrado na lista autorizada.

Evidência visual local: `/home/ubuntu/screenshots/3000-iouzm3kuc2pfrez_2026-05-11_10-53-10_9720.webp`.
