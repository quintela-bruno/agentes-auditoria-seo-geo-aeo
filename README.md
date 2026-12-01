<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%204-Applied%20AI%20and%20agents-9333EA?style=flat-square" alt="Track 4: Applied AI and agents">
<img src="https://img.shields.io/badge/project-15%20of%2018-64748B?style=flat-square" alt="Project 15 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 🔎 Auditoria SEO, GEO e AEO

### 16 AI agents that audit SEO, GEO and AEO on the site's key pages

🇧🇷 16 agentes que auditam SEO, GEO e AEO das páginas mais importantes do site

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/nodejs/nodejs-original.svg" height="40" alt="Node.js" title="Node.js">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/claude-color.png" height="40" alt="Anthropic Claude" title="Anthropic Claude">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/dark/openai.png"><img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/openai.png" height="40" alt="OpenAI" title="OpenAI"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/gemini-color.png" height="40" alt="Google Gemini" title="Google Gemini">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/perplexity-color.png" height="40" alt="Perplexity" title="Perplexity">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/postgresql/postgresql-original.svg" height="40" alt="PostgreSQL" title="PostgreSQL">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/react/react-original.svg" height="40" alt="React" title="React">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/vitejs/vitejs-original.svg" height="40" alt="Vite" title="Vite">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/docker/docker-original.svg" height="40" alt="Docker" title="Docker">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/vitest/vitest-original.svg" height="40" alt="Vitest" title="Vitest">
</p>

<img src="https://img.shields.io/badge/status-MVP-D97706?style=for-the-badge" alt="status: MVP">
<img src="https://img.shields.io/badge/my%20role-author-4F46E5?style=for-the-badge" alt="my role: author">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->
## Quick view · Visão rápida

### What it is · O que é

A multi-agent system of 16 agents (12 of them LLM-based) designed to audit the company's most strategic pages
(course landing pages and the blog) every week and deliver a single, prioritized backlog of fixes for SEO (Google)
and for GEO and AEO, the optimization for generative answer engines such as ChatGPT, Gemini and Perplexity. Built at
Descomplica, the edtech where I work as Lead AI Engineer.

🇧🇷 Um sistema multiagente de 16 agentes (12 deles baseados em LLM) desenhado para auditar toda semana as páginas mais
estratégicas da empresa (landing pages de cursos e o blog) e entregar um backlog único e priorizado de correções para
SEO (Google) e para GEO e AEO, a otimização para mecanismos de resposta generativos como ChatGPT, Gemini e Perplexity.
Projeto construído na Descomplica, edtech onde atuo como Lead AI Engineer.

### The problem · Que problema resolve

Prospective students search on Google and, increasingly, ask AI assistants directly. Auditing a page for both worlds
takes days of specialist work and is not repeated every week. Without a continuous audit, the marketing team cannot
tell whether last week's fix worked or what to tackle first.

🇧🇷 Quem procura um curso pesquisa no Google e, cada vez mais, pergunta direto a assistentes de IA. Auditar uma página
para esses dois mundos leva dias de trabalho especializado e não se repete toda semana. Sem auditoria contínua, o time
de marketing não sabe se a correção da semana passada funcionou nem o que atacar primeiro.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    n1["📅 Weekly<br/>run"] --> n2["🔎 Data<br/>collectors"]
    n2 --> n3["🧠 7 LLM<br/>specialists"]
    n3 --> n4["💬 Visibility<br/>on 4 AI engines"]
    n4 --> n5["📋 Prioritized<br/>backlog"]
    n5 --> n6["👥 Marketing<br/>and web teams"]

    class n1,n6 canal
    class n2 app
    class n3 destaque
    class n4 ia
    class n5 dados
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Non-LLM collector agents first gather each page's data (performance, Google ranking, backlinks). Then seven LLM
specialist agents audit every page, each in its own domain (on-page, technical, E-E-A-T, GEO, AEO, schema, off-page).
Next, the system asks the four leading AI engines whether they cite the brand and benchmarks it against competitors.
Finally, an orchestrator agent merges everything, deduplicates findings and ranks fixes by expected impact.

