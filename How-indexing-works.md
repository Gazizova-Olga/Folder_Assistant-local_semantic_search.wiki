# How indexing works

Two paths keep the index in step with the folder, and they are deliberately different shapes: **one
whole-folder pass at startup**, then **one file at a time, for as long as the process runs**.

They are not the same code because they are not the same problem. A cold start wants to scan everything,
diff it by content hash and write once. An editor saving a file wants a durable, per-file path that
survives a restart and a file being written while it is read.

## Startup

```mermaid
flowchart TB
    start(["Application starts"]) --> boot["Bootstrap the database<br/>schema ensured, WAL set once"]
    boot --> serve["The web host starts listening<br/><i>it never waits for indexing</i>"]
    boot --> pass["<b>Whole-folder pass</b>, once"]
    pass --> record["Record every file through the front end's own comparison"]
    record --> fit{"Corpus-fitted<br/>embedder?"}
    fit -- "yes (lsa-*)" --> fitted["Fit the model to this corpus, persist the artifact"]
    fit -- "no" --> embed
    fitted --> embed["Embed every chunk that has no vector<br/><i>in the active model's space</i>"]
    embed --> ck["Truncating checkpoint: fold the write-ahead log back in"]
    ck --> ready["Index reports <b>Ready</b>"]
    ck --> loops["<b>Start the front end's loops</b>"]

    pass -. "pass fails" .-> failed["Index reports <b>Failed</b><br/>searches refuse; retried on an interval"]
```

Three properties of that diagram are decisions:

- **Indexing runs off the startup path.** The host serves while the first index builds. A first index
  that fails is reported as *failed*, not as *still building*, and retried — the two are different
  conditions and conflating them would drag an expected state into an error rate.
- **The pass runs first and once, never while the loops run.** It embeds against a snapshot of the
  record, and the loops move the record.
- **A front end that cannot start fails the whole attempt**, pass included. A ready index that has
  quietly stopped following the folder is worse than no index.

## Afterwards: the front end

```mermaid
flowchart LR
    subgraph detect["Detecting"]
        watcher["<b>Watcher</b><br/>debounced 750 ms per path,<br/>events folded to their net effect"]
        recon["<b>Reconciler</b><br/>every 300 s, re-scans and diffs by hash"]
        inproc["<b>Write-through</b><br/>a mutation tool reports its own file"]
    end

    subgraph deliver["Delivering"]
        queue[("<b>Outbox</b><br/>one durable row per operation")]
        disp["<b>Dispatcher</b><br/>claims due work, retries with backoff"]
    end

    subgraph embed["Embedding"]
        bridge["Chunk, embed, store vectors"]
    end

    watcher --> queue
    recon --> queue
    inproc --> watcher
    queue --> disp --> bridge
    disp -. "attempt limit reached" .-> dead["Retired <b>failed</b>, with the error,<br/>logged at error level"]
```

### The reconciler is not redundant

Filesystem watching is unreliable in two specific ways, and neither is fixable with a better event:

- **Events are dropped when the OS buffer overflows** — which happens during a burst, exactly when the
  index most needs to keep up.
- **A save is often not a write.** Editors write a temporary file and rename it over the target, so a
  "modification" arrives as a create and a delete of two different paths.

So the change signal is deliberately coarse — a path and one of *created / modified / deleted*, no
content, no byte range — and the consumer re-diffs by content hash before doing any work. The reconciler
is the safety net that heals whatever the watcher missed. **A failed reconcile pass never ends the
loop**, because a loop that stops converging for the life of the process is the one outcome none of this
may produce.

### Settling, and why a scratch file costs nothing

Every raw event restarts a quiet window for its path; a path is published once untouched for the whole
window. Events for one path fold into their net effect:

| pending | then observed | published |
|---|---|---|
| created | modified | created |
| created | deleted | **nothing** |
| deleted | created | modified |
| modified | deleted | deleted |

Two of those rows are decisions. **Created-then-deleted annihilates**: a file written and cleaned up
inside one window never existed as far as anything downstream is concerned — the ordinary shape of a
scratch file, and of the temporary file an atomic save leaves beside its target.
**Deleted-then-created is a modification**, because that sequence *is* save-via-rename.

### Batches: a multi-step edit costs one pass

The quiet window cannot merge writes separated by a caller thinking between them. So whoever knows where
a piece of work ends can say so: a hold suppresses publishing until it is released. Every agent run
holds one, from before the run to after it returns, throws, or its stream is disposed — so an agent that
writes four files costs the index one pass, not four.

A hold **expires after two minutes** whether or not anyone releases it. A hold nobody releases would
otherwise stop the index converging for the life of the process.

### What is never indexed

- The metadata folder (`.folderassistant/`) — the index lives inside the folder it indexes, so
  unfiltered, indexing would cause an event which would cause indexing, with no idle state to settle
  into. The **configured** name is honoured, not the default one.
- `bin`, `obj`, `.git`, `.vs`, `node_modules` — matching the set the scanner skips, so the two walkers
  cannot disagree about what the corpus is. Matching is on a **whole path segment**: a folder called
  `binaries` is an ordinary folder.
- `*.tmp` — the half-written file an atomic save leaves behind.
- Any extension the text extraction registry does not claim.
- Any file over `MaxTextFileSizeBytes` (1 MB by default). A file that grows past the bound leaves the
  index; one that shrinks back is added again.

## What makes a file get re-embedded

**Skipping an unchanged file takes two conditions, not one:** the content hash must match **and** the
active embedding model must already hold vectors for it.

The second condition is what makes switching profiles work. After a switch every file is unchanged, yet
none has a vector in the new model's space — with only the hash check, a re-profiled folder would report
Ready and answer nothing.

Chunking runs on every pass regardless, because the content has already been read and a corpus-fitted
embedder needs the whole chunk set to fit.

## Chunking

A 256-token window stepping forward by 224 (a 32-token overlap), both configurable. A chunk records its
token offsets and a **hash of its text** — never the text itself. That hash is what
[How an answer is made](How-an-answer-is-made) verifies a rebuilt passage against.

Files are hashed as **SHA-256 over the bytes**, not the decoded text: decoding drops a byte-order mark,
and a file with a BOM would otherwise hash differently depending on which writer looked at it.

## Where this is specified

- The whole-folder pass, extraction and chunking — [SPEC-120][s120]
- The watcher, reconciler, outbox and dispatcher — [SPEC-121][s121]
- Embedding, and the three embedders — [SPEC-160][s160], [SPEC-161][s161] (the in-process embedders, LSA included), [SPEC-162][s162]

[s120]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-120-rag-indexing.md
[s121]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-121-file-indexing-front-end.md
[s160]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-160-embedding-module.md
[s161]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-161-embedding-programmable.md
[s162]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-162-embedding-ollama-local.md
