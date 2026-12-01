# 09 — Decisões e aprendizados

## Linha do tempo

| Quando | Versão | O que era |
|---|---|---|
| Março de 2026 | v1 | Fluxo n8n: por página, coleta de HTML renderizado, PageSpeed, Search Console e Perplexity; três agentes de LLM de fornecedores diferentes (SEO com Claude Sonnet, GEO/AEO com GPT-4o, E-E-A-T/schema com Gemini) e consolidação com Claude Opus; comparação semana a semana e roadmap de 30/60/90 dias |
| Março de 2026 | v2 | Expansão do mesmo repositório para um ecossistema de 9 projetos de agentes de marketing em n8n (conteúdo, share of voice, testes A/B, jornada do cliente, relatórios, monitor social, landing pages, orquestrador) |
| Abril de 2026 | v3 | Migração para código Node.js sobre o núcleo de heartbeat, roteador e painel do ecossistema de agentes de marketing, com supervisor via OpenClaw |
| Abril de 2026 | v4 (retratada) | Reconstrução completa: os 9 agentes genéricos viram 16 agentes focados em SEO, GEO e AEO, em 4 fases, com contrato único de achado, 6 KPIs e Opus na consolidação |

## Decisões (ADRs resumidos)

### ADR-1 — Sair do n8n para código

- **Contexto:** a v1 resolvia uma página por vez em um fluxo visual, com 3 analistas de LLM. O escopo cresceu para
  muitos especialistas e para regras de negócio (fórmulas de KPI, deduplicação, priorização).
- **Decisão:** reescrever em Node.js, com agentes como módulos registrados num núcleo comum.
- **Efeito:** cada agente tem teste unitário com mocks, contrato versionado e personalidade em arquivo; a lógica
  determinística (KPIs, Impact Score, deduplicação) fica em código revisável.
- **Custo:** perde-se a edição visual do n8n; o n8n continua só onde é melhor (exportação semanal do SEMrush para o
  Drive).

### ADR-2 — Muitos especialistas em vez de poucos generalistas

- **Decisão:** 7 analistas de escopo estreito, mais 4 coletores, 3 enriquecedores e 2 sintetizadores.
- **Por quê:** prompts menores e focados, critérios explícitos por tema e falha isolada (um analista que erra não
  contamina os outros).
- **Trade-off:** mais chamadas de LLM e achados repetidos entre agentes, o que exigiu a deduplicação no orquestrador.

### ADR-3 — LLM só onde há julgamento

- **Decisão:** coletores sem LLM; KPIs e Impact Score por fórmula; LLM para analisar, comparar, explicar e
  consolidar.
- **Efeito:** ranking reprodutível de uma semana para outra e custo previsível. Um teste garante que nenhum coletor
  chama o roteador.

### ADR-4 — Escada de modelos

- **Decisão:** Haiku para gerar achados de visibilidade a partir de números já calculados; Sonnet para análise;
  Opus uma vez por semana na consolidação. Regras numa tabela do banco.
- **Efeito:** o modelo mais caro roda onde a síntese pesa mais, e trocar modelo não exige deploy.

### ADR-5 — Banco como barramento entre fases

- **Decisão:** cada agente grava documentos tipados; a fase seguinte lê por tipo e data.
- **Por quê:** um único processo e uma execução por semana não justificam fila ou broker.
- **Efeito:** tudo que o pipeline produz fica auditável no banco, inclusive para o changelog da semana seguinte.

### ADR-6 — Degradação controlada

- **Decisão:** `Promise.allSettled` por fase, retry com backoff no LLM, fallback Sonnet → Haiku, supervisor com
  quatro decisões e pré-relatório determinístico se o Opus falhar.
- **Efeito:** uma API fora do ar reduz a cobertura daquela semana, mas não zera o relatório.

### ADR-7 — Supervisor com plano B local

- **Decisão:** consultar o OpenClaw para classificar falhas e, se ele não responder, aplicar regras locais (erro
  transitório → retry; erro de dados → fallback com LLM; desconhecido → escalate).
- **Efeito:** o sistema roda localmente com o gateway trocado por um stub, sem perder a recuperação de erros.

## Desafios técnicos e como foram tratados

| Desafio | Tratamento |
|---|---|
| Constraint de modelo do esquema herdado só aceitava dois apelidos | A migração de reconstrução amplia a constraint para os três apelidos e os IDs completos dos modelos |
| Metas do esquema herdado exigiam agente e não tinham alvo numérico | Agente passou a ser opcional e a meta ganhou título, alvo em JSONB e tipo |
| Status `idle` não existia na constraint de agentes | Constraint ajustada na mesma migração |
| Execução local independente do gateway e de portas já em uso | Override do Compose com porta remapeada e stub do gateway |
| Respostas de LLM nem sempre em JSON puro | Parse defensivo; contagem de achados só quando o JSON é válido; resultado bruto preservado |
| Nomes de campo diferentes entre agentes (inglês e português) | Deduplicação e priorização aceitam as duas formas de cada campo |

## Próximos passos para produção (retrato de novembro de 2026)

O MVP roda localmente. O caminho até a produção:

1. **Ligar a coleta à análise no agendador:** criar as tarefas de análise automaticamente ao fim da Fase 1, uma por
   página, com os dados do crawler (a passagem já usa tarefas com metadados).
2. **Entregar as três saídas especificadas:** relatório DOCX, planilha de 5 abas no Google Sheets (templates prontos) e
   resumo semanal no Slack. No MVP, o relatório consolidado fica no PostgreSQL.
3. **Completar a SERP:** trocar a coleta por uma fonte que traga "People Also Ask" e AI Overview, que a Custom Search
   API não devolve, para fechar o Featured Snippet Rate.
4. **Renderizar JavaScript no crawler:** o MVP lê HTML por HTTP simples (a v1 usava um serviço de renderização); o
   passo seguinte é cobrir também o conteúdo montado no navegador.
5. **Refinar a leitura das respostas das IAs:** evoluir a heurística de sentimento e de posição (palavras próximas e
   listas numeradas) para uma classificação mais fina.
6. **Levar à nuvem:** aplicar o pacote de endurecimento do núcleo de marketing antes de expor o painel e subir com
   manifesto de nuvem e esteira de CI/CD.

## Lições

- Especialista estreito + contrato rígido + síntese determinística dá um resultado mais confiável que um prompt
  grande pedindo "audite tudo".
- Medir presença em IA com perguntas fixas e pontuação explícita transforma uma impressão em série histórica.
- Reaproveitar um núcleo de agentes já testado (heartbeat, roteador, painel) encurtou a reconstrução para poucos
  dias.