🇧🇷 Primeiro, agentes coletores sem LLM levantam os dados de cada página (desempenho, posição no Google, backlinks).
Depois, sete agentes especialistas com LLM auditam cada página, cada um no seu domínio (on-page, técnico, E-E-A-T,
GEO, AEO, schema, off-page). Em seguida, o sistema pergunta às quatro principais IAs do mercado se elas citam a marca
e compara com a concorrência. No fim, um agente orquestrador junta tudo, deduplica os achados e ordena as correções
pelo impacto esperado.

### Results · Resultados

- 16 agents (12 LLM-based) organized in 4 phases, all implemented; wiring the phases into the weekly scheduler is the next step.<br>🇧🇷 16 agentes (12 com LLM) organizados em 4 fases, todas implementadas; ligar as fases no agendador semanal é o próximo passo.
- 4 strategic pages configured: ENEM prep, medical-school prep, graduate programs and the blog.<br>🇧🇷 4 páginas estratégicas configuradas: cursinho ENEM, cursinho de medicina, pós-graduação e blog.
- 40 brand-visibility probes on AI engines per run (10 prompts across 4 platforms).<br>🇧🇷 40 testes de visibilidade da marca em IAs por rodada (10 perguntas em 4 plataformas).
- 6 KPIs per page, with defined targets and week-over-week comparison.<br>🇧🇷 6 KPIs por página, com metas definidas e comparação com a semana anterior.
- Estimated run cost well below the market average for a tool of this kind: LLM-free collection, per-task model selection and Google APIs within free quotas.<br>🇧🇷 Custo de operação estimado bem abaixo da média de mercado para uma ferramenta desse tipo: coleta sem LLM, modelo escolhido por tarefa e APIs do Google dentro das cotas gratuitas.
- 305 automated backend tests, with every external API mocked so tests never spend on LLM calls.<br>🇧🇷 305 testes automatizados de backend, com todas as APIs externas simuladas para que os testes nunca gastem com chamadas de LLM.

### My role · Meu papel

I conceived, designed and built the entire system on my own: architecture, the 16 agents, the shared finding
contract, the deterministic Impact Score, the KPIs and the prioritization rules. I first prototyped it as an n8n
workflow with 3 analysts, then re-engineered it in code as a 16-agent system, reusing the agent core (heartbeat,
model router, dashboard) I had built for the HQ Agents marketing ecosystem. I used Claude Code as my development tool,
reviewing and integrating every deliverable.

🇧🇷 Concebi, desenhei e construí o sistema inteiro sozinho: arquitetura, os 16 agentes, o contrato único de achado, o
Impact Score determinístico, os KPIs e as regras de priorização. Prototipei primeiro como um fluxo no n8n com 3
analistas e depois reconstruí tudo em código como um sistema de 16 agentes, reaproveitando o núcleo de agentes
(heartbeat, roteador de modelos, painel) que eu tinha construído para o ecossistema de marketing HQ Agents. Usei o
Claude Code como ferramenta de desenvolvimento, revisando e integrando cada entrega.

### Skills · Habilidades demonstradas

- Generative AI applied to business<br>🇧🇷 IA generativa aplicada a negócio
- Multi-agent system architecture and LLM orchestration<br>🇧🇷 Arquitetura de sistemas multiagente e orquestração de LLMs
- SEO, GEO and AEO (search and generative answer engine optimization)<br>🇧🇷 SEO, GEO e AEO (otimização para buscadores e mecanismos de resposta generativos)
- Process automation<br>🇧🇷 Automação de processos
- API integration: Google, OpenAI, Anthropic, Perplexity<br>🇧🇷 Integração com APIs: Google, OpenAI, Anthropic, Perplexity
- Node.js backend and React dashboard development<br>🇧🇷 Desenvolvimento backend em Node.js e painel em React
- Automated testing and software quality<br>🇧🇷 Testes automatizados e qualidade de software
- LLM cost optimization (model routing)<br>🇧🇷 Otimização de custo de LLM (roteamento de modelos)

