# Engineering Journal

Public-safe journal for AI-assisted engineering sessions on this repository.

This file records concise, durable session summaries. It is not a transcript and should not contain secrets, raw prompt/response dumps, employer-confidential information, unnecessary personal data, private filesystem paths, or private endpoints.

`ENGINEERING_JOURNAL.local.md` may be used for local working notes and is gitignored, but the same sensitive-information exclusions still apply.

## Entry template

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
> ...
```

---

## 2026-12-28 — Session 0: Project governance and engineering journal foundation

**Goal:** Establish project governance, mixed licensing, reusable session prompts, portable agent skills, and a public-safe engineering journal foundation without implementing museum content, routes, styling, or UI.

**Completed work:**
- Added `AGENTS.md` with the repository topology, Node/nvm workflow, build commands, commit style, TypeScript/file naming conventions, licensing boundaries, public-safety rules, and one-milestone AI workflow.
- Added `DECISIONS.md` with initial durable decisions D0001 through D0006.
- Added `NOTICE`, `LICENSE.md`, `LICENSE-CONTENT.md`, and `LICENSE-BRANDING.md` for the mixed-license model.
- Updated `.gitignore` so `/ENGINEERING_JOURNAL.local.md` remains local.
- Verified the existing `site/.nvmrc`, initially pinned to Node 24, then updated it to Node 26 after runtime review.
- Added reusable milestone prompts in `docs/session-prompts/`: `TEMPLATE.md`, `01-opus-design-critique.md`, and `02-content-foundation.md`.
- Added portable Agent Skills in `.agents/skills/`: `engineering-journal`, `commit-message`, and `public-safety-review`.
- Created this public-safe `ENGINEERING_JOURNAL.md` format and first entry.
- Installed and verified the arm64 Node v26.15.1 runtime with npm v11.21.3.
- Ran the Astro production build from `site/` with `nvm use`; `npm run build` passed under Node v26.15.1 and built one static page.

**Findings:**
- The repository began the session with the existing Angular application tracked at the root and an existing untracked Astro scaffold in `site/`; no Angular implementation files were changed.
- The first verification used Node v24.24.0 because that was the pre-existing pin. Follow-up review showed Node 26 is the current Active LTS line and is compatible with the installed Astro dependency tree.
- The pre-existing local Node v26.8.1 installation was an unusable x86_64 binary on this arm64 machine and predated the Node 26 LTS transition; installing the current arm64 Node v26.15.1 resolved that local runtime issue.
- The `sharp` native dependency loaded successfully under Node v26.15.1.
- Because `site/` is untracked, `git diff` alone does not show all pending project files; untracked paths must be reviewed separately when evaluating scope.
- The canonical Apache-2.0 and CC BY-NC-SA 4.0 license texts were included rather than hand-transcribed.

**Decisions:**
- Confirmed D0001: keep the legacy Angular app at the root stable and build the next-generation site in `site/`.
- Confirmed D0002: use `nvm` and `site/.nvmrc`, currently Node 26, for Astro work.
- Confirmed D0003: use the mixed-license model documented in `NOTICE` and the license files.
- Confirmed D0004: no final brand or visual identity has been selected; working titles remain provisional.
- Confirmed D0005: maintain a public engineering journal with an optional gitignored local journal.
- Confirmed D0006: use one-milestone AI sessions with small diffs and end-of-session verification.

**Corrections / mistakes:**
- The first draft of the `commit-message` skill frontmatter had an unquoted description containing a colon, which prevented the skill from surfacing correctly. The descriptions in all three skills were quoted and the YAML frontmatter then parsed successfully.
- Initial runtime documentation followed the Session 0 prompt's Node 24 statement. Before commit, the runtime choice was reevaluated and corrected to Node 26 after confirming Astro compatibility and local arm64 support.

**Open questions:**
- What product and content architecture should the museum-inspired site use after the read-only design critique?
- Which working title, if any, should eventually become final branding?
- Which public facts, media, and provenance details are approved for use in initial content samples?

**AI practice notes:**
- Start with `git status` and treat pre-existing untracked directories as part of the scope boundary rather than assuming they are new session changes.
- Validate new skill metadata immediately; YAML punctuation in descriptions can affect skill discovery.
- Treat runtime versions in prompts as claims to verify, not immutable constraints, especially when a newer Active LTS line is available.
- Keep licensing, prompts, skills, and implementation work in separate small commit groups when the user asks to commit.

**Next-session resume prompt:**
> Run `git status` first. Read `AGENTS.md`, `ENGINEERING_JOURNAL.md`, `DECISIONS.md`, and `docs/session-prompts/01-opus-design-critique.md`. Conduct the read-only product/design critique; do not implement or edit repository files unless explicitly asked to persist selected outcomes.

---

## 2026-12-28 — Session 0 follow-up: Branch naming and solo PR review strategy

**Goal:** Establish branch naming conventions and a lightweight solo PR review strategy aligned with the repository's Conventional Commit + Gitmoji workflow.

**Completed work:**
- Added a branch naming section to `AGENTS.md` using `type/scope/short-kebab-summary` or `type/short-kebab-summary` when no scope is meaningful.
- Added durable decisions D0007 and D0008 to `DECISIONS.md`.
- Documented examples, length/casing rules, milestone scope, long-lived branch exemptions, public-safety constraints, and the rule that urgent fixes use `fix/...` rather than a separate `hotfix` type.
- Added `docs/pr-strategy.md` for lightweight solo PR review, bias checks, software-currency judgment, risk/velocity balance, merge strategy, and mindful engineering.
- Added `.github/pull_request_template.md` as the manual review checklist.
- Added the portable `objective-pr-review` skill for evidence-based review in a fresh session or separate agent context.
- Updated `AGENTS.md` with branch-based PR workflow and clarified that `master` is stable while `dev` is integration.
- Re-ran the Astro production build under Node v26.15.1; `npm run build` passed and built one static page.

**Findings:**
- Conventional Commits standardizes commit messages, not branch names. The repository is therefore adapting its type/scope vocabulary rather than claiming a formal branch naming standard.
- Long-lived branches such as `main`, `master`, and `dev` need explicit exemptions because they do not describe a single type-scoped milestone.
- The repository's current remote default is `master`, while `dev` is the useful integration branch for next-generation work. The PR strategy preserves that reality instead of renaming branches prematurely.
- The originally installed GitHub CLI binary was unusable on this machine because it targeted the wrong CPU architecture. A corrected arm64 GitHub CLI v2.108.0 was installed, but its stored credentials were invalid, so PR creation still requires reauthentication or browser sign-in.
- GitHub automatically applies pull request templates only from the repository default branch. Until the template reaches `master`, PRs into `dev` may need the template copied manually.

**Decisions:**
- Added D0007: use Conventional Commit type and scope vocabulary for branch names.
- Added D0008: use lightweight PR gates for solo development.

**Corrections / mistakes:**
- The first branch naming draft compressed scope and summary into one hyphenated segment. User feedback corrected the format to slash-separated `type/scope/short-kebab-summary`, which maps more clearly to `type(scope): summary` commit messages.

**Open questions:**
- Whether future pull request workflow should require the branch type to match the primary commit type or the pull request title type.
- Whether GitHub branch protection or merge rules should be configured after the solo PR workflow is validated in practice.
- Whether `dev` to `master` promotion should be milestone-based, date-based, or purely manual.

**AI practice notes:**
- When adapting a standard beyond its defined scope, state that explicitly instead of implying the standard covers the new use case.

**Next-session resume prompt:**
> Run `git status` first. Read `AGENTS.md`, `ENGINEERING_JOURNAL.md`, `DECISIONS.md`, and `docs/session-prompts/01-opus-design-critique.md`. Conduct the read-only product/design critique; do not implement or edit repository files unless explicitly asked to persist selected outcomes.

---

## 2026-12-28 — Session 0 follow-up: Pull request template refinement

**Goal:** Research concise, visually scannable pull request templates and refine the repository template around Conventional Commit + Gitmoji workflow, testing evidence, release notes, screenshots, and review emoji triage.

**Completed work:**
- Researched pull request template practices from a survey of popular open-source repositories, SoundCloud's template guidance, and contemporary PR-description guidance.
- Redesigned `.github/pull_request_template.md` with visible sections for description, type/scope, testing, risk/rollback, release notes, screenshots, non-goals, and a concise review checklist.
- Added collapsible sections for the Conventional Commit + Gitmoji reference, extended mindful-engineering checklist, implementation notes, and follow-ups.
- Added a visible PR review emoji guide covering blocking, defect, verification, security/licensing, clarification, suggestion, and praise/confirmation markers.
- Added pull request template design principles to `docs/pr-strategy.md`.

**Findings:**
- The most common visible open-source templates center on two prompts: what changed/why and how it was verified. Long checklists are most useful for high-volume projects and can otherwise impose unnecessary form-filling cost.
- SoundCloud's template demonstrates the value of scope, implementation notes, screenshots, concrete test steps, and a compact review-feedback emoji guide.
- Markdown comments, task lists, tables, code blocks, and collapsible `<details>` sections can keep a rendered PR easy to scan while preserving deeper guidance for authors and reviewers.
- Release-note sections are most valuable when tied to automation, but a concise manual release-note block is still useful for this repository's deliberate `dev`-to-`master` promotion workflow.
- Gitmoji is formally a commit-message emoji convention. This repository adapts emoji markers locally for PR review triage rather than treating that adaptation as part of the Gitmoji standard.
- Markdown hard-break trailing spaces conflict with the repository's whitespace hygiene; bullets are a cleaner way to keep template fields visually separate.

**Decisions:**
- Keep screenshots/recordings visible in the template because visual evidence is high-value for UI work and the section can be deleted for non-visual changes.
- Keep extended bias, software-currency, engineering-quality, implementation, and follow-up prompts in collapsible sections so the first rendered view remains concise.
- Treat release notes as manual one-sentence summaries unless release automation is added later.

**Corrections / mistakes:**
- The first redesign placed screenshots inside an optional collapsed section. User feedback clarified that screenshots are a valued first-class section, so the template now keeps them visible.
- The first redesign used Markdown trailing-space hard breaks. Those were replaced with bullets so `git diff --check` remains clean.

**Open questions:**
- Whether release-note automation should eventually generate release notes from Conventional Commit titles during `dev`-to-`master` promotion.
- Whether the review emoji guide should remain minimal or expand after several real PRs reveal how it is used in practice.

**AI practice notes:**
- Research should inform the design but not automatically maximize template length; fields must earn their place by giving reviewers information the diff cannot provide.
- User feedback about workplace familiarity is product context, but it should be adapted to this solo repository's risk and scale rather than copied wholesale.

**Next-session resume prompt:**
> Run `git status` first. Read `AGENTS.md`, `ENGINEERING_JOURNAL.md`, `DECISIONS.md`, and `docs/pr-strategy.md`. Review the open foundation and stacked PR-strategy pull requests, run `objective-pr-review` in a fresh context before merging non-trivial work, and merge in dependency order only after review is complete.
