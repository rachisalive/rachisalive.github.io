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
