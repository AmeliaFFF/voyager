# Voyager CI/CD Pipeline

Voyager is a MERN travel planning application. The [existing live application](https://voyagertravelplanner.vercel.app) uses Vercel and Render, while a [separate Google Cloud Run deployment](https://voyager-frontend-615864008809.australia-southeast1.run.app) uses the same source code and the production Docker images.

GitHub Actions automates testing, image publishing, deployment, and post-deployment API checks through [`.github/workflows/container-ci.yml`](../.github/workflows/container-ci.yml). See the [containerisation documentation](./containerisation.md) for the local development environment and Dockerfile architecture.

## Pipeline Architecture

```mermaid
flowchart TD
    Trigger["Push, pull request, manual run or daily schedule"] --> Tests["Test Container Images<br/>Build test images and run Vitest and Jest"]
    Tests -.->|Jest database connection| Mongo[("Temporary MongoDB 8.0")]
    Tests -.->|Always attempt upload| CIReports["GitHub Actions artifacts<br/>Test reports and workflow snapshot"]

    Tests --> Gate{"Tests passed and event is a push or manual run on main?"}
    Gate -->|No| Stop["Skip publishing and deployment"]
    Gate -->|Yes| Publish["Publish Production Images<br/>Docker Buildx and QEMU"]
    Gate -->|Yes| Auth["Verify GCP Authentication"]

    Publish -.->|Push images| GHCR["GitHub Container Registry"]
    Publish -.->|Push images| GAR["Google Artifact Registry"]
    Auth -.->|Check registry access| GAR

    Publish -->|Frontend and backend image digests| Deploy["Deploy to Cloud Run<br/>Frontend and backend"]
    Deploy --> Bruno["Verify Deployment with Bruno"]
    Bruno -.->|Always attempt upload| BrunoReports["GitHub Actions artifacts<br/>Bruno XML and HTML reports"]
```

Solid arrows show workflow execution and job dependencies. Dashed arrows show connections to services and artifacts.

The workflow runs in the following order:

1. Build the frontend and backend test images, run the automated tests, and export the test reports and a copy of the workflow file.
2. After successful tests for a push to `main` or a manual run on `main`, build and publish the production images to GitHub Container Registry (GHCR) and Google Artifact Registry. Google Cloud authentication is also verified in a separate job.
3. Deploy the published frontend and backend images to Cloud Run using their image digests.
4. Run Bruno smoke tests against the deployed backend and export the results.

The deployed application consists of three services:

- Nginx serves the compiled React application, which runs in the browser and sends HTTPS requests directly to the backend API.
- Express handles API requests and connects to MongoDB Atlas using Mongoose.
- MongoDB Atlas stores application data independently of the containers. CI uses a separate, temporary MongoDB service.

## GitHub Actions Workflow

### Triggers and Conditions

The workflow can be triggered automatically by a push, pull request, or daily schedule, or manually from the Actions tab in GitHub using `workflow_dispatch`.

```yaml
on:
  workflow_dispatch:
  push:
  pull_request:
  schedule:
    - cron: "30 9 * * *"
      timezone: "Australia/Sydney"
```

The workflow is configured to run daily at 9:30 am Sydney time, including daylight saving adjustments. GitHub runs scheduled workflows from the default branch. Scheduled runs may be delayed or dropped during periods of high demand on GitHub Actions (GitHub n.d.a).

Production images are only published and deployed when changes are pushed or merged into `main`, or when the workflow is manually triggered on `main`. The same condition applies to the GCP authentication verification job:

```yaml
if: >
  github.ref == 'refs/heads/main' &&
  (github.event_name == 'push' || github.event_name == 'workflow_dispatch')
```

The workflow behaves as follows for each trigger:

| Trigger                      | Container tests | Publishing, GCP authentication check and deployment | Bruno smoke tests     |
| ---------------------------- | --------------- | --------------------------------------------------- | --------------------- |
| Pull request                 | Runs            | Skipped                                             | Skipped               |
| Feature-branch push          | Runs            | Skipped                                             | Skipped               |
| Push to `main`               | Runs            | Runs after successful tests                         | Runs after deployment |
| Manual run on `main`         | Runs            | Runs after successful tests                         | Runs after deployment |
| Manual run on another branch | Runs            | Skipped                                             | Skipped               |
| Daily schedule               | Runs            | Skipped                                             | Skipped               |

This allows changes to be tested before merging, and the application to be tested daily even when no changes have been made, without updating the deployed services.

The scheduled execution was verified on 03/12/2026 ([Container CI run #48](https://github.com/AmeliaFFF/voyager/actions/runs/46934514093)). The container tests completed successfully, and the test reports and workflow snapshot were retained. All publishing and deployment-related jobs were skipped as expected.

![Successful scheduled workflow execution](./screenshots/github-actions-scheduled-run.png)

### Jobs and Dependencies

The workflow is divided into five jobs, each running on an Ubuntu GitHub-hosted runner.

| Job                         | Depends on         | Purpose                                                                                   |
| --------------------------- | ------------------ | ----------------------------------------------------------------------------------------- |
| `test_containers`           | None               | Build and test the frontend and backend images, and export the reports and workflow file. |
| `publish_images`            | `test_containers`  | Build and publish the production images to both registries.                               |
| `verify_gcp_authentication` | `test_containers`  | Authenticate to Google Cloud and confirm access to the Artifact Registry repository.      |
| `deploy_cloud_run`          | `publish_images`   | Deploy both production images to Cloud Run.                                               |
| `verify_deployment`         | `deploy_cloud_run` | Run Bruno smoke tests against the deployed API.                                           |

GitHub Actions uses `needs` to define job dependencies (GitHub n.d.b). Failed tests prevent publishing and deployment, while failed publishing prevents deployment.

The GCP authentication verification job checks registry access using `gcloud artifacts repositories describe`. It does not block deployment, as the publishing and deployment jobs authenticate separately.

## Automated Testing

### Container Tests

Both Docker `test` targets inherit the development stage, which installs dependencies from the package lockfiles using `npm ci`.

| Test suite                                  | Coverage                                                                             | Report                             |
| ------------------------------------------- | ------------------------------------------------------------------------------------ | ---------------------------------- |
| Vitest and React Testing Library (73 tests) | Components, forms, validation, authentication flows, routing, and utility functions. | `frontend-results.xml` (JUnit XML) |
| Jest and Supertest (39 tests)               | Authentication, trips, itinerary items, and admin API routes.                        | `backend-results.json` (Jest JSON) |

The backend test container connects to a temporary `mongo:8.0` service with a health check through the host network. It receives:

- `NODE_ENV=test`
- `DATABASE_URL=mongodb://127.0.0.1:27017/voyager_test`
- `JWT_SECRET_KEY`

This isolates test data from the deployed Atlas database.

### Test Reports

Rather than using `docker run --rm`, the workflow uses `docker create`, `docker start`, and `docker wait` to run the tests and capture their exit status. It displays results with `docker logs` and uses `docker cp` to export reports from the stopped containers before removing them, including when tests fail. `test -s` checks that each report exists and is not empty, and returning the original exit status ensures failed tests fail the job.

Test reports are uploaded using `actions/upload-artifact` and retained for 90 days. The upload step uses `if: always()` so that available reports are retained even if tests fail.

Reports can be downloaded from the workflow run as `voyager-ci-tests-<run-id>-<attempt>`. Including the run ID and attempt number distinguishes reports from different runs and reruns.

![Frontend Vitest results](./screenshots/frontend-test-results.png)

![Backend Jest results](./screenshots/backend-test-results.png)

### Post-Deployment API Tests

The `verify_deployment` job runs the [Bruno smoke tests](../bruno/smoke/) using Bruno CLI 4.3.0. It overrides the local `baseUrl` with `vars.VITE_API_BASE_URL`, allowing the same requests to be used locally and after deployment.

| Request                                  | Expected response                                                   |
| ---------------------------------------- | ------------------------------------------------------------------- |
| `GET /`                                  | HTTP 200 and the Voyager API welcome message.                       |
| `GET /auth/me` without a token           | HTTP 401 and an error identifying the missing authorisation header. |
| `POST /auth/register` with an empty body | HTTP 400 and an error identifying the required registration fields. |

Each request checks the status code and response message (six checks in total), without requiring test accounts or creating records.

Bruno produces JUnit XML and HTML reports. Failed checks fail the verification job, but the workflow uploads available reports as `bruno-post-deploy-<run-id>-<attempt>` for 90 days.

![Bruno smoke test results](./screenshots/bruno-smoke-results.png)

## Production Image Publishing

After successful tests, Docker Buildx builds the `production` targets from both Dockerfiles. The backend runs Express using Node.js 24.22.1 and production dependencies only, while the frontend serves the Vite build using Nginx. See the [production container architecture](./containerisation.md#production-architecture) for the build stages.

Buildx and QEMU publish images for `linux/amd64` and `linux/arm64`. Cloud Run uses AMD64, while ARM64 support is retained for other environments.

The same build steps publish the frontend and backend images to both registries. The following tags are applied to each image:

| Registry                                                                                    | Tags                                               | Purpose                                                                      |
| ------------------------------------------------------------------------------------------- | -------------------------------------------------- | ---------------------------------------------------------------------------- |
| GHCR (`ghcr.io/ameliafff`)                                                                  | `latest`, `v1.0.0-prod`, `v1.0.0-prod-<short-sha>` | Retains the existing GitHub packages, with version and revision information. |
| Artifact Registry (`australia-southeast1-docker.pkg.dev/voyager-assessment/voyager-images`) | `latest`, `sha-<full-sha>`                         | Stores images for deployment to Cloud Run.                                   |

Both registries contain `voyager-frontend` and `voyager-backend`. OCI labels record the source repository, full commit SHA, and application version.

Unlike a tag, an image digest identifies specific image content. The publishing job exports the frontend and backend digests as job outputs:

```yaml
outputs:
  backend_digest: ${{ steps.backend_image.outputs.digest }}
  frontend_digest: ${{ steps.frontend_image.outputs.digest }}
```

The deployment job uses these outputs rather than rebuilding images or resolving `latest`. For example:

```yaml
image: australia-southeast1-docker.pkg.dev/voyager-assessment/voyager-images/voyager-backend@${{ needs.publish_images.outputs.backend_digest }}
```

This deploys the exact images published by the workflow run.

![Frontend images in Google Artifact Registry](./screenshots/artifact-registry-frontend.png)

![Backend images in Google Artifact Registry](./screenshots/artifact-registry-backend.png)

## Google Cloud Deployment

```mermaid
flowchart TD
    Repo["Voyager GitHub repository"] -->|Workflow triggers| Actions["GitHub Actions"]
    Actions -->|GitHub OIDC token| WIF

    subgraph GCP["Google Cloud project: voyager-assessment"]
        WIF["Workload Identity Federation"] -->|Short-lived credentials| Deployer["voyager-github-deployer<br/>Service account"]
        Deployer -->|Authorises image publishing| GAR["Artifact Registry<br/>voyager-images"]

        subgraph CloudRun["Cloud Run - australia-southeast1"]
            Frontend["voyager-frontend<br/>Nginx / React - port 80"]
            Backend["voyager-backend<br/>Node.js / Express - port 3000"]
        end

        Deployer -->|Deploy and assign runtime identity| Frontend
        Deployer -->|Deploy and assign runtime identity| Backend
        GAR -->|Frontend image by digest| Frontend
        GAR -->|Backend image by digest| Backend

        Frontend -.->|Runs as| FrontendSA["voyager-frontend-runtime"]
        Backend -.->|Runs as| BackendSA["voyager-backend-runtime"]
        BackendSA -->|Access database and JWT secrets| Secrets["Secret Manager"]
    end

    Browser["User browser"] -->|HTTPS: load React application| Frontend
    Browser -->|HTTPS: API requests| Backend
    Backend -->|MongoDB connection via Mongoose| Atlas[("MongoDB Atlas")]
```

The Cloud Run deployment uses the `voyager-assessment` Google Cloud project in Sydney (`australia-southeast1`). The `deploy_cloud_run` job uses `google-github-actions/deploy-cloudrun` to deploy the frontend first, followed by the backend.

| Service            | Container port | URL                                                                              |
| ------------------ | -------------- | -------------------------------------------------------------------------------- |
| `voyager-frontend` | 80             | [Frontend](https://voyager-frontend-615864008809.australia-southeast1.run.app)   |
| `voyager-backend`  | 3000           | [Backend API](https://voyager-backend-615864008809.australia-southeast1.run.app) |

Both services scale between zero and one instance to limit resource usage. Scaling to zero may delay the first request while an instance starts.

### Environment Configuration

The deployment uses the following configuration.

| Environment variable | Source                                           | Purpose                                                          |
| -------------------- | ------------------------------------------------ | ---------------------------------------------------------------- |
| `VITE_API_BASE_URL`  | GitHub repository variable                       | Backend URL used by the React application and Bruno smoke tests. |
| `FRONTEND_URL`       | GitHub repository variable                       | Frontend origin allowed by the backend CORS configuration.       |
| `NODE_ENV`           | Workflow                                         | Sets the backend runtime to `production`.                        |
| `DATABASE_URL`       | Secret Manager (`voyager-database-url:latest`)   | MongoDB Atlas connection string.                                 |
| `JWT_SECRET_KEY`     | Secret Manager (`voyager-jwt-secret-key:latest`) | Signs and verifies authentication tokens.                        |

Vite embeds `VITE_API_BASE_URL` in the compiled JavaScript, so changing it requires a new frontend image. The backend reads its variables at runtime and connects to MongoDB before starting Express.

The Atlas database user and network access settings must allow the backend to connect. The frontend does not access Atlas directly.

### Authentication and Security

GitHub Actions uses `GITHUB_TOKEN` to authenticate to GHCR with `packages: write` permission. Google Cloud authentication uses OpenID Connect (OIDC) and Workload Identity Federation instead of storing a permanent Google Cloud service account key in GitHub.

The workflow defaults to `contents: read`. Only jobs that authenticate to Google Cloud request `id-token: write`. The configured identity provider allows the Voyager repository on `main` to obtain short-lived credentials for `voyager-github-deployer`, which publishes to Artifact Registry, deploys to Cloud Run, and acts as the nominated runtime service accounts during deployment.

The frontend and backend use separate runtime accounts (`voyager-frontend-runtime` and `voyager-backend-runtime`). Only the backend requires access to the database and JWT secrets. Separating deployment and runtime accounts avoids giving the application deployment permissions.

Public configuration uses GitHub variables, the CI JWT uses a GitHub secret, and deployed credentials use Secret Manager (Google Cloud 2026a). Secret values are not included in source code or images.

## Workflow Optimisation

The workflow reduces repeated configuration using `APP_VERSION`, `REGISTRY`, and `GAR_REGISTRY` as job-level environment variables. The `image_meta` step generates the lower-case repository owner and short Git SHA once for both image builds.

Dockerfile stages reuse development dependencies for testing and support dependency-layer caching where available. Bruno reuses requests across environments through `baseUrl`. The production image digests are also reused between jobs, avoiding a second build during deployment.

### Workflow Snapshot

The `test_containers` job exports a copy of `container-ci.yml` as a downloadable artifact. This allows the workflow configuration associated with a run to be reviewed alongside the test results, even after the workflow file has been updated in the repository.

The file is copied to a temporary directory on the runner and uploaded using `actions/upload-artifact@v7`:

```yaml
- name: Prepare workflow snapshot
  if: always()
  run: |
    mkdir -p workflow-snapshot
    cp .github/workflows/container-ci.yml workflow-snapshot/

- name: Upload workflow snapshot
  if: always()
  uses: actions/upload-artifact@v7
  with:
    name: voyager-workflow-${{ github.run_id }}-${{ github.run_attempt }}
    path: workflow-snapshot/
    if-no-files-found: error
    retention-days: 90
```

Both steps use `if: always()` so the workflow attempts to export the file even if the tests fail. The artifact name includes the run ID and attempt number, and the file is retained for 90 days, consistent with the test reports. The snapshot contains the source YAML, including references to GitHub secrets rather than their values.

The file is stored in GitHub Actions, not committed back into the repository or uploaded to a container registry. To download it, open the relevant run under **Actions > Container CI** and select `voyager-workflow-<run-id>-<attempt>` from the Artifacts section of the run summary.

## Deployment Verification and Troubleshooting

Pull request runs and merges to `main` were used to verify the workflow. On 02/12/2026, merging [pull request #55](https://github.com/AmeliaFFF/voyager/pull/55) triggered [Container CI run #47](https://github.com/AmeliaFFF/voyager/actions/runs/46869039206) for commit `f808444` on `main`. All five jobs completed successfully in 9 minutes and 33 seconds.

![Successful Container CI workflow on main, showing all five jobs and their dependencies](./screenshots/github-actions-main-pipeline.png)

The same run produced five downloadable artifacts:

- `voyager-ci-tests-46869039206-1`: frontend and backend test reports.
- `voyager-workflow-46869039206-1`: the exported workflow file.
- `bruno-post-deploy-46869039206-1`: post-deployment API test reports.
- Two `.dockerbuild` archives generated by Docker Buildx, containing the frontend and backend production build records.

![GitHub Actions artifacts for run 47, including test reports, workflow snapshot and Docker build records](./screenshots/github-actions-artifacts.png)

Manual checks following earlier deployments also confirmed that login and access to existing trips worked.

### CORS Configuration

The first automated deployment completed successfully, but login from the frontend failed. The backend's `FRONTEND_URL` was initially populated using the URL returned by the Cloud Run deployment action (`*.a.run.app`), while the frontend was being accessed through its regional URL (`*.australia-southeast1.run.app`). Both URLs reached the same service, but were different origins for CORS purposes.

Inspecting the backend variables with `gcloud run services describe` identified the mismatch. Setting `FRONTEND_URL` to the browser origin fixed login. The workflow now uses `${{ vars.FRONTEND_URL }}` to retain the correct origin.

Bruno tests API responses directly and does not enforce browser CORS restrictions, which is why manual frontend checks are also useful after deployment.

### Deployment Revisions and Rollback

Cloud Run preserves previous revisions, allowing traffic to be redirected without rebuilding an image (Google Cloud 2026b).

On 01/12/2026, the frontend service had six revisions. To verify that an earlier revision could be restored, 100% of frontend traffic was redirected from `voyager-frontend-00006-qfl` to `voyager-frontend-00005-f8h`:

```bash
gcloud run services update-traffic voyager-frontend \
  --to-revisions=voyager-frontend-00005-f8h=100 \
  --region=australia-southeast1 \
  --project=voyager-assessment
```

The application loaded successfully, login worked, and existing trips were accessible. The rollback only changed the frontend revision receiving traffic and did not change the backend or database.

![Previous frontend revision receiving 100% of traffic](./screenshots/cloud-run-frontend-rollback.png)

Traffic was then restored to the latest revision:

```bash
gcloud run services update-traffic voyager-frontend \
  --to-latest \
  --region=australia-southeast1 \
  --project=voyager-assessment
```

Cloud Run reported 100% traffic on `voyager-frontend-00006-qfl`, and the application continued working.

![Latest frontend revision receiving 100% of traffic](./screenshots/cloud-run-frontend-restored.png)

Bruno failures do not automatically roll back deployments. Review the reports and Cloud Run logs before restoring a revision, and check compatibility with the current backend, database and credentials.

## Technology Selection

The following technologies were selected to extend the existing Voyager development and containerisation setup.

| Technology                       | Alternatives                                                          | Reason for selection                                                                                                                                                                                                                      |
| -------------------------------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GitHub Actions                   | Jenkins, GitLab CI                                                    | Integrates directly with the GitHub repository, including events, job dependencies, permissions and artifacts. Unlike a self-hosted Jenkins installation, it does not require maintaining a separate CI server.                           |
| Docker, Buildx and QEMU          | Installing dependencies on the runner or a VM; single-platform builds | Provides consistent container environments and separate test and production targets. Multi-platform images support both AMD64 and ARM64, although emulation adds build time.                                                              |
| Vitest and React Testing Library | Jest, manual frontend testing                                         | Reuses the existing React test suite and Vite configuration to test frontend behaviour without requiring manual browser checks for every change.                                                                                          |
| Jest and Supertest               | Vitest, manual API requests                                           | Reuses the existing backend tests and allows Express routes to be tested against a temporary database.                                                                                                                                    |
| Bruno CLI                        | Postman/Newman, `curl` scripts                                        | Reuses the repository's existing API collection and provides automated checks and reports without maintaining a separate collection or reporting script.                                                                                  |
| GHCR and Artifact Registry       | Docker Hub, GHCR alone                                                | Retains the existing GitHub packages and provides a registry within Google Cloud for Cloud Run. Publishing to both adds storage and publishing overhead but does not require separate production builds.                                  |
| Cloud Run                        | Compute Engine, GKE, Vercel and Render                                | Runs the existing Docker images without managing a VM or Kubernetes cluster. Supports separate services, automatic scaling, preserved revisions and traffic management. The existing Vercel and Render deployment can remain independent. |
| MongoDB Atlas                    | Self-hosted MongoDB, relational databases                             | Retains Voyager's existing MongoDB and Mongoose data model and managed database, rather than introducing database infrastructure or rewriting the application.                                                                            |
| Workload Identity Federation     | Permanent service account keys                                        | Provides short-lived Google Cloud credentials and avoids maintaining a long-lived key in GitHub.                                                                                                                                          |
| Secret Manager                   | GitHub secrets passed directly to the deployment                      | Keeps runtime credentials in Google Cloud and allows access to be controlled through the backend runtime service account.                                                                                                                 |
| GitHub Actions artifacts         | Job logs only, separate report storage                                | Retains structured test reports and a copy of the workflow file alongside each run, including available reports from failed runs, without requiring a separate storage service.                                                           |

## Limitations and Future Improvements

GitHub Actions test reports and workflow snapshots expire after their retention period. The cloud resources were configured separately from the repository rather than through infrastructure as code. Future improvements include more restrictive Atlas network access, browser-based end-to-end testing, deployment concurrency controls, automated rollback, and infrastructure as code.

## References

- GitHub (n.d.a), [Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows), viewed 1 December 2026.
- GitHub (n.d.b), [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), viewed 1 December 2026.
- Google Cloud (2026a), [Configure secrets for services](https://docs.cloud.google.com/run/docs/configuring/services/secrets), viewed 30 November 2026.
- Google Cloud (2026b), [Rollbacks, gradual rollouts, and traffic migration](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration), viewed 30 November 2026.
