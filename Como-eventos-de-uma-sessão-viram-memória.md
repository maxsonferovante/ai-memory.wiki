# Como eventos de uma sessão viram memória

Este documento percorre o caminho desde os eventos emitidos por um agente até as páginas de memória do ai-memory. O foco é o fluxo normal de captura por hooks, o tratamento no servidor, a página de sessão e a consolidação opcional com um provedor de linguagem.

## Visão geral

```text
Agente / harness
    │ evento de ciclo de vida
    ▼
Hook local ── filtro e limite de tempo ──► POST /hook (ou spool nativo)
    │                                        │
    │                                        ▼
    │                              parsing, escopo e sanitização
    │                                        │
    │                                        ▼
    └──────────────────────────────── SQLite: sessão + observação
                                             │
                       SessionEnd/checkpoint ├──► página sessions/<id>.md
                                             │
                          LLM configurado ───┴──► job de consolidação
                                                        │
                                                        ▼
                                              páginas Markdown da wiki
```

Há duas formas de memória neste fluxo. **Observações** são registros curtos dos eventos recebidos e servem como evidência operacional. **Páginas da wiki** são o conhecimento organizado e versionado. A wiki em Markdown é a fonte de verdade; o SQLite guarda as observações e mantém os índices necessários para localizar páginas e sessões.

## 1. O agente emite eventos

Um harness compatível chama hooks em pontos específicos do ciclo da sessão. O ai-memory não fica lendo continuamente a tela ou o transcript do agente: recebe os eventos que a integração daquele harness sabe produzir.

Os principais tipos normalizados são:

| Evento | O que costuma representar | Conteúdo possível |
|---|---|---|
| `session-start` | Início de uma sessão | Identidade da sessão, agente e diretório de trabalho; pode também iniciar a consulta de contexto/handoff. |
| `user-prompt` | Envio de uma mensagem do usuário | Texto do prompt, quando o harness o inclui no payload. |
| `pre-tool-use` | Início de uma chamada de ferramenta | Nome/tipo da ferramenta e, conforme o adaptador, argumentos ou metadados selecionados. |
| `post-tool-use` | Fim de uma chamada de ferramenta | Resultado ou trecho do resultado, metadados e indicação de falha quando disponível. |
| `pre-compact` | O contexto está prestes a ser compactado | Um checkpoint do estado anterior à compactação, se o harness fornecer texto. |
| `post-compaction` | A compactação foi concluída | Resumo/checkpoint produzido pelo harness, se disponível. |
| `stop` | Fim de um turno do agente | Metadados do turno e, em alguns adaptadores, um trecho do assistente sujeito a uma política específica. |
| `session-end` | Encerramento da sessão | Razão do encerramento, se fornecida; inicia o caminho de resumo e handoff. |

Adaptadores diferentes podem usar nomes ou estruturas de payload diferentes. O parser aceita aliases conhecidos e converte os eventos para um vocabulário interno fechado. Campos opcionais podem faltar: por exemplo, algumas integrações não enviam o resultado de uma ferramenta ou não têm um evento real de encerramento.

### Envio sem bloquear o agente

Os hooks são projetados para manter o trabalho síncrono curto. Hooks de shell enviam JSON para `POST /hook` com timeout curto. Os comandos nativos `ai-memory hook` podem primeiro gravar eventos em um spool local, com chave idempotente, e entregá-los depois. Para eventos de encerramento, alguns clientes iniciam um processo de drenagem em segundo plano; em ambientes que encerram processos filhos, o envio ocorre dentro de um orçamento limitado.

O servidor não cria uma fila ilimitada no caminho do hook. Se estiver saturado, pode responder `429`; o cliente nativo pode pausar aquele destino e tentar novamente em uma drenagem posterior. O objetivo é evitar que lentidão ou indisponibilidade do servidor paralise a interação com o agente.

Quando uma integração oferece política local de captura por projeto, o filtro pode descartar eventos reconhecidos antes do spool e do envio. Em especial, certos eventos de ferramenta podem ser excluídos por regras do marcador do repositório. Portanto, não se deve presumir que todo evento gerado pelo harness será armazenado.

## 2. O servidor interpreta o evento e resolve o projeto

