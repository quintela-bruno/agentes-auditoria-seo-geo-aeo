# 10 — Os 16 agentes

Cada agente é uma pasta com três arquivos: `SOUL.md` (identidade, critérios de avaliação, formato de saída e
regras), `PROGRESS.md` (estado do último heartbeat) e `index.js` (lógica). Todos se registram no núcleo pelo slug e
são disparados pelo agendador na fase correspondente. Os prompts não são reproduzidos aqui; a tabela descreve o
papel, o que entra, o que sai e o modelo.

## Visão geral

| # | Agente | Fase | Papel | Usa LLM | Modelo |
|---|---|---|---|---|---|
| 1 | crawler | 1 Coleta | collector | não | — |
| 2 | pagespeed | 1 Coleta | collector | não | — |
| 3 | google-search | 1 Coleta | collector | não | — |
| 4 | semrush-reader | 1 Coleta | collector | não | — |
| 5 | seo-onpage | 2 Análise | analyst | sim | Sonnet |
| 6 | seo-tecnico | 2 Análise | analyst | sim | Sonnet |
| 7 | eeat | 2 Análise | analyst | sim | Sonnet |
| 8 | geo | 2 Análise | analyst | sim | Sonnet |
| 9 | aeo | 2 Análise | analyst | sim | Sonnet |
| 10 | schema-markup | 2 Análise | analyst | sim | Sonnet |
| 11 | seo-offpage | 2 Análise | analyst | sim | Sonnet |
| 12 | ia-visibility | 3 Enriquecimento | enricher | sim | 4 IAs testadas + Haiku para os achados |
| 13 | concorrencia | 3 Enriquecimento | enricher | sim | Sonnet |
| 14 | changelog | 3 Enriquecimento | enricher | sim | Sonnet |
| 15 | priorizacao | 4 Síntese | synthesizer | sim (só para explicar) | Sonnet |
| 16 | orchestrator | 4 Síntese | commander | sim | Opus |

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    CR["crawler"] --> AN["7 analistas"]
    PS["pagespeed"] --> TEC["seo-tecnico"]
    GS["google-search"] --> AEO["aeo"]
    SR["semrush-reader"] --> OFF["seo-offpage"]
    AN --> FIND[("achados")]
    CR --> CO["concorrencia"]
    IV["ia-visibility"] --> CO
    IV --> FIND
    CO --> FIND
    FIND --> CH["changelog"]
    CH --> FIND
    FIND --> PR["priorizacao"]
    PR --> OR["orchestrator (Opus)"]
    FIND --> OR
    IV --> OR
    CH --> OR

    class CR,PS,GS,SR,PR app
    class AN,TEC,AEO,OFF,CO,IV,CH ia
    class FIND dados
    class OR destaque
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Fase 1 — Coleta (sem LLM)

### crawler
- **Faz:** busca o HTML de cada página monitorada (timeout de 30 s, User-Agent próprio) e extrai a estrutura com
  cheerio.
- **Entradas:** lista de páginas do arquivo de configuração.
- **Saídas:** documento `raw_data` por página com title, canonical, idioma, todas as meta tags, árvore de headings,
  imagens (src, alt, dimensões, lazy loading), links internos e externos (com `rel`), blocos JSON-LD já parseados,
  scripts do `<head>` (async/defer) e prévia do texto.
- **Falha:** URL com erro é registrada e as demais seguem.

### pagespeed
- **Faz:** consulta o PageSpeed Insights (mobile, categoria performance), uma página por segundo.
- **Saídas:** `raw_data` com score de performance, LCP, INP, CLS, FCP, TTFB, oportunidades com economia estimada e
  elemento do LCP.

### google-search
- **Faz:** consulta a Custom Search API para as palavras-chave primárias de cada página.
- **Saídas:** `raw_data` com os 10 primeiros resultados, posição do domínio da empresa (ou ausência) e presença de
  snippet.

### semrush-reader
- **Faz:** lê do Google Drive os 4 CSVs exportados no domingo por um fluxo n8n.
- **Saídas:** `raw_data` com visão geral do domínio, perfil de backlinks, palavras-chave orgânicas e concorrentes
  orgânicos.
- **Falha:** CSV ausente é registrado; os outros são lidos.

## Fase 2 — Análise (7 especialistas)