### Status · Status

MVP (first complete, working version), run locally. Built between March and April 2026; snapshot from November 2026.
The automated outputs (Word report, spreadsheet and Slack summary) are specified and are part of the next steps toward
production.

🇧🇷 MVP (primeira versão completa e funcional), executado localmente. Desenvolvido entre março e abril de 2026;
retrato de novembro de 2026. As saídas automáticas (relatório em Word, planilha e resumo no Slack) estão especificadas
e fazem parte dos próximos passos para a produção.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

Weekly pipeline (`node-cron`, Monday 06:00 BRT) of 16 Node.js agents in 4 phases: LLM-free collection (cheerio
crawler, PageSpeed Insights, Custom Search, SEMrush CSVs from Drive), parallel analysis by 7 Claude Sonnet specialists
(on-page, technical, E-E-A-T, GEO, AEO, schema, off-page), enrichment (visibility tested on Gemini, GPT-4o, Perplexity
and Claude; competitors; weekly diff) and synthesis (deterministic Impact Score and consolidation with Claude Opus).
Every finding agent returns a single JSON Schema contract; PostgreSQL acts as the bus between phases through typed
documents; a router picks model, token limit and temperature per role and action from a table, with Sonnet → Haiku
fallback and cost recorded per call. Failures are isolated per phase (`Promise.allSettled`) and handled by a supervisor
(OpenClaw, with a local rule-based fallback). Runs on Docker Compose with 4 services, a JWT-protected React dashboard
and 305 backend tests with every external API mocked.

🇧🇷 Pipeline semanal (`node-cron`, segunda 06:00 BRT) de 16 agentes Node.js em 4 fases: coleta sem LLM (crawler com
cheerio, PageSpeed Insights, Custom Search, CSVs do SEMrush no Drive), análise paralela por 7 especialistas com Claude
Sonnet (on-page, técnico, E-E-A-T, GEO, AEO, schema, off-page), enriquecimento (visibilidade testada em Gemini, GPT-4o,
Perplexity e Claude; concorrência; diff semanal) e síntese (Impact Score determinístico e consolidação com Claude Opus).
Todo agente de achado devolve um contrato JSON Schema único; o PostgreSQL serve de barramento entre fases via
documentos tipados; um roteador escolhe modelo, limite de tokens e temperatura por papel e ação a partir de uma
tabela, com fallback Sonnet → Haiku e registro de custo por chamada. Falhas são isoladas por fase
(`Promise.allSettled`) e tratadas por um supervisor (OpenClaw, com fallback local por regras). Execução em Docker
Compose com 4 serviços, painel React com JWT e 305 testes de backend com mocks de todas as APIs externas.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph USR["👥 Users and triggers   "]
        OP["Operator<br/>(React dashboard)"]
        CRON["Weekly cron"]
    end
    subgraph APP["🧩 Scheduler service (Node.js 20)   "]
        API["REST API + JWT"]
        PIPE["4-phase orchestration"]
        RT["Model router"]
        SUP["Failure supervisor"]
    end
    subgraph AGT["🤖 16 agents   "]
        F1["Collection<br/>(4, no LLM)"]
        F2["Analysis<br/>(7 specialists)"]
        F3["Enrichment<br/>(visibility, competitors, changelog)"]
        F4["Synthesis<br/>(prioritization, orchestrator)"]
    end
    subgraph DATA["🛢️ PostgreSQL 15   "]
        DOCS[("Typed documents")]
        META[("Routing rules,<br/>token usage, activity")]
    end
    subgraph LLM["🧠 LLM providers   "]
        ANT["Anthropic<br/>(Haiku, Sonnet, Opus)"]
        IAS["Gemini, OpenAI,<br/>Perplexity"]
    end
    subgraph EXT["🔌 External services   "]
        GOOG["PageSpeed, Custom Search,<br/>Drive"]
        N8N["n8n<br/>(SEMrush export)"]
        SLK["Slack<br/>(errors, escalations)"]
        OC["OpenClaw gateway"]
    end

    USR -->|"trigger · monitor"| APP
    APP -->|"heartbeat per phase"| AGT
    AGT -->|"read · write"| DATA
    AGT -->|"via router · visibility probes"| LLM
    AGT -->|"collect"| EXT
    APP -.->|"supervise · alert"| EXT

    class OP,CRON canal
    class API,PIPE,RT app
    class SUP obs
    class F1 app
    class F2 destaque
    class F3,F4 ia
    class DOCS,META dados
    class ANT,IAS ia
    class GOOG,N8N,SLK,OC ext
    style USR fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style APP fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style AGT fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style DATA fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style LLM fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style EXT fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

