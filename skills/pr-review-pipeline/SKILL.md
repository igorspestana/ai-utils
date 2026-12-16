---
name: pr-review-pipeline
description: Conduz uma revisão ponta a ponta de um pull request, incluindo teste manual, revisões especializadas, avaliação dos achados e rascunhos de comentários inline. Use quando o usuário pedir uma revisão completa de PR.
---

# Complete PR Review

Faça uma revisão abrangente e somente de leitura de um pull request. A entrada obrigatória é a URL ou o número do PR. Entregue evidências e rascunhos para revisão humana; não altere o código do PR nem publique comentários.

## Entrada obrigatória

- `pr` (obrigatória): URL ou número do pull request.
- Se `pr` não for informado, peça ao usuário a URL ou o número e aguarde antes de iniciar a revisão. Não deduza o PR pela branch, pelo repositório ou pelo contexto da conversa.
- Se o identificador informado não puder ser reconhecido como PR, peça um identificador válido antes de prosseguir.

## Fluxo

Execute as etapas na ordem descrita. Não inicie uma etapa enquanto a anterior não tiver terminado.

1. **Preparar a versão**
   - Use `gh` para identificar o repositório, a branch de origem e o SHA mais recente do PR. Não presuma que o repositório ou a branch atuais correspondam ao PR.
   - Confira o repositório local, a branch atual e o estado do worktree. Preserve a branch e todas as alterações preexistentes.
   - Disponibilize a versão do PR sem sobrescrever trabalho local; use clone ou worktree separado se necessário.
   - Confirme e registre a branch e o SHA analisados. Todas as etapas seguintes devem usar essa versão.
   - Verifique se o PR faz parte de uma pilha: confira se sua branch base é a branch de origem de outro PR, se há outros PRs usando a branch deste PR como base e se a descrição ou os comentários apontam PRs relacionados. Registre os PRs relacionados, suas relações na pilha e seus estados.

2. **Executar o teste manual**
   - Leia a descrição do PR via `gh` e extraia o roteiro, pré-requisitos, passos e resultados esperados.
   - Prepare o ambiente necessário e execute o roteiro completo na versão confirmada. Registre passos, resultados observados e divergências por cenário.
   - Se não houver roteiro de teste manual no PR, registre que a etapa foi pulada porque não havia roteiro e prossiga para a revisão backend. Não invente passos nem substitua o teste manual por análise de código ou testes automatizados.
   - Se o roteiro estiver incompleto ou não puder ser executado por um impedimento, registre o que verificou e o motivo. Interrompa a sequência e reporte a revisão como incompleta.

3. **Revisar backend**
   - Execute integralmente a skill `pr-review-backend`, fornecendo a URL ou o número do PR. Registre achados e evidências.

4. **Revisar a qualidade dos testes**
   - Somente após concluir a etapa backend, execute integralmente `test-quality-review`, com a URL ou o número do PR. Registre achados e evidências.

5. **Analisar bugs e segurança**
   - Somente após concluir a revisão de testes, execute integralmente `find-bugs` (`skills/third-party/sentry/find-bugs/`) sobre as mudanças da versão confirmada do PR.
   - Siga seu `SKILL.md`, incluindo diff completo, mapeamento da superfície de ataque, verificações e auditoria final. Registre achados e evidências.

6. **Avaliar criticamente os resultados**
   - Reconstrua o contexto do PR — necessidade atendida, comportamento anterior, resultado esperado e fluxos afetados — consultando a descrição, issues e documentos vinculados, PRs relacionados na pilha, documentação relevante e o código dos componentes envolvidos. Use esse contexto tanto para avaliar os achados quanto para explicá-los ao desenvolvedor.
   - Reúna todos os achados candidatos das três revisões especializadas e todas as divergências do teste manual. Avalie cada item comparando o comportamento apontado com o objetivo e o resultado esperado do PR, regras de negócio ou contratos relevantes, comportamento da codebase e cobertura efetiva dos testes. O contexto informa a avaliação, mas não substitui evidência de que o problema ou risco existe.
   - Não omita candidatos: registre cada um no relatório, inclusive quando não for confirmado, for duplicado ou não justificar ação. Para cada item, indique a origem (revisão ou cenário manual), evidências, impacto e condições de ocorrência, e classifique a **validade** como `confirmado`, `parcial/inconclusivo`, `não comprovado`, `duplicado` ou `coberto por outro PR`.
   - Classifique também a **relevância** separadamente: `alta` para impacto material em requisito central, segurança, dados ou fluxo crítico; `média` para impacto real limitado a condições ou cenários específicos; `baixa` para impacto pequeno e localizado; `não aplicável` quando o candidato não for comprovado ou for apenas duplicado. Explique brevemente cada classificação. Relevância mede o impacto caso o problema exista; não transforma um candidato não comprovado em achado confirmado.
   - Para cada candidato, verifique as mudanças dos PRs relacionados na pilha. Se outro PR implementar uma solução que cobre o mesmo problema, mantenha o candidato no relatório como `coberto por outro PR`, sem apresentá-lo como falha pendente deste PR. Informe o link do PR que contém a solução e sua localização precisa: arquivo e linha ou trecho do diff; inclua commit ou referência equivalente se isso ajudar a localizar a mudança. Confirme a localização no diff desse PR. Se a solução estiver apenas descrita ou planejada, sem implementação verificável, registre-a como não resolvida e avalie o risco restante.

