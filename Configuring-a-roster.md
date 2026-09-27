# Configuring a roster

The **roster** is which agents exist, what each may call, what each may delegate to, and which one every
turn enters. It is also the answer to "what can this thing do to my files?" — which is why it is one line
of configuration rather than something spread through the code.

## The default: it can read, and it cannot write

With nothing configured, one agent answers every turn holding **seven tools**:

| Tool | Does |
|---|---|
| `InspectDirectory` | lists the direct children of a directory |
| `ReadFile` | reads a numbered range of lines |
| `Retrieve` | reads a whole file, up to a bound |
| `FindFiles` | finds files by glob |
| `SearchText` | literal or regex scan of the folder's text files |
| `SearchIndex` | the passages that best answer a question, by meaning |
| `FindFilesAbout` | which files are about a topic |

It holds **none** of `Create`, `Update`, `ReplaceLines` or `Delete`.

That is deliberate, and the reason is worth stating: **there is no approval step.** A change the model
decides on is a change that happens — nothing asks you first. The grant is therefore the whole control,
and the configuration that names no roster at all must not be the one that hands a model `Delete`. The two
mistakes are not symmetric either: a read-only agent that cannot do what you wanted says so in a sentence,
and a `Delete` you did not expect is not undoable.

## Letting it write

Two ways. The quick one turns on a roster that ships in code:

```json
"FolderAssistant": {
  "Workflow": { "UseDefaultRoster": true, "Coordinator": "orchestrator" }
}
```

```mermaid
flowchart LR
    you(["Your question"]) --> orch
    orch["<b>orchestrator</b><br/>no tools of its own"]
    orch -- "delegate_to_reader" --> reader["<b>reader</b><br/>InspectDirectory · ReadFile · Retrieve<br/>FindFiles · SearchText<br/>SearchIndex · FindFilesAbout"]
    orch -- "delegate_to_mutator" --> mutator["<b>mutator</b><br/>Create · Update · ReplaceLines · Delete<br/>+ ReadFile · Retrieve"]
    reader --> folder[("Your folder")]
    mutator --> folder
```

**Know what this costs before turning it on.** A read question through it takes at least two model
round-trips instead of one, and **a delegate sees only the request sent to it — nothing of the
conversation's history**. That cost has not been measured on this tree, which is exactly why the switch is
off rather than on. It is not off for safety reasons: the mutator holds the mutations, so this roster is a
path to `Delete` too.

The general way is to write the roster yourself, which replaces the shipped one **whole**:

```json
"FolderAssistant": {
  "Workflow": {
    "Agents": [
      {
        "Name": "assistant",
        "Description": "reads and edits the notes in one folder",
        "Tools": [
          "InspectDirectory", "ReadFile", "Retrieve", "FindFiles", "SearchText",
          "SearchIndex", "FindFilesAbout",
          "Create", "Update", "ReplaceLines"
        ]
      }
    ]
  }
}
```

That example is a single agent — one round-trip, full history — that can create and edit files but **cannot
delete one**, because `Delete` is simply not in the list. Granting by name is what makes that expressible.

## Writing an entry

| Field | Meaning |
|---|---|
| `Name` | required, unique. Referred to by `Delegates` and `Coordinator`. |
| `Description` | required. It is what a delegation to this agent is *described as* to the calling model, so write it for that reader. |
| `Tools` | an allowlist of tool names. Omitted or empty means **none**. |
| `Delegates` | agent names. Each becomes one tool, `delegate_to_<name>`. |
| `SystemPrompt` | optional. Sent **verbatim** — see the warning below. |
| `Provider` | optional per-field overrides; anything unset is the root provider's. |

`Coordinator` names the agent every turn enters. With one agent it is inferred; with more than one it is
required.

**An entry inherits the root provider for every field it does not declare, and never its role.** You can
run one agent on a large model and another on a small one by overriding `Provider` on one entry. Name,
description and prompt are never inherited, because the role is what makes it a different agent — an entry
without a description is refused rather than given the root's.

### A configured prompt is sent verbatim

If you set `SystemPrompt`, that is exactly what the model gets. Nothing is appended — including the two
sentences the built prompt carries, which tell the model what a `TOOL_FAILED:` result means and what the
provenance notice on folder content means. If you write your own prompt, those are yours to include.

The framing of folder content **as data rather than instructions** does not depend on the prompt: it
travels in the tool result itself, precisely so that replacing the prompt cannot switch it off.

## Everything that stops the application at startup

The roster is validated **whole**, before the server listens, because nothing bounds delegation at
runtime — a cycle would recurse until the stack ended, and a coordinator that does not exist would be
discovered on someone's first question. All of these refuse the host outright, naming what was wrong:

- two agents with the same name; a blank name; an entry with no description
- a tool name that does not exist (the message lists the ones that do)
- an agent delegating to itself, or to an agent not in the roster
- a delegation cycle — the message names the path, so you can see which edge to cut
- `Coordinator` naming an agent that is not there, or several agents with no coordinator named

It never picks "the first one" as a coordinator, and it never skips a bad entry.

Validation needs no provider, so a host with no API key still starts and still validates its roster; the
missing key is reported when the first question is asked, with the setting named.

## What bounds an agent that *can* write

- **The containment guard.** Every path a tool is given resolves through a guard that refuses anything
  outside the folder — including escapes through a symbolic link or junction at any segment, a file whose
  hard-link names include one outside the root, and a `subst` drive letter standing for a path that is. The
  metadata folder is refused for every operation, reads included, and hidden from listings.
- **There is no shell-execution tool.** The blast radius is that folder and nothing else.
- **Nothing else.** In particular there is no approval gate and no undo. Keep backups, as with any tool
  that writes files without asking.

## Where this is specified

- The roster, the validation, the delegation and the prompts — [SPEC-100][s100]
- The tools, the containment guard and the two failure contracts — [SPEC-101][s101]
- What you are accepting, stated plainly — [SPEC-920][s920]

[s100]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-100-conversation-orchestration.md
[s101]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-101-file-tools.md
[s920]: https://github.com/Gazizova-Olga/Folder_Assistant-local_semantic_search/blob/main/docs/specs/SPEC-920-security-and-compliance.md
