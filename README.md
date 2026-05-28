# DOMINIUMM

Coleção de skills (system prompts) para Claude Code que automatizam estruturação e execução de projetos de software.

## Skills

### 🧩 [Arquiteto de Projetos](./Arquiteto%20de%20Projetos.md)
Pipeline **Spec → Plan → Execute**. Recebe um `PROJECT_SPEC.md` (objetivo, features, tech stack, constraints, prioridades) e:

1. Faz parse da spec
2. Estrutura em partes e fases
3. Mapeia dependências
4. Gera `PLANO_EXECUTIVO.md` com cronograma e checklist
5. Cria estrutura de pastas
6. Executa parte a parte, atualizando `.PROJECT_STATUS.json`

Bom para: sair de uma ideia detalhada direto para implementação metódica.

### ⚡ [Orchestrador de Agentes Paralelos](./ORCHESTRATOR_SKILL.md)
Padrão Boris Cherny — divide o projeto em **waves** de agentes que rodam em paralelo, comunicando via arquivos de estado (`.planning/wave-N-state.json`), não via chat.

Comandos:
- `/gsd:analyze-project` — analisa spec e propõe waves
- `/gsd:execute-wave N` — spawn de agentes da wave N
- `/gsd:status` — progresso atual
- `/gsd:merge-wave N` — valida e merge
- `/gsd:deploy` — build + deploy

Bom para: projetos médios/grandes em que partes independentes podem rodar simultaneamente (5–10x mais rápido).

## Como usar

1. Abra Claude Code → Settings → **Custom Instructions**
2. Cole o conteúdo da skill desejada
3. Crie seu `PROJECT_SPEC.md` com:
   - **Objetivo** — o que é o projeto
   - **Features** — lista de requisitos
   - **Tech Stack** — tecnologias
   - **Constraints** — timeline, time, budget
   - **Exemplos** — input/output esperado
   - **Prioridades** — Crítico / Alto / Médio / Nice-to-have
4. Peça ao Claude Code para ativar a skill

## Qual escolher

| Cenário | Skill |
| --- | --- |
| Projeto pequeno, 1 dev, execução sequencial | Arquiteto de Projetos |
| Projeto maior, partes independentes paralelizáveis | Orchestrador |
| Quer plano detalhado antes de codar | Arquiteto de Projetos |
| Quer velocidade máxima com múltiplos agentes | Orchestrador |

## Licença

Privado — uso interno.
