# Choosing an embedding profile

A **composition profile** is a single setting that bundles three things together: the embedder, the vector
store, and the retrieval strategy. They are bundled because a mismatched combination — a lexical query
against a neural-embedded store, or a reader looking in one table while the writer fills another — should
not be expressible at all.

```json
"FolderAssistant": { "Profile": "ollama-vec" }
```

## The decision

```mermaid
flowchart TB
    q1{"Can you install<br/>Ollama?"}
    q1 -- yes --> q2{"On Windows ARM64,<br/>or Alpine / musl Linux?"}
    q1 -- no --> lsa["<b>lsa-vec</b><br/>in-process, fitted to your folder.<br/>Well ahead of the placeholder,<br/>well behind a pretrained model."]
    q2 -- no --> def["<b>ollama-vec</b> — the default.<br/>Leave the setting alone."]
    q2 -- yes --> blob["<b>ollama-blob</b><br/>same embedder, same results,<br/>brute-force store. The application<br/>picks this itself if you leave<br/>the default, and says so."]
    lsa -. "and if sqlite-vec has no binary<br/>for your platform" .-> lsablob["<b>lsa-blob</b>"]
```

`programmable-vec` and `programmable-blob` exist and **should not be chosen**. The embedder is a character
histogram — a deterministic floor with no semantics, used to test the machinery around it. It retrieves at
chance. See the numbers below.

## The six profiles

| Profile | Embedder | Retrieval | Needs |
|---|---|---|---|
| `ollama-vec` **(default)** | `qwen3-embedding:0.6b` via Ollama | `sqlite-vec` k-NN | Ollama running, on a covered platform |
| `ollama-blob` | `qwen3-embedding:0.6b` via Ollama | cosine, managed code | Ollama running |
| `lsa-vec` | LSA, fitted to your corpus, in-process | `sqlite-vec` k-NN | nothing, on a covered platform |
| `lsa-blob` | LSA, fitted to your corpus, in-process | cosine, managed code | nothing |
| `programmable-vec` | character histogram (placeholder) | `sqlite-vec` k-NN | nothing |
| `programmable-blob` | character histogram (placeholder) | cosine, managed code | nothing |

**The name has two halves, and they decide different things.** The first is the embedder, which decides
whether the right passage is found at all. The second is the store, which decides how long that takes:
`-vec` uses the native `sqlite-vec` extension for k-NN, `-blob` stores vectors as BLOBs scored by cosine
in managed code. **Two profiles with the same first half return the same results.**

## What each embedder can actually do

**Programmable** — a character histogram. No semantics whatsoever. It exists so the machinery can be
tested deterministically and offline, and it is the reason the low-confidence screen ships switched off:
its scores for answerable and unanswerable questions overlap.

**LSA** — fitted to *your* corpus at first index, and it captures weak synonymy within it. Genuinely
useful, and it is the profile to name where nothing can be installed. Two consequences of being
corpus-fitted are worth knowing before you choose it:

- **The fit is taken once and kept.** A folder that grows a great deal keeps its early fit until you
  delete the metadata folder. A refit policy is not built.
- **An empty folder cannot be fitted.** Its index reports `Failed` and is retried on the interval until
  the folder has text in it. A corpus below the pruning floor keeps its whole vocabulary rather than
  failing.

**Ollama** — a real pretrained model served on your machine, and **the only one that can retrieve a
passage sharing none of the query's words**. It is also the only one that opens a socket, which is why
"offline by construction" here is a property of *which profiles exist* rather than of a setting.

Where it may send text is checked rather than assumed: `Indexing:OllamaEndpoint` must be an absolute
http(s) URL on a loopback address, or the application **stops at startup** naming the setting.
`Indexing:AllowRemoteEmbeddingEndpoint` is the opt-out, logged at warning on every start and reported by
`GET /` for as long as it is set. The check is textual — no name resolution, because resolving is a
network call at startup asserting something that can change under it — so your own machine's hostname is
refused like any other name.

## The measured difference

From the 20-document curated benchmark, 22 hand-labelled queries worded to avoid the distinctive
vocabulary of the document they should find. Measured 2026-09-16 on Windows 10.0.26200, x64, 8 logical
processors.

| Profile | dim | Recall@1 | Recall@5 | MRR@10 | Mean query |
|---|---:|---:|---:|---:|---:|
| `programmable-*` | 64 | **0 %** | 14 % | 0.105 | 0.2–0.7 ms |
| `lsa-*` | 20 | **18 %** | 45 % | 0.334 | 0.1–0.5 ms |
| `ollama-*` | 1024 | **95 %** | 100 % | 0.977 | ~174 ms |

The gap between the placeholder and a pretrained model is the whole reason the default is what it is. See
[Measured results](Measured-results) for the full tables, indexing cost, and the three-language run.

## The one fallback, and its limits

**A named profile that is unknown or unavailable on your platform is a startup failure, never a
substitution.** If you write `ollama-vec` and the native store has no binary for your platform, the
application stops.

The single exception applies to the **unnamed default only**, is a *store* fallback, and is never silent:
where `ollama-vec` cannot load its native extension, `ollama-blob` runs instead — same embedder, same
embedding space, same results, slower on large folders. It is logged at warning at startup and `GET /`
reports it with a note saying which profile was wanted.

**A fallback never changes the embedder.** If Ollama is absent, nothing runs in its place: the startup
probe fails the index with a message saying so, and searches refuse until it is there. A substitute
embedder would answer from a different embedding space, plausibly and worse, with no way for anyone to
tell.

The two platforms without a `sqlite-vec` binary are **Windows on ARM64** and **musl-based Linux** such as
Alpine. Ubuntu, Debian, Fedora and the other glibc distributions run the default as-is, on x64 and arm64.

## Switching profiles later

Safe, and cheaper than it looks. Existing vectors are not invalidated — they stop being the *active* ones,
because vectors are keyed by model version. What the switch costs is re-embedding: every file's content
hash still matches, but none has a vector in the new model's space, so all of them are embedded again.
Switching back is nearly free, because the old vectors are still there.

`lsa-*` persists its fit under its own model version, never the placeholder's.

## Where this is specified

- The profiles and the offline rule — [SPEC-000][s000]
- The embedding seam and the model registry — [SPEC-160][s160]
- The in-process embedders and the LSA fit — [SPEC-161][s161]
- Ollama, the endpoint check and the deadlines — [SPEC-162][s162]

[s000]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-000-system-concept.md
[s160]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-160-embedding-module.md
[s161]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-161-embedding-programmable.md
[s162]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-162-embedding-ollama-local.md
