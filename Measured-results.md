# Measured results

Numbers, with the tree and the machine that produced them. Two rules apply to everything on this page and
are worth stating up front, because they are why these figures can be trusted at all:

1. **A number belongs to the tree that measured it.** Nothing here is carried forward from an earlier
   version. When a change affects a figure, both sides are re-measured on the tree that produced them.
2. **A green test run proves nothing unless you know what it covered.** Several instruments here return
   immediately unless an environment variable is set, and the Ollama suites return early without a running
   server. They are measuring instruments, not assertions.

The reports of record live in [`docs/benchmarks/`][bench]. This page reads them.

## Retrieval accuracy — the curated corpus

20 hand-written documents, 22 hand-labelled queries. **Each query is worded to avoid the distinctive
vocabulary of the document it should find**, so ranking it correctly takes meaning rather than shared
words. Measured 2026-09-16, Windows 10.0.26200, x64, 8 logical processors.

| Profile | dim | Recall@1 | Recall@3 | Recall@5 | MRR@10 | Index (ms) | Mean query (ms) | DB |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `programmable-blob` | 64 | 0 % | 5 % | 14 % | 0.105 | 47 | 0.2 | 108 KB |
| `lsa-blob` | 20 | 18 % | 36 % | 45 % | 0.334 | 123 | 0.1 | 300 KB |
| `ollama-blob` | 1024 | 95 % | 100 % | 100 % | 0.977 | 13,203 | 173.9 | 192 KB |
| `programmable-vec` | 64 | 0 % | 5 % | 14 % | 0.105 | 52 | 0.7 | 400 KB |
| `lsa-vec` | 20 | 18 % | 36 % | 45 % | 0.334 | 72 | 0.5 | 424 KB |
| `ollama-vec` | 1024 | 95 % | 100 % | 100 % | 0.977 | 11,983 | 175.0 | 4,244 KB |

Read it as three results:

- **The placeholder retrieves at chance.** Recall@1 of 0 % is not a bad score, it is the absence of
  semantics. This is why it is not a default and not a fallback.
- **Accuracy is the embedder's, entirely.** Each embedder scores identically under both stores, which is
  the point of the `-vec` / `-blob` split: **the store changes latency and disk, never results.**
- **`-vec` costs disk at this scale.** 4,244 KB against 192 KB for `ollama` — the k-NN index. At twenty
  documents the brute-force scan has nothing to beat; the native store earns its keep on large folders.

The same six profiles on **Ubuntu 24.04.5 LTS**, same corpus, same instrument, same day: identical
accuracy in every row, query latency within noise (`ollama-vec` 178.2 ms against 175.0 ms). Accuracy is a
property of the embedder, not the operating system.

## Retrieval accuracy — three languages, through the tool the agent calls

Measured 2026-09-24. `ollama-vec`, `qwen3-embedding:0.6b`, **CPU-only** (no GPU on this machine).

This is the only instrument that measures **through `SearchIndex`** rather than the ranking underneath it,
so the over-fetch, the passage rebuild and its hash check, the screen, the score-gap cutoff and the budget
reduction are all inside the number.

146 generated files: 12 topics in **English, Russian and Turkish** across all 31 extensions the registry
claims; 130 labelled documents, 144,420 tokens; file sizes computed from the real chunk rule so 66 files
end exactly on a chunk boundary and 64 leave a short one. 48 labelled queries.

| Question asked in | Recall@1 | Recall@3 | MRR | queries |
|---|---:|---:|---:|---:|
| Russian | 100 % | 100 % | 1.000 | 12 |
| Turkish | 92 % | 92 % | 0.917 | 12 |
| English | 73 % | 91 % | 0.818 | 11 |
| cross-lingual | 92 % | 100 % | 0.962 | 13 |
| **all** | **90 %** | **96 %** | **0.927** | **48** |

**Query latency p50 151 ms, p95 215 ms** — almost all of it embedding the question.

**English scores lowest, and not because English retrieves worse.** Three of the five misses are
same-topic documents *in another language* ranking first, which per-language labels count as wrong. One is
a genuine ambiguity. One is a short, contentless edge file ranking second — the short-document effect
worth watching on a real folder.

**What this corpus does not prove**, stated because the number invites the opposite conclusion: 12 distinct
meanings across 130 files measures "found a document about the right topic", not discrimination among 130
subjects, and the prose is short declarative sentences.

### The first run of this scored zero

Recall@1 of 0 % in every language, with nothing about the embedder different from the 90 % run. Three
faults, all in the corpus and its labels: the generator script sat inside the folder it generated (making
it the most topic-dense document there, so it ranked first for all 48 queries); the labels named one
nominated file per topic while the same text sat in a dozen others; and the round-robin gave each topic
exactly one language, so a Russian question had one in-language document in the whole corpus.

Kept on this page because it is the most useful thing the run produced: **a retrieval benchmark can be
wrong in ways that look exactly like a broken embedder.**

