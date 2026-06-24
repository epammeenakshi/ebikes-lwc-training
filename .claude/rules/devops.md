---
paths: [".github/workflows/**", "config/**", "scripts/**", "package.json", "sfdx-project.json"]
---

# DevOps & CI/CD

> Deployment pipeline, org management, and developer workflow for E-Bikes LWC.

---

## Pipeline Platform

**GitHub Actions** — all CI/CD is defined in `.github/workflows/`. No GitLab CI, Azure DevOps, or Jenkinsfile present.

---

## Workflow Inventory

| File | Trigger | Purpose |
|------|---------|---------|
| `ci.yml` | Push to `main`, `workflow_dispatch` | Full build + scratch org deploy + Apex tests |
| `ci-pr.yml` | Pull Request (opened/edited/sync/reopened), `workflow_dispatch` | Same as CI + Dependabot auto-merge |
| `auto-assign.yml` | PR events | Auto-assign reviewers |
| `codetour-watch.yml` | Push | Watch for CodeTour file changes |
| `new-issue-welcome.yml` | Issues | Welcome message on new issues |

---

## CI Workflow (`ci.yml`) — Main Branch

Runs on push to `main` (ignoring `sfdx-project.json` and `README.md` changes). Two sequential jobs:

### Job 1: `format-lint-lwc-tests`
Runs first. Gate for Job 2.

| Step | Command |
|------|---------|
| Install Volta (Node version manager) | `volta-cli/action@v4` |
| Restore npm cache | Key: `npm-${{ hashFiles('**/package-lock.json') }}` |
| Install npm deps (if no cache) | `HUSKY=0 npm ci` |
| Prettier check | `npm run prettier:verify` |
| ESLint | `npm run lint` |
| LWC Jest (with coverage) | `npm run test:unit:coverage` |
| Upload LWC coverage to Codecov | `codecov/codecov-action@v4`, flag: `LWC` |

### Job 2: `scratch-org-test`
Runs only if Job 1 passes, and only when `github.actor != 'dependabot[bot]'`.

| Step | Command |
|------|---------|
| Install Salesforce CLI | `npm install @salesforce/cli --location=global` |
| Auth Dev Hub | `sf org login sfdx-url -f ./DEVHUB_SFDX_URL.txt -a devhub -d` |
| Create scratch org (1 day) | `sf org create scratch -f config/project-scratch-def.json -a scratch-org -d -y 1` |
| Deploy source | `sf project deploy start` |
| Assign permission set | `sf org assign permset -n ebikes` |
| Import sample data | `sf data tree import -p ./data/sample-data-plan.json` |
| Wait 2 min for XP Cloud | `sleep 120s` |
| Publish XP Cloud site | `sf community publish -n E-Bikes` |
| Deploy guest profile | `sf project deploy start --metadata-dir=guest-profile-metadata -w 10` |
| Run Apex tests | `sf apex test run -c -r human -d ./tests/apex -w 20` |
| Upload Apex coverage | `codecov/codecov-action@v4`, flag: `Apex` |
| Delete scratch org | `sf org delete scratch -p -o scratch-org` (runs `if: always()`) |

---

## PR Workflow (`ci-pr.yml`)

Triggers on all PR events. Same two-job structure as `ci.yml`, plus:

- **Prerelease support**: If base branch starts with `prerelease/` or `inputs.prerelease=true`, scratch org is created with `--release=preview` flag.
- **Dependabot auto-merge**: When `github.actor == 'dependabot[bot]'` — auto-approves and rebase-merges PRs matching:
  - Patch updates on production dependencies
  - Minor or patch updates on dev dependencies

---

## Secrets Required

| Secret | Used by | Purpose |
|--------|---------|---------|
| `DEVHUB_SFDX_URL` | `ci.yml`, `ci-pr.yml` | Dev Hub SFDX auth URL for scratch org creation |
| `CODECOV_TOKEN` | `ci.yml`, `ci-pr.yml` | Upload coverage reports to Codecov.io |
| `GITHUB_TOKEN` | `ci-pr.yml` | Dependabot auto-merge (built-in, no setup needed) |

---

## Scratch Org Definition (`config/project-scratch-def.json`)

```json
{
    "orgName": "Ebikes",
    "edition": "Developer",
    "hasSampleData": false,
    "features": ["Communities", "Walkthroughs", "EnableSetPasswordInApi"],
    "settings": {
        "communitiesSettings": { "enableNetworksEnabled": true },
        "experienceBundleSettings": { "enableExperienceBundleMetadata": true },
        "lightningExperienceSettings": { "enableS1DesktopEnabled": true },
        "mobileSettings": { "enableS1EncryptedStoragePref2": false },
        "userEngagementSettings": { "enableOrchestrationInSandbox": true }
    }
}
```

**Key points:**
- Edition: `Developer` (not Enterprise or Partner Developer)
- `hasSampleData: false` — sample data is loaded explicitly via `sf data tree import`
- Requires `Communities` feature for the Experience Cloud (XP Cloud) E-Bikes site
- Scratch orgs are created with `-y 1` (1-day expiry) in CI

---

## Developer Org (Local)

Target org alias: `SalesforceTrainnigOrg` (set in `.sf/config.json`)

```json
{ "target-org": "SalesforceTrainnigOrg" }
```

This is a persistent sandbox/developer org used for local development — not a scratch org. The CI pipeline uses scratch orgs for isolation; local dev uses this org.

---

## npm Scripts (`package.json`)

Key scripts used in CI and local development:

| Script | What it runs |
|--------|-------------|
| `npm run prettier:verify` | Prettier format check (CI gate) |
| `npm run lint` | ESLint for LWC (CI gate) |
| `npm run test:unit:coverage` | Jest with coverage report |
| `npm run test:unit` | Jest without coverage |
| `npm run test:unit:watch` | Jest in watch mode (local dev) |

Node/npm version pinned via **Volta** — see `volta` field in `package.json`. CI installs Volta before running any npm commands.

---

## Utility Script (`scripts/generate-login-url.js`)

Generates a `.env` file with a scratch org login URL for integration testing tools (e.g., WebdriverIO).

```javascript
// sf org open -p /lightning -r --json
// Writes: SALESFORCE_LOGIN_URL=<url> to .env
```

Usage: `node scripts/generate-login-url.js` — requires an authenticated default org.

---

## Deployment Model

| What | How |
|------|-----|
| Source format | SFDX source format (`force-app/main/default/`) — not metadata format |
| Deploy command | `sf project deploy start` (deploys entire `force-app` package) |
| Guest profile | Deployed separately: `sf project deploy start --metadata-dir=guest-profile-metadata -w 10` |
| Permission set | `sf org assign permset -n ebikes` (name: `ebikes`) |
| Sample data | `sf data tree import -p ./data/sample-data-plan.json` |
| Apex test results | Written to `./tests/apex/` directory |

**No managed/unlocked package** — this is a source-only, unpackaged deployment.

---

## Runner

All jobs run on `trailheadapps-Ubuntu` — a self-hosted or organization-registered GitHub Actions runner (not the standard `ubuntu-latest`). This is a Trailhead Apps org-specific runner.

---

*Generated: 2026-06-24*
*Source: .github/workflows/, config/project-scratch-def.json, scripts/, package.json, .sf/config.json*
