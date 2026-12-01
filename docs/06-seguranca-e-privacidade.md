# 06 — Segurança e privacidade

## Superfície

- Ferramenta interna, executada em Docker Compose; o painel e a API atendem só os operadores do time.
- O sistema **lê** páginas públicas e APIs de terceiros; não escreve em nenhum site nem publica conteúdo.
- O único dado pessoal armazenado é o cadastro dos operadores.

## Autenticação e autorização

| Controle | Como |
|---|---|
| Cadastro restrito | O backend rejeita e-mail fora do domínio corporativo, e uma constraint `CHECK` no banco repete a regra |
| Senha | Hash bcrypt (custo 10); a senha em claro nunca é gravada |
| Sessão | JWT assinado com segredo de ambiente, validade de 7 dias, enviado como Bearer |
| Papéis | Coluna de papel no usuário (padrão `viewer`) e flag de autorização |
| Ações caras | Disparar o pipeline ou um agente (chamadas pagas de LLM) exige JWT válido; criar e alterar tarefas e metas também |

## Segredos

- Todas as chaves (Anthropic, OpenAI, Gemini, Perplexity, Google, Slack, token do OpenClaw, senha do banco, segredo
  do JWT) entram por variável de ambiente.
- `.env` e `.env.local` estão no `.gitignore`; o `.env.example` traz só valores de exemplo.
- O Compose marca senha do banco e segredo do JWT como obrigatórios: sem eles, nada sobe.
- A credencial do Google Sheets é um arquivo de service account referenciado por caminho, fora do código.

## Banco

- Consultas sempre parametrizadas (`$1`, `$2`…), nunca concatenação de strings.
- TLS com validação de certificado quando `DB_SSL=true` (alvo Aurora).
- Erros de conexão do pool são registrados sem derrubar o processo.

## Contêineres

| Controle | Onde |
|---|---|
| Usuário não root (uid 1001) | backend e frontend |
| Sistema de arquivos somente leitura + `tmpfs` | gateway do OpenClaw |
| Configuração montada read-only | gateway do OpenClaw |
| Imagens alpine e dependências só de produção | backend |
| Healthchecks | banco e backend |

## Saída do frontend

O entrypoint que injeta a URL da API no navegador escapa barra invertida, aspas e os sinais de menor e maior antes de
gerar o script, o que impede injeção de JavaScript por variável de ambiente.

## Privacidade (LGPD)

- Não há coleta de dados de alunos, clientes ou leads.
- As perguntas enviadas às IAs são genéricas, sobre cursos e preparação para vestibular, sem dado pessoal.
- O teste de visibilidade só procura a menção à marca e ao domínio nas respostas.

## Ameaças consideradas

| Ameaça | Tratamento |
|---|---|
| Disparo indevido de execuções caras | Rotas de disparo autenticadas; trava contra pipeline concorrente |
| Agente "fora do roteiro" | Agentes coletores sem LLM; analistas com saída validada por contrato; supervisor com decisões fechadas (retry, reroute, fallback, escalate) |
| Resposta malformada do LLM | Parse defensivo; resultado inválido vai para o supervisor; o orquestrador tem pré-relatório determinístico |
| Exposição de chave pelo repositório | Segredos só em variáveis de ambiente, arquivos de ambiente ignorados pelo git |
| Indisponibilidade de um fornecedor de IA | Cada plataforma é chamada isoladamente com timeout de 30 s; falha vira score zero daquela IA, não erro do agente |

## Próximos passos para produção

O MVP foi desenhado para uso interno, na rede local. Antes de expor o sistema, o plano é aplicar o mesmo pacote de
endurecimento já aplicado no ecossistema de agentes de marketing, que compartilha o núcleo (ver
`agentes-marketing-social` neste portfólio).
