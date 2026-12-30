---
name: fastify-triage
description: Triage GitHub issues, bug reports, feature proposals, security/CVE reports, or pre-triage pull requests across Fastify organization repositories (fastify/fastify, @fastify/*, fastify/workflows, fastify/website). Covers MRE checks, fastify/help redirects, SECURITY.md non-vulnerabilities, plugin suggestions, duplicate detection, AI/bot policy, target branches, and operational labels. Use fastify-code-review for deep PR code review.
---

# Fastify Triage Skill (`fastify-triage`)

Use this skill to triage GitHub issues or run fast PR pre-triage across [Fastify](https://github.com/fastify) organization repositories before investing in implementation or deep code review.

## Core Principles

1. **Read-Only During Triage:**
   - Inspect issues, PRs, labels, and repository policies without editing local files or mutating GitHub state.
   - Draft comments, label recommendations, and close/moderation suggestions locally. Posting comments, changing labels, closing threads, or moderating accounts requires an explicit user request.
2. **Verify Local Repository Truth:**
   - Confirm existing labels (`gh label list --repo <owner/repo>`), `CONTRIBUTING.md`, `SECURITY.md`, and `docs/Reference/LTS.md` in the target repository. Treat `fastify/fastify`'s label set as an example rather than an organization-wide guarantee.
3. **Authentic Fastify Tone:**
   - Draft as a contributor by default. Speak for maintainers or announce an action only when the role and action are confirmed. Leave the draft empty if there is nothing useful to add. Keep drafted GitHub replies short, welcoming, and direct. Keep internal checklists, triage matrices, and verification logs strictly inside **Local Triage Notes** so GitHub comments stay human and concise.
4. **Companion Skill Boundaries:**
   - Deep PR diff review -> [`fastify-code-review`](../fastify-code-review/SKILL.md)
   - Framework internals, v6 `main`, and `5.x` backports -> [`fastify-core`](../fastify-core/SKILL.md)
   - Ecosystem plugins, type providers, and standalone core libraries -> [`fastify-plugins`](../fastify-plugins/SKILL.md)
   - Reusable CI/release workflows -> [`fastify-workflows`](../fastify-workflows/SKILL.md)
   - Official website -> [`fastify-website`](../fastify-website/SKILL.md)

---

## Workflow A: Issue Triage

Complete every step before producing triage output:

1. **Inspect & Classify:**
   - Read the full issue body, every comment, current labels, and linked PRs.
   - Assign one primary category: *Usage/Support question*, *Bug/Regression report*, *Feature proposal*, *Security/CVE report*, or *Duplicate/Stale/Historical Wontfix*.
2. **Check Duplicates, LTS & Security Policy:**
   - Search open and closed issues and PRs for prior reports, fixes, or canonical decisions.
   - For versioned bugs, confirm Fastify and Node.js support status against `docs/Reference/LTS.md` and the relevant migration guide.
   - For security or CVE reports, load [references/issue-and-security-triage.md](references/issue-and-security-triage.md) and check `SECURITY.md`'s threat model, pre-release exclusion, and whether upstream already patched a transitive dependency within the existing semver range.
3. **Check Reproducibility (Bugs & Regressions):**
   - Check the report against `fastify/.github`'s `bug.yml` criteria: a minimal standalone script or public GitHub repository with no meta-frameworks (e.g., Next.js, Gatsby).
   - When the MRE is missing or mixes unrelated frameworks, recommend `need info` and draft a concise MRE request.
4. **Check Core Scope (Feature Proposals):**
   - Apply *keep core minimal*: when a proposal can live cleanly in a plugin built on existing hooks or decorators, classify it as `plugin suggestion` and name the extension point.
5. **Produce Separated Output:**
   - **Local Triage Notes** (private): classification, duplicate/LTS/security findings with links, verified label recommendations, and recommended state action (`keep open`, `close as completed`, `close as not planned`, or `move to private security channel`).
   - **Draft GitHub Comment** (ready to copy or post upon explicit request): optional reply using [references/pr-triage-and-responses.md](references/pr-triage-and-responses.md).

---

## Workflow B: PR Pre-Triage

Run this quick gate before launching a full review with [`fastify-code-review`](../fastify-code-review/SKILL.md):

1. **Duplicate / Superseded Check:**
   - Inspect the linked issue and search open and recently merged PRs so you catch already-fixed or superseded submissions before reviewing diffs in depth.
2. **Human & AI/Bot Policy Check:**
   - Check the target repository and branch first, then applicable organization rules. Cite the source for policy violations. Treat past reviews and preferences as guidance. Record undocumented requirements as `Unknown`. Rule #10 on human-opened PRs is a `fastify/fastify` example. Never infer authorship from writing style.
   - Keep feedback specific and avoid repeating existing comments.
3. **Branch, SemVer & Merge Authority:**
   - Verify the target branch: in `fastify/fastify`, `main` is the v6 line (`6.0.0-alpha.x`) and `5.x` is the active maintenance/backport line (`backport 5.x`). Confirm equivalent branch lines in plugin repos.
   - Record the applicable merge requirements and source. Check whether major changes require special approval.
4. **Fast CI & Conflict Gate:**
   - For quick triage, a brief CI or rebase note may suffice. For an explicit full review, continue with static analysis even if conflicts prevent testing.
   - Check whether a fresh red CI failure stems from `.npmrc` `min-release-age=7` immediately after an internal package release; distinguish that transient block from a PR defect.
5. **Operational Labels & Handoff:**
   - Confirm labels in the target repo via `gh label list` and recommend applicable operational labels (`backport 5.x`, `semver-major`, `citgm-core-plugins`, `test-compare`, `missing types`, `documentation`, `typescript`, `plugin`).
   - Hand off ready PRs and any explicitly requested full reviews to [`fastify-code-review`](../fastify-code-review/SKILL.md).

---

## Reference Navigation

| Reference File | When to Load |
| --- | --- |
| [references/issue-and-security-triage.md](references/issue-and-security-triage.md) | During Workflow A for the issue classification matrix, `SECURITY.md` threat model, non-vulnerabilities, pre-release rules, transitive CVE triage, and disclosure rules. |
| [references/pr-triage-and-responses.md](references/pr-triage-and-responses.md) | During Workflows A and B for read-only `gh` inspection commands, label taxonomy, and authentic Fastify maintainer triage reply patterns. |
