# 04 — Dados e integrações

## Pipeline de dados

As fontes são todas públicas ou de métricas; a transformação acontece em quatro fases de agentes; e o destino de
cada fase é um tipo de documento no PostgreSQL, lido pela fase seguinte. As saídas em DOCX, planilha e Slack estão
especificadas, não implementadas (linhas tracejadas).

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph FON["Fontes   "]
        f1["HTML das páginas<br/>monitoradas"]
        f2["PageSpeed Insights<br/>e Custom Search"]
        f3["CSVs do SEMrush no Drive<br/>(exportados pelo n8n aos domingos)"]
        f4["Gemini, GPT-4o,<br/>Perplexity e Claude<br/>(10 perguntas de teste)"]
        f5["Configuração JSON<br/>(páginas, perguntas, KPIs)"]
    end

    subgraph TRA["Transformação (4 fases de agentes)   "]
        t1["Coletores<br/>(sem LLM)"]
        t2["7 analistas<br/>(Sonnet)"]
        t3["ia-visibility,<br/>concorrência, changelog"]
        t4["Priorização<br/>(Impact Score em código)"]
        t5["Orquestrador<br/>(Opus)"]
    end

    subgraph DES["Destinos (documents no PostgreSQL)   "]
        d1[("raw_data")]
        d2[("findings")]
        d3[("ai_visibility<br/>e changelog")]
        d4[("prioritization")]
        d5[("consolidated_report<br/>e dashboard")]
    end

    out["Relatório DOCX, planilha<br/>de 5 abas e resumo no Slack"]
    pnl["Painel React"]

    f1 --> t1
    f2 --> t1
    f3 --> t1
    f5 --> t1
    t1 --> d1 --> t2 --> d2
    f4 --> t3
    d1 --> t3
    d2 --> t3 --> d3
    d2 --> t4
    d3 --> t4
    t4 --> d4
    d4 --> t5
    d3 --> t5
    t5 --> d5
    d5 --> pnl
    d5 -.->|"especificado"| out

    class f1,f2,f3 ext
    class f4 ia
    class f5 dados
    class t1,t4 app
    class t2,t3 ia
    class t5 destaque
    class d1,d2,d3,d4,d5 dados
    class out ext
    class pnl app
    style FON fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style TRA fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style DES fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Modelo de dados (PostgreSQL)

