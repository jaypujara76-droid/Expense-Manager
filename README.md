# Expense Manager

A salary-cycle expense management application designed
for salaried individuals in India.

## Project Objective

Track expenses, income, account balances and recurring
payments based on the user's salary cycle instead of
calendar months.

## Tech Stack

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- TanStack Query
- React Hook Form
- Zod

### Backend

- Node.js
- Express.js
- TypeScript
- PostgreSQL
- Drizzle ORM
- Drizzle Kit

### Authentication

- JWT
- HTTP-only cookies
- bcrypt

### Background Processing

- Redis
- BullMQ
- Scheduled jobs

### Testing

- Vitest
- Supertest
- React Testing Library
- Playwright

### DevOps

- pnpm Workspaces
- Docker
- Docker Compose
- GitHub Actions
- GitHub Container Registry

## Project Structure

- apps/web - Next.js frontend
- apps/api - Express backend
- apps/worker - BullMQ background worker
- packages/shared - Shared schemas, types and utilities
- packages/database - Drizzle ORM and database migrations
- docs/adr - Architecture Decision Records
- docs/architecture - System design and ERD

## Scope

Dashboard caching and email functionality are deferred.
Redis is used for BullMQ background job infrastructure.

## Project Status

Under development.
