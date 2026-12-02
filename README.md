# Voyager

Voyager is a MERN travel planning application for creating trips, managing itinerary items, and exporting trip itineraries as PDFs.

This repository is structured as a monorepo with separate folders for the backend API, frontend web application, and Bruno API testing collection.

## Live Demo

The deployed Voyager application is available at:

https://voyagertravelplanner.vercel.app

The frontend is deployed with Vercel and connects to the deployed backend API on Render.

A separate container-based deployment is available on [Google Cloud Run](https://voyager-frontend-615864008809.australia-southeast1.run.app).

## Applications

| Folder      | Purpose                                                                                                                                                                                             | Documentation                                    |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| `backend/`  | Node.js, Express, MongoDB, and Mongoose REST API with JWT authentication, trip management, itinerary item management, admin support routes, PDF export, database seed scripts, and automated tests. | [Backend README](./backend/README.md)            |
| `frontend/` | React and Vite single-page application that connects to the Voyager backend and allows authenticated users to manage trips and itinerary items through a responsive web interface.                  | [Frontend README](./frontend/README.md)          |
| `bruno/`    | Bruno API request collection for manually testing backend routes during development.                                                                                                                | See the collection files in [`bruno/`](./bruno/) |

## Project Overview

Voyager is built as two standalone applications that work together:

- The backend exposes authenticated REST API routes.
- The frontend consumes those API routes and provides the user interface.
- The Bruno collection supports manual API testing while developing or debugging backend functionality.

The application currently supports:

- User registration and login.
- JWT-authenticated user sessions.
- Trip create, read, update, delete, and status filtering.
- Trip item create, read, update, delete, type filtering, and status filtering.
- PDF itinerary export for authenticated users.
- Admin-only backend routes for support/moderation workflows.
- Automated backend and frontend tests.

## Repository Structure

```txt
voyager/
├── .github/
├── backend/
├── bruno/
├── docs/
├── frontend/
├── .gitignore
├── .nvmrc
├── compose.yaml
└── README.md
```

## Local Development Setup

The backend and frontend are installed and run separately.

### 1. Clone the repository

SSH:

```bash
git clone git@github.com:AmeliaFFF/voyager.git
cd voyager
```

HTTPS:

```bash
git clone https://github.com/AmeliaFFF/voyager.git
cd voyager
```

### 2. Set up the backend

```bash
cd backend
npm install
npm run setup:env
npm run dev:watch
```

The backend runs locally at:

```txt
http://localhost:3000
```

See the [backend README](./backend/README.md) for environment variable details, seed data, API routes, and backend tests.

### 3. Set up the frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm install
npm run dev
```

The frontend runs locally at:

```txt
http://localhost:5173
```

See the [frontend README](./frontend/README.md) for frontend environment variables, page routes, testing, style guide, accessibility notes, and responsive design details.

## Environment Files

Each application has its own `.env.example` file. Use these example files as templates to create your own local `.env` files.

| Example file                                     | Purpose                                                                  |
| ------------------------------------------------ | ------------------------------------------------------------------------ |
| [backend/.env.example](./backend/.env.example)   | Backend server port, JWT secret, and MongoDB database connection string. |
| [frontend/.env.example](./frontend/.env.example) | Frontend API base URL used to connect to the backend.                    |

## Containerised Development

Voyager can also be run as a containerised development environment using Docker Compose.

From the repository root:

```bash
docker compose up --build
```

This starts:

- The React frontend using Vite on `http://localhost:5173`
- The Node.js and Express backend on `http://localhost:3000`
- A MongoDB container used by the backend.

The services run on a shared Docker network. The backend connects to MongoDB using the `mongodb` service hostname, while MongoDB data is persisted using a named Docker volume.

The MongoDB service includes a health check, and the backend waits for MongoDB to become healthy before starting.

Stop the containerised development environment with:

```bash
docker compose down
```

### Container Images

The frontend and backend Dockerfiles provide separate targets for development, testing, and production.

The backend production image installs production dependencies only and runs the Express application using Node.js.

The frontend production image uses a multi-stage build. Vite first compiles the React application into static files, which are then served by Nginx. The Nginx configuration includes a fallback to `index.html` so React Router routes continue to work when loaded or refreshed directly.

### Container Testing

Frontend and backend test images can be built using the `test` target in each Dockerfile.

The GitHub Actions workflow automatically builds and runs both test images. Backend integration tests run against a temporary MongoDB service, with the JWT secret supplied securely through GitHub repository secrets.

### CI/CD and Container Registries

The workflow in [`.github/workflows/container-ci.yml`](./.github/workflows/container-ci.yml) automatically tests Voyager's container images and retains test reports and a copy of the workflow file as downloadable artifacts.

After successful tests for a push to `main` or a manual run on `main`, production images are built and published to the GitHub Container Registry (GHCR) and Google Artifact Registry. The images are then deployed to Google Cloud Run, followed by automated Bruno API smoke tests.

See the [CI/CD Pipeline](./docs/cicd.md) for workflow triggers, testing, image tags, Google Cloud deployment, and revision management.

## Local Testing

### Backend

Backend tests can be run from the `backend/` folder.

Run the backend test suite:

```bash
npm test
```

Run the backend test suite with a coverage report:

```bash
npm run test:coverage
```

The coverage command runs the tests as well, so both commands do not need to be run.

### Frontend

Frontend tests can be run from the `frontend/` folder.

Run the frontend test suite once:

```bash
npm run test:run
```

Run frontend tests in watch mode:

```bash
npm run test
```

Frontend linting, formatting, and build checks can also be run from the `frontend/` folder:

```bash
npm run lint
npm run format:check
npm run build
```

## API Testing with Bruno

The `bruno/` folder contains a Bruno collection for manual and automated API testing, including:

- Authentication routes.
- Trip routes.
- Trip item routes.
- PDF export route.
- Admin-only routes.

Bruno is useful for checking backend behaviour independently from the frontend.

### Basic Bruno workflow

1. Start the backend server.

```bash
cd backend
npm run dev:watch
```

2. Open the `bruno/` collection in Bruno.

3. Run the `auth/register` request to create a user, or use seeded user details if the database has been seeded.

4. Run the `auth/login` request.

5. Copy the JWT from the login response:

```JSON
{
  "data": {
    "token": "..."
  }
}
```

6. For authenticated requests, add the copied token as a Bearer token in Bruno's Auth tab.

7. Run trip, trip item, export, or admin requests as needed.

Admin-only requests require a JWT for a user with `isAdmin: true`

### Automated API Smoke Tests

The `bruno/smoke/` folder contains automated smoke tests that verify essential backend API functionality.

The tests cover:

- API availability: Verifies that `GET /` returns HTTP 200 and the expected welcome message.
- Authentication: Verifies that `GET /auth/me` returns HTTP 401 when no authentication token is provided.
- Input validation: Verifies that `POST /auth/register` returns HTTP 400 when required fields are missing.

These tests validate API responses without requiring authentication tokens, test accounts, or modifications to the database.

#### Running the Smoke Tests

1. Start the backend server locally.
2. Ensure the Bruno CLI is installed.
3. Navigate to the `bruno/` directory.
4. Run the following command:

```bash
bru run smoke --env local
```

The `local` environment defines the API base URL as `http://localhost:3000`

The command executes the three smoke test requests and their six automated tests, reporting whether each test passes or fails.

#### Testing Different Environments

The smoke tests use the `{{baseUrl}}` environment variable rather than hardcoded URLs, allowing the same tests to run against different deployments.

To test a deployed API, override the base URL:

```bash
bru run smoke --env local --env-var baseUrl=https://your-api-url
```

This allows the smoke tests to be reused for automated post-deployment verification within the CI/CD pipeline.

**Note:** Run the `smoke` folder specifically to avoid executing the existing manual API requests, some of which require authentication.

## Documentation

More detailed project documentation is available below:

- [Backend README](./backend/README.md)
- [Frontend README](./frontend/README.md)
- [Containerisation Architecture](./docs/containerisation.md)
- [CI/CD Pipeline](./docs/cicd.md)
