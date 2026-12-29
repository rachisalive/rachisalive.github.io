# Session 02 — Milestone 1: Content Foundation

Use this prompt for the first implementation session after the read-only product/design critique. Adjust collection names only if the user or critique explicitly supplies a better model.

---

## Read first

1. Run `git status` before inspecting or changing files.
2. Read `AGENTS.md`, `ENGINEERING_JOURNAL.md`, and `DECISIONS.md`.
3. Read `NOTICE`, `LICENSE.md`, `LICENSE-CONTENT.md`, and `LICENSE-BRANDING.md`.
4. Read the outcome of `docs/session-prompts/01-opus-design-critique.md` if the user provides or stores it.
5. Inspect the current Astro application in `site/` before choosing file locations or APIs.

## Goal

Create the smallest useful, validated content foundation for the museum-inspired Astro site without implementing museum routes or visual design.

## Scope

Do only the following:

- Confirm the current Astro content-collection conventions from the installed Astro version and existing project structure.
- Define a small typed content model for the initial museum-inspired architecture. Unless prior direction says otherwise, start with:
  - `galleries` for broad thematic groupings
  - `exhibits` for curated narratives within or across galleries
  - `artifacts` for individual pieces of evidence, work, writing, or media references
- Include schema fields needed for responsible public content, such as title, summary, slug or id, status/draft state, date or date range where appropriate, tags, license/rights notes, attribution, source/provenance notes, and relationships.
- Create only a few minimal draft/sample entries needed to prove the schema validates. Do not invent facts. If real public facts are unavailable, clearly mark samples as draft placeholders and do not publish them through routes.
- Add concise developer documentation close to the content configuration or in `docs/` explaining how to add and validate entries.
- Keep filenames for routes/content in kebab-case.
- Use TypeScript naming conventions from `AGENTS.md`.

## Non-goals

Do not:

- Add museum routes, navigation, or visual design
- Modify the existing Angular application at the repository root
- Migrate large amounts of legacy content
- Copy personal media, resume files, private biographical details, employer-confidential information, or third-party assets
- Finalize branding or hard-code any working title as final
- Add comments, reactions, analytics, authentication, deployment, or AWS infrastructure
- Add a broad design system or component library
- Commit automatically

## Constraints

- Keep the diff small and scoped to content modeling, validation, and documentation.
- Use the Astro version already installed in `site/`; do not upgrade dependencies merely for this milestone.
- Run commands with `cd site` and `nvm use`.
- Run `npm install` only if dependencies are actually missing or changed.
- Every sample entry must include enough rights/status metadata to prevent accidental publication of unapproved material.
- Do not fabricate biographical facts, dates, quotations, credentials, endorsements, project history, or provenance.
- Do not include secrets, raw transcripts, private filesystem paths, unnecessary personal data, or employer/client-confidential information.
- Check the licensing implications of any copied or adapted material before using it.

## Acceptance criteria

- [ ] The typed content model is defined using the correct current Astro convention.
- [ ] Sample content validates successfully or is intentionally isolated as draft-only schema fixtures.
- [ ] Rights, attribution, provenance, draft/status, and relationship fields are represented clearly.
- [ ] Content filenames use kebab-case.
- [ ] No museum routes or visual design were added.
- [ ] The existing Angular application is untouched.
- [ ] `npm run build` passes from `site/` after `nvm use`.
- [ ] The diff is limited to content-foundation files and directly related documentation.
- [ ] Public-safety and licensing review finds no blocking issues.

## End-of-session instructions

Before finishing:

1. Run `cd site`, `nvm use`, and `npm run build`; report the result.
2. Use the `public-safety-review` skill or follow its checklist for the diff.
3. Review the diff for accidental Angular changes, implementation scope creep, licensing problems, or private data.
4. Update `ENGINEERING_JOURNAL.md` with the goal, completed work, findings, decisions, corrections/mistakes, open questions, AI practice notes, and a next-session resume prompt.
5. Add to `DECISIONS.md` only if the content model or workflow created a durable decision.
6. Propose small Conventional Commit + Gitmoji-inspired commit messages using `type(scope): short imperative summary ✨`.
7. Do not commit unless the user explicitly asks.
8. End with a concise summary of changed files, verification results, open questions, and the recommended next milestone.
