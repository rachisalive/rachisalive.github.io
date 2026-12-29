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
- Updated `AGENTS.md` with branch-based PR workflow and documented the then-current assumption that the legacy deployment branch was stable while `dev` was integration.
- Re-ran the Astro production build under Node v26.15.1; `npm run build` passed and built one static page.

**Findings:**
- Conventional Commits standardizes commit messages, not branch names. The repository is therefore adapting its type/scope vocabulary rather than claiming a formal branch naming standard.
- Long-lived branches such as `main` and `dev` need explicit exemptions because they do not describe a single type-scoped milestone.
- The repository's remote default at that time was the legacy deployment branch, while `dev` was the useful integration branch for next-generation work. Later investigation showed that the deployment branch contained generated artifacts rather than source.
- The originally installed GitHub CLI binary was unusable on this machine because it targeted the wrong CPU architecture. A corrected arm64 GitHub CLI v2.108.0 was installed, but its stored credentials were invalid, so PR creation still requires reauthentication or browser sign-in.
- GitHub automatically applies pull request templates only from the repository default branch. Until the branch/deployment architecture is coherent, PRs into `dev` may need the template copied manually.

**Decisions:**
- Added D0007: use Conventional Commit type and scope vocabulary for branch names.
- Added D0008: use lightweight PR gates for solo development.

**Corrections / mistakes:**
- The first branch naming draft compressed scope and summary into one hyphenated segment. User feedback corrected the format to slash-separated `type/scope/short-kebab-summary`, which maps more clearly to `type(scope): summary` commit messages.

**Open questions:**
- Whether future pull request workflow should require the branch type to match the primary commit type or the pull request title type.
- Whether GitHub branch protection or merge rules should be configured after the solo PR workflow is validated in practice.
- Whether release/deployment promotion should be milestone-based, date-based, or purely manual.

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
- Release-note sections are most valuable when tied to automation, but a concise manual release-note block can still support deliberate release/deployment promotion.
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
- Whether release-note automation should eventually generate release notes from Conventional Commit titles during release/deployment promotion.
- Whether the review emoji guide should remain minimal or expand after several real PRs reveal how it is used in practice.

**AI practice notes:**
- Research should inform the design but not automatically maximize template length; fields must earn their place by giving reviewers information the diff cannot provide.
- User feedback about workplace familiarity is product context, but it should be adapted to this solo repository's risk and scale rather than copied wholesale.

**Next-session resume prompt:**
> Run `git status` first. Read `AGENTS.md`, `ENGINEERING_JOURNAL.md`, `DECISIONS.md`, and `docs/pr-strategy.md`. Review the open foundation and stacked PR-strategy pull requests, run `objective-pr-review` in a fresh context before merging non-trivial work, and merge in dependency order only after review is complete.

---

## 2026-12-28 — Session 0 follow-up: Template simplification, inclusive terminology, and release-please

**Goal:** Simplify the pull request template, adopt more inclusive branch/language conventions, and choose a durable release-notes model.

**Completed work:**
- Reduced `.github/pull_request_template.md` from 141 raw lines and approximately 49 first-glance visible lines to 79 raw lines and approximately 35 first-glance visible lines.
- Moved Conventional Commit + Gitmoji title guidance into non-rendering HTML comments.
- Merged the core review checklist into `Testing`, kept concise `Screenshots` and `Release notes` sections, retained one compact collapsible mindful-review prompt, and shortened the review emoji guide.
- Compared manual curated release notes, GitHub-generated release notes, and `release-please`; the user selected `release-please`.
- Added `.github/workflows/release-please.yml`, `release-please-config.json`, `.release-please-manifest.json`, `version.txt`, and `CHANGELOG.md` using the `simple` manifest release strategy targeting `dev`.
- Pinned `release-please-action` to the v5.0.4 commit rather than using a floating tag.
- Renamed the legacy deployment branch to `main` after explicit user confirmation despite the artifact-branch mismatch and possible Pages interruption.
- Updated `angular.json` so the legacy Angular deployment configuration targets `main`.
- Updated governance, decisions, and journal language to use inclusive terminology. Added D0009 and D0010.
- Updated the Angular CLI documentation link to use that project's current default branch name.
- Ran a `release-please` v17.13.1 dry run against the remote strategy branch; it recognized the bootstrap SHA and correctly opened zero release PRs because no user-facing `feat`/`fix` commits exist yet.
- Renamed the visible PR template section from `Summary` to `Description`.
- Standardized commit subjects and PR titles as `type(scope): short imperative summary ✨` so titles are cleaner while remaining compatible with squash merging and `release-please`.

