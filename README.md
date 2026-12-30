# Subscription Tracker API

A Node.js API that tracks recurring expenses and schedules email reminders **7, 5, 2 and 1 day before renewal**. The API saves the subscription in MongoDB and hands the schedule to an Upstash workflow.

**Express · MongoDB · Mongoose · JWT · Upstash Workflow · Nodemailer**

## Follow one renewal

For a subscription renewing on 20 June, the four target dates are 13, 15, 18 and 19 June.

1. The [subscription controller](controllers/subscription.controller.js) takes the owner ID from the authenticated request and saves the record.
2. The [Mongoose model](models/subscription.model.js) validates the price, category and dates. It calculates a renewal date if one is missing.
3. The [workflow](controllers/workflow.controller.js) loads the subscription and its owner, checks the subscription status and waits for upcoming reminder dates.
4. On a reminder day, the [email helper](utils/send-email.js) sends the message to the owner's email address.

## API guide

All paths below use the prefix `/api/v1`.

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/auth/sign-up` | Create an account |
| POST | `/auth/sign-in` | Obtain a JWT |
| POST | `/subscriptions` | Save a subscription and trigger its workflow |
| GET | `/subscriptions/user/:id` | Request a user's subscriptions |
| POST | `/workflows/subscription/reminder` | Receive workflow callbacks |

The [router](routes/subscription.routes.js) also contains placeholder handlers for updates, cancellation and deletion.

## Local development

```bash
git clone https://github.com/Krishna-arjuna/Subscription-tracker.git
cd Subscription-tracker
npm install
```

Create an untracked `.env.development.local` in the repository root. See [config/env.js](config/env.js) for the names used by the application.

| Settings | Local configuration |
| --- | --- |
| `PORT`, `SERVER_URL` | Use port 5500 for the example below and a base URL reachable by the workflow service |
| `DB_URI` | Use a transaction-capable MongoDB deployment for signup |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | Generate a private secret and set an expiry such as `1d` |
| `QSTASH_URL`, `QSTASH_TOKEN` | Configure the workflow client |
| `ARCJET_KEY`, `ARCJET_ENV` | Configure the imported Arcjet client |
| `EMAIL_PASSWORD` | Use test credentials matching your own sender in [config/nodemailer.js](config/nodemailer.js) |

Start with `npm run dev`. Check the HTTP server with `curl http://localhost:5500/`. This checks the server only. For a full test, use a test mailbox and a future renewal date, then inspect the workflow run and delivery separately.

**Implementation note** — The database write happens before the workflow trigger. If scheduling fails, check for an existing record before retrying.
