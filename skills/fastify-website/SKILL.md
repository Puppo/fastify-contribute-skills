---
name: fastify-website
description: Maintain or review UI, routing, build-time data, accessibility, and deployment in fastify/website. Uses the repository's embedded design skills. For framework documentation prose or ecosystem entries authored in fastify/fastify/docs, use fastify-core.
---

# Fastify Website Maintainer Skill (`fastify/website`)

Specialized workflow and reference guide for maintaining, reviewing pull requests, and implementing changes in [`fastify/website`](https://github.com/fastify/website) (`@fastify/website`, deployed at [fastify.dev](https://fastify.dev)).

> **Companion Skills Boundary:**
> - **Repository-Embedded Skills ([`.agents/skills/`](https://github.com/fastify/website/tree/main/.agents/skills) & [`skills-lock.json`](https://github.com/fastify/website/blob/main/skills-lock.json)):** `fastify/website` ships with its own local Agent Skills (currently [`frontend-design`](https://github.com/fastify/website/blob/main/.agents/skills/frontend-design/SKILL.md) and [`web-design-guidelines`](https://github.com/fastify/website/blob/main/.agents/skills/web-design-guidelines/SKILL.md), symlinked in `.claude/skills/`). Always inspect `.agents/skills/` and `skills-lock.json` in the target checkout (or fetch them from `fastify/website` when reviewing remotely) and load the matching embedded skill(s) for UI, styling, copy, and accessibility work.
> - When reviewing a pull request or diff in `fastify/website`, pair this skill with [`fastify-code-review`](../fastify-code-review/SKILL.md) for the standardized review flow, adversarial probes, and Fastify maintainer tone.
> - When triaging issues or pre-triaging PRs, pair with [`fastify-triage`](../fastify-triage/SKILL.md).
> - For `fastify/fastify` core code and `docs/`: use [`fastify-core`](../fastify-core/SKILL.md).
> - For `@fastify/*` ecosystem plugins and utilities: use [`fastify-plugins`](../fastify-plugins/SKILL.md).
> - For `fastify/workflows` reusable CI workflows: use [`fastify-workflows`](../fastify-workflows/SKILL.md).

Repository maps, tool versions, and workflow defaults below are orientation examples. Confirm them in the target checkout before applying them; its configuration and contribution rules determine applicability. Source root observed on 2026-12-20: [fastify/website at `c965cab`](https://github.com/fastify/website/tree/c965cab226a28e581c6e807f936f7ea304adb207).

## Scope & Repository Identity

- **In Scope**: `fastify/website` (`package.json` `"name": "@fastify/website"`).
- **Source-of-Truth Boundaries (CRITICAL)**:
  - **Framework Documentation & Ecosystem List**: Never edit or commit files under `src/content/docs/` or `public/docs/`. Fastify documentation is authored in `fastify/fastify/docs/` (including `docs/Guides/Ecosystem.md`) and fetched at build time by `scripts/fetch-docs.mjs`. Use **`fastify-core`** when documentation prose or ecosystem entries need changes.
  - **Benchmarks Data**: `scripts/download-benchmarks.mjs` fetches `src/data/benchmarks.json` (GET, required) and `src/data/benchmarks-post.json` (POST, optional fallback) at build time from `fastify/benchmarks`. Only `scripts/frameworks.json` and the rendering components live in `fastify/website`.
  - **Static Site Roster & Sponsors**: `src/data/site.ts` exports `COLLABORATOR_ORGANIZATIONS`, `SPONSORS_TIER_4`, and `SPONSORS_TIER_3` (concatenated into `SPONSORS`), plus `LEADS`, `COLLABORATORS`, `PAST_COLLABORATORS`, `FEATURES`, and `NAV` (with sponsor logos in `public/organizations/`).
- **Project-Embedded UI/UX Skills ([`skills-lock.json`](https://github.com/fastify/website/blob/main/skills-lock.json) & [`.agents/skills/`](https://github.com/fastify/website/tree/main/.agents/skills))**:
  - Discover all repository-bundled skills by inspecting `skills-lock.json` and `.agents/skills/*/SKILL.md` in the target checkout (or via `gh api repos/fastify/website/contents/.agents/skills` when reviewing outside a local clone) so any newly added repository skills are automatically picked up.
  - Currently bundled skills in `fastify/website` (also symlinked in `.claude/skills/`):
    1. **[`frontend-design`](https://github.com/fastify/website/blob/main/.agents/skills/frontend-design/SKILL.md)** (`.agents/skills/frontend-design/SKILL.md`, upstream: [`anthropics/skills`](https://github.com/anthropics/skills)): Load and follow when designing new UI sections, reshaping layouts, choosing typography/palette hierarchy, or writing UI copy so changes preserve Fastify's intentional telemetry/velocity visual identity rather than generic defaults.
    2. **[`web-design-guidelines`](https://github.com/fastify/website/blob/main/.agents/skills/web-design-guidelines/SKILL.md)** (`.agents/skills/web-design-guidelines/SKILL.md`, upstream: [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills)): Load and follow when reviewing UI PRs, auditing accessibility/UX, or verifying compliance with the Vercel Web Interface Guidelines (`https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/main/command.md`).

---

## Repository Architecture Map

```
fastify/website/
├── .agents/skills/             # Project-embedded Agent Skills (symlinked in .claude/skills/)
│   ├── frontend-design/        # Intentional visual design, typography, token planning & UI copywriting
│   └── web-design-guidelines/  # UI/UX & accessibility review against Web Interface Guidelines
├── skills-lock.json            # Lockfile for project-embedded skills (anthropics/skills, vercel-labs/agent-skills)
├── astro.base.config.mjs       # Single source of truth for base path (`base: "/"`)
├── astro.config.mjs            # Astro config: MDX, Shiki dual themes, sitemap, Pagefind, Tailwind v4, ViteImageOptimizer
├── biome.json                  # Biome formatter & linter config (replaces ESLint/neostandard in this repo)
├── tsconfig.json               # Extends astro/tsconfigs/strict, maps `~/*` -> `src/*`
├── .nvmrc                      # Node.js version for the target checkout
├── .npmrc                      # ignore-scripts=true, min-release-age=7
├── public/
│   ├── favicon.svg / .ico      # Brand icons & OG image (`og-image.png`, generated by scripts/generate-og-assets.mjs)
│   ├── organizations/          # Sponsor & collaborator SVG logos
│   └── docs/                   # [GIT-IGNORED] Extracted docs/<version>/resources/ from fastify/fastify
├── scripts/
│   ├── postinstall.mjs         # Orchestrates build:data pipeline in parallel/sequence
│   ├── fetch-docs.mjs          # Fetches release tarballs from fastify/fastify, rewrites links, emits src/content/docs/ & versions.json
│   ├── build-plugin-list.mjs   # Parses latest Guides/Ecosystem.md into src/data/plugins.json
│   ├── fetch-plugin-downloads.mjs # Enriches plugins with npm monthly downloads into src/data/plugins-by-downloads.json
│   ├── download-benchmarks.mjs # Fetches benchmark-results.json from fastify/benchmarks into src/data/benchmarks.json
│   ├── frameworks.json         # Tracked list of benchmarked frameworks & metadata
│   ├── fetch-contributors.mjs  # Entry point for rolling 30-day org activity leaderboard -> src/data/contributors.json
│   ├── contributors/           # GitHub activity collector, scoring weights, and snapshot fallback logic
│   └── generate-og-assets.mjs  # Sharp script generating og-image.png, apple-touch-icon.png, favicons
├── src/
│   ├── content.config.ts       # Astro Content Collection (`docs`) preserving case & dots in IDs
│   ├── content/docs/           # [GIT-IGNORED] Versioned markdown (`latest`, `v5.x`, `v4.x`, `v3.x`)
│   ├── data/
│   │   ├── site.ts             # Tracked central config: SITE, NAV, BENCHMARK_STATS, FEATURES, SPONSORS, LEADS, COLLABORATORS
│   │   ├── contributors.ts     # Splits contributors.json into ACTIVE_MAINTAINERS & COMMUNITY_CONTRIBUTORS
│   │   └── *.json              # [GIT-IGNORED] Generated JSON data files
│   ├── layouts/
│   │   └── BaseLayout.astro    # HTML head, SEO/OG metadata, FOUC-free theme init, Nav, Footer, Search, live stats script
│   ├── pages/
│   │   ├── index.astro         # Marketing homepage
│   │   ├── ecosystem.astro     # Filterable plugin directory
│   │   ├── benchmarks.astro    # Interactive framework comparison bars
│   │   ├── organizations.astro # Collaborator companies & Tier 4 / Tier 3 sponsors
│   │   ├── community.astro     # Community links, top contributors preview, live Good First Issues filter
│   │   ├── contributors.astro  # Rolling 30-day contributor leaderboard
│   │   ├── 404.astro           # Custom 404 page
│   │   └── docs/
│   │       ├── index.astro     # Redirects /docs -> /docs/latest/
│   │       ├── [...slug].astro # Renders versioned doc page inside DocsShell.astro
│   │       └── [...slug].md.ts # Raw Markdown API endpoint (/docs/<version>/<slug>.md)
│   ├── components/             # Astro UI components (DocsShell, DocsNav, Search, VersionSelect, VersionBanner, etc.)
│   ├── lib/                    # Shared helpers: href.ts (withBase, afterVersion), copy.ts, remark/rehype plugins
│   ├── services/               # Client-side API fetchers with sessionStorage cache (github.ts, npm.ts, gfi.ts)
│   └── styles/                 # Tailwind v4 + CSS tokens (global.css, tokens.css, base.css, utilities.css, prose.css)
└── .github/workflows/          # deploy-website.yml, preview.yml, lock-threads.yml
```

---

## Workflow 1: Reviewing a Pull Request in `fastify/website`

1. **Check Source-of-Truth & Generated Files**:
   - Reject PRs that commit generated files (`src/content/docs/**`, `public/docs/**`, `src/data/*.json`, `build/`, `.astro/`).
   - If a PR attempts to fix a typo in Fastify's documentation or add a plugin to the ecosystem page by editing generated files, instruct the author to open the PR against `fastify/fastify` (`docs/` or `docs/Guides/Ecosystem.md`).
2. **Verify Base-Aware Routing & Links**:
   - Confirm all internal root-absolute links (`href="/..."`, asset paths, client-side Pagefind imports) wrap paths with `withBase(...)` from `~/lib/href`.
   - Confirm doc version switching and canonical/edit links use `afterVersion(docId)` and preserve case/dot structure.
3. **Audit UI, Theme, Security & Accessibility (with `web-design-guidelines` & `frontend-design`)**:
   - When reviewing `.astro` pages, components, or CSS changes, load the repository's embedded **`.agents/skills/web-design-guidelines/SKILL.md`** and **`.agents/skills/frontend-design/SKILL.md`**.
   - Check that components use semantic CSS tokens (`bg-bg`, `bg-surface`, `text-fg`, `text-fg-soft`, `text-muted`, `border-border`, `text-amber-ink`) from `src/styles/tokens.css` so both dark mode (default) and `[data-theme="light"]` render with proper contrast.
   - Verify any `set:html` or client-side `innerHTML` sanitizes untrusted/markdown strings with `DOMPurify.sanitize(...)` (`isomorphic-dompurify`) or HTML escaping.
   - Check keyboard accessibility (`:focus-visible`, `<dialog>` Escape handling, `aria-label`, `aria-current="page"`, `prefers-reduced-motion: reduce`) and Web Interface Guidelines compliance.
4. **Verify Build-Time Data Scripts (`scripts/`)**:
   - Ensure changes to `scripts/*.mjs` handle network errors/rate-limits gracefully and allow local builds without `GH_TOKEN` to succeed (using cached/existing snapshots or fallback values).
5. **Check Linting, Types & Workflows**:
   - Confirm `npm run lint` (`biome check`), `npm run check` (`astro check`), and `npm run build:website` pass.
   - In `.github/workflows/`, verify third-party actions are pinned to full 40-character commit SHAs and untrusted PR contexts are handled safely.

---

## Workflow 2: Implementing Features or Fixes in `fastify/website`

1. **Load Relevant Reference Guide(s) & Project-Embedded Skills**:
   - Modifying build scripts (`scripts/`), content collections (`src/content.config.ts`), or data (`src/data/`) -> read [references/architecture-and-data-pipeline.md](references/architecture-and-data-pipeline.md).
   - Modifying Astro pages (`src/pages/`), components (`src/components/`), styles (`src/styles/`), or client services (`src/services/`, `src/lib/`) -> read [references/components-and-styling.md](references/components-and-styling.md) **AND** load the repository's embedded skills:
     - **`.agents/skills/frontend-design/SKILL.md`** when building or redesigning visual components, layouts, typography, motion, or UI copy.
     - **`.agents/skills/web-design-guidelines/SKILL.md`** to audit the resulting UI against Web Interface Guidelines.
   - Running checks, fixing Biome lint issues, or updating `.github/workflows/` -> read [references/validation-and-workflows.md](references/validation-and-workflows.md).
2. **Ensure Build Data Exists Before Typechecking or Building**:
   - Because `src/data/*.json` and `src/content/docs/` are git-ignored, TypeScript imports like `import benchmarksData from "~/data/benchmarks.json"` and `import versionsData from "~/data/versions.json"` will fail in a fresh checkout until `npm run build:data` has been executed.
3. **Implement Changes**:
   - Use the `~/*` path alias for all imports under `src/`.
   - Format and lint with Biome (`npm run lint` / `npm run lint:fix` — note: Biome uses tabs for indentation by default in this repo).
4. **Validate**:
   - Run `npm run lint` (`biome check`).
   - Run `npm run check` (`astro check`).
   - Run `npm run build:website` to verify the full data pipeline, Astro static generation, and Pagefind search indexing.
   - For UI/routing changes, run the affected [production preview checks](references/validation-and-workflows.md) and report browser observations separately from build results.

---

## Pre-Submission Checklist

- [ ] No git-ignored generated files (`src/content/docs/`, `public/docs/`, `src/data/*.json`, `build/`) are staged.
- [ ] All internal root-relative URLs use `withBase()` from `~/lib/href`.
- [ ] Dynamic HTML uses `DOMPurify.sanitize()` or explicit HTML entity escaping.
- [ ] Both dark (default) and light (`[data-theme="light"]`) themes are supported via semantic tokens.
- [ ] UI/UX changes follow `.agents/skills/frontend-design/SKILL.md` and pass `.agents/skills/web-design-guidelines/SKILL.md` checks.
- [ ] `npm run lint` (`biome check`) passes with zero errors.
- [ ] `npm run check` (`astro check`) passes with zero errors.
- [ ] `npm run build:website` succeeds and generates `./build` with Pagefind indexes.
- [ ] Relevant production-preview interactions are verified in a browser, or reported as `Not run` with a reason.

---

## Reference Navigation

| Area | Reference File | When to Read |
|------|----------------|--------------|
| **Architecture & Data Pipeline** | [references/architecture-and-data-pipeline.md](references/architecture-and-data-pipeline.md) | Modifying `scripts/*.mjs`, `src/content.config.ts`, `src/data/site.ts`, `src/data/contributors.ts`, or debugging doc/plugin/benchmark fetching. |
| **Components, Pages & Styling** | [references/components-and-styling.md](references/components-and-styling.md) | Modifying `.astro` pages/components, Pagefind search, dark/light theme tokens (`src/styles/`), remark/rehype plugins, or client-side services. |
| **Validation & Workflows** | [references/validation-and-workflows.md](references/validation-and-workflows.md) | Running Biome (`biome.json`), `astro check`, local builds, or maintaining `.github/workflows/deploy-website.yml` and `preview.yml`. |
