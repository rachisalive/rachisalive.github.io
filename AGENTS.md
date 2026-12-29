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

Use small, logical Conventional Commits with a Gitmoji-inspired intent emoji in the subject:

```text
type(scope): short imperative summary ✨
```

Example:

```text
feat(site): add museum lobby ✨
```

Rules:

- Use lowercase types and scopes.
- Keep the exact `type(scope):` prefix machine-readable so squash-merge subjects remain compatible with `release-please`.
- Use an all-lowercase imperative summary.
- Put one actual Unicode emoji at the end of the subject; do not use `:shortcode:` text.
- Keep the subject concise, preferably under 72 characters including the emoji.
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

## Branch naming

Conventional Commits does not define branch names. This project adapts the same type and scope vocabulary so branches are easy to scan and align with their primary commit intent:

```text
type/scope/short-kebab-summary
```

If there is no meaningful scope, use:

```text
type/short-kebab-summary
```

Examples:

```text
feat/site/add-museum-lobby
fix/site/correct-content-schema
docs/governance/establish-branch-naming
chore/site/upgrade-astro
```

Rules:

- Use the same lowercase types as commit messages, such as `feat`, `fix`, `docs`, `chore`, `refactor`, `style`, `test`, `build`, `ci`, or `licensing`.
- Use a lowercase scope when the affected area is clear, such as `site`, `docs`, `skills`, `licensing`, `governance`, or `journal`.
- Use kebab-case for the summary; do not use spaces, parentheses, colons, underscores, or emoji in branch names.
- Prefer a concise imperative or outcome-oriented summary, normally under 60 characters total.
- Keep one milestone or tightly related concern per branch.
- Choose the type from the branch's primary purpose; do not use `hotfix` as a branch type. Use `fix/...` even for urgent fixes.
- Long-lived branches such as `main` and `dev` are exempt.
- Do not include secrets, private paths, unnecessary personal data, employer-confidential information, or confidential client/project names in branch names.
- Branch names complement but do not replace properly formatted commit messages.

## Inclusive language

- Use `main` and `dev` branch names and neutral terms such as stable, default, primary, release, or deployment-artifact branch.
- Use precise alternatives such as `allowlist` and `denylist` when list semantics are needed.
- Do not introduce outdated exclusionary metaphors in new code, documentation, branch names, comments, commit messages, or review language.
- Literal third-party URLs, API names, or legacy configuration keys may remain in frozen legacy files when changing them would break compatibility; do not propagate them into new work.

## Pull request workflow

Use pull requests as lightweight review gates even though this is currently a solo-developed project. The PR is a quality boundary, not a permission mechanism.

- Treat `dev` as the integration/source branch for next-generation work.
- Treat `main` as a legacy branch of generated output, not the source of truth, until it is migrated to the production source branch.
- Never edit `gh-pages` by hand. GitHub Actions writes production to its root and PR previews to `preview/pr-<number>/`.
- Build internal links and asset URLs in `site/` from `import.meta.env.BASE_URL` so they work inside PR previews.
- Create milestone branches from `dev` using the branch naming convention.
- Open milestone PRs into `dev`; do not open source-work PRs into `main` while it remains a deployment-artifact branch.
- Until `main` is migrated, merging `site/` changes to `dev` deploys them to production.
- Use `release-please` release PRs as the release-notes review gate; do not auto-merge them.
- Follow `docs/pr-strategy.md` and use `.github/pull_request_template.md`.
- Keep PRs small, coherent, and reviewable in one sitting.
- Run the `objective-pr-review` skill in a fresh session or separate agent context before merging non-trivial work.
- Direct commits to `dev` should be rare; prefer a PR even for solo work.
- Do not merge with failing verification, unresolved public-safety findings, unresolved objective-review blockers, or unclear rollback risk.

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
4. Create or confirm a milestone branch using the branch naming convention.
5. Confirm the session's milestone and non-goals before implementing.
6. Keep diffs small and scoped to the milestone.
7. Do not modify the existing Angular application unless explicitly requested.
8. Run the relevant build before completion; for Astro work, run `npm run build` from `site/` after `nvm use`.
9. Update `ENGINEERING_JOURNAL.md` at the end of the session.
10. Add entries to `DECISIONS.md` only for durable architectural, product, licensing, or workflow decisions.
11. For non-trivial PR work, run the `objective-pr-review` skill in a fresh session or separate agent context before merge.
12. Propose commit messages, but do not commit unless the user explicitly asks.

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
