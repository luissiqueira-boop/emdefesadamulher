# Tarefas — funcionalidades “Agora” e “Sair”

- [x] Acessar o site de referência `https://teste-siteaponte.lovable.app` e registrar que a URL retorna **Project not found**, sem comportamento de “Agora” disponível para análise.
- [x] Identificar que o comportamento de “Sair” da referência `teste-siteaponte.lovable.app` não está disponível porque o projeto está indisponível; manter no portal atual saída por substituição de histórico para o Google.
- [x] Comparar os comportamentos disponíveis com o portal atual e registrar achados em `reference-findings.md`.
- [x] Implementar os ajustes no frontend mantendo a filosofia visual de protocolo acolhedor e seguro adotada no portal atual.
- [x] Validar build, TypeScript e funcionamento básico no navegador.
- [x] Salvar checkpoint e entregar a nova versão ao usuário.

## Ocultar tela

- [x] Adicionar um botão **Ocultar tela** à barra superior de segurança.
- [x] Implementar uma camada escura imediata que cubra o conteúdo sensível da página.
- [x] Incluir controles discretos para revelar a página novamente ou sair rápido para o Google.
- [x] Validar funcionamento por clique, acessibilidade por teclado, responsividade e build.

## Ajustes de saída rápida e conteúdo

- [x] Alterar **Sair rápido** para usar substituição de histórico, evitando que o botão voltar retorne ao portal.
- [x] Aplicar o mesmo comportamento de saída rápida ao botão fixo, ao modal **Agora**, à camada **Ocultar tela** e ao atalho **ESC**.
- [x] Remover a seção **Rede em formação** e todo o seu conteúdo.
- [x] Remover a seção **Material para evento e adesivos** e todo o seu conteúdo.
- [x] Remover a seção **Uso recomendado** e todo o seu conteúdo.
- [x] Validar TypeScript, build, navegação e ausência das seções removidas.

## Ajustes da barra de ações — rótulos e remoção do 180

- [x] Remover o botão **180** da barra superior de ações.
- [x] Alterar o botão **190** para **POLÍCIA (190)** mantendo o link telefônico para 190 no celular e orientação segura no computador.
- [x] Alterar o botão **Ocultar tela** para **OCULTAR** mantendo a camada escura de privacidade.
- [x] Alterar o botão **Sair rápido** para **SAIR** mantendo a substituição de histórico.
- [x] Validar responsividade, build e comportamento dos botões atualizados.

## Adaptação visual para referência oidebora.lovable.app

- [x] Analisar a referência visual fornecida pelo usuário e registrar padrões de layout, tipografia, cores, espaçamento e interação em `reference-findings.md`.
- [x] Comparar a referência com a implementação atual do Projeto A Ponte - v2.
- [x] Adaptar os arquivos de frontend para preservar a aparência visual de protocolo da referência, mantendo AGORA, POLÍCIA (190), OCULTAR e SAIR.
- [x] Validar TypeScript e build de produção após a adaptação.
- [x] Salvar um checkpoint independente desta cópia e reportar as mudanças ao usuário.

## Ajustes solicitados em 2026-05-09

- [x] Atualizar o botão **Limpar rastros** para executar a limpeza máxima permitida no navegador: `localStorage`, `sessionStorage`, Cache Storage, cookies acessíveis ao site, tentativa de desregistro de service workers e instruções para apagar histórico/cache no mobile e web.
- [x] Registrar claramente a limitação técnica: páginas web não podem apagar o histórico completo do navegador nem caches fora do escopo do próprio site por políticas de segurança do navegador.
- [x] Atualizar **Aconselhamento pastoral** para redirecionar para `https://docs.google.com/forms/d/e/1FAIpQLSfy1wR2bduKzlkq-yoTGp4TmvP2qIoXeG97mfAKjVki1KZvYg/viewform`.
- [x] Renomear **APOIO A TRAUMAS** para **APOIO PSICOLÓGICO**.
- [x] Criar modal de **Apoio Psicológico** com Nome obrigatório, e-mail opcional, WhatsApp opcional com DDD, dropdown com opções incluindo **Outro**, e campo de texto.
- [x] Substituir a configuração antiga por cliente de e-mail pelo envio direto de **Apoio Psicológico** via backend com assunto `[A PONTE][FALA DEBORA][APOIO PSICOLÓGICO]`, sem expor e-mail de destino na interface.
- [x] Renomear **BLINDAGEM JURÍDICA** para **APOIO JURÍDICO**.
- [x] Trocar a descrição para: “Peça ajuda a advogados(as) sobre direitos, medidas protetivas, guarda e próximos passos”.
- [x] Criar modal de **Apoio Jurídico** com Nome obrigatório, e-mail opcional, WhatsApp opcional com DDD, dropdown com opções incluindo **Outro**, e campo de texto.
- [x] Substituir a configuração antiga por cliente de e-mail pelo envio direto de **Apoio Jurídico** via backend com assunto `[A PONTE][FALA DEBORA][APOIO JURÍDICO]`, sem expor e-mail de destino na interface.
- [x] Validar TypeScript, build e interações principais.

## Ajustes de experiência por dispositivo

- [x] Adaptar textos e CTAs quando o acesso ocorrer em **celular/smartphone**, priorizando ligações diretas, WhatsApp, saída rápida e limpeza de rastros mobile.
- [x] Adaptar textos e CTAs quando o acesso ocorrer em **computador**, reduzindo a ênfase em ligação direta pelo botão **POLÍCIA (190)** e orientando a usar telefone físico/celular próximo.
- [x] Informar com clareza que, no computador, a tecla **ESC** pode acionar a saída rápida; no celular, usar o botão **SAIR**.
- [x] Reagrupar informações de segurança digital para separar orientações de **celular** e **computador**.
- [x] Ajustar a barra de emergência e os cards para que os rótulos/descrições sejam contextuais ao dispositivo sem remover as ações críticas.
- [x] Validar a experiência visual e textual em viewport desktop e mobile.
- [x] Executar `pnpm check` e `pnpm build` após os ajustes.

## Ajustes solicitados — envio direto e remoção de denúncia

- [x] Remover a seção/card **Denúncia segura** da página principal.
- [x] Reagrupar e reajustar os cards restantes para manter hierarquia visual e fluxo coerente após a remoção.
- [x] Substituir o fluxo `mailto:` dos formulários de **Apoio Psicológico** e **Apoio Jurídico** por envio direto pelo próprio site.
- [x] Implementar backend seguro para receber os formulários e notificar a responsável sem expor o endereço de destino no frontend.
- [x] Manter os assuntos solicitados: `[A PONTE][FALA DEBORA][APOIO PSICOLÓGICO]` e `[A PONTE][FALA DEBORA][APOIO JURÍDICO]`.
- [x] Configurar envio sem novos segredos externos, usando o canal seguro de notificação ao proprietário já disponível no backend do projeto.
- [x] Validar formulário em mobile e desktop com mensagens de sucesso e erro sem abrir aplicativo de e-mail.
- [x] Executar validação TypeScript, build e salvar checkpoint final.

