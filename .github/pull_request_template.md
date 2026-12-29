<!--
PR title: `type(scope): Short imperative summary ✨`
Example: `feat(site): Add museum lobby ✨`
Types: `feat` ✨, `fix` 🐛, `docs` 📝, `chore` 🔧, `refactor` ♻️, `perf` ⚡, `test` ✅, `build` 📦, `ci` 👷, `licensing` 📄
Keep the exact `type(scope):` prefix so squash merges remain release-please compatible. Use a real trailing emoji, not a `:shortcode:`.
Use `!` or `BREAKING CHANGE:` for breaking changes. `licensing` is a project-specific type extension.
Keep the rendered PR scannable. Delete sections that do not apply.
-->

## 🧾 Description

<!-- What changed and why, in 1–3 short bullets. -->

-

Non-goals: <!-- optional; delete if self-evident -->

## 🧪 Testing

<!-- List verification actually performed. -->

```sh
cd site
nvm use
npm run build
```

- [ ] Relevant verification passed on the required runtime
- [ ] `git diff --check` passed
- [ ] I reviewed the complete diff objectively
- [ ] Public-safety, licensing, and privacy review passed
- [ ] `objective-pr-review` was completed for non-trivial or medium/high-risk work, or manual-only review is justified in Notes

## ⚠️ Risk / rollback

**Risk:** low / medium / high · **Rollback:** revert this PR / other

## 📝 Release notes

<!-- `release-please` uses Conventional Commit subjects. Keep the PR title release-note ready for user-facing `feat`/`fix` work. -->

- [ ] Release-note impact considered (`NONE` for internal work, or title is release-note ready)

## 📸 Screenshots

<!-- Required for user-visible visual changes. Delete if not applicable. -->

| View | Before | After |
| --- | --- | --- |
| Desktop |  |  |
| Mobile |  |  |

## 🧭 Notes

<!-- Implementation trade-offs, review focus, open questions, or follow-ups. Delete if none. -->

-

<details>
<summary>🧠 Mindful review prompts</summary>

- What evidence would make me reject or split this change?
- Is this the smallest useful, reversible version?
- Am I choosing novelty, complexity, automation, or speed over appropriateness?
- Are accessibility, privacy, security, maintainability, and future cognitive load considered?

</details>

## 💬 Review emoji guide

<!-- Local adaptation: Gitmoji is a commit-message convention; these markers make review feedback severity scannable. -->

| Emoji | Meaning | Merge impact |
| --- | --- | --- |
| 🔴 🐛 🔒 | Blocking defect, safety, privacy, licensing, or scope concern | Resolve before merge |
| 🧪 | Missing or insufficient verification | Provide evidence or justify |
| 🟡 💡 ♻️ | Question or non-blocking suggestion | Use judgment; may follow up |
| 🟢 👍 | Praise or useful confirmation | No action required |