Dez migrações SQL versionadas no repositório: nove criam o esquema base e a última reconstrói o catálogo para os 16
agentes de auditoria (ajusta constraints, recria agentes, metas e regras de roteamento). No ambiente local, o
contêiner do Postgres aplica todas na primeira subida.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
erDiagram
    AGENTS ||--o{ TASKS : "atribuídas a"
    AGENTS ||--o{ DOCUMENTS : "produz"
    AGENTS ||--o{ ACTIVITY_LOGS : "registra"
    AGENTS ||--o{ TOKEN_USAGE : "consome"
    GOALS ||--o{ TASKS : "orienta"
    TASKS ||--o{ COMMENTS : "tem"
    TASKS ||--o{ DOCUMENTS : "anexa"
    AGENTS {
        uuid id
        string slug
        string role
        string status
        timestamp last_heartbeat
    }
    DOCUMENTS {
        uuid id
        string type
        text content
        int version
        timestamp created_at
    }
    ROUTING_RULES {
        string agent_role
        string action_type
        string model
        int max_tokens
        decimal temperature
    }
    TOKEN_USAGE {
        string model
        string action_type
        int input_tokens
        int output_tokens
        decimal cost_usd
    }
    GOALS {
        string title
        jsonb metric_target
        string type
    }
```

| Tabela | Uso |
|---|---|
| `agents` | 16 agentes com papel (`collector`, `analyst`, `enricher`, `synthesizer`, `commander`), slug, status (`active`, `inactive`, `error`, `idle`) e último heartbeat |
| `goals` | As 6 metas de KPI, com alvo em JSONB (métrica e valor) |
| `tasks` | Tarefas com fluxo de 7 estados e metadados em JSONB; no pipeline de auditoria carregam os dados do crawler para os analistas |
| `comments` | Notas e erros por tarefa |
| `documents` | Toda saída de agente, tipada; é o meio de troca entre fases |
| `activity_logs` | Cada heartbeat, ação e intervenção do supervisor, com detalhes em JSONB |
| `routing_rules` | Papel × ação → modelo, limite de tokens e temperatura |
| `token_usage` | Tokens de entrada e saída e custo em USD por chamada |
| `users` | Operadores do painel: nome, e-mail, hash bcrypt, papel; constraint que só aceita o domínio corporativo |

Índices em atribuição, status, meta e prioridade das tarefas; e-mail único em usuários.

### Documentos como barramento entre fases

| Tipo | Quem grava | Quem lê |
|---|---|---|
| `raw_data` | crawler, pagespeed, google-search, semrush-reader | analistas, concorrência, orquestrador |
| `findings` | 7 analistas, ia-visibility, concorrencia, changelog, priorizacao | changelog, priorizacao, orquestrador |
| `ai_visibility` | ia-visibility | concorrencia, orquestrador |
| `changelog` | changelog | orquestrador |
| `prioritization` | priorizacao | orquestrador |
| `consolidated_report` | orquestrador | painel e saídas |
| `dashboard` | orquestrador | painel |

A fase seguinte lê por tipo e janela de tempo (documentos do dia; para o changelog, semana atual contra a janela de
7 a 14 dias atrás). Não há fila nem broker para operar.

## Regras de roteamento de modelos

| Papel | Ação | Modelo | Limite de tokens | Temperatura |
|---|---|---|---|---|
| analyst | analisar HTML | Sonnet | 4.000 | 0,2 |
| analyst | gerar achados | Sonnet | 6.000 | 0,3 |
| enricher | testar plataformas de IA | Haiku | 2.000 | 0,1 |
| enricher | comparar concorrentes | Sonnet | 4.000 | 0,3 |
| enricher | gerar changelog | Sonnet | 3.000 | 0,3 |
| synthesizer | calcular prioridade | Sonnet | 4.000 | 0,2 |
| commander | consolidar relatório | Opus | 8.000 | 0,3 |
| commander | calcular KPIs | Sonnet | 4.000 | 0,2 |
| commander | gerar saída | Opus | 8.000 | 0,4 |

Coletores não têm regra: não chamam LLM. Sem regra cadastrada, o roteador usa Haiku por padrão. Os IDs de modelo
ficam em variáveis de ambiente (Haiku 4.5, Sonnet 4.6, Opus 4.6 no retrato).

## Configuração do projeto

Um arquivo JSON concentra o que muda sem código:

- **Páginas monitoradas:** id, URL, tipo (`landing` ou `blog-index`), rótulo, palavras-chave primárias e URLs de
  concorrentes por página.
- **Visibilidade em IA:** 10 perguntas em português, cada uma com páginas-alvo e categoria; pesos e API de cada
  plataforma; tabela de pontuação.
- **KPIs:** descrição, tipo e frequência.
- **Exportações do SEMrush:** os 4 relatórios esperados.
- **Saídas:** chaves para ligar relatório DOCX, Google Sheets e resumo no Slack.

## Integrações externas

| Serviço | Agente | Uso e configuração |
|---|---|---|
| HTTP das páginas | crawler | Fetch com timeout de 30 s e User-Agent próprio; parsing com cheerio |
| Google PageSpeed Insights v5 | pagespeed | Estratégia mobile, categoria performance, 1 requisição por segundo, timeout de 60 s |
| Google Custom Search JSON API | google-search | `gl=br`, `hl=pt-BR`, 10 resultados; posição do domínio da empresa e presença de snippet |
| Google Drive API v3 | semrush-reader | Localiza e baixa os 4 CSVs pelo nome dentro de uma pasta |
| n8n | (externo) | Fluxo de domingo às 23:00 que exporta do SEMrush visão geral do domínio, backlinks, palavras-chave orgânicas e concorrentes orgânicos para o Drive |
| Gemini API | ia-visibility | Gemini 2.0 Flash |
| OpenAI Chat Completions | ia-visibility | GPT-4o, até 1.000 tokens de resposta |
| Perplexity API | ia-visibility | Modelo `sonar`, até 1.000 tokens |
| Anthropic Messages | ia-visibility e todos os agentes de LLM | Sonnet para o teste de visibilidade; SDK oficial no roteador |
| Slack Web API | notifier | `chat.postMessage` com texto e Block Kit |
| Google Sheets | orquestrador (especificado) | Planilha de 5 abas com templates prontos (ver abaixo) |

### Planilha de KPIs (especificação)

| Aba | Conteúdo |
|---|---|
| KPIs Semanais | Uma linha por semana; 6 KPIs × 4 páginas (25 colunas) |
| AI Visibility Breakdown | Por semana, página e pergunta: score, menção e link em cada IA, score ponderado e concorrentes citados |
| Findings Ativos | id, página, agente, severidade, título, Impact Score, esforço, escopo, primeira detecção, semanas pendente, status, data e resumo da correção, resultado esperado |
| Changelog Semanal | corrigidos, novos, pendentes, críticos pendentes, IDs e texto do Slack |
| Score Concorrentes | Por semana, página e concorrente: gap e itens em que cada lado é melhor |

Os templates CSV das 5 abas estão no repositório de origem. No retrato, a escrita na planilha e a geração do DOCX
estão especificadas, mas o relatório consolidado e o resumo de painel ficam gravados no PostgreSQL.

## Dados pessoais

Nenhum. As fontes são páginas públicas, APIs de métricas públicas e respostas de IAs a perguntas genéricas. O único
dado pessoal do sistema é o cadastro dos operadores do painel (nome, e-mail corporativo e hash de senha).
