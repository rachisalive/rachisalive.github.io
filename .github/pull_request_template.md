<!--
PR title: `type(scope): <emoji> short imperative summary`
Example: `feat(site): ✨ add museum lobby`
Keep the rendered PR scannable. Put detail in collapsible sections and delete sections that do not apply.
-->

## 🧾 Description

<!-- What changed and why, in 1–3 short bullets. Lead with the outcome, not file trivia. -->

-

Refs: <!-- issue, PR, decision, or journal links; delete if none -->

## 🏷️ Type and scope

- **Primary type/scope:** `type(scope)`
- **Breaking change:** No / Yes — explain in **⚠️ Risk and rollback**

<details>
<summary>📚 Conventional Commit + Gitmoji reference</summary>

Use the project title format:

```text
type(scope): <emoji> short imperative summary
```

| Type | Emoji | Use |
| --- | --- | --- |
| `feat` | ✨ | New user-facing capability |
| `fix` | 🐛 | Bug fix |
| `docs` | 📝 | Documentation, prompts, journal, decisions |
| `chore` | 🔧 | Tooling or repository maintenance |
| `refactor` | ♻️ | Behavior-preserving restructuring |
| `perf` | ⚡ | Performance improvement |
| `test` | ✅ | Tests or test infrastructure |
| `build` | 📦 | Build system or dependencies |
| `ci` | 👷 | Continuous integration |
| `licensing` | 📄 | Licenses, notices, or rights statements |

Use `!` or a `BREAKING CHANGE:` footer for breaking changes. `licensing` is a project-specific type extension.

</details>

## 🧪 Testing

<!-- List only verification actually performed. Include manual steps a reviewer can repeat when useful. -->

```sh
cd site
nvm use
npm run build
```

- [ ] Relevant verification passed
- [ ] `git diff --check` passed
- [ ] Runtime matched `site/.nvmrc` for `site/` changes

## ⚠️ Risk and rollback

- **Risk:** low / medium / high
- **Rollback:** revert this PR / other

<!-- Name the worst credible failure. For high risk, state what requires deliberate approval. -->

## 📝 Release notes

<!-- One user-facing sentence, or `NONE` for internal/docs-only work. -->

```text
NONE
```

## 📸 Screenshots or recordings

<!-- Required for user-visible visual changes. Use before/after evidence where useful. Delete if not applicable. -->

| View | Before | After |
| --- | --- | --- |
| Desktop |  |  |
| Mobile |  |  |

## 🚫 Not in this PR

<!-- Scope boundaries and deferred work. Delete if self-evident. -->

-

## ✅ Review checklist

- [ ] I reviewed the complete diff objectively, not only the final files
- [ ] This is one coherent, small, reversible milestone
- [ ] Verification evidence is accurate and current
- [ ] Public-safety, licensing, and privacy review passed
- [ ] `objective-pr-review` was completed for non-trivial or medium/high-risk work, or manual-only review is justified below
- [ ] Risk, rollback, and release-note choices are accurate

## 💬 PR review emoji guide

<!-- Local adaptation: Gitmoji is a commit-message convention; these markers make review feedback severity scannable. -->

| Emoji | Review meaning | Merge impact |
| --- | --- | --- |
| 🔴 ❌ 🚨 | Blocking correctness, scope, or safety concern | Must resolve before merge |
| 🐛 | Evidence of a defect or regression | Must fix or explicitly defer |
| 🧪 | Missing or insufficient verification evidence | Must provide evidence or justify |
| 🔒 📄 | Security, privacy, licensing, or rights concern | Must resolve or escalate |
| 🟡 🤔 💭 | Question or clarification | Resolve enough to support judgment |
| 💡 ♻️ 🧹 | Non-blocking simplification or suggestion | Use judgment; may follow up |
| 🟢 💚 👍 🙌 | Praise, confirmation, or useful evidence | No action required |

<details>
<summary>🔍 Extended mindful-engineering checklist</summary>

### Bias audit

- [ ] I looked for evidence that this change is wrong, incomplete, overbuilt, or unnecessary
- [ ] I did not choose novelty, complexity, automation, or speed over appropriateness
- [ ] Dependency and runtime choices are current, supported, stable, and necessary

### Engineering quality

- [ ] The change follows `AGENTS.md` and existing project conventions
- [ ] Accessibility, maintainability, privacy, security, and future cognitive load were considered
- [ ] Durable decisions, journal updates, and documentation are included when needed

</details>

<details>
<summary>🧭 Optional reviewer notes and follow-ups</summary>

### Implementation notes

<!-- Key decisions, trade-offs, review focus, or surprising implementation details. -->

### Follow-ups

<!-- Deferred work, open questions, or decisions needed. -->

</details>
