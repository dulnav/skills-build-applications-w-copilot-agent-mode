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

Record your plan here before editing code.

- Presentation tier decision: Keep React routes, rendering, loading/empty/error states, and presentation concerns in the frontend components. Use the shared `src/api/client.ts` helper for every `/api` request and leave API orchestration to the logic tier.
- Logic tier decision: Keep Express routes thin and put validation, reference checks, aggregation, and workout selection in `octofitService.ts`. Return deliberate 4xx status errors for invalid client input or missing records, and let the app-wide error middleware handle unexpected failures.
- Data tier decision: Define required Mongoose fields and relationships in `src/models`, preserve existing application data during seeding, and make seed updates idempotent by email/team/activity/workout identities.
- Activity tracking approach: Validate `userId`, `teamId`, `type`, and `minutes`; verify both referenced records and ObjectId shape; create with the submitted references plus positive computed points and an `occurredAt` timestamp.
- Team management approach: Require `name` and `mascot`, default `members` to an empty array, and retain submitted team identity and membership IDs in both create and list responses.
- Leaderboard approach: Aggregate `Activity.points` by team, sort descending, attach team names and 1-based ranks, and return a consistent array even when no activities exist.
- Workout suggestions approach: Resolve the user by email, compare their recent activity types and fitness goal with seeded workout focuses, rank the matching results, and return a deliberate 404 for an unknown user.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Failure meaning: Mongoose required fields/defaults, model relationships, or idempotent seed behavior do not satisfy the data contract.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Failure meaning: Route/service behavior is missing or incorrect for activity and team validation, leaderboard aggregation, or personalized workout suggestions.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Failure meaning: A React route lacks API data integration or accessible loading, success, empty, or failure presentation.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Failure meaning: TypeScript cannot type-check the backend implementation.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Failure meaning: TypeScript or the Vite production build cannot compile the frontend implementation.
