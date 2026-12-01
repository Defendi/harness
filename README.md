# Application Development Harness — Padrão de Engenharia Defendi

Repositório de especificação canônica, catálogo completo de perfis, templates reutilizáveis e ferramentas de governança para criação e manutenção do **Application Development Harness** nos projetos do ecossistema **Defendi**.

---

## 📌 Visão Geral

Coding agents frequentemente operam com instruções dispersas, gerando perda de contexto entre sessões, alucinações de requisitos, falta de rastreabilidade com tarefas de negócio (Jira) e ausência de critérios determinísticos de qualidade.

O **Application Development Harness** resolve esses problemas instituindo uma camada de engenharia persistente, auditável e padronizada. Ele transforma o desenvolvimento assistido por IA em um processo estruturado, guiado por especificações e com quality gates executáveis, garantindo que o ciclo de software seja executado com rigor profissional de ponta a ponta.

Este repositório atua como a **fonte da verdade (Single Source of Truth)** para a criação, manutenção e evolução dos harnesses em todos os projetos da organização.

---

## 📂 Estrutura e Catálogo do Repositório

O repositório disponibiliza uma suíte completa de artefatos de referência e ferramental de automação:

```text
.
├── Padrão Engenharia Harness.md    # Especificação formal de engenharia (SPEC-HARNESS-001 v2.0)
├── prompt.md                       # Master Prompt otimizado do Harness Engineer
├── README.md                       # Este guia de apresentação e governança
│
├── config/                         # Modelos canônicos de configuração
│   └── harness.yaml                # Template padrão com quality gates e integrações
│
├── templates/                      # Templates padronizados de artefatos de engenharia
│   ├── AGENTS.operational.md       # Template de .agents/AGENTS.md operacional
│   ├── specification.md            # Modelo de especificação técnica e funcional
│   ├── architecture.md             # Modelo de documento de arquitetura
│   ├── adr.md                      # Modelo de Architecture Decision Record
│   ├── implementation-plan.md      # Modelo de plano de implementação passo a passo
│   ├── test-plan.md                # Modelo de matriz e relatório de testes
│   ├── review.md                   # Modelo de relatório de code review
│   ├── release-notes.md            # Modelo de changelog e notas de versão
│   ├── layperson-summary-comment.md # Modelo de resumo executivo para humanos leigos em cards concluídos
│   └── handoff.yaml                # Manifesto estruturado de transição entre agentes
│
├── rules/                          # Catálogo oficial de regras modulares (.agents/rules/)
│   ├── jira-card-lifecycle.md      # Ciclo de vida estrito e movimentação automática de cards Jira
│   ├── architecture.md             # Princípios arquiteturais e isolamento de segredos
│   ├── coding-standards.md         # Padrões de código, tipagem defensiva e linting
│   ├── testing.md                  # Tríade hermética de testes e isolamento de mocks
│   ├── security.md                 # Zero Trust, sanitização e isolamento de credenciais
│   ├── documentation.md            # Sincronização contínua de documentação técnica
│   ├── jira.md                     # Governança, rastreabilidade e taxonomia Jira
│   └── git.md                      # Padrões de branches, Conventional Commits e segurança
│
├── skills/                         # Catálogo oficial de habilidades modulares (.agents/skills/)
│   ├── requirements-analysis/      # Extração e validação de requisitos
│   ├── specification/              # Formalização de especificações funcionais
│   ├── architecture-design/        # Modelagem de sistemas e redação de ADRs
│   ├── implementation/             # Implementação orientada a testes (TDD)
│   ├── testing/                    # Execução da tríade hermética de testes
│   ├── code-review/                # Inspeção estática de código e apontamentos
│   ├── security-review/            # Auditoria de injeção e isolamento de credenciais
│   ├── jira-management/            # Transições e comentários pontuais no Jira
│   └── documentation/              # Manutenção de documentação sincronizada
│
├── workflows/                      # Workflows de ciclo de vida (.agents/workflows/)
│   ├── bootstrap.md                # Inicialização e setup do harness
│   ├── discovery.md                # Exploração do espaço do problema
│   ├── specification.md            # Formalização de requisitos
│   ├── architecture.md             # Desenho de módulos e ADRs
│   ├── planning.md                 # Planejamento atômico e transição para "A Fazer"
│   ├── implementation.md           # Desenvolvimento em feature branch
│   ├── review.md                   # Code Review estático e auditoria
│   ├── testing.md                  # Testes herméticos e validação QA
│   ├── documentation.md            # Sincronização de documentação
│   ├── release.md                  # Empacotamento, versionamento e tags
│   ├── full-cycle.md               # Ciclo contínuo de ponta a ponta
│   ├── quality-gates.md            # Execução de gates vinculados a comandos
│   └── harness-upgrade.md          # Procedimento seguro de atualização do harness
│
├── agents/                         # Catálogo de subagentes especializados (.agents/agents/)
│   ├── planner/AGENT.md            # Papel de Planejador (Descoberta, Quebra de Épicos e Tarefas)
│   ├── po/AGENT.md                 # Papel de Product Owner (PRDs e Brainstorming)
│   ├── architect/AGENT.md          # Papel de Arquitetura, TRD, OpenSPEC e ADRs
│   ├── developer/AGENT.md          # Papel de Desenvolvimento e Testes Unitários
│   ├── tester/AGENT.md             # Papel de QA e Testes Herméticos
│   ├── reviewer/AGENT.md           # Papel de Code Review
│   ├── security/AGENT.md           # Papel de Segurança e Isolamento
│   ├── documentation/AGENT.md      # Papel de Integridade Documental
│   └── release/AGENT.md            # Papel de Versionamento e Entrega
│
├── adapters/                       # Adaptadores de Coding Agents (.agents/adapters/)
│   ├── claude/ADAPTER.md           # Adapter Claude Code
│   ├── gemini/ADAPTER.md           # Adapter Gemini / Antigravity
│   └── opencode/ADAPTER.md         # Adapter OpenCode
│
├── languages/                      # Catálogo oficial de Language Profiles
│   ├── python/                     # Python 3.12+, FastMCP, pip/uv, ruff, mypy, pytest
│   │   ├── PROFILE.md
│   │   ├── rules.md
│   │   ├── toolchain.md
│   │   └── language.yaml
│   ├── typescript/                 # pnpm, vitest, biome, tsc
│   │   ├── language.yaml
│   │   └── rules.md
│   └── go/                         # go test, golangci-lint, govulncheck
│       ├── language.yaml
│       └── rules.md
│
└── scripts/                        # Ferramental de automação e engenharia
    ├── harness-probe.py            # [NOVO] Sonda autônoma de ambiente e ferramentas
    ├── harness-init.py             # [NOVO] Motor de scaffolding em lote instantâneo
    ├── jira-setup.py               # [NOVO] Provisionador idempotente de projetos/workflows Jira
    └── harness-doctor.py           # [ATUALIZADO] Auditor de conformidade com 28 checagens
```

