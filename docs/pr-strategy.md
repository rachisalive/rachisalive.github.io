# Solo Pull Request Strategy

This strategy is for a repository maintained primarily by one developer. Its purpose is not to add bureaucracy. It creates a small, repeatable quality gate that helps the developer review their own work more objectively while still moving quickly.

## Branch topology

- `dev` is the integration/source branch for next-generation work.
- `main` holds legacy generated output and no longer serves the site. It should not receive source-work PRs until it is migrated to the production source branch.
- `gh-pages` is the deployment-artifact branch that GitHub Pages serves. Only GitHub Actions should write to it.
- Milestone branches use the repository branch convention: `type/scope/short-kebab-summary`.
- Create milestone branches from the current `dev` unless a deliberate stacked-PR dependency requires otherwise.
- Open milestone PRs into `dev`.
- Until `main` is migrated, merging `site/` changes to `dev` deploys them to production.

## PR previews

- PRs that change `site/` get a public preview at `/preview/pr-<number>/`, linked in a PR comment and removed when the PR closes or no longer changes `site/`.
- Previews are public and remain in `gh-pages` history after removal. Do not put private drafts in them.
- PRs from forks do not get previews.
- GitHub skips these workflows while a PR has a merge conflict, so closing a conflicted PR can leave its preview behind.

## Default milestone workflow

1. Start from a clean, current `dev` branch and run `git status` first.
2. Create a branch using `type/scope/short-kebab-summary`.
3. Implement one milestone with small, logical commits.
4. Run the relevant verification commands before opening or updating the PR.
5. Review the diff as a reviewer, not as the author. Look for evidence that the change is wrong, incomplete, overbuilt, or misaligned.
6. Run the `objective-pr-review` skill in a fresh session or with a fresh agent context before merging non-trivial work.
7. Open a PR into `dev` using the pull request template.
8. Merge only after required checks, public-safety review, and objective review are complete.
9. Delete the milestone branch after merging unless it is needed for a stacked follow-up.

GitHub automatically applies pull request templates only when they exist on the repository default branch. Because the current default branch is the legacy deployment-artifact branch rather than the `dev` source branch, copy the template manually into PR descriptions until the branch/deployment architecture is migrated.

Direct commits to `dev` should be rare. Prefer PRs even as a solo developer because the PR is the review boundary, not a permission mechanism.

## Pull request template design

The template should be useful at first glance in rendered Markdown rather than becoming a wall of instructions.

- Keep the visible sections focused on description, testing/review evidence, risk/rollback, release notes, screenshots, and concise notes.
- Put author guidance, including the Conventional Commit + Gitmoji title reference, in HTML comments when it should disappear after the author fills in the template.
- Use collapsible sections sparingly for optional depth, such as mindful review prompts, rather than for information every reviewer needs.
- Use emojis sparingly as visual anchors; they should aid scanning rather than decorate every line.
- Keep the screenshots section visible and concise because visual evidence is faster to review than prose, while allowing non-visual PRs to delete the section.
- Adapt a compact emoji guide for PR review comments. Gitmoji is formally a commit-message convention, so review markers are a local severity/triage adaptation rather than a claim about the Gitmoji standard. Keep the guide short enough to scan.
- Use release-please-compatible Conventional Commit + Gitmoji-inspired titles: `type(scope): short imperative summary ✨`.
- Prefer evidence a future CI pipeline cannot infer, such as manual verification steps, risk judgment, rollback notes, and what remains unproven. Do not use checklist boxes merely to restate CI status.
- Keep release-note impact concise and explicit. With `release-please`, the most important author responsibility is a release-note-ready Conventional Commit + Gitmoji-inspired PR title for user-facing changes.

## PR size and scope

A good solo PR is:

- One milestone or tightly related concern
- Small enough to review carefully in one sitting
- Clear about what it intentionally does not do
- Backed by verification evidence
- Free of unrelated formatting, dependency, or refactoring changes

Split work when independent parts can be reviewed or rolled back separately. Do not split so aggressively that the PR no longer demonstrates a coherent outcome.

Large generated files, lockfiles, and canonical license text may make a diff look large. Judge reviewability by conceptual complexity as well as line count.

## Review modes

Use both modes when the risk justifies it:

1. **Manual self-review** — read the diff slowly, preferably after a context switch. Use the PR template as a checklist.
2. **Objective agent review** — run the `objective-pr-review` skill in a fresh session or separate agent context. A fresh reviewer is less likely to inherit the author's assumptions.

