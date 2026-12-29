# Session Prompt Template

Copy this template when creating a new milestone prompt. Replace bracketed placeholders and remove guidance that does not apply.

---

# Session [NN]: [Milestone title]

## Read first

1. Run `git status` before inspecting or changing files.
2. Read `AGENTS.md`, `ENGINEERING_JOURNAL.md`, and `DECISIONS.md`.
3. Read any prior critique, design note, or user-provided context listed here:
   - `[path or "none"]`

## Goal

[One sentence describing the single milestone outcome.]

## Context

[Brief, durable context needed to complete the milestone. Do not paste raw transcripts, secrets, employer-confidential information, private paths, or unnecessary personal data.]

## Scope

Do only the following:

- [Small, concrete task]
- [Small, concrete task]
- [Small, concrete task]

## Non-goals

Do not do any of the following in this session:

- [Explicitly excluded work]
- [Explicitly excluded work]
- [Explicitly excluded work]
- Do not modify the existing Angular application at the repository root unless this prompt explicitly says otherwise.
- Do not finalize branding, rename the site, deploy, add AWS infrastructure, or add comments/reactions unless this prompt explicitly says otherwise.

## Constraints

- Keep the diff small and scoped to this milestone.
- Follow `AGENTS.md` for runtime, style, licensing, journal, and commit rules.
- Use `cd site`, `nvm use`, and `npm run build` for Astro verification.
- Do not fabricate biographical facts, dates, quotations, credentials, endorsements, or project history.
- Do not commit secrets, raw transcripts, employer-confidential information, personal data, or private filesystem paths.
- Treat all working titles as provisional; do not present them as final branding.

## Acceptance criteria

- [ ] [Observable criterion]
- [ ] [Observable criterion]
- [ ] `npm run build` passes from `site/` using the Node version selected by `nvm use`.
- [ ] The diff is limited to files justified by this milestone.
- [ ] Public-facing files are licensing- and safety-appropriate.

## End-of-session instructions

Before finishing:

1. Run the required verification command and report the result.
2. Review the diff for scope, secrets, private data, licensing problems, and accidental changes.
3. Update `ENGINEERING_JOURNAL.md` with a concise public-safe entry using the journal format.
4. Add to `DECISIONS.md` only if the session produced a durable architectural, product, licensing, or workflow decision.
5. Propose small Conventional Commit + Gitmoji-inspired commit messages using the format `type(scope): short imperative summary ✨`.
6. Do not commit unless the user explicitly asks.
7. End with a short summary of changed files, verification results, open questions, and the recommended next session.
