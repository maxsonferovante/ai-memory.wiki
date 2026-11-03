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

O resultado aprovado pelo pipeline é escrito como Markdown na wiki e indexado no SQLite. Escritas criam versões; quando há divergência de escrita concorrente no mesmo caminho, a versão anterior não deve desaparecer: a cadeia de supersessão mantém o histórico acessível. Algumas páginas reservadas ou fixadas têm regras próprias de atualização.

## 7. Da captura à recuperação de uma memória

Na busca, o sistema pode consultar as páginas Markdown indexadas e, conforme a configuração, usar também evidência textual das observações para melhorar a classificação de páginas de sessão. A observação continua sendo evidência de origem; o objetivo de longo prazo é que conhecimento útil esteja compilado em páginas estáveis, como decisões, conceitos, procedimentos ou problemas conhecidos.

Uma página de sessão normalmente responde “o que aconteceu naquela sessão?”. Uma página temática deve responder algo mais reutilizável, por exemplo “qual decisão foi tomada e por quê?” ou “como corrigir este problema?”. A consolidação tenta fazer essa passagem, mas a qualidade depende dos eventos capturados, do conteúdo sanitizado, dos limites aplicados e do modelo configurado.

## 8. Limites importantes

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
- Regras de consolidação e prompts: `crates/ai-memory-consolidate/`.
