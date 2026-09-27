# Troubleshooting

Grouped by what you see. Most of these are the application refusing to do something rather than failing —
it is built to refuse loudly instead of answering plausibly, so a refusal usually *is* the diagnostic.

## Searches refuse, or come back empty

### "The index is still building" — and it keeps saying that

Expected for a short while on a first run; a problem if it persists. Check `GET /` for the index state, and
read the log. The distinction that matters is **`Building` versus `Failed`**, and the application keeps them
apart deliberately: the first is the state every process passes through, the second is a fault.

A search during the build is **refused, not answered**, because results from a half-built index are
indistinguishable from genuinely poor ones.

### The index reports `Failed`

The message names the cause. The common ones:

| Cause | Fix |
|---|---|
| Ollama not running, or the model not pulled | see below |
| The folder has no text files the registry claims | add one; an empty folder cannot be indexed under `lsa-*` at all |
| Every embed call timed out | see *Indexing never finishes* |

It is **retried on an interval**, so fixing the cause does not need a restart — though for an empty folder
under `lsa-*` it does, if the fit failed. Searches refuse throughout.

### Every search returns nothing, and the index says `Ready`

Two likely causes:

- **You are on `programmable-*`.** That embedder is a character histogram with no semantics and retrieves
  at chance — Recall@1 of 0 % on a labelled corpus. Switch to `lsa-vec` or, better, `ollama-vec`. See
  [Choosing an embedding profile](Choosing-an-embedding-profile).
- **You switched profiles and indexing has not caught up.** Vectors are keyed by model version, so after a
  switch every file's hash still matches but none has a vector in the *new* model's space. The index
  re-embeds everything; give it time, and watch the log.

Also try `SearchText` for a phrase you know is in a file. It reads the folder directly rather than the
index, so if `SearchText` finds text that `SearchIndex` does not, the problem is the index, not the folder.

### A result says a passage was "withheld"

Working as intended. The passage was rebuilt from the file on disk and its hash did not match what was
indexed — the file changed since. You get **no text** rather than the wrong text; the note says so. It
resolves once that file is re-indexed.

## Ollama

### "Ollama is not reachable" / the probe fails immediately

The default profile needs a running Ollama with the model pulled:

```bash
ollama pull qwen3-embedding:0.6b
```

Then confirm the server is up on `http://localhost:11434`. A refused connection is reported in
milliseconds, not after a timeout — the embedding client retries nothing underneath a call, so the probe
costs one connection per attempt.

**Nothing is substituted in its place.** The application does not quietly fall back to an in-process
embedder: it would answer every question from a different embedding space, plausibly and worse, with
nothing to tell you. To run with nothing installed, name `lsa-vec` explicitly.

### "The endpoint is not a loopback address" and the host will not start

Deliberate. `Indexing:OllamaEndpoint` must be an absolute http(s) URL on a loopback address, or the
application stops at startup with the setting named — that is what makes "document text does not leave the
machine" a property rather than a default.

The check is **textual**: `Uri.IsLoopback`, no name resolution. So `http://my-machine:11434/v1` is refused
even though it is your own machine, because resolving a name at startup is a network call asserting
something that can change afterwards.

If you mean it, opt out explicitly:

```json
"FolderAssistant": { "Indexing": { "AllowRemoteEmbeddingEndpoint": true } }
```

That is logged at warning on **every** start and reported by `GET /` for as long as it is set.

A common near-miss: `"localhost:11434"` without a scheme. That parses as an absolute URI whose *scheme* is
`localhost`, and is refused.

### Indexing never finishes, or every delivery times out

Almost always a CPU-only machine with a non-English corpus. **A chunk costs what its model tokens cost**:
measured on full 256-token windows, 2.1 s for an English chunk and 4.3 s for a Russian one. A batch window
of 64 mixed chunks is therefore about 190 s of work.

The shipped deadline is **600 s** (`Indexing:OllamaTimeoutSeconds`), which fits that with room. If you
raise it, note that the startup probe has its own shorter deadline of 30 s and does not follow this one —
otherwise a server that accepts a connection and then says nothing would take three attempts of ten
minutes to report.

A folder of a few thousand files on CPU-only hardware takes hours for its first index. It is not stuck: the
log reports progress, and `docs/benchmarks/` has the per-chunk figures.

## Startup