7. **Preparar comentários inline**
   - Antes de criar rascunhos, consulte as threads de review não resolvidas de cada PR correspondente via GitHub. Compare cada achado confirmado e acionável com o conteúdo e a localização das threads; compare o problema descrito, não apenas a linha, que pode ter mudado.
   - Se uma thread aberta já apontar o mesmo problema, mantenha o achado no relatório, registre o link da thread, arquivo, linha e um resumo do comentário existente, e não crie um rascunho duplicado. Não responda, resolva nem altere a thread nesta etapa.
   - Se a consulta às threads falhar, registre a limitação e não afirme que não há discussão existente. Marque quaisquer rascunhos como não verificados quanto a duplicidade.
   - Para achados confirmados e acionáveis sem thread correspondente, execute `review-reply-comments` somente com esses itens e o contexto técnico, trechos do diff e localizações verificadas. Não passe a URL do PR nessa chamada: use os achados fornecidos para gerar novos rascunhos, sem entrar no fluxo de resposta a threads abertas.
   - Produza um rascunho por achado confirmado e acionável sem discussão aberta correspondente, identificando arquivo, linha, severidade e justificativa. Se não houver uma linha defensável, informe a limitação sem inventar localização.
   - Não publique comentários durante a revisão. Se não houver achados confirmados e acionáveis sem thread correspondente, registre isso e dispense a geração de rascunhos; mantenha todos os candidatos e threads correspondentes no relatório.

## Atualização do PR e condições de parada

Antes de concluir, consulte `gh` novamente e compare o SHA mais recente do PR com o SHA analisado. Se o PR mudou, prepare a nova versão e repita o teste manual e as revisões especializadas nessa versão antes de concluir; resultados de SHAs diferentes não devem ser combinados como uma revisão concluída.

Se uma etapa obrigatória não puder ser realizada por falta de acesso, dependências ou outro impedimento não resolvível, interrompa a sequência. Informe evidências, impedimento e trabalho pendente; não declare a revisão concluída. Não faça refatorações nem análises adicionais sem benefício direto para este fluxo.

## Relatório final

Apresente:

- Link do PR, branch de origem e SHA analisado.
- Se o PR faz parte de uma pilha, o mapa dos PRs relacionados, suas relações e estados; se não encontrar outros PRs na pilha, registre isso.
- Uma explicação contextual, objetiva e didática da mudança, em passos curtos e encadeados (baby steps), cobrindo:
  1. o problema ou necessidade que motivou o PR e o cenário em que aparece;
  2. o contexto relevante do sistema: componentes e fluxos envolvidos, comportamento anterior e impacto para usuários ou outros sistemas;
  3. qual mudança ou capacidade o PR oferece;
  4. o que foi alterado e como essas alterações funcionam na prática;
  5. qual estratégia de implementação foi usada e por que ela se encaixa no contexto observado.
- Resultado do teste manual por cenário.
- Resumo das três revisões especializadas.
- Todos os achados candidatos, sem omissões, com origem, validade, relevância, evidências e justificativas; para cada candidato coberto por outro PR, inclua o link desse PR e o arquivo e linha ou trecho do diff onde a solução foi implementada.
- Threads de review abertas que já apontem os mesmos achados, com link, arquivo, linha e resumo; declare quando não foi possível verificar threads.
- Rascunhos inline somente para achados confirmados e acionáveis, quando aplicável.
- Limitações e etapas pendentes, se a revisão estiver incompleta.

O objetivo da explicação contextual é dar ao desenvolvedor o pano de fundo necessário para julgar se os achados gerados fazem sentido, mesmo quando ele não conhece todo o contexto do PR. Ela também deve deixar visível qual comportamento esperado e quais requisitos foram usados pela skill ao avaliar cada achado. Consulte a descrição do PR, issues e documentos vinculados, PRs relacionados na pilha, documentação relevante do repositório e o código dos componentes e fluxos afetados; não dependa apenas do resumo escrito pelo autor. Escreva com linguagem simples, objetiva e progressiva, explicando siglas ou conceitos específicos quando necessário. Baseie as afirmações em evidências, diferencie fatos observados de inferências e declare quando o contexto ou a estratégia não puderem ser confirmados. Apresente primeiro o contexto e depois os achados com suas avaliações, de modo que o desenvolvedor possa conferir se o julgamento é coerente.

Se houver rascunhos inline, termine o relatório perguntando: `Quer que eu publique estes rascunhos como comentários inline nos PRs correspondentes?` Aguarde a resposta do usuário e não publique nada antes de uma confirmação explícita. Se o usuário confirmar, consulte novamente as threads abertas e valide as localizações antes de publicar; publique somente rascunhos sem thread correspondente. Se uma thread correspondente tiver surgido, não duplique o comentário e informe o usuário. Se não for possível verificar as threads, não publique o rascunho afetado. Se o usuário não confirmar, não publique.

Declare a revisão concluída somente quando o código analisado corresponder ao SHA mais recente confirmado, o teste manual tiver sido executado ou a etapa tiver sido registrada como pulada por ausência de roteiro, as três revisões especializadas tiverem sido concluídas e todos os candidatos tiverem validade e relevância classificadas. Inclua um rascunho inline para cada achado confirmado e acionável.