> [!TIP]
> Detailed diagram: on GitHub, hover over it to use the zoom and pan controls.
> 🇧🇷 Diagrama detalhado: no GitHub, passe o mouse sobre ele para usar os controles de zoom e de movimento.

### Main pipeline · Pipeline principal

A weekly run goes through four phases, with PostgreSQL as the bus between them: each phase writes typed documents
that the next one reads. The final ranking comes from deterministic code; Opus only consolidates and explains.

🇧🇷 Uma rodada semanal passa por quatro fases, e o PostgreSQL é o barramento entre elas: cada fase grava documentos
tipados que a seguinte lê. A ordem final sai de código determinístico; o Opus só consolida e explica.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    t0["Weekly cron<br/>(Monday 06:00)<br/>or manual trigger"]

    subgraph P1["① Collection (no LLM)   "]
        c1["crawler, pagespeed,<br/>google-search, semrush-reader"]
    end
    subgraph P2["② Analysis (Sonnet, parallel)   "]
        c2["7 specialists: on-page, technical,<br/>E-E-A-T, GEO, AEO, schema, off-page"]
    end
    subgraph P3["③ Enrichment   "]
        c3["Visibility on 4 AI engines,<br/>competitors, changelog"]
    end
    subgraph P4["④ Synthesis   "]
        c4["Impact Score and KPIs<br/>(deterministic)"]
        c5["Consolidation<br/>(Opus)"]
    end

    out[("Consolidated report<br/>and dashboard")]

    t0 --> c1
    c1 -->|"raw_data"| c2
    c2 -->|"findings"| c3
    c3 -->|"ai_visibility, changelog"| c4
    c4 -->|"prioritization"| c5
    c5 -->|"consolidated_report"| out
    c4 -.->|"pre-report if Opus fails"| out

    class t0 canal
    class c1,c4 app
    class c2 destaque
    class c3,c5 ia
    class out dados
    style P1 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style P2 fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style P3 fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style P4 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Runtime and scheduling<br>🇧🇷 Runtime e agendamento | Node.js 20 (ESM), `node-cron`, native HTTP server | Weekly pipeline, manual trigger and dashboard API in a single process<br>🇧🇷 Pipeline semanal, disparo manual e API do painel num único processo |
