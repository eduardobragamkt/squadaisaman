# Dev Squad

> Squad de desenvolvimento de software full-stack. Cobre o ciclo completo: planejamento, arquitetura, desenvolvimento, QA, DevOps e orquestração de sprints.

**Versão:** 1.0.0 | **Origem:** aiox-core framework | **Total:** 12 agentes, 203 tasks, 14 workflows

## Quick Start

```
@dev-squad:aiox-master       # Orquestrador geral
@dev-squad:sm                # Scrum Master — gera histórias detalhadas
@dev-squad:dev               # Desenvolvedor full-stack
@dev-squad:qa                # QA e validação
*greenfield-fullstack        # Novo projeto do zero
*development-cycle           # Ciclo completo de uma story
```

## Agentes (12)

| Tier | Agente | Foco |
|------|--------|------|
| 0 | **aiox-master** | Orquestração geral, roteamento |
| 1 | **analyst** | Análise de negócio, pesquisa, brainstorming |
| 1 | **architect** | Arquitetura técnica, ADRs |
| 1 | **data-engineer** | Banco de dados, migrations, modelagem |
| 1 | **dev** | Desenvolvimento full-stack |
| 1 | **devops** | CI/CD, pipelines, infraestrutura |
| 1 | **pm** | Gestão de produto, roadmap |
| 1 | **po** | Product Owner, backlog |
| 1 | **qa** | Testes, quality gates |
| 1 | **sm** | Scrum Master, histórias detalhadas |
| 1 | **ux-design-expert** | UX/UI, design systems |
| 2 | **squad-creator** | Criação de novos squads |

## Workflows (14)

| Workflow | Trigger | Descrição |
|----------|---------|-----------|
| greenfield-fullstack | `*greenfield-fullstack` | Projeto novo fullstack do zero |
| greenfield-service | `*greenfield-service` | Novo microserviço do zero |
| greenfield-ui | `*greenfield-ui` | Nova interface do zero |
| brownfield-fullstack | `*brownfield-fullstack` | Evolução de projeto existente |
| brownfield-service | `*brownfield-service` | Evolução de serviço existente |
| brownfield-ui | `*brownfield-ui` | Evolução de UI existente |
| development-cycle | `*development-cycle` | Ciclo completo por story |
| story-development-cycle | `*story-cycle` | Ciclo focado em uma story |
| qa-loop | `*qa-loop` | Loop de QA |
| spec-pipeline | `*spec-pipeline` | Pipeline de especificação |
| epic-orchestration | `*epic` | Orquestração de épico |
| brownfield-discovery | `*discovery` | Discovery de projeto existente |
| auto-worktree | `*auto-worktree` | Gestão de git worktrees |
| design-system-build-quality | `*design-quality` | Build e qualidade de design system |

## Tasks (203)

Cobertura completa do ciclo de desenvolvimento:
- Criação e gestão de stories (`create-next-story`, `create-doc`, `brownfield-create-story`)
- Build e implementação (`build`, `build-component`, `build-autonomous`)
- QA e validação (`apply-qa-fixes`, `create-suite`, `analyze-cross-artifact`)
- DevOps (`ci-cd-configuration`, `create-worktree`, `cleanup-worktrees`)
- Banco de dados (`db-bootstrap`, `db-domain-modeling`, `db-apply-migration`)
- Arquitetura (`analyze-brownfield`, `analyze-framework`, `audit-codebase`)

---
*Dev Squad v1.0.0 — Integrado do aiox-core para a estrutura xquads*
