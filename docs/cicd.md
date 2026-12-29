# Voyager CI and Container Image Publishing

Voyager uses GitHub Actions to automate container testing and production image publishing through [`.github/workflows/container-ci.yml`](../.github/workflows/container-ci.yml).

The existing live application uses Vercel and Render, independently of the container image publishing workflow.

See the [containerisation documentation](./containerisation.md) for the local development environment and Dockerfile architecture.

## Pipeline Architecture

![Voyager CI and container registry architecture](./cicd-architecture.jpg)

The diagram illustrates the container testing and production image publishing workflow. Test report exports and workflow snapshots are described in the following sections.

The workflow is divided into two jobs:

| Job               | Depends on        | Purpose                                                                                        |
| ----------------- | ----------------- | ---------------------------------------------------------------------------------------------- |
| `test_containers` | None              | Build and test the frontend and backend images, and export the test reports and workflow file. |
| `publish_images`  | `test_containers` | Build and publish the frontend and backend production images to GHCR.                          |

The publishing job depends on the successful completion of the test job, preventing failed builds from updating the published production images.

## Workflow Triggers and Conditions

The workflow can be triggered by a push, pull request, or manual execution from the Actions tab in GitHub.

```yaml
on:
  workflow_dispatch:
  push:
  pull_request:
```

Production image publishing is restricted to pushes to `main` and manually triggered runs on `main` using the following condition:

```yaml
if: >
  github.ref == 'refs/heads/main' &&
  (github.event_name == 'push' || github.event_name == 'workflow_dispatch')
```

| Trigger                      | Container tests | Production image publishing |
| ---------------------------- | --------------- | --------------------------- |
| Pull request                 | Runs            | Skipped                     |
| Feature-branch push          | Runs            | Skipped                     |
| Push to `main`               | Runs            | Runs after successful tests |
| Manual run on `main`         | Runs            | Runs after successful tests |
| Manual run on another branch | Runs            | Skipped                     |

This allows changes to be tested before merging without updating the published production images.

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

This isolates test data from the live application's database.

Running the tests from Docker images also verifies that the test targets contain the dependencies and configuration required to execute the test suites in a containerised environment.

### Test Reports

The workflow uses `docker create`, `docker start`, and `docker wait` to run the tests and capture their exit status. It displays the results using `docker logs` and exports the reports from the stopped containers using `docker cp` before removing the containers.

The workflow checks that each report exists and is not empty, and returns the original test exit status so failed tests fail the job.

Test reports are uploaded using `actions/upload-artifact` and retained for 90 days. The upload step uses `if: always()` so that available reports are retained even if tests fail.

The reports can be downloaded from the workflow run as `voyager-ci-tests-<run-id>-<attempt>`.

### API Smoke Tests

The [Bruno smoke tests](../bruno/smoke/) provide additional API verification independently of the GitHub Actions workflow.

The tests can be run against a local or deployed backend using the instructions in the [root README](../README.md#automated-api-smoke-tests).

## Production Image Publishing

After successful tests, Docker Buildx builds the `production` targets from both Dockerfiles and publishes them to GHCR.

QEMU enables multi-platform builds for `linux/amd64` and `linux/arm64`.

The published packages are:

- `ghcr.io/ameliafff/voyager-frontend`
- `ghcr.io/ameliafff/voyager-backend`

The frontend build receives `VITE_API_BASE_URL` as a build argument. The value can be configured through a GitHub repository variable and defaults to `http://localhost:3000` when the variable is not defined.

Vite includes this value in the compiled frontend during the build, so changing the backend URL requires rebuilding the frontend image.

### Image Tags and Metadata

Each production image is published with three tags:

| Tag                       | Purpose                                                                      |
| ------------------------- | ---------------------------------------------------------------------------- |
| `latest`                  | Identifies the most recently published production image.                     |
| `v1.0.0-prod`             | Identifies the application version and production environment.               |
| `v1.0.0-prod-<short-sha>` | Identifies the application version and Git revision used to build the image. |

The published images also include OCI labels for the source repository, complete Git revision, and application version.

The combination of image names, tags, and labels provides convenient references for normal use and traceability between published images and their source code.

## Authentication and Security

The workflow defaults to `contents: read` permission. The publishing job additionally requires `packages: write` permission to publish production images to GHCR.

| Configuration       | Source                              | Purpose                                                           |
| ------------------- | ----------------------------------- | ----------------------------------------------------------------- |
| `JWT_SECRET_KEY`    | GitHub repository secret            | Provides the JWT secret required by backend integration tests.    |
| `GITHUB_TOKEN`      | GitHub-provided token               | Authenticates the workflow to GHCR.                               |
| `VITE_API_BASE_URL` | Optional GitHub repository variable | Configures the backend URL used by the frontend production image. |

The JWT secret is passed into the backend test container at runtime rather than being stored in source control or a Docker image.

`VITE_API_BASE_URL` is public configuration rather than a secret because Vite includes it in the compiled frontend.

## Workflow Optimisation

The workflow reduces repeated configuration using `APP_VERSION` and `REGISTRY` as job-level environment variables.

The `image_meta` step generates the lower-case repository owner and short Git SHA once for use by both production image builds.

Dockerfile stages reuse development dependencies for testing and support dependency-layer caching where available.

### Workflow Snapshot

The `test_containers` job exports a copy of `container-ci.yml` as a downloadable artifact.

This allows the workflow configuration associated with a particular run to be reviewed alongside its test results, even after the workflow file has been updated.

The snapshot is uploaded as `voyager-workflow-<run-id>-<attempt>` and retained for 90 days.

Both test reports and workflow snapshots can be downloaded from the Artifacts section of the relevant workflow run under **Actions > Container CI**.

The workflow snapshot contains references to GitHub secrets rather than their values.

## Verification

Pull request and feature-branch runs verify the container test images without publishing production images.

Successful pushes and merges to `main` also build and publish both production images to GHCR, where their tags and OCI metadata can be inspected.

## Limitations and Future Improvements

GitHub Actions test reports and workflow snapshots expire after their retention period.

Potential future improvements include automated Bruno smoke testing against temporary containers, browser-based end-to-end testing, and further build caching improvements.
