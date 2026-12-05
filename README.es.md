# FrameOn Skills

**Skills abiertas que convierten tu asistente de IA en un gestor de proyectos con memoria.**

Pide a Claude, Claude Code, ChatGPT, Cursor o cualquier agente que lea `SKILL.md` que diagnostique un proyecto, escriba el informe semanal, divida un objetivo en tareas, registre las horas de una sesión de trabajo o entregue lo que el equipo aprendió. Las skills funcionan sobre el servidor MCP de [FrameOn](https://frameonlab.ai/es/), donde personas y agentes de IA comparten las mismas tareas, Wiki y memoria del proyecto.

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

## Las skills

| Skill | Lo que pides | Lo que recibes | ¿Escribe? |
|---|---|---|---|
| [`frameon-project-health`](skills/frameon-project-health/SKILL.md) | "¿Cómo va el proyecto del sitio web?" | Dónde está, riesgos **con evidencia** y los tres próximos pasos | No |
| [`frameon-status-report`](skills/frameon-status-report/SKILL.md) | "Informe de la semana pasada" | Entregado, en curso, detenido y siguiente, con horas por persona | No |
| [`frameon-plan-scope`](skills/frameon-plan-scope/SKILL.md) | "Convierte el nuevo checkout en tareas" | Un desglose que revisa duplicados y se crea solo tras tu ok | Con tu ok |
| [`frameon-log-hours`](skills/frameon-log-hours/SKILL.md) | "Registra mis horas de esta sesión" | Horas en las tareas correctas y el costo medido de tokens de IA | Con tu ok |
| [`frameon-project-memory`](skills/frameon-project-memory/SKILL.md) | "¿Qué debo saber antes de tocar la facturación?" | Decisiones, convenciones y trampas del equipo, y lo que falta | Con tu ok |
| [`frameon-connect`](skills/frameon-connect/SKILL.md) | "Conecta FrameOn" | Cuenta gratuita y conector listos en unos 2 minutos | No |

Cada skill funciona en un **modo ligero** sin FrameOn (redacta a partir de lo que pegues en el chat). Leer y escribir en tus proyectos reales requiere el conector de FrameOn, incluido en el plan gratuito.

## Instalar

### Claude Code (plugin: skills + servidor MCP en un paso)

```
/plugin marketplace add frameonlab/frameon-skills
/plugin install frameon@frameon
```

Luego ejecuta `/mcp`, elige **frameon** y **Authenticate**. El navegador se abre para iniciar sesión.

### Claude Code (solo las skills)

```bash
git clone https://github.com/frameonlab/frameon-skills
cp -r frameon-skills/skills/* ~/.claude/skills/
claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp
```

### Claude, ChatGPT, Cursor, VS Code y otros agentes

1. Conecta el servidor MCP de FrameOn: `https://api.frameonlab.com/api/v1/mcp`. Guía paso a paso para cada cliente: [frameonlab.ai/es/mcp.html](https://frameonlab.ai/es/mcp.html).
2. Añade las carpetas de `skills/` donde tu cliente carga Agent Skills (`SKILL.md` con `name` y `description`).

¿Tu cliente no lee skills? Los mismos cinco flujos los sirve el propio servidor MCP: pide a tu asistente que llame a `list_skills` y `get_skill`, o elígelos en el menú de prompts.

## Cuenta gratuita en FrameOn

[**Crear cuenta gratuita →**](https://app.frameonlab.com/signup?utm_source=github&utm_medium=readme&utm_campaign=frameon-skills&utm_content=es)

- **Free:** US$ 0, sin tarjeta. 1 persona, 1 proyecto, 50 tareas, Wiki, memoria del proyecto y el conector MCP.
- Cuando crezcas, los planes pagos suman personas, proyectos y tareas y, desde el plan Team, los agentes de IA propios de FrameOn. Precios en dólares: [frameonlab.ai/es/#planos](https://frameonlab.ai/es/#planos).

## Seguridad, sin rodeos

- La IA solo hace lo que **tú** ya puedes hacer en pantalla, con tus permisos.
- **No se puede borrar nada** a través del conector.
- Las skills que escriben siempre muestran la lista antes y esperan tu ok.
- El acceso es de solo lectura o de lectura y escritura, y puedes revocarlo en la app cuando quieras.
- Política de privacidad: [frameonlab.ai/privacidade.html](https://frameonlab.ai/privacidade.html).

## Comparte tu propia skill

¿Armaste un flujo sobre FrameOn (revisión de sprint, entrega a cliente, retrospectiva, onboarding)? Ponlo en [`community/`](community/) y abre un pull request. Mira [CONTRIBUTING.md](CONTRIBUTING.md).

## Licencia

[MIT](LICENSE). Úsalo, cópialo, adáptalo y compártelo.
