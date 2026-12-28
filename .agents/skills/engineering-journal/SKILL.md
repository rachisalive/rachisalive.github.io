---
name: engineering-journal
description: "Draft or update a concise, public-safe ENGINEERING_JOURNAL.md entry from git evidence and session outcomes, with optional support for an ignored local journal and carefully scoped DECISIONS.md updates."
license: Apache-2.0
metadata:
  version: "0.1.0"
---

# Engineering Journal

Use this skill at the end of an AI-assisted engineering session, or whenever the user asks for a journal entry. The goal is a durable, public-safe engineering record rather than a transcript.

## Workflow

1. Inspect repository evidence before writing:
   - `git status --short --branch`
   - `git log --oneline -8` or a shorter recent range
   - `git diff` and `git diff --staged` for tracked changes
   - filenames and relevant content for untracked files, because untracked files do not appear in `git diff`
2. Read `ENGINEERING_JOURNAL.md` and `DECISIONS.md` if they exist.
3. If `ENGINEERING_JOURNAL.local.md` exists, read it only to avoid losing established context. Do not copy private notes into the public journal.
4. Reconstruct the session from evidence and user-provided outcomes. Do not invent work that is not supported by the diff, commands, or user statements.
5. Draft or update a concise public `ENGINEERING_JOURNAL.md` entry.
6. If the user asks for private working notes, update `ENGINEERING_JOURNAL.local.md` instead of or in addition to the public journal. Confirm that the file is gitignored.
7. Review `DECISIONS.md` and propose additions only when the session produced durable architectural, product, licensing, or workflow decisions.
8. Before finishing, scan the proposed journal text for public-safety problems.

## What to capture

Each public entry should include, when applicable:

- **Goal** — the single milestone or intended outcome
- **Completed work** — concrete changes, files, and verification results
- **Findings** — useful technical or product facts discovered during the session
- **Decisions** — decisions made or confirmed, phrased concisely
- **Corrections / mistakes** — false starts, rework, bugs, wrong assumptions, and what was learned
- **Open questions** — questions that materially affect the next session
- **AI practice notes** — prompting, decomposition, verification, or collaboration lessons worth reusing
- **Next-session resume prompt** — a compact prompt another agent can use to resume work

## Public entry format

Prefer this structure:

```markdown
## YYYY-MM-DD — Session N: Short milestone title

**Goal:** ...

**Completed work:**
- ...

**Findings:**
- ...

**Decisions:**
- ...

**Corrections / mistakes:**
- ...

**Open questions:**
- ...

**AI practice notes:**
- ...

**Next-session resume prompt:**
> Read `AGENTS.md`, `ENGINEERING_JOURNAL.md`, and `DECISIONS.md`; run `git status` first; then ...
```

Keep entries concise. Use file paths in repository-relative form. Link or refer to session prompt files when useful.

## Public and private journal boundaries

`ENGINEERING_JOURNAL.md` must be suitable for a public repository. It may include high-level project facts, implementation summaries, public file paths, verification results, and non-sensitive lessons.

`ENGINEERING_JOURNAL.local.md` may contain private working notes only when the user wants a local journal. It is not a place for dangerous or confidential material. Never store any of the following in either journal:

- Secrets, tokens, passwords, private keys, credentials, cookies, or `.env` values
- Raw AI transcripts or large prompt/response dumps
- Employer-confidential, client-confidential, or otherwise restricted information
- Personal data that is unnecessary for the engineering record
- Private filesystem paths, private account identifiers, unpublished private endpoints, or sensitive network details

If sensitive information was encountered, record only a safe abstraction such as "a private credential was excluded" and never quote or paraphrase the sensitive value.

## DECISIONS.md boundary

Do not use `DECISIONS.md` as a session log. Add or propose an entry only when a decision is expected to remain relevant across sessions, such as:

- Architecture or framework direction
- Runtime or toolchain policy
- Licensing or rights policy
- Product or content-model direction
- Public/private documentation workflow
- Cross-session quality or verification policy

Do not add entries for ordinary bug fixes, temporary implementation details, or one-off corrections.

## Output behavior

- If the user asked you to update files, make the smallest appropriate edit and report what changed.
- If the user asked only for a draft, provide the draft without editing files.
- Clearly separate "journal entry", "decision candidates", and "next-session resume prompt".
- Never commit journal updates unless the user explicitly asks.
