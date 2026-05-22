# Verificação visual — troca da rota administrativa para `/admin`

Data: 2026-05-11

A rota `/admin` foi aberta no ambiente de pré-visualização após a substituição do caminho administrativo. A tela exibiu o modal administrativo esperado com o rótulo **Área restrita**, o título **QUEBRANDO CICLOS**, o texto institucional, o campo **Senha administrativa**, o botão **ACESSAR** e o botão **ENTRAR COM GOOGLE**. Também foi observado que a sessão Google persistida é indicada como conta conectada, preservando o fluxo já existente de autenticação dupla.

O caminho antigo foi aberto em seguida no mesmo ambiente de pré-visualização e passou a exibir a página **404 PAGE NOT FOUND**, confirmando que ele não permanece registrado como rota ativa no frontend.

| Caminho verificado | Resultado observado | Evidência local |
|---|---|---|
| `/admin` | Modal administrativo renderizado corretamente | `/home/ubuntu/screenshots/3000-iouzm3kuc2pfrez_2026-05-11_13-01-36_9511.webp` |
| Caminho administrativo antigo | Página 404 exibida | `/home/ubuntu/screenshots/3000-iouzm3kuc2pfrez_2026-05-11_13-01-44_7130.webp` |

Validações complementares executadas nesta troca: `pnpm test`, `pnpm check` e `pnpm build`, todas concluídas com sucesso. A varredura textual por `abusonuncamais` não retornou ocorrências no projeto.
