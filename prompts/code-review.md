---
title: "Revisão completa de pull request"
description: "Executa teste manual, revisões técnicas e avaliação de achados de um PR, preparando rascunhos de comentários inline."
author: "igorspestana"
last_updated: "2026-12-08"
tags: ["engenharia", "code-review", "pull-request", "github"]
target_models: ["Codex"]
inputs:
  - name: "PR"
    required: true
    description: "URL do pull request a revisar"
---

Ative o modo goal e execute o roteiro de teste manual e as revisões do PR informado abaixo. Entregue os resultados e, para cada achado relevante, um rascunho de comentário inline.

**PR:** <URL_DO_PR>

### 1. Regras de execução

- Use o **GitHub CLI (`gh`)** para consultar o PR, sua descrição, seu diff e os demais dados necessários às revisões. - Execute os passos abaixo na ordem indicada. Inicie um passo somente após concluir o anterior. - Preserve a branch atual e todas as alterações preexistentes no ambiente. Não descarte nem sobrescreva trabalho para preparar a revisão. - Não altere o código do PR nem publique comentários; o objetivo é validar e produzir rascunhos. - Registre evidências suficientes para distinguir resultados observados de hipóteses ou verificações que não puderam ser realizadas.

### 2. Passo 1 — Preparação da versão do PR

- Use `gh` para identificar o repositório, a branch de origem e o commit mais recente do PR informado. Não presuma que o diretório ou a branch atuais correspondam ao PR. - Confira o repositório local, a branch atual e o estado do worktree antes de preparar o ambiente. - Obtenha a versão atual do PR sem sobrescrever alterações existentes. Se necessário, use um clone ou worktree separado para preservar o trabalho local. - Confirme que o código a ser analisado corresponde ao commit mais recente da branch de origem do PR. Registre a branch e o SHA analisados. - Execute os passos seguintes nessa versão. Antes de concluir, confira via `gh` se o commit mais recente do PR continua sendo o analisado. Se o PR tiver sido atualizado, prepare a nova versão e repita os passos necessários para que os resultados correspondam ao commit mais recente.

### 3. Passo 2 — Teste manual

- Leia a descrição do PR via `gh` e identifique o roteiro de teste manual, seus pré-requisitos, passos e resultados esperados. - Prepare o ambiente necessário e execute o roteiro completo sobre a versão confirmada do PR. - Registre, para cada cenário, os passos executados, o resultado observado e eventuais divergências em relação ao resultado esperado. - Se o roteiro estiver ausente, incompleto ou não puder ser executado, registre o que foi possível verificar e o impedimento. Não substitua silenciosamente o teste manual por análise de código ou testes automatizados.

### 4. Passo 3 — Revisão backend

Somente após concluir o teste manual, execute integralmente a skill **pr-review-backend**, fornecendo a URL ou o número do PR. Registre os achados e as evidências que os sustentam.

### 5. Passo 4 — Qualidade dos testes

Somente após concluir a revisão backend, execute integralmente a skill **test-quality-review**, fornecendo a URL ou o número do PR. Registre os achados e as evidências que os sustentam.

### 6. Passo 5 — Análise de bugs e segurança

Somente após concluir a análise da qualidade dos testes, execute integralmente a skill **find-bugs** (`skills/third-party/sentry/find-bugs/`) sobre as mudanças do PR. Siga as etapas e o formato de saída definidos no `SKILL.md`, incluindo a revisão do diff completo, o mapeamento da superfície de ataque e a auditoria final. Registre os achados e as evidências que os sustentam.

### 7. Passo 6 — Avaliação crítica dos achados

Após concluir as três revisões, avalie cada achado, incluindo eventuais divergências encontradas no teste manual:

- Verifique se há um problema concreto e reproduzível ou um risco fundamentado. - Considere o escopo e o contexto do PR, o comportamento da codebase e a cobertura efetiva dos testes existentes. - Identifique impacto, condições de ocorrência e evidências. - Mantenha apenas os achados que justifiquem uma ação no contexto do PR. Descarte apontamentos especulativos, duplicados ou sem necessidade real de solução, registrando brevemente o motivo.

### 8. Passo 7 — Rascunhos de comentários

Se houver achados mantidos, execute a skill **review-reply-comments** para produzir um rascunho inline por achado.

Forneça à skill a lista de achados e o contexto técnico necessário, incluindo trechos do diff e localizações verificadas. Identifique arquivo, linha, severidade e justificativa de cada comentário. Se não for possível determinar uma linha defensável, explicite a limitação sem inventar uma localização.

Os comentários devem ser objetivos, colaborativos e prontos para revisão humana. Não publique comentários nem interaja com as threads do PR.

Se nenhum achado for mantido, registre esse resultado e dispense este passo.

### 9. Conclusão

Considere o objetivo concluído somente quando:

- O código analisado corresponder ao commit mais recente do PR, confirmado antes da conclusão. - O roteiro manual tiver sido executado e seus resultados registrados. - As skills **pr-review-backend**, **test-quality-review** e **find-bugs** tiverem sido executadas sobre o PR. - Todos os achados tiverem sido avaliados e classificados como mantidos ou descartados, com justificativa. - Houver um rascunho inline para cada achado mantido, quando aplicável.

Na resposta final, apresente o link, a branch de origem e o SHA do PR analisado, os resultados do teste manual, um resumo das revisões, os achados mantidos e descartados com suas justificativas e os rascunhos de comentários, se houver.

**Condições de parada:** se uma etapa obrigatória não puder ser realizada por falta de acesso, dependências externas ou outro impedimento não resolvível, interrompa a sequência e não declare o objetivo concluído. Registre as evidências, o impedimento e o trabalho pendente. Não realize refatorações ou revisões adicionais sem benefício concreto para os critérios acima.