**Findings:**
- The legacy branch previously treated as stable was not a normal source branch. It contained generated GitHub Pages deployment output, while `dev` contained the actual source tree.
- GitHub Pages was configured for legacy publishing from that deployment branch at the repository root. After the rename, the Pages source reported `main` and the most recent Pages build completed successfully.
- The branch rename was accompanied by a GitHub-created `Delete CNAME` commit on `main`. The Pages configuration already reported no custom domain before the rename, and the file remains recoverable from the parent commit if needed.
- The local `main` branch had pre-existing divergence from the remote deployment branch and was left otherwise untouched; it should not be treated as authoritative.
- GitHub pull request templates auto-populate only from the repository default branch. Because the default branch is currently the deployment-artifact branch rather than the `dev` source branch, the template still must be copied manually until deployment/default-branch architecture is migrated.
- `release-please` fits this project better than fully automatic publishing because it preserves a release PR as a deliberate human review gate. Its manifest/bootstrap configuration prevents legacy non-Conventional Commit history from becoming release-note input.
- The repository squash-merge setting uses the PR title plus commit details, but `release-please` parses the final squash commit subject as one release-note unit. A pipe-separated visual title would be ignored unless manually corrected during merge.
- `release-please-action` v5 requires Node 24 in the GitHub Actions runtime; v5.0.4 was current, published more than seven days before adoption, and had only a small release-please dependency bump in its latest patch.
- Two unavoidable legacy compatibility terms remain in frozen Angular files: one upstream Protractor URL whose repository still uses its old default branch name, and one legacy TSLint rule key. They are compatibility literals, not project terminology.

**Decisions:**
- Added D0009: rename the legacy deployment branch and use inclusive language while recognizing that `main` is a transitional deployment-artifact branch.
- Added D0010: use `release-please` with the `simple` manifest strategy targeting `dev` for release notes.
- Kept release-note impact in the PR template as a concise checkbox because `release-please` derives notes primarily from Conventional Commit subjects.
- Added D0011: use release-please-compatible commit/PR titles with an imperative summary and trailing Gitmoji-inspired Unicode emoji.

**Corrections / mistakes:**
- The initial branch strategy treated the legacy deployment branch as though it were a stable source branch. Inspecting the branch contents showed that it was generated deployment output, so the topology documentation was corrected.
- The first template iteration put detailed Conventional Commit guidance in a visible collapsible reference. User feedback correctly moved that guidance into non-rendering comments and favored shorter `Testing` and `Screenshots` sections.
- The first release-notes iteration assumed manual notes might remain the primary model. Comparing options led to `release-please` as the selected system of record.
- The simplified template initially used `Summary`; user feedback corrected the visible section name to the clearer workplace-aligned term `Description`.
- The first title-format draft placed the emoji immediately after the type/scope prefix. User feedback favored a cleaner visual title, and the final compromise keeps the machine-readable prefix while moving the emoji to the end.
- The first trailing-emoji draft capitalized the summary like a title. User feedback corrected the project convention back to an all-lowercase imperative summary.

**Open questions:**
- How should the future deployment migration separate source, release, and artifact branches without interrupting the live site?
- Should the repository default branch eventually become `dev` or a new source-oriented stable branch after deployment migration?
- Was removing the legacy `CNAME` file acceptable long-term, or should a custom domain be restored deliberately?
- How should the pre-existing divergent local `main` branch be reconciled or archived without losing any intentionally kept local work?
- Will the default GitHub token provide sufficient `release-please` behavior once future CI checks exist?
- Should the bootstrap SHA be replaced by normal tag-based release history after the first successful release?

**AI practice notes:**
- Branch names alone do not reveal branch semantics; inspect branch contents and deployment configuration before designing topology.
- User preferences should be honored, but agents should still surface operational risks and confirm before changing live publishing infrastructure.
- A template can become shorter by moving reference material into comments and combining related checklists rather than deleting the judgment those prompts represent.

**Next-session resume prompt:**
> Run `git status` first. Read `AGENTS.md`, `ENGINEERING_JOURNAL.md`, `DECISIONS.md`, and `docs/pr-strategy.md`. Review PR #2 and stacked PR #3 in dependency order with a fresh `objective-pr-review`; pay special attention to the transitional `main` deployment-artifact branch, the release-please workflow, and the need for a future deployment migration before merging.

---

## 2026-12-28 — PR previews and Astro deployment

**Goal:** Add free live PR previews and deploy the Astro site with GitHub Actions.

**Completed work:**
- Seeded `gh-pages` from the live files and switched the GitHub Pages source to it from `main`.
- Added `preview.yml` for PR previews and `deploy.yml` for production, with actions pinned to commits.
- Made favicon URLs respect the Astro base path and excluded `/preview/` from crawlers.
- Added D0012.
- Fixed a review finding: previews are now removed when a PR stops changing `site/`, including after a base-branch change.
- Renamed the generated-output branch to `legacy-site` and `dev` to `main`, now the default and production source branch.
- Replaced the preview tool comment with a project one.
- Added a preview cleanup sweep for PRs that were closed with conflicts.
- Verified the production deploy, preview removal on close, and cleanup of a conflicted PR on the live site.
- Set `rachelodumu.com` as the GitHub Pages custom domain and pointed its DNS records at GitHub Pages, with HTTPS enforced.