O servidor recebe o envelope e extrai os campos suportados da estrutura específica do harness. Entre os metadados relevantes estão o agente de origem, o identificador da sessão, o evento, o diretório de trabalho, a ferramenta e a hora informada pelo cliente, quando válida.

O evento é associado a uma coordenada de projeto: workspace, projeto e sessão. A resolução usa os dados fornecidos pelo cliente e as regras do ai-memory, como o diretório de trabalho, o marcador `.ai-memory.toml` e a identidade do repositório. Para chamadas de ferramentas que identificam claramente outro repositório por um caminho absoluto, clientes nativos compatíveis podem atribuir aquela observação ao projeto tocado. Isso não muda a identidade nem o proprietário da sessão.

Escopo importa: os eventos e as páginas ficam associados ao projeto resolvido. O sistema não deve escolher um projeto só porque foi o último usado por outro agente ou outra sessão. Leituras que precisam de um escopo já existente não criam silenciosamente um projeto; a captura autorizada pode resolver ou criar o escopo de escrita conforme as regras de identidade do servidor.

### Idempotência e reenvio

Uma entrega pode ser repetida por timeout, reinício ou recuperação do spool. Para clientes nativos com chave idempotente, o servidor reconhece replays e evita inserir a mesma observação novamente. A chave e a observação são gravadas em conjunto; no caso de um evento de recuperação, a chave também é vinculada à sessão, ao agente, ao tipo de evento e à identidade sanitizada do conteúdo. Assim, uma repetição pode retomar efeitos ainda incompletos sem duplicar a observação.

As garantias de recuperação não significam que todo hook de todo cliente tenha a mesma persistência local. Shell hooks simples dependem do comportamento e das tentativas da própria integração.

## 3. O payload é convertido em uma observação sanitizada

Antes de escrever texto durável, o servidor normaliza o tipo do evento, extrai título e corpo a partir dos campos reconhecidos e aplica o sanitizador. Essa é a fronteira obrigatória entre texto externo e armazenamento: uma `Sanitized<NewObservation>` só pode ser criada depois da sanitização.

O sanitizador procura formatos conhecidos de credenciais — por exemplo, tokens de API, cabeçalhos bearer, chaves de provedores, tokens GitHub/AWS/Slack, credenciais embutidas em URLs, atribuições de variáveis como `*_TOKEN=...` e blocos de chaves privadas. Padrões extras e allowlists podem ser configurados. Também remove certos controles e sequências invisíveis que podem esconder texto ou afetar a exibição em terminal.

Essa proteção é baseada em padrões, não é uma garantia de que todo segredo será reconhecido. Por exemplo, uma sequência aleatória sem formato identificável pode permanecer. A documentação operacional descreve como adicionar padrões próprios e como interpretar allowlists.

O conteúdo também é limitado em tamanho. Como referência atual, prompts e resumos pós-compactação têm limite de 16 KiB na camada de captura; notificações e trechos de ferramentas, 2 KiB. O servidor reaplica os limites para que clientes antigos ou chamadas diretas não os contornem. Depois da remoção de segredos, toda observação durável tem um teto adicional de 16 KiB, medido em bytes UTF-8.

O texto da observação varia por evento. Um evento de ferramenta pode ser reduzido a nome, resultado resumido e metadados selecionados; não é necessariamente a entrada e saída integral da ferramenta. Campos estruturados e metadados também podem ser omitidos ou normalizados.

## 4. Observações e sessão são persistidas no SQLite

Depois da validação e sanitização, o router envia um comando ao escritor do store. O ai-memory usa um ator escritor único para serializar gravações. As observações ficam em `observations`, relacionadas à sessão e ao escopo do projeto; tabelas FTS derivadas permitem busca textual. Metadados da sessão guardam, entre outros dados, agente de origem, início e estado de encerramento.

Esses registros formam um **rastro limitado de eventos capturados**, não um arquivo completo da conversa nativa. O conjunto depende de quais hooks o harness emite, quais campos cada evento contém, políticas de captura, limites de tamanho, sanitização e eventual retenção configurada.

Por padrão, as observações não são apagadas só por terem sido usadas em um resumo. A retenção bruta pode ser configurada; quando habilitada, a poda é condicionada ao estado da sessão e da consolidação para não remover a entrada de um job ainda pendente.

## 5. Fim da sessão: resumo determinístico e handoff

