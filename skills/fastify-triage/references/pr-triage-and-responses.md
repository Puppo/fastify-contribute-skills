# PR Triage Commands, Labels & Fastify Response Patterns

Reference for read-only `gh` triage inspection, operational label verification, and concise Fastify reply drafts.

---

## 1. Read-Only `gh` Triage Commands

Inspect repository metadata and existing labels before suggesting actions:

```bash
# Confirm valid labels in the target repository
gh label list --repo <owner/repo> --limit 100

# Inspect an issue and all comments
gh issue view <number> --repo <owner/repo> --json title,body,state,stateReason,labels,author,comments,url

# Search potential duplicate issues or PRs
gh issue list --repo <owner/repo> --state all --search "<keywords>" --limit 20
gh pr list --repo <owner/repo> --state all --search "<keywords>" --limit 20

# Quick PR pre-triage snapshot (branch, conflicts, CI status, author, labels)
gh pr view <number> --repo <owner/repo> --json url,title,body,baseRefName,baseRefOid,headRefName,headRefOid,headRepository,author,labels,mergeable,mergeStateStatus,statusCheckRollup,files
```

Check `statusCheckRollup` for trivial lint/format failures or transient `.npmrc` `min-release-age=7` blocks after a recent internal package release before concluding a PR fails functionally.

---

## 2. Label Taxonomy

Always verify exact label spelling via `gh label list --repo <owner/repo>`.

### `fastify/fastify` Operational Labels

| Label | Effect / Meaning |
| --- | --- |
| `backport 5.x` | Triggers `backport.yml` after merge to open a backport PR against the `5.x` maintenance line. |
| `citgm-core-plugins` | Triggers `citgm.yml` to run official `@fastify/*` plugin test suites against the PR branch (label auto-removes afterward). |
| `test-compare` | Triggers `test-compare.yml` to verify new tests fail on `base` and pass on the PR head. |
| `missing types` | Triggers `missing_types.yml` on merge to open a follow-up `good first issue` + `typescript` issue. |
| `semver-major` | Signals a breaking change targeting v6; requires a Lead Maintainer to merge (`CONTRIBUTING.md`). |
| `semver-minor` | Signals a backwards-compatible feature addition. |
| `v6.x` | Tracks work scoped to Fastify v6. |
| `need info` | Missing MRE or key reproduction details. |
| `plugin suggestion` | Feature fits a plugin rather than core. |
| `good first issue` / `help wanted` | Well-scoped work open to community contributions. |
| `bug`, `documentation`, `typescript`, `plugin`, `duplicate`, `wontfix` | Classification labels (note `.github/labeler.yml` auto-applies `documentation`, `github actions`, `typescript`, `plugin`, `test` on matching paths). |

### Plugin, Workflows & Website Repositories

Smaller repos usually expose a subset such as `bug`, `documentation`, `enhancement`, `good first issue`, `help wanted`, `question`, `semver-major`, `semver-minor`, `duplicate`, `invalid`, and `wontfix`. Skip labels that do not exist in the target repository rather than inventing them.

---

## 3. Separated Triage Output Format

Draft as a contributor by default. Speak for maintainers or announce an action only when the role and action are confirmed. Leave the draft empty if there is nothing useful to add.

Keep private analysis separate from anything posted to GitHub:

```markdown
### Local Triage Notes
- Target: <owner/repo>#<num> (<issue | PR>)
- Classification: <category>
- Checks: duplicates (<none | links>), LTS/Node (<supported | EOL>), security (<N/A | in-scope | non-vuln citing SECURITY.md>), MRE (<present | missing>)
- Recommended labels: <verified labels or none>
- Recommended action: <keep open | close as completed | close as not planned | move to private channel | hand off to fastify-code-review>
- Merge authority (PRs only): <applicable rule and source, or Unknown>

### Draft GitHub Comment
<short, natural reply — omit if no reply is needed>
```

---

## 4. Authentic Fastify Triage Response Patterns

Adapt only the relevant lines; keep comments short, factual, and free of internal tags or checklists:

| Scenario | Draft GitHub Comment |
| --- | --- |
| **Usage / support question** | For usage questions, please use [fastify/help](https://github.com/fastify/help). *(Include a 1–2 sentence answer first when immediate.)* |
| **Missing MRE (`need info`)** | Can you provide a minimal reproducible example (a standalone script or public repo without extra frameworks)? It is hard to diagnose from the snippet alone. |
| **Outside the documented threat model** | Thanks for the report. The [security policy](<target policy URL>) covers this case under `<section>`. |
| **Transitive CVE already fixed upstream** | Thanks for the report. `<cve/ghsa>` is in `<pkg>` and is already fixed upstream in `<version>` ([release link]); a fresh install resolves to the patched version. |
| **Core feature fits a plugin** | This looks like a good fit for a plugin using `<hook/decorator>` rather than adding it to core. Would you be interested in creating one? |
| **Historical `wontfix` (tarball size)** | Thanks for looking into this. We intentionally keep these files in the tarball; see [fastify/skeleton#42](https://github.com/fastify/skeleton/issues/42#issuecomment-1208090783) for the reasoning. |
| **Duplicate / superseded PR** | Thanks for the contribution! `<issue #X>` is already resolved by `<PR #Y>`. |
| **Conflicted PR / stale branch** | Would you mind rebasing this PR onto the latest `<base branch>`? |
| **Red CI (simple lint/test failure)** | CI is red — could you take a look at the failing `<lint/test>` check? |
| **Confirmed bug inviting a PR** | Would you like to send a Pull Request to address this issue? Remember to add unit tests. |
| **Internal security setup thread** | Could we move this discussion to a private channel? |
