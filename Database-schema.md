# Database schema

One SQLite database per folder, at `.folderassistant/manifest.db` **inside the folder it describes**, so
the index travels with the folder. Delete the metadata folder and the next run rebuilds it: everything in
here is derived state.

**It does not hold the text of your files.** Chunks store token offsets and a hash; a passage is rebuilt
from the file on disk when it is needed. What it does hold is paths, sizes, timestamps, hashes and
vectors — and a vector is *derived from* your text, not nothing, so the metadata folder deserves the same
handling as the folder it describes.

## The tables

```mermaid
erDiagram
    file_manifest ||--o{ chunk_manifest : "cascade on delete"
    chunk_manifest ||--o{ chunk_vector : "cascade on delete"
    embedding_model_registry ||--o{ chunk_vector : "which space this vector is in"
    embedding_model_registry ||--o| embedding_fit_artifact : "the fit, where there is one"

    file_manifest {
        TEXT file_id PK
        TEXT file_path UK "relative to the folder root"
        TEXT file_hash "SHA-256 of the bytes"
        INTEGER size_bytes
        TEXT modified_utc
        TEXT status "active | deleted"
        TEXT created_utc "nullable: the file's own, not the crawl's"
        TEXT last_synced_hash "nullable: what was last embedded"
        TEXT updated_utc
    }

    chunk_manifest {
        TEXT chunk_id PK
        TEXT file_id FK
        INTEGER chunk_index "unique per file"
        INTEGER token_start
        INTEGER token_end
        TEXT chunk_hash "SHA-256 of the joined chunk text"
        TEXT model_version_id
        TEXT updated_utc
    }

    chunk_vector {
        TEXT chunk_id PK
        TEXT model_version_id PK
        BLOB vector "packed little-endian float32"
        INTEGER vector_dimension
        TEXT updated_utc
    }

    embedding_model_registry {
        TEXT model_version_id PK
        TEXT provider_type
        TEXT model_name
        INTEGER vector_dimension
        TEXT distance_metric "cosine"
        INTEGER is_active_for_write "exactly one row may be 1"
        TEXT activated_utc
    }

    embedding_fit_artifact {
        TEXT model_version_id PK
        TEXT artifact_json "the corpus fit, for lsa-*"
        TEXT created_utc
    }

    outbox {
        INTEGER id PK "AUTOINCREMENT; ordering is by this"
        TEXT file_path "not a file_id: see below"
        INTEGER op_type "upsert | delete"
        INTEGER status "0 pending, 1 in flight, 2 done, 3 failed"
        INTEGER attempts
        TEXT created_utc
        TEXT next_attempt_utc
        TEXT error "the last one, kept"
    }

    schema_version {
        INTEGER id PK "CHECK (id = 1)"
        INTEGER version
    }
```

Under the `-vec` profiles there is additionally one `vec0` virtual table per embedding model, created and
read by the `sqlite-vec` extension. Under `-blob` profiles, `chunk_vector.vector` is scored by cosine in
managed code and no virtual table exists.

## Five design decisions in that diagram

**`chunk_vector` is keyed `(chunk_id, model_version_id)`.** This is the one invariant that cannot be
retrofitted, which is why the schema is created whole rather than grown a table at a time. Two embedding
models can hold vectors for the same chunk at once, so switching embedders does not invalidate what is
stored — the old vectors simply stop being the active ones. A schema grown per feature would have keyed
on `chunk_id` alone, and introducing a second embedder would then mean migrating every vector.

A query vector is compared **only** against vectors sharing its model version. Scoring across embedding
spaces is meaningless, not merely inaccurate.

**Exactly one registry row may have `is_active_for_write` set.** Registering a model activates it and
demotes every other row in the same transaction. Without the demotion, indexing a folder with a second
model leaves two rows both claiming to be active, and nothing downstream can tell which vectors are
current.

**The outbox is keyed on the path, not on a file row.** An operation has to outlive the thing it
describes: a deletion is deliverable precisely when the record it came from is gone. Ordering is by row
id, which is what makes one file's operations run in the order they were queued.

