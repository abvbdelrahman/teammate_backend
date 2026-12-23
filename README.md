# Coach Backend

REST API for a football (soccer) team management platform. Coaches register, build a squad, plan
training sessions, record matches and match events, draw formations, keep notes, read team and player
statistics, and ask an AI assistant for analysis and training recommendations.

Built by [Abdelrahman Hussein](https://github.com/abvbdelrahman) as freelance work for a football
coaching product.

## Stack

- **Runtime / framework:** Node.js, Express 4
- **Database:** MongoDB with Mongoose (15 models)
- **Auth:** JWT, bcrypt password hashing, email-code password reset, Google OAuth 2.0 through Passport
- **Sessions:** `express-session` with a MongoDB session store (`connect-mongo`)
- **Payments:** PayPal Checkout (orders + webhook confirmation)
- **AI:** OpenAI chat completions for player, team and match analysis
- **Email:** Resend and Nodemailer
- **Other:** `express-rate-limit` (100 requests per hour per IP on `/api`), `morgan` request logging,
  a single global error handler, `express-async-errors` so async controllers do not need `try/catch`

## Project layout

```
src/
  server.js              connects to MongoDB, then starts the HTTP server
  app.js                 Express app: middleware, sessions, Passport, route mounting
  config/                db connection, plan definitions
  routes/                one router per resource
  controllers/           request handlers
  models/                Mongoose schemas
  middlewares/           auth (protect, restrictTo), plan checks, error handling
  services/              Google strategy, email, OpenAI
  utils/                 AppError, catchAsync, token helpers
```

## Run it locally

Requires Node.js 18+ and a MongoDB instance (local or Atlas).

```bash
npm install
cp .env.example .env      # then fill in the values
npm run dev               # nodemon, restarts on change
```

The server listens on `PORT` (default `3008`). Every route is mounted under `/api`, so the first
check is `GET http://localhost:3008/api/auth/me` with a token from the login response.

### Environment variables

| Variable | Required | What it is |
| --- | --- | --- |
| `MONGO_URI` | yes | MongoDB connection string |
| `JWT_SECRET` | yes | Signs and verifies access tokens. The server refuses to start without it |
| `JWT_EXPIRES_IN` | no | Token lifetime, for example `7d` |
| `SESSION_SECRET` | yes in production | Signs the session cookie |
| `PORT` | no | HTTP port, default `3008` |
| `NODE_ENV` | no | `development` or `production` |
| `FRONTEND_URL` | yes | Allowed frontend origin, used in emails and redirects |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL` | for Google sign-in | OAuth 2.0 credentials |
| `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET`, `PAYPAL_WEBHOOK_SECRET` | for payments | PayPal REST app credentials (currently the sandbox environment) |
| `SUCCESS_URL`, `CANCEL_URL` | for payments | Where PayPal returns the user after checkout |
| `OPENAI_API_KEY`, `OPENAI_MODEL` | for the AI assistant | OpenAI credentials and model name |
| `RESEND_API_KEY`, `EMAIL_FROM` | for email | Resend key and the sender address |

## Authentication

- `POST /api/auth/register` creates a coach account, hashes the password with bcrypt (cost 12) and
  returns the user plus a JWT in the response body.
- `POST /api/auth/login` does the same for an existing account.
- `POST /api/auth/guest` creates a limited guest session.
- `GET /api/auth/google` and `GET /api/auth/google/callback` run the Google OAuth flow.
- `POST /api/auth/forgot-password` emails a six-digit code; `POST /api/auth/verify-reset-code` checks
  it and `POST /api/auth/reset-password` sets the new password.
- `POST /api/auth/refresh-token` issues a new token, `POST /api/auth/logout` clears the cookie, and
  `GET /api/auth/me` returns the current user.

`middlewares/authMiddleware.js` exposes `protect` (verifies the JWT from the `Authorization: Bearer`
header, loads the coach, and marks guests) and `restrictTo(...roles)` for role checks. Writes on
players, trainings, matches and formations are restricted to the `coach` role.

## Roles and plans

Two roles exist on the `Coach` model: `coach` (owns a team and its data) and `guest` (read-only
preview of the product). The subscription routes are declared for `admin` and `coach`, but `admin` is
not one of the allowed values on the model, so in practice those routes are coach-only.

`config/plans.js` defines the `free`, `pro` and `custom` plans with limits on dashboards, widgets,
players, uploads, chat access, export formats and data history, and `middlewares/checkPlan.js`
provides a `checkPlanPermission` middleware for those keys. No route uses it yet, so the plan limits
are defined but not enforced.

## API surface

All routes below are prefixed with `/api`. Routes marked **coach** require the `coach` role; the rest
require a valid token.

**Auth** — `/auth`
`GET /google` · `GET /google/callback` · `POST /register` · `POST /login` · `POST /guest` ·
`POST /validate-token` · `POST /refresh-token` · `POST /forgot-password` · `POST /verify-reset-code` ·
`POST /reset-password` · `PATCH /sport` · `POST /logout` · `GET /me`

**Players** — `/players`
`GET /` · `GET /:id` · `POST /` (coach) · `PATCH /:id` (coach) · `DELETE /:id` (coach)

**Teams** — `/teams`
`GET /` · `GET /:id` · `POST /` · `PATCH /:id` · `DELETE /:id` · `GET /:teamId/stats` ·
`POST /:teamId/players` · `PATCH /:teamId/players/:playerId` · `DELETE /:teamId/players/:playerId`

**Trainings** — `/trainings`
`POST /` (coach) · `GET /player/:playerId`

**Matches** — `/matches`
`GET /` · `GET /:id` · `POST /` (coach) · `DELETE /:id` (coach)

**Match events** — `/match-events`
`POST /matches/:matchId/events` · `GET /matches/:matchId/events` · `GET /matches/:matchId/timeline` ·
`GET /events/:eventId` · `PATCH /events/:eventId` · `DELETE /events/:eventId` ·
`GET /players/:playerId/events`

**Formations** — `/formations`
`GET /` · `GET /:id` · `POST /` · `PATCH /:id` · `DELETE /:id` · `PATCH /:formationId/set-default` ·
`POST /:formationId/positions` · `PATCH /:formationId/positions/:positionId` ·
`DELETE /:formationId/positions/:positionId`

**Statistics** — `/stats`
`GET /overview` · `GET /players/top` · `GET /timeseries`

**AI assistant** — `/chat`
`GET /sessions` · `POST /sessions` · `GET /sessions/:sessionId` · `PUT /sessions/:sessionId` ·
`DELETE /sessions/:sessionId` · `POST /sessions/:sessionId/messages` ·
`GET /analysis/player/:playerId` · `GET /analysis/team/:teamId` · `GET /analysis/match/:matchId` ·
`GET /recommendations/training/:playerId`

**Notes** — `/notes`
`GET /` · `POST /` · `PUT /:id` · `DELETE /:id`

**Payments** — `/payments`
`POST /create` · `PUT /:paymentId/confirm` · `POST /webhook` · `GET /user/:userId`

**Subscriptions** — `/subscriptions`
`GET /current` · `POST /create` · `PUT /upgrade` · `POST /cancel` · `GET /` · `POST /` · `PUT /:id` ·
`DELETE /:id`

## Data model

`Coach` (account, plan, role) · `Team` · `Player` · `TeamPlayer` (squad membership) · `Training` ·
`exercise` · `Match` · `Match-events` · `Formation` · `FormationPosition` · `Notes` · `Chat` ·
`ChatMessage` · `Payment` · `Subscription`.

## Known limitations

- No automated tests yet. The API has been checked by hand against the running server.
- The JWT is also set as an `httpOnly` cookie on login, but `protect` only reads the `Authorization`
  header, so the cookie is not used for authentication.
- The plan limits in `config/plans.js` are not enforced on any route, and the `Coach` model stores
  the plan as `free`, `pro` or `premium` while the plan definitions use `free`, `pro` and `custom`.
- `admin` is accepted by the subscription routes but is not an allowed value on the `Coach` model.
- CORS currently allows every origin; it should be pinned to the frontend origin before a public
  release.
- The PayPal integration points at the sandbox environment, not live credentials.
- Requests are validated in the controllers; there is no shared schema validation layer yet.