Quando recebe um `session-end` real, o servidor fecha a geração de trabalho da sessão e gera uma página em `sessions/<id>.md`. Essa etapa básica não exige LLM. Ela usa um digest construído com consultas limitadas às observações e heurísticas determinísticas, por exemplo:

- primeiro prompt utilizável como título;
- quantidade de prompts e chamadas de ferramentas;
- ferramentas mais frequentes, quando identificáveis;
- arquivos tocados, quando os eventos de ferramenta os expõem;
- falhas reportadas e razão de encerramento, se disponíveis;
- observações recentes ou representativas, com limites no número de linhas.

A página registra também metadados como `session_id`, agente que originou a sessão e nível episódico. Ela não é uma transcrição verbatim de tudo o que aconteceu. A geração é limitada para que o custo de encerramento não cresça sem limite com sessões longas.

Na mesma operação lógica de encerramento, o sistema registra o estado final e o handoff automático para a próxima sessão/agente. Essa operação é protegida contra duplicatas e reenvios. Se a sessão continuar e receber trabalho novo, o encerramento pode ser refeito para cobrir a geração mais recente de observações.

Se o harness não emitir `session-end`, uma opção é finalizar a sessão explicitamente com o comando apropriado ao agente. Também há configuração para encerrar sessões inativas. Alguns harnesses emitem checkpoints em `Stop` ou em eventos de compactação; esses eventos podem atualizar a página mesmo antes do encerramento final.

## 6. Consolidação com LLM

O LLM é opcional. Sem provedor configurado, o ai-memory continua capturando, indexando e produzindo o resumo determinístico; não faz chamadas implícitas a um modelo.

Com um provedor configurado, o servidor pode agendar jobs de consolidação. Os checkpoints `PreCompact`/`PostCompaction` podem originar jobs mesmo enquanto a sessão ainda está aberta. O job de `SessionEnd` depende da opção `AI_MEMORY_CONSOLIDATE_ON_SESSION_END`; portanto, o encerramento não implica por si só que sempre haverá uma chamada ao LLM.

Um worker limitado processa a fila fora da latência do hook. Ele obtém um lease do job, lê a página da sessão e as observações relevantes, constrói um prompt limitado e chama o provedor. Se a chamada falhar, o job pode ser repetido com backoff; leases vencidos podem ser recuperados após reinício.

Na consolidação, o modelo pode reescrever o resumo como uma narrativa mais útil ou propor/dividir conhecimento em páginas temáticas, conforme o modo de consolidação. As instruções pedem para preservar o idioma predominante do material e relacionar páginas por wikilinks. O conteúdo da sessão e das páginas é tratado como evidência de entrada não confiável: o modelo não deve receber autoridade para alterar as regras de segurança, uso de ferramentas ou saída estruturada do sistema.

O resultado que passa pela validação do pipeline é escrito como Markdown na wiki e indexado no SQLite. Escritas criam versões; quando há divergência de escrita concorrente no mesmo caminho, a versão anterior não deve desaparecer: a cadeia de supersessão mantém o histórico acessível. Algumas páginas reservadas ou fixadas têm regras próprias de atualização.

### 6.1 O que entra na solicitação ao modelo

O consolidator não envia o banco SQLite inteiro nem todo o diretório da wiki. Ele monta uma solicitação `ChatRequest` com um prompt de sistema fixo e uma mensagem de usuário limitada por orçamento de contexto. A solicitação inclui uma projeção ordenada das observações da sessão — com limites por quantidade de eventos, tamanho dos corpos e orçamento total. Em sessões grandes, o contexto é selecionado/resumido pelo projetor; não se deve assumir que cada evento chegou integralmente ao modelo.

Conforme o modo, a mensagem também pode conter:

- o identificador da sessão e a sequência das observações projetadas;
- a página heurística atual, no fluxo de página única;
- títulos já existentes no projeto, para evitar nomes duplicados;
- instruções do projeto, se configuradas;
- snapshots dos `_slots` atuais, no fluxo em lote, para preservar estado/invariantes;
- instruções de formato, vocabulário e caminhos permitidos.

O conteúdo de observações, páginas atuais, instruções de projeto e slots é tratado como dado não confiável dentro do prompt. A mensagem de sistema define a tarefa, a fidelidade à evidência e o contrato de saída. As solicitações usam saída estruturada JSON com schema, um limite de tokens de saída configurado e temperatura baixa (`0.2`).