**Two nullable columns are nullable on purpose.** `created_utc` and `last_synced_hash` are null for a row
written before either was recorded — the first because nothing knew it, the second because nothing has
been delivered. A default would state something about that row which nobody knows, and the first reader
would believe it.

**`file_manifest` has one writer of what a row says.** The embedding side writes chunks and vectors under
a row's id and ends a row on a delivered removal — and only while the row still says the file is gone,
read in the transaction that ends it, so a file that came back keeps both its row and its vectors. It has no
statement that could create or update a row.
The foreign key from `chunk_manifest` enforces it — chunks for an id no row carries are refused, not
invented. This is not tidiness: a writer that reads a row, spends a few seconds embedding, then writes
the whole row back silently reverts whatever another writer recorded in between, and the symptom is a
file whose vectors are a version behind with nothing to correct it.

## What the outbox keeps, and for how long

| status | kept |
|---|---|
| pending, in flight | it is work |
| **done** | until a day after it was queued, then discarded at the next quiet moment |
| **failed** | **for good** |

A failed row is the record that a file the folder holds is **not** in the index, and a search quietly not
finding that file is its only other symptom. So nothing ages it out, and nothing depends on anyone having
read it.

## Connection rules

These bite anyone adding code, and each is a real defect that was hit rather than a precaution:

- **Every connection goes through one factory.** `PRAGMA foreign_keys` and `PRAGMA busy_timeout` are
  per-connection and are not persisted — cascading deletes silently do nothing without the first.
- **No shared cache.** On a file-backed database it makes connections share one cache, which faults when a
  handle is finalized while another connection prepares a statement, and it converts contention into a
  lock error for which the busy handler is never invoked — quietly defeating `busy_timeout`.
- **No connection pooling.** The pool handed one `sqlite3` handle to two threads about once in 1,500
  concurrent opens, surfacing as `SQLITE_ERROR` out of `BeginTransaction` rather than `SQLITE_BUSY`. See
  [Measured results](Measured-results) for what turning it off costs.
- **No store runs DDL.** Schema creation lives in one bootstrapper per database, run once before the
  server accepts a request.
- **WAL is set once at creation**, and is the only reason retrieval can read while the indexer writes.
  Its log is reclaimed by a truncating checkpoint at exactly two quiet moments — a whole-folder pass
  finishing, and the outbox going quiet after delivering work — never per write.

## Migrations

The schema is versioned, and a migration is written only when one is actually needed:

| version | what it added |
|---|---|
| 4 | the `outbox` table, plus `created_utc` and `last_synced_hash` on `file_manifest` |
| 3 | vectors as packed little-endian `float32`, replacing `vector_json TEXT` |
| 2 | `embedding_fit_artifact` |
| 1 | baseline |

Version 3 is the only real rewrite, because `CREATE TABLE IF NOT EXISTS` cannot change a column's type.
Vectors are **re-encoded, not discarded**: rebuilding them means re-embedding every chunk, which is the
most expensive thing the system does, and it would strand the stored fit artifact. The whole migration
runs inside the bootstrap transaction — a half-migrated vector table is indistinguishable from a corrupt
one, and there would be no way to tell which had happened.

## A second database, beside this one

Conversation history and session state live in a **separate** `conversations.db`, never in this file. Two
reasons, either enough on its own: an index rebuild drops and repopulates the index schema and history has
to survive that, and the two have opposite access patterns — the index has one writer and many readers,
while conversation state is written on the request path once per turn, where the turn is what would wait.
Configuration naming one file for both is refused at startup.

It holds three tables. `conversation` carries the counter its messages are numbered from, since two turns
of one conversation are not ordered against each other and `MAX(seq) + 1` would have both claim one
position. `message` holds one row per message **as the framework serialized it**, because these rows are
what the model is given on the next turn — a tool call and its result are messages too, and display text
would lose them. `session_state` holds the agent session, keyed by agent and conversation. See
[Implementation status](Implementation-status).

## Where this is specified

- The schema, the connection rules and the migrations — [SPEC-130][s130]
- Why SQLite, and what was rejected — [SPEC-131][s131]
- What is stored and what that means for privacy — [SPEC-920][s920]

[s130]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-130-persistence.md
[s131]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-131-database-options-analysis.md
[s920]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-920-security-and-compliance.md