---

---

## 🤖 Como Operar: O Modelo de Agente Autônomo

O Application Development Harness foi projetado para que o desenvolvedor humano **não precise digitar comandos no terminal**. 

O **AI Coding Agent** (como o **Antigravity 2.0**, Claude Code ou Cursor) assume o papel de **Harness Engineer** e executa todas as ações operacionais através de suas ferramentas de sistema (`run_command`, `write_to_file`, etc.).

### Como Acionar o Agente:

1. Abra o chat com o seu AI Agent (ex: Antigravity 2.0);
2. Forneça as instruções do [**`prompt.md`**](./prompt.md) (Master Prompt);
3. Informe a sua intenção em linguagem natural:
   - *Exemplo Greenfield:* "Crie um novo projeto chamado McpSentinel para prover acesso seguro a ferramentas de infraestrutura."
   - *Exemplo Brownfield:* "Injete a governança do harness neste repositório existente sem alterar meu código."

O agente assume a condução completa de ponta a ponta.

---

## 🚀 Ciclos de Execução Autônoma pelo Agente

### 🟢 Cenário 1: Projetos Novos (Greenfield)

Quando você quer criar um novo projeto a partir de uma ideia ou pasta vazia:

* **O papel do Usuário:** Conversa no chat, responde às perguntas essenciais da entrevista e aprova as decisões de arquitetura e stack.
* **O que o Agente executa:**
  1. **Project Bootstrap Interview (Obrigatório):** O agente faz as 5 perguntas de alinhamento (descrição e objetivo, linguagem de programação sem assumir nada, pasta de destino, perfil do Jira e perfil do GitHub) e conduz o questionamento adaptativo para a stack escolhida ("Ask only what is necessary").
  2. **Sonda de Ambiente:** O agente roda `python3 scripts/harness-probe.py --json` para descobrir interpretadores e ferramentas locais disponíveis.
  3. **Provisionamento no GitHub:** O agente verifica a autenticação do `gh` e cria o repositório remoto privado via `gh repo create`.
  4. **Provisionamento no Jira Cloud:** O agente executa `python3 scripts/jira-setup.py` para criar o projeto e o workflow com os 8 status canônicos.
  5. **Geração do Harness:** O agente executa `python3 scripts/harness-init.py` e gera a árvore completa (`.agents/`, `docs/`, `AGENTS.md`, adapters, etc.) adaptada à stack em menos de 1 segundo.
  6. **Auditoria com Doctor:** O agente roda `python3 scripts/harness-doctor.py` e valida as checagens com sucesso.
  7. **Ambiente e Testes:** O agente inicializa o ambiente da linguagem, instala dependências e executa os testes iniciais.
  8. **Commit & Push Inicial:** O agente realiza o commit semântico e faz o push para a branch `main` no GitHub.
  9. **Entrega Pronta:** O agente reporta os links do Jira e GitHub e deixa o projeto pronto para a esteira de features.

