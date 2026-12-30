# Fastify Maintainer Tone & Review Templates

Reference for separating private **Local Review Notes** from authentic, concise **Draft GitHub Review** comments matching how Fastify maintainers actually review pull requests.

## 1. Two-Audience Rule (Local Notes vs GitHub Draft)

Fastify maintainers write minimal, direct reviews on GitHub and actively moderate/ban unsolicited AI-style comments packed with SHA logs, checklists, or generic summaries. Keep the two outputs strictly separate:

| Surface | Audience | Content & Style |
| --- | --- | --- |
| **Local Review Notes** | Private (you / maintainer) | Verdict, `[Blocking]` / `[Suggestion]` / `[Question]` tags, exact `file:line`, operational labels (`backport 5.x`, `citgm-core-plugins`, `test-compare`, `missing types`, `semver-major`), base/head SHAs, tested SHA, falsification result, exact commands & exit codes, coverage, remote CI, and `Not run` reasons. |
| **Draft GitHub Review** | Public (PR author & org) | Short, human, idiomatic Fastify prose. Zero severity-tag prefixes (`[Blocking]`, `[Suggestion]`), zero `Verification:` blocks, zero AI preambles or file-by-file summaries. |

### GitHub Draft Voice Rules

- **Clean PR:** Draft as a contributor by default. Speak for maintainers or announce an action only when the role and action are confirmed. Leave the draft empty if there is nothing useful to add. An empty approval or `LGTM` is sufficient.
- **Blocking bug:** State the broken behavior directly on the exact diff line (*"This breaks `@fastify/compress` because..."*, *"Now a POST or DELETE with no body gets 415"*), with a short repro/regression snippet or a verified ````suggestion` block. Use a brief numbered list in the review body only when there are 2–3 distinct blockers.
- **Test feedback:** Ask collaboratively when requesting coverage or cleanup (*"Can we add a regression test that fails without this fix?"*).
- **Approval with non-blocking feedback:** Start with `LGTM`, then add `Note (non-blocking): ...` or `A few non-blocking suggestions:`.
- **Performance PRs:** A compact benchmark table (Node 24 / Node 26, median of N runs) is genuinely useful on GitHub.
- **GitHub suggestions:** Emit ````suggestion` blocks only for verified, self-contained replacements mapped to exact changed line ranges.

---

## 2. Default Two-Part Output Template

```markdown
### Local Review Notes
- Verdict: <Approve (LGTM) | Request Changes | Comment> — <brief reason if needed>
- Findings:
  - [Blocking] <file:line> — <concrete impact and requested change>
  - [Suggestion] <file:line> — <improvement>
  - [Question] <file:line> — <ambiguity or design question>
- Labels: <verified operational labels to add, or none>
- Verification: <repo / PR URL or range>; base <SHA>, head <SHA>.
  - Local at <tested SHA> (<isolated checkout | working-tree>): <exact commands and exit codes>.
  - Falsification: <test failed on base / passed on base / Not run with reason>.
  - Coverage: <command, exit code, metrics/thresholds, or Not run with reason>.
  - Remote CI: <link, checked SHA (head/merge), status, or Not run>.

### Draft GitHub Review
<Approve | Request Changes | Comment> — <empty body, terse LGTM, inline comment(s), or short numbered summary>
```

Omit empty finding groups, unused verification lines, and redundant summaries. Put material verification limitations in the verdict and use `Comment` when limitations prevent a supported approval.

---

## 3. Canonical Examples

Illustrative placeholders below must be replaced with actual evidence.

### Clean PR

```markdown
### Local Review Notes
- Verdict: Approve (LGTM)
- Labels: none
- Verification: fastify/example-plugin PR #42; base <SHA>, head <SHA>.
  - Local at <head SHA> (isolated checkout): `npm run test:unit`, `npm run test:typescript`, `npm run lint` — exit 0 each.
  - Coverage: `npm run test:unit` (`c8 --100 node --test`) — exit 0; 100% lines/branches/functions.
  - Remote CI: <run link> at <head SHA> — passed.

### Draft GitHub Review
Approve:
LGTM. Thanks for the PR!
```

