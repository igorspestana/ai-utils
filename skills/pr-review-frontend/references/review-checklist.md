# Critérios de revisão frontend

Aplique os critérios pertinentes ao diff e ao contexto do projeto. Priorize riscos, regressões e falhas de cobertura; registre achados com evidência, impacto e localização. Não é necessário reproduzir esta lista na resposta. Considere as tecnologias, a arquitetura, os padrões e o público do produto; não trate preferências pessoais como defeitos.

## Objetivo e comportamento

- Compare a implementação com o objetivo do PR e, quando disponível, com a tarefa ou issue. Percorra os fluxos principais e verifique se o comportamento atende à experiência proposta e às regras de negócio.
- Procure erros lógicos, casos de borda, condições ou comparações incorretas e conteúdo renderizado indevidamente. Avalie valores ausentes, incompletos ou inesperados sem quebrar a interface.
- Verifique os estados vazio, carregamento, erro e sucesso, inclusive em conexão lenta. Garanta que o carregamento termine e que uma falha localizada não comprometa desnecessariamente a página.
- Avalie o comportamento para diferentes perfis e permissões, a consistência com o produto e as regressões em usuários, páginas, componentes e fluxos existentes.

## Componentes, estado e manutenção

- Avalie separação entre interface, estado, efeitos e integração; coesão, encapsulamento, acoplamento e responsabilidades de componentes, funções e módulos conforme a arquitetura do projeto.
- Verifique reutilização de componentes e utilitários existentes, duplicação, código e imports sem uso, abstrações prematuras e complexidade desproporcional. Extraia ou divida responsabilidades quando isso melhorar clareza e testes.
- Avalie legibilidade, nomes, tamanho de componentes e funções, organização de arquivos, testabilidade e facilidade de manutenção, evolução ou remoção da solução.
- Verifique a consistência de estilo, formatação e lint, os padrões aplicáveis de commits e PRs, e as diretrizes do `AGENTS.md`; considere as convenções e os componentes do projeto.
- Verifique os parâmetros e propriedades dos componentes: nomes claros, dados desnecessários e passagem excessiva por camadas. Avalie se o escopo do estado compartilhado é necessário.
- Verifique atualização e ciclo de vida do estado local e compartilhado; procure estado desnecessário, dados derivados duplicados, valores desatualizados em callbacks e efeitos com dependências incorretas ou sem limpeza adequada.
- Procure efeitos desnecessários, ciclos infinitos e renderizações excessivas. Avalie se memoização é necessária e correta, evitando otimização prematura.
- Verifique identidade e chaves estáveis em listas, especialmente quando itens podem ser reordenados, inseridos ou removidos; avalie filtros, ordenações, buscas, debounce e throttle conforme a interação.

## Integrações e contratos

- Verifique contratos com APIs e tipos compartilhados, compatibilidade com o backend e tratamento de campos novos, ausentes ou removidos. Avalie validação de dados e schemas, tipagens imprecisas e conversões inseguras quando aplicáveis.
- Procure requisições duplicadas ou disparadas no momento errado. Avalie tratamento de erros, mensagens acionáveis, timeout, novas tentativas e alternativas em caso de falha.
- Verifique cache e atualização de dados conforme sua natureza: evite dados dinâmicos obsoletos ou busca repetida desnecessária de dados estáveis.
- Quando houver rotas ou operações no servidor, verifique validação, tratamento de erros e códigos de resposta adequados.
- Avalie mudanças incompatíveis em contratos ou componentes compartilhados e o caminho de migração dos consumidores. Verifique migrações de dados quando necessárias.

## Segurança e privacidade

- Verifique autenticação, autorização e proteção de rotas: ações não permitidas, redirecionamentos, perfis diferentes e sessão expirada. Confirme que a autorização também é aplicada no servidor ou serviço responsável.
- Procure segredos ou configurações sensíveis expostos ao cliente, dados sensíveis na interface, logs e eventos, e uso indevido de variáveis de ambiente públicas.
- Avalie riscos de injeção e XSS: escape de dados, renderização de HTML externo, sanitização adequada, manipulação de URLs e abertura segura de links externos.

## Formulários e ações

