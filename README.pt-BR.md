# FrameOn Skills

**Skills abertas que transformam seu assistente de IA num gestor de projetos com memória.**

Peça ao Claude, Claude Code, ChatGPT, Cursor ou qualquer agente que leia `SKILL.md` para diagnosticar um projeto, escrever o relatório da semana, quebrar um objetivo em tarefas, lançar as horas de uma sessão de trabalho ou passar adiante o que o time aprendeu. As skills rodam no servidor MCP do [FrameOn](https://frameonlab.ai/), onde pessoas e agentes de IA dividem as mesmas tarefas, Wiki e memória do projeto.

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

## As skills

| Skill | O que você pede | O que recebe | Escreve? |
|---|---|---|---|
| [`frameon-project-health`](skills/frameon-project-health/SKILL.md) | "Como está o projeto do site?" | Onde está, riscos **com evidência** e os próximos três passos | Não |
| [`frameon-status-report`](skills/frameon-status-report/SKILL.md) | "Relatório da semana passada" | Entregue, em andamento, parado e próximo, com horas por pessoa | Não |
| [`frameon-plan-scope`](skills/frameon-plan-scope/SKILL.md) | "Transforma o novo checkout em tarefas" | Quebra que confere duplicidade antes e só cria depois do seu ok | Com seu ok |
| [`frameon-log-hours`](skills/frameon-log-hours/SKILL.md) | "Lança minhas horas desta sessão" | Horas nas tarefas certas, mais o custo medido de tokens de IA | Com seu ok |
| [`frameon-project-memory`](skills/frameon-project-memory/SKILL.md) | "O que preciso saber antes de mexer na cobrança?" | Decisões, convenções e armadilhas do time, e o que falta registrar | Com seu ok |
| [`frameon-connect`](skills/frameon-connect/SKILL.md) | "Conecta o FrameOn" | Conta grátis e conector prontos em uns 2 minutos | Não |

Toda skill funciona num **modo leve** sem o FrameOn (rascunha a partir do que você cola na conversa). Ler e escrever nos seus projetos de verdade exige o conector do FrameOn, que vem no plano grátis.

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

### Claude, ChatGPT, Cursor, VS Code e outros agentes

1. Conecte o servidor MCP do FrameOn: `https://api.frameonlab.com/api/v1/mcp`. Passo a passo de cada um: [frameonlab.ai/mcp.html](https://frameonlab.ai/mcp.html).
2. Adicione as pastas de `skills/` onde o seu cliente carrega Agent Skills (`SKILL.md` com `name` e `description`).

Seu cliente não lê skills? Os mesmos cinco roteiros vêm do próprio servidor MCP: peça ao assistente para chamar `list_skills` e `get_skill`, ou escolha no menu de prompts.

## Conta grátis no FrameOn

[**Criar conta grátis →**](https://app.frameonlab.com/signup?utm_source=github&utm_medium=readme&utm_campaign=frameon-skills&utm_content=pt)

- **Free:** US$ 0 (R$ 0), sem cartão. 1 pessoa, 1 projeto, 50 tarefas, Wiki, memória do projeto e o conector MCP.
- Quando crescer, os planos pagos somam pessoas, projetos e tarefas e, a partir do Team, os agentes de IA do próprio FrameOn. Preços: [frameonlab.ai/#planos](https://frameonlab.ai/#planos).

## Segurança, sem rodeio

- A IA só faz o que **você** já pode fazer na tela, com as suas permissões.
- **Nada pode ser apagado** pelo conector.
- Skill que escreve sempre mostra a lista antes e espera o seu ok.
- O acesso é só leitura ou leitura e escrita, e você revoga no app quando quiser.
- Política de privacidade: [frameonlab.ai/privacidade.html](https://frameonlab.ai/privacidade.html).

## Compartilhe a sua skill

Montou um roteiro em cima do FrameOn (revisão de sprint, passagem para cliente, retrospectiva, onboarding)? Coloque em [`community/`](community/) e abra um pull request. Veja o [CONTRIBUTING.md](CONTRIBUTING.md).

## Licença

[MIT](LICENSE). Use, copie, adapte e compartilhe.
