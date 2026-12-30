# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Keep React components responsible for rendering API data and each loading, empty, and error state. Route API URL construction and fetch behavior through `src/api/client.ts`; do not duplicate fetch logic in components.
- Logic tier decision: Use Express routes only for HTTP parsing and responses, with explicit service functions for validation and business behavior. Return client errors with status `400` for invalid input and `404` for unknown users or other missing resources; use the shared Mongoose models and avoid leaking cast errors as `500` responses.
- Data tier decision: Use Mongoose schemas for required fields and relationships. Store users, teams, activities, and workout suggestions through the shared database configuration, and seed only stable demo fixtures with upserts while preserving unrelated records and existing team memberships.
- Activity tracking approach: Validate `userId`, `teamId`, `type`, and `minutes` before writing. Confirm both IDs are well formed and refer to existing records, compute points for the activity, set `occurredAt`, and create the activity through a service before returning it and a success status.
- Team management approach: Require a team name and mascot while defaulting `members` to an empty array. Validate submitted member IDs and expose team members as IDs in API responses. Use upserts for seed teams and reconcile the demo user's previous team membership when reseeding.
- Leaderboard approach: Aggregate `Activity.points` by team, sort descending by total points, then attach a 1-based rank to each team name and return the ranked list.
- Workout suggestions approach: Resolve a user by the decoded email address and return `404` when no user exists. Match the first workout to the user's fitness goal or recent activity type, include a human-readable reason, and return a clear list for the frontend.

## Test plan

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Scope: Mongoose required-field validation and idempotent seed behavior.
  - Failure meaning: A schema is incomplete, a seed fixture is missing or duplicated, or reseeding does not preserve unrelated data and team membership.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Scope: Activity and team creation, invalid-ID handling, leaderboard aggregation, and workout suggestions.
  - Failure meaning: Routes or services do not satisfy the HTTP contract, status codes, reference validation, or response shape.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Scope: Presentation, API requests, loading, empty, success, and accessible error states.
  - Failure meaning: A component has a missing route, does not use the API client contract, or does not render the required state clearly.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Scope: Backend TypeScript type-check.
  - Failure meaning: Route, service, model, or test-adjacent TypeScript types are inconsistent.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Scope: Frontend TypeScript type-check and Vite production bundle.
  - Failure meaning: A React, route, API client, or build configuration type is invalid or the bundle cannot be produced.

Use the smallest test first, then expand validation only after that area is green:

1. Run `npm run test:data --prefix octofit-tracker/backend` and implement Mongoose schemas and stable seed behavior.
2. Run `npm run test:api --prefix octofit-tracker/backend` and implement routes, services, aggregation, and workout matching.
3. Run `npm test --prefix octofit-tracker/frontend` and implement the API client usage and presentation states.
4. Run both build commands to catch cross-file and production-build issues.
5. Finish with the full backend and frontend test commands and only commit or push when the relevant contracts are green.
