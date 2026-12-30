# Fastify PR Review Flow, Adversarial Probes & Technical Checklists

Detailed reference for pre-triaging, inspecting diffs, falsifying tests, hunting real-world edge-case bugs, verifying Fastify governance, and running repository-specific checks during a PR review.

## 1. Diff, Pre-Triage & Metadata Inspection Commands

Always inspect full PR context and surrounding source before writing findings:

### When Reviewing a GitHub PR (`gh` CLI available)

```bash
# Quick PR pre-triage & metadata snapshot (explicit target repo, including fork PRs)
gh pr view <number> --repo <owner/repo> --json url,title,body,baseRefName,baseRefOid,headRefName,headRefOid,headRepository,headRepositoryOwner,labels,author,mergeable,mergeStateStatus,statusCheckRollup,files

# Search for duplicate or superseded PRs
gh pr list --repo <owner/repo> --state all --search "<keywords>" --limit 20

# Full diff and remote CI checks
gh pr diff <number> --repo <owner/repo>
gh pr checks <number> --repo <owner/repo>
```

Record the base repository from the PR URL and both commit SHAs. Read surrounding source at the head SHA; compare policies against the base when they change. Recheck PR metadata before reporting: if either SHA moved, refresh the review or explicitly limit it to the recorded revisions. Record the revision shown by each remote CI run (head or synthetic merge commit); keep remote CI distinct from local execution.

### When Reviewing a Local Branch or Commit Range

```bash
# Inspect the checkout without changing the user's files or index.
git status --short
git rev-parse HEAD

# Replace these placeholders with the confirmed base and head commit SHAs.
git log --oneline <base-sha>..<head-sha>
git diff --stat <base-sha>...<head-sha>
git diff <base-sha>...<head-sha>
```

Use the actual PR base or user-requested base rather than hardcoding `origin/main`. If no base can be established from the request or repository metadata, ask. For an explicitly requested working-tree review, include staged/unstaged changes in scope and label results as working-tree validation rather than validation of a clean commit.

### Revision, Isolation & Falsification Requirements for Local Checks

1. Compare local `HEAD` with the recorded head SHA and inspect staged, unstaged, and untracked files that could affect execution. A matching SHA with local edits is not a clean test of the PR.
2. When revisions differ, local files could contaminate results, or a check mutates tracked files, create a temporary detached checkout outside the user's working tree. Fetch the PR head if needed and verify its SHA. Leave the user's checkout untouched (no branch switch, reset, stash, or clean).
3. Read actual script bodies, lifecycle hooks, and workflow commands before executing them. Regeneration checks such as core's `test:validator:integrity` rewrite tracked files and must run only in the temporary checkout.
4. **Regression tests:** In an isolated checkout, run the PR tests against the baseline and head, or revert only the fix. For each claimed bug, look for at least one test that fails for the reported reason without the fix and passes on head. Setup errors and unrelated failures are inconclusive. Compatibility and characterization tests can pass on both. Record the observed results. In core, consider recommending `test-compare`.
5. Run only relevant checks with available prerequisites. Record starting revision, exact commands, exit codes, and generated-file differences. When the head cannot be obtained or dependencies/services are unavailable, report `Not run` with the reason. Clean up only temporary resources created for the review.