| Collection<br>🇧🇷 Coleta | `fetch` + cheerio, PageSpeed Insights v5, Custom Search JSON API, Google Drive API v3 | Structured HTML, Core Web Vitals, SERP and backlink data with no LLM cost<br>🇧🇷 HTML estruturado, Core Web Vitals, SERP e dados de backlinks sem custo de LLM |
| Analysis LLMs<br>🇧🇷 LLM de análise | Anthropic SDK: Claude Sonnet 4.6, Opus 4.6, Haiku 4.5 | Specialists, comparison, changelog, explained prioritization and consolidation<br>🇧🇷 Especialistas, comparação, changelog, priorização explicada e consolidação |
| Visibility probes<br>🇧🇷 Teste de visibilidade | Gemini 2.0 Flash, GPT-4o, Perplexity Sonar, Claude Sonnet | Measure whether AI engines cite the brand<br>🇧🇷 Medir se as IAs citam a marca |
| Supervision<br>🇧🇷 Supervisão | OpenClaw gateway | Classify failures and decide retry, reroute, fallback or escalate<br>🇧🇷 Classificar falhas e decidir retry, reroute, fallback ou escalate |
| Data<br>🇧🇷 Dados | PostgreSQL 15 (`pg`), 10 SQL migrations, JSON Schema | State, inter-phase documents, cost per call, output contracts<br>🇧🇷 Estado, documentos entre fases, custo por chamada, contratos de saída |
| Dashboard<br>🇧🇷 Painel | React 18, Vite 6, Tailwind CSS, nginx | Monitor agents, trigger runs, read each agent's SOUL<br>🇧🇷 Acompanhar agentes, disparar execuções, ler o SOUL de cada agente |
| Auth | JWT, bcrypt | Login restricted to the corporate domain<br>🇧🇷 Login restrito ao domínio corporativo |
| Notification<br>🇧🇷 Notificação | Slack Web API (Block Kit) | Errors and escalations only<br>🇧🇷 Só erros e escalonamentos |
| Infra | Docker Compose (4 services), non-root Dockerfiles | Fully reproducible environment<br>🇧🇷 Ambiente completo reproduzível |
| Quality<br>🇧🇷 Qualidade | Vitest, Testing Library, jsdom | 305 backend tests + frontend suite, with no real API calls<br>🇧🇷 305 testes de backend + suíte de frontend, sem chamada real a APIs |
| Auxiliary automation<br>🇧🇷 Automação auxiliar | n8n | Weekly SEMrush export to Drive<br>🇧🇷 Exportação semanal do SEMrush para o Drive |

### Engineering highlights · Destaques de engenharia

