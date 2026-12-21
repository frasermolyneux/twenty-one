# Development Workflows

Target: Engineers working on twenty-one (Azure Static Web App). Covers branch strategy, CI/CD triggers, and typical development flows.

## Branch Strategy & Triggers

### Feature Development feature/*, bugfix/*, hotfix/*
- **build-and-test.yml**: On feature/bugfix/hotfix pushes, `feature-build-and-test` packages the site for `src/**` changes and `terraform-plan-dev` plans Development for `terraform/**` changes. Neither reports the required PR check.

### PR Verify event matrix

Two workflows keep label activity out of the check suite GitHub evaluates for merge:

- `pr-verify.yml` (**PR Verify**) runs on **source events** (`opened`, `synchronize`, `reopened`, `ready_for_review`) using the PR's current labels. Only its direct, non-draft runs report the required `build-and-test` check.
- `pr-controls.yml` (**PR Controls**) runs only when a label is added. Only that label can request work. It calls PR Verify, so called checks appear with its job prefix, such as `deploy-dev / build-and-test`.

| Event | Workflow | Build or verification | Development | Production |
| --- | --- | --- | --- | --- |
| Draft PR, any event | Either | None | None | None |
| Source, neither control | PR Verify | `build-and-test` | Plan | None |
| Source, `run-prd-plan` | PR Verify | `build-and-test` | Plan | Plan |
| Source, `deploy-dev` | PR Verify | `build-and-test` | Plan, apply and deploy | None |
| Source, both controls | PR Verify | `build-and-test` | Plan, apply and deploy | Plan |
| Add `deploy-dev`, even with `run-prd-plan` present | PR Controls | `deploy-dev / build-and-test` | Plan, apply and deploy | None |
| Add `run-prd-plan`, even with `deploy-dev` present | PR Controls | `verify-pr-validation` only | None | Plan only if verified |
| Add any other label | PR Controls | None | None | None |
| Remove a label | None | None | None | None |

Dependabot-authored PRs cannot apply or deploy. With `deploy-dev` present they skip Development, and adding that label does not start a control build. The other source and Production rules still apply.

The required `build-and-test` installs dependencies, runs the no-op `npm run build` and uploads `static-site`; it does not run application tests. Development deployments consume the artifact from the same run. A control build or skipped check is not validation.

Wait for the latest non-draft PR Verify source build to succeed on the **exact tested merge** before adding `run-prd-plan`. The verifier job has only `actions: read`, with no checkout or cloud access. It checks only the latest source run attempt for the PR head and its exact `build-and-test` job; control and called runs never count. It waits up to 15 minutes for a missing or in-flight source run, then fails closed. Stale, incomplete or unsuccessful evidence blocks the plan. If the label was added too early, remove and re-add it after validation succeeds; don't rebuild unchanged inputs solely for the label. A new source event with the label still present uses its own successful build. The requested plan keeps its normal Terraform PR comment.

Once a Production plan job holds the Production slot, it checks two things before running Terraform:

- **Verification receipt (label requests only):** the verifier records the PR Controls attempt that verified the source build. A partial re-run (**Re-run failed jobs** or one job) keeps that earlier output, so a plan in a later attempt fails before Terraform. To retry a label-requested plan, use **Re-run all jobs** on the PR Controls run, so the source build is verified again in the same attempt.
- **Current request (label and source plans):** using the job's existing PR access, it reads the PR when the job reaches this step. The PR must then be open, not a draft, labelled `run-prd-plan`, and at the same head and tested merge. A closed or draft PR, an absent label, a new push, a moved test merge or an unreadable PR fails the job without planning. Removing the label starts no work and doesn't cancel queued plans; one still waiting for the Production slot proceeds if the label has been re-added by the time it reaches the check. Push, reopen or re-add the label to request a current plan.

The called jobs check the original `pull_request` event, the calling workflow and eligibility again. They keep their existing environments, OIDC identity and permission ceiling. Each call passes only `CLOUDFLARE_API_KEY` by name, because an environment secret is otherwise empty in a called workflow. PR Verify requires that secret, and nothing is inherited. The verifier receives no secrets.

Only superseded builds are cancelled, separately for source and `deploy-dev`. Label traffic cannot replace pending source validation. Terraform and deployment jobs keep their shared Development and Production locks and use `queue: max`, so they wait rather than cancel active work or replace pending work (up to 100 pending per group).

### Main Branch on merge
- **deploy-prd.yml**: Only pushes to `main` touching `src/**` or `terraform/**` enter deployment concurrency. CI-only and documentation-only merges don't deploy. Change detection and Development state determine which build, Terraform and site deployment steps run before Production.

### Scheduled & On-Demand
- **codequality.yml**: Monday 07:45 UTC, non-draft source events targeting `main` and pushes to `main`
  - SonarCloud (JavaScript) + CodeQL (JavaScript/TypeScript)
- **deploy-prd.yml**: Friday 07:00 UTC maintenance skips Development; manual dispatch also supports Development.
- **deploy-dev.yml**: Manual dispatch
  - Build → Dev plan/apply → Deploy Dev
- **destroy-development.yml**: Daily at 23:50 UTC or manual dispatch. Development is ephemeral; check the actual run and any later deployments before diagnosing missing resources.
- **destroy-environment.yml**: Manual dispatch only, targeting `dev` or `prd`.

## Standard Developer Flow

### Local Development
```bash
# Standard validation sequence
cd src
npm install
npm run build
```

For changes to the game, also exercise the site in a browser. Before merging, check the current source validation, required checks and review using the [delivery workflow](https://github.com/frasermolyneux/.github/blob/main/docs/delivery-workflow.md). Copilot branches follow the same rules.

## Pipeline Building Blocks

- **Terraform**: `terraform-plan`, `terraform-plan-and-apply`, `terraform-destroy` composites from `frasermolyneux/actions`
- **Deployment**: `Azure/static-web-apps-deploy@v1` with API key pulled via `az staticwebapp secrets list`
- **Quality**: SonarCloud + CodeQL (JavaScript/TypeScript)

## Environment Variables

OIDC authentication uses GitHub environment variables (not secrets):
- `AZURE_CLIENT_ID`: Service principal app ID
- `AZURE_TENANT_ID`: Azure AD tenant
- `AZURE_SUBSCRIPTION_ID`: Target subscription

Defined in **Development** and **Production** environments within GitHub repository settings.

Cloudflare DNS access uses the `CLOUDFLARE_API_KEY` GitHub Actions environment secret in both environments. Dependabot PRs use a separate read-only `CLOUDFLARE_API_KEY` Dependabot secret scoped to the `molyneux.me` zone for their dev plan.
