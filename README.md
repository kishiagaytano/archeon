<div align="center">

# Archeon: Why Does This Code Exist?

A developer memory tool that reconstructs the reasoning behind a codebase.
It reads commits, pull requests, issues and docs, builds a decision graph with Cognee,
and answers "why" questions with a confidence level and links back to the evidence.

[![Website](https://img.shields.io/badge/Website-live-7C3AED?style=flat-square&logo=githubpages&logoColor=white)](https://kishiagaytano.github.io/archeon/)
![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Cognee](https://img.shields.io/badge/Memory-Cognee-16A34A?style=flat-square)
![Typer and Rich](https://img.shields.io/badge/CLI-Typer_%2B_Rich-2563EB?style=flat-square)
![Pydantic](https://img.shields.io/badge/Schema-Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![Tests](https://img.shields.io/badge/tests-73_passing-16A34A?style=flat-square)
[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-475569?style=flat-square)](LICENSE)

*Built for the Cognee open-source hackathon · July 2026*

</div>

---

## Overview

| | |
|---|---|
| **The problem** | Teams are good at preserving code and much worse at preserving the reasoning behind it. Code search shows what changed, not why. |
| **The solution** | A command-line tool that turns a repository's history into a **decision graph**, then answers questions such as *"Why did we replace Redis with PostgreSQL?"* |
| **Evidence** | Every stored piece keeps a tag for its source, so an answer can point to the commit, pull request, issue or decision record behind it. |
| **Honesty** | Each answer is marked **cited**, **inferred** or **unknown**. When nothing is found, Archeon reports a gap. |
| **Upkeep** | It can forget decisions tied to deleted files, take feedback, find gaps and draft missing decision records. |
| **Works without a key** | Extracting history, finding gaps and drafting records run offline. Building the graph and asking `why` need an LLM key. |

Diagram colours:
![Sources](https://img.shields.io/badge/Sources-475569?style=flat-square)
![Ingestion](https://img.shields.io/badge/Ingestion-2563EB?style=flat-square)
![Memory](https://img.shields.io/badge/Memory-16A34A?style=flat-square)
![Query](https://img.shields.io/badge/Query-7C3AED?style=flat-square)
![Lifecycle](https://img.shields.io/badge/Lifecycle-FF9900?style=flat-square)

---

## Demo

Real output from the bundled sample project, with **no API key**: extract its history, check for gaps, delete a file and see it flagged, then draft a decision record. Typing and waiting time are shortened.

![Archeon demo: ingest, gaps, a deleted file flagged, and a drafted decision record](docs/demo/archeon-demo.gif)

With a key, `archeon why` answers in plain language. For the sample project, an answer carries this information:

```text
[cited] Why did we replace Redis with PostgreSQL?

Sessions had become product data, so PostgreSQL replaced Redis to provide
transactions, durable rows, and queryable support history.

Sources:
  - adr ADR-003
  - pull_request PR-4
```

See the [website](https://kishiagaytano.github.io/archeon/) for a short tour.

---

## Architecture

```mermaid
flowchart LR
    subgraph SRC["Repository history"]
        G["Git commits"]
        P["Pull requests<br/>and issues"]
        D["README, decision records,<br/>code comments"]
    end

    G & P & D --> X["Extractors<br/>one record format"]
    X --> C["Ingestion pipeline<br/>chunk + tag the source"]
    C --> J[("JSONL extracts<br/>.archeon/")]
    C --> M["memory.py<br/>the only link to Cognee"]
    M <--> K[("Cognee<br/>graph + vectors<br/>local or Cloud")]

    U([Developer]) -->|archeon why| Q["Query engine"]
    Q -->|"1 · answer"| M
    Q -->|"2 · citations"| M
    Q --> A{{"cited · inferred · unknown"}}
    A --> U

    J --> L["gaps · recover"]
    M <--> F["forget · feedback"]

    classDef src fill:#475569,stroke:#1E293B,color:#FFFFFF
    classDef ing fill:#2563EB,stroke:#1E40AF,color:#FFFFFF
    classDef mem fill:#16A34A,stroke:#166534,color:#FFFFFF
    classDef qry fill:#7C3AED,stroke:#5B21B6,color:#FFFFFF
    classDef life fill:#FF9900,stroke:#B36B00,color:#111827
    classDef user fill:#F8FAFC,stroke:#475569,color:#111827

    class G,P,D src
    class X,C,J ing
    class M,K mem
    class Q,A qry
    class L,F life
    class U user
    style SRC fill:none,stroke:#475569,stroke-width:2px,stroke-dasharray:6 4
```

### The decision graph

| Node | Meaning | Linked by |
|---|---|---|
| **Decision** | A choice the team made | |
| **Context** | What motivated it | Decision → `MOTIVATED_BY` → Context |
| **Consequence** | What came out of it | Decision → `RESULTED_IN` → Consequence |
| **CodeFile** | A file it changed | Decision → `AFFECTS_FILE` → CodeFile |
| **Evidence** | The commit, pull request, issue or document that proves it | Evidence → `CITED_IN` → Decision |

Full details are in [`SCHEMA.md`](SCHEMA.md) and [`ARCHITECTURE.md`](ARCHITECTURE.md).

### How a question is answered

| Pass | What it does | What it gives |
|:-:|---|---|
| 1 | Searches the graph and writes an answer | The explanation |
| 2 | Fetches the original stored pieces, with their source tags | The citations |

If the first pass comes back empty, the engine uses the stored text instead. If both do, it reports a gap instead of failing.

### Confidence levels

| Level | When |
|---|---|
| **cited** | At least one commit, pull request, issue or document was found behind the answer. |
| **inferred** | There is an answer, but no source to point to. |
| **unknown** | Nothing was found, so this is a gap in the project's memory. |

---

## Commands

| Command | What it does | Needs a key |
|---|---|:-:|
| `archeon status` | Shows what is installed and what has been ingested | No |
| `archeon ingest <repo> --extract-only` | Extracts history to JSONL files | No |
| `archeon gaps` | Lists undocumented decisions | No |
| `archeon gaps --repo-root <repo>` | Also lists files that decisions mention but no longer exist | No |
| `archeon recover <id>` | Drafts a decision record from one decision | No |
| `archeon ingest <repo>` | Extracts history and builds the decision graph | **Yes** |
| `archeon why <file>` | Explains why a file exists | **Yes** |
| `archeon why -q "<question>"` | Answers a question in plain language | **Yes** |
| `archeon forget <file>` | Forgets decisions tied to a removed file | **Yes** |
| `archeon feedback <id> <up\|down>` | Records whether a decision was useful | **Yes** |

`forget` and `feedback` also depend on what the installed Cognee version supports. When it can't do something, Archeon says so.

Useful options for `ingest`: `--github owner/repo` adds pull requests and issues, and `--incremental` reads only commits added since the last run. Run `archeon <command> --help` for the rest.

---

## What it reads

| Source | What is captured | Marked as |
|---|---|:-:|
| **Git commits** | Hash, author, date, message, files changed and a summary of the diff | cited |
| **Pull requests** | Description, reviews and review comments, from the GitHub API | cited |
| **Issues** | Title and body, when a pull request links to them | cited |
| **README and docs** | Each section, split by heading | cited |
| **Decision records** | Each record in `docs/` | cited |
| **Code comments** | Comments and docstrings that explain a choice | inferred |

Every source is written in one format, `{source, content, metadata}`. Repositories without pull requests, empty commits, binary files and merge commits are all handled.

---

## Running the project

> **Prerequisites:** Python 3.10+ and git. To build the graph and ask questions, you also need your own LLM key or a Cognee Cloud account. Archeon ships no key, and usage is billed to whichever key you set.

<details open>
<summary><b>1 · Install and try it</b> (no key)</summary>

```bash
git clone https://github.com/kishiagaytano/archeon.git
cd archeon
python -m venv .venv
source .venv/bin/activate                # Windows: .venv\Scripts\activate
pip install -e ".[dev]"

cp -r demo/atlas-api ../atlas-api        # copy the sample out of this repository
archeon ingest ../atlas-api --extract-only
archeon gaps
archeon recover adr-003-replace-redis-with-postgresql
```

You should see **26 records** and no gaps.

Copy the sample out first, as shown. Inside this repository, git picks up Archeon's own commits in place of the sample's.
</details>

<details>
<summary><b>2 · Build the graph and ask why</b> (needs a key)</summary>

```bash
pip install -e ".[cognee,lifecycle,dev]"

export LLM_API_KEY="..."                 # PowerShell: $env:LLM_API_KEY = "..."
python -m archeon.verify_cognee          # checks the connection

archeon ingest ../atlas-api
archeon why -q "Why did we replace Redis with PostgreSQL?"
python scripts/query_demo.py             # 12 sample questions
```

For Cognee Cloud, set `COGNEE_BASE_URL` and `COGNEE_API_KEY`. Some steps can still use your own LLM key, see [known issue 4](KNOWN_ISSUES.md).
</details>

<details>
<summary><b>3 · Use it on your own repository</b></summary>

```bash
archeon ingest path/to/repo --github owner/repo --extract-only   # preview, no key
archeon ingest path/to/repo --github owner/repo                  # build the graph
archeon ingest path/to/repo --incremental                        # later, new commits only
archeon why path/to/repo/src/some_file.py
```

Set `GITHUB_TOKEN` for higher GitHub API limits. Without one, GitHub allows 60 requests an hour.
</details>

<details>
<summary><b>4 · Run the tests</b></summary>

```bash
python -m pytest                         # 73 tests, no key needed
python scripts/demo_lifecycle.py         # forget, feedback, gaps and drafts in one run
```
</details>

### Settings

| Variable | Purpose |
|---|---|
| `LLM_API_KEY` | Your LLM provider key |
| `COGNEE_BASE_URL`, `COGNEE_API_KEY` | Use Cognee Cloud |
| `GITHUB_TOKEN` | Higher limits when reading pull requests and issues |
| `ARCHEON_DATASET` | Name of the memory to read and write (default `archeon`) |
| `ARCHEON_COGNEE_HOME` | Where local memory is stored (default `~/.acg`) |

The model and embedding settings are in [`ARCHITECTURE.md`](ARCHITECTURE.md). Never commit a key.

---

## Testing

| Area | Tests |
|---|:-:|
| Query engine | 16 |
| Ingestion and extractors | 19 |
| Memory layer and schema | 16 |
| Lifecycle: forget, feedback, gaps, drafts, watcher | 21 |
| Command line | 1 |
| **Total** | **73** |

The tests use stand-ins for Cognee, so they check Archeon's own logic. They do not measure the quality of live answers.

---

## Design notes

| Decision | Reason |
|---|---|
| **One module talks to Cognee** | Cognee's interface changes between versions, so only `memory.py` has to change with it. |
| **Two searches per question** | A written answer has no sources and raw pieces have no explanation. Combining them gives both, at the cost of a second request. |
| **Source tags stored inside the text** | They survive Cognee's processing, so citations can be read back out. |
| **Questions never crash** | If a search fails, you get a weaker answer or a reported gap. |
| **Gaps and drafts read the saved extracts** | They work offline and cost nothing. |
| **Check what Cognee supports before using it** | Archeon reports "unsupported" instead of pretending a change worked. |

---

## Limits

| Limit | What it means |
|---|---|
| **Citations need a clean, complete ingest** | A partial or reused memory can leave good answers marked "inferred". |
| **Free LLM tiers are slow** | Building the graph makes many calls and can use up a daily quota. |
| **Drafts need a person** | `recover` fills a template from what was recorded and can cut long text short. |
| **Only what was written down** | If nobody recorded a reason, Archeon can only report the gap. |

More detail and workarounds are in [`KNOWN_ISSUES.md`](KNOWN_ISSUES.md).

---

## Project structure

```text
archeon/
├── archeon/
│   ├── cli.py                 commands and terminal output
│   ├── extractors/            git, pull requests, README and code comments
│   ├── fixture_loader.py      decision records and sample history
│   ├── ingest_pipeline.py     extract, chunk, tag and remember
│   ├── memory.py              the only link to Cognee
│   ├── query_engine.py        two-pass answers with confidence
│   ├── schema.py              decision graph types
│   ├── lifecycle/             forget, feedback, gaps, drafts and file watcher
│   └── verify_cognee.py       connection check
├── demo/atlas-api/            sample project with a planned decision history
├── scripts/                   lifecycle and question demos
├── tests/                     73 tests
├── site/                      website (GitHub Pages)
├── docs/demo/                 demo recording
├── ARCHITECTURE.md · SCHEMA.md · KNOWN_ISSUES.md
└── pyproject.toml · LICENSE
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Cognee is not installed` | Run `pip install -e ".[cognee]"`. |
| `why` times out | Check your LLM key and quota, or raise the limit with `--timeout 60`. |
| Answers stay "inferred" | Set `CACHING=false`, point `ARCHEON_COGNEE_HOME` at a new folder and ingest again. |
| LanceDB "Spill" error | Use an embedding model with 3,072 dimensions, such as `openai/text-embedding-3-large`. |
| "Could not set lock on file" | An earlier run is still holding the database. Close it, or use a new `ARCHEON_COGNEE_HOME`. |
| The sample shows more than 26 records | It was read inside this repository. Copy it out first, as in step 1. |
| Few or no pull requests | GitHub's limit was probably reached. Set `GITHUB_TOKEN`. |

---

## Development note

AI coding tools helped with brainstorming, code, debugging, documentation and interface work. The team reviewed, tested and integrated the final code, and made the architecture and engineering decisions.

---

<div align="center">

**Built with** [Cognee](https://www.cognee.ai/) · [Typer](https://typer.tiangolo.com/) · [Rich](https://github.com/Textualize/rich) · [Pydantic](https://docs.pydantic.dev/)

MIT licensed, see [LICENSE](LICENSE)

</div>