- Verifique campos obrigatórios, validação, máscaras, formatos, limites de caracteres e mensagens de erro claras e associadas aos campos.
- Avalie envio por teclado quando aplicável, prevenção de submissões duplicadas, estados dos controles durante o envio e feedback de sucesso ou erro.
- Verifique fluxos de cancelamento, edição e remoção, incluindo confirmação para ações destrutivas quando apropriado.

## Acessibilidade

- Verifique semântica de elementos e controles, nomes acessíveis, rótulos associados aos campos e textos alternativos adequados para imagens.
- Avalie navegação e operação por teclado, foco inicial e visível, gerenciamento e retorno do foco em diálogos e fechamento por Escape quando apropriado.
- Verifique contraste, legibilidade, estados dos controles e acesso aos fluxos por leitores de tela. Avalie se animações e movimentos prejudicam o uso e respeitam preferências de redução de movimento quando aplicável.

## Responsividade e consistência visual

- Avalie a interface em tamanhos pequenos, móveis, tablets e desktops pertinentes; procure texto longo truncado indevidamente, transbordamento horizontal e problemas de alinhamento ou espaçamento.
- Verifique uso consistente do design system, componentes, tokens e estilos do projeto. Procure estilos duplicados ou não utilizados, efeitos globais indevidos, conflitos e especificidade excessiva.
- Verifique estados visuais de hover, foco, desabilitado, ativo e selecionado, além de feedback de ações e microinterações quando aplicáveis.

## Desempenho e carregamento

- Avalie impacto de listas grandes e renderizações frequentes; considere virtualização quando o volume e o comportamento justificarem.
- Verifique tamanho e carregamento de imagens e fontes, prioridade de conteúdo visível, carregamento tardio quando adequado e deslocamentos de layout.
- Avalie o impacto no bundle, imports pesados, divisão de código, carregamento tardio de componentes e eliminação de código não utilizado quando suportada.
- Verifique necessidade, tamanho e compatibilidade de dependências adicionadas, incluindo alternativas já disponíveis no projeto. Avalie o impacto de animações no desempenho.

## Navegação e renderização

- Verifique atualização e recarga da página, navegação de voltar e avançar, parâmetros de consulta e estado refletido na URL quando necessário.
- Avalie rotas dinâmicas, parâmetros inválidos, permissões, redirecionamentos e comportamento de página não encontrada. Verifique se a navegação e o pré-carregamento são adequados à solução adotada.
- Quando houver renderização no servidor e no cliente, procure divergências e erros de hidratação. Verifique que APIs exclusivas do navegador sejam usadas no ambiente correto e que dados passados entre ambientes sejam compatíveis com o mecanismo de serialização.
- Verifique limites entre código executado no servidor e no cliente, evitando enviar código ou dados desnecessários ao navegador. Avalie páginas, layouts e estados de carregamento e erro conforme o framework do projeto.

## Conteúdo e internacionalização

- Verifique clareza, tom e caráter acionável das mensagens, evitando detalhes técnicos desnecessários para o usuário.
- Quando aplicável, avalie tradução, textos fixos, consistência de idioma, pluralização, formatação de datas, moedas e números, e fuso horário.
- Verifique título, descrição, metadados, SEO, compartilhamento social e URLs canônicas quando relevantes à página.

## Testes, documentação e operação

- Verifique testes unitários, de componentes, integração e ponta a ponta conforme o risco. As asserções devem comprovar requisitos e casos de borda, sem se limitar a detalhes de implementação.
- Avalie cenários negativos, estados de carregamento, erro e vazio, permissões e acessibilidade quando relevantes. Identifique mocks excessivos, snapshots pouco úteis e loops ou ramificações que dificultem compreender os cenários.
- Verifique feature flags nos pontos corretos e os comportamentos habilitado e desabilitado; avalie impacto e compatibilidade para usuários existentes.
- Avalie nomes, duplicação e conteúdo de eventos de analytics, sem envio de dados sensíveis. Verifique captura e contexto de erros no cliente, monitoramento e mensagens relevantes no console.
- Verifique o impacto em build, documentação e catálogo de componentes quando aplicável, incluindo exemplos dos principais estados e comportamentos responsivos.
- Identifique débitos técnicos introduzidos e avalie se estão explícitos e justificados. Destaque para revisores experientes, conforme as práticas do projeto, mudanças relevantes em componentes compartilhados, contratos de API, dependências, acessibilidade, segurança ou caminhos críticos de desempenho.