## Indexing cost

The 20-document corpus, from nothing — database creation and first index charged separately, because one
is schema creation and the other is almost entirely embedding. Measured 2026-09-16, Windows.

| Profile | Database (ms) | First index (ms) | Chunks | Per chunk (ms) |
|---|---:|---:|---:|---:|
| `programmable-blob` | 8 | 36 | 20 | 1.8 |
| `lsa-blob` | 8 | 69 | 20 | 3.5 |
| `ollama-blob` | 8 | 12,006 | 20 | **600.3** |

On the multilingual corpus, CPU-only: **682 chunks in 2,721 s — about 4.0 s per chunk.** Re-indexing after
changing five files: **14 s, 9 vectors re-embedded.**

That last line is the unchanged-file rule working: content hash matched and the active model already held
vectors, so only the rewritten files were embedded again.

**A chunk costs what its model tokens cost, not a flat amount.** On full 256-token windows: **2.1 s for an
English chunk, 4.3 s for a Russian one**, 3.0 s per chunk over a mixed batch of sixteen. Cyrillic spends
more tokens per word.

This is why the embed deadline is 600 s rather than the 120 s it shipped with. The old figure was not wrong
about its own corpus — 600 ms per chunk, measured on 20 short English documents whose chunks sit well below
a full window — but a window of 64 mixed chunks is about 190 s of work, so **a Russian or Turkish folder
could not be indexed at all** under a 120 s deadline. The startup probe was given its own, shorter deadline
(30 s) at the same time: a server that accepts a connection and then says nothing would otherwise take
three attempts of ten minutes to report, with the index reading `Building` throughout.

## Connection pooling, and what turning it off cost

Pooling is **off**, decided 2026-09-16 after a flake fired three times in about eight full test runs.

**The fault:** the pool handed one `sqlite3` handle to two threads about once in 1,500 concurrent opens,
surfacing as `SQLITE_ERROR` out of `BeginTransaction` — never `SQLITE_BUSY`. Measured with no pool clearing
anywhere in the process, so a running application was exposed, not only the test suite.

**Re-measured both ways on the deciding tree:** 1 fault in 32,000 pooled, 0 in 32,000 unpooled.

**The price, paid knowingly:**

| | pooled | unpooled |
|---|---:|---:|
| Opening a connection | 0.01 ms | 0.35 ms |
| Blob retrieval, p50 | 109 ms | 119 ms |
| `sqlite-vec` retrieval, p50 | 6 ms | 15 ms |
| `sqlite-vec` cold index | 4.9 s | 5.5 s |

Most of that is a fresh connection's cold page cache. A retry around `BEGIN` was **rejected**: it would
hide one presentation of a shared handle and leave the rest.

## What is measured, and what is a guess

Stated plainly, because a constant with a confident-looking value is easy to mistake for a measured one:

| | status |
|---|---|
| Profile accuracy, latency, index cost, disk | measured, both platforms |
| Three-language retrieval through the search tool | measured |
| Per-chunk embedding cost by language | measured |
| Pooling on/off | measured both ways |
| **`ScoreGapFraction` = 0.5** | **a constant, never measured** |
| **`MaxContextTokens` = 2,000** | **a constant, never measured** |
| The default roster's cost against the single agent | **not measured** — which is why it is off |
| `DispatchParallelism` above 1 | not measured here |

On the multilingual corpus the score-gap cutoff **never fired** and every query returned its full five
passages. That is itself a result: it says the corpus is too easy to exercise the cutoff, not that 0.5 is
right. Measuring it needs a harder corpus — nearer neighbours, or distractors sharing vocabulary without
answering.

## Reproducing any of this

```bash
# Profile accuracy, index cost, embed window — needs Ollama for the ollama-* rows
RUN_SEMANTIC_BENCHMARK=1 dotnet test --filter "FullyQualifiedName~SemanticSearchBenchmark"

# Three languages, through SearchIndex — needs Ollama; generate the corpus first
node tools/make-corpus.js <folder>
CORPUS_PROBE=<folder> CORPUS_PROBE_DB=<index folder> \
  dotnet test --filter "FullyQualifiedName~MultilingualCorpusProbe"

# A large synthetic corpus, or a real folder
BENCHMARK_FILES=4000 dotnet test --filter "FullyQualifiedName~CorpusBenchmark"
BENCHMARK_CORPUS=<path> dotnet test --filter "FullyQualifiedName~CorpusBenchmark"
```

**Pass `CORPUS_PROBE_DB`.** A cold index of the multilingual corpus is about 45 minutes on a CPU-only
machine; re-scoring with a kept database is 14 s.

The generated corpus is never committed, and the generator reproduces it byte for byte. The probe reports
the chunk count the corpus was *designed* for against the one the chunker produced — because a corpus that
only means to land on chunk boundaries tests nothing in particular.

[bench]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/tree/main/docs/benchmarks
