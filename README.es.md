# FrameOn Skills

**Skills abiertas que convierten a Claude, ChatGPT, Grok, Cursor o cualquier agente de IA en un gestor de proyectos con memoria.**

19 skills para tres tipos de persona: **quien solo quiere** ordenar sus tareas y proyectos, **gestores de proyecto** que necesitan estado, riesgo y planificación con evidencia, y **desarrolladores** que quieren que el gestor de tareas se actualice solo a partir del trabajo. Juntas usan **todas las herramientas, guiones y recursos** del servidor MCP de [FrameOn](https://frameonlab.ai/es/), donde personas y agentes de IA comparten las mismas tareas, Wiki y memoria del proyecto.

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

## Empieza aquí

| Skill | Lo que pides | Lo que recibes | ¿Escribe? |
|---|---|---|---|
| [`frameon-connect`](skills/frameon-connect/SKILL.md) | "Conecta FrameOn" | Cuenta gratis y conector en unos 2 minutos, en cualquier cliente | No |
| [`frameon-start-session`](skills/frameon-start-session/SKILL.md) | "¿Qué proyecto es este? ¿Dónde lo dejamos?" | El proyecto correcto, su estructura y memoria, un resumen de cinco líneas | No |

## Ordena tus tareas y proyectos (cualquier persona)

| Skill | Lo que pides | Lo que recibes | ¿Escribe? |
|---|---|---|---|
| [`frameon-my-day`](skills/frameon-my-day/SKILL.md) | "¿Qué hago hoy?" | Atrasado, por vencer, en curso y bloqueado, en orden, con la primera tarea | No |
| [`frameon-brain-dump`](skills/frameon-brain-dump/SKILL.md) | "Ordena esta lista" (pega lo que sea) | Tareas limpias con prioridad, fechas y grupos, sin duplicar | Tras tu ok |
| [`frameon-meeting-to-tasks`](skills/frameon-meeting-to-tasks/SKILL.md) | "Convierte estas notas en tareas" | Acciones con responsable y fecha, decisiones en la Wiki, novedades en tareas existentes | Tras tu ok |
| [`frameon-fix-my-records`](skills/frameon-fix-my-records/SKILL.md) | "¿Qué falta en mis tareas?" | Cada registro incompleto, en todos los proyectos, corregido contigo | Tras tu ok |
| [`frameon-new-client-project`](skills/frameon-new-client-project/SKILL.md) | "Crea un proyecto para el cliente Acme" | Cliente y proyecto creados sin duplicar, listos para planificar | Tras tu ok |

## Gestiona proyectos (gestores de proyecto)

| Skill | Lo que pides | Lo que recibes | ¿Escribe? |
|---|---|---|---|
| [`frameon-project-health`](skills/frameon-project-health/SKILL.md) | "¿Cómo va el proyecto del sitio?" | Dónde está, riesgos **con evidencia**, los tres próximos pasos | No |
| [`frameon-status-report`](skills/frameon-status-report/SKILL.md) | "Informe de la semana pasada" | Entregado, en curso, detenido, siguiente, con horas por persona | No |
| [`frameon-team-workload`](skills/frameon-team-workload/SKILL.md) | "¿Quién está sobrecargado?" | Carga por persona, horas planificadas frente a registradas, un reparto que tú apruebas | Tras tu ok |
| [`frameon-plan-epic`](skills/frameon-plan-epic/SKILL.md) | "Planifica el lanzamiento del 1.er trimestre" | Una épica con historias y tareas, cotejada con lo que ya existe | Tras tu ok |
| [`frameon-plan-scope`](skills/frameon-plan-scope/SKILL.md) | "Divide el rediseño del checkout en tareas" | Un desglose bajo el padre correcto, creado solo tras tu ok | Tras tu ok |
| [`frameon-record-decision`](skills/frameon-record-decision/SKILL.md) | "Anota que elegimos Postgres" | Una página en la Wiki con decisión, alternativas, motivo y cuándo revisarla | Tras tu ok |
| [`frameon-ask-the-wiki`](skills/frameon-ask-the-wiki/SKILL.md) | "¿Cómo hacemos el deploy?" | Una respuesta desde las páginas del equipo, citándolas | No |
| [`frameon-project-memory`](skills/frameon-project-memory/SKILL.md) | "¿Qué debo saber antes de tocar la facturación?" | Decisiones, convenciones y trampas, y lo que falta | Tras tu ok |

## Programa con memoria del proyecto (desarrolladores)

| Skill | Lo que pides | Lo que recibes | ¿Escribe? |
|---|---|---|---|
| [`frameon-coding-session`](skills/frameon-coding-session/SKILL.md) | "Empieza / cierra mi sesión" | Proyecto y tarea cargados al inicio; comentario, PR, horas, tokens y decisiones registrados al final | Tras tu ok |
| [`frameon-log-progress`](skills/frameon-log-progress/SKILL.md) | "Actualiza la tarea con lo que hicimos" | Un comentario para el siguiente, estado real, horas y tokens | Tras tu ok |
| [`frameon-log-hours`](skills/frameon-log-hours/SKILL.md) | "Registra mis horas de esta sesión" | Partes de horas en las tareas correctas, más el costo medido de tokens de IA | Tras tu ok |
| [`frameon-report-pr`](skills/frameon-report-pr/SKILL.md) | "Registra el PR #42" | El PR fusionado en su tarea: líneas, pruebas, archivos, desde el git | Tras tu ok |

Cada skill también funciona en **modo lite** sin FrameOn: redacta a partir de lo que pegas en el chat. Leer y escribir en tus proyectos reales requiere el conector de FrameOn, incluido en el plan gratis.

## Instalar

### Claude Code (plugin: skills + servidor MCP en un paso)

```
/plugin marketplace add frameonlab/frameon-skills
/plugin install frameon@frameon
```

Luego ejecuta `/mcp`, elige **frameon** y **Authenticate**. Se abre el navegador para entrar.

### Claude Code (solo las skills)

```bash
git clone https://github.com/frameonlab/frameon-skills
cp -r frameon-skills/skills/* ~/.claude/skills/
claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp
```

### Claude, ChatGPT, Grok, Cursor, VS Code y otros agentes

1. Conecta el servidor MCP de FrameOn en `https://api.frameonlab.com/api/v1/mcp`.
   - **Claude** (app y web), **ChatGPT** (planes de pago con modo desarrollador), **Cursor** y **VS Code**: paso a paso en [frameonlab.ai/es/mcp.html](https://frameonlab.ai/es/mcp.html).
   - **Grok y cualquier otro cliente MCP:** funciona en todo cliente que acepte un servidor MCP remoto por HTTP. Si entra con OAuth en el navegador, basta la dirección; si no, crea un token personal en FrameOn y envía la cabecera `Authorization: Bearer <token>`. Capturas de cada app: [app.frameonlab.com/connect](https://app.frameonlab.com/connect).
   - Pruébalo pidiendo: *"lista mis proyectos en FrameOn"*.
2. Pon las carpetas de `skills/` donde tu cliente carga Agent Skills (`SKILL.md` con `name` y `description`).

¿Tu cliente no lee skills? El servidor también sirve sus propios guiones: pide a tu asistente que llame `list_skills` y `get_skill`, o elige `start_session`, `plan_epic`, `record_decision` y los demás en el menú de prompts.

## Crea tu cuenta gratis en FrameOn

[**Crear cuenta gratis →**](https://app.frameonlab.com/signup?utm_source=github&utm_medium=readme&utm_campaign=frameon-skills&utm_content=es)

- **Free:** US$ 0, sin tarjeta. 1 persona, 1 proyecto, 50 tareas, Wiki, memoria del proyecto y el conector MCP con todas las herramientas de arriba.
- Cuando se quede corto, los planes de pago suman personas, proyectos y tareas y, desde el plan Team, los agentes de IA del propio FrameOn. Precios en dólares: [frameonlab.ai/es/#planos](https://frameonlab.ai/es/#planos).

## Cobertura: todas las herramientas del MCP de FrameOn

Generada a partir de los archivos de las skills. Si FrameOn suma una herramienta, una skill la usa antes de publicarse aquí.

| Tipo | Herramienta, guion o recurso | Skills que la usan |
|---|---|---|
| lectura | `list_tasks` | `brain-dump`, `coding-session`, `connect`, `log-hours`, `log-progress`, `meeting-to-tasks`, `my-day`, `plan-scope`, `project-health`, `project-memory`, `start-session`, `status-report`, `team-workload` |
| lectura | `get_task` | `coding-session`, `log-progress`, `my-day` |
| lectura | `get_task_stats` | `project-health`, `status-report` |
| lectura | `get_project_team` | `brain-dump`, `fix-my-records`, `meeting-to-tasks`, `plan-epic`, `plan-scope`, `team-workload` |
| lectura | `get_project_structure` | `fix-my-records`, `plan-epic`, `plan-scope`, `project-health`, `start-session` |
| lectura | `search_documents` | `ask-the-wiki`, `project-memory`, `record-decision` |
| lectura | `list_documents_brief` | `ask-the-wiki`, `record-decision` |
| lectura | `get_document_full_content` | `ask-the-wiki`, `project-memory`, `record-decision` |
| lectura | `get_project_alerts` | `project-health`, `team-workload` |
| lectura | `get_time_report` | `status-report`, `team-workload` |
| lectura | `get_project_memory` | `coding-session`, `connect`, `log-hours`, `plan-epic`, `plan-scope`, `project-health`, `project-memory`, `record-decision`, `start-session`, `status-report` |
| lectura | `list_skills` | `connect` |
| lectura | `get_skill` | `log-hours`, `plan-scope`, `project-health`, `project-memory`, `status-report` |
| lectura | `get_my_pending_records` | `fix-my-records`, `log-hours` |
| lectura | `list_clients` | `new-client-project` |
| escritura | `create_task` | `brain-dump`, `meeting-to-tasks`, `plan-epic`, `plan-scope` |
| escritura | `update_task` | `fix-my-records`, `log-hours`, `log-progress`, `meeting-to-tasks`, `my-day`, `team-workload` |
| escritura | `add_comment` | `coding-session`, `log-hours`, `log-progress`, `meeting-to-tasks`, `team-workload` |
| escritura | `create_wiki_page` | `meeting-to-tasks`, `project-memory`, `record-decision` |
| escritura | `report_ai_usage` | `log-hours`, `log-progress` |
| escritura | `log_time` | `coding-session`, `fix-my-records`, `log-hours`, `log-progress` |
| escritura | `save_classified_memory` | `coding-session`, `meeting-to-tasks`, `project-memory`, `record-decision` |
| escritura | `report_pull_request` | `log-hours`, `report-pr` |
| escritura | `create_client` | `new-client-project` |
| escritura | `create_client_project` | `new-client-project` |
| guion | `start_session` | `start-session` |
| guion | `plan_epic` | `plan-epic` |
| guion | `plan_scope` | `plan-scope` |
| guion | `record_decision` | `record-decision` |
| guion | `log_progress` | `log-progress` |
| guion | `log_my_hours` | `log-hours` |
| guion | `analyze_project` | `project-health` |
| guion | `period_report` | `status-report` |
| guion | `project_memory` | `project-memory` |
| recurso | `frameon://guide` | `start-session` |
| recurso | `frameon://workspace` | `my-day`, `start-session` |

## Seguridad, en claro

- La IA solo puede hacer lo que **tú** ya puedes hacer en pantalla, con tus permisos.
- **Nada se puede borrar** a través del conector.
- Las skills que escriben siempre muestran la lista antes y esperan tu ok.
- El acceso es solo lectura o lectura y escritura, y lo revocas en la app cuando quieras.
- Política de privacidad: [frameonlab.ai/privacidade.html](https://frameonlab.ai/privacidade.html).

## Comparte tu skill

¿Armaste un flujo sobre FrameOn (revisión de sprint, entrega al cliente, retro, onboarding)? Ponlo en [`community/`](community/) y abre un pull request. Mira [CONTRIBUTING.md](CONTRIBUTING.md).

## Licencia

[MIT](LICENSE). Úsalas, cópialas, adáptalas y compártelas.
