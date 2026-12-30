---
name: fastify-workflows
description: Maintain or review reusable CI and release definitions in fastify/workflows, including caller compatibility, security, validation, and tag releases. Use fastify-plugins when configuring caller workflows in individual plugin or utility repositories.
---

# Fastify Workflows Repository Maintainer (`fastify/workflows`)

Use this skill when maintaining, reviewing pull requests, or implementing changes inside the **[`fastify/workflows`](https://github.com/fastify/workflows)** repository (`@fastify/workflows`).

> **Boundary Note:** This skill is specifically for maintaining the centralized `fastify/workflows` repository. When reviewing a pull request in `fastify/workflows`, pair this skill with [`fastify-code-review`](../fastify-code-review/SKILL.md). When triaging issues or pre-triaging PRs, pair with [`fastify-triage`](../fastify-triage/SKILL.md). When configuring or maintaining an individual `@fastify/*` plugin repository that *calls* these workflows, use [`fastify-plugins`](../fastify-plugins/SKILL.md) instead.

---

Repository maps, tool versions, and workflow defaults below are orientation examples. Confirm them in the target checkout before applying them; its configuration and contribution rules determine applicability. Source root observed on 2026-12-20: [fastify/workflows at `d6ec174`](https://github.com/fastify/workflows/tree/d6ec17466850dc5fe492767fa066bf0911e88a29) (latest release `v7.2.0` at [`731d0cc`](https://github.com/fastify/workflows/commit/731d0cca9a6a5b9586dad6b0326d49001ab9216f)).

## Step 1: Recognize `fastify/workflows` Repository Characteristics

Before reviewing a diff or editing files in `fastify/workflows`, observe these repository truths:

1. **Workflow-Only Repository (No Runtime JS/TS or `npm test`):**
   - `package.json` (`"name": "@fastify/workflows"`, `"private": true`) contains `"scripts": {}`, `"dependencies": {}`, and `"devDependencies": {}`.
   - There are **no** JavaScript source files, TypeScript declarations, unit tests, type tests, or integration tests in this repository. Never invent `npm test` or `npm run lint` commands.
2. **Every Reusable Workflow Change Has Organization-Wide Blast Radius:**
   - Official Fastify plugins and libraries call `.github/workflows/plugins-ci*.yml`, `reusable-release.yml`, and `lock-threads.yml`.
   - Removing or renaming a `workflow_call` input, changing a default value incompatibly, or tightening required caller permissions without a major version bump breaks CI across the entire Fastify organization.

---

## Repository Layout (`fastify/workflows`)

```text
.
├── .editorconfig
├── .gitattributes
├── .gitignore
├── CONTRIBUTING.md                                      # feat/ branches, American English, sentence-case headings, optic release
├── LICENSE                                              # MIT
├── package.json                                         # @fastify/workflows (private: true, scripts: {})
├── README.md                                            # Usage examples, input tables, trusted publishing guide
└── .github/
    ├── dependabot.yml                                   # Monthly github-actions updates (prefix: ci, 7-day cooldown)
    └── workflows/
        ├── lock-threads.yml                             # Reusable: locks inactive issues/PRs after 90 days
        ├── nested-quality.yml                           # Reusable helper: dependency-review, license-check, linter
        ├── ossf-scorecard.yml                           # Internal: runs reusable-ossf-scorecard.yml on fastify/workflows
        ├── plugins-ci.yml                               # Reusable: core multi-OS (ubuntu/macos/windows) & Node matrix CI
        ├── plugins-ci-elasticsearch.yml                 # Reusable: Elasticsearch container CI
        ├── plugins-ci-kafka.yml                         # Reusable: Zookeeper + Kafka container CI
        ├── plugins-ci-mongo.yml                         # Reusable: MongoDB container CI
        ├── plugins-ci-mysql.yml                         # Reusable: MySQL container CI
        ├── plugins-ci-package-manager.yml               # Reusable: pnpm & yarn cross-package-manager CI
        ├── plugins-ci-postgres.yml                      # Reusable: PostgreSQL container CI
        ├── plugins-ci-redis.yml                         # Reusable: Redis 5/6/7/8 container matrix CI
        ├── release.yml                                  # Internal: releases fastify/workflows & syncs vX/vX.Y tags via optic
        ├── reusable-ossf-scorecard.yml                  # Reusable: OSSF Scorecard SARIF analysis & upload
        ├── reusable-release.yml                         # Reusable: npm OIDC provenance publish + GitHub release for plugins
        └── validate-workflows-files.yml                 # Internal CI: validates all .github/workflows/*.yml via action-validator
```

---

## Step 2: Load the Relevant Reference

Load the reference file(s) matching your task in `fastify/workflows`:

| Workflow Area | When to Load | Reference |
| --- | --- | --- |
| **1. Reusable CI & Service Workflows** | Modifying `plugins-ci.yml`, `nested-quality.yml`, `plugins-ci-package-manager.yml`, or any `plugins-ci-<service>.yml` (`redis`, `postgres`, `mysql`, `mongo`, `kafka`, `elasticsearch`)—including Node.js default versions, OS matrices, service container versions/healthchecks, `license-check`, or Dependabot `automerge`. | [references/ci-workflows.md](references/ci-workflows.md) |
| **2. Reusable Release, Security & Internal Repo Workflows** | Modifying `reusable-release.yml` (npm OIDC trusted publishing, `release` environment gate, `release:build` hook), `reusable-ossf-scorecard.yml`, `lock-threads.yml`, or `fastify/workflows`'s own internal workflows (`release.yml`, `ossf-scorecard.yml`, `validate-workflows-files.yml`, `.github/dependabot.yml`). | [references/release-and-maintenance.md](references/release-and-maintenance.md) |
| **3. Authoring, Security, Validation & Docs** | Reviewing or validating workflow YAML syntax (`action-validator`), checking 40-char SHA pinning, shell-injection safety in `run:` blocks, `permissions:` blocks, `persist-credentials`, `README.md` input tables, or `CONTRIBUTING.md` conventions. | [references/validation-and-security.md](references/validation-and-security.md) |

---

## Core `fastify/workflows` Maintainer Rules

1. **Synchronize Shared Inputs & Node Defaults Across All `plugins-ci*.yml` Files:** When updating default `node-versions` (e.g., `'["24", "26"]'`), `actions/checkout`, `actions/setup-node`, or `fastify/github-action-merge-dependabot`, update `plugins-ci.yml`, `plugins-ci-package-manager.yml`, and all `plugins-ci-<service>.yml` files consistently.
2. **40-Character Commit SHA Pinning:** Every external `uses:` action must be pinned to a full 40-character commit SHA with a trailing version comment (`# vX.Y.Z`). Internal calls within `fastify/workflows` use `./.github/workflows/<file>.yml`.
3. **Validate & Sync `README.md`:** Run the configured `action-validator` check, inspect affected caller scenarios, and update input/usage documentation when the contract changes. Report syntax, schema validation, contract inspection, and execution evidence separately; unavailable checks are `Not run`.
