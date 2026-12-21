# AGENTS.md — twenty-one

Static blackjack card-counting trainer (vanilla HTML/CSS/JS) hosted as an Azure Static Web App. No backend, no database, no auth. This is the execution brief for the GitHub Copilot coding agent and other [agents.md](https://agents.md)-convention agents.

> Humans in VS Code: see `.github/copilot-instructions.md` for orientation.

Follow the shared [delivery workflow](https://github.com/frasermolyneux/.github/blob/main/docs/delivery-workflow.md).

## Layout

- `src/` — the site: `index.html`, `styles.css`, `script.js` (game logic), `sw.js` (service worker cache), `staticwebapp.config.json` (SPA routing + MIME types)
- `terraform/` — Azure Static Web App + Cloudflare custom-domain CNAME, per-env `backends/` and `tfvars/`
- `docs/development-workflows.md` — CI/CD branch strategy and trigger reference (don't duplicate it here)

## Commands (evidenced only)

```pwsh
# Local preview (optional, not required to edit static files)
cd src
npm install          # only needed for npm start / npm run deploy
npm run dev          # python -m http.server 8080
npm start            # npx serve .

# Terraform validation
terraform -chdir=terraform fmt -check -recursive
terraform -chdir=terraform init -lockfile=readonly -backend-config=backends/dev.backend.hcl
terraform -chdir=terraform validate
terraform -chdir=terraform plan -var-file=tfvars/dev.tfvars
```

`npm run build` is a no-op placeholder (`echo`) kept for CI shape only — there is no lint or test script in `src/package.json`. Don't claim a build/test gate that doesn't exist, and don't add a build toolchain, linter, or test framework without evidence it's needed.

## Maintenance rules

- Keep the [PR Verify event matrix](docs/development-workflows.md#pr-verify-event-matrix) current. Label additions belong in PR Controls; only direct PR Verify source runs may report the required `build-and-test` name, so don't give feature-push or control jobs that name. Only a real source `build-and-test` counts as validation. Don't rebuild for a plan label, reuse a different merge's evidence, cancel stateful jobs to refresh a check, or toggle live labels to test routing. Keep the Production plan's verification-receipt and current-request checks; retry a label-requested plan with **Re-run all jobs**, never a partial re-run.
- Development is ephemeral: check the scheduled or manual teardown history before interpreting absence as drift. Don't apply to restore it as a validation step.
- Bump `CACHE_NAME` in `src/sw.js` whenever cached assets (`index.html`, `styles.css`, `script.js`, the Google Fonts URL) change, so the service worker doesn't serve stale content.
- Keep `src/staticwebapp.config.json` `mimeTypes` aligned with any new served file extensions.
- `terraform/static_web_app.tf` owns the `azurerm_static_web_app`, its Cloudflare CNAME record, and custom domain binding. The resource group is resolved via a data source; the Cloudflare zone ID is configured per environment. This repo does not consume `platform-hosting`/`platform-monitoring` remote state.
- Commit each root's `.terraform-version` and `.terraform.lock.hcl`. Select the exact root CLI pin before invoking Terraform; normal initialization uses `-lockfile=readonly`. Regenerate provider selections only in a reviewed dependency-update PR; never commit state, plans, or `.terraform/`. `package-lock.json` remains ignored under the existing application policy.

## Do not

- Don't modify `.github/workflows/`, `.github/dependabot.yml`, release/deploy config, or repository settings unless that is the explicit task.
- Don't touch Terraform provider/version pins or resource naming/tagging conventions.
- Don't introduce client secrets, connection strings, or hard-coded subscription IDs/GUIDs — auth is OIDC + managed identity only.


CI-only main pushes are excluded by deployment push-path filters before workflow concurrency; they do not enqueue or displace cloud/backend deployments. Automatic deployment requires a change to the workload inputs already declared by the deployment filters; scheduled maintenance and explicit workflow dispatch retain their existing behavior. A deployment-workflow-only change requires explicit dispatch to exercise cloud operations.