---

### 🟡 Cenário 2: Projetos Já Existentes (Brownfield / Retrofit)

Quando você já possui um repositório com código de negócio, testes e histórico no Git, e deseja adotar o padrão Harness:

* **O papel do Usuário:** Fornece o caminho do repositório e pede a adoção do harness.
* **O que o Agente executa autonomamente (via ferramentas):**
  1. **Inspeção de Código Legado:** O agente examina a estrutura existente para identificar linguagem, framework e dependências.
  2. **Garantia de Preservação Absoluta:** O agente assegura que nenhum arquivo existente (`src/`, `tests/`, `package.json`, `pyproject.toml`, etc.) seja apagado ou alterado.
  3. **Injeção do Harness:** O agente roda `harness-init.py --target-dir <projeto>`, que injeta a governança (`.agents/`, `docs/`, `AGENTS.md`, adapters e atualiza o `.gitignore` de forma não-destrutiva).
  4. **Sincronização com o Jira:** O agente roda `jira-setup.py` para sincronizar os 8 status canônicos no Jira Cloud.
  5. **Auditoria de Conformidade:** O agente valida a integridade com `harness-doctor.py`.
  6. **Commit de Adoção & Push:** O agente comita as adições com `chore(harness): adopt application development harness v2.0` e envia ao GitHub.
  7. **Entrega Pronta:** O repositório passa a operar com o ciclo de vida governado sem nenhuma quebra no código de negócio pré-existente.

---

## 🛠️ Toolkit Interno do Agente (`scripts/`)

Os scripts sob `scripts/` formam o **motor de execução autônoma** utilizado pelo Agente para realizar o trabalho pesado em frações de segundo. Eles também podem ser invocados manualmente por engenheiros ou pipelines de CI/CD:

| Utilitário | Finalidade | Como o Agente Executa |
|:---|:---|:---|
| **`harness-probe.py`** | Sonda de interpretadores, `gh auth` e Jira tokens. | `python3 scripts/harness-probe.py --json` |
| **`harness-init.py`** | Scaffolding em lote instantâneo (< 1s, não-destrutivo). | `python3 scripts/harness-init.py --target-dir <dir> ...` |
| **`jira-setup.py`** | Provisionador idempotente de projetos e workflows Jira. | `python3 scripts/jira-setup.py --domain <dom> --key <key> ...` |
| **`harness-doctor.py`** | Auditor de conformidade com 28 checagens estritas. | `python3 scripts/harness-doctor.py <dir>` |

