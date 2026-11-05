# Dados do SQLite e como são usados

O SQLite do ai-memory é o índice operacional e transacional do sistema. Ele guarda observações de sessões e metadados, páginas e índices de busca, além de filas e estado de operações. **Os arquivos Markdown da wiki continuam sendo a fonte de verdade das páginas**: o banco permite pesquisar, autorizar, relacionar e versionar essas páginas sem precisar varrer todos os arquivos a cada consulta.

O arquivo principal fica em `<data_dir>/db/memory.sqlite`, em modo WAL. Um ator escritor serializa as gravações; as consultas usam conexões somente leitura. O esquema é dividido por workspace e projeto, e registros relevantes carregam essa coordenada para impedir mistura acidental entre projetos.

## Categorias de dados

| Categoria / tabelas | O que é armazenado | Como é usado |
|---|---|---|
| `workspaces`, `projects` | Identificadores e nomes de workspaces/projetos, identidade do repositório, preferências de acesso e outras opções do projeto. | Resolve a origem de cada escrita e limita buscas/leitura ao escopo autorizado. O identificador do projeto é a chave de isolamento, não apenas o nome exibido. |
| `sessions` | ID da sessão, agente/harness de origem, projeto, horários de início/fim, proprietário quando aplicável, página-resumo associada e contagem da geração encerrada. | Liga observações à sessão, identifica sessões recentes/abertas, permite retomar trabalho, evita encerramentos duplicados e determina se chegaram eventos novos depois de um fechamento. |
| `observations` | Projeções sanitizadas e limitadas de eventos: tipo, título, corpo, timestamp, sessão, escopo e metadados selecionados. Não é, por padrão, uma transcrição completa. | Dá evidência para resumo/consolidação, timeline da sessão, busca textual de observações e recuperação de contexto bruto. Retenção pode ser configurada. |
| `ingest_keys` e chaves de recuperação | Chaves idempotentes vinculadas ao escopo/evento; as chaves de recuperação também se vinculam à sessão, agente, tipo e identidade sanitizada do evento. | Detecta reenvios de hooks, evitando duplicar observações e permitindo retomar efeitos incompletos após falha. |
| `session_consolidation_jobs` | Sessão, geração de observações, estado do job, lease, tentativas e informações de retry. | Fila durável para consolidação automática. O worker reivindica jobs, repete falhas com backoff e recupera leases vencidos após reinício. |
| `pages` | Uma linha por versão da página: caminho, título, corpo Markdown, frontmatter, tier, estado atual, versão anterior, autor, TTL, saliência e evidência. | Serve como cópia indexada da wiki. Preserva histórico por supersessão; `is_latest` indica a versão usada por padrão nas buscas. A página em Markdown no disco é a fonte canônica. |
| `pages_fts`, `pages_cjk_fts` | Índices FTS derivados de título, corpo e, para CJK, caminho/conteúdo tokenizado em unigramas/bigramas. | Pesquisa textual rápida sem reler todos os arquivos. São índices reconstruíveis; não são fonte de verdade. |
| `observations_fts`, `observations_cjk_fts` | Índices textuais derivados de título e corpo das observações. | Suportam busca de evidência bruta e o fluxo que pode votar pela página de sessão relacionada. |
| `links` | Wikilinks e links Markdown extraídos do corpo/frontmatter, com origem e destino; relações tipadas quando presentes. | Permite percorrer páginas relacionadas e alimentar a busca por vizinhos no grafo. Relações reconhecidas incluem `causes`, `fixes` e `contradicts`. |
| `entities`, `entity_page_links` | Nomes normalizados de tecnologias, componentes, arquivos e assuntos extraídos do frontmatter `entities`, ligados a versões de páginas. | Ajuda a recuperar páginas quando a consulta usa o nome de uma entidade mesmo que o texto da página use outra formulação. É reconstruível a partir dos Markdown. |
| `page_embeddings` | Vetor opcional por versão, acompanhado de identidade do provider, modelo e dimensão. | Sinal semântico na busca híbrida quando embeddings estão configurados. Vetores de outra configuração são ignorados em vez de misturados. |
| `page_evidence` | Evidência de origem por versão, por exemplo, a sessão que produziu uma consolidação. | Mostra de onde a página veio e pode compor indicadores de apoio/recência; não prova a veracidade do conteúdo. |
| `handoffs` | Resumo, próximos passos, questões abertas, sessão de origem/destino, estado e proprietário. | Passa contexto entre sessões/agentes. A aceitação usa estado `open` como guarda para que o mesmo handoff não seja consumido duas vezes. |
| `page_feedback`, `page_access` | Sinais `helpful`, `not_helpful`, `stale`, `wrong`, motivo sanitizado opcional, acessos por operador e saliência derivada. | Ajuda a priorizar retenção e sinalizar páginas para lint/revisão. Feedback não apaga a página. |
| `users`, tokens e grants | Identidades de usuário, credenciais armazenadas em forma protegida, papéis e concessões de acesso ao projeto. | Autentica chamadas e aplica autorização de leitura/escrita. Segredos não devem ser confundidos com conteúdo de memória. |
| `audit_log` | Registro temporal de mutações e eventos administrativos selecionados. | Auditoria operacional e diagnóstico de mudanças. |
| `workstreams`, `managed_runs`, `workstream_native_sessions`, `workstream_events` | Estado opcional de execuções gerenciadas, cursores/leases e eventos visíveis normalizados; os segmentos brutos sanitizados também podem ficar em `raw/workstreams/`. | Permite retomar e deduplicar ingestão de workstreams. É um recurso separado dos hooks de ciclo de vida comuns e não transforma estes hooks em transcript integral. |
| `token_calls`, `session_usage` | Contadores de uso relatados pelo harness/transcript, identidade de respostas nativas e referências limitadas a ferramentas, quando disponíveis. | Relatórios de tokens e sessões. Valores ausentes permanecem desconhecidos, não são inventados como zero. |
| `agent_messages` | Mensagens dirigidas entre coordenadas de projeto, estado de entrega e metadados opcionais. | Caixa de entrada/outbox entre agentes/projetos; mensagens podem ser reivindicadas uma vez, canceladas ou editadas enquanto pendentes. |
| `auto_improve_proposals` e tabelas auxiliares | Propostas de aprendizado/manutenção, snapshots do alvo e eventos de aprovação/rejeição. | Permite revisar alterações sugeridas antes de aplicá-las, conforme a configuração de aprovação. |

