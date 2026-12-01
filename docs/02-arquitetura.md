# 02 — Arquitetura

## Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    OP["Operador (time de marketing)"] -->|"painel web (JWT)"| SYS
    CRON["Cron semanal (segunda 06:00)"] --> SYS
    SYS["Sistema de auditoria (16 agentes)"]
    SYS -->|"HTML público"| PAGES["Páginas monitoradas"]
    SYS -->|"Core Web Vitals"| PSI["Google PageSpeed Insights"]
    SYS -->|"SERP"| CSE["Google Custom Search"]
    SYS -->|"CSVs semanais"| DRIVE["Google Drive"]
    N8N["Fluxo n8n (domingo 23:00)"] -->|"exporta SEMrush"| DRIVE
    SYS -->|"perguntas de teste"| IAS["Gemini, ChatGPT, Perplexity, Claude"]
    SYS -->|"análise e consolidação"| ANT["Anthropic (Haiku, Sonnet, Opus)"]
    SYS -->|"erros e alertas"| SLACK["Slack"]
    SYS --> PG[("PostgreSQL")]

    class OP,CRON canal
    class SYS destaque
    class PAGES,PSI,CSE,DRIVE,N8N,SLACK ext
    class IAS,ANT ia
    class PG dados
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph Compose["Docker Compose (4 serviços)   "]
        FE["frontend: React + Vite"]
        SCH["cron-scheduler: Node.js 20"]
        OC["openclaw-gateway: supervisor"]
        DB[("postgres 15")]
    end
    FE -->|"REST + JWT"| SCH
    SCH -->|"falhas de agente"| OC
    SCH --> DB
    subgraph Core["Núcleo compartilhado (core)   "]
        HB["heartbeat: ciclo de vida do agente"]
        RT["router: escolhe modelo por papel e ação"]
        LLM["llm: SDK Anthropic, retry, custo"]
        SUP["supervisor: retry, fallback, reroute, escalate"]
        NT["notifier: Slack"]
        DBM["db: pool pg e helpers"]
    end
    SCH --> HB
    HB --> SUP
    HB --> AG["16 agentes (index + SOUL + PROGRESS)"]
    AG --> RT --> LLM
    AG --> DBM
    SUP --> NT

    class FE,SCH,HB,RT,DBM app
    class OC infra
    class DB dados
    class LLM ia
    class SUP,NT obs
    class AG destaque
    style Compose fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style Core fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Componente | Responsabilidade |
|---|---|
| `cron-scheduler` | Processo único: servidor HTTP (API REST, autenticação, health) e agendador `node-cron` do pipeline semanal |
| `heartbeat` | Registro dos agentes e ciclo de execução: carrega o agente do banco, lê o SOUL (personalidade e regras) e o PROGRESS (estado local), executa, valida o resultado, registra atividade e atualiza o PROGRESS |
| `router` | Toda chamada de LLM passa por ele. Consulta a tabela de regras (papel × ação → modelo, limite de tokens, temperatura), chama o modelo, grava tokens e custo; se o Sonnet falhar, tenta Haiku |
| `llm` | Encapsula o SDK da Anthropic, resolve apelidos (haiku, sonnet, opus) para IDs reais, faz retry com backoff exponencial em 429 e 5xx e calcula custo em USD |
| `supervisor` | Recebe falhas e resultados inválidos; consulta o OpenClaw e, se ele não responder, decide por regras locais |
| `notifier` | Mensagens Slack (texto e Block Kit); sem token configurado, só registra no console |
| `db` | Pool `pg` com SSL opcional, consultas parametrizadas, troca de dados entre fases por documentos tipados |
| `frontend` | Painel: agentes, atividade, metas, disparo manual, leitura do SOUL de cada agente, lista de páginas monitoradas |
| `openclaw-gateway` | Gateway de agentes de código aberto (OpenClaw) usado como supervisor via API HTTP; os 16 agentes estão declarados na configuração dele |

## Pipeline em 4 fases

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph F1["Fase 1 — Coleta (paralelo, sem LLM)   "]
        C1["crawler"]
        C2["pagespeed"]
        C3["google-search"]
        C4["semrush-reader"]
    end
    subgraph F2["Fase 2 — Análise (paralelo, Sonnet)   "]
        A1["seo-onpage"]
        A2["seo-tecnico"]
        A3["eeat"]
        A4["geo"]
        A5["aeo"]
        A6["schema-markup"]
        A7["seo-offpage"]
    end
    subgraph F3["Fase 3 — Enriquecimento (paralelo)   "]
        E1["ia-visibility (4 IAs)"]
        E2["concorrencia"]
        E3["changelog"]
    end
    subgraph F4["Fase 4 — Síntese (sequencial)   "]
        S1["priorizacao"]
        S2["orchestrator (Opus)"]
    end
    F1 --> F2 --> F3 --> S1 --> S2

    class C1,C2,C3,C4,S1 app
    class A1,A2,A3,A4,A5,A6,A7,E1,E2,E3 ia
    class S2 destaque
    style F1 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style F2 fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style F3 fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style F4 fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- **Fases 1 a 3:** os agentes da fase rodam em paralelo com `Promise.allSettled`. Um agente que falha vira um
  resultado com `status: error` e a fase segue.