O conteúdo enviado ao provedor é o texto já sanitizado que chegou às observações ou páginas, ainda sujeito a projeção e truncamento. Portanto, configurar um provedor LLM significa que o contexto selecionado é transmitido a esse provedor para processamento.

### 6.2 O que o modelo deve devolver

Existem dois contratos principais:

**Consolidação de uma página**, usada para reescrever a página daquela sessão, espera um objeto JSON com:

| Campo | Tipo | Regra |
|---|---|---|
| `title` | string | Título da página. |
| `body_markdown` | string | Corpo Markdown; a wiki adiciona o frontmatter separadamente. |
| `tags` | array de strings | 0 a 5 tags curtas, normalmente em `kebab-case`; pode ser vazio. |
| `summary` | string opcional | Uma frase em prosa simples, em uma linha, descrevendo a página; se ausente ou inválida, a wiki deriva o descritor do corpo. |
| `relations` | objeto opcional | Relações tipadas com páginas existentes: `causes`, `fixes` e `contradicts`, cada uma com caminhos de páginas. O caso normal é omitir ou deixar vazio. |

**Consolidação em lote**, usada para compilar de uma a cinco páginas, espera um objeto `ConsolidatedBatch`:

```json
{
  "updates": [
    {
      "path": "decisions/exemplo.md",
      "tier": "semantic",
      "kind": "decision",
      "title": "Título da página",
      "body_markdown": "# Título da página\n\nConteúdo...",
      "summary": "Uma frase sobre o conteúdo.",
      "tags": ["exemplo"],
      "entities": ["sqlite"],
      "relations": {
        "causes": [],
        "fixes": [],
        "contradicts": []
      }
    }
  ],
  "rationale": "Uma frase explicando por que o lote foi produzido."
}
```

Cada objeto de `updates` tem estes campos e vocabulários:

| Campo | Valores e finalidade |
|---|---|
| `path` | Caminho relativo da página. Convenções usuais: `sessions/<id>.md`, `concepts/<slug>.md`, `decisions/<slug>.md`, `gotchas/<slug>.md`, `procedures/<slug>.md`, `_slots/<nome>.md`. Se `kind` for `rule`, o servidor força o destino para `_rules/<slug>.md`. O caminho é normalizado antes de gravar. |
| `tier` | Exatamente `working`, `episodic`, `semantic` ou `procedural`. É uma classificação de temporalidade/reuso da página. |
| `kind` | Exatamente `fact`, `decision`, `gotcha`, `procedure` ou `rule`. Se omitido por uma versão compatível do output, o tipo interno usa `fact` como padrão. |
| `title` | Título legível; se vier vazio, o sistema tenta derivá-lo do H1 do corpo e depois do caminho. |
| `body_markdown` | Conteúdo Markdown da página, sem frontmatter YAML. |
| `summary` | Campo opcional de uma frase simples. Cabeçalhos, listas, repetição exata do título e texto multilinha são descartados como resumo. |
| `tags` | Lista de strings; pode ser vazia. O prompt pede poucas tags curtas. |
| `entities` | Até 10 nomes específicos, de até 64 caracteres, normalizados antes de indexar; por exemplo, tecnologias, crates, componentes e arquivos citados pela página. Pode ser vazio. |
| `relations` | Objeto de formato fechado: somente `causes`, `fixes`, `contradicts`, cada um apontando para caminhos de páginas. Relações sem evidência clara devem ficar vazias. Alvos inexistentes ou inválidos são removidos. |
| `slot_kind` | Só para `_slots/*`: `state` (padrão, estado mutável) ou `invariant` (contexto estável, com maior resistência à reescrita). Não é valor de `tier`. |

O objeto do lote também pode trazer `rationale`, uma frase que explica a razão do lote e pode aparecer na mensagem de auto-commit. A validação usa o schema derivado dos tipos Rust; campos tipados e enumerações evitam aceitar valores arbitrários como `tier: 2`.

### 6.3 Validação do resultado do modelo

Resposta JSON estruturalmente válida ainda passa por checagens antes da gravação. O código normaliza caminhos, deriva título se necessário, rejeita links/rótulos de relação que apontem para páginas não resolvidas e transforma relações aceitas em links tipados. Regras são roteadas para `_rules/`, mesmo que o modelo sugira outro caminho. Atualizações de slots respeitam `slot_kind`; slots `invariant` existentes são protegidos contra reescrita sem contradição direta nas observações. Colisões de títulos da página de sessão também podem receber desambiguação determinística.

