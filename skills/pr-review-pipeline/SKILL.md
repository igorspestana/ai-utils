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
   - Avalie cada achado das três revisões e cada divergência observada no teste manual, verificando se há problema concreto e reproduzível ou risco fundamentado.
   - Considere o escopo do PR, o comportamento da codebase e a cobertura efetiva dos testes. Registre impacto, condições de ocorrência e evidências.
   - Para cada achado candidato, verifique as mudanças dos PRs relacionados na pilha. Se outro PR já implementar uma solução que cobre o mesmo problema, não mantenha o apontamento como falha pendente deste PR; registre que ele está coberto pelo PR relacionado, com link e evidência. Se a solução estiver apenas descrita ou planejada, sem implementação verificável, não a trate como resolvida: registre essa condição e avalie o risco restante sem duplicar o contexto.
   - Classifique cada item como mantido ou descartado. Descarte itens especulativos, duplicados ou sem necessidade real de solução no contexto do PR e explique brevemente o motivo.

7. **Preparar comentários inline**
   - Se houver achados mantidos, execute `review-reply-comments` com a lista de achados e contexto técnico, incluindo trechos do diff e localizações verificadas.
   - Produza um rascunho por achado mantido, identificando arquivo, linha, severidade e justificativa. Se não houver uma linha defensável, informe a limitação sem inventar localização.
   - Não publique comentários nem interaja com threads do PR. Se nenhum achado for mantido, registre isso e dispense esta etapa.

## Atualização do PR e condições de parada

Antes de concluir, consulte `gh` novamente e compare o SHA mais recente do PR com o SHA analisado. Se o PR mudou, prepare a nova versão e repita o teste manual e as revisões especializadas nessa versão antes de concluir; resultados de SHAs diferentes não devem ser combinados como uma revisão concluída.

Se uma etapa obrigatória não puder ser realizada por falta de acesso, dependências ou outro impedimento não resolvível, interrompa a sequência. Informe evidências, impedimento e trabalho pendente; não declare a revisão concluída. Não faça refatorações nem análises adicionais sem benefício direto para este fluxo.

## Relatório final

Apresente:

- Link do PR, branch de origem e SHA analisado.
- Se o PR faz parte de uma pilha, o mapa dos PRs relacionados, suas relações e estados; se não encontrar outros PRs na pilha, registre isso.
- Uma explicação objetiva e didática da mudança, em passos curtos e encadeados (baby steps), cobrindo:
  1. qual mudança ou capacidade o PR oferece;
  2. o que foi alterado para entregar essa mudança;
  3. como as alterações funcionam na prática;
  4. qual estratégia de implementação foi usada e por que ela se encaixa no contexto observado.
- Resultado do teste manual por cenário.
- Resumo das três revisões especializadas.
- Achados mantidos e descartados, com evidências e justificativas; identifique os achados cobertos por outros PRs da pilha e referencie esses PRs.
- Rascunhos inline para os achados mantidos, quando aplicável.
- Limitações e etapas pendentes, se a revisão estiver incompleta.

Escreva essa explicação com linguagem simples, objetiva e progressiva, explicando siglas ou conceitos específicos quando forem necessários. Baseie-a na descrição do PR e no diff; diferencie fatos observados de inferências e declare quando não houver evidência suficiente para identificar a estratégia adotada. Apresente-a além dos achados, sem misturar a explicação funcional com a avaliação crítica.

Declare a revisão concluída somente quando o código analisado corresponder ao SHA mais recente confirmado, o teste manual tiver sido executado ou a etapa tiver sido registrada como pulada por ausência de roteiro, as três revisões especializadas tiverem sido concluídas e todos os achados tiverem sido avaliados. Inclua um rascunho inline para cada achado mantido.
