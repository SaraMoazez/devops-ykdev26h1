# Runbook

Waypoint is a link shortener (Node.js on Express). It runs in Azure in the resource group `SaraMoazezGharebagh`, in two ways:

- **App Service:** `app-waypoint-saramoazezgharebagh`, at https://app-waypoint-saramoazezgharebagh.azurewebsites.net
- **Container App:** `ca-waypoint-saramoazezgharebagh` (the Azure resources have since been deleted, so the application is no longer running).

## Deploy

- **Container App:** Push to `main`. The workflow `deploy-container-app-pipeline.yml` builds and tests the code, pushes the image to the container registry tagged with the short commit, and deploys `infra/main-container-apps.bicep`. Pushes that only change `docs/` or `*.md` files don't deploy.
- **App Service:** Run `infra-deploy-pipeline.yml` by hand under Actions (Run workflow). It deploys `infra/main.bicep` and then runs `scripts/deploy-app-service.sh`.

To see that it worked: the run is green under Actions. Its smoke test (`scripts/health-check.sh`) gets HTTP 200 from `/health`, and the answer contains the commit that was deployed.

## Roll back

On the Container App, redirect traffic to the previous working revision. You don't need to deploy the app again. The app runs in `Multiple` revision mode, so the earlier revisions are kept. Send 100% of traffic to the previous revision and 0% to the broken one.

To see that it worked: call `/health` several times. Every answer shows the previous version.

## Logs

- **Application logs:** In the Azure Portal, open the resource group `SaraMoazezGharebagh`, then the Container App `ca-waypoint-saramoazezgharebagh`, then Monitoring > Log stream.
- **Deployment logs:** Open Actions in the GitHub repository and select the pipeline run.

## Last tested

2026-12-10: deployed with the steps above, and it worked (App Service, run `48478507763`, commit `052e5cd`).

## Evidence

Date not recorded: Rolled back the application by routing 100% of traffic to the previous working revision (`--0000002`, version `1.0.0`) and 0% to the newer revision (`--0000003`, version `1.1.0`).

Verified the rollback by sending 20 requests to `/health`. All 20 responses returned version `1.0.0`, confirming that traffic was successfully routed to the previous revision.
