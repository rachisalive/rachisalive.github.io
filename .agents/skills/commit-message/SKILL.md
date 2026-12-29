---
name: commit-message
description: "Inspect repository changes and propose small, logical Conventional Commit + Gitmoji-inspired messages in the project's type(scope): Short imperative summary ✨ style without committing automatically."
license: Apache-2.0
metadata:
  version: "0.1.0"
---

# Commit Message

This is a local adaptation: the emoji vocabulary comes from Gitmoji, but the emoji is placed at the end of the subject rather than in Gitmoji's traditional leading position.

Use this skill when the user asks for commit messages, commit grouping, or help preparing a commit.

## Workflow

1. Inspect the repository state:
   - `git status --short --branch`
   - `git diff --stat` and `git diff` for unstaged tracked changes
   - `git diff --staged --stat` and `git diff --staged` for staged changes
   - filenames and relevant content for untracked files, because untracked files do not appear in `git diff`
   - `git log --oneline -8` to understand local commit style
2. Group changes into the smallest logical commits. Separate unrelated concerns such as licensing, documentation, prompts, skills, implementation, tests, and generated files.
3. Check each proposed group for public-safety or licensing concerns before recommending it.
4. Propose messages in the required format:

```text
type(scope): Short imperative summary ✨
```

Example:

```text
feat(site): Add museum lobby ✨
```

5. Do not commit unless the user explicitly asks. If asked to commit, use the proposed small groupings unless the user selects a different grouping.

## Message rules

- Use lowercase `type` and `scope`.
- Keep the exact `type(scope):` prefix machine-readable so squash-merge subjects remain compatible with `release-please`.
- Use an actual Unicode emoji at the end of the subject; do not use `:shortcode:` text.
- Use the imperative mood with an initial capital letter: "Add", "Document", "Pin", "Correct".
- Keep the subject concise, preferably under 72 characters.
- Do not end the subject with a period.
- Use a body for rationale, licensing notes, breaking changes, or verification details when useful.
- Never include secrets, confidential details, private paths, unnecessary personal data, or raw transcript text in commit messages.

## Common types and emoji

| Type | Emoji | Use |
| --- | --- | --- |
| `feat` | ✨ | New user-facing capability |
| `fix` | 🐛 | Bug fix |
| `docs` | 📝 | Documentation, prompts, journal, decisions |
| `chore` | 🔧 | Tooling, repository maintenance, configuration |
| `refactor` | ♻️ | Behavior-preserving restructuring |
| `style` | 🎨 | Formatting or visual styling, depending on context |
| `test` | ✅ | Tests and test infrastructure |
| `build` | 📦 | Build system or dependencies |
| `ci` | 👷 | Continuous integration |
| `licensing` | 📄 | Licenses, notices, rights statements |

Use a narrow scope when possible, such as `site`, `docs`, `skills`, `licensing`, `governance`, or `journal`. Choose the scope from the actual project structure rather than forcing one of these examples.

## Output format

For each proposed commit, report:

```text
1. type(scope): Short imperative summary ✨
   Files: path/one, path/two
   Rationale: why these files belong together
```

If there are risks or blockers, report them before the messages. If the changes are already logically inseparable, propose one commit and explain why.
