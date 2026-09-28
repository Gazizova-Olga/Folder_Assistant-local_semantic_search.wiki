# Implementation status

What runs, what does not, and what was deliberately left out. As of **2026-09-27**.

This page exists because "is it finished?" is the wrong question and "which parts work?" is the right one.
Below is the colour-coded diagram of every component, followed by the reading of it.

## In one line

**The whole path from a question to an answer is live**, and so is everything that keeps the index in step
with the folder. A conversation outlives the process, `GET /api/history` reads one back, and
`GET /api/index/status` says what the index is doing. What is missing is a browser UI, and resuming a
conversation rather than only reading it.

```mermaid
flowchart TB
    subgraph composition["Composition — Program.cs"]
        direction LR
        root["Composition root<br/>lazy IOptions, startup filter"]
        profiles["CompositionProfiles<br/>6 named bundles; ollama-vec default, loud store fallback to ollama-blob"]
        config["AgentConfig<br/>section FolderAssistant"]
        metrics["GET /metrics<br/>Prometheus exporter"]
    end

    subgraph embedding["Embedding — SPEC-160/161/162"]
        direction LR
        prog["ProgrammableEmbeddingVectorizer<br/>character histogram"]
        lsa["LsaEmbeddingVectorizer<br/>corpus-fitted"]
        ollama["OllamaEmbeddingVectorizer<br/>qwen3-embedding, local, bounded calls"]
        etel["EmbeddingTelemetryVectorizer<br/>Wrap, probe re-exposed"]
    end

    subgraph indexing["Indexing — SPEC-120/121"]
        direction LR
        pass["Whole-folder pass<br/>record, fit, embed, mark delivered"]
        state["IndexState<br/>Building · Ready · Failed, retried"]
        indexer["FolderIndexer<br/>watcher · reconciler · change pipeline · dispatcher"]
        store["FolderIndexStore<br/>one writer of file_manifest + outbox"]
        bridge["RagBridgeVectorizationService<br/>chunks + vectors under the delivered id; unfitted fails"]
        hold["BeginBatch hold<br/>nests, expires"]
    end

    subgraph persistence["Persistence — SPEC-130"]
        direction LR
        boot["FolderDatabaseBootstrapper<br/>manifest.db, WAL, migrations"]
        conn["FolderDatabaseConnection<br/>foreign_keys, busy_timeout, no shared cache, no pool"]
        blob["Blob vector store<br/>chunk_vector"]
        vec["sqlite-vec store<br/>vec0 per model"]
        convboot["ConversationDatabaseBootstrapper<br/>conversations.db, WAL, never the index file"]
        convhist["SqliteChatHistoryProvider<br/>the framework's history seam; serialized messages as rows"]
        convsess["SqliteAgentSessionStore<br/>what is left of a session, per agent and conversation"]
    end

    subgraph retrieval["Retrieval — SPEC-110"]
        direction LR
        cosine["CosineRetrievalQuery"]
        vecq["SqliteVecRetrievalQuery"]
        floor["RelevanceFloor<br/>low-confidence screen"]
        reducer["TokenBudgetContextReducer<br/>hybrid rerank, MMR, score gap"]
        rtel["RetrievalTelemetryQuery<br/>log line + meter"]
        snippet["PassageBuilder<br/>verified against chunk_hash before anything sees it; stale yields no text"]
    end

    subgraph tools["Tools — Phase A, SPEC-101"]
        direction LR
        guard["WorkspacePathGuard<br/>containment, links, hard links, subst, metadata folder"]
        readt["Read tools<br/>InspectDirectory · ReadFile · Retrieve · FindFiles"]
        textsearch["SearchText<br/>index-independent, bounded four ways"]
        about["FindFilesAbout<br/>file-level semantic, same seams"]
        mutate["Mutation tools<br/>Create · Update · ReplaceLines · Delete"]
        extract["Text extraction registry<br/>one source of the extension list; plain text; docx/pdf now registrable"]
    end

    subgraph agent["Agent and orchestration — Phase B, SPEC-100/140"]
        direction LR
        provider["Provider + agent factory<br/>OpenAI-compatible, Azure; NetworkTimeout set; failures as one sentence"]
        facade["Tool facades<br/>file tools non-fatal · search tools fatal · results framed as data"]
        roster["Roster · catalog · registry · routing<br/>default grant read-only; default roster in code; cycles refused at startup"]
        runner["WorkflowRunner / IAgentExecution<br/>turn telemetry inside the execution; sessions in memory"]
        searchidx["SearchIndex tool<br/>over-fetch, verify, screen, cut, reduce; memoized per turn"]
        batching["BatchHoldingAgent<br/>one hold per agent run, nested for delegates; never at a transport"]
        console["Console loop<br/>beside the host; exit stops both; redirected or closed stdin does not"]
    end

    subgraph surface["Conversation and HTTP — Phase C, SPEC-170"]
        direction LR
        history["GET/DELETE /api/history<br/>list, transcript, delete; every cut said"]
        status["GET /api/index/status<br/>read-only, bounded failed sample"]
        responses["OpenAI Responses endpoints + DevUI<br/>SQLite conversation storage, loopback only"]
    end

    subgraph deferred["Deferred, deliberately"]
        direction LR
        webui["Custom web UI"]
        approvals["Human-in-the-loop approvals<br/>IApprovalGate"]
        legacydoc[".doc extraction"]
        hybrid["Hybrid lexical recall<br/>FTS5 union"]
    end

    root --> profiles --> etel
    etel -.-> prog & lsa & ollama
    root --> pass --> indexer
    indexer --> store --> bridge
    pass -.-> state
    bridge --> blob & vec
    blob & vec -.->|"vectors nothing reads"| cosine & vecq
    cosine & vecq --> floor --> reducer --> rtel -.-> metrics
    rtel --> searchidx
    snippet --> searchidx
    guard --> readt & textsearch & mutate & about
    readt & textsearch & about & searchidx & mutate --> facade --> roster --> runner
    provider --> roster
    runner --> batching --> hold
    runner --> console & responses
    roster -->|"ChatHistoryProvider on each agent"| convhist
    runner --> convsess
    history --> convsess
    status --> store
    convhist & convsess --> convboot

    classDef live fill:#1b5e20,stroke:#a5d6a7,color:#ffffff
    classDef defect fill:#8d6e00,stroke:#ffe082,color:#ffffff
    classDef built fill:#e65100,stroke:#ffcc80,color:#ffffff
    classDef planned fill:#37474f,stroke:#b0bec5,color:#ffffff
    classDef deferredCls fill:#263238,stroke:#546e7a,color:#b0bec5,stroke-dasharray:4 3

    class root,config,metrics,profiles,prog,lsa,ollama,etel,pass,state,indexer,store,bridge,hold,boot,convboot,convhist,convsess,history,status,conn,blob,vec,rtel,extract live
    class cosine,vecq,floor,reducer,snippet,guard,readt,textsearch,about,searchidx,mutate,provider,facade,roster,runner,batching,console live
    class responses planned
    class webui,approvals,legacydoc,hybrid deferredCls
```