### "Unknown profile" and the application stops

Intended. A named profile that is unknown, or unavailable on your platform, is a startup failure rather
than a fallback. Check the spelling against the six names in
[Choosing an embedding profile](Choosing-an-embedding-profile).

### A roster error stops the host

The message names what was wrong: a repeated name, a blank name, a missing description, a tool that does
not exist, a self-delegation, a delegation cycle (with the path), or a missing coordinator. The roster is
validated **whole** before the server listens, because nothing bounds delegation at runtime. See
[Configuring a roster](Configuring-a-roster).

### "Provider:ApiKey" is reported when you ask your first question, not at startup

Intended. A keyless host **boots and serves its index**; the provider client is built on the first
question, which is where a missing key is refused, with the setting and the environment variable named. A
client is built, not connected, so an unreachable provider fails the first turn rather than startup.

### `sqlite-vec` cannot load

The extension ships no binary for **Windows on ARM64** or **musl-based Linux** (Alpine). On those
platforms, if you left the profile unset, the application runs `ollama-blob` instead — same embedder, same
results, slower on large folders — logged at warning and reported by `GET /`. If you *named* a `-vec`
profile, it stops instead. Name the `-blob` profile.

## The folder

### A file I can see is not in the index

Work through this list:

1. **Is its extension claimed?** The text extraction registry is the one source of that list, and it reads
   plain text formats only today. `.pdf` and `.docx` are not read.
2. **Is it over the size bound?** 1 MB by default (`Indexing:MaxTextFileSizeBytes`).
3. **Is it under an excluded directory?** `bin`, `obj`, `.git`, `.vs`, `node_modules`, or the metadata
   folder. Matching is on a whole path segment, so a folder called `binaries` is *not* excluded.
4. **Was its delivery abandoned?** Look for an **error**-level line naming the file. A delivery given up on
   after its attempt limit is the one thing logged at error level here, precisely because its only other
   symptom is a search that quietly does not find the file.
5. **Wait 300 s.** The reconciler re-scans on that interval and heals anything the watcher missed.

### A file I deleted still comes back in results

Give it a moment — the removal is queued and delivered like any other change. If it persists past a
reconcile interval, check the log for a failed delivery.

### Changes are picked up slowly

A change settles for 750 ms of quiet (`Indexing:DebounceMilliseconds`) before it is indexed, and the
reconciler's safety net runs every 300 s (`Indexing:ReconciliationIntervalSeconds`). An agent's own edits
are held as one batch until its turn ends, so a multi-step edit costs one index pass rather than one per
file.

### "The file is in use" / access denied during indexing

Handled, not fatal. Every read opens share-`Read`, and on Windows a live write handle denies it, so a
per-file failure is **skipped rather than allowed to abort a pass**, and a change whose file is busy is
retried. The reconcile loop catches whatever was missed. These are logged at **debug**, because they are the
ordinary consequence of indexing a folder somebody is using.

## Building and testing it

### The build fails on a warning

Intended, and not to be worked around. `TreatWarningsAsErrors` is set and SonarAnalyzer runs as a global
analyzer; the baseline is zero. Never silence a rule repo-wide to get a build green. A new suppression needs
a justification saying **why the code is right** — if that cannot be written, the warning is correct.

### A green test run that proves nothing

Two suites return early and **report green while asserting nothing**: the Ollama live tests without a
running server, and the `sqlite-vec` backend tests without the native binary. The opt-in benchmarks do the
same unless their environment variable is set. Know what a run covered before trusting it.

### Windows: mass `FileLoadException`, or a suite that is red for no reason

Check **Smart App Control**:

```powershell
(Get-MpComputerStatus).SmartAppControlState
```

It can block a NuGet-shipped DLL. Turning it off is a one-way change on Windows.

### Windows: one test skipped, about a symlink

Expected. Creating a file symbolic link needs Developer Mode or an elevated process. The `subst`-drive
containment tests are Windows-only and are reported as skipped elsewhere — never as passed.

## Reporting something this page does not cover

Check the log first: every loop in this system records what it survived, and the levels are chosen so that
**warning and error mean something an operator can act on** while the ordinary friction of indexing a live
folder stays at debug. Raise `Logging:LogLevel:Default` to `Debug` to see the quiet ones, or to `Warning`
for a quieter console prompt.