For low-risk typo or documentation fixes, manual review may be enough. For implementation, architecture, licensing, dependencies, personal content, accessibility, deployment, or security-relevant changes, use objective review.

## Bias checks

Solo review should actively look for these failure modes:

- **Confirmation bias** — seeking only evidence that the original idea was right
- **Novelty bias** — choosing a newer tool or pattern because it is interesting rather than appropriate
- **Sunk-cost bias** — keeping an approach because time was already spent on it
- **Speed bias** — skipping verification or review because the change feels small
- **Ownership bias** — defending the implementation because you wrote it
- **Automation bias** — accepting AI-generated output because it sounds confident
- **Complexity bias** — building abstraction or infrastructure before the simple need is proven

A useful reviewer question is: "What evidence would make me reject this change?"

## Software currency and dependency risk

Use current, supported software, but do not equate "latest" with "best."

- Prefer Active LTS or Maintenance LTS runtimes for production-oriented work.
- Prefer stable dependency versions over brand-new releases unless a security fix requires urgency.
- For new dependencies, strongly prefer versions published at least seven days ago when practical.
- Check official release notes or migration guides for major-version upgrades.
- Pin runtimes and use lockfiles; do not let floating versions silently select untested releases.
- Treat dependency updates as their own PRs unless they are required for the milestone.

## Risk and velocity balance

Use lightweight control for low-risk work and stronger review for high-risk work:

| Risk level | Examples | Expected review |
| --- | --- | --- |
| Low | Typo fixes, small documentation corrections, formatting-only changes | Manual review plus normal verification |
| Medium | Content models, component implementation, build configuration, routine dependency updates | Manual review plus `objective-pr-review` |
| High | Licensing changes, personal media/data, deployment infrastructure, security-sensitive behavior, major dependency upgrades, broad refactors | Manual review, `objective-pr-review`, explicit risk/rollback notes, and deliberate user approval |

Speed comes from small scope and fast verification, not from skipping judgment.

## Merge strategy

- Default to squash merging for focused PRs where the PR is the useful unit of history.
- Use a merge commit when preserving multiple independently meaningful commits is valuable, such as a bootstrap PR with clearly separated governance, licensing, and scaffold commits.
- Use a release-please-compatible PR title regardless of merge method. For squash merges, the final squash commit subject must preserve the exact `type(scope):` prefix.
- Do not merge with failing verification, unresolved `FAIL` public-safety findings, unresolved objective-review blockers, or unclear rollback risk.
- Stacked PRs are allowed for dependent milestones. Mark the dependency clearly and merge in order.

## Release notes with release-please

The repository uses `release-please` as the release-notes system of record.

- `.github/workflows/release-please.yml` runs on pushes to `dev` and targets release PRs at `dev`.
- The `simple` manifest strategy maintains `version.txt` and `CHANGELOG.md`, then creates tags and GitHub Releases when a release PR is merged. `release-please-config.json` uses a bootstrap SHA so legacy non-Conventional Commit history is not treated as release-note input.
- Conventional Commit subjects are the machine-readable input. Write PR titles as if they may become release notes, especially for `feat` and `fix` work. The repository squash-merge setting starts with the PR title, but the final merged commit subject is what `release-please` parses.
- Squash-merge commit details remain useful context, but individual branch-commit subjects in the body do not become independent changelog entries. Treat one focused PR as one release-note unit.
- Use accurate types for internal work so documentation, chores, tests, and CI changes do not masquerade as user-facing changes.
- A release PR is the deliberate human review gate. Do not auto-merge release PRs.
- The action is pinned to a specific commit. Update it through a separate dependency-update PR after reviewing release notes and migration guidance.
- The workflow currently uses the default GitHub token. If future checks or release-triggered workflows fail to run because of token limitations, consider a dedicated GitHub App or token as a separate security-reviewed decision.

## Mindful engineering checklist

Before merging, ask:

- Is this the smallest useful version of the idea?
- Does it reduce or increase future cognitive load?
- Are privacy, licensing, accessibility, and security consequences understood?
- Is the change easy to reverse or revise?
- Did I leave the next session enough context to continue safely?
- Am I optimizing for durable quality rather than merely feeling productive?

## Required evidence for non-trivial PRs

A non-trivial PR should include:

- Summary and intentional non-goals
- Verification commands and results
- Public-safety/licensing review result
- Risk and rollback notes
- Objective review result or an explanation of why manual review is sufficient
- Journal/decision updates when required by `AGENTS.md`
