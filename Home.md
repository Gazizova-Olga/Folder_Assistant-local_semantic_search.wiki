# Folder Assistant

Ask questions about one folder on your disk. The application indexes the text files inside it, keeps
that index in step with the folder as files change, and answers questions using only the passages it
retrieves from your own files.

Everything runs in **one process, over one folder, with no service to deploy**. Embeddings come from a
model on your machine, vectors live in a SQLite database inside the folder, and no document text leaves
the machine unless you deliberately point the chat side at a hosted provider.

## Start here

| If you want to… | Read |
|---|---|
| get it running | the [README][readme] — quick start, prerequisites, first question |
| pick an embedding profile | [Choosing an embedding profile](Choosing-an-embedding-profile) |
| let it change files, or stop it | [Configuring a roster](Configuring-a-roster) |
| understand how a question becomes an answer | [How an answer is made](How-an-answer-is-made) |
| understand how the index keeps up | [How indexing works](How-indexing-works) |
| know what is stored, and where | [Database schema](Database-schema) |
| see numbers rather than claims | [Measured results](Measured-results) |
| know what is built and what is not | [Implementation status](Implementation-status) |
| fix something | [Troubleshooting](Troubleshooting) |
| ask the obvious questions | [FAQ](FAQ) |

## What this wiki is for, and what it is not

This wiki holds **task-oriented guides**: how to choose, how to configure, how to fix, what was
measured. It deliberately does **not** restate the requirements.

Every behaviour of this system is specified in a versioned document under [`docs/specs/`][specs], and
those specs are the authority. Where a page here explains something, it links to the spec rather than
repeating it — two documents describing one system end up describing a system nobody has, and the
project's own rules exist to prevent exactly that. If a page here and a spec disagree, the spec is
right and the page is a bug.

## The three things worth knowing before you point it at something

1. **Out of the box it can read your folder and cannot change it.** One agent holds the seven tools
   that read and search; the four that write are granted only if you ask. See
   [Configuring a roster](Configuring-a-roster).
2. **It refuses rather than guesses.** A search while the first index is still building is refused, not
   answered from a half-built index. An unknown embedding profile stops the application at startup
   rather than falling back to a different one. The failure this design guards against is a
   plausible-looking wrong answer.
3. **The default embedder needs Ollama**, and nothing is substituted in its place if it is missing — a
   substitute would answer from a different embedding space, worse, with nothing to tell you. See
   [Choosing an embedding profile](Choosing-an-embedding-profile).

## Licence

**PolyForm Noncommercial 1.0.0**, with attribution required. Any noncommercial use is granted,
including by charities, schools and public institutions. It is **not** an open-source licence by the
OSI definition, and a company may not build on it without asking. Full text in [LICENSE][licence].

[readme]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/README.md
[specs]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/tree/main/docs/specs
[licence]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/LICENSE