Na gravação, o `Wiki::write_page` aplica sanitização de defesa em profundidade ao corpo e às strings do frontmatter, inclusive depois de webhooks de admissão que possam transformar o conteúdo. Assim, texto gerado pelo modelo não contorna o mesmo limite de segredos aplicado a outras escritas.

## 7. Como o Markdown é gravado

O arquivo `.md` dentro da wiki do projeto é a cópia canônica e editável. O escritor segue, em linhas gerais, esta sequência:

1. Confere o caminho e garante que ele pode ser representado de forma portátil e permanece dentro do diretório da wiki daquele projeto.
2. Sanitiza corpo e metadados textuais; executa, se houver, a cadeia de admissão configurada; sanitiza novamente o resultado.
3. Normaliza o frontmatter e completa os campos determinísticos do formato OKF (`type`, proveniência `sources`, `generated.by` e outros aplicáveis). O timestamp `generated.at` só muda quando uma versão nova de conteúdo é gravada.
4. Emite Markdown com frontmatter YAML seguido do corpo Markdown.
5. Substitui o arquivo de forma atômica, preservando snapshot para rollback se a gravação do índice falhar.
6. Na mesma operação de escrita lógica, envia a nova versão ao escritor SQLite. Ele atualiza a página e seus índices derivados (FTS, links, entidades, estado latest e evidências) na transação apropriada.
7. Se houver embedder, gera embedding para essa versão. Falha do embedding é best-effort e não desfaz uma página que já foi persistida.

Uma consolidação em lote usa o caminho de escrita em lote, para aplicar as atualizações como um grupo. Depois da consolidação, a wiki é versionada em Git por um commit automático. O histórico de versões no store identifica qual versão é a atual (`is_latest`) e mantém a anterior ligada por supersessão; não é um overwrite destrutivo.

### 7.1 O que pode aparecer no frontmatter

O YAML varia por tipo de página. Uma página consolidada em lote pode conter algo como:

```yaml
---
title: "Decisão de armazenamento"
tier: semantic
kind: decision
summary: "A decisão adotada para persistência local do índice."
tags:
  - armazenamento
entities:
  - sqlite
relations:
  fixes:
    - gotchas/indice-desatualizado.md
consolidated: true
type: Decision
generated:
  by: process:ai-memory/<versão>
  at: "<instante UTC da versão>"
---
```

Esse é um exemplo ilustrativo, não uma saída fixa. Chaves como `summary`, `tags`, `entities` e `relations` são opcionais quando vazias. O frontmatter pode também carregar atribuição de autor, `pinned`, TTL (`expires_at`/`stale_after`), sessão de origem e outros metadados que o caminho de escrita ou o ator adicionam.

Para uma página de sessão, o frontmatter inclui `session_id`, `agent` e `tier: episodic`; o formato OKF deriva `type: Session Summary` pelo caminho e inclui proveniência da sessão. Para uma consolidação batch, `tier` e `kind` vêm do update validado. O campo `type` OKF é relacionado, mas não idêntico ao campo interno `kind`: por exemplo, `kind: gotcha` resulta em tipo OKF derivado do caminho (`Gotcha` para `gotchas/...`).

O corpo fica depois do delimitador de frontmatter e é Markdown comum. Títulos, parágrafos, listas, blocos de código e wikilinks ficam no corpo; `tags`, `entities`, `tier`, `kind` e relações ficam nos metadados estruturados quando aplicáveis.

## 8. Como a wiki é recuperada

Recuperação e armazenamento usam caminhos diferentes, mas relacionados:

- **Busca normal (`memory_query`)** consulta o índice SQLite derivado dos Markdown para não reler e parsear todos os arquivos em cada pesquisa. O resultado contém título, caminho, snippet e metadados da versão.
- **Leitura completa (`memory_read_page`)** resolve um caminho ou primeiro busca uma página por query; então lê e parseia o arquivo Markdown da wiki. O banco só é fallback quando o arquivo está ausente. Erros de parsing/permissão/corrupção do Markdown são reportados em vez de serem silenciosamente escondidos pelo índice.
- **Edição manual no disco** é percebida pelo watcher, que parseia o arquivo e sincroniza a página e os índices derivados no SQLite.

