# Workflow de Discovery & Requisitos

## Gatilho
Nova solicitação de funcionalidade/melhoria (feature), exploração de iniciativa, definição de problema complexo ou triagem de card de correção/bug.

## Pré-condições
- Issue do Jira em `Backlog`.
- Nenhuma ação de código ou implementação pode ser realizada antes deste workflow.

## Etapas

### Fluxo A — Melhoria / Feature (Planejamento Completo Obrigatório)
1. **Brainstorming Obrigatório (Hard-Gate)**:
   - Invocar `.agents/skills/brainstorming/` antes de QUALQUER ação dos agentes.
   - Conduzir diálogo colaborativo para descobrir intenção, persona, limites do problema e restrições.
   - Respeitar os Hard-Gates: estabelecer entendimento compartilhado e obter alinhamento humano antes de prosseguir.
2. **Elaboração do Product Requirements Document (PRD)**:
   - O **Agente Product Owner (P.O.)** executa `.agents/skills/escrever-prd/`.
   - Elaborar `docs/prds/PRD-<number>-<slug>.md` definindo contexto de negócio, user stories (US01, US02...), critérios de aceitação e edge cases.
   - Manter o PRD focado estritamente na intenção de negócio (*o que* e *por que*), deixando a viabilização técnica para o TRD.
3. **Validação e Aprovação do PRD**:
   - Verificar se todos os critérios de aceitação estão claramente declarados sob a perspectiva de produto.
   - Transicionar o status do PRD de `rascunho` para `pronto`.

### Fluxo B — Correção / Bug (Triagem e Validação)
1. **Verificação da Descrição contra o Sistema (Hard-Gate)**:
   - Analisar a descrição do card em `Backlog` comparando com o código-fonte, configurações e comportamento real do sistema para confirmar se o bug/correção é procedente e está correto.
2. **Caso Negativo (Bug Inválido / Incorreto)**:
   - Recusar o card imediatamente.
   - Registrar comentário detalhado no card do Jira explicando **o porquê da recusa** (com evidências técnicas verificadas).
   - Transicionar o card para o status de encerramento/cancelamento disponível no board (`Cancelado`, `Recusado` ou `Concluído` com resolução de recusa, consultado via `getTransitionsForJiraIssue`).
3. **Caso Positivo (Bug Procedente)**:
   - **Dispensar P.O. (PRD) e Arquiteto (TRD/OpenSPEC/ADRs)**.
   - Executar `.agents/skills/brainstorming/` (caminho *Bounded*) para alinhar causa raiz, abordagem de correção e testes de regressão, seguindo diretamente para `planning.md` (`docs/execution/<jira>-plan.md`).

## Artefatos Produzidos
- **Melhorias/Features:** `docs/prds/PRD-<number>-<slug>.md` (elaborado pelo agente P.O.).
- **Bugs/Correções Válidos:** Desenho curto *Bounded* aprovado via `/brainstorming` (encaminhado para `planning.md`).
- **Bugs/Correções Inválidos:** Comentário de recusa no card do Jira + transição para status de cancelamento/encerramento.

## Quality Gates
- **Brainstorming Gate**: Intenção do usuário, restrições e critérios de sucesso acordados mutuamente.
- **PRD Gate** *(Apenas Melhorias/Features)*: Regras de negócio completas, IDs de US estáveis, critérios de aceitação de produto testáveis.
- **Bug Validation Gate** *(Apenas Correções/Bugs)*: Descrição validada contra o comportamento real do sistema; cards inválidos recusados com justificativa documentada.

## Condições de Saída
- **Melhorias/Features:** PRD aprovado em `docs/prds/` pronto para ser repassado ao Arquiteto para a elaboração do TRD e do OpenSPEC.
- **Bugs/Correções Válidos:** Causa raiz confirmada e desenho *Bounded* pronto para plano curto de execução (`docs/execution/<jira>-plan.md`) sem P.O. nem Arquiteto.
- **Bugs/Correções Inválidos:** Card recusado com comentário explicativo e encerrado/cancelado no Jira.
