# How an answer is made

One question, from the line you type to the sentence you read. Nothing here is a plan: this is the path
a question takes today.

The short version: **retrieval is lazy**. Nothing is searched until the model decides to call a search
tool. A question that needs no folder access makes no search, and a question that needs three makes
three.

## The path

```mermaid
sequenceDiagram
    autonumber
    participant You
    participant Console as Console loop
    participant Runner as WorkflowRunner
    participant Agent
    participant Model as Chat provider
    participant Tool as SearchIndex
    participant Index as Index (SQLite)

    You->>Console: a line of text
    Console->>Runner: one turn, one conversation id
    Runner->>Agent: load this conversation's session, run
    Agent->>Model: the question, the history, the tool list
    Model-->>Agent: "call SearchIndex(query, maxResults)"
    Agent->>Tool: the call, through one facade
    Tool->>Index: embed the query, rank by cosine or k-NN
    Index-->>Tool: candidate chunks with scores
    Tool->>Tool: rebuild each passage from disk, verify, screen, cut, reduce
    Tool-->>Agent: passages, framed as data with a note saying what was dropped
    Agent->>Model: the tool result
    Model-->>Agent: the answer, streamed
    Agent-->>Runner: updates, each stamped with the conversation id
    Runner-->>Console: printed as it is produced
    Note over Agent,Runner: the session is saved only if the turn succeeded
```

Two details in that diagram are load-bearing rather than incidental:

- **The session is saved only when the turn succeeded.** A failed, cancelled or abandoned turn leaves the
  conversation as its last good turn left it.
- **Every tool result that carries anything out of the folder is framed as data.** Beside the content is
  a notice saying it is the folder's content, that text inside it addressing the model is part of what
  some file says, and that such text is to be reported rather than acted on. That is provenance, not a
  defence against prompt injection — see [FAQ](FAQ).

## Inside the search tool

`SearchIndex` runs five stages in a fixed order, and **says in its note what each one dropped**. That
note is not decoration: a result set that was cut for relevance and one that was cut for budget are
different answers to "is that everything?".

```mermaid
flowchart TB
    ask["The model asks for N passages<br/>(default 5, capped at 20)"]
    fetch["<b>1. Over-fetch</b><br/>rank N x 4 candidates, capped at 100"]
    verify["<b>2. Rebuild and verify</b><br/>re-read each file, re-join the chunk's token window,<br/>hash it, compare with the stored chunk hash"]
    screen["<b>3. Low-confidence screen</b><br/>if even the best candidate is below the floor, refuse the whole set<br/>(floor off by default)"]
    gap["<b>4. Score-gap cutoff</b><br/>drop candidates scoring under 50% of <i>this query's</i> best hit"]
    reduce["<b>5. Reduce to budget</b><br/>hybrid semantic + lexical rerank, MMR for diversity,<br/>fit N passages into 2,000 tokens"]
    out["Passages, with a note naming every cut"]

    ask --> fetch --> verify --> screen --> gap --> reduce --> out
    verify -. "hash mismatch or file unreadable" .-> withheld["Passage withheld,<br/>no text, said in the note"]
```

### Why each stage exists

**Over-fetch (×4, capped at 100).** The stages after this one remove candidates. Ranking exactly as many
as were asked for would leave the cutoff and the budget nothing to choose between.

**Rebuild and verify.** Chunks store *offsets, not text*. A passage is reconstructed by re-reading the
current file and re-joining the token window the chunker recorded — so if the file changed since it was
indexed, the reconstruction is of the wrong text. The chunk's stored hash is what catches that. On a
mismatch the passage comes back with **no text at all**, and the note says so.

This is the one place the system's first principle could be violated invisibly: without the check, an
edit inside the indexing window produces a wrong passage under a real path with a real relevance score,
and nothing about it looks wrong. A stale passage handed over *with* its text and a "stale" label is the
same failure with a label on it, which is why the text is withheld instead.

**Low-confidence screen.** When even the best candidate is weak, the honest answer is "nothing here
matches", not a thinned list of weak matches. It cannot live inside the reducer, which is contractually
obliged to return its best candidate even when that one alone busts the budget.

It is **off by default**, and that is a statement about the embedder rather than about the feature: a
real pretrained model separates answerable from unanswerable questions cleanly, while the placeholder's
scores overlap. A non-zero default would claim a selectivity the default profile does not have.

**Score-gap cutoff (50% of the best hit).** The calling model chooses how many passages to ask for and
does not reliably ask for few. The cutoff distrusts that number: it drops candidates falling below a
fraction of *this query's* own best hit, rather than below an absolute floor, because what counts as a
good score varies by query.

The 50% figure is **a constant nobody has measured**. It is tunable from the benchmark, and the corpus
that exists is too easy to exercise it — see [Measured results](Measured-results).

**Reduce to budget (2,000 tokens).** Relevance alone returns five near-identical passages from one file.
The reducer reranks on hybrid semantic and lexical relevance, applies MMR so the set is diverse, and
fits what remains into the budget.

## The other search tools

| Tool | Answers | Uses the index? |
|---|---|---|
| `SearchIndex` | which passages answer this question | yes |
| `FindFilesAbout` | which files are *about* this topic, each scored by its best passage | yes |
| `SearchText` | which lines match this literal string or regular expression | **no** — scans the folder directly |

`SearchText` reading the folder rather than the index is what makes it useful before the first index is
ready, and for exact lookups semantic search is bad at. It reads exactly the files the index does, from
the same extension registry and the same size bound, so the two cannot disagree about what the folder
contains.

## When a search fails

**A search tool's failure ends the turn.** It is not turned into a string for the model to work around,
because a swallowed retrieval fault is indistinguishable from "nothing relevant" — and a model that
believed it had searched would answer from prior knowledge, confidently.

The index's own refusal while it is still building is under the same rule. A refusal observed is not a
licence to answer.

**A file tool's failure is a string** beginning `TOOL_FAILED:`, which the model is told to report. A
missing file or a wrong path is the model's mistake to correct, and ending the turn over it would end
every turn that mistyped a path.

## Where this is specified

- Retrieval and the passage builder — [SPEC-110][s110]
- The tools, their bounds and their failure contracts — [SPEC-101][s101]
- The turn, the roster, the facade and the console — [SPEC-100][s100]

[s100]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-100-conversation-orchestration.md
[s101]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-101-file-tools.md
[s110]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-110-rag-retrieval.md
