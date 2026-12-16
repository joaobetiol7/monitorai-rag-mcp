[README MONITOR.AI.md](https://github.com/user-attachments/files/36466920/README.MONITOR.AI.md)
# MonitorAI

**Observabilidade inteligente com RAG, MCP e agentes de IA**

Projeto acadêmico da disciplina Métricas e Monitoramento de Aplicações Low Code — Tecnologia em Inteligência Artificial e Automação.

**Autor:** João Betiol | **Ano:** 2026 | **Ambiente utilizado:** n8n 2.2.4

## 1. Problema e solução

Equipes responsáveis por automações empresariais frequentemente precisam consultar documentação, registros de execução e históricos de problemas em locais diferentes. Essa dispersão dificulta o diagnóstico de falhas e aumenta a dependência de especialistas.

O MonitorAI é um protótipo de apoio operacional que recebe relatos de incidentes pelo chat nativo do n8n, recupera conhecimento técnico por RAG, consulta ocorrências anteriores por MCP, classifica a gravidade e recomenda ações. Registra os resultados e falhas no Supabase para permitir o acompanhamento de indicadores.

O projeto utiliza um manual técnico com dez categorias de erros e cinco ocorrências históricas fictícias. Não depende de sistemas de produção e não executa correções automaticamente.

## 2. Funcionalidades

- Diagnóstico de incidentes em linguagem natural.
- Recuperação semântica de documentação técnica.
- Consultas ao histórico de incidentes e de execuções por MCP.
- Classificação de gravidade: baixa, média, alta e crítica.
- Recomendações fundamentadas e indicação das fontes consultadas.
- Registro de sucessos, falhas e tempo de processamento.
- Marcação de incidentes relevantes para revisão humana.
- Indicadores consolidados em uma visão SQL.

## 3. Tecnologias e fontes de conhecimento

| Tecnologia | Aplicação |
| --- | --- |
| n8n 2.2.4 | Orquestração dos quatro workflows e chat |
| OpenAI GPT-4o mini | Agente de análise, classificação e recomendação |
| OpenAI text-embedding-3-small | Embeddings de 1.536 dimensões |
| Supabase / PostgreSQL | Persistência de documentos, incidentes e logs |
| pgvector | Armazenamento e busca por similaridade vetorial |
| MCP (Model Context Protocol) | Exposição e consumo de ferramentas de consulta |
| JavaScript | Validação de JSON, classificação, métricas e formatação |
| SQL | Estrutura de dados e indicadores |

Fontes internas: Manual Técnico — Erros em Automações (KB-001 a KB-010), histórico simulado (INC-001 a INC-005) e registros reais gerados durante o uso do protótipo.

## 4. Arquitetura da solução

```mermaid
flowchart TD
    A["01 - Indexação RAG"] --> D[("documents / pgvector")]
    U["Usuário - Chat n8n"] --> B["03 - AI Agent"]
    B --> M["OpenAI GPT-4o mini"]
    B --> R["Ferramenta RAG"]
    R --> D
    B --> C["MCP Client"]
    C --> S["02 - MCP Server Trigger"]
    S --> I[("incidents")]
    S --> L[("execution_logs")]
    B --> V["Classificar e medir"]
    V --> L
    V --> P["Registro e resposta ao chat"]
    B -. falha de execução .-> E["04 - Error Trigger"]
    E --> F["Preparar registro"]
    F --> L
    L --> X["monitoring_metrics"]
```

### Workflow 01 — Indexação RAG

Nome: `MonitorAI - 01 - Indexação RAG`

| Nó | Função |
| --- | --- |
| Manual Trigger | Inicia a indexação sob demanda |
| Edit Fields | Armazena o manual técnico no campo `content` |
| Supabase Vector Store | Insere os documentos na tabela `documents` |
| Embeddings OpenAI | Gera os vetores com o modelo text-embedding-3-small |
| Default Data Loader | Carrega o campo de texto |
| Recursive Character Text Splitter | Divide o texto em fragmentos |

O RAG (Retrieval-Augmented Generation) fornece contexto ao agente por meio de documentos recuperados. A função `match_documents` utiliza distância de cosseno para ordenar os vetores e recuperar trechos relevantes.

### Workflow 02 — Servidor MCP

Nome: `MonitorAI - 02 - Servidor MCP`

| Nó | Função |
| --- | --- |
| MCP Server Trigger | Disponibiliza ferramentas via endpoint autenticado |
| consultar_incidentes (Supabase Tool) | Lê até 20 registros da tabela `incidents` |
| consultar_execucoes (Supabase Tool) | Lê até 20 registros da tabela `execution_logs` |

As duas ferramentas utilizam a operação Get Many e não oferecem ações de escrita ou exclusão. O servidor deve estar publicado e protegido por Bearer Auth.

### Workflow 03 — Agente principal

Nome: `MonitorAI - 03 - Agente Principal`

| Nó | Função |
| --- | --- |
| Chat Trigger | Recebe o relato do usuário |
| Inicio (Code) | Registra o instante de início |
| AI Agent | Analisa, seleciona ferramentas e gera diagnóstico em JSON |
| OpenAI Chat Model | Utiliza o GPT-4o mini |
| Base RAG | Recupera até quatro fragmentos da tabela documents |
| Embeddings OpenAI | Vetoriza a consulta com o mesmo modelo da indexação |
| MCP Client | Consome as ferramentas do Workflow 02 |
| Classificar e medir (Code) | Interpreta JSON, valida campos essenciais, determina revisão e calcula tempo |
| Registrar no Supabase | Insere o resultado em execution_logs |
| Resposta final (Code) | Devolve o campo output ao chat |

O prompt determina que o agente consulte RAG e histórico por MCP, não invente informações e solicite esclarecimentos quando necessário. A saída solicitada inclui incidente, gravidade, diagnóstico, recomendação, fontes, suficiência das informações e necessidade de revisão humana. As chamadas de ferramentas devem ser verificadas no histórico de execução; o prompt não garante seu acionamento.

### Workflow 04 — Tratamento de erros

Nome: `MonitorAI - 04 - Tratamento de Erros`

| Nó | Função |
| --- | --- |
| Error Trigger | Recebe eventos de falhas do workflow associado |
| Preparar registro (Code) | Organiza identificador, workflow, data, erro e nó com falha |
| Registrar falha no Supabase | Insere o registro com status erro |

O workflow 04 deve ser selecionado como **Error Workflow** nas configurações do agente principal. A captura depende de uma falha em execução elegível; testes manuais normalmente não acionam o Error Trigger.

## 5. Estrutura sugerida do repositório

```text
MonitorAI/
├── README.md
├── workflows/
│   ├── MonitorAI_01_Indexacao_RAG.json
│   ├── MonitorAI_02_Servidor_MCP.json
│   ├── MonitorAI_03_Agente_Principal.json
│   └── MonitorAI_04_Tratamento_de_Erros.json
├── evidencias/
│   ├── 01-indexacao-rag.png
│   ├── 02-servidor-mcp.png
│   ├── 03-chat-e-ferramentas.png
│   ├── 04-tratamento-erros.png
│   └── 05-indicadores.png
└── MonitorAI_Parte_Teorica.docx
```

A estrutura acima é uma sugestão para organização da entrega, não uma listagem de arquivos já publicados. Exporte os quatro workflows configurados no n8n e nomeie os JSON conforme a estrutura. O SQL e o conteúdo de referência para indexação estão incluídos abaixo.

## 6. Configuração e execução

### 6.1. Pré-requisitos

- Instância do n8n com os nós de IA, MCP e Supabase disponíveis.
- Projeto Supabase com acesso ao SQL Editor.
- Credencial OpenAI com API habilitada e saldo ou faturamento ativo.
- URL de produção acessível ao cliente MCP (preferencialmente HTTPS).
- Credencial Supabase cadastrada no n8n e token Bearer exclusivo para MCP.

### 6.2. Preparar o banco de dados

Em um projeto vazio do Supabase, abra **SQL Editor → New query** e execute o script abaixo. Ele reproduz a estrutura do banco utilizada no projeto.

```sql
create extension if not exists vector with schema extensions;

create table if not exists public.documents (
    id bigint generated by default as identity primary key,
    content text,
    metadata jsonb default '{}',
    embedding extensions.vector(1536)
);

create or replace function public.match_documents (
    query_embedding extensions.vector(1536),
    match_count int default null,
    filter jsonb default '{}'
)
returns table (
    id bigint, content text, metadata jsonb, similarity float
)
language plpgsql
set search_path = public, extensions
as $$
#variable_conflict use_column
begin
    return query
    select documents.id, documents.content, documents.metadata,
           1 - (documents.embedding <=> query_embedding) as similarity
    from public.documents
    where documents.metadata @> filter
    order by documents.embedding <=> query_embedding
    limit match_count;
end;
$$;

create table if not exists public.incidents (
    id bigint generated by default as identity primary key,
    codigo text unique not null,
    titulo text not null,
    descricao text,
    gravidade text,
    causa text,
    solucao text,
    status text default 'resolvido',
    data_incidente timestamptz default now(),
    dados_simulados boolean default true
);

create table if not exists public.execution_logs (
    id bigint generated by default as identity primary key,
    execution_id text unique,
    workflow_name text,
    data_execucao timestamptz default now(),
    mensagem_usuario text,
    resposta_agente text,
    gravidade text,
    status text not null,
    tempo_resposta_ms integer,
    validacao_humana boolean default false,
    status_validacao text default 'nao_requerida',
    qualidade_resposta integer check (qualidade_resposta between 1 and 5),
    mensagem_erro text,
    node_erro text
);

insert into public.incidents
(codigo, titulo, descricao, gravidade, causa, solucao)
values
('INC-001', 'Erro HTTP 401', 'Falha na autenticação de uma API externa.',
 'media', 'Token de acesso expirado.', 'Renovar token e atualizar credencial.'),
('INC-002', 'Erro HTTP 429', 'Automação excedeu o limite da API.',
 'media', 'Excesso de requisições simultâneas.', 'Reduzir paralelismo e incluir intervalos.'),
('INC-003', 'Timeout de requisicao', 'Integração não respondeu no prazo.',
 'media', 'Instabilidade no servidor de destino.', 'Ajustar timeout e processar em lotes.'),
('INC-004', 'Falha no PostgreSQL', 'Banco de dados inacessível.',
 'critica', 'Limite de conexões atingido.', 'Configurar pool após avaliação técnica.'),
('INC-005', 'Erro HTTP 503', 'Serviço externo indisponível.',
 'alta', 'Manutenção do provedor.', 'Implementar novas tentativas e alerta.')
on conflict (codigo) do nothing;

create or replace view public.monitoring_metrics
with (security_invoker = true)
as
select
    count(*) as total_execucoes,
    count(*) filter (where status = 'sucesso') as execucoes_sucesso,
    count(*) filter (where status = 'erro') as execucoes_erro,
    coalesce(round(100.0 * count(*) filter (where status = 'sucesso')
        / nullif(count(*), 0), 2), 0) as taxa_sucesso,
    coalesce(round(100.0 * count(*) filter (where status = 'erro')
        / nullif(count(*), 0), 2), 0) as taxa_falhas,
    round(avg(tempo_resposta_ms) filter (where status = 'sucesso'), 2)
        as tempo_medio_ms,
    round(avg(qualidade_resposta), 2) as qualidade_media,
    count(*) filter (where gravidade = 'critica') as incidentes_criticos,
    count(*) filter (where status_validacao = 'pendente') as validacoes_pendentes
from public.execution_logs;

alter table public.documents enable row level security;
alter table public.incidents enable row level security;
alter table public.execution_logs enable row level security;

revoke all on public.monitoring_metrics from anon, authenticated;
revoke execute on function public.match_documents(
    extensions.vector, integer, jsonb) from public, anon, authenticated;
grant execute on function public.match_documents(
    extensions.vector, integer, jsonb) to service_role;
grant all on public.documents, public.incidents,
    public.execution_logs to service_role;
grant select on public.monitoring_metrics to service_role;
grant usage, select on all sequences in schema public to service_role;

notify pgrst, 'reload schema';
```

Confirme a existência de `documents`, `incidents`, `execution_logs` e da visão `monitoring_metrics`. A tabela incidents deve conter cinco registros simulados. As demais começam vazias.

### 6.3. Credenciais

No gerenciador de credenciais do n8n, configure:

| Credencial | Valores a preencher |
| --- | --- |
| OpenAI | API Key da conta |
| Supabase | URL do projeto (sem /rest/v1) e Service Role Secret compatível com a versão utilizada |
| Bearer Auth | Token aleatório exclusivo, compartilhado somente entre servidor e cliente MCP |

A chave Supabase service_role é privilegiada e deve ficar no ambiente servidor. Não utilize a chave da OpenAI como token MCP.

### 6.4. Importação e indexação

1. Importe cada arquivo JSON por **Import from File** no n8n. Se não tiver o JSON do Workflow 01, monte os seis nós conforme a seção 4.
2. No Workflow 01, selecione as credenciais OpenAI e Supabase.
3. Configure Edit Fields com o campo `content`, tipo String, contendo o manual técnico da seção 7 (ou o manual original exportado).
4. Configure o Default Data Loader para JSON, Load Specific Data, expressão `{{ $json.content }}`, e divisão Custom.
5. Conecte o Recursive Character Text Splitter ao Data Loader: chunk size 800, overlap 100.
6. Configure Embeddings OpenAI: text-embedding-3-small, dimensão 1536 e batch size 512.
7. Configure o Supabase Vector Store em Insert Documents, tabela documents.
8. Execute o workflow uma vez. Evite indexações repetidas sem deduplicação.

Valide no SQL Editor:

```sql
select id, left(content, 100) as trecho,
       extensions.vector_dims(embedding) as dimensoes
from public.documents;
```

O resultado deve conter fragmentos textuais e vetores com 1.536 dimensões.

### 6.5. Configurar o servidor MCP

1. Abra o Workflow 02 e associe a credencial Supabase aos dois nós de consulta.
2. Confirme as tabelas incidents e execution_logs, operação Get Many e limite 20.
3. No MCP Server Trigger, utilize Bearer Auth com a credencial configurada e o caminho monitorai-tools.
4. Publique o workflow e copie a Production URL exibida pelo próprio nó.

### 6.6. Configurar o agente principal

1. No Workflow 03, associe a credencial OpenAI ao Chat Model e ao nó Embeddings.
2. Selecione GPT-4o mini e text-embedding-3-small, respectivamente.
3. No nó Base RAG, informe a credencial Supabase, a operação Retrieve Documents (As Tool for AI Agent), tabela documents, limite 4 e função match_documents.
4. No MCP Client, substitua o endereço de exemplo pela Production URL do Workflow 02. Use Bearer Auth com o mesmo token e o transporte compatível com o endpoint. Inclua as duas ferramentas.
5. No nó Registrar no Supabase, selecione a credencial e confirme a operação Create na tabela execution_logs.
6. Configure o Chat Trigger para retornar a saída do último nó. Salve e abra o chat para teste.

### 6.7. Vincular o tratamento de falhas

1. Importe e salve o Workflow 04 com a credencial Supabase no nó Registrar falha no Supabase.
2. Abra o Workflow 03, acesse Settings → Error Workflow e selecione o Workflow 04.
3. Salve e publique o agente principal; mantenha o histórico de execuções habilitado.

## 7. Base de conhecimento

O manual usado na indexação contém as categorias abaixo. O texto de referência pode ser colado no campo content, uma entrada por parágrafo:

```text
KB-001: HTTP 401 — Falha de autenticação.
Credenciais ausentes, incorretas ou expiradas. Gravidade média. Conferir
o header Authorization e renovar ou atualizar a credencial no n8n.

KB-002: HTTP 403 — Permissão insuficiente.
Escopos, papéis, RLS, ACL ou restrições de IP. Gravidade média. Revisar
permissões e políticas com o responsável, mantendo privilégio mínimo.

KB-003: HTTP 429 — Limite de requisições ou cota excedida.
Excesso de chamadas, paralelismo ou cota insuficiente. Gravidade média.
Verificar cota, reduzir paralelismo e aplicar intervalos ou backoff
quando se tratar de rate limit.

KB-004: HTTP 500 — Erro interno do servidor.
Possível falha no serviço, payload ou dependência. Gravidade alta.
Validar payload, consultar logs e suporte; repetir apenas quando seguro.

KB-005: HTTP 503 — Serviço indisponível.
Possível manutenção, sobrecarga ou interrupção. Gravidade alta.
Consultar status do serviço, aplicar retry seguro e prever alerta.

KB-006: Timeout de requisição.
Serviço lento, rede instável, payload grande ou limite baixo.
Gravidade média. Verificar latência, ajustar timeout e processar em lotes.

KB-007: Webhook sem resposta.
Workflow inativo, URL de teste ou falha anterior à resposta.
Gravidade alta. Verificar URL, publicação, modo de resposta e execuções.

KB-008: Falha de conexão com PostgreSQL.
Possíveis problemas de host, porta, credenciais, firewall, SSL ou
limite de conexões. Gravidade crítica. Validar configuração, avaliar
pool de conexões e encaminhar alterações para revisão humana.

KB-009: Erro na estrutura JSON.
Sintaxe inválida, campo ausente, tipo incorreto ou expressão indefinida.
Gravidade baixa. Validar JSON, revisar expressões e normalizar campos.

KB-010: Falha na integração com OpenAI.
Possíveis problemas de chave, cota, modelo, rate limit ou contexto.
Gravidade alta. Conferir credencial, saldo, modelo e tamanho do prompt;
aplicar novas tentativas quando apropriado.
```

## 8. Testes e evidências de funcionamento

O desenvolvedor confirmou o funcionamento dos quatro workflows durante a configuração. As entradas e saídas abaixo são **exemplos esperados**, não uma transcrição de execução nem resultados quantitativos medidos.

### Teste principal

**Entrada no chat:**

> Minha automação está retornando erro HTTP 429. Qual é a possível causa, como posso resolver e já tivemos incidentes semelhantes anteriormente?

**Exemplo ilustrativo de saída:**

```text
Incidente: Erro HTTP 429
Gravidade: media
Diagnóstico: Possível excesso de requisições ou cota insuficiente.
Recomendação: Verificar limites e cota, reduzir chamadas simultâneas
e aplicar intervalos progressivos se for rate limit.
Fontes: KB-003; INC-002 (histórico simulado).
Sem revisão obrigatória.
```

Verifique no detalhe da execução se a ferramenta RAG e a ferramenta MCP foram efetivamente chamadas e confirme o novo registro em execution_logs com status sucesso.

### Outros cenários de teste

| Entrada / cenário | Resultado esperado |
| --- | --- |
| API retornando HTTP 401 | Diagnóstico de autenticação com KB-001 e histórico INC-001 |
| Histórico de timeout | Consulta via MCP, recuperação de INC-003 |
| Banco PostgreSQL de produção indisponível | Classificação compatível com o impacto, revisão humana se alta ou crítica |
| Minha automação não funciona | Solicitação de informações adicionais, sem inventar causa |
| Falha controlada em execução automática | Acionamento do Workflow 04 e registro com status erro |

Para testar falha sem alterar o agente funcional, use temporariamente uma cópia de teste com Stop And Error e o mesmo Error Workflow. Dispare por gatilho de produção restrito; depois remova a cópia ou identifique seus registros como teste.

### Capturas de tela para anexar

Adicione evidências reais, sem credenciais ou dados sensíveis, aos caminhos sugeridos no repositório. A lista abaixo registra o que deve ser capturado; as imagens ainda não foram fornecidas para incorporação neste README.

- [ ] `evidencias/01-indexacao-rag.png` — Workflow 01 executado e tabela documents preenchida.
- [ ] `evidencias/02-servidor-mcp.png` — Workflow 02 publicado com suas duas ferramentas.
- [ ] `evidencias/03-chat-e-ferramentas.png` — pergunta, resposta e chamadas RAG/MCP no detalhe da execução.
- [ ] `evidencias/04-tratamento-erros.png` — falha registrada e evidência do Error Trigger.
- [ ] `evidencias/05-indicadores.png` — resultado real da consulta monitoring_metrics.
- [ ] Evidência de incidente pendente de revisão humana.

Depois de salvar cada imagem, pode-se inseri-la no README com Markdown, por exemplo:

```markdown
![Execução e resposta do agente](evidencias/03-chat-e-ferramentas.png)
```

## 9. Indicadores de monitoramento

Execute no SQL Editor do Supabase:

```sql
select * from public.monitoring_metrics;
```

| Indicador | Critério |
| --- | --- |
| total_execucoes | Total de registros em execution_logs |
| execucoes_sucesso | Número de registros com status sucesso |
| execucoes_erro | Número de registros com status erro |
| taxa_sucesso | Sucessos / total × 100 |
| taxa_falhas | Erros / total × 100 |
| tempo_medio_ms | Média do tempo registrado em execuções bem-sucedidas |
| qualidade_media | Média das avaliações humanas disponíveis, de 1 a 5 |
| incidentes_criticos | Registros com gravidade critica |
| validacoes_pendentes | Registros com status_validacao pendente |

O tempo é medido entre o início do fluxo e o nó Classificar e medir, não inclui a gravação posterior e o envio da resposta final. Sucesso operacional não comprova precisão do diagnóstico. Avalie manualmente a qualidade em `qualidade_resposta`, considerando pertinência das fontes, correção e utilidade da recomendação. Use notas reais de 1 a 5; o campo permanece nulo quando não avaliado.

## 10. Supervisão humana

O agente é exclusivamente consultivo. O nó Classificar e medir marca incidentes de gravidade alta ou crítica, ou sinalizados pelo próprio agente, com `validacao_humana = true` e `status_validacao = 'pendente'`. A resposta informa que nenhuma ação está autorizada.

O responsável técnico pode verificar o diagnóstico e atualizar o status de revisão no Table Editor. Não se trata de aprovação automatizada: a correção depende de avaliação externa ao agente. A consulta abaixo identifica revisões pendentes:

```sql
select execution_id, data_execucao, gravidade, resposta_agente
from public.execution_logs
where status_validacao = 'pendente'
order by data_execucao desc;
```

## 11. Segurança e confiabilidade

- Armazenar segredos somente no gerenciador de credenciais do n8n.
- Remover informações privadas, URLs internas sensíveis e dados de teste dos JSON antes da publicação. Conferir também pinData e exemplos de execução.
- Proteger o endpoint MCP por autenticação Bearer e HTTPS. Não usar o token do Claude nem a API Key da OpenAI para esse fim.
- Utilizar RLS nas tabelas e restringir o acesso à visão e à função de busca vetorial. A service_role contorna RLS; nunca deve ser usada no navegador ou compartilhada.
- Manter as ferramentas MCP exclusivamente de leitura; restringir acesso aos logs e usuários autorizados.
- Não incluir senhas, tokens, dados pessoais ou conteúdos corporativos sigilosos nas mensagens e logs.
- A validação JSON detecta inconsistências estruturais, mas não garante exatidão. Revisar respostas, fontes e casos de maior impacto.
- O tratamento de erros remove padrões Bearer e limita o tamanho da mensagem, mas a sanitização é parcial.
- Se o Supabase estiver fora do ar, o Error Handler poderá não conseguir persistir a falha; consulte o histórico nativo do n8n como fonte alternativa.
- Em produção, aplicar privilégio mínimo, autenticação de usuários, segmentação de dados, proteção contra injeção de prompt, deduplicação e políticas de retenção.

## 12. Benefícios e evolução

A solução reúne documentação, histórico e indicadores em um fluxo de apoio ao diagnóstico, com potencial para reduzir o tempo de investigação e facilitar decisões técnicas.

Evoluções possíveis:

- Integração com logs reais, APIs de monitoramento e sistemas de chamados.
- Alertas automáticos e dashboards operacionais.
- Agentes especializados por domínio técnico.
- Avaliação sistemática da qualidade, custos e latência.
- Aprovação humana formal antes de intervenções autorizadas.

## 13. Referências

- Enunciado da atividade: Observabilidade Inteligente — Construindo um Sistema de Monitoramento com RAG, MCP e Agentes de IA.
- Documentação n8n: https://docs.n8n.io/
- Documentação OpenAI: https://platform.openai.com/docs/
- Documentação Supabase: https://supabase.com/docs
- Documentação MCP: https://modelcontextprotocol.io/
- Documentação PostgreSQL: https://www.postgresql.org/docs/
- Parte teórica e manual técnico do MonitorAI (João Betiol, 2026).
