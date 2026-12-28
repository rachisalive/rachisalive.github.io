# AGENTS.md

Project-specific operating instructions for AI agents and human contributors.

## Project overview

This repository contains two web applications:

- **Existing Angular application at the repository root** — the established personal site implementation, with source in `src/`, configuration in `angular.json`, and dependencies in the root `package.json`. Treat this application as stable legacy code. Do not modify it unless the user explicitly asks.
- **New Astro application in `site/`** — the active foundation for the next-generation, museum-inspired personal site. New implementation work belongs here unless the user says otherwise.

Governance and licensing files live at the repository root. Reusable AI session prompts live in `docs/session-prompts/`. Portable agent skills live in `.agents/skills/`.

No final brand name has been selected. Treat all working titles as provisional; do not hard-code a working title as finalized branding, copy, metadata, or visual identity.

## Runtime and package management

Use `nvm` for Node.js. The Astro application pins its Node version in `site/.nvmrc`; the current major version is **Node 26**.

Use these commands for Astro work:

```sh
cd site
nvm use
npm install   # only when dependencies change or node_modules is missing
npm run build
```

If `nvm` is not already loaded in a shell, load it first:

```sh
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
```

Do not use the root Angular `package.json` scripts for Astro work.

## Commit style

Use small, logical Conventional Commits with Gitmoji in the subject:

```text
type(scope): <emoji> short imperative summary
```

Example:

```text
feat(site): ✨ add museum lobby
```

Rules:

- Use lowercase types and scopes.
- Use the imperative mood in the subject.
- Keep the subject concise, preferably under 72 characters.
- Put context, rationale, and licensing notes in the commit body when needed.
- Do not commit unless the user explicitly asks.
- When changes span unrelated concerns, propose separate small commits instead of one broad commit.

Useful type/emoji pairings:

| Type | Typical emoji | Use |
| --- | --- | --- |
| `feat` | ✨ | New user-facing capability |
| `fix` | 🐛 | Bug fix |
| `docs` | 📝 | Documentation or prompts |
| `chore` | 🔧 | Tooling, configuration, maintenance |
| `refactor` | ♻️ | Behavior-preserving restructuring |
| `style` | 🎨 | Formatting or visual styling, depending on context |
| `test` | ✅ | Tests |
| `build` | 📦 | Build system or dependencies |
| `ci` | 👷 | Continuous integration |
| `licensing` | 📄 | License or rights documentation |

## TypeScript and file style

- Use `camelCase` for variables and functions.
- Use `PascalCase` for types, interfaces, classes, and components.
- Use `UPPER_SNAKE_CASE` only for true global constants.
- Use kebab-case for routes and content filenames.
- Prefer small, explicit modules and typed boundaries over implicit conventions.
- Follow the nearest existing file's formatting and framework idioms before introducing new patterns.
- Do not add or remove comments unless asked, except for documentation required by the milestone.

## AI-assisted engineering workflow

Use one milestone per session. At the start of every implementation session:

1. Run `git status` before reading or changing files.
2. Read `AGENTS.md`, `ENGINEERING_JOURNAL.md`, and `DECISIONS.md`.
3. Read the relevant prompt file in `docs/session-prompts/`.
4. Confirm the session's milestone and non-goals before implementing.
5. Keep diffs small and scoped to the milestone.
6. Do not modify the existing Angular application unless explicitly requested.
7. Run the relevant build before completion; for Astro work, run `npm run build` from `site/` after `nvm use`.
8. Update `ENGINEERING_JOURNAL.md` at the end of the session.
9. Add entries to `DECISIONS.md` only for durable architectural, product, licensing, or workflow decisions.
10. Propose commit messages, but do not commit unless the user explicitly asks.

## Engineering journal and decisions

`ENGINEERING_JOURNAL.md` is the public-safe narrative record of AI-assisted engineering sessions. It should summarize outcomes, findings, corrections, open questions, and next steps without exposing sensitive information.

`ENGINEERING_JOURNAL.local.md` is ignored by git and may hold private working notes that are not appropriate for publication. Even in the local journal, never store secrets, raw transcripts, employer-confidential information, personal data, access tokens, or private filesystem paths.

`DECISIONS.md` is not a session log. Add only decisions that are expected to remain relevant across sessions.

## Licensing and rights boundaries

This repository uses a mixed-license model:

| Material | License / rights |
| --- | --- |
| Site implementation code | Apache-2.0 (`LICENSE.md`) |
| Written and public content | CC BY-NC-SA 4.0 (`LICENSE-CONTENT.md`) |
| Rachel Odumu name, likeness, personal media, resume files, branding, visual identity, and distinctive site presentation | All Rights Reserved (`LICENSE-BRANDING.md`) |
| Third-party assets | Their original licenses |

Read `NOTICE` before copying, generating, or publishing content. Never use licensing ambiguity as a reason to copy personal media, resume files, distinctive presentation, or third-party assets into new work.

## Public-safety rules

Before committing or publishing:

- Do not include secrets, tokens, credentials, private keys, `.env` values, or unpublished private endpoints.
- Do not include employer-confidential information or confidential client information.
- Do not include private filesystem paths, private account identifiers, or unnecessary personal data.
- Do not paste raw AI transcripts into repository files.
- Do not fabricate biographical facts, employment history, credentials, dates, quotations, or endorsements.
- Use the `public-safety-review` skill before proposing commits for public-facing content.
