# Book Distiller

**English** | [Tiếng Việt](README.vi.md)

Book Distiller is a skill for AI agents that turns a non-fiction book into layered notes: a short summary, chapter summaries, detailed extracts and a map of how the ideas connect. It follows a method called SIEVE. There is no program to run. The repository contains instructions and templates that an agent reads and follows, and you can also follow them by hand.

It is for people who want to understand what a book says in more depth than a one-page summary, but do not have time to read all of it. It is not meant for fiction, book reviews or very short summaries.

> **Status:** version 1.0.0, a working prototype. It has not yet been tested on a full real book, so the figures on this page are design targets, not measured results.

## The problem it solves

When you summarize a book, you cannot easily tell what you left out. A single reading pass tends to keep the main claims and lose the data, the stories, the conditions and the author's own warnings.

SIEVE deals with this in three ways:

- It reads each chapter from five different angles.
- It checks the extracts against the original text and fills the gaps it finds.
- It writes the result in four layers, so you choose how deep to go.

## How it works

SIEVE takes its name from its five phases: Structure, Iterative Extract, Validate, Encode and Verify.

```mermaid
flowchart TD
    A[Book: PDF, EPUB or TXT] --> B[Structure]
    B --> C[Extract]
    C --> D[Validate]
    D -->|gaps found| C
    D --> E[Encode]
    E --> F[Verify]
    F --> G[Four layers of notes]
```

| Phase | What happens | Details |
|---|---|---|
| 1. Structure | Map the chapters, the main argument and the key terms | [Phase 1](sieve-book-distillation/references/01-phase1-structure.md) |
| 2. Extract | Read each chapter with five extractors | [Phase 2](sieve-book-distillation/references/02-phase2-extract.md) |
| 3. Validate | Question the extracts against the book, at least two rounds | [Phase 3](sieve-book-distillation/references/03-phase3-validate.md) |
| 4. Encode | Write the four layers | [Phase 4](sieve-book-distillation/references/04-phase4-encode.md) |
| 5. Verify | Run the quality checklist and ask you to review the summary | [Phase 5](sieve-book-distillation/references/05-phase5-verify.md) |

**The five extractors**

| Extractor | Looks for |
|---|---|
| Argument | Claims, evidence, reasoning and conditions |
| Data | Numbers, statistics and studies |
| Narrative | Case studies and stories, with their outcome and lesson |
| Concept | Definitions, frameworks and principles |
| Contrarian | Limits, exceptions, warnings and counter-arguments |

**The validation loop.** The extracts act as the "student" and the book as the "teacher". The agent writes questions based on the extracts, looks up the answers in the book, records what was missing or wrong, and corrects the extracts. The method asks for at least two rounds and a completeness score of 85% or more before moving on. The agent works out this score itself from the gaps it finds.

## Requirements

- An AI agent that can read skill files, open your book file and write files, such as Claude Code.
- The book as a PDF, EPUB or TXT file that your agent can read. The method does not allow working from the model's memory of the book.
- Enough usage allowance for a long task. A full run reads the book and then goes back to it several times.

## Installation

### Option 1: copy the folder

This example installs the skill for Claude Code. For another agent, use its own skills folder.

```bash
git clone https://github.com/iamHTV/book-distiller.git
mkdir -p ~/.claude/skills
cp -r book-distiller/sieve-book-distillation ~/.claude/skills/
```

On Windows PowerShell:

```powershell
git clone https://github.com/iamHTV/book-distiller.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse book-distiller\sieve-book-distillation "$HOME\.claude\skills\"
```

### Option 2: use skillshare

[skillshare](https://github.com/runkids/skillshare) is a separate tool that syncs skills between agents. With it installed and set up:

```bash
skillshare install iamHTV/book-distiller --all
skillshare sync
```

## Quick start

1. Put the book file somewhere your agent can read.
2. Ask for it by name:

   > Distill this book with SIEVE: path/to/book.pdf

3. Confirm the title, author, year and level of detail when the agent asks.
4. Review the executive summary at the end. The method requires your check before the work counts as finished.

## Usage

**Choose a level of detail.** The targets below are for a 500-page book.

| Level | What you get | Target length |
|---|---|---|
| `full` (default) | All four layers | about 50 pages |
| `compact` | Main arguments and key data | about 25 pages |
| `summary` | Executive summary and chapter summaries only | about 15 pages |

**Example requests:**

> Distill path/to/book.epub with SIEVE, compact level.

> Phân tích sách path/to/book.pdf giúp tôi, ưu tiên chương 3 và chương 5.

The second example asks the agent to analyze a book and give priority to chapters 3 and 5.

**Follow the method by hand.** Start with the [overview](sieve-book-distillation/references/00-overview.md), work through phases 1 to 5, and fill in the [templates](sieve-book-distillation/assets/).

## Output

The agent is told to write its results to `books/<book-name>/`:

```text
books/<book-name>/
├── META.md                       # book details and quality figures
├── TIER-1-EXECUTIVE-SUMMARY.md
├── TIER-2-CHAPTER-SUMMARIES/
├── TIER-3-DETAILED-EXTRACTS/
├── TIER-4-KNOWLEDGE-GRAPH/       # Mermaid graph, cross-references, contradictions
├── validation/                   # questions, answers and gaps from phase 3
└── raw-extracts/                 # phase 2 output
```

| Layer | Target length | Target reading time | Use it to |
|---|---|---|---|
| 1. Executive summary | 2 to 3 pages | 15 minutes | Get the main message |
| 2. Chapter summaries | 10 to 15 pages | 1 hour | Follow the argument chapter by chapter |
| 3. Detailed extracts | 20 to 30 pages | 2 to 3 hours | Check data, stories and quotes |
| 4. Knowledge graph | 5 to 10 pages | As needed | See how ideas support or contradict each other |

In total, the design aims to cut a book's length by about 90% while keeping 85 to 92% of its useful information. Neither figure has been measured yet.

## Folder structure

```text
book-distiller/
├── README.md                     # English
├── README.vi.md                  # Vietnamese
├── docs/
│   ├── core-ideas.md             # principles behind the method
│   ├── origin-story.md           # how it was developed
│   └── research-notes.md         # open questions and planned work
└── sieve-book-distillation/      # the skill: install this folder
    ├── SKILL.md                  # entry point for the agent
    ├── references/               # one guide per phase, plus an overview
    └── assets/                   # four output templates
```

## Limitations

- **Not yet tested on a full book.** The repository has no sample output. See the [research notes](docs/research-notes.md) for the test plan.
- **The agent grades its own work.** The completeness score depends on the questions the agent thinks to ask, so a high score does not prove that nothing was missed.
- **Results depend on the agent and model.** The skill is a set of instructions, and no code enforces them.
- **Text only.** Charts and diagrams are not covered, and a scanned book must be converted to text first.
- **The skill, templates and background documents are in Vietnamese.** If you want notes in another language, say so in your request.

Notes can contain quotes from the book. Use books you have the right to use, and take care before publishing the output.

## Credits

Created by [iamHTV](https://github.com/iamHTV). The method draws on:

- [cangjie-skill](https://github.com/kangarooking/cangjie-skill) and its RIA-TV++ pipeline, which was the starting point for the five extractors
- *How to Read a Book* by Mortimer Adler, for analyzing a book's structure
- Progressive Summarization by Tiago Forte, for layered notes
- Niklas Luhmann's Zettelkasten, for linking ideas
- Knowledge distillation in machine learning, for the teacher and student idea

Suggestions and test results on real books are welcome in the [issue tracker](https://github.com/iamHTV/book-distiller/issues).