No padrão single-project, a busca FTS5 ranqueia título e corpo dos Markdown indexados. O caminho híbrido de projeto/scopes pode fundir sinais adicionais por RRF: correspondência de entidades (`entities`), páginas ligadas por wikilinks/relações tipadas, embeddings vetoriais se configurados e evidência textual de observações da sessão. Assim, uma observação pode ajudar a localizar a página de sessão relacionada, enquanto a resposta durável vem da página consolidada.

Por padrão, a busca mostra apenas a versão mais recente e páginas que não expiraram. `include_superseded` permite pesquisar versões históricas; `include_expired` permite incluir páginas vencidas. TTL não é exclusão instantânea: a busca normal as oculta e uma rotina de forget-sweep pode apagá-las. Restringir por projeto/workspace e permissões ocorre antes de devolver resultados.

`memory_query` retorna snippets e metadados, não o Markdown integral. Para abrir o conteúdo completo, use `memory_read_page` com `path` ou `query`. `include_related` na leitura opcionalmente percorre o grafo de links para retornar páginas relacionadas. Se uma página foi recuperada, mas o usuário precisa conferir as evidências brutas da sessão, `memory_read_session_observations` lê as observações sanitizadas daquela sessão.

### 8.1 Metadados e campos que ajudam a busca

| Campo | Como ajuda |
|---|---|
| `title`, corpo Markdown | Alimentam FTS5 e os snippets de busca. |
| `tier`, `kind`, caminho e `pinned` | Atuam como filtros ou ajustes de autoridade/ranking, conforme a consulta. |
| `summary` | Descritor curto usado em listagens e em alguns fluxos de recuperação. |
| `entities` | Índice lexical de nomes de tecnologias, módulos e assuntos específicos. Derivado do frontmatter para permitir reindexação a partir do Markdown. |
| Wikilinks no corpo e `relations` | Criam arestas no grafo de páginas. Tipos de relação possíveis: `causes`, `fixes`, `contradicts`. |
| Embedding | Sinal vetorial opcional, associado a provider/model/dim e ignorado se incompatível com a configuração atual. |
| Observações | Busca de evidência de sessão; pode votar na página `sessions/<id>.md` e, em certas consultas, produzir raw hits. |

Um reindex limpo reconstrói os índices a partir dos arquivos e metadados Markdown. Por isso, edições manuais devem permanecer dentro do formato reconhecido, e o Markdown continua sendo a fonte que pode ser revisada por humanos e versionada em Git.

## 9. Limites importantes

- **Cobertura depende do harness.** Eventos ausentes não podem ser reconstruídos pelo hook.
- **Não é transcript completo.** A captura guarda projeções limitadas de eventos, não necessariamente cada mensagem, resposta ou resultado de ferramenta.
- **Sanitização não é infalível.** Ela reconhece padrões configurados, mas não pode identificar todo segredo arbitrário.
- **Limites reduzem contexto.** Trechos longos são truncados; os campos extraídos variam conforme o adaptador.
- **LLM é condicional.** Sem configuração e sem o tipo de job habilitado, há somente o caminho determinístico.
- **Resumo não valida a verdade.** Uma consolidação organiza evidências capturadas; não prova que uma afirmação da sessão está correta.

## Referências no repositório

- [Arquitetura](ARCHITECTURE.md), seção “Steady-state loop” e tabelas do schema.
- [Instalação e configuração de hooks](install.md), incluindo limites de captura e diferenças entre agentes.
- Implementação do parser de eventos: `crates/ai-memory-hooks/src/payload.rs`.
- Sanitização e limites universais: `crates/ai-memory-core/src/sanitize.rs`.
- Síntese determinística da página de sessão: `crates/ai-memory-hooks/src/synth.rs`.
- Schema de saída e enumerações: `crates/ai-memory-consolidate/src/types.rs`.
- Montagem do contexto/prompt: `crates/ai-memory-consolidate/src/consolidator_oracle.rs` e `src/consolidator.rs`.
- Regras de consolidação e prompts: `crates/ai-memory-consolidate/prompts/`.
- Escrita Markdown, indexação e leitura: `crates/ai-memory-wiki/src/wiki.rs`.
- Busca FTS e sinais híbridos: `crates/ai-memory-store/src/reader.rs`.