| Colour | State | Meaning |
|---|---|---|
| green | **Live** | Constructed by the composition root and reached when the application runs. |
| amber | **Live, defect queued** | Runs, and has a numbered item against it in the plan's §5.1 that is not yet landed. |
| orange | **Built but unreachable** | Implemented and covered by tests; no code path in a running process reaches it. Empty since 2026-09-24. |
| grey | **Planned** | No implementation. Its phase and spec are named in the block's subgraph. |
| dashed | **Deferred** | Consciously out of scope until the first push is green; listed so the omission is visible. |

Solid arrows are calls that exist. Dotted arrows are seams that exist on one side only, or
composition without a caller.

That diagram is a **copy** of the one in [`docs/diagrams/implementation-status.md`][status], which is
where it is maintained. If the two disagree, the repository is right.

## Live

| | |
|---|---|
| **Indexing** | The whole-folder pass at startup, then the front end: a debounced watcher, a reconciler every 300 s as the safety net for dropped events, and a durable outbox delivering one changed file at a time with retry and backoff. A writer inside the process reports its own changes rather than waiting to be rediscovered. |
| **The index database** | Files, chunks, vectors, the outbox, the model registry and the fit artifact, in one folder-scoped SQLite file under WAL. |
| **Embedding** | Three embedders behind one seam — a character-histogram placeholder, LSA fitted to your corpus, and a local Ollama model — bundled into six composition profiles with the vector store. Where the Ollama profiles may send text is checked at startup. |
| **Retrieval** | Two backends (`sqlite-vec` k-NN and a managed cosine scan), passage rebuilding verified against the chunk hash, a low-confidence screen, a relative score-gap cutoff, and a token-budget reducer with MMR diversity. |
| **Tools** | Read, mutation and search holders, each over its own containment guard. Every bound is a constant and every cut is reported in the result. No shell-execution tool. |
| **The agent** | One provider family in two shapes (OpenAI-compatible and Azure), an agent factory, tool reflection and facades with two failure contracts, the roster validated whole at startup, and the turn behind the interface every front end talks to. |
| **The console** | The first and only front end: start the application in a folder and ask questions at the prompt. |
| **Conversations** | A conversation’s messages and the agent’s session are kept in `conversations.db`, a second SQLite file beside the index, so a conversation survives a restart. `GET /api/history` lists them and returns one transcript; `DELETE` clears one whole. |
| **Telemetry** | A structured log line per embed call, per retrieval and per turn, with retrieval and turn metrics at `GET /metrics` for a Prometheus scrape. |
| **The HTTP surface, in part** | `GET /` reports the folder and the active profile; `GET /api/index/status` is what to poll while a folder is being indexed — readiness, what is delivered, what is pending, and which files were given up on, with the failed count exact and the list of names a flagged sample. There is still no browser UI. |

