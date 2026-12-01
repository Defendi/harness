# Workflow de Planejamento

## Gatilho
- **Melhorias/Features:** Aprovação do OpenSPEC e do design de arquitetura para um card do Jira no `Backlog`.
- **Bugs/Correções Válidos:** Validação positiva no Discovery (`discovery.md`) e aprovação da abordagem *Bounded* via `/brainstorming` (dispensando P.O./PRD e Arquiteto/TRD/OpenSPEC).

## Pré-condições
- **Melhorias/Features:** OpenSPEC Gate e Architecture Gate satisfeitos; PRD, TRD e OpenSPEC aprovados e commitados.
- **Bugs/Correções Válidos:** Bug confirmado como procedente no Discovery e desenho *Bounded* da correção aprovado via `/brainstorming`.
- Card pronto para sair do `Backlog`.

## Etapas
1. Decompor a implementação técnica em tarefas pequenas, atômicas e verificáveis:
   - **Melhorias/Features:** derivadas diretamente dos critérios de aceite do OpenSPEC.
   - **Bugs/Correções Válidos:** derivadas da causa raiz verificada, escopo da correção e teste(s) de regressão necessários.
2. Formular `docs/execution/<jira>-plan.md` utilizando `.agents/templates/implementation-plan.md` (plano curto de execução para bugs/correções), definindo **obrigatoriamente** as assinaturas, interfaces, classes e schemas (contratos prévios) para viabilizar o TDD do desenvolvedor sem invenção de contratos.
3. Especificar a estratégia de testes distinguindo testes unitários herméticos (TDD), testes de regressão (obrigatórios em bugs) e testes de integração de adaptadores.
4. Criar plano de testes inicial (`docs/execution/<jira>-test-plan.md`) delineando cenários de teste, configurações de mock e edge cases para a futura validação independente do QA.
5. Transicionar o card do Jira de `Backlog` para `A Fazer` (sinalizando a finalização do planejamento).
6. Adicionar comentário com resumo do planejamento no card do Jira (referenciando PRD, TRD e OpenSPEC para melhorias/features, ou a validação no Discovery e o plano via `/brainstorming` para bugs/correções).

## Artefatos Produzidos
- `docs/execution/<jira>-plan.md`
- `docs/execution/<jira>-test-plan.md`
- Card do Jira transicionado para `A Fazer`

## Quality Gates
- **Planning Gate**: tarefas são atômicas, dependências mapeadas, cenários de teste do OpenSPEC cobertos.

## Condições de Saída
- Card em `A Fazer`, pronto para ser assumido imediatamente pelo developer agent.
