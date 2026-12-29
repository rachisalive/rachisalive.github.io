# DECISIONS.md

Durable architectural, product, licensing, and workflow decisions for this repository.

This file is not a session journal. Record only decisions expected to matter across sessions. Use reverse-chronological entries and include enough context that a future agent can apply the decision without reading old transcripts.

## Entry format

```text
## YYYY-MM-DD — DNNNN: Short decision title

**Decision:** ...
**Context:** ...
**Consequences:** ...
```

---

## 2026-12-28 — D0001: Keep the legacy Angular app and start the next site in Astro

**Decision:** Keep the existing Angular application at the repository root stable and place new implementation work in the Astro application under `site/`.

**Context:** The root application is an established personal site. The next-generation museum-inspired site is being built separately rather than through an in-place rewrite.

**Consequences:** Agents must not modify root Angular source or configuration unless explicitly asked. New routes, content infrastructure, and presentation work should target `site/`.

## 2026-12-28 — D0002: Manage the Astro runtime with nvm and `site/.nvmrc`

**Decision:** Use `nvm` for Node.js version selection and pin the Astro application's version in `site/.nvmrc`. The current major version is Node 26.

**Context:** The root Angular application and the new Astro application have different runtime expectations. A local version pin reduces accidental use of the wrong Node version. Node 26 is the current Active LTS line and provides a longer support runway for the new Astro application than Node 24.

**Consequences:** Astro commands should be run after `cd site` and `nvm use`. Update `site/.nvmrc` and this decision if the supported Node major version changes.

## 2026-12-28 — D0003: Use a mixed-license model

**Decision:** License site implementation code under Apache-2.0; written and public content under CC BY-NC-SA 4.0; Rachel Odumu name, likeness, personal media, resume files, branding, visual identity, and distinctive site presentation as All Rights Reserved; and third-party assets under their original licenses.

**Context:** The project combines reusable software, public writing, personal identity material, and third-party assets. A single license cannot accurately cover all of those categories.

**Consequences:** Contributors and agents must check `NOTICE` and the three license files before copying or generating material. The Apache license for code does not grant rights in personal identity, branding, content, or distinctive presentation.

## 2026-12-28 — D0004: Treat branding as unresolved until explicitly decided

**Decision:** No final brand name or visual identity has been selected. Working titles are provisional and must not be represented as final branding.

**Context:** Museum-inspired naming and presentation are still being explored.

**Consequences:** Agents should use neutral placeholders or descriptive language such as "the museum-inspired personal site" until the user makes a durable branding decision. Do not hard-code a working title into licenses, metadata, navigation, or final copy.

## 2026-12-28 — D0005: Keep a public engineering journal plus an ignored local journal

**Decision:** Maintain `ENGINEERING_JOURNAL.md` as a public-safe engineering journal. Support an optional ignored `ENGINEERING_JOURNAL.local.md` for private working notes.

**Context:** The project uses AI-assisted development and benefits from a durable record of what happened, what was learned, and what should happen next. Some working notes may not be appropriate for publication, but sensitive information still must not be stored in the repository or local journal.

**Consequences:** Every implementation session should end by updating the public journal. `ENGINEERING_JOURNAL.local.md` is gitignored, but it must still never contain secrets, raw transcripts, employer-confidential information, personal data, or private filesystem paths.

## 2026-12-28 — D0006: Use one-milestone AI sessions

**Decision:** AI-assisted work should be organized as one milestone per session, with governance files read at the start and a build plus journal update before completion.

**Context:** Small, inspectable increments are easier to review, license correctly, and keep public-safe.

**Consequences:** Agents should avoid combining unrelated implementation, branding, deployment, and content work in one diff. Session prompts in `docs/session-prompts/` define milestone boundaries.

## 2026-12-28 — D0007: Name branches with Conventional Commit type and scope vocabulary

**Decision:** Use `type/scope/short-kebab-summary` for branch names, or `type/short-kebab-summary` when no meaningful scope exists. Branch types should use the same vocabulary as commit types. Long-lived branches such as `main` and `dev` are exempt.

**Context:** Conventional Commits standardizes commit messages, not branch names. Adapting the same type/scope vocabulary keeps branch intent visible and consistent with the repository's small-commit workflow without introducing a conflicting branching taxonomy.

**Consequences:** Branch naming rules are documented in `AGENTS.md`. Agents should create branch names that reflect the primary type and scope of the milestone, keep them concise and kebab-case, and avoid `hotfix` as a type in favor of `fix/...`. Branch names do not replace properly formatted Conventional Commit + Gitmoji commit messages.

## 2026-12-28 — D0008: Use lightweight PR gates for solo development

**Decision:** Use `dev` as the integration/source branch for next-generation work. Create type/scope milestone branches from `dev`, open PRs into `dev`, use the pull request template, and run the `objective-pr-review` skill before merging non-trivial work. Branch topology and release/deployment promotion are refined by D0009.

**Context:** The repository is primarily maintained by one developer. PRs are useful as review boundaries even without a separate human approver. A lightweight solo PR process can counter confirmation, novelty, sunk-cost, speed, ownership, automation, and complexity biases while preserving fast iteration.

**Consequences:** The detailed strategy lives in `docs/pr-strategy.md`, the merge checklist lives in `.github/pull_request_template.md`, and the evidence-based review workflow lives in `.agents/skills/objective-pr-review/SKILL.md`. Direct commits to `dev` should be rare. Squash merging is the default for focused PRs, while merge commits may be used when preserving independently meaningful commits is valuable.

