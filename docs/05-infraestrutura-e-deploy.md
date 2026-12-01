# 05 — Infraestrutura e deploy

## Ambiente

O sistema roda inteiro em **Docker Compose**, com 4 serviços. O diagrama de implantação está em
[02-arquitetura.md](02-arquitetura.md#implantação).

| Serviço | Imagem | Configuração relevante |
|---|---|---|
| `postgres` | `postgres:15-alpine` | Volume persistente; migrações montadas em `docker-entrypoint-initdb.d`; healthcheck `pg_isready` a cada 10 s (5 tentativas); senha obrigatória |
| `openclaw-gateway` | imagem oficial do OpenClaw | `read_only: true`, `tmpfs` em `/tmp`, configuração montada somente leitura, token do gateway por variável de ambiente; sobe depois do banco saudável |
| `cron-scheduler` | Node 20 alpine (Dockerfile próprio) | Dependências de produção com `npm ci --omit=dev`; usuário de sistema não root (uid 1001); `HEALTHCHECK` com curl em `/health` a cada 30 s; fuso `America/Sao_Paulo`; sobe depois do banco saudável |
| `frontend` | build multi-stage: Node 20 alpine → nginx alpine | Usuário não root; SPA com fallback para `index.html` e cache longo só para assets; um entrypoint gera a configuração de runtime (URL da API) com escape contra injeção de script, sem precisar de rebuild; em desenvolvimento, Vite com hot reload |

### Override local

Um segundo arquivo Compose, carregado automaticamente, adapta a máquina de desenvolvimento:

- remapeia a porta do Postgres para não colidir com uma instância já existente;
- troca o gateway do OpenClaw por um contêiner stub (o supervisor cai nas regras locais);
- usa o Dockerfile de desenvolvimento do frontend, com o código montado como volume.

### Produção prevista

- O driver de banco já trata **Aurora PostgreSQL** com TLS (`DB_SSL=true` liga `rejectUnauthorized`).
- Pool de até 10 conexões, timeout de conexão de 5 s, ociosidade de 30 s.
- A execução documentada é local; manifesto de nuvem e esteira de CI/CD estão entre os próximos passos para produção
  (ver [09](09-decisoes-e-aprendizados.md)).

### Entrega e subida do ambiente

Sem esteira automatizada, a entrega é a subida do Compose, com a ordem garantida por healthchecks. O diagrama mostra
esse caminho e o alvo de produção previsto.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph CFG["Configuração   "]
        env["Arquivo de ambiente<br/>(a partir do exemplo versionado)"]
        ovr["Override local<br/>(porta do Postgres, stub do OpenClaw,<br/>Vite com hot reload)"]
    end

    subgraph UP["docker compose up   "]
        chk{"Senha do banco e<br/>segredo do JWT presentes?"}
        pg[("postgres 15<br/>(migrações na 1ª subida,<br/>pg_isready a cada 10 s)")]
        oc["openclaw-gateway<br/>(read-only, tmpfs)"]
        sch["cron-scheduler<br/>(não root, healthcheck em /health)"]
        fe["frontend<br/>(build multi-stage, nginx)"]
    end

    subgraph OPS["Verificação   "]
        hl["Conferir /health"]
        run["Primeiro pipeline<br/>disparado no painel"]
    end

    aur[("Aurora PostgreSQL com TLS<br/>(produção prevista)")]

    env --> chk
    ovr -.-> chk
    chk -->|"não"| nok["Compose recusa subir"]
    chk -->|"sim"| pg
    chk -->|"sim"| fe
    pg -->|"service_healthy"| oc
    pg -->|"service_healthy"| sch
    sch --> hl --> run
    fe -->|"painel"| run
    aur -.->|"DB_SSL ligado"| sch

    class env seg
    class ovr infra
    class chk,nok seg
    class pg,aur dados
    class oc infra
    class sch destaque
    class fe app
    class hl obs
    class run canal
    style CFG fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style UP fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style OPS fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Configuração por variáveis de ambiente

| Prioridade | Variáveis | Efeito se faltar |
|---|---|---|
| Obrigatória para subir | senha do banco, segredo do JWT | O Compose recusa iniciar |
| Alta | chave da Anthropic | 12 dos 16 agentes não funcionam |
| Média | chaves do PageSpeed e do Custom Search; chaves de OpenAI, Gemini e Perplexity | O coletor ou a plataforma específica falha, o resto segue |
| Baixa | Drive (CSVs do SEMrush), Sheets, Slack | Sem SEMrush o off-page perde dados; sem Slack as mensagens vão para o console |
| Ajuste | IDs dos modelos, horário operacional, intervalo, fuso, caminho da configuração de páginas | Valores padrão no Compose |

Um `.env.example` documenta tudo com valores de exemplo; o `.env` real não é versionado.

## Cotas e otimização de custo

O custo de operação estimado fica **bem abaixo da média de mercado** para uma ferramenta desse tipo.

| Item | Uso por execução semanal | Como o custo fica baixo |
|---|---|---|
| Coletores (crawler, PageSpeed, busca do Google, leitor do SEMrush) | 4 páginas | nenhum usa LLM: dado bruto sem custo de token |
| PageSpeed Insights | 4 chamadas (1 por página, mobile) | dentro da cota gratuita de 400 por dia |
| Custom Search | cerca de 12 consultas (4 páginas × ~3 palavras-chave) | dentro da cota gratuita de 100 por dia |
| Perguntas às IAs | 10 perguntas × 4 plataformas = 40 chamadas | conjunto fixo de perguntas, uma chamada por plataforma, timeout de 30 s |
| LLM de análise e síntese | 7 analistas × 4 páginas, comparações com concorrentes, changelog, priorização e 1 consolidação Opus | modelo, limite de tokens e temperatura por papel e ação na tabela de roteamento, ajustáveis sem deploy; o modelo maior só na consolidação; fallback Sonnet → Haiku |

O custo real fica gravado chamada a chamada em `token_usage` e é consultável pela API por período.

## Como subir

1. Copiar o `.env.example` e preencher pelo menos senha do banco, segredo do JWT e chave da Anthropic.
2. `docker compose up -d` (4 contêineres saudáveis).
3. Conferir `/health`.
4. Entrar no painel e disparar o primeiro pipeline manualmente.

Um guia de configuração no repositório de origem cobre, passo a passo, cada API (PageSpeed, Custom Search, Drive,
OpenAI, Gemini, Perplexity), a planilha de 5 abas, o app do Slack e o fluxo n8n de exportação do SEMrush, com um
checklist final.