---

## 🏛️ Princípios Arquiteturais Centrais

1. **Separação entre Contrato e Implementação:**
   - O contrato operacional público reside no arquivo raiz `AGENTS.md`.
   - A infraestrutura interna (regras, skills, workflows, templates, agents) reside sob `.agents/`.
2. **Language Agnostic (Agnóstico a Linguagem):**
   - O core do harness não assume tecnologias. Cada projeto conecta seu perfil a partir do catálogo `languages/` ou o define adaptativamente.
3. **Agent & Platform Agnostic:**
   - Neutralidade absoluta de provedores. Adaptadores como `CLAUDE.md` e `GEMINI.md` apenas traduzem a descoberta e apontam para `AGENTS.md`.
   - Compatível com qualquer perfil e organização do GitHub e qualquer espaço do Jira Cloud.
4. **Gate Estrito de Papéis (1 Etapa = 1 Agente Especializado):**
   - O agente principal atua **exclusivamente como orquestrador** e despachante. Não inspeciona código para programar diretamente.
   - Cada etapa do ciclo de vida é operada por um subagente com escopo restrito, entradas claras, critérios de qualidade rígidos e artefatos formais versionados.

---

## 👥 Especialização dos Agentes (Papéis e Responsabilidades)

Cada agente possui isolamento de atribuições para garantir que nenhuma etapa seja negligenciada ou acumulada:

### 1. `po` (Product Owner)
* **Propósito:** Empatia com o usuário, entendimento das dores de negócio e formalização de requisitos funcionais.
* **O que faz:**
  * Conduz descoberta e ideação com stakeholders usando a skill `brainstorming`.
  * Define personas, regras de negócio, jornadas de usuário e critérios de aceitação sob a perspectiva de valor.
  * Elabora e versiona o Product Requirements Document em `docs/prds/PRD-NNN-<slug>.md`.
* **Entradas:** Ideia bruta do usuário, cards no Jira (`Backlog`), contexto de mercado.
* **Artefatos Produzidos:** `docs/prds/PRD-NNN-<slug>.md` (com status `pronto`).
* **Restrições:** Não define arquitetura de baixo nível, schemas de banco de dados nem edita código.

### 2. `architect` (Arquiteto de Soluções)
* **Propósito:** Desenho estrutural do sistema, decisões técnicas de alto nível e requisitos não-funcionais (NFRs).
* **O que faz:**
  * Avalia o PRD aprovado e atualiza as diretrizes arquiteturais em `docs/trd.md` (Technical Requirements Document).
  * Modela limites de módulos, contratos de interfaces e fluxo de dados.
  * Redige Architectural Decision Records (ADRs) em `docs/decisions/` justificando trade-offs.
  * Estabelece guardrails de isolamento de credenciais e segurança Zero Trust.
* **Entradas:** PRD aprovado em `docs/prds/`, baseline do `docs/trd.md`.
* **Artefatos Produzidos:** `docs/trd.md`, `docs/decisions/ADR-NNN-<title>.md`, diagramas em `docs/architecture/`.
* **Restrições:** Não implementa código de produção nem altera o escopo de negócio do PRD.

### 3. `planner` (Planejador e Analista de Requisitos)
* **Propósito:** Decomposição técnica, quebra atômica de tarefas e formalização de especificações executáveis.
* **O que faz:**
  * Traduz o PRD e o TRD aprovados em especificações formais executáveis na metodologia **OpenSPEC** (`docs/specs/`).
  * Decompõe a funcionalidade em histórias, épicos e tasks atômicas no Jira.
  * Define critérios de aceitação rigorosos no formato *Given-When-Then* e diretrizes de testes unitários.
* **Entradas:** PRD (`docs/prds/`) e TRD (`docs/trd.md`) devidamente aprovados.
* **Artefatos Produzidos:** `docs/specs/<jira>-<slug>.md` (OpenSPEC), tasks e subtarefas detalhadas no Jira.
* **Restrições:** Não escreve código-fonte; foca exclusivamente em viabilizar a execução precisa pelo desenvolvedor.

