# Issues Management App

A course-based issue tracker with sign-in, a dashboard, and issue creation, editing, status, and priority.

Forked from Scott Moss’s [Next.js Fundamentals course repository](https://github.com/Hendrixer/next.js-fundamentals). This fork adds [dashboard rendering and empty-state tests](./app/dashboard/__test__/page.test.tsx) and a [GitHub Actions workflow](./.github/workflows/ci.yml). See the [upstream comparison](https://github.com/momensalama/Next.js-full-stack-app/compare/Hendrixer:main...momensalama:main) for changes to issue forms and dashboard states.

## Stack

Next.js App Router, React, TypeScript, Tailwind CSS, Drizzle ORM, PostgreSQL, and JWT-based sessions.

## Run locally

Use Node.js 20, npm, and a local or disposable PostgreSQL database.

```sh
git clone https://github.com/momensalama/Next.js-full-stack-app.git
cd Next.js-full-stack-app
npm ci
cp .env.example .env
```

Set `DATABASE_URL` and a fresh `JWT_SECRET` in `.env`. Apply the Drizzle schema to your local database.

```sh
npx drizzle-kit push
npm run dev
```

Open [localhost:3000](http://localhost:3000) and create a local test account.

Run `npm test -- --run` for the Vitest suite. The workflow is configured to run lint, tests, and a build on pushes and pull requests to `main`.
