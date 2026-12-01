# 03 — Funcionalidades

Catálogo do que o sistema faz, por módulo. O papel de cada um dos 16 agentes está em
[10-agentes.md](10-agentes.md).

## Pipeline semanal

| Etapa | O que acontece |
|---|---|
| Agendamento | Cron `node-cron` toda segunda às 06:00, fuso de São Paulo |
| Fase 1 — Coleta | HTML estruturado das 4 páginas, Core Web Vitals (estratégia mobile), SERP das palavras-chave primárias, dados de backlinks e concorrência orgânica a partir dos CSVs exportados no domingo |
| Fase 2 — Análise | 7 especialistas geram achados no contrato padrão: on-page, técnico, E-E-A-T, GEO, AEO, dados estruturados e off-page |
| Fase 3 — Enriquecimento | Teste de visibilidade em 4 IAs, comparação com concorrentes do segmento e diff com a semana anterior |
| Fase 4 — Síntese | Impact Score por achado, detecção de problemas sistêmicos, deduplicação, KPIs por página, consolidação final e resumo para painel |
| Proteção | Trava contra execução concorrente; falha de agente isolada por fase |

## Contrato de achado

Todo agente que gera achados devolve o mesmo formato (JSON Schema versionado no repositório):

| Bloco | Conteúdo |
|---|---|
| Identificação | agente, página, data e hora |
| Achados | id, severidade (crítico, médio, leve), categoria, título, estado atual, descrição do problema, impacto, como corrigir, resultado esperado, esforço (baixo, médio, alto), escopo (página, seção, site inteiro), Impact Score |
| Contribuição para KPIs | descontos no SEO Health, notas de citabilidade, status de schema, oportunidades de snippet |
| Resumo | total de achados por severidade e prioridade principal |

Há ainda quatro schemas de apoio: saída do crawler, saída do PageSpeed, breakdown de visibilidade em IA e relatório
consolidado (KPIs médios, resumo de achados, lista priorizada, changelog e texto para o Slack).

## Priorização (Impact Score)

- Fórmula determinística, calculada em código: impacto (peso 40), esforço inverso (peso 30) e escopo (peso 30), cada
  um mapeado de 0,3 a 1,0.
- Bônus: +10 se o achado afeta a visibilidade em IA; +10 se o mesmo problema aparece em 3 ou mais páginas
  (sistêmico); +5 quando o achado se apoia em evidência de pesquisa sobre GEO.
- Saída: lista ordenada com posição no ranking e esforço acumulado. O LLM só redige o resumo explicativo; a ordem não
  depende dele.

## Deduplicação (orquestrador)

- Impressão digital do achado: página + categoria + título normalizado.
- Quando dois agentes reportam o mesmo problema: guarda a lista de agentes de origem, mantém o "como corrigir" mais
  detalhado, une as referências de impacto, usa o escopo mais amplo e a severidade mais alta.

## Visibilidade em IA

- Cada pergunta de teste vai em paralelo para Gemini, ChatGPT, Perplexity e Claude.
- Pontuação por resposta (máximo 7): menção da marca (+1), link para o domínio (+2), posição entre as fontes citadas
  (1ª +3, 2ª +2, 3ª +1) e sentimento por heurística de palavras próximas (+1 ou −1).
- Agregação por página (média por plataforma) e score ponderado pelo peso de cada IA.
- Para páginas com score abaixo de 3, o agente pede ao LLM achados com correções de conteúdo.

## API REST

| Método e rota | Função |
|---|---|
| `GET /health` | Status, tempo no ar, última execução, agentes registrados, fases |
| `GET /status` | Estado do pipeline (rodando ou não, última execução) |
| `POST /run` | Dispara o pipeline completo |
| `POST /run/:slug` | Dispara um agente |
| `GET /soul/:slug` | Devolve o SOUL de um agente para o painel |
| `POST /auth/register` | Cadastro restrito ao domínio de e-mail corporativo |
| `POST /auth/login` | Login (JWT de 7 dias) |
| `GET /auth/me` | Dados do usuário logado |
| `GET /api/agents` | Lista de agentes e status |
| `GET /api/tasks`, `POST /api/tasks`, `PATCH`/`DELETE /api/tasks/:id` | Tarefas (herança do núcleo de agentes; usadas para passar dados do crawler aos analistas) |
| `GET /api/tasks/:id/comments`, `GET /api/tasks/:id/documents` | Comentários e documentos de uma tarefa |
| `GET /api/goals`, `POST /api/goals` | Metas (os 6 KPIs) |
| `GET /api/activity` | Feed de atividade |
| `GET /api/token-usage` | Custo de tokens por período |

A API usa JWT e o cadastro é restrito ao domínio corporativo; o pacote de endurecimento para expor o sistema fora da
rede local está entre os próximos passos para produção.

## Painel web

| Área | Função |
|---|---|
| Login e cadastro | Formulários com validação; sessão por JWT |
| Barra superior | Um "pill" por agente com cor de status (ativo, atrasado, erro), botão de disparo individual e botão de leitura do SOUL; botão "Executar agora"; lista das páginas monitoradas |
| Leitor de SOUL | Modal que renderiza o Markdown da personalidade e das regras do agente |
| Feed de atividade | Últimas ações dos agentes e intervenções do supervisor, com atualização periódica |
| Metas | Os 6 KPIs cadastrados como metas |
| Quadro de tarefas | Kanban herdado do núcleo de agentes de marketing |

## Núcleo (core)

| Módulo | Funções principais |
|---|---|
| `heartbeat` | Registrar agente, listar registrados, verificar horário operacional, executar heartbeat com validação e supervisão |
| `router` | Rotear chamada por papel e ação, registrar tokens, fallback para Haiku |
| `llm` | Chamar modelo com retry, calcular custo, expor modelos e preços configurados |
| `supervisor` | Supervisionar falha, validar resultado, fallback local por regras |
| `notifier` | Erro, mudança de status, tarefa para revisão, resumo diário, alerta de custo |
| `db` | CRUD de agentes, tarefas, comentários e documentos; documentos recentes por agente ou tipo; log de atividade; regra de roteamento; uso de tokens; avanço de pipeline |