### 4. `developer` (Desenvolvedor de Software)
* **Propósito:** Transformação de especificações executáveis em código-fonte testado, limpo e manutenível via ciclo TDD mandatório.
* **O que faz:**
  * Valida contratos prévios (interfaces, classes, assinaturas e schemas) no plano de implementação antes de qualquer escrita de código ou teste.
  * Cria a branch de feature associada à issue (`feat/MCPS-123-...`).
  * Executa o ciclo TDD mandatório: escreve testes unitários herméticos em `tests/unit/` (RED) cobrindo caminhos felizes, bordas e erros; implementa o código mínimo em `src/` (GREEN); refatora com tipagem estrita e linter (REFACTOR).
  * Implementa testes de integração para adaptadores em `tests/integration/` usando fixtures herméticas.
  * Executa linters, formatadores e suíte de testes locais antes de submeter para revisão.
* **Entradas:** OpenSPEC (`docs/specs/`), arquitetura, plano de implementação com contratos prévios e critérios de aceite no Jira.
* **Artefatos Produzidos:** Testes unitários prévios em `tests/unit/`, código-fonte em `src/`, testes de integração em `tests/integration/`, diff de implementação.
* **Restrições:** Não inventa contratos não especificados previamente, não escreve código de produção antes dos testes unitários correspondentes (TDD obrigatório), não faz commit na branch principal (`main`) e não aprova o próprio review.

### 5. `reviewer` (Revisor de Código)
* **Propósito:** Inspeção estática rigorosa de código, conformidade arquitetural e aderência aos padrões de engenharia.
* **O que faz:**
  * Analisa o git diff linha por linha em relação aos padrões de clean code (`coding-standards.md`).
  * Valida se a implementação cumpre integralmente os critérios da especificação OpenSPEC.
  * Verifica integridade de testes unitários e ausência de code smells.
  * Se houver problemas: emite comentários pontuais no Jira e devolve para `Em Desenvolvimento`.
* **Entradas:** Git diff da branch de trabalho contra a `main`, `docs/specs/`.
* **Artefatos Produzidos:** `docs/execution/<jira>-review.md`, comentários pontuais no Jira.
* **Restrições:** Não edita o código diretamente para corrigir os erros encontrados.

### 6. `security` (Auditor de Segurança)
* **Propósito:** Verificação de postura defensiva, prevenção de vulnerabilidades e compliance com Zero Trust.
* **O que faz:**
  * Audita o fluxo e ciclo de vida de credenciais (zero tokens em git, logs ou memória de LLMs).
  * Inspeciona riscos de injeção (command injection, path traversal, desserialização insegura).
  * Analisa dependências e bibliotecas de terceiros contra vulnerabilidades conhecidas (CVEs).
  * Valida se as permissões de ferramentas MCP seguem o princípio de menor privilégio (*Least Privilege*).
* **Entradas:** Código aprovado no Code Review, arquivos de dependências (`pyproject.toml`, `package.json`).
* **Artefatos Produzidos:** `docs/execution/<jira>-security.md`, comentários pontuais de segurança no Jira.
* **Restrições:** Não relaxa parâmetros de segurança ou validação por conveniência de entrega.

### 7. `tester` (QA & Testes Herméticos)
* **Propósito:** Validação independente de qualidade funcional e operacional como segunda linha de defesa; auditoria dos testes do desenvolvedor e prevenção de regressão.
* **O que faz:**
  * Realiza auditoria independente dos testes unitários e de integração desenvolvidos no ciclo TDD, assegurando que não existam asserções vazias ou testes tautológicos.
  * Elabora e executa cenários complementares de testes para validar comportamento sob condições adversas, timeouts, edge cases, injeção de dados inválidos e regressão.
  * Executa a tríade hermética completa definida para a linguagem (linting, checagem estática de tipos e suíte de testes) e audita o threshold de cobertura mínima ($\ge 80\%$).
* **Entradas:** Branch de trabalho com testes unitários e de integração verdes e revisada pelo reviewer.
* **Artefatos Produzidos:** `docs/execution/<jira>-test-report.md`, aprovação ou reprovação formal do Quality Gate.
* **Restrições:** Não confia cegamente apenas nos testes escritos pelo desenvolvedor, não ignora nem desativa testes quebrados para forçar builds verdes e não flexibiliza quality gates.