Essa lista resume as famílias importantes do esquema; migrações adicionam campos/tabelas conforme novas capacidades são introduzidas.

## O que acontece quando uma página é gravada

1. O caminho e o workspace/projeto são validados.
2. O corpo e as strings do frontmatter passam pelo sanitizador.
3. O Markdown é emitido para o diretório da wiki, com frontmatter YAML e corpo.
4. O arquivo é substituído atomicamente. Se a escrita no store falhar, o caminho de escrita tenta restaurar o snapshot anterior.
5. O ator SQLite insere a nova versão da página e atualiza, na transação de armazenamento, os metadados e índices derivados que dependem dela: FTS, links, entidades, evidências e estado de versão.
6. Quando configurado, o embedding é produzido para a versão nova. Falha de embedding é best-effort: a página já gravada permanece disponível por busca textual.
7. Consolidações criam um checkpoint Git da wiki. Edições diretas no disco são detectadas pelo watcher e reindexadas.

Assim, SQLite não substitui a wiki: ele mantém uma representação pronta para consulta e metadados operacionais. Um reindex pode reconstruir boa parte dos dados derivados a partir dos arquivos Markdown; observações, sessões, handoffs e filas operacionais não são recriados simplesmente reindexando a wiki.

## Como os dados são usados na recuperação

### Busca (`memory_query`)

O servidor resolve primeiro o escopo e as permissões. A busca de projeto combina os fluxos disponíveis: FTS sobre páginas, correspondência de entidades, vizinhos do grafo de links/relações e embeddings opcionais. O fluxo de observações, habilitado por padrão, procura termos nas observações e pode contribuir para ordenar a página de sessão correspondente. Os resultados são fundidos por ranking recíproco (RRF), com ajustes limitados de autoridade/tier conforme a configuração.

Por padrão, a busca retorna somente versões atuais e não expiradas. Snippets, caminho, título e metadados chegam ao agente; não é necessário carregar o arquivo completo de cada candidato. A busca pode ser restringida a um projeto, a uma lista explícita de escopos ou, quando solicitado, ser global. A autorização é aplicada antes de expor resultados.

### Leitura integral (`memory_read_page`)

Quando o agente precisa do texto inteiro, usa caminho exato ou uma busca para selecionar o caminho e então lê/parsa o Markdown no disco. O SQLite serve como fallback apenas se o arquivo estiver ausente; erros de parsing ou permissão não são ocultados como se o banco fosse canônico. A leitura pode incluir páginas relacionadas e indicar se a página expirou. Versões antigas ficam acessíveis quando se pede explicitamente o histórico/supersedidas.

### Evidência da sessão (`memory_read_session_observations`)

Para conferir de onde veio uma afirmação, o agente pode ler observações sanitizadas paginadas de uma sessão. Isso consulta a tabela de observações dentro do escopo e das permissões aplicáveis. A saída é evidência capturada, com limites, e não uma promessa de transcript completo.

## O que não deve ser confundido

- `memory.sqlite` é estado operacional e índice; a wiki Markdown é a fonte de verdade das páginas.
- Índices FTS, entidades e links são derivados dos arquivos/linhas canônicas e podem ser reconstruídos.
- Vetores são opcionais e identificados por provider/model/dimensão.
- O SQLite guarda dados além da wiki, como sessões, observações, handoffs, filas, autorização e auditoria; reindexar Markdown não restaura esses registros.
- Captura de hooks é limitada e sanitizada. O banco não deve ser descrito como cópia integral de cada conversa com o agente.

## Referências do projeto

- [Arquitetura e schema](https://github.com/akitaonrails/ai-memory/blob/main/docs/ARCHITECTURE.md#storage-architecture)
- [Documento: captura e consolidação](https://github.com/maxsonferovante/ai-memory/wiki/Como-eventos-de-uma-sess%C3%A3o-viram-mem%C3%B3ria)
- Implementação: `crates/ai-memory-store/`, `crates/ai-memory-wiki/`, `crates/ai-memory-mcp/`.
