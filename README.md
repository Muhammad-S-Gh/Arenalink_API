# ArenaLink API

ArenaLink API is a NestJS backend for discovering sports facilities, managing availability, creating reservations, and processing payments. It uses TypeScript, PostgreSQL, and TypeORM, with integrations for Stripe, Google sign-in, SMTP email, an SMS gateway, and Firebase Cloud Messaging.

## Features

- User, owner, and administrator accounts with JWT-backed authentication and route-level role checks.
- Email confirmation, password-reset OTPs, phone verification OTPs, Google web OAuth, and Google mobile ID-token sign-in.
- Facility discovery, category-defined facility attributes, favorites, and facility image uploads.
- Owner-managed schedules, availability, slots, holidays, reservation decisions, and facility payments.
- Reservation creation and cancellation, with availability and capacity validation.
- Stripe PaymentIntents, webhook handling, payment records, refunds, and PDF invoices.
- English and Arabic localized content and messages.
- FCM token registration, push notification delivery, and notification history.

Features that use external providers require their respective credentials. Swagger provides the generated endpoint schemas and is available at `/api-docs` when the service is running.

## Architecture

The root NestJS application composes domain modules. Controllers expose HTTP routes, services hold application workflows, TypeORM entities map PostgreSQL data, and shared utilities provide guards, validation, filters, and response handling.

```mermaid
flowchart LR
    Client[Web or mobile client] --> API[NestJS API]
    API --> Auth[Auth and user modules]
    API --> Catalog[Categories and facilities]
    API --> Schedule[Schedules and reservations]
    API --> Billing[Payment]
    API --> Notify[Notifications and messaging]
    Auth --> DB[(PostgreSQL)]
    Catalog --> DB
    Schedule --> DB
    Billing --> DB
    Notify --> DB
    Auth --> Google[Google OAuth]
    Auth --> Mail[SMTP email]
    Auth --> SMS[SMS gateway]
    Notify --> FCM[Firebase Cloud Messaging]
    Billing --> Stripe[Stripe]
    API --> Files[Local uploads directory]
```

## Project structure

```text
src/
├── app.module.ts, main.ts       # Module composition and application bootstrap
├── db/                          # TypeORM data source and migrations
├── locales/                     # English and Arabic translation files
├── modules/
│   ├── auth/                    # Login, registration, OAuth, tokens, verification
│   ├── users/                   # Profiles, owners, and administrator routes
│   ├── phones/                  # Phone records and verification data
│   ├── categories/              # Categories and dynamic attribute definitions
│   ├── facilities/              # Facility records, images, and attribute values
│   ├── schedules/               # Availability, slots, holidays, owner routes
│   ├── reservations/            # Reservation lifecycle and Stripe charge service
│   ├── payment/                 # PaymentIntents, webhooks, refunds, invoices
│   ├── favorites/               # User facility favorites
│   ├── notifications/           # FCM tokens and notification records
│   ├── mail/, sms/              # Email and SMS integrations
│   └── yc-i18n/                 # Translation helper service
├── seeding/                     # TypeORM seeders and factories
└── shared/                      # Guards, decorators, filters, interceptors, validators
test/                            # End-to-end test configuration and test
```

## Database design

PostgreSQL stores the application's core data in relational tables managed by TypeORM. The main relationships include:

- Users have roles and may have an owner profile, phone record, FCM tokens, reservations, payments, favorites, and notifications.
- Facilities belong to an owner and category. They have availability schedules, slots, days off, reservations, payments, favorites, and dynamic attribute values.
- Reservations link a user and facility to a date/time and, when applicable, an availability record and slot. The reservation stores its status and price in cents.
- Payments link to reservations, users, and facilities, and store the Stripe PaymentIntent/refund identifiers, status, currency, amount in cents, and webhook payload.

### Category-scoped EAV attributes

Facility-specific properties use a typed, category-scoped Entity–Attribute–Value pattern rather than adding a database column for every possible facility feature:

1. A category defines its `category_attributes`, including localized name, value type, required/limit/filter metadata, and optional selectable options.
2. A facility stores one `facility-attribute-values` record per supplied attribute. A value is represented as JSONB, and option-based attributes can reference a category attribute option.
3. Facility list filtering can use attribute IDs, for example `attr[1]=true` or `attr[2]=5`; enum-style filters use an option ID.

This keeps common facility fields relational while allowing category-specific properties to vary.

