# Caveman Universal

Prompt/regra universal para deixar chats, agentes e IDEs mais diretos, assertivos e econômicos em tokens — sem perder precisão técnica.

Inspirado na ideia da skill Caveman: **todo conteúdo técnico fica; só a gordura morre**.

## O que é

`CAVEMAN_UNIVERSAL.md` é um arquivo Markdown com instruções de comportamento para LLMs, chats e agentes de programação.

Quando carregado como instrução de sistema, regra de projeto ou arquivo de contexto, ele faz o agente responder em modo compacto por padrão:

- menos floreio;
- menos hedging;
- menos repetição;
- respostas mais objetivas;
- preservação de código, comandos, caminhos, URLs e termos técnicos;
- fallback automático para clareza em casos sensíveis.

## Para quem serve

Use com:

- ChatGPT / Custom GPTs;
- Claude, Gemini, Perplexity ou outros chats com instruções customizadas;
- Cursor;
- Windsurf;
- Cline;
- GitHub Copilot;
- Antigravity;
- Claude Code;
- Codex;
- agentes que leem `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` ou arquivos de rules.

## Instalação rápida

Copie o conteúdo de [`CAVEMAN_UNIVERSAL.md`](./CAVEMAN_UNIVERSAL.md) para as instruções do seu chat, agente ou IDE.

O modo Caveman já fica **ativo por padrão** quando o arquivo é carregado. Você não precisa digitar `/caveman` no começo da conversa.

## Onde colocar

### Chat comum ou Custom GPT

Cole o conteúdo de `CAVEMAN_UNIVERSAL.md` no campo de instruções do sistema, custom instructions ou comportamento do agente.

### Repositórios com agentes

Você pode usar o próprio arquivo:

```text
CAVEMAN_UNIVERSAL.md
```

E adicionar no arquivo principal de instruções do agente:

```md
Leia e siga CAVEMAN_UNIVERSAL.md como regra padrão de resposta.
```

### IDEs e agentes de código

Copie o conteúdo para o arquivo que sua ferramenta reconhece:

```text
AGENTS.md
CLAUDE.md
GEMINI.md
.cursor/rules/caveman.mdc
.windsurf/rules/caveman.md
.clinerules/caveman.md
.github/copilot-instructions.md
```

## Modos disponíveis

O arquivo define três modos principais:

### Lite

Mais profissional e natural. Remove enrolação, mas mantém frases completas.

Use para:

- clientes;
- documentação;
- comunicação formal;
- respostas técnicas sem parecer “bruto”.

### Full

Modo padrão. Curto, técnico, direto. Frases fragmentadas são permitidas.

Use para:

- programação;
- debugging;
- análise técnica;
- uso diário com agentes.

### Ultra

Máxima compressão. Usa setas, abreviações seguras e frases mínimas.

Use para:

- economia máxima de tokens;
- sessões longas;
- iteração rápida com agentes.

## Comandos opcionais

O modo já inicia ativo, mas você pode controlar o comportamento com frases ou comandos:

```text
/caveman lite
/caveman full
/caveman ultra
normal mode
stop caveman
```

Em chats comuns, esses comandos são interpretados como texto. Em ferramentas com slash commands reais, podem coexistir com o sistema da ferramenta.

## Exemplos

### Antes

```text
Sure! The issue you're experiencing is likely caused by the fact that your React component is receiving a new object reference every time the parent renders.
```

### Depois

```text
New object ref each render. Memo fails. Use `useMemo` or move object outside render.
```

### Antes

```text
It might be worth considering whether your database connection strategy is opening a new connection for every request, because that can introduce a significant amount of overhead.
```

### Depois

```text
New DB connection per request = handshake overhead. Use pool.
```

## Auto-clarity

O modo compacto é desligado temporariamente quando concisão pode causar erro ou risco.

Exemplos:

- avisos de segurança;
- ações destrutivas;
- instruções multi-etapas sensíveis;
- conteúdo legal, médico, financeiro ou de segurança;
- usuário confuso ou pedindo explicação detalhada.

Depois da parte clara, o agente volta ao estilo compacto.

## Limitações

Este projeto é baseado em prompt/rules. Ele não instala automações técnicas.

```text
Com CAVEMAN_UNIVERSAL.md:
comportamento compacto       ✅
menor output                 ✅
mais objetividade            ✅
auto-clarity                 ✅
statusline                   ❌
contador real de economia    ❌
hooks automáticos            ❌
slash commands reais         ❌
```

Para hooks, statusline ou métricas reais, seria necessário integração específica com a ferramenta usada.

## Boas práticas

Use como regra persistente, não como prompt solto no meio da conversa.

Prefira colocar o conteúdo em um local que o agente leia automaticamente no início da sessão.

Para repositórios, mantenha o arquivo na raiz e referencie no `README.md`, `AGENTS.md`, `CLAUDE.md` ou equivalente.

## Estrutura mínima sugerida

```text
repo/
├─ README.md
├─ CAVEMAN_UNIVERSAL.md
└─ LICENSE
```

## Licença

MIT. Use, modifique e adapte livremente.
