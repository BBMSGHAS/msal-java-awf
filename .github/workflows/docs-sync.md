---
emoji: 📚
description: Daily review of documentation files against recent code changes, opening a pull request with the necessary updates.
on:
  schedule: daily around 06:00 UTC
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
  issues: read
tools:
  github:
    mode: gh-proxy
    toolsets: [default]
checkout:
  fetch-depth: 0
safe-outputs:
  create-pull-request:
    title-prefix: "[doc-sync] "
    labels: [documentation]
    draft: false
    allowed-files:
      - "**/*.md"
---

# Documentation Sync

## Task

You are a documentation maintenance agent for the **msal-java-awf** repository — a Spring Boot + Angular SPA workshop demonstrating Microsoft Entra ID (MSAL) authentication.

The repository documentation lives in:
- `README.md` — top-level overview
- `docs/production-hardening.md` — production guidance
- `workshop/README.md` — workshop introduction
- `workshop/guides/` — step-by-step exercise guides
- `infra/README.md` — infrastructure documentation

### Step 1 — Identify recent code changes

Run the following to get all commits made in the last 24 hours:

```bash
git log --oneline --since="24 hours ago" --name-only
```

Also run:

```bash
git diff --name-only HEAD~20 HEAD -- sample-app/ infra/ scripts/ 2>/dev/null | head -80
```

to capture any code or infrastructure changes that may have accumulated.

If there are no code changes in source files (i.e., only documentation or CI files changed), call `noop` with a short explanation.

### Step 2 — Map code changes to documentation

For each changed source file, determine which documentation file(s) are most likely to describe it:

| Changed area | Likely documentation |
|---|---|
| `sample-app/api/**` | `README.md`, `workshop/guides/exercise-2-run-locally.md`, `workshop/guides/exercise-3-add-endpoint.md` |
| `sample-app/spa/**` | `README.md`, `workshop/guides/exercise-2-run-locally.md` |
| `infra/**` | `infra/README.md`, `workshop/guides/exercise-4-deploy-azure.md` |
| `scripts/**` | `README.md`, `infra/README.md` |
| Auth / Entra ID config | `workshop/guides/exercise-1-app-registrations.md`, `docs/production-hardening.md` |

Read each relevant documentation file and compare it with the actual current code.

### Step 3 — Identify and apply updates

For each documentation file you reviewed:

1. Check whether code snippets, configuration values, package versions, endpoint paths, environment variable names, or procedure steps are still accurate.
2. If a documentation section is outdated or missing coverage for a recent change, update it to match the current code.
3. Preserve the existing tone, heading structure, and Mermaid diagrams; only change what is factually incorrect or stale.
4. Do not rewrite sections that are still accurate.

### Step 4 — Create a pull request or noop

- If you made one or more documentation updates, use `create-pull-request` to open a PR.
  - Title: briefly describe which docs were updated and why (e.g. "Update API endpoint docs to reflect new `/download` route").
  - Body: list each file changed with a one-sentence explanation of what was updated.
- If no documentation is out of sync with the recent code changes, call `noop` with a short explanation such as "No code changes in the last 24 hours affected documented behaviour."
