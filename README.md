
# Tomato Live Backend

A backend system for food delivery, asynchronous rider dispatch,
payment verification and live order tracking.

## Features

- JWT authentication and role-based access.
- Customer order creation with idempotency.
- Restaurant order status management.
- PostgreSQL database using Prisma.
- Redis and BullMQ asynchronous dispatch.
- Rider location ingestion.
- Rider offer and acceptance workflow.
- Payment webhook signature verification.
- Server-Sent Events live tracking.
- Order support API.
- OpenAPI documentation.

## Technology Stack

- Node.js 22
- TypeScript
- Express
- PostgreSQL
- Prisma ORM
- Redis
- BullMQ
- Docker

## Prerequisites

- Node.js 22
- Docker Desktop
- Git

## Installation

Clone the repository:

```bash
git clone https://github.com/Amitkumarsingh8573/tomato-live-backend.git
cd tomato-live-backend
```

Install dependencies:

```bash
npm install
```

Create environment file:

```bash
cp .env.example .env
```

On Windows PowerShell use:

```powershell
Copy-Item .env.example .env
```

Start PostgreSQL and Redis:

```bash
docker compose up -d
```

Generate Prisma client:

```bash
npx prisma generate
```

Run database migrations:

```bash
npx prisma migrate dev --name init
```

## Development

Start the API:

```bash
npm run dev
```

Start the dispatch worker in another terminal:

```bash
npm run worker
```

Start the maintenance scheduler:

```bash
npm run schedule
```

## API Documentation

Once the API is running:

http://localhost:3000/docs

## Main API Endpoints

| Method | Endpoint |
|---|---|
| POST | /api/orders |
| POST | /api/orders/:id/status |
| POST | /api/riders/:id/location |
| GET | /api/riders/:id/offers |
| POST | /api/riders/:id/offers/:offerId/accept |
| GET | /api/orders/:id |
| GET | /api/orders/:id/track |
| POST | /api/payments/webhook |
| POST | /api/support/ask |
| POST | /api/eval/actors |

## Environment Variables

See `.env.example` for configuration.

Never commit real passwords, JWT secrets or production credentials.

## Testing

Run:

```bash
npm test
```

## Project Status

Development project. Features and deployment must be verified
before production use or evaluation submission.

## Repository

https://github.com/Amitkumarsingh8573/tomato-live-backend