**Findings:**
- GitHub Pages supports one custom domain per repository, so previews use a path instead of a subdomain.
- Squarespace's default DNS records include an `HTTPS` record that must be removed along with the `A` and `www` records.
- GitHub Pages cancels an older build when a newer one starts, so the preview workflow accepts any finished build that includes its commit.
- GitHub blocks `pull_request_target` by default in public repositories, so the first conflicted-PR cleanup design failed at startup. The sweep avoids weakening that protection.

**Open questions:**
- Should the legacy Angular app be removed from `main`? All open Dependabot PRs are for it. This is best done before Session 02.
- When should the transitive `svgo` advisories in `site/` be reviewed?

**AI practice notes:**
- Check current platform defaults before choosing a privileged workflow trigger.
- Test automation with temporary PRs, including failure cases, rather than trusting a passing build.

**Next-session resume prompt:**
> Run `git status` first. Read `AGENTS.md`, `ENGINEERING_JOURNAL.md`, and `DECISIONS.md` (especially D0012). Then follow `docs/session-prompts/01-opus-design-critique.md` as a read-only session.

---

## 2026-12-28 — Session 1: Design critique and product direction

**Goal:** Critique the museum concept, explore alternatives, and agree on a direction before building.

**Completed work:**
- Completed the read-only critique in `docs/session-prompts/01-opus-design-critique.md`.
- Compared alternative concepts, searched for similar sites, and reviewed three reference sites chosen by the owner.
- Added D0013 and D0014. No site code changed.

**Findings:**
- The production homepage was still the Astro placeholder, and the old `/resume` and `/work` URLs returned 404.
- Basketball portfolios, shadow sculptures, and framed 3D portals already exist. The owner's own stories are what will make this site distinct.
- The reference sites share small, personal spaces with familiar objects. They loaded roughly 5 to 17 MB in a narrow window, so their mood is a better model than their weight.
- Biography is All Rights Reserved while written content is CC BY-NC-SA, so the terms for autobiographical writing are unclear.

**Decisions:**
- Added D0013: build a personal museum with plain navigation.
- Added D0014: keep content static and make 3D an enhancement.
- Approved a homepage intro and contact links. Both were revised in the homepage session, and the current versions are in `site/src/pages/index.astro`.
- Moved 3D scene building to a later session. The order before it is homepage, first real content, content structure, then visual direction.

**Corrections / mistakes:**
- The critique first advised using museum ideas only as a method. The owner's exhibition idea supplied the missing content, so the museum became the concept again.

**Open questions:**
- Which license should cover autobiographical writing?
- Should the 2021 and 2022 resume files stay in the public repository?
- Should `docs/session-prompts/02-content-foundation.md` drop its default `galleries` type and wait for the first real content?

**AI practice notes:**
- Personal stories and reference sites clarified the direction faster than abstract concept lists.

**Next-session resume prompt:**
> Run `git status` first. Read `AGENTS.md`, `ENGINEERING_JOURNAL.md`, and `DECISIONS.md` (especially D0013 and D0014). Replace the Astro placeholder in `site/` with a simple, fast homepage containing the approved intro and links from this entry. Do not add 3D, a resume, or empty sections.

---

## 2026-12-29 — Homepage

**Goal:** Replace the Astro placeholder with a simple, static homepage.

**Completed work:**
- Built `site/src/pages/index.astro` with the intro, LinkedIn and GitHub links, a title, description, canonical URL, and social sharing text.
- Set `site` in `site/astro.config.mjs` so previews also point their canonical URL at production.
- Revised the approved intro with the owner. The final wording is in the page source.
- Left the email link off for now at the owner's request, and added LinkedIn and GitHub brand icons to the other links. The inline SVGs are from Font Awesome Free 6.7.2 (CC BY 4.0) and keep their attribution comments.
- Replaced the Astro favicon with an original pixel laptop showing the owner's initials, in SVG, ICO, and Apple touch icon formats. It is a stand-in and does not settle the branding left open in D0004.
- Kept the styling to a system font, a centered column, olive links, and a white or black background that follows the system setting.
- Passed `npm run build`. Checked widths from 280 to 1440 px, phone landscape, dark mode, and doubled text size in headless Chrome, with no horizontal overflow and no scripts on the page. Link contrast is at least 7:1.

**Findings:**
- The owner's first font choice, Optimist, is Capital One's custom typeface with no public license found.
- The unused `@astrojs/vue` integration still writes a client bundle to `dist/`. The page does not load it.

**Corrections / mistakes:**
- A second draft added a web font, an off-white background, a door drawing, and a casual sign-off. The owner rejected them, and found the sign-off unprofessional, so the page returned to the simpler first draft.

**Open questions:**
- Should the Vue integration be removed until a component needs it?
- Which image, if any, should appear in social sharing cards?
- What should the refined logo and brand be? The owner wants to explore this in a later session.

**Next-session resume prompt:**
> Run `git status` first. Read `AGENTS.md`, `ENGINEERING_JOURNAL.md`, and `DECISIONS.md` (especially D0013 and D0014). The next step after the homepage is the first real content. Agree on what it is before building.