- **Fase 4:** sequencial, porque o orquestrador depende da priorização.
- Uma trava em memória impede dois pipelines simultâneos.
- O disparo manual roda o pipeline inteiro ou um agente isolado.

## Ciclo de vida de um agente (heartbeat)

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(220,252,231) Aplicação
        participant S as Scheduler
        participant H as Heartbeat
    end
    box rgb(243,232,255) Agente de IA
        participant A as Agente
    end
    box rgb(204,251,241) Supervisão
        participant V as Supervisor
    end
    box rgb(254,243,199) Dados
        participant D as PostgreSQL
    end
    S->>H: executeHeartbeat(slug, force)
    H->>D: carrega agente (status precisa ser active)
    H->>H: lê SOUL.md e PROGRESS.md
    H->>A: processHeartbeat(agente, contexto)
    A->>D: lê documentos das fases anteriores
    A-->>H: resultado com summary
    H->>H: valida o resultado
    alt resultado inválido ou exceção
        H->>V: supervise(erro, contexto)
        V-->>H: retry, fallback, reroute ou escalate
    end
    H->>D: grava atividade e último heartbeat
    H->>H: atualiza PROGRESS.md
    H-->>S: completed, completed_with_fallback ou error
```

## Supervisor de falhas

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TD
    E["Falha ou resultado sem summary"] --> Q{"OpenClaw responde?"}
    Q -->|"sim"| OC["Decisão estruturada do supervisor"]
    Q -->|"não"| L{"Regras locais"}
    L -->|"429, timeout, conexão"| R["retry"]
    L -->|"erro de JSON ou campo ausente"| F["fallback: LLM gera resultado mínimo"]
    L -->|"desconhecido"| X["escalate: alerta no Slack"]
    OC --> R
    OC --> F
    OC --> RR["reroute: move a tarefa para outro agente"]
    OC --> X

    class E,X obs
    class Q,OC infra
    class L,R,RR app
    class F ia
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

- O retry espera 2 s e repete o agente uma vez dentro do heartbeat.
- O fallback devolve um resultado mínimo para o pipeline não travar e marca o status como
  `completed_with_fallback`.
- Toda intervenção vira registro no log de atividades.
- Em execução local, o contêiner do OpenClaw é trocado por um stub e o supervisor opera só com as regras locais.

## Implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph Host["Máquina de execução (Docker Compose)   "]
        subgraph Rede["Rede interna do Compose   "]
            FE["frontend: Vite em dev, nginx na imagem de produção (porta 5173)"]
            SCH["cron-scheduler: node 20 alpine, usuário não root, healthcheck a cada 30 s (porta 3002)"]
            OC["openclaw-gateway: sistema de arquivos somente leitura, tmpfs, config montada read-only (porta 18789)"]
            PG[("postgres 15 alpine: migrações aplicadas na primeira subida, healthcheck pg_isready")]
        end
        VOL[("volume pgdata")]
    end
    BROWSER["Navegador do operador"] --> FE
    FE -->|"REST + JWT"| SCH
    SCH --> PG
    SCH --> OC
    PG --- VOL
    SCH -->|"HTTPS"| apis["APIs externas: Google, Anthropic, OpenAI, Perplexity, Slack"]
    PROD[("Aurora PostgreSQL com TLS (alvo de produção previsto na configuração)")] -.-> SCH

    class BROWSER canal
    class FE app
    class SCH destaque
    class OC infra
    class PG,VOL,PROD dados
    class apis ext
    style Host fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style Rede fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- O scheduler só sobe depois do banco saudável (`depends_on` com `condition: service_healthy`).
- O Compose recusa subir sem senha do banco e sem segredo de JWT (variáveis marcadas como obrigatórias).
- Um arquivo de override local remapeia a porta do Postgres e troca o OpenClaw por um stub, mantendo o restante
  idêntico.

## Decisões estruturais

| Decisão | Motivo |
|---|---|
| Agentes especialistas com escopo estreito | Prompt menor e mais preciso por tema; cada agente evolui e é testado isoladamente |
| Coletores sem LLM | Dado bruto determinístico e sem custo de token; o LLM entra só onde há julgamento |
| Contrato único de achado (JSON Schema) | Permite deduplicar, priorizar e somar KPIs mecanicamente, sem depender do texto livre de cada agente |
| PostgreSQL como meio de troca entre fases | Cada agente grava documentos tipados (`raw_data`, `findings`, `ai_visibility`, `changelog`, `prioritization`, `consolidated_report`, `dashboard`); a fase seguinte lê por tipo e janela de data. Sem fila extra para operar |
| Regras de modelo em tabela | Trocar modelo, limite de tokens ou temperatura é um `UPDATE`, sem deploy |
| Opus só na consolidação | O modelo mais caro roda uma vez por semana, onde a qualidade da síntese pesa mais |
| Pré-relatório determinístico antes do Opus | Se o Opus falhar, o pré-relatório (KPIs, deduplicação, problemas sistêmicos) vira o relatório final |
| Personalidade em arquivo (SOUL.md) | O comportamento de cada agente fica legível e versionado, separado do código |
