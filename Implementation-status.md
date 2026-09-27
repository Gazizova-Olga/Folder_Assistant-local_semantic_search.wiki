# Implementation status

What runs, what does not, and what was deliberately left out. As of **2026-09-27**.

This page exists because "is it finished?" is the wrong question and "which parts work?" is the right one.
The colour-coded diagram of every component lives in
[`docs/diagrams/implementation-status.md`][status]; this is the reading of it.

## In one line

**The whole path from a question to an answer is live**, and so is everything that keeps the index in step
with the folder. What is missing is the HTTP surface and conversations that outlive the process.

```mermaid
flowchart LR
    subgraph live["Live — runs when you start it"]
        direction TB
        l1["Indexing: whole-folder pass, watcher,<br/>reconciler, outbox, dispatcher"]
        l2["The index database, WAL, migrations"]
        l3["Embedding: three embedders, six profiles"]
        l4["Retrieval: two backends, passage<br/>verification, screen, cutoff, reducer"]
        l5["Tools: read, mutation, search,<br/>over one containment guard each"]
        l6["The agent: provider, roster, facades,<br/>the turn, telemetry"]
        l7["The console — ask a question, get an answer"]
    end

    subgraph notbuilt["Not built"]
        direction TB
        n1["conversations.db<br/>— sessions live in memory"]
        n2["GET/DELETE /api/history"]
        n3["GET /api/index/status"]
        n4["OpenAI Responses endpoints + DevUI"]
    end

    subgraph deferred["Deferred, deliberately"]
        direction TB
        d1["A custom web UI"]
        d2["Human-in-the-loop approvals"]
        d3[".doc (legacy binary) extraction"]
        d4["Hybrid lexical recall (FTS5 union)"]
    end
```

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
| **Telemetry** | A structured log line per embed call, per retrieval and per turn, with retrieval and turn metrics at `GET /metrics` for a Prometheus scrape. |

Two dates are worth knowing. **On 2026-09-24 the question side became live end to end** — before that, most
of the retrieval and agent machinery was built and tested but nothing in a running process called it. On
**2026-09-27** provenance framing landed and the default tool grant was narrowed to read-only.

## Not built

| | Why it matters |
|---|---|
| `conversations.db` | Sessions live in memory for the life of the process, so **a conversation does not survive a restart**. It will be a *separate* database from the index, because an index rebuild drops the index schema and history has to survive that. |
| `GET/DELETE /api/history` | No way to read or clear a conversation except by restarting. |
| `GET /api/index/status` | The index's state is visible at `GET /` and in the log, but there is no endpoint to poll for backlog or for the list of files that failed. |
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
| Tests | **842, of which 841 pass and 1 is skipped** (a file symlink needing Developer Mode on Windows). |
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
