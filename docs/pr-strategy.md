# Solo Pull Request Strategy

This strategy is for a repository maintained primarily by one developer. Its purpose is not to add bureaucracy. It creates a small, repeatable quality gate that helps the developer review their own work more objectively while still moving quickly.

## Branch topology

- `master` is the stable/default branch for the established site. Do not rename or repurpose it without a separate durable decision.
- `dev` is the integration branch for next-generation work.
- Milestone branches use the repository branch convention: `type/scope/short-kebab-summary`.
- Create milestone branches from the current `dev` unless a deliberate stacked-PR dependency requires otherwise.
- Open milestone PRs into `dev`.
- Promote `dev` toward `master` only through a deliberate release decision, not as an automatic consequence of every merge.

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

GitHub automatically applies pull request templates only when they exist on the repository default branch. Until `.github/pull_request_template.md` reaches `master`, copy the template manually into PR descriptions when opening PRs into `dev`.

Direct commits to `dev` should be rare. Prefer PRs even as a solo developer because the PR is the review boundary, not a permission mechanism.

## Pull request template design

The template should be useful at first glance in rendered Markdown rather than becoming a wall of instructions.

- Keep the visible sections focused on description, type/scope, verification, risk/rollback, release notes, non-goals, and the core review checklist.
- Put instructions in HTML comments when they should disappear after the author fills in the template.
- Use collapsible sections for reference material, optional evidence, implementation notes, and extended checklists.
- Use emojis sparingly as visual anchors; they should aid scanning rather than decorate every line.
- Keep screenshots or recordings visible in the template because visual evidence is faster to review than prose, while allowing non-visual PRs to delete the section.
- Adapt a compact emoji guide for PR review comments. Gitmoji is formally a commit-message convention, so review markers are a local severity/triage adaptation rather than a claim about the Gitmoji standard.
- Use Conventional Commit + Gitmoji titles so the PR remains compatible with the repository commit convention.
- Prefer evidence a future CI pipeline cannot infer, such as manual verification steps, risk judgment, rollback notes, and what remains unproven. Do not use checklist boxes merely to restate CI status.
- Keep release notes manual and concise unless or until release automation is added.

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
- Use a Conventional Commit + Gitmoji PR title regardless of merge method.
- Do not merge with failing verification, unresolved `FAIL` public-safety findings, unresolved objective-review blockers, or unclear rollback risk.
- Stacked PRs are allowed for dependent milestones. Mark the dependency clearly and merge in order.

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
