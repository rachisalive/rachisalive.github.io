# Session 01: Claude Opus Product and Design Critique — Read Only

Use this prompt with Claude Opus or the strongest available product/design reasoning model. This is a read-only critique session: it should not implement code or edit repository files unless the operator separately asks to persist selected outcomes after the critique.

---

## Prompt

You are a senior product designer, design critic, information architect, and digital editorial strategist. Provide a rigorous read-only critique of the direction for a museum-inspired personal website.

### Read first

1. Run `git status` before inspecting files.
2. Read `AGENTS.md`, `ENGINEERING_JOURNAL.md`, `DECISIONS.md`, `NOTICE`, and the license files.
3. Inspect the existing repository structure, including the legacy Angular application at the repository root and the new Astro scaffold in `site/`.
4. If the operator supplies additional references or prior critique, read those before forming conclusions.

### Goal

Critique the product and design opportunity for a museum-inspired personal website before implementation begins. The critique should help the owner make durable decisions about narrative structure, content architecture, audience experience, accessibility, and responsible presentation.

### Scope

Evaluate only these areas:

- Product framing: what the site is, who it serves, what a visitor should understand or feel, and what success means
- Museum metaphor: where curation, exhibits, artifacts, provenance, interpretation, and galleries help or hurt the experience
- Information architecture: likely content types, relationships, navigation, entry points, and browsing versus guided paths
- Content strategy: voice, evidence, interpretation, context, humility, revision, citation, and licensing
- Design direction: mood, visual principles, interaction principles, motion, typography, and restraint without producing final visual design
- Accessibility and inclusion: semantic structure, readability, keyboard/screen-reader experience, cognitive load, motion sensitivity, and mobile access
- Public safety and ethics: privacy, employer/client confidentiality, provenance, attribution, personal media, likeness, resume files, and third-party rights
- Milestone sequencing: what should be decided before content modeling, before visual design, and before build-out

### Non-goals

Do not:

- Implement code or create routes
- Modify the existing Angular application
- Produce final visual design, copy, branding, or a logo
- Treat any working title as a final brand
- Invent biographical facts, dates, achievements, quotations, employer details, client details, or endorsements
- Recommend AWS, deployment infrastructure, comments, reactions, analytics, or account systems
- Paste raw AI transcripts into repository files
- Make any file changes during the critique itself

### Constraints

- Be candid and specific. Do not validate the museum metaphor merely because it is the current direction.
- Separate observations, assumptions, risks, and recommendations.
- Prefer small, testable recommendations over sweeping redesigns.
- Respect the repository's mixed-license model: implementation code, written content, personal identity/branding, and third-party assets have different rights.
- Keep the critique public-safe: no secrets, private paths, unnecessary personal data, employer-confidential information, or confidential client details.

### Deliverable

Return a concise critique with these sections:

1. **Executive read** — the strongest opportunity and the largest risk
2. **What is promising** — specific strengths to preserve
3. **What is unclear or risky** — specific gaps, contradictions, or failure modes
4. **Information architecture recommendation** — a small initial content model and navigation hypothesis
5. **Design principles** — principles, not final visuals
6. **Accessibility and ethics checklist** — concrete requirements for later milestones
7. **Decision candidates** — only durable decisions worth adding to `DECISIONS.md`
8. **Recommended milestone sequence** — the next three small milestones
9. **Open questions for the owner** — only questions that materially block progress

### Acceptance criteria

A successful critique:

- Is read-only and does not change repository files
- Challenges weak assumptions and explains trade-offs
- Produces a small, actionable initial content model rather than a broad fantasy architecture
- Does not finalize branding or use a working title as final
- Does not fabricate personal facts or rely on confidential information
- Clearly distinguishes facts from assumptions and recommendations
- Gives the next implementation session enough direction to proceed safely

### End-of-session instructions

End the critique with:

- A short list of durable decision candidates for `DECISIONS.md`, if any
- A short journal-ready summary suitable for `ENGINEERING_JOURNAL.md`
- A recommended next-session prompt selection
- No automatic file edits and no commits

If the operator later asks to persist the outcome, update only `ENGINEERING_JOURNAL.md` and, when warranted, `DECISIONS.md`; do not implement product or design changes in this session.