- **Read surrounding context:** Verify affected functions, declarations, callers, and tests at the reviewed revision rather than judging a hunk in isolation.
- **Evidence sources:** [GitHub CLI PR metadata fields](https://cli.github.com/manual/gh_pr_view) and [PR checks](https://cli.github.com/manual/gh_pr_checks).

---

## 2. Repository-Specific Governance & PR Hygiene

Read contribution rules, `package.json`, `.npmrc`, ignore rules, tracked files, and workflows in the target checkout. Confirmed local policy determines applicability; use `[Question]` for material uncertainty.

| Check | Evidence and applicability |
| --- | --- |
| **PR title** | Read the configured title check, including allowed types and backport prefixes. Flag confirmed violations rather than assuming a fixed org-wide list. |
| **Version changes** | Apply contribution policy to ordinary PRs. Allow version bumps in documented maintainer/automation release PRs (e.g., `optic` release PRs in `fastify/workflows`). |
| **Lockfiles** | Check existing tracked lockfiles, package-manager config, and contribution rules. Preserve a tracked website lockfile; do not infer a universal ban from package name alone. |
| **Generated files** | Flag unintended generated output based on ignore/build rules and tracked history. Core's `build/` contains source scripts, and `lib/config-validator.js` / `lib/error-serializer.js` are committed generated artifacts. Website docs/data and disposable coverage output follow different rules. |
| **Semver, target branch & merge authority** | Confirm active version lines: `fastify/fastify` `main` is v6 (`6.0.0-alpha.x`) and `5.x` is the active maintenance/backport line (`backport 5.x`). In core, per `CONTRIBUTING.md`, ordinary PRs need 2 contributors or 1 core member plus green CI; `semver-major` changes require a Lead Maintainer to merge and migration-guide coverage when breaking public behavior. |
| **AI & bot contributions** | Verify the applicable policy. Rule #10 on human-opened PRs is an example from `fastify/fastify`. Never infer authorship from writing style. |
| **Dependencies & `.npmrc` caveats** | Assess new dependencies and install-protection changes against documented policy and concrete risk. Note that `min-release-age=7` can cause transient CI failures immediately after an internal package release; distinguish that from a PR defect. |
| **Coverage** | Read configured metrics and thresholds in package scripts, runner config, and CI. Report unit results and coverage gates separately; do not infer branch/function coverage from a line-only gate. |

### RFC Currency and Adherence

Apply when the PR or task links or includes protocol standards or project design RFCs:

1. **Read the source and discussion.** Read the RFC itself, included copies, and relevant PR discussion or linked decisions; a PR summary is insufficient. For GitHub PRs, inspect comments as well as the body.
2. **Check currency at the authoritative source.** For protocol RFCs, check status, updates, obsoleting documents, and relevant errata. For project RFCs, check revision history, superseding proposals, acceptance status, and agreed amendments.
3. **Establish the applicable revision.** Record its link/version and why it applies to this change. A newer draft does not automatically supersede an accepted proposal or a deliberately targeted protocol version. Resolve material ambiguity as a question before claiming compliance.
4. **Check the relevant facets.** Compare affected runtime behavior, public types, tests, and documentation against applicable requirements, including normative strength, conditions, exceptions, optional behavior, and compatibility considerations. Check both normal and failure paths where required; do not treat optional behavior as mandatory.
5. **Report with evidence.** Cite the applicable RFC section alongside the changed `file:line` and explain any demonstrated violation. Use `[Question]` for unresolved interpretation or target-version ambiguity. If a source is inaccessible, disclose the limitation and do not claim RFC compliance.

---

## 3. Adversarial Bug-Hunting & Test Falsification Probes

Compliance checks catch hygiene drift; most blocking bugs in Fastify org reviews come from targeted adversarial probing. Apply only the probes relevant to the changed surface:

| Diff Surface | Probes to Run |
| --- | --- |
| **Bug fixes and performance** | Which input exposes the bug? For caching, check reuse via call counts. For throughput claims, compare equivalent benchmarks. Distinguish predicted behavior from measured results. |
| **JS values, errors & options** | Probe `null`, `undefined`, `0`, `''`, `false`, and `NaN` thrown synchronously or rejected asynchronously. Probe `Object.create(null)`, `Object.freeze(...)`, errors with read-only or throwing `statusCode`/`status` getters, and `||` vs `??` when `0` or `''` is valid. |
| **Lifecycle, hooks & streams** | Probe `attachValidation` bypassing body/415 checks; early replies in `preParsing`/`onRequest` leaving streams unread or unhandled; `onSend` wrapping/piping the original stream (avoid destroying streams wrapped by `@fastify/compress`); `onListen` firing after `close()` started; `preClose` with pending or `manual` routes; `Readable` streams with `'readable'` listeners vs flowing mode; cross-Node 24 vs 26 stream/header semantics. |
| **Call-site & `main`-branch drift** | Trace every caller of modified internal helpers. Check whether `main` added new methods, contracts, or docs while the PR was open (e.g., a new store method missing from a PR's new store adapter, or docs already updated on `main`). |
| **Shell scripts & GitHub Actions** | Confirm explicit `shell: bash` (`-e -o pipefail`) on piped commands (`gh`, `jq`, `npm view`) so upstream errors abort the step. Check Linux single-argument `ARG_MAX` (~128 KB) when passing file contents (like `package-lock.json`) as CLI args instead of piping via stdin. |
| **Performance PRs (`perf:`)** | Verify identical behavior on edge cases, then measure on target Node versions (e.g., Node 24 and 26) instead of trusting PR-body claims alone. Watch for changes whose gain depends on Node internals or already exists on the newer runtime. |

---

## 4. Repository-Specific Technical Review Checklists

Pair with the matching repository skill and apply only checks relevant to the changed behavior. Confirm commands and paths in the target checkout before executing examples below.

### A. `fastify/fastify` Core (with `fastify-core`)
- [ ] **Keep Core Minimal:** Anything that can be implemented as a plugin should be a plugin. Require a concrete reason for core placement; use `[Question]` when plugin feasibility or rationale is unclear.
- [ ] **V8 Monomorphic Shapes:** Does `Request` (`lib/request.js`) or `Reply` (`lib/reply.js`) initialize all properties in the constructor (`null`/`undefined`), avoiding dynamic property addition/deletion? (`test/same-shape.test.js`)
- [ ] **Hot-Path Discipline:** Are per-request closures, unnecessary `async/await` wrappers, or `Object.assign` allocations avoided in `lib/handle-request.js`, `lib/hooks.js`, `lib/reply.js`, and `lib/request.js`?
- [ ] **Precompiled Standalone Artifacts:** If `build/build-validation.js` or `build/build-error-serializer.js` changed, do committed generated files match their sources? Confirm `build:validation` and `test:validator:integrity` in `package.json`; run the integrity script only in the isolated checkout.
- [ ] **Error & Warning Catalog:** Are new errors defined in `lib/errors.js` via `createError('FST_ERR_...', ...)` and documented in `docs/Reference/Errors.md` (with `types/errors.d.ts` and tests)? Are warnings in `lib/warnings.js` and `docs/Reference/Warnings.md`?
- [ ] **TypeScript Generics (`fastify.d.ts` + `types/*.d.ts`):** Are type parameters (`RawServer`, `RawRequest`, `RawReply`, `Logger`, `TypeProvider`) propagated and tested in `test/types/*.tst.ts` (`npm run test:types`)?
- [ ] **Runtime and Coverage:** Does each fixed bug have a reproducer that fails on the baseline and passes on head, and does the configured coverage gate pass separately? Confirm scripts such as `unit` and `coverage:ci-check-coverage` in the checkout.
- [ ] **Breaking Changes, Backport & Ecosystem Canary:** For `feat!:` / `semver-major`, check `docs/Guides/Migration-Guide-V6.md` coverage. For fixes targeting `main` (v6), assess `backport 5.x` suitability (avoid backporting breaking symbol/contract moves). Suggest `citgm-core-plugins` when touching hooks, `Reply`, streams, or schemas.
- [ ] **Security Boundary:** Cross-check claims against `SECURITY.md`'s threat model (trusted app code/schemas vs untrusted network input; canonical `content` keys; web `Response` framing headers; decoded `request.params` paths).
- [ ] **Ecosystem Docs (`docs/Guides/Ecosystem.md`):** Check **both** alphabetical ordering (`.github/workflows/lint-ecosystem-order.yml` / `.github/scripts/lint-ecosystem.js`) **and** substantive relevance — the package must actually extend or integrate with Fastify rather than being a generic third-party tool.

### B. Fastify Plugins & Standalone Core Libraries (with `fastify-plugins`)
- [ ] **Package classification:** Distinguish registered plugins, type providers, and standalone/performance-critical core libraries (`fast-json-stringify`, `light-my-request`, `busboy`, `find-my-way`, `avvio`, `fastify-cli`, `otel`). Apply adversarial, stream, RFC, and benchmark probes to core libraries without imposing plugin wrappers, Fastify augmentations, or export triplets.
- [ ] **Plugin scope and metadata:** For a registered plugin exposing behavior outside its scope, verify `fastify-plugin` wrapping and metadata matching supported Fastify versions. Preserve intentionally encapsulated route plugins.
- [ ] **Exports:** Preserve supported CJS/ESM entrypoints and named exports. Check the export triplet where the plugin provides it; keep alternative module layouts intact for utilities/type providers.
- [ ] **Lifecycle:** For plugins, validate registration-time setup, hooks, decorators, and resource teardown (`onClose`). For utilities, test their own API, errors, and resource ownership.
- [ ] **Public types and tests:** Update declarations and relevant type tests when the public contract changes, using the checkout's paths and runner. For TSTyche, test invalid calls with `.not.toBeCallableWith(...)` (skip `.toRaiseError()`).
- [ ] **Runtime and coverage:** Test changed behavior and regression cases through the appropriate API and verify coverage gates separately.

### C. `fastify/workflows` (with `fastify-workflows`)
- [ ] **Backward Compatibility of `workflow_call`:** Preserve existing inputs, types, defaults, and caller permissions. Inspect representative caller scenarios in [the workflow validation guide](../../fastify-workflows/references/validation-and-security.md).
- [ ] **40-Character Commit SHA Pinning:** External actions pinned to full 40-char commit SHAs with version comments; relative local workflow references remain paths without SHAs.
- [ ] **Shell-Injection, Pipe & `ARG_MAX` Hardening:** Bind untrusted contexts/inputs via `env:` and double-quote them in `run:`. Use `shell: bash` (`-e -o pipefail`) for piped commands (`gh`, `jq`, `npm view`), and pass large file contents via stdin rather than CLI arguments.
- [ ] **Release Workflow Invariants (`reusable-release.yml`):** Uses `persist-credentials: false`, creates a GitHub-signed commit via GraphQL `createCommitOnBranch`, validates `semver`/`preid`/`dist-tag`/`make-latest`, and refuses prereleases under `dist-tag: latest`.
- [ ] **Least-Privilege Permissions:** Set `permissions: {}` or `permissions: contents: read` at the top level and scope write permissions to individual jobs.
- [ ] **Schema & Documentation Sync:** Run `action-validator` on changed `.github/workflows/*.yml` files and keep `README.md` input tables in sync.

### D. `fastify/website` (with `fastify-website`)
- [ ] **Source-of-Truth Guard:** Keep edits out of git-ignored files (`src/content/docs/`, `public/docs/`, `src/data/*.json`). Direct doc/ecosystem changes to `fastify/fastify/docs/`.
- [ ] **Sponsors & Benchmarks Data:** Confirm `src/data/site.ts` uses `COLLABORATOR_ORGANIZATIONS`, `SPONSORS_TIER_4`, `SPONSORS_TIER_3` (concatenated into `SPONSORS`), `Sponsors.astro` on the homepage, and `benchmarks-post.json` fallback handling where affected.
- [ ] **Base-Aware URLs:** All internal root-absolute links and assets use `withBase(...)` from `~/lib/href`.
- [ ] **XSS Sanitization:** `set:html` and client-side `innerHTML` sanitize untrusted strings with `DOMPurify.sanitize(...)` or `escapeHtml`.
- [ ] **Theme, UI & Accessibility:** Components use semantic tokens from `src/styles/tokens.css` for dark and `[data-theme="light"]` themes, and comply with `.agents/skills/frontend-design/SKILL.md` and `.agents/skills/web-design-guidelines/SKILL.md`.
- [ ] **Build Data Resilience:** Changes in `scripts/*.mjs` succeed locally when `GH_TOKEN` is unset.
- [ ] **Biome, Astro Check & Browser Behavior:** Verify `npm run lint` (`biome check`), `npm run check` (`astro check`), `npm run build:website`, and affected [production preview checks](../../fastify-website/references/validation-and-workflows.md) separately.