Todos recebem os dados do crawler da página (os que precisam recebem também PageSpeed, SERP ou SEMrush), devolvem o
contrato padrão de achado e gravam um documento `findings`. Cada achado traz estado atual, impacto, como corrigir
(com exemplo concreto quando cabe), resultado esperado, esforço e escopo.

| Agente | O que avalia |
|---|---|
| seo-onpage | Title (tamanho, palavra-chave, unicidade), meta description, hierarquia de headings, imagens e alt text, URL, links internos, profundidade do conteúdo, Open Graph |
| seo-tecnico | Meta tags duplicadas, canonical e indexação, Core Web Vitals do PageSpeed, scripts de terceiros bloqueando renderização, performance, segurança e mobile, acessibilidade técnica |
| eeat | Experiência, especialização, autoridade e confiança, com régua YMYL para educação: autoria verificável, credenciais, sinais de confiança, transparência |
| geo | Citabilidade por IA: densidade de fatos verificáveis, citação de fontes externas e de especialistas, conteúdo modular, resposta direta no início, terminologia, frescor, presença da marca como entidade; calcula a nota de citabilidade com base nos critérios da pesquisa acadêmica sobre GEO |
| aeo | Resposta direta, seções de FAQ, estrutura que favorece extração (listas, tabelas), potencial de featured snippet, busca por voz, posição; lista oportunidades de snippet |
| schema-markup | JSON-LD presente, ausente e com problema, contra a lista recomendada por tipo de página (organização, curso, FAQ, breadcrumb, pessoa, avaliação agregada, blog e posts); calcula o Schema Coverage e propõe o bloco corrigido |
| seo-offpage | Perfil e qualidade de backlinks, autoridade do domínio, comparação com concorrentes do segmento, oportunidades de link gap, links de saída da página, menções sem link |

## Fase 3 — Enriquecimento

### ia-visibility
- **Faz:** dispara cada uma das 10 perguntas de teste, em paralelo, para Gemini, ChatGPT, Perplexity e Claude
  (timeout de 30 s por chamada); pontua cada resposta (menção, link, posição, sentimento; máximo 7) e agrega por
  página com os pesos de cada IA.
- **Saídas:** documento `ai_visibility` com score geral, score por plataforma (média, menções, links) e score por
  pergunta; documento `findings` gerado pelo Haiku para páginas com score abaixo de 3.
- **Falha:** IA indisponível ou sem chave conta zero naquela plataforma; o agente continua.

### concorrencia
- **Faz:** para cada página e cada concorrente configurado, compara os dados da página (título, headings, schemas,
  links, imagens, tamanho do texto, visibilidade em IA) com o concorrente, em 10 critérios.
- **Saídas:** achados do tipo "o concorrente faz X que a página não faz, e como implementar"; base do Competitive Gap
  (−10 a +10).

### changelog
- **Faz:** compara os achados da semana atual com os da semana anterior (janela de 7 a 14 dias) e pede ao LLM um
  resumo legível.
- **Saídas:** documento `changelog` com corrigidos, novos e persistentes (com semanas sem correção) e tendência dos
  KPIs; documento `findings` com o resumo.

## Fase 4 — Síntese

### priorizacao
- **Faz:** reúne todos os achados do dia, detecta problemas sistêmicos (mesmo título em 3 ou mais páginas) e calcula
  o Impact Score de cada um por fórmula (impacto 40, esforço inverso 30, escopo 30, mais bônus).
- **Saídas:** documento `prioritization` com a lista ordenada, ranking e esforço acumulado; resumo explicativo
  gerado pelo LLM.

### orchestrator
- **Faz:** junta achados, visibilidade, changelog e priorização do dia; deduplica; calcula por página o SEO Health
  (em código) e lê o AI Visibility; marca problemas que aparecem em 2 ou mais páginas; monta um pré-relatório e pede
  ao Opus a consolidação final (KPIs restantes, resumo executivo, ações prioritárias).
- **Saídas:** `consolidated_report` e `dashboard` (KPIs por página, totais brutos e deduplicados, sistêmicos,
  agentes que contribuíram, resumo do changelog).
- **Falha:** se o Opus falhar, o pré-relatório determinístico é gravado como relatório final, com o motivo
  registrado.

## Supervisor (fora das fases)

Um agente adicional, configurado no OpenClaw, não executa tarefas: recebe a falha de qualquer agente com o trecho do
SOUL e responde com uma decisão estruturada (retry, reroute, fallback ou escalate). Detalhe em
[02-arquitetura.md](02-arquitetura.md#supervisor-de-falhas).