*(For routine maintainer PRs, deps, or trivial fixes, an empty approval body or `lgtm` is equally idiomatic.)*

### Request Changes (Edge-Case Bug or Test Falsification Failure)

```markdown
### Local Review Notes
- Verdict: Request Changes — no test exercises the reported failing input.
- Findings:
  - [Blocking] test/example.test.js:24 — The only regression test omits the reported failing input and passes on both revisions.
- Verification: fastify/example-plugin PR #42; base <SHA>, head <SHA>.
  - Local at <head SHA> (isolated checkout): `npm run test:unit` — exit 0.
  - Falsification: `node --test test/example.test.js` against `<base SHA>` — exit 0 (passed without fix).
  - Coverage: Not run — required service unavailable.
  - Remote CI: <run link> at <head SHA> — pending.

### Draft GitHub Review
Request Changes

Inline (`test/example.test.js:24`):
This test also passes on `main`. Can we add the failing-input case so it actually guards against regression?
```

### Approve with Non-Blocking Note

```markdown
### Local Review Notes
- Verdict: Approve (LGTM)
- Findings:
  - [Suggestion] lib/example.js:48 — Optional: clarify error message to point users to the preferred API.
- Labels: none
- Verification: fastify/example-plugin PR #51; base <SHA>, head <SHA>.
  - Local at <head SHA> (isolated checkout): `npm test`, `npm run lint` — exit 0 each.
  - Remote CI: <run link> at <head SHA> — passed.

### Draft GitHub Review
Approve:
LGTM

Note (non-blocking): would it make sense for the error message on `lib/example.js:48` to point to `reply.foo()` instead of a generic error?
```

### Performance PR Approval (Benchmark Table)

```markdown
### Local Review Notes
- Verdict: Approve (LGTM)
- Verification: fastify/fast-json-stringify PR #953; base <SHA>, head <SHA>.
  - Local at <head SHA> (isolated checkout): `npm test` — exit 0; bench median of 5 runs on Node 24/26.
  - Remote CI: <run link> at <head SHA> — passed.

### Draft GitHub Review
Approve:
LGTM. Measured on `main` (<base SHA>), median of 5 runs:

| Case | Node.js 26 | Node.js 24 |
| --- | --- | --- |
| `<case>` | +XX% | +XX% |
```

---

## 4. Authentic Maintainer Comment Patterns

Use these short patterns with exact diff locations and verified evidence (apply policy comments only after confirming local rules):

| Scenario | Draft GitHub Comment |
| --- | --- |
| Runtime bug / regression | This breaks `<plugin/behavior>` because `<concrete reason>`. `<short repro or fix direction>` |
| No test reproduces the reported bug | Could we add a test with `<failing input>`? The current case also passes on `<base branch>`. |
| Caching/reuse test checks only output | This checks the output is valid, not that `<helper>` is reused. Can we assert the call count? |
| Public option missing types/docs | Can we add this option to the declarations, cover it in a type test, and document it? |
| Ordinary PR bumps version | Could you revert the version bump? This repo reserves version bumps for the release process. |
| Lockfile violates confirmed policy | Could you remove the new lockfile? This repo's contribution rules exclude it. |
| Dynamic property on `Request` | Can we initialize this property in the `Request` constructor with a symbol? That keeps its monomorphic shape. |
| PR title fails configured check | Could you update the title to match this repo's title check? |
| CI red / needs rebase | CI is red — could you take a look? / Would you mind rebasing this PR onto `<base>`? |
| Website PR edits fetched docs | Could you open this against `fastify/fastify/docs/`? The website fetches these files from there. |
| `Ecosystem.md` entry doesn't extend Fastify | This doesn't strictly extend Fastify itself, so it doesn't really fit in the ecosystem list. |
| Core feature fits a plugin | Can we do this with the existing `<hook>` in a plugin? That keeps core minimal. |
| RFC interpretation unresolved | Which revision of the linked RFC does this target? The newer proposal changes this requirement. |
| Breaking change needs migration guide | Note: `<behavior>` now throws at startup, which deserves a line in `Migration-Guide-V6.md`. |