## Ajustes solicitados — 2026-05-09, revisão final

- [x] Atualizar a seção **O QUE ACONTECE APÓS O CONTATO** para informar que as mensagens serão encaminhadas à equipe e que haverá retorno se dados de contato forem deixados.
- [x] Remover do modal **AGORA** a opção **Casa da Mulher Brasileira**, pois o link não está funcionando.
- [x] Corrigir a orientação dos ícones dos cards/acordeões da seção **Privacidade e rastros**, garantindo que não fiquem girados em 90º ou mais.
- [x] Atualizar testes e validações para cobrir os ajustes finais.
- [x] Salvar novo checkpoint após os ajustes finais.

## Revisão mobile-first — 2026-05-09

- [x] Analisar a referência da Figma sobre design mobile-first e extrair critérios aplicáveis ao portal.
- [x] Auditar `client/index.html` para confirmar viewport e fundamentos de renderização em dispositivos móveis.
- [x] Auditar `client/src/pages/Home.tsx` quanto à hierarquia mobile-first, ordem do conteúdo crítico, CTAs, formulários, contexto por dispositivo e ausência de interações dependentes exclusivamente de hover.
- [x] Auditar `client/src/index.css` quanto a breakpoints mobile-first, tamanhos mínimos de toque, legibilidade, espaçamento, rolagem, modais e barra crítica em telas pequenas.
- [x] Implementar correções necessárias sem alterar a paleta visual existente de marfim, sálvia e argila.
- [x] Validar a experiência em viewports mobile e desktop, incluindo botões AGORA, POLÍCIA (190), OCULTAR e SAIR.
- [x] Atualizar ou acrescentar testes Vitest que verifiquem os ajustes mobile-first relevantes no código-fonte.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` sem erros.
- [x] Salvar novo checkpoint da revisão mobile-first e entregar relatório objetivo ao usuário.

## Teste temporário de envio para contato@tancisimoes.com — 2026-05-09

- [x] Identificar a implementação atual de envio dos formulários de Apoio Psicológico e Apoio Jurídico.
- [x] Registrar qual é o destinatário ou canal original antes de qualquer alteração temporária.
- [x] Configurar temporariamente os envios de teste para `contato@tancisimoes.com`, sem perder a referência do destino original.
- [x] Testar no site as opções de envio com o campo de texto contendo exatamente `Este e-mail é um teste.`.
- [x] Cancelado pelo usuário: não confirmar recebimento de e-mails de teste.
- [x] Cancelado pelo usuário: não aguardar confirmação de recebimento; manter o canal definitivo atual sem testes temporários.
- [x] Verificado por auditoria de código: não há destinatário temporário ativo ao final.
- [x] Substituído por checkpoint de cancelamento formal dos testes temporários.

## Opção B escolhida — envio temporário via SMTP

- [x] Cancelado pelo usuário: não solicitar credenciais SMTP para testes temporários.
- [x] Cancelado pelo usuário: não criar validação de variáveis SMTP temporárias.
- [x] Cancelado pelo usuário: não implementar envio temporário para `contato@tancisimoes.com`.
- [x] Cancelado pelo usuário: não executar teste real de e-mail.
- [x] Encerrado: o fluxo ativo permanece sem SMTP temporário e usa o canal seguro existente junto ao armazenamento em banco.
- [x] Validado por auditoria de código: o código final não mantém envio permanente para `contato@tancisimoes.com`.

## Ajuste de escopo — teste sem credenciais SMTP fornecidas

- [x] Reavaliar se o backend atual permite alterar destinatário real para `contato@tancisimoes.com` sem configurar SMTP ou provedor transacional.
- [x] Se houver canal técnico viável, alterar temporariamente somente o backend para teste com `contato@tancisimoes.com`.
- [x] Encerrado por cancelamento: testes externos foram cancelados e a alternativa definitiva adotada é armazenamento em banco com notificação segura ao proprietário.
- [x] Preservar o registro de que o canal original é `notifyOwner` para restauração final.

## Ajuste operacional — FormSubmit temporário sem SMTP

- [x] Implementar chamada temporária exclusivamente de teste via FormSubmit AJAX para `contato@tancisimoes.com`, mantendo `notifyOwner` como canal original e ativo.
- [x] Informar que o primeiro envio pode exigir confirmação única do destinatário no e-mail de ativação do FormSubmit.
- [x] Remover integralmente a chamada temporária ao FormSubmit após a decisão de não prosseguir com SMTP e preservar somente `notifyOwner` junto ao armazenamento em banco.

## Complemento de validação — interface real dos formulários

- [x] Cancelado pelo usuário: não testar os formulários pela interface com a mensagem `Este e-mail é um teste.`.
- [x] Encerrado por cancelamento: FormSubmit não será usado no fluxo ativo.

## Incidente de teste — e-mail não recebido em contato@tancisimoes.com

- [x] Investigar por que os envios técnicos retornaram sucesso, mas o destinatário informou que não recebeu os e-mails de teste.
- [x] Cancelado pelo usuário: não executar teste autorizado contra FormSubmit real.
- [x] Definir uma alternativa de envio realmente comprovável caso o FormSubmit não permita entrega sem confirmação prévia do destinatário.
- [x] Preparar o backend para capturar e registrar a resposta do FormSubmit (status e corpo JSON/texto) em um próximo teste autorizado.
- [x] Documentar formalmente a alternativa comprovável de entrega, preferencialmente SMTP temporário, com variáveis necessárias e condição de restauração do canal original.
- [x] Cancelado pelo usuário: não coletar evidência adicional de FormSubmit.
- [x] Cancelado pelo usuário: não reexecutar testes de e-mail.

## Nova solicitação — configurar envio para bfranco.contato@gmail.com

- [x] Cancelado pelo usuário: não prosseguir com configuração de envio para `bfranco.contato@gmail.com`.
- [x] Cancelado pelo usuário: não configurar destinatário ou provedor temporário.
- [x] Cancelado pelo usuário: não validar envio para `bfranco.contato@gmail.com`.

## Nova solicitação — infraestrutura de armazenamento em banco de dados

- [x] Criar tabela de banco de dados para armazenar submissões dos formulários de Apoio Psicológico e Apoio Jurídico.
- [x] Definir campos mínimos de auditoria, status, tipo de apoio, dados de contato informados e mensagem enviada.
- [x] Implementar helper de banco para gravar submissões sem armazenar segredos ou credenciais.
- [x] Integrar a gravação da submissão ao fluxo backend existente dos formulários.
- [x] Executar migração do banco de dados com `pnpm db:push`.
- [x] Atualizar testes automatizados para validar persistência, validação de entrada e preservação do canal de notificação existente.
- [x] Executar validações `pnpm check`, `pnpm test` e `pnpm build` antes do checkpoint.

## Cancelamento formal dos testes temporários de e-mail — 2026-05-09

- [x] Cancelar formalmente todos os testes temporários de e-mail para `contato@tancisimoes.com` e `bfranco.contato@gmail.com`.
- [x] Marcar como encerradas por cancelamento as pendências antigas de SMTP, FormSubmit, confirmação de recebimento e validação externa.
- [x] Confirmar no código ativo que não há envio temporário, FormSubmit ou destinatário de teste configurado.
- [x] Preservar somente o fluxo definitivo com armazenamento em banco de dados e notificação segura ao proprietário.
- [x] Executar validações finais após o cancelamento e preparar checkpoint de encerramento.

## Nova solicitação — tela administrativa de submissões protegida por senha

- [x] Definir proteção por senha para a área administrativa sem hardcode de credenciais no código.
- [x] Criar procedimento backend para autenticar a senha administrativa e emitir sessão administrativa segura.
- [x] Criar procedimento backend protegido para listar todas as submissões dos formulários com campos essenciais de auditoria e contato.
- [x] Criar rota e tela `/admin` com formulário de senha, estados de erro/carregamento e listagem das submissões.
- [x] Garantir que a tela administrativa seja responsiva, discreta e alinhada ao design mobile-first existente.
- [x] Atualizar testes automatizados para autenticação administrativa, bloqueio sem senha e listagem protegida.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` antes do checkpoint.
- [x] Salvar checkpoint da área administrativa protegida e entregar instruções de uso.

