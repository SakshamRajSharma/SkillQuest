# SkillQuest

A student opportunity-discovery and skill-matching platform built with React, TypeScript, and Vite.

SkillQuest helps students explore opportunities, showcase their skills and experience, and identify learning areas to work on.

## Tech stack

- React 19
- TypeScript
- Vite
- React Router
- Supabase
- Tailwind CSS
- Framer Motion

## Getting started

### Prerequisites

- Node.js (LTS recommended)
- npm

### Install dependencies

```bash
npm install
```

### Configure environment variables

Create a `.env` file in the project root. Add the values required by the services you configure:

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
VITE_GOOGLE_CLIENT_ID=
VITE_GOOGLE_AUTH_PROXY=
NEXT_PUBLIC_SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
FULLSTACK_PROJECT_REF=
FULLSTACK_RESTORE_API_URL=
```

Only add credentials from your own Supabase/Google projects. Never commit `.env` files, service-role keys, or other secrets. The Supabase service-role key must remain server-side and must never be exposed in browser code.

### Run locally

```bash
npm run dev
```

### Production build

```bash
npm run build
```

### Lint

```bash
npm run lint
```

## Deployment

The repository includes a `vercel.json` configuration. Configure the required environment variables in your deployment provider before deploying. Verify the API functions and authentication callbacks in the deployed environment.

## Notes

- This repository contains the application source code, not a hosted/live instance.
- Backend functionality depends on valid Supabase and authentication configuration.
