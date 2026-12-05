# FrameOn Skills

**Skills abertas que transformam Claude, ChatGPT, Grok, Cursor ou qualquer agente de IA num gerente de projetos com memória.**

19 skills para três tipos de pessoa: **quem só quer** organizar as próprias tarefas e projetos, **gerentes de projeto** que precisam de status, risco e planejamento com evidência, e **desenvolvedores** que querem que o controle de tarefas se atualize sozinho a partir do trabalho. Juntas elas usam **todas as ferramentas, roteiros e recursos** do servidor MCP do [FrameOn](https://frameonlab.ai/), onde pessoas e agentes de IA dividem as mesmas tarefas, Wiki e memória do projeto.

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

## Comece aqui

| Skill | O que você pede | O que você recebe | Grava? |
|---|---|---|---|
| [`frameon-connect`](skills/frameon-connect/SKILL.md) | "Conecta o FrameOn" | Conta grátis e conector em uns 2 minutos, em qualquer cliente | Não |
| [`frameon-start-session`](skills/frameon-start-session/SKILL.md) | "Que projeto é este? Onde paramos?" | O projeto certo, estrutura e memória, um resumo de cinco linhas | Não |

## Organize suas tarefas e projetos (qualquer pessoa)

| Skill | O que você pede | O que você recebe | Grava? |
|---|---|---|---|
| [`frameon-my-day`](skills/frameon-my-day/SKILL.md) | "O que eu faço hoje?" | Atrasado, vencendo, em andamento e bloqueado, em ordem, com a primeira tarefa | Não |
| [`frameon-brain-dump`](skills/frameon-brain-dump/SKILL.md) | "Organiza essa lista" (cole qualquer coisa) | Tarefas limpas com prioridade, datas e grupos, sem duplicar | Depois do seu ok |
| [`frameon-meeting-to-tasks`](skills/frameon-meeting-to-tasks/SKILL.md) | "Transforma essa ata em tarefas" | Ações com dono e data, decisões na Wiki, atualizações nas tarefas que já existem | Depois do seu ok |
| [`frameon-fix-my-records`](skills/frameon-fix-my-records/SKILL.md) | "O que falta nas minhas tarefas?" | Todo registro incompleto, em todos os projetos, corrigido com você | Depois do seu ok |
| [`frameon-new-client-project`](skills/frameon-new-client-project/SKILL.md) | "Cria um projeto pro cliente Acme" | Cliente e projeto criados sem duplicar, prontos para planejar | Depois do seu ok |

## Toque projetos (gerentes de projeto)

| Skill | O que você pede | O que você recebe | Grava? |
|---|---|---|---|
| [`frameon-project-health`](skills/frameon-project-health/SKILL.md) | "Como está o projeto do site?" | Onde está, riscos **com evidência**, os três próximos passos | Não |
| [`frameon-status-report`](skills/frameon-status-report/SKILL.md) | "Relatório da semana passada" | Entregue, em andamento, parado, próximo, com horas por pessoa | Não |
| [`frameon-team-workload`](skills/frameon-team-workload/SKILL.md) | "Quem está sobrecarregado?" | Carga por pessoa, horas planejadas × lançadas, um rebalanceamento que você aprova | Depois do seu ok |
| [`frameon-plan-epic`](skills/frameon-plan-epic/SKILL.md) | "Planeja o lançamento do 1º trimestre" | Um épico com histórias e tarefas, conferido com o que já existe | Depois do seu ok |
| [`frameon-plan-scope`](skills/frameon-plan-scope/SKILL.md) | "Quebra o redesenho do checkout em tarefas" | Divisão sob o pai certo, criada só depois do seu ok | Depois do seu ok |
| [`frameon-record-decision`](skills/frameon-record-decision/SKILL.md) | "Registra que escolhemos Postgres" | Página na Wiki com decisão, alternativas, motivo e quando rever | Depois do seu ok |
| [`frameon-ask-the-wiki`](skills/frameon-ask-the-wiki/SKILL.md) | "Como a gente faz deploy?" | Resposta a partir das páginas do time, citando as páginas | Não |
| [`frameon-project-memory`](skills/frameon-project-memory/SKILL.md) | "O que preciso saber antes de mexer no faturamento?" | Decisões, convenções e armadilhas, e o que está faltando | Depois do seu ok |

## Programe com memória do projeto (desenvolvedores)

| Skill | O que você pede | O que você recebe | Grava? |
|---|---|---|---|
| [`frameon-coding-session`](skills/frameon-coding-session/SKILL.md) | "Começa / fecha minha sessão" | Projeto e tarefa carregados no início; comentário, PR, horas, tokens e decisões registrados no fim | Depois do seu ok |
| [`frameon-log-progress`](skills/frameon-log-progress/SKILL.md) | "Atualiza a tarefa com o que fizemos" | Comentário para o próximo, status real, horas e tokens | Depois do seu ok |
| [`frameon-log-hours`](skills/frameon-log-hours/SKILL.md) | "Lança minhas horas desta sessão" | Apontamentos nas tarefas certas, mais o custo medido de tokens de IA | Depois do seu ok |
| [`frameon-report-pr`](skills/frameon-report-pr/SKILL.md) | "Registra o PR #42" | O PR mergeado na tarefa dele: linhas, testes, arquivos, direto do git | Depois do seu ok |

Toda skill também funciona em **modo lite** sem o FrameOn: ela rascunha a partir do que você cola no chat. Ler e gravar nos seus projetos de verdade precisa do conector do FrameOn, que vem no plano grátis.

## Instalar

### Claude Code (plugin: skills + servidor MCP de uma vez)

```
/plugin marketplace add frameonlab/frameon-skills
/plugin install frameon@frameon
```

Depois rode `/mcp`, escolha **frameon** e **Authenticate**. O navegador abre para você entrar.

### Claude Code (só as skills)

```bash
git clone https://github.com/frameonlab/frameon-skills
cp -r frameon-skills/skills/* ~/.claude/skills/
claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp
```

### Claude, ChatGPT, Grok, Cursor, VS Code e outros agentes

1. Conecte o servidor MCP do FrameOn em `https://api.frameonlab.com/api/v1/mcp`.
   - **Claude** (app e site), **ChatGPT** (planos pagos com modo desenvolvedor), **Cursor** e **VS Code**: passo a passo em [frameonlab.ai/mcp.html](https://frameonlab.ai/mcp.html).
   - **Grok e qualquer outro cliente MCP:** funciona em todo cliente que aceita servidor MCP remoto por HTTP. Se ele entra com OAuth no navegador, basta o endereço; senão, crie um token pessoal no FrameOn e mande o cabeçalho `Authorization: Bearer <token>`. Telas de cada app: [app.frameonlab.com/connect](https://app.frameonlab.com/connect).
   - Teste pedindo: *"liste meus projetos no FrameOn"*.
2. Coloque as pastas de `skills/` onde o seu cliente carrega Agent Skills (`SKILL.md` com `name` e `description`).

Seu cliente não lê skills? O servidor também entrega os próprios roteiros: peça ao assistente para chamar `list_skills` e `get_skill`, ou escolha `start_session`, `plan_epic`, `record_decision` e os outros no menu de prompts.

## Crie sua conta grátis no FrameOn

[**Criar conta grátis →**](https://app.frameonlab.com/signup?utm_source=github&utm_medium=readme&utm_campaign=frameon-skills&utm_content=pt)

- **Free:** US$ 0, sem cartão. 1 pessoa, 1 projeto, 50 tarefas, Wiki, memória do projeto e o conector MCP com todas as ferramentas acima.
- Quando ficar pequeno, os planos pagos somam pessoas, projetos e tarefas e, a partir do Team, os agentes de IA do próprio FrameOn. Preços em dólar: [frameonlab.ai/#planos](https://frameonlab.ai/#planos).

## Cobertura: todas as ferramentas do MCP do FrameOn

Gerada a partir dos arquivos das skills: toda ferramenta, roteiro e recurso é usado por pelo menos uma skill.

| Tipo | Ferramenta, roteiro ou recurso | Skills que usam |
|---|---|---|
| leitura | `list_tasks` | `brain-dump`, `coding-session`, `connect`, `log-hours`, `log-progress`, `meeting-to-tasks`, `my-day`, `plan-scope`, `project-health`, `project-memory`, `start-session`, `status-report`, `team-workload` |
| leitura | `get_task` | `coding-session`, `log-progress`, `my-day` |
| leitura | `get_task_stats` | `project-health`, `status-report` |
| leitura | `get_project_team` | `brain-dump`, `fix-my-records`, `meeting-to-tasks`, `plan-epic`, `plan-scope`, `team-workload` |
| leitura | `get_project_structure` | `fix-my-records`, `plan-epic`, `plan-scope`, `project-health`, `start-session` |
| leitura | `search_documents` | `ask-the-wiki`, `project-memory`, `record-decision` |
| leitura | `list_documents_brief` | `ask-the-wiki`, `record-decision` |
| leitura | `get_document_full_content` | `ask-the-wiki`, `project-memory`, `record-decision` |
| leitura | `get_project_alerts` | `project-health`, `team-workload` |
| leitura | `get_time_report` | `status-report`, `team-workload` |
| leitura | `get_project_memory` | `coding-session`, `connect`, `log-hours`, `plan-epic`, `plan-scope`, `project-health`, `project-memory`, `record-decision`, `start-session`, `status-report` |
| leitura | `list_skills` | `connect` |
| leitura | `get_skill` | `log-hours`, `plan-scope`, `project-health`, `project-memory`, `status-report` |
| leitura | `get_my_pending_records` | `fix-my-records`, `log-hours` |
| leitura | `list_clients` | `new-client-project` |
| escrita | `create_task` | `brain-dump`, `meeting-to-tasks`, `plan-epic`, `plan-scope` |
| escrita | `update_task` | `fix-my-records`, `log-hours`, `log-progress`, `meeting-to-tasks`, `my-day`, `team-workload` |
| escrita | `add_comment` | `coding-session`, `log-hours`, `log-progress`, `meeting-to-tasks`, `team-workload` |
| escrita | `create_wiki_page` | `meeting-to-tasks`, `project-memory`, `record-decision` |
| escrita | `report_ai_usage` | `log-hours`, `log-progress` |
| escrita | `log_time` | `coding-session`, `fix-my-records`, `log-hours`, `log-progress` |
| escrita | `save_classified_memory` | `coding-session`, `meeting-to-tasks`, `project-memory`, `record-decision` |
| escrita | `report_pull_request` | `log-hours`, `report-pr` |
| escrita | `create_client` | `new-client-project` |
| escrita | `create_client_project` | `new-client-project` |
| roteiro | `start_session` | `start-session` |
| roteiro | `plan_epic` | `plan-epic` |
| roteiro | `plan_scope` | `plan-scope` |
| roteiro | `record_decision` | `record-decision` |
| roteiro | `log_progress` | `log-progress` |
| roteiro | `log_my_hours` | `log-hours` |
| roteiro | `analyze_project` | `project-health` |
| roteiro | `period_report` | `status-report` |
| roteiro | `project_memory` | `project-memory` |
| recurso | `frameon://guide` | `start-session` |
| recurso | `frameon://workspace` | `my-day`, `start-session` |

## Segurança, sem rodeio

- A IA só faz o que **você** já pode fazer na tela, com as suas permissões.
- **Nada pode ser apagado** pelo conector.
- Skill que grava sempre mostra a lista antes e espera o seu ok.
- O acesso é só leitura ou leitura e escrita, e você revoga no app quando quiser.
- Política de privacidade: [frameonlab.ai/privacidade.html](https://frameonlab.ai/privacidade.html).

## Compartilhe a sua skill

Montou um fluxo em cima do FrameOn (revisão de sprint, passagem para o cliente, retrospectiva, onboarding)? Coloque em [`community/`](community/) e abra um pull request. Veja o [CONTRIBUTING.md](CONTRIBUTING.md).

## Licença

[MIT](LICENSE). Use, copie, adapte e compartilhe.
