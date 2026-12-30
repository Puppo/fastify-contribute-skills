# Issue Classification & `SECURITY.md` Triage Reference

Detailed criteria for classifying Fastify issues and evaluating security or CVE reports. `SECURITY.md` details below were observed on `2026-12-20` against [`fastify/fastify` at `780cf49`](https://github.com/fastify/fastify/blob/780cf49b660e916baa11987846d081b24f49f24f/SECURITY.md); verify the target repository's `SECURITY.md` and `docs/Reference/LTS.md` before closing an issue.

---

## 1. Issue Classification Matrix

| Issue Type | Verification Signals | Recommended Labels / State | Action |
| --- | --- | --- | --- |
| **Usage / "How do I..." question** | Seeks help using Fastify rather than reporting a defect or proposing a change. | `question` (if present); close as `completed` | Answer briefly when the answer is immediate, then redirect to [`fastify/help`](https://github.com/fastify/help) (per `fastify/.github/.github/ISSUE_TEMPLATE/config.yml`). |
| **Bug without MRE** | Missing Fastify/Node/OS versions or minimal runnable repro; relies on snippets tied to meta-frameworks (Next.js, Gatsby) or private apps. | `need info`; keep open | Ask for a minimal public repo or copy-paste standalone script per `fastify/.github`'s `bug.yml`. |
| **Bug on EOL Fastify or unsupported Node.js** | Affects a release outside `docs/Reference/LTS.md` or an unsupported Node.js major. | Close as `not planned` (or `completed` if fixed in a supported line) | Cite `docs/Reference/LTS.md` or the relevant Migration Guide. |
| **Confirmed bug / valid enhancement** | Reproduces cleanly on a supported version or clearly aligns with repo scope. | `bug` or `feature request` / `enhancement`; add `good first issue` or `help wanted` when self-contained | Thank the reporter and invite a PR with unit tests. |
| **Core feature fitting a plugin** | Implementable via existing hooks, decorators, content-type parsers, or encapsulation without changing core. | `plugin suggestion`; optionally `good first issue` | Name the extension point and encourage building it as a plugin to keep core minimal. |
| **Duplicate or historical `wontfix`** | Matches an existing issue/PR or a settled org decision (e.g., excluding tests/docs from npm tarballs -> [`fastify/skeleton#42`](https://github.com/fastify/skeleton/issues/42)). | `duplicate` or `wontfix`; close as `not planned` | Link the canonical issue, PR, or rationale so the reporter has context. |
| **Internal org security setup** | Discusses private maintainer tooling, permissions, or internal org security workflows. | Close public thread | Move the discussion to private maintainer/security channels rather than debating it publicly. |

---

## 2. Fastify Threat Model (`SECURITY.md`)

Fastify's threat model extends the [Node.js security policy](https://github.com/nodejs/node/blob/main/SECURITY.md):

- **Trusted:** Application code (plugins, handlers, hooks, schemas), configuration, and the runtime environment. Assumes Node.js runs with `insecureHTTPParser: false`.
- **Untrusted:** All network input (HTTP headers, body, query strings, URL parameters).

### In-Scope Vulnerabilities

- Parsing flaws that bypass validation or security controls.
- DoS triggered by malformed network input against Fastify's core.
- Bypasses of built-in protections (prototype poisoning, canonical schema validation, or documented path containment in official plugins such as `@fastify/static`).

### Documented Non-Vulnerabilities

Cite the relevant `SECURITY.md` bullet when redirecting or closing reports in these categories:

- **Application code vulnerabilities:** XSS, SQL injection, or other flaws in user-written handlers, hooks, or plugins.
- **Unvalidated template selection:** Passing untrusted input directly as a template name or path (e.g., `reply.view(request.query.page)`) without validation or allowlisting. A template root is not a security sandbox unless the API explicitly guarantees path containment (bypasses of documented containment remain in scope).
- **Decoded route parameters used as paths:** Route params and wildcards are percent-decoded (`..%2f` becomes `../`), and wildcards capture literal `/`. Passing them directly to `path.join` or `fs` APIs without app validation is an application vulnerability (bypasses of path containment in `@fastify/static` remain in scope).
- **Malicious application code, weak user schemas, ReDoS in user regex patterns, missing auth/rate-limiting, or configuration mistakes:** All trusted application/configuration concerns.
- **Content-type parser/schema mismatches:** Regex content-type parsers matching incoming requests absent from `schema.body.content` skip validation for those requests; matching accepted parsers to schema entries is an application concern.
- **Non-canonical `content` schema keys:** `schema.body.content` and `schema.response[code].content` match exact lowercase essence MIME types (plus `*/*` for response schemas). Keys like `Application/JSON`, `application/json; charset=utf-8`, ` application/json `, or `application/*` never match by design (bypasses against canonical keys remain in scope).
- **Headers forwarded from a web `Response`:** Returning a `Response` (e.g., `return fetch(url)`) copies its status and headers onto the reply. The application is responsible for stripping hop-by-hop and framing headers (`connection`, `keep-alive`, `transfer-encoding`, `content-length`, `content-encoding`, `upgrade`, `proxy-connection`, `te`, `trailer`). Framework-emitted invalid responses without app-supplied headers remain in scope.
- **`insecureHTTPParser: true` deployments, third-party app dependencies, resource exhaustion from user handlers, and info disclosure explicitly enabled by config.**

---

## 3. Pre-Release Versions & Transitive Dependency CVEs

- **Pre-release versions (`-alpha`, `-rc`):** Not supported for production and excluded from security releases, advisories, and CVEs. Fix issues affecting only a pre-release in the next pre-release or stable release; advisories/CVEs for issues affecting both stable and pre-release lines list only the affected stable versions.
- **Transitive dependency CVE reports:** Check whether the vulnerable dependency already has a patched release inside Fastify's declared semver range. When a fresh install already resolves to the patched version, reply with the upstream release/advisory links and close as `not planned`.

---

## 4. Reporting & Disclosure Rules

- **Intake channel:** Direct reporters to GitHub Security Advisories (`https://github.com/fastify/<repo>/security/advisories/new`). HackerOne is closed; Fastify operates under the [OpenJS CNA](https://cna.openjsf.org/), and reporters should let the Fastify Security Team handle CVE assignment.
- **Triage SLA & separation of duties:** Initial Security Team response target is **4 business days**. The Security Team member who creates or files a report and the member who triages it must be two different people.
- **Informative advisories:** Avoid creating "informative" GitHub advisories for non-vulnerabilities; automated scanners (`snyk`, `npm audit`, etc.) propagate them to downstream consumers.
- **CI/CD vulnerability PoCs:** Keep CI/CD exploit demonstrations out of pull requests against `fastify/*` repositories (they trigger GitHub abuse/content reports as unsolicited exploits). Reproduce them in an isolated external repository configured the same way.
