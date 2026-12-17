# sealos-run-content

Builds and deploys the `sealos.run` production image from the private `labring/sealos.run` repository's `v1` branch.

## Release flow

`.github/workflows/build.yml` runs on:

- every push to this repository's `main` branch;
- every 15 minutes to reconcile new CI-green `v1` commits;
- manual dispatch.

Each run pins the website commit SHA, verifies that the latest completed `CI` run for that SHA succeeded, builds `ghcr.io/labring/sealos.run:site-<7-char-sha>`, and invokes the website repository's `scripts/deploy-production.mjs`. The deployment script backs up the current Deployment spec, changes only the image and rollout annotations, replaces the Deployment, polls rollout status, and verifies production HTTP routes. It does not retry or roll back automatically.

Enable this workflow only after `scripts/deploy-production.mjs` exists on the website `v1` branch. Manual dispatch forces a rollout; push and schedule runs skip when the requested revision is already deployed.

## Required `ci` environment configuration

The content repository's `GITHUB_TOKEN` must have write access to the GHCR package. The existing build workflow already satisfies this prerequisite.

Secrets:

- `SITE_REPO_TOKEN` — read access to `labring/sealos.run`, including Actions run status.
- `SITE_KUBECONFIG` — minimal single-context kubeconfig for a dedicated ServiceAccount scoped to the production Deployment only.

Variables:

- `SITE_REPO_URL` — `https://github.com/labring/sealos.run.git`.
- `NEXT_PUBLIC_RYBBIT_HOST`.
- `NEXT_PUBLIC_RYBBIT_SITE_ID`.

Do not upload Deployment specs or other cluster-derived data as workflow artifacts: this repository is public. The website deployment script keeps its backup only in the job runner's temporary directory and removes it before the job ends.
