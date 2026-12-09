# Dinar Web

The web dashboard for **Dinar**, a personal-finance product. Track income and expenses in several currencies, see your cash flow over time, and (as an administrator) manage currencies, the product catalogue and users.

**Live:** https://dinar-web-xi.vercel.app

<!-- Add a screenshot of the Overview page at docs/overview.png -->
![Overview](docs/overview.png)

## Where it fits

Dinar is made of four repositories:

| Repo | What it is |
|---|---|
| [Dinar](https://github.com/AbdulrahmanAlkhawwam/Dinar) | Flutter Android app |
| [Dinar-api](https://github.com/AbdulrahmanAlkhawwam/Dinar-api) | NestJS backend, deployed at https://dinar-api-rust.vercel.app |
| [Dinar-landing-page](https://github.com/AbdulrahmanAlkhawwam/Dinar-landing-page) | Next.js landing page, deployed at https://dinar-landing-page.vercel.app |
| **Dinar-web** (this repo) | Next.js web dashboard |

This app holds no data of its own. Every read and write goes to Dinar-api through a small server-side layer in this app (see [Auth and the API proxy](#auth-and-the-api-proxy)).

## Features

### Overview (`/`)
- Greeting and today's date.
- Period switch: this week (Monday to Sunday), this month or this year.
- Income, expense and net totals in US dollars, using the rate stored with each operation when it was recorded.
- Cash-flow bar chart (Recharts): income above the baseline, expenses below, bucketed by day (week, month) or by month (year). Empty days or months still appear on the axis.
- Optional data table with the same figures per period.
- The five largest expenses in the period.
- The API has no aggregation endpoint, so totals are built in the browser from up to 50 pages of 100 operations. If a period has more, the page says the figures are incomplete.

### Operations (`/operations`)
- Paginated list (20 per page) of your income and expenses: date, title, note, amount in its own currency and in USD.
- Filter by type (all, income, expense) and by date range. Filters and page live in the URL, so a filtered view can be bookmarked or shared.
- Add, edit and delete operations. Fields: type, title, amount, currency, date and an optional note.
- The form previews the USD amount and the rate that will be stored. Editing keeps the original rate unless the currency changes, in which case the form warns that today's rate will replace it.
- If no currencies exist yet, adding is disabled and the page points to the Currencies page.

### Currencies (`/currencies`)
- List of currencies with code, symbol, name and rate (units per 1 USD).
- Administrators can add, edit and delete currencies. Deleting a currency that operations still use fails, and the page explains why.

### Products (`/products`)
- Paginated product catalogue (20 per page) with image, category, price and stock ("Out of stock" at zero).
- Search (debounced) on title and description, filter by category, and sort by newest, oldest, price or name. All kept in the URL.
- Administrators can add, edit and delete products: title, description, price, stock, category and optional image URLs with previews.

### Categories (`/categories`)
- List of product categories with optional image.
- Administrators can add, edit and delete categories. A category that still has products cannot be deleted.

### Users (`/users`, administrators only)
- List of all users with role and join date, searchable by name or email.
- Add a user (name, email, password, role), edit a user (name, email, phone, avatar URL, role) or delete one.
- Administrators cannot delete their own account or change their own role.

### Sign in and register (`/login`, `/register`)
- Email and password sign-in; registration with name, email and password, which signs you in straight away.
- After sign-in you return to the page you were sent from (`?next=`). Only paths on this site are accepted, so the login page cannot be used as an open redirect.

### Shell
- Sidebar navigation (the Users link shows only for administrators), user menu with sign-out, and a light/dark theme toggle. Without an explicit choice the theme follows the system setting.

## Auth and the API proxy

The browser never talks to Dinar-api directly and never sees a token. All calls go to route handlers in this app (a backend-for-frontend):

| Route | Purpose |
|---|---|
| `POST /api/auth/login` | Validates input, calls the API's `/auth/login`, stores the session in cookies |
| `POST /api/auth/register` | Calls `/auth/register`, then logs in to get a refresh token, and stores the session |
| `POST /api/auth/logout` | Tells the API to log out (best effort) and clears the cookies |
| `GET /api/auth/session` | Returns the signed-in user's display fields, or 401 |
| `POST /api/admin/users` | Creates a user as an administrator (see below) |
| `GET/POST/PATCH/DELETE /api/dinar/[...path]` | Forwards the request to the same path under `DINAR_API_URL` |

**Session cookies.** Login stores three httpOnly, `SameSite=Lax` cookies (`Secure` in production):

- `dinar_at` – the access token, living as long as the token itself.
- `dinar_rt` – the refresh token.
- `dinar_user` – the user's id, name, email and role, for display (the API has no "me" endpoint).

The refresh and user cookies live as long as the refresh token. A separate, script-readable `dinar_theme` cookie holds only `light` or `dark`.

**The proxy.** `/api/dinar/*` adds the access token as a `Bearer` header and forwards the method, body and query string. If the API answers 401 (usually an expired access token), it calls `/auth/refresh` once, stores the new access token and replays the request. If that fails too, it clears the session; the client then reloads to `/login?next=...`, which also drops any cached data. A 403 is passed through unchanged. The proxy refuses `auth/*` paths (so tokens are never returned to the browser) and `.` or `..` segments (so a request cannot escape the `/api/v1` prefix).

**Routing guard.** `proxy.ts` (Next.js 16's replacement for middleware) only decides where to send people: no refresh cookie means a redirect to `/login`, a signed-in user visiting `/login` or `/register` goes to `/`, and non-administrators are sent away from `/users`. It is not a security boundary; the API verifies the token on every request.

**Creating users.** `POST /api/admin/users` registers the account through the API's `/auth/register` and, if the new user should be an administrator, promotes it with a second `PATCH /users/:id` made with the current admin's token. It checks the caller's role from the refresh token first.

## Tech stack

- [Next.js](https://nextjs.org) 16 (App Router, route handlers) with React 19 and TypeScript
- [Tailwind CSS](https://tailwindcss.com) 4
- [TanStack Query](https://tanstack.com/query) for data fetching and caching
- [React Hook Form](https://react-hook-form.com) and [Zod](https://zod.dev) for forms and validation of both input and API responses
- [Recharts](https://recharts.org) for the cash-flow chart
- Poppins, self-hosted through `@fontsource/poppins`
- [Vitest](https://vitest.dev), Testing Library and jsdom for tests; ESLint for linting

## Getting started

### Prerequisites

- Node.js (a version supported by Next.js 16, i.e. 20.9 or newer) and npm
- An account on a Dinar API, or use the bundled mock API (see below)

### Environment variables

Copy the example file:

```bash
cp .env.example .env.local
```

| Variable | Used by | Purpose |
|---|---|---|
| `DINAR_API_URL` | app (server only) | Base URL of the Dinar API, including the `/api/v1` prefix. Defaults to `https://dinar-api-rust.vercel.app/api/v1` if unset. |
| `MOCK_API_PORT` | `scripts/mock-api.mjs` | Port of the mock API. Default `4010`. |
| `MOCK_ACCESS_TTL` | `scripts/mock-api.mjs` | Access-token lifetime in seconds. Default `900`. |
| `MOCK_LATENCY` | `scripts/mock-api.mjs` | Delay added to each mock response, in ms. Default `250`. |

No secrets are needed: the app only stores tokens that the API issues.

### Run

```bash
npm install
npm run dev        # http://localhost:3000, against DINAR_API_URL
```

### Run against the mock API

```bash
npm run dev:mock   # mock API on :4010, dashboard on http://localhost:3001
```

The mock API keeps everything in memory and resets on restart. It seeds a few currencies, categories, products and sample operations. Any email and password signs in; an email starting with `admin` gets the administrator role.

### Build

```bash
npm run build
npm start
```

## Scripts

| Script | Command | What it does |
|---|---|---|
| `dev` | `next dev` | Start the development server |
| `build` | `next build` | Production build |
| `start` | `next start` | Serve the production build |
| `lint` | `eslint` | Lint the project |
| `test` | `vitest run` | Run the test suite once |
| `test:watch` | `vitest` | Run tests in watch mode |
| `typecheck` | `tsc --noEmit` | Type-check without emitting |
| `dev:mock` | `node scripts/dev-mock.mjs` | Start the mock API and a dashboard wired to it on port 3001 |

Tests are split into two Vitest projects: `logic` (`lib` and `app` `*.test.ts`, Node environment) and `ui` (`*.test.tsx`, jsdom).

## Project structure

```
.
├── app/
│   ├── (app)/                 # Signed-in pages, with sidebar and header
│   │   ├── page.tsx           # Overview
│   │   ├── operations/
│   │   ├── currencies/
│   │   ├── products/
│   │   ├── categories/
│   │   └── users/             # Administrators only
│   ├── (auth)/                # /login and /register
│   ├── api/
│   │   ├── auth/              # login, logout, register, session
│   │   ├── admin/users/       # Create a user
│   │   └── dinar/[...path]/   # Proxy to the Dinar API
│   ├── layout.tsx
│   └── globals.css
├── components/
│   ├── auth/  categories/  currencies/  operations/  overview/  products/  users/
│   ├── shell/                 # Sidebar, user menu, theme toggle
│   └── ui/                    # Buttons, fields, dialogs, table, pagination...
├── lib/
│   ├── analytics/             # Date ranges, totals, chart buckets
│   ├── api/                   # TanStack Query hooks per resource
│   ├── client/                # Fetch wrapper and error handling
│   ├── schemas/               # Zod schemas for inputs and API responses
│   ├── server/                # Session cookies, JWT decoding, proxy forwarding
│   └── ...                    # Money, dates, filters, theme, nav
├── scripts/
│   ├── mock-api.mjs           # In-memory stand-in for the Dinar API
│   └── dev-mock.mjs           # Runs the mock API and the dashboard together
├── docs/                      # Design notes
├── proxy.ts                   # Route guard (redirects only)
├── next.config.ts
└── vitest.config.mts
```

## Deployment

The app is deployed on [Vercel](https://vercel.com) at https://dinar-web-xi.vercel.app. To deploy your own copy, import the repository into Vercel and set `DINAR_API_URL` if you point it at an API other than the default. No other configuration is needed.

## Related repositories

- [Dinar](https://github.com/AbdulrahmanAlkhawwam/Dinar) – Flutter Android app
- [Dinar-api](https://github.com/AbdulrahmanAlkhawwam/Dinar-api) – NestJS backend
- [Dinar-landing-page](https://github.com/AbdulrahmanAlkhawwam/Dinar-landing-page) – landing page