TypeORM migrations are in `src/db/migrations`. The data source also enables schema synchronization whenever `NODE_ENV` is not `production`; production runs with synchronization disabled. Treat migrations as the production schema-change mechanism.

## Authentication and authorization

The global JWT guard protects routes unless they are marked `@Public()`. For a protected route, the API also checks that the supplied bearer token has a matching personal-access-token record; logging out removes that record. Pass the access token in the `Authorization` header using the bearer authentication scheme.

The API defines `user`, `owner`, and `admin` roles. Routes that wire in the role guard enforce their declared role. Owner management routes can additionally require an approved owner account and verified phone. Owner registration creates an owner profile pending administrative approval.

Supported sign-in and account flows include email/password, Google web OAuth, Google mobile ID tokens, email confirmation, password-reset email OTPs, and SMS phone-verification OTPs. See Swagger for each route's required fields and response schema.

## Reservation and payment flow

1. An authenticated user requests a facility reservation for a schedule slot and date. The API validates the facility, slot, date, and available capacity, then creates a pending reservation.
2. An owner reviews pending reservations. Approval moves a reservation from `PENDING` to `READY`; rejected reservations cannot proceed to payment.
3. The user requests a Stripe PaymentIntent for that reservation. The API creates or reuses the intent and persists payment data.
4. Stripe posts an event to the webhook endpoint. The API processes the event and updates the payment and reservation after its availability checks.
5. Refund endpoints are available to eligible users and facility owners. The API can also generate a PDF invoice for a payment.

The webhook endpoint is `/payment/webhook/stripe`; configure Stripe to send events to the deployed route and provide the webhook signing secret. Do not treat a client-side payment result alone as confirmation.

## API routes

Routes are mounted at the root; there is no global `/api` prefix. The list below highlights implemented routes and is not a replacement for the generated Swagger reference. Protected endpoints require a bearer token unless explicitly identified as public. Some owner and administrator operations also enforce role and account-status guards.

| Area | Route examples | Purpose |
| --- | --- | --- |
| Public authentication | `POST /auth/register` (multipart form), `POST /auth/login`, `POST /auth/google/mobile`, `GET /auth/google/login`, `GET /auth/verify-email?token=...` | Account creation, login, Google sign-in, email verification |
| Account verification | `POST /auth/send-otp`, `POST /auth/verify-otp` (bearer token required); `POST /auth/forgot-password`, `POST /auth/verify-password-otp`, `POST /auth/reset-password` (public) | Phone OTP and password recovery |
| Categories and discovery | `GET /categories`, `GET /categories/:id`, `GET /home`, `GET /facilities`, `GET /facilities/:id` | Category, home, and facility data |
| Facility schedules | `GET /facilities/:facilityId/schedule`, `GET /facilities/:facilityId/schedule/:availabilityId` | Facility availability and slots |
| Owner operations | `POST /owner/facilities`, `POST /owner/facilities/:id/schedule`, `GET /owner/facilities/:facilityId/reservations`, `PATCH /owner/facilities/:facilityId/reservations/:reservationId` | Facility, schedule, and reservation management |
| Reservations | `POST /reservations/:facilityId/schedule/:availabilityId/:slotId`, `PATCH /reservations/:reservationId/cancel` | Create or cancel a reservation |
| Payments | `POST /payment/:reservationId/payment-intent`, `POST /payment/webhook/stripe`, `GET /payment/:paymentId/invoice?download=true`, `POST /charge` | Reservation checkout, Stripe webhook, invoice, and charge routes |
| User profile | `GET /profile`, `PATCH /profile/update`, `GET /profile/reservations`, `GET /profile/reservations/invoices` | Profile, reservations, and invoice records |
| Favorites | `GET /favorites`, `POST /favorites`, `DELETE /favorites` | Read or change the current user's favorites |
| Administration | `POST /admin/login`, `GET /admin/users`, `GET /admin/owners`, `POST /admin/categories`, `PATCH /admin/facilities/:id/status` | Administrator sign-in and management operations |

`GET /payment/:paymentId/invoice` has explicit JWT and role guards even though the controller also marks it public; use bearer authentication for this route.

### Request examples

Sign in with email and password:

```bash
curl -X POST http://localhost:3000/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"user@example.com","password":"your-password"}'
```

For the authenticated requests below, set `ACCESS_TOKEN` to the JWT returned by login, prefixed with the standard bearer scheme.

Create a reservation for a future date using a bearer token:

```bash
curl -X POST \
  http://localhost:3000/reservations/10/schedule/12/35 \
  -H "Authorization: $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"date":"2027-01-15"}'
```

Request a PaymentIntent after the owner has approved the reservation:

```bash
curl -X POST http://localhost:3000/payment/42/payment-intent \
  -H "Authorization: $ACCESS_TOKEN"
```

## Installation and configuration

### Requirements

- Node.js 22 and npm
- PostgreSQL (the supplied Compose configuration uses PostgreSQL 17)
- Stripe secret and webhook keys: the payment services read these during application initialization

Google OAuth, SMTP, SMS gateway, and Firebase credentials are required only for the corresponding integrations.

### Run with Docker Compose

```bash
git clone https://github.com/Muhammad-S-Gh/Arenalink_API.git
cd Arenalink_API
cp .env.example .env
```

Set the values in `.env`, including Stripe credentials. Keep `DB_HOST=db` for Compose, then run:

```bash
docker compose up --build
```

The Compose file starts the API in development mode and a PostgreSQL service. The API is available at `http://localhost:3000`; Swagger is at `http://localhost:3000/api-docs`.

### Run against a local PostgreSQL instance

Install dependencies and create a database, then configure the environment:

```bash
npm install
cp .env.example .env
```

For a database running on the host machine, set `DB_HOST=localhost` in `.env` and provide its credentials. Also set `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, and `STRIPE_CURRENCY`; the payment module reads Stripe keys during startup.

Start the development server:

```bash
npm run start:dev
```

Outside production, TypeORM schema synchronization is enabled. For production, build the application, set `NODE_ENV=production`, run the compiled migration command, and then start the server:

```bash
npm run build
npm run migration:run:prod
npm run start:prod
```

The application attempts to seed an administrator if it finds no admin account. The seed factory contains fixed account data; review and replace it before using the seeding workflow outside a disposable development environment. The repository also provides `npm run seed` and `npm run seed:admin`.

### Environment variables

| Variable(s) | Use |
| --- | --- |
| `NODE_ENV`, `PORT` | Runtime environment and HTTP port (`3000` if `PORT` is unset). `NODE_ENV=production` disables TypeORM synchronization. |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME` | PostgreSQL connection. Use `db` for the supplied Compose network and `localhost` for a host-local database. |
| `JWT_SECRET`, `ACCESS_TOKEN_EXPIRATION` | JWT signing and token lifetime configuration. |
| `APP_URL` | Base URL used to construct email confirmation and password-reset links. |
| `WEB_CLIENT_ID`, `WEB_CLIENT_SECRET`, `WEB_CALLBACK_URL`, `ANDROID_CLIENT_ID`, `IOS_CLIENT_ID` | Google OAuth configuration for web and mobile flows. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `EMAIL_FROM_ADDRESS` | SMTP mail transport and sender address. |
| `SMS_GATEWAY_URL`, `SMS_GATEWAY_APIKEY` | SMS provider used for phone verification OTP delivery. |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_CURRENCY` | Stripe integration. The secret key and webhook secret are read during startup. |
| `FIREBASE_ADMIN_SDK_PATH` | Optional path to the Firebase Admin service-account JSON file; defaults to `firebase-admin-sdk.json` in the working directory. |

`.env.example` is a template, not a secure production configuration. Replace its database and JWT values and keep real service credentials out of version control. The repository's current CORS setup reflects request origins; review and restrict it before production deployment. `FRONTEND_URL` is present in the sample environment but is not currently used to restrict CORS.

## Commands

| Command | Description |
| --- | --- |
| `npm run start:dev` | Start NestJS in watch mode |
| `npm run build` | Build the application |
| `npm run start:prod` | Start the compiled application |
| `npm run migration:run` | Run source TypeORM migrations |
| `npm run migration:run:prod` | Run compiled TypeORM migrations |
| `npm run migration:show` / `npm run migration:revert` | Inspect or revert migrations |
| `npm run seed` / `npm run seed:admin` | Run the repository seeders |
| `npm run test:e2e` | Run the configured end-to-end test |

The repository includes an end-to-end test file for the root route. No test coverage or broader test-suite result is claimed here.

## Repository metadata

The repository description and GitHub topics are not managed from this code repository. Suggested description: **“NestJS API for sports facility discovery, scheduling, reservations, and Stripe payments.”** Suggested topics: `nestjs`, `typescript`, `postgresql`, `typeorm`, `stripe`, `sports`, `reservation-system`.
