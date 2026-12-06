# NutriLog

![Actual dashboard running with explicitly synthetic fixtures](docs/screenshots/dashboard-demo.png)

A Spanish nutrition interface with real Supabase authentication and an interactive, explicitly synthetic demonstration dashboard. Built with React, TypeScript, React Router, Tailwind CSS, Recharts and Vite.

**Status:** authentication integration and dashboard prototype. Meal persistence, live nutrition lookup and AI interpretation are not implemented.

## Run

Requires Node.js 24 and npm.

```sh
npm ci
npm run dev
npm run build
npm run lint
npm test
npx playwright install chromium
npm run test:e2e
```

Copy `.env.example` to `.env.local` and configure `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` and optionally `VITE_GOOGLE_AUTH_ENABLED`. Without valid public configuration, protected routes display a pending setup state. Never put a service-role or provider secret in a `VITE_*` variable.

See [authentication setup](docs/auth-setup.md) for email confirmation, PKCE callbacks, reset links, Google OAuth and allowed redirects. Live email delivery and OAuth need a separately configured backend; browser tests use isolated responses.

## Implemented features

- Email/password and Google authentication paths, password recovery and session restoration.
- Protected routes and clearing of private UI state when the session changes.
- Accessible navigation, responsive layout and keyboard-friendly mobile menu.
- A seven-day synthetic dashboard with calorie/macronutrient arithmetic, chart selection and explicit partial/no-data states.

The dashboard uses fixed demonstration dates and fixtures. The text analysis action recognizes one sample in memory; it does not call an AI or save meals. Statistics, settings and meal screens remain incomplete.

```mermaid
flowchart LR
  Router[React Router] --> Auth[Session provider and route guard]
  Auth --> Supabase[Supabase Auth]
  Router --> Dashboard[Dashboard components]
  Fixtures[Synthetic fixtures and pure calculations] --> Dashboard
```

`src/features/` separates auth, dashboard, meals, statistics and settings. `src/lib/` contains shared configuration and date helpers. `tests/` verifies fixture arithmetic, configuration rejection, callbacks and browser flows.

## Validation and next steps

Build, lint and nine unit tests passed during the audit. React Router was updated within its declared version range to resolve npm audit findings. A large JavaScript chunk remains a build warning. Next work: backend data model with RLS, real food sources, editable meal review and persistence.

[Detailed Spanish documentation](README.es.md)
## License and credits

No new license is granted for the application code in this repository. Existing authorship and third-party notices are retained. Publishing the source does not relicense third-party components.
