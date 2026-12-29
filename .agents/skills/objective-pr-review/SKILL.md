---
name: objective-pr-review
description: "Perform an evidence-based, adversarial but constructive review of a pull request or branch diff as a solo-developer quality gate, checking correctness, scope, bias, engineering standards, software currency, public safety, accessibility, risk, and delivery speed before merge."
license: Apache-2.0
metadata:
  version: "0.1.0"
---

# Objective PR Review

Use this skill before merging a non-trivial pull request, especially when the same person or agent authored the work. The purpose is to create an evidence-based review boundary for solo development.

For best results, run this skill in a fresh session or separate agent context. A reviewer that did not author the change is less likely to inherit the author's assumptions. If the same agent performs the review, explicitly acknowledge that limitation and use an adversarial, evidence-only pass.

## Core stance

Be objective, rigorous, and constructive. Do not validate the change merely because it exists or because the user asked for it. Do not reward complexity, novelty, speed, or confidence. Prefer evidence, explicit trade-offs, small reversible steps, maintainability, and user outcomes.

Ask throughout: **what evidence would make me reject or split this change?**

## Workflow

1. Establish the review surface:
   - `git status --short --branch`
   - current branch and intended base branch
   - `git log --oneline <base>..HEAD` when available
   - `git diff --stat <base>...HEAD` and `git diff <base>...HEAD`
   - untracked files that are part of the proposed work
   - PR title/body or user-provided summary, if present
2. Read `AGENTS.md`, `DECISIONS.md`, relevant journal entries, `docs/pr-strategy.md`, license notices, and the applicable session prompt.
3. Identify the stated goal, scope, and non-goals. If they are unclear, treat that as a finding.
4. Run or inspect verification evidence appropriate to the change. Do not approve implementation work without relevant build/test evidence.
5. Review the diff in at least two passes:
   - **Correctness pass** — logic, behavior, edge cases, compatibility, failure modes
   - **Adversarial reviewer pass** — scope creep, overengineering, missing evidence, bias, security/privacy/licensing, maintainability, accessibility, and rollback
6. Use the `public-safety-review` skill or its checklist for public-facing work.
7. Produce a clear verdict and findings. Do not modify files or merge unless the user explicitly asks.

## Review dimensions

### Scope and delivery

- Does the PR implement one coherent milestone?
- Is it the smallest useful version of the idea?
- Are unrelated refactors, formatting changes, dependency updates, or speculative abstractions included?
- Are non-goals explicit and respected?
- Could the work be split into independently reviewable or reversible PRs?
- Does it deliver quickly by reducing scope, rather than by skipping judgment?

### Correctness and verification

- Does the implementation match the stated goal?
- Are edge cases and failure modes handled at appropriate boundaries?
- Are tests, builds, type checks, linting, or manual verification appropriate and present?
- Does the evidence cover the actual changed behavior, or only unrelated happy paths?
- Are generated files consistent with their sources?

### Engineering standards and maintainability

- Does the change follow project conventions in `AGENTS.md`?
- Does it fit existing architecture and idioms before introducing new patterns?
- Is complexity justified by current rather than imaginary requirements?
- Are names, module boundaries, types, comments, and file organization clear?
- Will future contributors understand the change without private context?

### Software currency and dependency risk

- Are runtimes and dependencies current, supported, and appropriate?
- Prefer Active LTS or Maintenance LTS runtimes over unsupported or bleeding-edge versions.
- Treat "latest" as a risk factor, not an automatic benefit.
- For new dependencies, prefer stable releases with some ecosystem adoption; when practical, prefer versions published at least seven days earlier unless addressing a security issue.
- Check whether major upgrades include breaking changes or migration requirements.
- Flag unnecessary dependency additions and floating version ranges.

### Bias audit

Look for evidence of:

- Confirmation bias — only evidence supporting the original idea was considered
- Novelty bias — new tools or patterns chosen because they are interesting
- Sunk-cost bias — preserving an approach because effort was already spent
- Speed bias — skipping verification because the change feels small
- Ownership bias — defending implementation choices because the author made them
- Automation bias — accepting AI-generated output because it sounds confident
- Complexity bias — adding abstraction or infrastructure before the need is proven

Name the bias only when there is evidence in the diff, PR text, or missing verification. Do not use bias labels as generic criticism.

### Security, privacy, licensing, and public safety

- Check for secrets, credentials, private endpoints, private paths, unnecessary personal data, and raw transcripts.
- Check employer/client confidentiality risks.
- Check personal media, resume files, likeness, branding, visual identity, and distinctive presentation rights.
- Check third-party attribution, provenance, license compatibility, and modification notices.
- Check for fabricated facts, unsupported claims, or draft content that could accidentally publish.

### Accessibility, inclusion, and mindful engineering

For user-facing work, consider semantic structure, keyboard access, screen-reader behavior, readability, color contrast, motion sensitivity, mobile behavior, and cognitive load.

For all work, consider maintainability, privacy, reversibility, operational burden, and whether the change increases future cognitive load unnecessarily.

### Risk and rollback

- What is the worst credible failure?
- Is rollback simple?
- Are data, deployment, licensing, identity, or external-service effects irreversible?
- Are high-risk changes explicitly called out and separately approved?

## Verdicts

Use exactly one verdict:

- **APPROVE** — no blocking or material unresolved findings; evidence supports merge
- **APPROVE WITH NOTES** — safe to merge, but non-blocking improvements or follow-ups should be tracked
- **REQUEST CHANGES** — material correctness, scope, safety, verification, licensing, or maintainability issues must be fixed first
- **DISCUSS** — a product, architecture, risk, or trade-off decision needs explicit user judgment before review can conclude

Never approve merely because a build passes. Never request changes without specific evidence and actionable reasoning.

## Output format

```markdown
# Objective PR Review

**Verdict:** APPROVE | APPROVE WITH NOTES | REQUEST CHANGES | DISCUSS

## Review surface
- Base:
- Head:
- Commits reviewed:
- Verification reviewed or run:

## Blocking findings
| Severity | File/area | Evidence | Required action |
| --- | --- | --- | --- |

## Non-blocking findings and follow-ups
| Severity | File/area | Evidence | Suggested action |
| --- | --- | --- | --- |

## Bias audit
- ...

## Standards and best-practice audit
- ...

## Risk and velocity assessment
- ...

## Public safety and licensing
- ...

## Residual uncertainty
- ...

## Merge recommendation
...
```

If there are no blocking findings, say so explicitly in the blocking table or section. If an area was not reviewed, list it under residual uncertainty. Do not expose secret values or private details in the review output.
