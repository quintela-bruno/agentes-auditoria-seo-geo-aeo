# 07 — Observabilidade e operação

## Sinais disponíveis

| Sinal | Onde | O que mostra |
|---|---|---|
| Health | `GET /health` | Status, uptime, última execução, se há pipeline rodando, agentes registrados, fases e seus agentes |
| Status do pipeline | `GET /status` | Rodando ou não, última execução, composição das fases |
| Log de atividade | tabela `activity_logs` e feed do painel | Cada heartbeat (duração e resumo), ação do agente (páginas, achados, erros), validação e intervenção do supervisor |
| Consumo de tokens | tabela `token_usage` e `GET /api/token-usage?days=N` | Tokens de entrada e saída e custo em USD por chamada, agente, modelo e ação; fallbacks aparecem com sufixo próprio |
| Estado do agente | `PROGRESS.md` de cada agente e coluna `last_heartbeat` | Data e resumo do último heartbeat |
| Logs de processo | stdout do contêiner | Início e fim de cada fase com duração em ms, resultado por agente, tentativas de retry do LLM |
| Painel | pills dos agentes | Verde (heartbeat recente), laranja (atrasado), vermelho (erro) |

## Resumo por agente

Todo agente devolve um `summary` legível (por exemplo, páginas analisadas, achados gerados e erros). O heartbeat
grava esse resumo no log de atividade e no `PROGRESS.md`. Um resultado sem `summary` é tratado como inválido e vai
para o supervisor.

## Alertas

| Evento | Canal | Gravidade prática |
|---|---|---|
| Erro de agente sem recuperação | Slack | Ação do operador |
| `escalate` do supervisor (erro crítico, credencial inválida, erro de banco, erro desconhecido) | Slack, com o erro original | Ação do operador |
| `retry` bem-sucedido | Log de atividade | Informativo |
| `fallback` | Log de atividade e status `completed_with_fallback` | Revisar o resultado parcial |
| Falha de uma URL ou de uma plataforma de IA | Log e Slack do coletor; o agente segue com as demais | Informativo |

Decisão de projeto: o Slack recebe só erros e ações que pedem gente. Heartbeats concluídos não geram mensagem, para
o canal não virar ruído.

## Runbook

| Situação | Ação |
|---|---|
| Pipeline não rodou na segunda | Conferir `/health` (última execução) e logs do scheduler; disparar `POST /run` autenticado |
| Um agente falhou | Disparar `POST /run/<agente>`; ver o erro no log de atividade |
| Resultado marcado como fallback | Revisar o documento gerado; reexecutar o agente quando a causa (rede, cota) passar |
| Mensagem de escalate no Slack | Ler o erro original; corrigir credencial, cota ou dado de configuração e reexecutar |
| Custo acima do esperado | Consultar consumo por período e por modelo; ajustar modelo, limite de tokens ou temperatura na tabela de roteamento (sem deploy) |
| Opus indisponível | Nenhuma ação imediata: o orquestrador grava o pré-relatório determinístico como relatório final e registra o motivo |

## Rotina semanal prevista

No retrato de novembro de 2026, o MVP roda localmente; esta é a rotina para a qual o pipeline foi desenhado.

1. Domingo 23:00: fluxo n8n exporta os CSVs do SEMrush para o Drive.
2. Segunda 06:00: pipeline de 4 fases.
3. Time de SEO lê o relatório consolidado e a lista priorizada, e o changelog mostra o que foi corrigido desde a
   semana anterior.