## Correção de encerramento — área administrativa protegida

- [x] Salvar um novo checkpoint após a implementação da área administrativa protegida.
- [x] Entregar ao usuário instruções objetivas de acesso e uso da rota `/admin`.

## Nova solicitação — execução das opções 2, 3 e 4

- [x] Implementar, na interface administrativa `/admin`, ações para marcar submissões como revisadas ou encerradas diretamente na tela.
- [x] Cancelado pelo usuário nesta rodada: não preparar orientação de domínio nem executar ação relacionada a publicação.
- [x] Cancelado pelo usuário nesta rodada: a opção 4 não será executada; escopo limitado às opções 1 e 2.
- [x] Atualizar testes automatizados para cobrir a alteração de status pela interface administrativa.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` antes do checkpoint.
- [x] Salvar checkpoint final e entregar relatório objetivo da nova versão.

## Nova solicitação — executar somente opções 1 e 2

- [x] Adicionar filtros por status na tela administrativa `/admin`.
- [x] Adicionar filtros por tipo de apoio na tela administrativa `/admin`.
- [x] Permitir marcar submissões como revisadas diretamente na interface administrativa.
- [x] Permitir marcar submissões como encerradas diretamente na interface administrativa.
- [x] Não executar nenhuma ação relacionada a domínio, publicação ou opção 4 nesta solicitação.
- [x] Atualizar testes automatizados para filtros e ações de status.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` antes do checkpoint.
- [x] Salvar checkpoint final e entregar relatório objetivo da nova versão.

## Nova solicitação — busca, CSV e observações internas

- [x] Adicionar busca por nome e e-mail na tela administrativa `/admin`.
- [x] Adicionar exportação CSV das submissões exibidas na tela administrativa.
- [x] Adicionar campo de observações internas por submissão/atendimento.
- [x] Persistir observações internas no banco de dados com schema e migração.
- [x] Atualizar testes automatizados para busca, exportação CSV e observações internas.
- [x] Executar `pnpm db:push`, `pnpm check`, `pnpm test` e `pnpm build` antes do checkpoint.
- [x] Salvar checkpoint final e entregar relatório objetivo da nova versão.

## Nova solicitação — alterar rota administrativa