## Exemplo ponta a ponta: corrigir um timeout HTTP

Imagine que o usuário pede: “Corrija o timeout do cliente HTTP: está falhando em chamadas lentas.” O agente inspeciona o código, faz uma alteração e encerra a sessão. O diagrama mostra como esse trabalho pode passar dos hooks à wiki e ser encontrado depois.

```mermaid
flowchart TD
    A["1. Usuário envia o prompt<br/>Corrija o timeout do cliente HTTP"]
    B["2. Hook emite user-prompt<br/>sessão, agente e diretório"]
    C["3. Servidor identifica o projeto<br/>normaliza evento e sanitiza texto"]
    D[("4. SQLite<br/>sessions + observations<br/>evento ligado à sessão e ao projeto")]
    E["5. Outros hooks registram eventos disponíveis<br/>ex.: chamadas e resultados de ferramentas"]
    F["6. session-end<br/>encerra a sessão e gera resumo básico"]
    G["7. Página episódica<br/>sessions/&lt;id&gt;.md"]
    H["8. Consolidação LLM opcional<br/>observações projetadas + contexto limitado"]
    I["9. Wiki Markdown<br/>página temática reutilizável"]
    J["10. memory_query<br/>busca nos índices SQLite"]
    K["11. memory_read_page<br/>lê o Markdown completo"]

    A --> B --> C --> D
    D --> E --> F --> G
    G --> H --> I
    I --> J --> K
```

### Evento de entrada

O evento abaixo é ilustrativo. Os nomes e campos variam de acordo com o harness; nem todos os agentes fornecem cada campo.

```json
{
  "event": "UserPromptSubmit",
  "session_id": "sess-42",
  "agent": "codex",
  "cwd": "/workspace/cliente",
  "prompt": "Corrija o timeout do cliente HTTP: está falhando em chamadas lentas."
}
```

O servidor normaliza `UserPromptSubmit` para `user-prompt`, resolve o escopo do projeto e sanitiza o texto antes de persistir. Em termos conceituais, o registro fica ligado à sessão e ao projeto:

```text
sessions:
  session_id = sess-42
  agent      = codex
  project    = cliente

observations:
  session_id = sess-42
  kind       = user-prompt
  title      = prompt do usuário
  body       = Corrija o timeout do cliente HTTP: está falhando em chamadas lentas.
  created_at = horário capturado
```

Esse é um exemplo simplificado dos dados relevantes, não uma representação literal de todas as colunas do schema.

### Encerramento e páginas

Durante o trabalho, outros hooks podem registrar eventos de ferramentas, resultados ou checkpoints, se o agente os emitir e a política de captura permitir. Ao receber `session-end`, o ai-memory gera uma página episódica em `sessions/<id>.md`. O resumo básico não precisa de LLM: usa informações capturadas, como prompts, ferramentas e falhas, dentro de limites definidos.

Quando a consolidação com LLM está configurada e o tipo de job está habilitado, o worker pode enviar ao modelo uma projeção limitada das observações e contexto relevante da wiki. Se a evidência justificar conhecimento durável, o resultado pode virar uma página temática, por exemplo `decisions/http-client-timeout.md`. O modelo não recebe necessariamente todos os eventos da sessão; projeção e limites de contexto podem omitir ou reduzir material.

As páginas são arquivos Markdown na wiki e representam a fonte canônica. O SQLite mantém versões indexadas e sinais de busca. Uma nova versão não apaga silenciosamente a anterior: o histórico fica ligado pela cadeia de supersessão.

### Recuperação posterior

Mais tarde, diante da pergunta “qual decisão tomamos para os timeouts HTTP?”, `memory_query` procura candidatos nos índices SQLite e devolve resultados como título, caminho e snippet. Para obter o conteúdo completo, o agente usa `memory_read_page`, que lê o Markdown da wiki. Se precisar conferir a evidência de origem, `memory_read_session_observations` pode recuperar observações sanitizadas da sessão, dentro dos limites e permissões aplicáveis.

O exemplo não pressupõe que toda sessão gere uma página temática: isso depende dos eventos recebidos, do conteúdo disponível, da configuração de consolidação e da decisão do pipeline/modelo.