- **LLM-free collectors** → raw data needs no judgment → zero token cost in Phase 1 and deterministic input for the analysts; a test guarantees no collector calls the router.<br>🇧🇷 **Coletores sem LLM** → dado bruto não precisa de julgamento → custo zero de token na Fase 1 e entrada determinística para os analistas; um teste garante que nenhum coletor chama o roteador.
- **Single finding contract (JSON Schema)** → otherwise 11 agents would emit free-form findings → dedup, Impact Score and KPIs become mechanical operations on typed fields.<br>🇧🇷 **Contrato único de achado (JSON Schema)** → 11 agentes produzem achados em formato livre de outra forma → dedup, Impact Score e KPIs viram operações mecânicas sobre campos tipados.
- **Table-driven model routing** (`role × action → model, max_tokens, temperature`) → cost and quality tunable without a deploy → Opus runs once a week; Haiku where the job is only writing from numbers.<br>🇧🇷 **Roteamento de modelo por tabela** (`papel × ação → modelo, max_tokens, temperatura`) → custo e qualidade ajustáveis sem deploy → Opus roda uma vez por semana; Haiku onde o trabalho é só redigir a partir de números.
- **Impact Score and SEO Health in code** → ranking must not vary with model temperature → same input, same order; the LLM only explains.<br>🇧🇷 **Impact Score e SEO Health em código** → ranking não pode variar com a temperatura do modelo → mesma entrada, mesma ordem; o LLM só explica.
- **AI-visibility measurement with explicit scoring** (mention +1, link +2, position up to +3, sentiment ±1; weights 0.35/0.30/0.20/0.15) → "showing up in AI answers" becomes a comparable time series.<br>🇧🇷 **Medição de visibilidade em IA com pontuação explícita** (menção +1, link +2, posição até +3, sentimento ±1; pesos 0,35/0,30/0,20/0,15) → "aparecer na IA" vira série histórica comparável.
- **Database as the bus between phases** → one weekly run does not justify a queue → everything is auditable and reused by the next week's changelog.<br>🇧🇷 **Banco como barramento entre fases** → uma execução semanal não justifica fila → tudo auditável e reaproveitado pelo changelog da semana seguinte.
- **Layered degradation** (exponential retry on 429/5xx, Sonnet → Haiku, supervisor, pre-report if Opus fails) → one API outage reduces coverage instead of wiping out the report.<br>🇧🇷 **Degradação em camadas** (retry exponencial em 429/5xx, Sonnet → Haiku, supervisor, pré-relatório se o Opus falhar) → uma API fora do ar reduz a cobertura, não zera o relatório.
- **Supervisor with a local plan B** → the gateway may be unavailable → deterministic rules keep retry, fallback and escalate working; locally the gateway is a stub.<br>🇧🇷 **Supervisor com plano B local** → o gateway pode não estar disponível → regras determinísticas mantêm retry, fallback e escalate; localmente o gateway é um stub.
- **Persona in a file (SOUL.md), separate from logic** → each specialist's criteria are readable and versioned → tuning a topic's bar touches no code.<br>🇧🇷 **Personalidade em arquivo (SOUL.md) separada da lógica** → critérios de cada especialista legíveis e versionados → ajustar a régua de um tema não toca código.
- **Cost tracked per call** → tokens and spend recorded on every routing → consumption per period via API.<br>🇧🇷 **Custo rastreado por chamada** → tokens e gasto gravados em cada roteamento → consumo por período via API.

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor |
|---|---|
| Agents<br>🇧🇷 Agentes | 16 (4 collectors, 7 analysts, 3 enrichers, 2 synthesizers) + supervisor<br>🇧🇷 16 (4 coletores, 7 analistas, 3 enriquecedores, 2 sintetizadores) + supervisor |
| Pages per run<br>🇧🇷 Páginas por execução | 4 |
| AI-engine probes<br>🇧🇷 Chamadas às IAs de teste | 40 per run (10 prompts × 4 platforms), 30 s timeout each<br>🇧🇷 40 por execução (10 perguntas × 4 plataformas), timeout de 30 s cada |
| Google API calls<br>🇧🇷 Chamadas de API Google | 4 PageSpeed and about 12 Custom Search per run, within free quotas<br>🇧🇷 4 PageSpeed e cerca de 12 Custom Search por execução, dentro das cotas gratuitas |
| LLM cost control<br>🇧🇷 Controle de custo de LLM | Table-driven model routing, Sonnet → Haiku fallback, LLM-free collectors, cost recorded per call<br>🇧🇷 Roteamento de modelo por tabela, fallback Sonnet → Haiku, coletores sem LLM, custo gravado por chamada |
| Tests<br>🇧🇷 Testes | 305 backend (documented as passing) + about 70 frontend; suite runs in about 20 s<br>🇧🇷 305 de backend (documentados como passando) + cerca de 70 de frontend; suíte em cerca de 20 s |
| Services<br>🇧🇷 Serviços | 4 containers (Postgres, gateway, scheduler, frontend)<br>🇧🇷 4 contêineres (Postgres, gateway, scheduler, frontend) |
| Schema<br>🇧🇷 Esquema | 9 tables, 10 migrations<br>🇧🇷 9 tabelas, 10 migrações |

### Challenges solved · Desafios resolvidos