Two dates are worth knowing. **On 2026-09-24 the question side became live end to end** — before that, most
of the retrieval and agent machinery was built and tested but nothing in a running process called it. On
**2026-09-27** provenance framing landed and the default tool grant was narrowed to read-only. Later the
same day the conversation database landed with its two writers: a conversation’s messages go through the
framework’s own history seam into `conversations.db`, the agent’s session beside them, so **a conversation
survives a restart**. On **2026-09-28** the endpoints landed: reading and clearing a conversation, and the index status.

## Not built

| | Why it matters |
|---|---|


| OpenAI Responses endpoints + DevUI | **There is no browser UI.** The console is the only front end. If you read otherwise anywhere, that is out of date. |

`GET /` and `GET /metrics` do exist and are live.

## Deferred, deliberately

These are decisions, not a backlog:

- **A custom web UI.** The console carries the demo. It is the one workstream that is new build rather than
  completion.
- **Human-in-the-loop approvals for mutation tools.** Cut from scope; the read/mutation tool split and the
  roster grant are the safety posture instead. If it returns, it returns as one approval gate both tool
  paths converge on, durable, default-deny on timeout.
- **`.doc` (legacy binary) extraction.** No clean managed path. `.docx` and `.pdf` are *registrable* now
  that a rebuilt passage is verified against its chunk hash, but neither is registered yet — today the
  extraction registry reads plain text formats only.
- **Hybrid lexical recall** (an FTS5 union with the vector candidates). Considered and rejected in favour of
  `SearchText` as a separate tool; the reducer's lexical term reranks vector candidates only. It would be
  reopened on benchmark evidence, not on principle.
- **A context budget sized by the model** to the request's complexity. An experiment, not a build item: it
  earns a place only once measured against the constant budget on a labelled corpus.

## Quality gates, as they actually stand

| | |
|---|---|
| Build | **Zero warnings, enforced.** `TreatWarningsAsErrors` with SonarAnalyzer as a global analyzer, so the build fails on any warning. |
| Tests | **896, of which 895 pass and 1 is skipped** (a file symlink needing Developer Mode on Windows). |
| CI | Build and test in Release on `ubuntu-latest` and `windows-latest` for every push and PR. |
| Deliberate suppressions | Four, each carried as a targeted attribute with a written justification on the member, listed together in [`docs/ANALYZER-WARNINGS.md`][analyzer]. |

The warning gate exists because a real defect already hid in the noise: a `Split` overload mis-binding in
the watcher's metadata-folder guard, in a fully green build no test caught.

**Two test suites report green while asserting nothing** if their prerequisites are missing — the Ollama
live tests without a running server, and the `sqlite-vec` backend tests without the native binary. xUnit 2
has no dynamic skip. They are a documented exception, not a pattern: a new test whose fixture cannot be
staged is written to fail.

## Where this comes from

- The colour-coded diagram, block by block — [`docs/diagrams/implementation-status.md`][status]
- What each module is required to do — [`docs/specs/`][specs]
- Designs considered and not built, with the reasoning that rejected them — [`docs/archive/`][archive]

[status]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/diagrams/implementation-status.md
[specs]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/tree/main/docs/specs
[archive]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/tree/main/docs/archive
[analyzer]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/ANALYZER-WARNINGS.md
