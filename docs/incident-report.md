# Incident report

## Timeline

- **21:42, 8 Dec:** Pushed commit `50a40d2`. The deployment pipeline started but failed during the Azure infrastructure deployment. Bicep reported that the environment variable `ALERT_EMAIL` did not exist.
- **21:48:** Pushed `adef96c`, adding `ALERT_EMAIL: ${{ secrets.ALERT_EMAIL }}` to the deployment job's environment variables.
- **21:49–21:50:** The next pipeline run, `48043521856`, failed again. This time `ALERT_EMAIL` was defined but empty, so Azure rejected the `alertEmail` parameter because its value was shorter than the required minimum length.
- **21:57:** Pushed `d1d2541`, adding a `Verify Alert Email` step to check that the variable was not empty before attempting deployment.
- **Later on 8 Dec:** Created the missing GitHub Actions secret using `gh secret set ALERT_EMAIL`.
- **22:15:** A subsequent pipeline run, `48047295798`, completed successfully. The deployment succeeded and the smoke test received HTTP 200 on its first attempt.

The deployment pipeline was affected. The new deployment could not complete while the secret was missing.

## Cause

The deployment required an alert email address for the Azure Monitor Action Group. The Bicep parameter file read this value from the `ALERT_EMAIL` environment variable:

`param alertEmail = readEnvironmentVariable('ALERT_EMAIL')`

The root cause was that the `ALERT_EMAIL` GitHub Actions secret had not been configured. The workflow initially did not pass this value to the deployment job. After adding the environment variable mapping, the corresponding GitHub Actions secret was still missing, so GitHub passed an empty value to the deployment.

The first failure showed:

`BCP427: Environment variable "ALERT_EMAIL" does not exist and there's no default value set.`

The second failure showed that the `alertEmail` parameter did not meet the minimum required length of 3 characters.

The pipeline initially had no validation to catch the missing or empty secret before starting the Azure deployment step.

## What I am doing about it

- **Pass the alert email secret to the deployment job.** Added `ALERT_EMAIL: ${{ secrets.ALERT_EMAIL }}` to the workflow. Done, commit `adef96c`.
- **Validate the email configuration before deployment.** Added a `Verify Alert Email` step that stops the pipeline with a clear error if the value is empty. Done, commit `d1d2541`.
- **Configure the missing GitHub Actions secret.** Created the `ALERT_EMAIL` secret in the repository using GitHub CLI. Done.
- **Verify the complete deployment.** Ran the pipeline again and confirmed that the deployment and smoke test succeeded. Done, run `48047295798`.
- **Document required deployment secrets.** I will document the required GitHub Actions secrets so that future setup or configuration changes do not miss them. Planned.

## AI support

I shared the GitHub Actions workflow, Bicep parameter file and pipeline logs with AI. It suggested adding a validation step before deployment which was useful and I implemented it in the workflow.

The AI did not make the changes or configure the secret for me. I ran the commands, updated the workflow, configured the secret and verified the successful deployment myself.