- [x] Alterar a rota da área administrativa protegida para o caminho especial solicitado na revisão anterior.
- [x] Atualizar textos, referências internas e testes que mencionam a rota administrativa antiga.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` antes do checkpoint.
- [x] Salvar checkpoint final e entregar a nova instrução de acesso.

## Auditoria solicitada — segurança da página administrativa

- [x] Avaliar vulnerabilidades de segurança da rota `/admin` com base no código atual.
- [x] Entregar riscos classificados e recomendações práticas ao usuário.

## Mapeamento solicitado — trilha a partir da rota administrativa

- [x] Mapear rotas, estados internos e destinos acessíveis a partir de `/admin`.
- [x] Entregar ao usuário a trilha de páginas em formato objetivo.

## Verificação solicitada — edição visual da Home

- [x] Verificar em `client/src/pages/Home.tsx` se o título e o texto de orientação refletem a edição visual aplicada.
- [x] Executar validação técnica adequada após a edição textual.
- [x] Salvar checkpoint novo da versão com a edição visual verificada.

## Correção manual solicitada — texto do bloco AGORA

- [x] Atualizar manualmente o texto de orientação para: “Se houver risco imediato, toque em um dos botões abaixo para iniciar uma chamada AGORA.”
- [x] Verificar que o texto foi alterado no ponto correto da Home e que não restou a versão anterior no fluxo mobile.
- [x] Executar validação técnica adequada após a alteração textual.
- [x] Salvar checkpoint novo da versão com o texto corrigido.

## Verificação solicitada — selo e título da Home

- [x] Verificar em `client/src/pages/Home.tsx` se o selo foi alterado para “CONTRA A VIOLÊNCIA · CONTRA O ABUSO”.
- [x] Verificar em `client/src/pages/Home.tsx` se o título principal foi alterado para “encontre ajuda”.
- [x] Executar validação técnica adequada após a alteração visual.
- [x] Salvar checkpoint novo da versão com selo e título atualizados.

## Verificação solicitada — texto institucional mobile da Home

- [x] Verificar se a edição visual alterou o texto mobile “Você está em um celular...” para o novo texto institucional solicitado.
- [x] Aplicar manualmente em `client/src/pages/Home.tsx`, se necessário, o texto: “Neste site você encontra o que precisa para romper ciclos de violência e abuso, apoio psicológico, jurídico e aconselhamento pastoral.”
- [x] Executar validação técnica adequada após a alteração textual.
- [x] Salvar checkpoint novo da versão com o texto institucional mobile atualizado.

## Verificação solicitada — ajustes finos dos textos mobile da Home

- [x] Verificar se o texto institucional mobile foi alterado para incluir “além de apoio psicológico, jurídico e aconselhamento pastoral”.
- [x] Verificar se o texto de orientação mobile foi alterado para “Se estiver em perigo imediato, toque em LIGAR 190 ou disque 190 antes de enviar qualquer pedido de apoio.”
- [x] Aplicar manualmente em `client/src/pages/Home.tsx` os ajustes textuais que não foram localizados pela edição visual automática.
- [x] Executar validação técnica adequada após os ajustes textuais.
- [x] Salvar checkpoint novo da versão com os ajustes finos dos textos mobile.

## Solicitação — adicionar Denúncia segura às opções da Home

- [x] Adicionar a opção “Denúncia segura” ao bloco de opções da Home, com número, título, descrição e ação alinhados à referência enviada.
- [x] Ajustar a sequência/numeração das demais opções para acomodar a nova opção sem quebrar a lógica visual do bloco.
- [x] Revisar o layout responsivo do bloco de opções após a inclusão da nova opção.
- [x] Atualizar os testes automatizados que validam a composição das opções da Home.
- [x] Executar validações técnicas após a alteração.
- [x] Salvar checkpoint novo da versão com “Denúncia segura” adicionada.

## Verificação visual — texto Denúncia segura e remoção de seção

- [x] Confirmar que a descrição de “Denúncia segura” ficou como “Registro de ocorrência com sigilo absoluto. Atendimento 24 horas.”
- [x] Remover a seção da Home marcada visualmente com o comentário “Deletar”, preservando o restante da página.
- [x] Confirmar que o título da seção remanescente de privacidade foi alterado para “DADOS PROTEGIDOS.”, se a seção permanecer aplicável após a remoção solicitada.
- [x] Atualizar testes automatizados afetados pelas mudanças de conteúdo ou remoção de seção.
- [x] Executar validações técnicas após as alterações.
- [x] Salvar checkpoint novo da versão com as edições visuais aplicadas.
- [x] Remover do CSS global as regras órfãs `.security-note`, `.safety-list` e `.safety-list li` após a exclusão da seção correspondente na Home.

## Verificação visual — rótulo 190 e texto desktop da Home

- [x] Verificar se o texto “Orientação 190” ainda aparece na Home e alterá-lo para “LIGAR 190”, se necessário.
- [x] Verificar se o texto desktop “celular ou telefone físico” ainda aparece na Home e alterá-lo para “celular ou telefone”, se necessário.
- [x] Atualizar testes automatizados afetados pelas alterações textuais da Home.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após as alterações.
- [x] Salvar novo checkpoint com as edições visuais verificadas.

## Verificação visual — retorno após solicitação de apoio

- [x] Verificar se o texto de retorno após contato foi alterado para “Se você solicitou apoio psicológico ou jurídico, a equipe responsável irá entrar em contato o mais rápido possível pelo canal que você indicar.”
- [x] Atualizar testes automatizados afetados pela nova microcopy de retorno após contato.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após a alteração textual.
- [x] Salvar novo checkpoint com a alteração de microcopy validada.

## Verificação visual — privacidade, rastros e exclusões do acordeão

- [x] Verificar se a microcopy de “Limpar rastros” foi alterada para “Use a opção \"Limpar rastros\" para apagar dados locais que este portal pode controlar no celular.”
- [x] Verificar se a microcopy de sigilo foi alterada para “Os dados e informações relatados neste site para pedir apoio serão mantidos sob sigilo.”
- [x] Remover da Home os elementos marcados visualmente como “DELETAR” no acordeão e no rodapé/conteúdo correspondente.
- [x] Atualizar testes automatizados afetados pelas alterações de microcopy e remoção de elementos.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após as alterações.
- [x] Salvar novo checkpoint com as alterações visuais validadas.

## Verificação visual — remoção de parágrafo marcado como deletar

- [x] Localizar o parágrafo da Home marcado visualmente como “deletar” próximo ao trecho indicado e removê-lo se ainda estiver presente.
- [x] Atualizar testes automatizados afetados pela remoção do parágrafo.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após a remoção.
- [x] Salvar novo checkpoint com a remoção validada.

## Ajustes solicitados — barra e modal AGORA mobile

- [x] Remover o botão **OCULTAR** da barra de emergência, preservando os demais controles críticos.
- [x] Melhorar a visibilidade do botão **AGORA** na barra de emergência, especialmente em mobile.
- [x] Corrigir a visibilidade e o posicionamento do modal **AGORA** em mobile para evitar sobreposição dos botões da barra sobre o conteúdo do modal.
- [x] Atualizar testes automatizados afetados pela remoção do botão e pelos ajustes visuais/responsivos.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após os ajustes.
- [x] Salvar novo checkpoint com a correção validada.

## Ajustes solicitados — proporção e microinteração da barra de emergência

- [x] Garantir que os botões **AGORA**, **POLÍCIA (190)** e **SAIR** tenham largura igual em qualquer dispositivo.
- [x] Adicionar uma microinteração/animação ao botão **AGORA** para aumentar seu destaque sem prejudicar legibilidade ou acessibilidade.
- [x] Alterar a cor do botão **SAIR** para ficar visualmente diferente do botão **AGORA**.
- [x] Atualizar testes automatizados afetados pelos ajustes de layout e animação da barra.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após os ajustes.
- [x] Salvar novo checkpoint com os ajustes validados.

## Verificação visual — título de privacidade

- [x] Confirmar que o título da seção de privacidade foi alterado de **DADOS PROTEGIDOS.** para **DADOS SEGUROS.**
- [x] Atualizar testes automatizados afetados pela alteração textual, se houver referência ao título antigo.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após a verificação.
- [x] Salvar novo checkpoint com a alteração visual validada.

## Verificação visual — texto de orientação 190 no computador

- [x] Investigar por que a edição visual do texto sobre ligar 190 no computador não foi aplicada automaticamente.
- [x] Alterar o texto de **No computador, use um celular ou telefone físico próximo para ligar 190 se houver risco imediato.** para **Use um celular ou telefone fixo para ligar 190 se houver risco imediato.**
- [x] Atualizar testes automatizados afetados pela alteração textual, se houver referência ao texto antigo.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após a verificação.
- [x] Salvar novo checkpoint com a alteração textual validada.

## Verificação visual — textos do modal AGORA

- [x] Alterar o item **Polícia Militar** para usar a descrição “Para risco imediato, disque 190 de um celular ou telefone fixo.”
- [x] Alterar o item **Central de Atendimento à Mulher** para **ATENDIMENTO À MULHER** com a descrição “Para risco imediato, disque 180 de um celular ou telefone fixo.”
- [x] Alterar o item **Ligue 180 — WhatsApp** para **ATENDIMENTO A MULHER - WHATSAPP** com a descrição “Se telefonar não for seguro, envie mensagem pelo WhatsApp.”
- [x] Atualizar testes automatizados afetados pelas mudanças textuais do modal.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após as alterações.
- [x] Salvar novo checkpoint com os textos do modal AGORA validados.

## Microinteração — animação do modal AGORA

- [x] Identificar a estrutura do modal AGORA e os componentes de diálogo usados.
- [x] Adicionar transição suave de abertura e fechamento ao conteúdo e ao overlay do modal.
- [x] Respeitar preferência de redução de movimento para acessibilidade.
- [x] Atualizar ou adicionar testes de regressão para proteger a animação do modal.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após a alteração.
- [x] Salvar novo checkpoint com a animação do modal validada.

## Correção — área administrativa sem listar submissões após login

- [x] Reproduzir ou investigar o fluxo em que a senha administrativa autoriza o acesso, mas a listagem de submissões não aparece.
- [x] Verificar roteamento, autenticação administrativa, cookie de sessão e chamada `adminPanel.listSubmissions`.
- [x] Corrigir a causa no backend ou frontend preservando a proteção por senha.
- [x] Atualizar testes automatizados para cobrir o carregamento da lista após login administrativo.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após a correção.
- [x] Salvar novo checkpoint com a área administrativa validada.

## Revisão visual da tela administrativa — Quebrando Ciclos

- [x] Verificar as alterações aplicadas automaticamente em `client/src/pages/AdminSubmissions.tsx` para título, subtítulo, rótulos e descrição do acesso.
- [x] Remover elementos marcados como `DELETAR` e eliminar o rótulo redundante do campo de senha.
- [x] Consolidar texto, ícone, campo e botão de login no card/modal `Área Protegida`, preservando largura, altura e design minimalista.
- [x] Atualizar testes de regressão para proteger os textos e a estrutura visual da tela administrativa.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` antes do checkpoint.
- [x] Salvar checkpoint com a revisão visual concluída.

