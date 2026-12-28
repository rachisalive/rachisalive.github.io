---
name: public-safety-review
description: "Review a repository diff or proposed public-facing files for secrets, private data, employer-confidential material, licensing problems, attribution gaps, and unsafe publication risks before committing or publishing."
license: Apache-2.0
metadata:
  version: "0.1.0"
---

# Public Safety Review

Use this skill before committing, publishing, or finalizing public-facing content. The goal is to catch accidental exposure and rights problems early. This is a defensive review of the user's own repository changes, not a credential-harvesting exercise.

## Workflow

1. Identify the review surface:
   - `git status --short --branch`
   - `git diff` and `git diff --staged` for tracked changes
   - filenames and relevant content for untracked files, because untracked files do not appear in `git diff`
2. Limit scanning to files and diffs that are part of the proposed work. Do not bulk-crawl the filesystem, home directory, browser data, keychains, or unrelated project history for secrets.
3. Inspect text, configuration, documentation, content metadata, asset references, and commit-message proposals.
4. Review licensing and rights using `NOTICE` and the license files when present.
5. Report findings by severity. Do not modify files unless the user explicitly asks.

## What to check

### Secrets and access material

Look for accidentally committed:

- API keys, tokens, passwords, session cookies, private keys, certificates, signing secrets, or webhook secrets
- `.env` values, cloud credentials, connection strings, or authorization headers
- Private endpoints, internal hostnames, sensitive network topology, or unpublished administrative URLs

Never print a full secret value in the review output. Redact it, for example `sk-...<redacted>`.

### Private or confidential information

Look for:

- Employer-confidential or client-confidential information
- Non-public business plans, internal project names, private customer data, or restricted operational details
- Unnecessary personal data, private contact details, government identifiers, financial account details, or precise location data
- Private filesystem paths such as user-home paths that are not needed for reproducibility
- Raw AI transcripts, hidden prompts, or private instructions not intended for publication

### Personal identity and media rights

Look for unapproved use of:

- Names, likenesses, portraits, personal media, resumes, CVs, biographies, or career documents
- Branding, logos, visual identity, or distinctive presentation that is marked All Rights Reserved
- Material that could imply endorsement, affiliation, employment, or authorship without evidence

### Third-party rights and attribution

Look for:

- Copied text, images, fonts, icons, audio, video, code snippets, or data without a compatible license
- Missing attribution, provenance, source, license, or modification notices
- Third-party assets whose licenses conflict with the intended public use
- License statements that accidentally grant rights in personal identity, branding, resume files, or distinctive presentation

### Content integrity

Look for:

- Fabricated biographical facts, dates, quotations, credentials, endorsements, project history, or provenance
- Ambiguous draft/sample content that could be mistaken for approved public content
- Working titles presented as final branding
- Public comments, commit messages, or metadata that expose private context

## Severity scale

- **FAIL** — must be fixed before commit or publication: exposed secret, confidential material, clear rights violation, fabricated personal fact, or prohibited brand/identity use
- **WARN** — needs user judgment or a small correction: unclear provenance, missing attribution, avoidable private path, overly broad license statement, or draft content that could publish accidentally
- **PASS** — no blocking issues found in the reviewed surface

## Output format

Start with one of `PASS`, `WARN`, or `FAIL`, then provide a compact table:

```markdown
| Severity | File | Issue | Recommended action |
| --- | --- | --- | --- |
| WARN | path/to/file | Why it matters | What to change or confirm |
```

End with:

- Files reviewed or the diff surface reviewed
- Any areas not reviewed
- Whether the change is safe to commit from a public-safety perspective

Do not include raw secret values, private data, or confidential details in the output.
