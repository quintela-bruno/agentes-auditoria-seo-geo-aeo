# 01 — Visão geral e escopo

## Contexto

As landing pages de captação de uma edtech disputam atenção em dois lugares ao mesmo tempo:

- **Buscadores clássicos** (Google), onde contam título, meta tags, headings, Core Web Vitals, dados estruturados,
  backlinks e sinais de E-E-A-T.
- **Motores generativos e de resposta** (ChatGPT, Gemini, Perplexity, Claude, AI Overviews), onde contam outros
  sinais: resposta direta logo no início de cada seção, estatísticas verificáveis, citação de fontes, conteúdo
  modular, FAQ e presença da marca como entidade.

Educação é tema YMYL (*Your Money or Your Life*) de risco médio-alto para o Google: a página influencia decisões de
vida, então autoria e credenciais pesam mais.

## Problema

- Uma auditoria completa (SEO técnico, on-page, off-page, dados estruturados, E-E-A-T, GEO, AEO e presença em IA)
  feita à mão leva dias e não se repete toda semana.
- Sem histórico, não há como saber se a correção da semana anterior teve efeito, nem quais problemas são
  sistêmicos (aparecem em várias páginas).
- Uma lista de achados sem priorização não ajuda o time de conteúdo e o time de desenvolvimento a decidir o que
  fazer primeiro.
- "Aparecer na resposta da IA" costuma ser avaliado por impressão, sem medição repetível.

## Objetivos

1. Auditar automaticamente, toda segunda-feira às 06:00 (horário de Brasília), as páginas estratégicas.
2. Cobrir SEO, GEO e AEO com agentes especialistas, cada um com escopo estreito.
3. Medir a visibilidade da marca em 4 IAs generativas com perguntas reais e pontuação reprodutível.
4. Entregar uma lista única, deduplicada e priorizada por **Impact Score** (0–100), com "como corrigir" em cada item.
5. Acompanhar 6 KPIs por página e o diff semanal (corrigidos, novos, persistentes).

## Público

| Público | O que usa |
|---|---|
| Time de SEO e conteúdo | Lista priorizada de correções por página, com estado atual, impacto e passo a passo |
| Time de desenvolvimento web | Achados técnicos (Core Web Vitals, canonical, scripts de terceiros, JSON-LD) |
| Liderança de marketing | KPIs semanais e tendência (setas de evolução) |
| Operador do sistema | Painel web para acompanhar agentes, disparar execuções e ler a personalidade (SOUL) de cada agente |

## Escopo

### Dentro

- 4 páginas monitoradas, por tipo: página do cursinho ENEM, página do cursinho de medicina, página de
  pós-graduação EAD e índice do blog. Lista configurável em um arquivo de projeto (URL, tipo, rótulo, palavras-chave
  primárias, concorrentes por página).
- 10 perguntas de teste em português para as IAs, cada uma ligada às páginas a que se refere.
- Pipeline semanal em 4 fases com 16 agentes (detalhe em [10-agentes.md](10-agentes.md)).
- 6 KPIs por página, com metas de qualidade.
- Persistência de tudo em PostgreSQL (achados, relatórios, atividade, consumo de tokens).
- Painel web com autenticação.
- Supervisor de falhas (retry, fallback, reroute, escalate).

### Fora

- Corrigir as páginas automaticamente: o sistema recomenda, não publica.
- Rastrear o site inteiro: o foco é um conjunto pequeno de páginas de alto valor.
- Produzir conteúdo novo (isso é do ecossistema de agentes de marketing; ver `agentes-marketing-social` neste
  portfólio).
- Coletar dados pessoais: o sistema lê apenas páginas públicas e respostas públicas de IAs.

## KPIs e metas

| KPI | Faixa | Como é calculado | Meta |
|---|---|---|---|
| SEO Health Score | 0–100 | Parte de 100 e desconta 3, 2 ou 1 ponto por achado crítico, médio ou leve | ≥ 70 |
| Content Citability | 0–100 | Resposta direta no início das seções (20), estatísticas (20), fontes externas (20), citação de especialista (20), data visível (10), conteúdo modular (10) | ≥ 60 |
| Schema Coverage | 0–100% | Schemas implementados corretamente ÷ schemas recomendados para o tipo de página | ≥ 80% |
| Featured Snippet Rate | 0–100% | Palavras-chave com presença em snippet, PAA ou AI Overview ÷ total monitorado | ≥ 30% |
| AI Visibility Score | 0–7 | Média ponderada da pontuação em Gemini (0,35), ChatGPT (0,30), Perplexity (0,20) e Claude (0,15) | ≥ 3,0 |
| Competitive Gap | −10 a +10 | Soma de 10 critérios contra concorrentes do segmento (+1 melhor, −1 pior, 0 empate) | ≥ +2 |

As metas são parâmetros de qualidade do próprio sistema, cadastradas como "goals" no banco.

## Requisitos

### Funcionais

- Disparo semanal por cron e disparo manual (pipeline completo ou um agente).
- Contrato JSON único para todo agente que gera achados.
- Deduplicação de achados repetidos entre agentes, mantendo o mais detalhado e a severidade mais alta.
- Priorização determinística e reprodutível.
- Comparação com a semana anterior.
- Registro de custo por chamada de modelo.

### Não funcionais

- Uma falha de agente não pode derrubar a fase nem o pipeline.
- Agentes de coleta não usam LLM (custo zero de token e resultado determinístico).
- Execução local completa com Docker Compose.
- Testes sem chamada real a nenhuma API externa.
- Saída em português do Brasil.
