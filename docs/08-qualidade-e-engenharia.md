# 08 — Qualidade e engenharia

## Testes automatizados

Framework **Vitest**. O documento de especificação de testes do repositório registra **305 testes de backend
passando** em 7 arquivos (16 agentes, 5 módulos do núcleo e o scheduler); o supervisor tem um arquivo de testes à
parte. O frontend tem uma suíte própria com Testing Library e
jsdom, com cerca de 70 casos (componentes, hooks e biblioteca de autenticação).

| Arquivo | Foco |
|---|---|
| `db` | Cada função de banco: caminho feliz, vazio, erro e parâmetros SQL esperados |
| `llm` | Retry em 429/500/503, sem retry em 400/401, extração de texto multibloco, resolução de apelido de modelo, cálculo de custo com precisão |
| `router` | Escolha do modelo por papel e ação, registro de tokens, fallback Sonnet → Haiku, Opus sem fallback, erro total |
| `heartbeat` | Registro, carga do SOUL e do PROGRESS, agente pausado, flag `force`, status de erro, notificação |
| `supervisor` | Decisões retry, reroute, fallback e escalate; fallback local quando o gateway não responde |
| `notifier` | Payloads Block Kit e mrkdwn; degradação com rede fora, token inválido, canal inexistente, resposta não JSON |
| `scheduler` | Health, SOUL, rotas autenticadas, 404 |
| `agents` | Os 16 agentes organizados por fase |

### Testes por fase

- **Coletores:** registro, resumo, gravação de `raw_data`, log de atividade e, explicitamente, que **não chamam o
  roteador de LLM**.
- **Analistas:** um helper gera os mesmos 8 cenários para os 7 agentes (registro, resumo, chamada do roteador com
  papel `analyst`, gravação de `findings`, avanço do pipeline, log, consulta das tarefas do agente, erro do
  roteador tratado com comentário).
- **Enriquecimento e síntese:** chamadas às 4 IAs, comparação com concorrentes, changelog, fórmula do Impact Score,
  consolidação Opus e fallback quando o Opus falha.
- **Verificações transversais:** nenhum coletor chama LLM; todos os agentes devolvem `summary`; todos registram
  atividade.

### Mocks

Nenhum teste chama serviço real: SDK da Anthropic, `pg`, `fetch` (Slack, Google, OpenAI, Gemini, Perplexity),
`node-cron`, `jsonwebtoken`, `bcryptjs`, `cheerio` e leitura de arquivos são simulados. A suíte inteira roda em cerca
de 20 segundos, sem custo de API.

## Processo

- **Contexto vivo para humanos e IA:** um `CLAUDE.md` na raiz descreve empresa, páginas, arquitetura, agentes, KPIs,
  convenções e tratamento de erro, com a regra "ler antes de mudar, atualizar depois de mudar" e um histórico de
  mudanças com data.
- **Desenvolvimento assistido por IA:** partes do código e da documentação foram geradas em sessões do Claude Code,
  em branches próprias, e entraram por pull request revisado e integrado pelo autor do projeto.
- **Especificação de testes antes do código:** o documento de testes lista, por função, os cenários esperados e o
  resultado da última execução.
- **Personalidade separada da lógica:** cada agente tem `SOUL.md` (papel, critérios, formato de saída),
  `PROGRESS.md` (estado) e `index.js` (lógica).

## Convenções

- Saída de todo agente em português do Brasil e em JSON puro, sem Markdown em volta.
- Severidades fixas (crítico, médio, leve); escalas fixas por KPI.
- Coletores nunca usam LLM; analistas usam o roteador; só o orquestrador usa Opus.
- Toda chamada de LLM passa pelo roteador, que registra custo.
- Comentário de cabeçalho em cada módulo explicando o que faz, como funciona e como dar manutenção.
- Tratamento de erro padronizado: timeout de 30 s nos coletores, retry com backoff no LLM, `Promise.allSettled` por
  fase e consolidação parcial no orquestrador.