## Ajuste visual — modal único central da área administrativa

- [x] Substituir o layout em dois blocos por um único modal/card central na rota `/admin`.
- [x] Manter todos os textos atuais: `Área protegida`, `QUEBRANDO CICLOS`, `Um projeto de combate à violência contra a mulher na Igreja A Ponte.`, `Acessar`, `Senha administrativa` e `Acessar submissões`.
- [x] Manter o campo de senha, o ícone de cadeado, o estado de carregamento e a acessibilidade por `aria-label`.
- [x] Ajustar o tamanho do modal central para corresponder visualmente ao antigo bloco esquerdo, com boa responsividade em telas menores.
- [x] Atualizar testes de regressão para proteger a estrutura de modal único central.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` antes do checkpoint.
- [x] Salvar checkpoint com o modal único central concluído.

## Ajuste visual — formulário do modal administrativo

- [x] Alterar o rótulo superior de `ÁREA PROTEGIDA` para `ÁREA RESTRITA`.
- [x] Remover o texto/título `Acessar` do formulário interno do modal.
- [x] Posicionar a div com o ícone de cadeado ao lado do campo de senha.
- [x] Reduzir a largura visual do campo de senha mantendo responsividade.
- [x] Alterar o texto do botão de `Acessar submissões` para `ACESSAR`.
- [x] Atualizar testes de regressão para proteger os novos textos e a nova estrutura do formulário.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` antes do checkpoint.
- [x] Salvar checkpoint com os ajustes do formulário administrativo concluídos.

## Ajuste de acessibilidade — contraste do botão ACESSAR no modal administrativo

- [x] Auditar o contraste visual atual do botão `ACESSAR` no modal administrativo `/admin`.
- [x] Aplicar melhoria de cor, peso visual ou estado interativo para garantir boa legibilidade e acessibilidade do botão.
- [x] Atualizar testes de regressão para proteger o contraste e os estilos essenciais do botão `ACESSAR`.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após o ajuste.
- [x] Salvar checkpoint com a melhoria de contraste do botão `ACESSAR`.

## Ajuste de feedback — loading no botão ACESSAR

- [x] Auditar o fluxo atual de autenticação no modal administrativo `/admin`.
- [x] Adicionar animação de carregamento no botão `ACESSAR` enquanto a autenticação estiver em processamento.
- [x] Garantir que o botão fique desabilitado durante o processamento para evitar múltiplos envios.
- [x] Atualizar testes de regressão para proteger o estado de loading e o feedback textual/acessível.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após o ajuste.
- [x] Salvar checkpoint com o loading do botão `ACESSAR`.

## Ajuste de usabilidade — mostrar/ocultar senha no modal administrativo

- [x] Auditar a estrutura atual do campo de senha no modal administrativo `/admin`.
- [x] Adicionar botão acessível para alternar entre mostrar e ocultar a senha digitada.
- [x] Garantir que o controle preserve o layout compacto com cadeado, campo reduzido e botão `ACESSAR`.
- [x] Atualizar testes de regressão para proteger o tipo dinâmico do campo, rótulos acessíveis e ícones de visibilidade.
- [x] Executar `pnpm check`, `pnpm test` e `pnpm build` após o ajuste.
- [x] Salvar checkpoint com o botão de mostrar/ocultar senha.

## Ajuste de autenticação — login Google com lista de e-mails admin

- [x] Auditar o fluxo atual de autenticação administrativa em `/admin`, incluindo senha, loading, mostrar/ocultar senha e autorização existente.
- [x] Criar tabela no banco para armazenar endereços de e-mail autorizados a acessar a área administrativa.
- [x] Implementar procedimentos backend para verificar se o e-mail autenticado pertence à lista de administradores autorizados.
- [x] Adicionar opção visual de login via conta Google no modal administrativo conforme referência fornecida, sem rever a imagem anexada.
- [x] Bloquear acesso de contas Google cujo e-mail não esteja cadastrado na lista de administradores autorizados.
- [x] Preservar compatibilidade visual e responsiva do modal, incluindo cadeado, campo de senha, botão `ACESSAR`, loading e controle mostrar/ocultar senha.
- [x] Atualizar testes de regressão para cobrir tabela, verificação de e-mail autorizado, botão Google e bloqueio de conta não autorizada.
- [x] Executar `pnpm db:push`, `pnpm check`, `pnpm test` e `pnpm build` após o ajuste.
- [x] Salvar checkpoint com o login Google administrativo e autorização por e-mail.

## Ajuste solicitado — texto e contas Google autorizadas

- [x] Alterar a frase abaixo do botão Google para `Use uma conta Google autorizada.`.
- [x] Incluir `bfranconutri@gmail.com` na lista de contas Google autorizadas do banco de dados.
- [x] Incluir `tancicleide.gomes@gmail.com` na lista de contas Google autorizadas do banco de dados.
- [x] Incluir `bfranco.contato@gmail.com` na lista de contas Google autorizadas do banco de dados.
- [x] Incluir `samucadantas@gmail.com` na lista de contas Google autorizadas do banco de dados.
- [x] Executar validações após a alteração de interface e do banco.
- [x] Salvar checkpoint final com o ajuste de texto e e-mails autorizados.

## Ajuste solicitado — área administrativa de mensagens

