# Campus Marketplace - Service C: Requests, Messaging and Reports

This is Mostafa Makram's (249032) individual work for Team 21, Campus Marketplace, Service C: Requests, Messaging and Reports.

It contains only the files I wrote. The full working app is in the team repo
https://github.com/Sama-bleh/campus-marketplace (branch `mostafa`, merged into `main` by pull request #2).
The files here will not run on their own: they need the shared app code from the team repo.

The commit history is my real history from the team repo, filtered to these files. Dates and authors are unchanged.

## My files

| File | What it does |
|---|---|
| `backend/db/schema.sql` | Database schema for the whole app: users, listings, requests, messages and reports, with foreign keys, CHECK constraints, a partial unique index that allows only one active request per listing, and search indexes. |
| `backend/src/routes/requests.js` | Routes for `/api/requests`. Every route requires a login. |
| `backend/src/routes/reports.js` | Route for `POST /api/reports`. Requires a login. |
| `backend/src/controllers/requestsController.js` | Validates request input (ids, status values, message length 1 to 1000) and turns service errors into HTTP status codes. |
| `backend/src/controllers/reportsController.js` | Validates report input (listing id, reason, note) and returns the result. |
| `backend/src/services/requestsServices.js` | Purchase requests and message threads. Reserves the listing, creates the request and the first message in one SQL statement, so two buyers cannot reserve the same listing. Status workflow: the seller accepts or declines, the buyer cancels. Declining or cancelling makes the listing available again. Only the buyer and the seller can see a request. |
| `backend/src/services/reportsServices.js` | Reporting a listing. One open report per student per listing. When 3 different students have open reports, the listing is hidden and its active request is cancelled. |
| `backend/src/utils/events.js` | Publishes business events to the SQS queue `campus-marketplace-events`. If no queue is configured it only logs. A failed publish is logged and never breaks the request. |
| `frontend/src/pages/MyRequests.jsx` | Page listing the requests I sent as a buyer and received as a seller, with accept, decline and cancel buttons. |
| `frontend/src/pages/RequestThread.jsx` | Page for one request and its message thread. Checks for new messages every 5 seconds. |
| `frontend/src/components/ListingActions.jsx` | The "Send request" and "Report" boxes shown on a listing page to students who are not the seller. |
| `frontend/src/components/requestUi.jsx` | Small helpers for the request pages: status badge, price and date formatting, report reasons. |
| `infra/service-c-sqs.sh` | Creates the SQS queue `campus-marketplace-events` and its dead-letter queue `campus-marketplace-events-dlq` (a message moves there after 3 failed receives). Safe to run twice. |
| `infra/service-c-lambda.sh` | Deploys Service C on Floci: IAM role with least privilege, Lambda `campus-requests-api`, HTTP API routes for requests and reports, the `$default` stage and the invoke permission. Safe to run twice. Contains no secrets. |
| `docs/service-c-tests.http` | 24 API tests for Service C (after 2 login steps), run with the VS Code REST Client extension. |

Events published: `RequestCreated`, `RequestStatusChanged`, `MessageSent`, `ReportCreated`, `ListingAutoHidden`.
They contain ids only, never message text.

## My edits inside shared files

These files belong to the whole team, so they are not in this repo. My changes in them are small:

- `backend/src/app.js`: registers my routes, `app.use('/api/requests', ...)` and `app.use('/api/reports', ...)`.
- `frontend/src/App.jsx`: the `/requests` and `/requests/:id` routes and the "Requests" nav link.
- `frontend/src/api/client.js`: `requestsApi` and `reportsApi`, the functions my pages use to call the API.
- `backend/package.json`: the `@aws-sdk/client-sqs` dependency and the `zip` script (`bestzip lambda.zip src package.json node_modules`) used to package the Lambda.

## How to run the tests

1. Clone the team repo and start the backend on http://localhost:3000 (see its guide).
2. Open `docs/service-c-tests.http` in VS Code with the REST Client extension.
3. Make sure the listing in `@listingId` is available and owned by the seller test account.
4. Click "Send Request" above each test, from top to bottom. Later tests reuse the tokens and ids saved by earlier ones.

## How to deploy on Floci

Run these from the root of the team repo in Git Bash, with Floci running and an AWS CLI profile named `floci`:

1. `bash infra/service-c-sqs.sh` creates the queue and the dead-letter queue and prints the queue URL.
2. `bash infra/service-c-lambda.sh` packages the backend and deploys the Lambda and the API routes. It prints the API URL.
3. Check `<API URL>/api/health/db`. It should return `{"status":"ok",...}`.

`infra/service-c-lambda.sh` also needs `infra/trust-policy.json` from the team repo and a local `infra/service-c-env.json` with the Lambda environment variables. That file holds secrets, is git-ignored and is never committed.

## Original repository description

### campus-marketplace
Team 21, Campus Marketplace: Students post items for sale (electronics, furniture, notes) with photos and categories. Add messaging requests, reporting of bad listings and an admin moderation queue.