### 8. `documentation` (Documentador Técnico)
* **Propósito:** Manter a consistência absoluta e contínua entre o código em produção e a documentação técnica.
* **O que faz:**
  * Identifica todas as interfaces, rotas, variáveis de ambiente e configurações alteradas.
  * Sincroniza diagramas de arquitetura, guias operacionais, contratos de API (OpenAPI/Swagger) e `README.md`.
  * Valida integridade de links internos, blocos de código e sintaxe de diagramas mermaid.
* **Entradas:** Código validado nos testes, especificações e contratos funcionais.
* **Artefatos Produzidos:** Arquivos em `docs/` e `README.md` sincronizados, relatório de auditoria documental.
* **Restrições:** Não altera requisitos funcionais ou comportamentos de arquitetura de forma autônoma.

### 9. `release` (Engenheiro de Release)
* **Propósito:** Empacotamento de entregáveis, execução do ciclo de entrega, conformidade com versionamento semântico e fechamento de ciclo.
* **O que faz:**
  * Conduz o **Ciclo de Entrega** (Build, Deploy, Anotação da execução e Fechamento integral).
  * Ancara o Build, Deploy e Anotações no **card mais superior na hierarquia** (História > Épico > Tarefa).
  * Verifica se todos os gates anteriores (Review, Segurança, Testes, Documentação) foram satisfeitos.
  * Valida a operacionalidade 100% em runtime ativo real antes do fechamento.
  * Compila histórico de commits e issues do Jira para gerar o changelog e release notes.
  * Realiza merge seguro da branch na `main`, cria a tag de versão SemVer (`git tag -a vX.Y.Z`) e publica os pacotes.
  * Gera e publica o **Resumo para Humanos Leigos** no Jira para cada card finalizado (conforme `layperson-summary-comment.md`).
  * Executa o fechamento em cascata: **nenhum card da árvore permanece aberto após a conclusão**.
* **Entradas:** Branch aprovada em todos os gates, issues concluídas no Jira.
* **Artefatos Produzidos:** `docs/execution/release-vX.Y.Z.md`, tag git SemVer, artefatos distribuíveis.
* **Restrições:** Não libera código com testes pendentes nem realiza push forçado (`force push`).
5. **Upstream Engineering & Metodologia OpenSPEC:**
   - Brainstorming obrigatório antes de qualquer ação técnica.
   - O documento executável OpenSPEC **somente pode ser criado após PRD e TRD estarem escritos e aprovados**.
6. **Estado Persistente (Persistent State):**
   - Todo conhecimento, decisão arquitetural (ADR), PRD e plano de teste reside em arquivos versionados em `docs/`.
7. **Quality Gates Executáveis:**
   - A transição de status exige o sucesso determinístico (exit code `0`) da suíte de validação hermética (linter, tipagem e testes) mapeada na stack do projeto.

---

## 🔁 Ciclo de Vida da Engenharia (Full Cycle)

O modelo adota a governança estrita de **1 Etapa = 1 Status no Jira = 1 Agente Responsável**, eliminando gargalos ocultos e proporcionando rastreabilidade total:

```mermaid
flowchart TD
    Backlog["1. Backlog\n(Triagem / Humano)"] --> Refinamento["2. Em Refinamento\n(PO Agent)"]
    Refinamento --> Arquitetura["3. Em Arquitetura\n(Architect Agent)"]
    Arquitetura --> Planejamento["4. Em Planejamento\n(Planner Agent)"]
    Planejamento --> AFazer["5. A Fazer\n(Fila de Execução)"]
    AFazer --> Desenvolvimento["6. Em Desenvolvimento\n(Developer Agent)"]
    Desenvolvimento --> Review["7. Em Review\n(Reviewer Agent)"]
    
    Review -->|Com Apontamentos| Desenvolvimento
    Review -->|Aprovado 100%| Seguranca["8. Em Segurança\n(Security Agent)"]
    
    Seguranca -->|Vulnerabilidades| Desenvolvimento
    Seguranca -->|Aprovado 100%| Testando["9. Em Testes\n(Tester Agent / QA)"]
    
    Testando -->|Falha em Testes / Bugs| Desenvolvimento
    Testando -->|100% Verde| Documentacao["10. Em Documentação\n(Documentation Agent)"]
    
    Documentacao --> ProntoRelease["11. Pronto para Release\n(Release Agent)"]
    ProntoRelease --> Concluido["12. Concluído\n(Release Fechada)"]
```

