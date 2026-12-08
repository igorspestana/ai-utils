# Critérios de revisão backend

Aplique os critérios pertinentes ao diff e ao contexto do projeto. Priorize riscos, regressões e falhas de cobertura; registre achados com evidência, impacto e localização. Não é necessário reproduzir esta lista na resposta. Considere a arquitetura, as tecnologias e as convenções adotadas pelo projeto, sem tratar preferências pessoais como defeitos.

## Objetivo e correção

- Compare a implementação com o objetivo do PR e, quando disponível, a tarefa ou issue. Verifique as regras de negócio e os fluxos principais.
- Procure erros lógicos, condicionais e comparações incorretas, casos de borda e efeitos indiretos em outros componentes ou consumidores.
- Avalie o tratamento de valores ausentes, erros e falhas; procure erros ignorados e mensagens de erro inadequadas.
- Verifique se alterações podem quebrar comportamentos existentes e se há caminho de migração para consumidores afetados por mudanças incompatíveis.

## Arquitetura e manutenção

- Avalie a separação de responsabilidades, a coesão, o acoplamento e a organização do domínio, da aplicação e da infraestrutura conforme a arquitetura do projeto.
- Verifique se a modelagem, os DTOs, as entidades e seus mapeamentos são adequados, incluindo exposição de entidades e contratos externos quando relevante.
- Procure duplicação, código sem uso, dependências desnecessárias, abstrações prematuras e complexidade desproporcional ao problema. Considere alternativas simples, como enums ou mapas de handlers, quando fizerem sentido.
- Avalie legibilidade, nomes, tamanho de funções e componentes, encapsulamento e facilidade de manutenção e evolução. Verifique se o fluxo é compreensível.
- Avalie a reutilização de código e identifique mutações desnecessárias, considerando a imutabilidade quando adequada.
- Verifique a organização de arquivos e módulos, a consistência de estilo e lint e as diretrizes aplicáveis do `AGENTS.md`, conforme os padrões do projeto. Considere SOLID sem transformá-lo em uma exigência abstrata.
- Avalie a correção das operações de igualdade e sua coerência com o cálculo de hash, quando aplicável; revise as estruturas de dados e transformações de coleções relevantes ao comportamento alterado.

## Persistência, desempenho e concorrência

- Avalie transações, consultas, índices e paginação de acordo com o volume e os requisitos de consistência. Procure consultas N+1 e problemas de carregamento de dados ou acesso a recursos fora de seu ciclo de vida.
- Procure chamadas e loops desnecessários, consumo excessivo de memória e gargalos reais nos caminhos afetados. Avalie se a solução escala conforme o volume e a carga esperados.
- Avalie segurança de threads, estado compartilhado, singletons e uso de coleções concorrentes quando houver acesso simultâneo.

### Coordenação concorrente no armazenamento

Quando o fluxo depender do armazenamento para coordenar operações concorrentes, como processamento de filas ou outbox:

- Avalie se o mecanismo adotado, como locks, operações atômicas ou controle otimista de versão, preserva as garantias exigidas pelo fluxo e evita processamento duplicado quando necessário.
- Verifique o comportamento diante de contenção, conflitos, falhas e novas tentativas, considerando a semântica e as garantias do armazenamento utilizado.
- Verifique a cobertura com operações independentes e sincronização controlada, usando uma infraestrutura representativa do ambiente de produção e adequada ao mecanismo adotado.
- Registre como achado falhas ou lacunas de cobertura que representem risco concreto; explicite limitações de evidência.

### Quando houver locks em banco SQL

- Avalie como o plano da consulta e os índices afetam os locks, considerando filtros, ordenação, limites, nível de isolamento e semântica do banco. Verifique se registros ou intervalos examinados podem ser bloqueados além dos retornados.
- Para fluxos que usam comandos como `FOR UPDATE`, `SKIP LOCKED` ou `NOWAIT`, verifique o comportamento esperado de espera ou avanço diante de registros bloqueados.
- Nos testes de coordenação por transações, use pelo menos duas transações independentes.
- Quando houver `SKIP LOCKED`, verifique com transações independentes que outra linha elegível pode ser processada enquanto uma linha está bloqueada, se essa for uma garantia exigida pelo fluxo.

## Segurança

- Avalie validação de entradas e tratamento de dados conforme seu uso, incluindo riscos de injeção e exposição em saídas.
- Verifique autenticação e autorização nos recursos e operações afetados.
- Procure segredos no código e dados sensíveis em logs, mensagens de erro ou respostas.

## Testes

- Verifique se as asserções comprovam os requisitos, cenários negativos e casos de borda relevantes.
- Avalie cobertura unitária e de integração conforme os riscos; identifique mocks excessivos que ocultem o comportamento real.
- Identifique loops ou ramificações nos testes que dificultem compreender os cenários ou verificar os resultados.

## Operação e compatibilidade

- Revise configurações, variáveis de ambiente, dependências, versões e compatibilidade com os ambientes e consumidores afetados.
- Avalie timeouts, retries, fallbacks e comportamento em caso de falha; verifique logs, métricas e rastreamento pertinentes.
- Avalie impacto em experiência e acessibilidade quando aplicável.
- Destaque para revisores experientes, conforme as práticas do projeto, alterações em esquema de banco, contratos de API, dependências relevantes, caminhos críticos de desempenho e funcionalidades sensíveis à segurança.
- Verifique se documentação e comentários necessários foram atualizados e identifique débitos técnicos introduzidos.
