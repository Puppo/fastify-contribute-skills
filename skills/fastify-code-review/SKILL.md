---
name: fastify-code-review
description: Review pull requests, branch diffs, or patches across any Fastify organization repository (fastify/fastify, @fastify/* plugins, standalone core libraries, fastify/workflows, or fastify/website). Standardizes read-only review flow, fast PR pre-triage, adversarial bug hunting, regression test falsification, and separated Local Review Notes vs authentic Fastify GitHub Review drafts. Pairs with fastify-core, fastify-plugins, fastify-workflows, fastify-website, and fastify-triage.
---

# Fastify Code Review Skill (`fastify-code-review`)

Use this skill whenever reviewing a pull request, commit range, or branch diff in any [Fastify](https://github.com/fastify) repository. It enforces a **consistent review flow**, **adversarial bug hunting**, **regression test falsification**, and **authentic Fastify maintainer tone**.

## Core Principles

1. **Strictly Read-Only & Anti-AI-Spam Discipline:**
   - Preserve the user's working tree and index during review. Inspect scripts and lifecycle hooks before executing them; run mutating checks or generators only in an isolated temporary checkout of the reviewed revision.
   - Draft review comments locally. Posting reviews, applying labels, or changing PR metadata requires an explicit user request.
   - Keep drafted GitHub comments concise and human-authentic. Fastify maintainers actively moderate and ban unsolicited or boilerplate AI review comments filled with SHA logs, checklists, or generic summaries.
2. **Pair with the Matching Companion Skill:**
   - Load the domain skill matching the repository archetype:
     - `fastify/fastify` -> [`fastify-core`](../fastify-core/SKILL.md)
     - Plugins, type providers, and standalone/performance-critical core libraries (`fast-json-stringify`, `light-my-request`, `busboy`, `find-my-way`, `avvio`, `fastify-cli`, `otel`) -> [`fastify-plugins`](../fastify-plugins/SKILL.md), selecting only checks matching the package's API
     - `fastify/workflows` -> [`fastify-workflows`](../fastify-workflows/SKILL.md)
     - `fastify/website` -> [`fastify-website`](../fastify-website/SKILL.md)
   - For issue triage or deeper PR pre-triage (duplicates, `SECURITY.md`, MREs, labels), pair with [`fastify-triage`](../fastify-triage/SKILL.md).
3. **Evidence Over Invention:**
   - Every finding must cite an exact `file:line` and explain the concrete bug, regression, type mismatch, security risk, or confirmed rule violation.
   - Draft as a contributor by default. Speak for maintainers or announce an action only when the role and action are confirmed. Leave the draft empty if there is nothing useful to add. A clean PR can receive an empty approval. Avoid manufactured suggestions and repeated feedback.
4. **No Linter Duplication:**
   - Leave indentation, semicolons, quotes, and import ordering to `neostandard` (`eslint`) or `biome`; report only whether `npm run lint` passes or fails.
5. **Separate Local Notes from GitHub Drafts:**
   - Keep SHA verification, command logs, coverage metrics, `Not run` reasons, and `[Blocking]` / `[Suggestion]` / `[Question]` severity tags strictly inside **Local Review Notes** (for the maintainer).
   - Keep **Draft GitHub Review** terse and idiomatic to Fastify maintainers, free of severity-tag prefixes or verification boilerplate.

---

## The Standardized 6-Step PR Review Flow

Follow these 6 steps in order on every PR:

### Step 1: Pre-Triage, Identify Repository & Load Companion Skill
- Record the target repository, PR base SHA, and head SHA (or the requested local comparison range).
- Check duplicates, superseded work, target branch, applicable contribution rules, conflicts and CI using [the checklist](references/review-flow-and-checklists.md). Flag duplicate work up front. For quick triage use [fastify-triage](../fastify-triage/SKILL.md). Continue an explicitly requested review despite red CI or conflicts. Review statically if execution is blocked and explain the limitation.
- Classify the repository archetype and load the matching companion skill.

### Step 2: Check Metadata, Governance & Operational Labels
Read [references/review-flow-and-checklists.md](references/review-flow-and-checklists.md). Confirm policy from the target checkout's contribution rules, `package.json`, `.npmrc`, ignore rules, tracked files, and workflows (comparing base when the PR edits those rules):
- **Title, branch, version and merge authority:** Check the target repository and branch first, then applicable organization rules. Cite the source for policy violations. Treat past reviews and preferences as guidance. Record undocumented requirements as `Unknown`.
- **Artifacts & Lockfiles:** Check generated-file and lockfile policies locally (core's `build/` scripts and generated validators are maintained files; the website's tracked lockfile is valid).
- **RFC Context:** Read linked or included RFCs and PR discussion; follow the [RFC currency and adherence procedure](references/review-flow-and-checklists.md#rfc-currency-and-adherence).
- **Docs, Ecosystem & Labels:** Check `Migration-Guide-V6.md` for breaking core changes, substantive Fastify relevance on `docs/Guides/Ecosystem.md` entries (beyond alphabetical order), and suggest verified operational labels (`backport 5.x`, `citgm-core-plugins`, `test-compare`, `missing types`, `semver-major`). Use `[Question]` when a material policy cannot be confirmed.

### Step 3: Audit Diff, Adversarial Probes & Test Falsification
Inspect the full diff (`gh pr diff` or `git diff <base>...HEAD`) with surrounding source context at the head revision:
- **Domain Checks:** Runtime encapsulation, hook lifecycle, `@fastify/error` (`FST_ERR_*`), V8 monomorphic shapes in core, security boundaries (`SECURITY.md` threat model, XSS sanitization in website), resource cleanup (`onClose`), `.d.ts` sync, docs, and workflow hardening.
- **Adversarial Bug-Hunting Probes:** Apply relevant probes from [references/review-flow-and-checklists.md](references/review-flow-and-checklists.md#3-adversarial-bug-hunting--test-falsification-probes) — pathological JS/error inputs, hook/stream/lifecycle interactions, call-site tracing, drift against `main`, cross-Node 24/26 behavior, shell/OS limits, ecosystem impact (e.g., `@fastify/compress`), and benchmark scrutiny on `perf:` PRs.
- **Regression tests:** For each claimed fix, look for a test that fails for the expected reason without the fix and passes on head. Compatibility tests may pass on both revisions. For performance claims, check the mechanism or benchmark evidence.
- **Scope-Matched Validation:** Docs-only and workflow-only PRs need validation matching their scope rather than unrelated runtime or type tests.

### Step 4: Run Local Verification (Read-Only)
- Follow the revision-matching and isolation procedure in [references/review-flow-and-checklists.md](references/review-flow-and-checklists.md). Verify local `HEAD` matches the reviewed head and the checkout is clean before running checks.
- Use an isolated temporary checkout whenever revisions differ, local changes exist, a check regenerates tracked files, or you run **base-branch test falsification**.
- On `perf:` PRs, run targeted benchmarks on the available target Node versions (e.g., Node 24/26) when feasible; report unrun benchmarks as `Not run`.
- Record exact commands, exit codes, tested SHA, falsification result, coverage metrics/thresholds separately from unit tests, and remote CI separately with its checked revision. Mark unavailable checks `Not run` with a reason.

### Step 5: Classify Findings (For Local Review Notes)
Group findings strictly inside **Local Review Notes** (never pasted as bracketed prefixes into GitHub comments):
- **`[Blocking]`**: Demonstrated bugs, regressions, confirmed gaps in regression coverage, missing tests for affected behavior or public types, broken contracts, security issues, unintended breaking changes, or confirmed policy violations or check failures caused by the change. Missing local prerequisites are verification limitations, not proof that the PR fails.
- **`[Suggestion]`**: Concrete improvements to performance, readability, test assertions, or idiomatic Fastify patterns that do not block correctness.
- **`[Question]`**: Clarifying questions about design intent, edge cases, RFC target revision, or semver/backport expectations.

### Step 6: Produce Separated Review Output
Read [references/tone-and-templates.md](references/tone-and-templates.md). Default to two distinct sections:

1. **Local Review Notes** (private to maintainer): verdict (`Approve (LGTM)` | `Request Changes` | `Comment`), classified findings with `file:line`, recommended operational labels, and brief verification evidence (repo/range, base/head SHAs, tested SHA, falsification result, exact commands & exit codes, coverage, remote CI, `Not run` reasons).
2. **Draft GitHub Review** (ready to copy or post upon explicit request): concise contributor feedback — empty body or `LGTM` when clean; concise inline comments (+ optional short numbered summary for 2–3 blockers) with verified ````suggestion` blocks when applicable; `LGTM` + `Note (non-blocking):` for minor notes; compact benchmark table on `perf:` PRs. Exclude `[Blocking]` tags and `Verification:` blocks from the GitHub draft.

Omit empty sections and repeated summaries; expand into a checklist matrix only when requested.

---

## Reference Navigation

| Reference File | When to Read |
| --- | --- |
| [references/review-flow-and-checklists.md](references/review-flow-and-checklists.md) | Always read during Steps 1–4 for `gh`/`git` inspection commands, governance checks, adversarial bug-hunting probes, test falsification, RFC checks, and repo-specific checklists. |
| [references/tone-and-templates.md](references/tone-and-templates.md) | Always read during Steps 5–6 for the concise contributor feedback, separated Local Notes / Draft GitHub Review template, ````suggestion` rules, and canonical examples. |
