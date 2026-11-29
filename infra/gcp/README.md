# Retired GCP deployment

The Brim GCP test deployment was shut down on November 29, 2026 at the owner's request to stop hosting costs.

Project `brim-app-20261124` (number `904154865340`) is marked for deletion. Billing was explicitly disconnected, the GitHub workload identity pool was disabled, and the project-specific budget was deleted. Google Cloud completes permanent deletion after its recovery period. The former Cloud Run site and dashboard URLs are retired.

## Repository state

- `.github/workflows/ci.yml` retains secret scanning, formatting, TypeScript/unit checks, production builds, native contract tests, and local integration tests.
- Automatic GCP deployment has been removed. Pushes and manual CI runs do not publish cloud services.
- The retired project's `deploy.env` file has been removed.
- The Dockerfile targets, static-site Nginx configuration, generic manual Cloud Build configuration, and HTTP smoke-check script remain reusable source code. They do not create or run cloud resources on their own.

## Run Brim locally

Use Node 24 and Docker, then run `npm ci` and `npm run dev` from the repository root. See the root README for the local dashboard, docs, and fake-funds payment workflow.

There is no active hosted Brim deployment configured by this repository. Any future cloud hosting requires a new setup; the former project and its URLs must not be used as deployment defaults.