## 2026-12-28 — D0009: Rename the legacy deployment branch and use inclusive language

**Decision:** Rename the legacy GitHub Pages deployment-artifact branch to `main`, but do not treat `main` as the stable source of truth while it contains generated deployment output rather than source. Use inclusive, precise language in new project documentation and code, including `allowlist` and `denylist` when list semantics are needed. Literal third-party URLs, API names, or legacy configuration keys may remain in frozen legacy files only when changing them would break compatibility.

**Context:** The repository owner prefers ethical terminology. Investigation also revealed that the legacy branch previously used for GitHub Pages was not a normal stable source branch: it contains generated deployment output, while `dev` contains source. Renaming it improves terminology but does not solve the underlying deployment-architecture mismatch.

**Consequences:** `dev` remains the source integration branch for next-generation work. `main` is a transitional deployment-artifact branch and should not receive source-work PRs. `angular.json` targets `main` for legacy GitHub Pages deployment consistency. A future deployment milestone must separate source, release, and deployment responsibilities before the repository default branch and PR-template behavior can be considered coherent.

## 2026-12-28 — D0010: Use release-please for release notes

**Decision:** Adopt `release-please` with the `simple` manifest release strategy, targeting `dev`, to maintain release PRs, `CHANGELOG.md`, `version.txt`, tags, and GitHub Releases from Conventional Commit subjects. Use a bootstrap SHA so legacy non-Conventional Commit history is not treated as release-note input. Treat release PR review and merge as the deliberate release decision.

**Context:** The project already uses Conventional Commit + Gitmoji subjects. `release-please` provides more structure than manual release notes while preserving a human review gate, and it is a better fit for this solo static-site project than fully automatic publishing.

**Consequences:** User-facing PR titles should be release-note ready, especially `feat` and `fix` PRs. Internal documentation, chore, and governance PRs should use accurate types so generated release notes remain meaningful. The workflow is pinned to a specific `release-please-action` commit and uses the default GitHub token unless future CI requirements justify a dedicated GitHub App or token. The setup should be reevaluated after the deployment branch architecture is migrated.

## 2026-12-28 — D0011: Use release-please-compatible titles with trailing intent emoji

**Decision:** Use `type(scope): short imperative summary ✨` for commit subjects and pull request titles. Keep `type` and `scope` lowercase, use an all-lowercase imperative summary, and place one actual Unicode emoji at the end. Preserve the exact `type(scope):` prefix because squash-merged PR titles become commit subjects that `release-please` parses.

**Context:** A visually simpler pipe-separated title format would not parse as a Conventional Commit and could cause changes to disappear silently from generated release notes. Moving the emoji to the end provides a cleaner title style while preserving release automation. This is a local adaptation that uses Gitmoji emoji meanings but not Gitmoji's traditional leading placement.

**Consequences:** Historical commits do not need to be rewritten. Future PR titles and squash-merge commit subjects must retain the machine-readable prefix. Use Unicode emoji consistently rather than shortcode text such as `:sparkles:` so subjects do not depend on platform-specific shortcode rendering. Branch-commit details in a squash body remain useful context but do not become independent changelog entries.

## 2026-12-28 — D0012: Host production and PR previews on GitHub Pages from one repository

**Decision:** Serve GitHub Pages from a `gh-pages` branch written only by GitHub Actions. Production lives at the root and PR previews live at `/preview/pr-<number>/`. Short-lived PR branches are squash merged into `main`, the production source, without a permanent `dev` or QA branch. This supersedes the branch topology in D0008 and D0009 and the `dev` target in D0010.

**Context:** The owner wants free live previews without a second repository. GitHub Pages allows one custom domain per repository, so a separate preview subdomain would need another repository or host.

**Consequences:** Merging `site/` changes to `main` deploys production. The former `main` is archived as `legacy-site`, and the Angular deploy target was removed so it cannot push generated files to `main`. Site links must respect Astro's base path. Previews are public and share an origin with production. Cloudflare remains an option if subdomain previews become worthwhile.

## 2026-12-28 — D0013: Build a personal museum with plain navigation

**Decision:** Organize the site as a personal museum whose first exhibition is about the screens the owner grew up with. "Every Screen I've Loved" is its working title. Serve recruiters first and curious visitors second. Use plain menu labels: Work, Exhibition, Takes, Making of, and About. Add each label only when its section has content.

**Context:** A design critique found that the museum idea risked being an empty institution with confusing navigation. A specific first exhibition gives it real content, and plain labels let recruiters reach the work quickly. The owner is new to Blender and Three.js, so "Making of" shows that learning openly.

**Consequences:** Museum ideas shape curation and presentation, not navigation names. The exhibition title remains provisional under D0004. Because the repository is public, drafts are public too: never commit private material or non-public employer information, even with a draft status.

## 2026-12-28 — D0014: Keep content static and make 3D an enhancement

**Decision:** Render all essential content as static HTML. Load Three.js scenes afterward, and always provide a complete version without 3D.

**Context:** The owner wants to use Blender and Three.js without making recruiters wait or hiding content from search engines and assistive technology.

**Consequences:** The owner's name, role, work, and contact links must never depend on a 3D scene loading. Scenes need a still-image fallback, reduced-motion support, and standard controls for every gesture. Main content should appear within 2.5 seconds on a mid-range phone. Set scene size limits when the first scene is built.