- **Rebuilding without starting from scratch.** Problem: the system had to grow from a visual workflow with 3 analysts into 16 testable specialists. Solution: reuse the agent core (heartbeat, router, dashboard) from the marketing agent ecosystem (see `agentes-marketing-social` in this portfolio) and write a migration that rebuilds the catalog, adjusts inherited constraints and seeds goals and model rules. Result: the 16-agent version was ready in a few days.<br>🇧🇷 **Reconstrução sem recomeçar do zero.** Problema: o sistema precisava sair de um fluxo visual com 3 analistas para 16 especialistas testáveis. Solução: reaproveitar o núcleo de agentes (heartbeat, roteador, painel) do ecossistema de agentes de marketing (ver `agentes-marketing-social` neste portfólio) e escrever uma migração que reconstrói o catálogo, ajusta constraints herdadas e cadastra metas e regras de modelo. Resultado: a versão de 16 agentes ficou pronta em poucos dias.
- **Duplicate findings across specialists.** Problem: the same defect showed up in different agents, with field names in Portuguese or English. Solution: a fingerprint by page + category + normalized title, merging sources, keeping the highest severity and widest scope, and accepting both spellings of each field. Result: one single list, with each finding's origin preserved.<br>🇧🇷 **Achados repetidos entre especialistas.** Problema: o mesmo defeito aparecia em agentes diferentes, com nomes de campo em português ou em inglês. Solução: impressão digital por página + categoria + título normalizado, união das fontes, severidade mais alta e escopo mais amplo, aceitando as duas grafias de cada campo. Resultado: uma lista única, com a origem de cada achado preservada.
- **Resilient final consolidation.** Problem: consolidation with the most capable model (Opus) is the last and heaviest step, and an API outage there should not cost the week's analysis. Solution: the orchestrator first builds a deterministic pre-report (KPIs, dedup, systemic issues) and saves it as the final report on error, with the reason. Result: there is always a report.<br>🇧🇷 **Consolidação final resiliente.** Problema: a consolidação com o modelo mais capaz (Opus) é o último e mais pesado passo, e uma indisponibilidade da API ali não pode custar a análise da semana. Solução: o orquestrador monta antes um pré-relatório determinístico (KPIs, dedup, sistêmicos) e o grava como relatório final em caso de erro, com o motivo. Resultado: sempre há relatório.

## Full documentation · Documentação completa

| File · Arquivo | What the specialist finds · O que o especialista encontra |
|---|---|
| [01 — Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Context, problem, audience, scope, KPIs and targets, requirements<br>🇧🇷 Contexto, problema, público, escopo, KPIs e metas, requisitos |
| [02 — Architecture · Arquitetura](docs/02-arquitetura.md) | Context, component, pipeline, heartbeat-sequence, supervisor and deployment diagrams; structural decisions<br>🇧🇷 Diagramas de contexto, componentes, pipeline, sequência do heartbeat, supervisor e implantação; decisões estruturais |
| [03 — Features · Funcionalidades](docs/03-funcionalidades.md) | Pipeline, finding contract, Impact Score, deduplication, AI visibility, API routes and dashboard<br>🇧🇷 Pipeline, contrato de achado, Impact Score, deduplicação, visibilidade em IA, rotas da API e painel |
| [04 — Data and integrations · Dados e integrações](docs/04-dados-e-integracoes.md) | Data model, inter-phase documents, routing rules, configuration and external APIs<br>🇧🇷 Modelo de dados, documentos entre fases, regras de roteamento, configuração e APIs externas |
| [05 — Infrastructure and deployment · Infraestrutura e deploy](docs/05-infraestrutura-e-deploy.md) | Compose services, local override, environment variables, quotas and cost optimization<br>🇧🇷 Serviços do Compose, override local, variáveis de ambiente, cotas e otimização de custo |
| [06 — Security and privacy · Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Authentication, secrets, containers, LGPD and threats addressed<br>🇧🇷 Autenticação, segredos, contêineres, LGPD e ameaças tratadas |
| [07 — Observability and operations · Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Signals, alerts, runbook and weekly routine<br>🇧🇷 Sinais, alertas, runbook e rotina semanal |
| [08 — Quality and engineering · Qualidade e engenharia](docs/08-qualidade-e-engenharia.md) | Tests per phase, mocks, process and conventions<br>🇧🇷 Testes por fase, mocks, processo e convenções |
| [09 — Decisions and lessons · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | Timeline, ADRs, technical challenges and next steps toward production<br>🇧🇷 Linha do tempo, ADRs, desafios técnicos e próximos passos para produção |
| [10 — The 16 agents · Os 16 agentes](docs/10-agentes.md) | Role, inputs, outputs and model of each agent<br>🇧🇷 Papel, entradas, saídas e modelo de cada agente |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/agentes-marketing-social">⬅️ 📣 <b>HQ Agents</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/matrix-simulacao-de-publico"><b>Matrix</b> 🧪 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | 📍 **🔎 Auditoria SEO, GEO e AEO** |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