- [x] Renomear o título `Submissões` para `Mensagens` na área administrativa.
- [x] Alterar a descrição para `Mensagens enviadas pela página Quebrando Ciclos.`.
- [x] Transformar `Observações Internas` em uma coluna própria na tabela administrativa.
- [x] Aplicar quebra adequada no texto `0/4000 caracteres · visível apenas nesta área administrativa.` conforme a largura da coluna.
- [x] Aumentar espaçamento superior, inferior, esquerdo e direito nas células da tabela de visualização dos dados.
- [x] Incluir a ação `Reabrir` para casos encerrados.
- [x] Atualizar testes de regressão para cobrir textos, coluna de observações, espaçamento e ação `Reabrir`.
- [x] Executar `pnpm test`, `pnpm check` e `pnpm build` após as alterações.
- [x] Salvar checkpoint final com os ajustes da área administrativa de mensagens.

## Correções visuais da tabela de mensagens — 2026-05-11

- [x] Corrigir espaçamento lateral esquerdo e direito da tabela administrativa para evitar cabeçalhos e conteúdo colados às bordas.
- [x] Corrigir o botão de salvar observação para não sobrepor o contador/texto auxiliar.
- [x] Alterar a mensagem auxiliar do contador para `caracteres · visível apenas aqui`.
- [x] Atualizar testes de regressão para proteger as correções visuais e textuais.
- [x] Executar `pnpm test`, `pnpm check` e `pnpm build` após as correções.
- [x] Salvar checkpoint final com as correções visuais da tabela de mensagens.

## Ajustes de título e subtítulo da página inicial — 2026-05-11

- [x] Trocar o título principal da página inicial de `ENCONTRE AJUDA` para `QUEBRANDO CICLOS`.
- [x] Padronizar o subtítulo nas versões web e mobile com o texto informado pelo usuário.
- [x] Atualizar testes de regressão para proteger o novo título e subtítulo.
- [x] Executar `pnpm test`, `pnpm check` e `pnpm build` após as alterações.
- [x] Salvar checkpoint final com a atualização de título e subtítulo.

## Troca de caminho administrativo — 2026-05-11

- [x] Mapear todas as ocorrências do caminho administrativo antigo no projeto.
- [x] Substituir rotas, links e atalhos administrativos do caminho antigo para `/admin`.
- [x] Atualizar testes e documentação interna que apontavam para o caminho administrativo antigo.
- [x] Confirmar que não restam referências ativas ao caminho administrativo antigo após a troca.
- [x] Executar `pnpm test`, `pnpm check` e `pnpm build` após as alterações.
- [x] Salvar checkpoint final com a troca do caminho administrativo para `/admin`.

## Ajuste de feedback — toast de sucesso no login administrativo em `/admin`

- [x] Auditar o fluxo atual de autenticação administrativa por senha e Google no novo caminho `/admin`.
- [x] Garantir que uma notificação visual de sucesso apareça assim que o administrador fizer login corretamente.
- [x] Atualizar testes de regressão para proteger o toast de sucesso no login administrativo.
- [x] Executar `pnpm test`, `pnpm check` e `pnpm build` após a alteração.
- [x] Salvar checkpoint final do ajuste de feedback de login.

## Auditoria responsiva — `/` e `/admin`

- [x] Extrair critérios práticos das referências UXPin e Figma sobre design responsivo.
- [x] Auditar `/` em larguras mobile, tablet e desktop, identificando problemas de legibilidade, navegação, espaçamento e adaptação de layout.
- [x] Auditar `/admin` em larguras mobile, tablet e desktop, identificando problemas de login, painel, filtros, cartões e tabela.
- [x] Implementar ajustes responsivos sem alterar a identidade visual existente.
- [x] Atualizar testes de regressão para proteger os ajustes responsivos implementados.
- [x] Executar `pnpm test`, `pnpm check` e `pnpm build` após a melhoria responsiva.
- [x] Salvar checkpoint final da melhoria responsiva.

## Ajuste administrativo e revisão de segurança — barra superior e protocolo vibecoding

- [x] Consolidar critérios de UI da barra de rolagem superior e critérios de segurança a partir do texto colado e das referências fornecidas.
- [x] Auditar a visualização de dados de `/admin` para identificar onde sincronizar a rolagem horizontal superior com a tabela existente.
- [x] Implementar uma barra de rolagem horizontal no topo da visualização de dados administrativa, conforme a imagem de referência fornecida.
- [x] Mapear superfícies de ataque do projeto e executar varreduras de segredos, dependências, autorização, headers, erros e eventuais pontos LLM conforme o protocolo colado.
- [x] Aplicar correções viáveis de segurança encontradas no escopo do projeto, sem executar conteúdo não confiável como instrução.
- [x] Atualizar testes de regressão para proteger a barra superior e os achados de segurança corrigidos.
- [x] Executar `pnpm test`, `pnpm check`, `pnpm build` e auditorias de segurança aplicáveis após as alterações.
- [x] Salvar checkpoint final com a barra superior e a revisão de segurança documentada.

## Correção de pré-visualização — 2026-05-11

- [x] Diagnosticar por que a pré-visualização do projeto não está funcionando.
- [x] Corrigir a causa raiz identificada sem regredir a página inicial, `/admin` ou os ajustes de segurança recentes.
- [x] Validar o ambiente com verificação de status e testes essenciais após a correção.
- [x] Salvar checkpoint final da correção de pré-visualização.

## Mover rota inicial para `/emdefesadasmulheres` — 2026-05-11

- [x] Mapear todas as referências a `/` (rotas, redirecionamentos OAuth, navegação, testes) que precisam apontar para `/emdefesadasmulheres`.
- [x] Mover a `Home` para a nova rota `/emdefesadasmulheres` e redirecionar `/` para ela, preservando o roteamento existente.
- [x] Atualizar testes e suítes Vitest existentes para refletir a nova rota canônica e o redirecionamento.
- [x] Executar `pnpm test`, `pnpm check`, `pnpm build` e verificar a pré-visualização após a mudança.
- [x] Salvar checkpoint final da troca de rota.

## Réplica do wireframe low-fi em `/` — 2026-05-14

- [x] Coletar a estrutura, hierarquia e copy completas do wireframe low-fi em https://defendaafamilia.lovable.app/ navegando seção a seção.
- [x] Inventariar tokens e padrões do design system aplicado em `/emdefesadasmulheres` (cores, tipografia, espaçamento, botões, sombras, layout).
- [x] Substituir o redirecionamento atual de `/` por uma nova landing que reproduza a hierarquia do wireframe usando o design system de `/emdefesadasmulheres`, sem modificar essa página.
- [x] Atualizar/criar testes Vitest para a nova landing em `/` e ajustar o teste de roteamento canônico.
- [x] Executar `pnpm test`, `pnpm check`, `pnpm build` e validar a pré-visualização.
- [x] Salvar checkpoint final da nova landing institucional.

## Refatoração "Nosso entendimento" — 2026-05-14

- [x] Coletar textos completos dos 8 cards de https://defendaafamilia.lovable.app/#posicionamento.
- [x] Refatorar seção em Manifesto.tsx: cards mostram só numeração + título + botão LER.
- [x] Implementar modal (Dialog) com conteúdo completo + paginador "X / N" navegável.
- [x] Atualizar testes Vitest da landing para cobrir 8 cards + modal.
- [x] Validar com pnpm test, pnpm check, pnpm build e salvar checkpoint.