---

## 📋 Mapeamento de Status do Jira e Agentes Responsáveis

| Etapa | Status Canônico no Jira | Agente Responsável | Artefato de Entrada | Trabalho Realizado | Critério de Saída (DoD da Etapa) |
|:---:|:---|:---|:---|:---|:---|
| **1** | **Backlog** | *Humano / Triage* | Demanda ou Ideia Bruta | Triagem inicial e priorização da issue | Card aceito para especificação formal |
| **2** | **Em Refinamento** | `po` | Card Bruto | Brainstorming com stakeholder + Regras de negócio | PRD aprovado em `docs/prds/PRD-NNN.md` |
| **3** | **Em Arquitetura** | `architect` | PRD aprovado | Modelagem de dados, limites de sistema e ADRs | TRD atualizado em `docs/trd.md` + ADRs |
| **4** | **Em Planejamento** | `planner` | PRD + TRD | Quebra técnica detalhada e cenários executáveis | OpenSPEC em `docs/specs/` + Tasks no Jira |
| **5** | **A Fazer** | *(Fila de Espera)* | OpenSPEC validado | Aguardando capacidade de desenvolvimento | Alocação do card para o desenvolvedor |
| **6** | **Em Desenvolvimento** | `developer` | OpenSPEC | Implementação técnica + testes unitários | Build passando e testes unitários 100% |
| **7** | **Em Review** | `reviewer` | PR / Git Diff | Revisão de padrões, clean code e arquitetura | Aprovação do Review Gate sem ressalvas |
| **8** | **Em Segurança** | `security` | Código em Review | Auditoria SAST, segredos e dependências | Aprovação do Security Gate sem vulnerabilidades |
| **9** | **Em Testes** | `tester` | Branch com build | Suíte hermética completa, lint, tipos e testes | 100% testes verdes (Testing Gate) |
| **10** | **Em Documentação** | `documentation` | Código validado | Atualização de docs, README e referências | Docs sincronizados com a codebase real |
| **11** | **Pronto para Release** | `release` | Docs sincronizados | Versionamento SemVer, tags e release notes | Tag criada e release notes publicadas |
| **12** | **Concluído** | *Sistema / Release* | Release finalizada | Encerramento do ciclo de vida | Card fechado |

### Regras Operacionais de Movimentação no Jira:
- **Ciclo de Entrega (Build, Deploy, Anotação e Fechamento Integral):** O ciclo de entrega compõe-se de **Build** (História, Épico ou Tarefa), **Deploy** (História, Épico ou Tarefa) e **Anotação da Execução e Fechamento dos Cards**.
- **Dependência do Card Superior:** O Build, Deploy e Anotações dependem do **card mais superior na ordem hierárquica** (História > Épico > Tarefa).
- **Nenhum Card Aberto Após a Conclusão:** Ao concluir a entrega, todos os cards da árvore hierárquica (Tarefas filhas, Épicos e História pai) devem ser fechados em `Concluído`. Nenhum card permanece aberto.
- **Resolução Dinâmica:** Os IDs de transição e status são resolvidos em tempo de execução via API do Jira (`getTransitionsForJiraIssue`).
- **Retorno Direto por Reprovação:** Se houver apontamentos impeditivos em **Review**, **Segurança** ou **Testes**, o card retorna **diretamente para `Em Desenvolvimento`** com comentários técnicos individuais (arquivo, linha, causa e sugestão), sem reabrir desnecessariamente o fluxo de planejamento.
- **Sugestões Não Bloqueantes:** Ideias e melhorias que não impedem a entrega atual não travam o card; o agente cria automaticamente novos cards em **`Backlog`** referenciando a issue de origem.