## Ajuste 2026-05-14 — Remoção da faixa de wireframe

- [x] Remover a faixa superior "WIREFRAME LOW-FI · DEFENDAAFAMILIA.COM.BR · IGREJA A PONTE" do topo do site.
- [x] Atualizar testes/validações afetados, rodar pnpm test/check/build e salvar checkpoint.

## Bugfix 2026-05-14 — Cards "Nosso entendimento"

- [x] Reproduzir a falha relatada no preview e identificar causa (resolvido pela tarefa "Card clicável" abaixo — dificuldade era atingir o botão LER no mobile).
- [x] Corrigir comportamento dos cards (LER abre modal, paginador funciona).
- [x] Adicionar/atualizar testes Vitest cobrindo o comportamento.
- [x] Validar pnpm test/check/build e salvar checkpoint.

## Ajuste 2026-05-14 — Card clicável

- [x] Tornar todo o card da seção "Nosso entendimento" clicável para abrir o modal, mantendo botão LER, foco visível e acessibilidade.
- [x] Atualizar/adicionar testes Vitest, rodar pnpm test/check/build e salvar checkpoint.

## Logo 2026-05-14 — Identidade A Ponte

- [x] Hospedar o SVG oficial via manus-upload-file --webdev e integrar no Header (canto superior esquerdo).
- [x] Garantir alt text, link para "/" e responsividade; atualizar testes/build e salvar checkpoint.

## Favicon 2026-05-14 — somosaponte.org.br

- [x] Baixar e identificar o favicon real de https://somosaponte.org.br/ (fonte: alicercedaponte.org.br/favicon.png).
- [x] Aplicar como favicon do app em múltiplos tamanhos (16/32/192/512 + ICO) e atualizar index.html.

## Renomear 2026-05-14 — Defenda a Família

- [x] Atualizar &lt;title&gt; e tags Open Graph em client/index.html.
- [x] VITE_APP_TITLE alinhado para "Defenda a Família" via UI nativa do Manus (built-in, confirmado no header do projeto).
- [x] Validar build/testes e salvar checkpoint.

## Rota 2026-05-14 — Migração para /defendaamulher

- [x] Mapear todas as referências a /emdefesadasmulheres no código.
- [x] Atualizar rotas, links e CTAs para /defendaamulher (via HOME_PATH centralizado).
- [x] Manter /emdefesadasmulheres redirecionando para a nova rota (LEGACY_HOME_PATH + LegacyHomeRedirect).
- [x] Atualizar testes Vitest e validar build/checkpoint.

## Identidade Visual 2026-05-14 — Diretrizes APTKV Dia da Família

- [x] Adicionar fontes Lora (serif) e Inter (sans) via Google Fonts.
- [x] Definir tokens (cores fogo/lavanda/marfim/preto/laranja) e gradientes radiais (fogo) reaproveitáveis.
- [x] Refazer landing "/" com fundo preto-marrom + degradê fogo, títulos Lora e subtítulos Inter caps; manter cards/links.
- [x] Refazer "/defendaamulher" com fundo lavanda + degradê fogo central, mesma tipografia; preservar funcionalidade dos cards de emergência.
- [x] Garantir contraste/legibilidade nos dois temas; rodar pnpm test/check/build e salvar checkpoint.

## Identidade 2026-05-15 — Sem grid

- [x] Remover grid de fundo das rotas / e /defendaamulher mantendo apenas o degradê.

## Identidade APTKV — Propagação

- [x] Reskin "Nosso entendimento" (cards, paginador, modal) na landing.
- [x] Reskin "Violência doméstica no Brasil" (estatísticas) na landing.
- [x] Reskin "Espaço de ajuda a mulheres" + destaque na landing.
- [x] Reskin "Ações da nossa igreja" + footer na landing.
- [x] Reskin do "/defendaamulher" (cards numerados, faixas, modais, snackbar, accordions).
- [x] Validar contraste/AA, rodar testes/check/build e salvar checkpoint final.

## CTA 2026-05-15 — Microcopy Quero ajuda agora

- [x] Ajustar texto do botão para "Quero ajuda agora", mantendo padrão editorial.
- [x] Validar build/testes e salvar checkpoint.

## Admin 2026-05-15 — Identidade APTKV em /admin

- [x] Mapear estrutura atual da rota /admin (componentes/classes/CSS).
- [x] Aplicar paleta lavanda+fogo, tipografia Lora/Inter e estilo dos cards APTKV preservando usabilidade.
- [x] Validar pnpm test/check/build e salvar checkpoint.

## Ações 2026-05-15 — Reescrever cards da seção de ações

- [x] Localizar a seção de ações na landing "/" e identificar os cards atuais.
- [x] Substituir pelos três novos itens (Roda de Conversa, Grupos de Caminhada da Restauração, Papo e Passos sobre Abusos) preservando estrutura (autor, título, descrição).
- [x] Atualizar testes Vitest, rodar pnpm test/check/build e salvar checkpoint.

## Auditoria 2026-05-15 — Mobile-first (guia Figma) na landing "/"

- [x] Ler o guia https://www.figma.com/resource-library/mobile-first-design/ e extrair princípios chave.
- [x] Auditar a landing "/" em viewports mobile (360, 390, 414) contra esses princípios.
- [x] Entregar diagnóstico priorizado com recomendações práticas (entregue em /home/ubuntu/auditoria_mobile/diagnostico-mobile-first.md e implementado nos Lotes 1-4).

## Nova solicitação — refinar campo Observações internas + mobile-first prioritário

- [x] Refinar campo "Observações internas" no admin (remover título duplicado, deixar minimalista)
- [x] Mobile-first Lote 1: hamburger menu no header da landing (substituir nav rolável)
- [x] Mobile-first Lote 1: aumentar área de toque dos links da nav (>= 44px)
- [x] Mobile-first Lote 2: text-wrap: balance + ajustes do hero title
- [x] Mobile-first Lote 3: CTA flutuante com safe-area-inset-bottom e auto-hide na seção emergência
- [x] Mobile-first Lote 4: reduzir placeholder do vídeo enquanto não publicado
- [x] Atualizar testes Vitest para cobrir hamburger + touch targets + observações simplificadas

## Nova solicitação — logo no /admin + renomear "Quebrando Ciclos"

- [x] Inserir logo branco "A Ponte" no topo esquerdo do card de login do /admin
- [x] Substituir todas as ocorrências de "Quebrando Ciclos" por "Defenda a Mulher" (UI + testes)
- [x] Atualizar testes Vitest e validar pnpm test/check/build

## Refinamento visual do card de login /admin

- [x] Tornar o logo "A Ponte" totalmente branco (versao SVG branca dedicada: APonteHor-white_80a17380.svg)
- [x] Alinhar o lead "Um projeto de combate..." à mesma coluna do form
- [x] Centralizar horizontalmente o bloco de conteúdo dentro do card (margens iguais)

## Refinamento adicional do card de login /admin

- [x] Reduzir o logo branco para ficar na largura aproximada de "ÁREA RESTRITA" (w-[8.5rem] sm:w-[9rem])
- [x] Arredondar o botão/ícone de cadeado seguindo o padrão dos demais elementos (rounded-none que vira 12px no .admin-shell)
- [x] Atualizar testes Vitest e validar pnpm test/check/build

## Background novo + logos tingidos da '/'

- [x] Identificar a cor exata do título principal da '/' (var(--aptkv-cream) = #f5ecd9)
- [x] Identificar onde os logotipos do Ponte aparecem na '/' (somente no header, via .manifesto-logo__image)
- [x] Subir a imagem do novo background como asset (/manus-storage/aptkv-bg-night_760ed70b.webp)
- [x] Aplicar background na '/' apenas em .manifesto-shell, preservando /admin (.admin-shell) e /defendaamulher (Home.tsx)
- [x] Tingir logo do Ponte na '/' com a cor do título (novo SVG APonteHor-cream com fill #f5ecd9)
- [x] Não foi necessário alterar overlays/divisores: header sticky e gradientes derivados continuam coerentes com o novo BG escuro
- [x] Atualizar testes Vitest e validar pnpm test/check/build (72/72 OK)

## Card de login /admin com BG noturno

- [x] Substituir gradiente do .admin-login-card pelo BG institucional noturno (preto + aura + imagem aptkv-bg-night)
- [x] Validar pnpm test/check/build e capturar screenshot

## /defendaamulher: novo BG + paleta emergência

- [x] Subir imagem de BG limpa (lilás com aura rosa-pêssego no canto superior-esquerdo, sem paleta de cores embarcada)
- [x] Aplicar BG apenas em .site-shell (escopo /defendaamulher), sem afetar / nem /admin
- [x] Mapear botões: AGORA (.emergency-now-button), POLÍCIA 190 (.emergency-link--danger), SAIR (.quick-exit)
- [x] Adotar tokens oficiais da paleta emergência (--emergency-fire #e2491f, --emergency-ink #0e0e10, --emergency-cream #fbf6e9) com fallback para variáveis legadas
- [x] Contrastes auditados: cream sobre fire e cream sobre ink mantêm WCAG AA
- [x] pnpm test/check/build OK (72/72)

## Refinamentos /defendaamulher — 2026-05-15

- [x] Aplicar paleta emergência (lilás/creme/fire/ink) aos modais de apoio (psicológico/jurídico)
- [x] Remover o aviso explicativo "O pedido será enviado diretamente pelo portal..." do modal
- [x] Substituir placeholder do textarea por "Você está em um ambiente seguro. Escreva o que achar necessário para este momento."
- [x] Remover o device-context-card (caixa "Este computador pode não conseguir fazer ligações...") do hero
- [x] Reduzir seal do hero para apenas "CONTRA A VIOLÊNCIA" (sem · CONTRA O ABUSO)
- [x] Alinhar largura do logotipo "A Ponte" à mesma largura do texto "CONTRA A VIOLÊNCIA"

## Tipografia e cores na /defendaamulher e modais — 2026-05-15

- [x] Títulos (Lora) em creme #fbf6e9
- [x] Subtítulos/section-kicker em Inter bold uppercase creme
- [x] Corpo de texto em Inter regular creme
- [x] Propagar a mesma regra aos modais (support-dialog--emergency)

## Logo creme no hero da /defendaamulher — 2026-05-15

- [x] Trocar src do logo do hero para a versão creme #f5ecd9

## Refino BG e legibilidade dos cards — 2026-05-15

- [x] Aproximar background da /defendaamulher à referência (lilás claro com aura rosa+pêssego)
- [x] Garantir uniformidade do BG em toda a página (sem gradientes parciais visíveis)
- [x] Corrigir fundo dos protocol-card para tinta translúcida (legibilidade do texto creme)
- [x] Corrigir cor do número 01..06 (creme translúcido) sobre o novo fundo dos cards

## Reforçar legibilidade e padronizar modais — 2026-05-15

- [x] Aumentar contraste do fundo dos protocol-card (tinta mais sólida)
- [x] Padronizar emergency-dialog (AGORA) com paleta tinta+creme+fogo
- [x] Padronizar trace-dialog (Limpar rastros) com paleta tinta+creme+fogo
- [x] Aplicar paleta à privacy-section (accordion-stack, details-body)
- [x] Corrigir <select> open: option com fundo tinta e texto creme

## Refinar modais de apoio (psi/juri) — 2026-05-15

- [x] Subtítulo do jurídico: "Nos conte o essencial para que possamos orientar os próximos passos com cuidado e discrição."
- [x] Subtítulo do psicológico: "Escreva apenas o que for seguro compartilhar."
- [x] Botão de envio: "ENVIAR SOLICITAÇÃO"
- [x] Labels: "E-MAIL" e "WHATSAPP" (sem "OPCIONAL")
- [x] Validar pelo menos um contato (e-mail OU whatsapp) preenchido
- [x] Mensagem de erro: "Informe e-mail ou WhatsApp para entrarmos em contato."
- [x] Mensagem de sucesso no próprio modal: "Mensagem enviada com sucesso. Aguarde o nosso contato."

## Remover intro dos modais — 2026-05-15

- [x] Remover DialogDescription dos modais Apoio psi/jurídico (manter a11y via VisuallyHidden)

## Modais sem rolagem — 2026-05-15

- [x] Compactar paddings, gaps e tipografia dos modais (Apoio psi/juri, AGORA, Limpar rastros) para caberem na viewport mobile sem scroll
- [x] Garantir max-height da viewport e overflow controlado (somente quando estritamente necessário)

## Máscara WhatsApp — 2026-05-15

- [x] Aplicar máscara (DD) DDDDD-DDDD ao campo WhatsApp dos modais de apoio (controlado, sem dependência externa)

## Remover cards 03/06/08 — 2026-05-15

- [x] Localizar e remover os cards 03, 06 e 08 da /defendaamulher mantendo a numeração visual coerente

## Renumerar cards 01–05 — 2026-05-15

- [x] Atualizar number e eyebrow dos 5 cards remanescentes para sequência 01,02,03,04,05

## Vídeo manifesto IMG_6679 — 2026-05-15

- [x] Converter IMG_6679.MOV para mp4 H.264/AAC compatível com web
- [x] Subir via manus-upload-file --webdev e referenciar no Manifesto.tsx

## Remover legenda do vídeo manifesto — 2026-05-15

- [x] Remover figcaption abaixo do vídeo manifesto

## Nav responsiva — 2026-05-15

- [ ] Tornar nav do Manifesto totalmente responsiva (hambúrguer em mobile, breakpoints fluidos)
