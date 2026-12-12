---
description: "USE WHEN: Always. Where code lives in src/, feature boundaries and import rules."
---

# Architecture

## Folder tree

Create folders only from this tree.

```text
src/
<!-- nextjs:start -->
├── app/                 # routes only
<!-- nextjs:end -->
<!-- tanstack:start -->
├── routes/              # routes only
<!-- tanstack:end -->
├── features/<feature>/  # api, components, constants, helpers, hooks, icons,
│                        # schemas, server, stores, types
<!-- nextjs:start -->
│                        # actions (Server Actions)
<!-- nextjs:end -->
├── components/          # layout, shared, ui
<!-- nextjs:start -->
<!-- i18n:start -->
├── i18n/
<!-- i18n:end -->
<!-- nextjs:end -->
<!-- i18n:start -->
├── messages/            # one JSON file per locale
<!-- i18n:end -->
├── server/              # shared server-only clients: database, auth, session, cache, API
├── assets/  config/  constants/  helpers/  hooks/  lib/
├── providers/  schemas/  stores/  styles/  test/  types/
└── env.ts
```

## Features

- A feature owns one business domain. Name it after its entity as a plural noun (`users`, `projects`), or after the capability when there is no single entity (`auth`, `billing`).
- Before creating a file, name the entity it belongs to. If no feature has that name, create one.
- A query belongs to the feature of the entity it returns.
- A page is not a feature: route files compose features. A list and a detail page of one entity share a feature. A screen with its own data is a feature named after that data (`analytics`), not after the page.
- Never name a feature after a page or a layer: `dashboard`, `home`, `app`, `main`, `common`, `core`.

## Placement

- Code starts in `features/<feature>/` and moves to the shared `src/` folders when a second feature needs it.
- A feature creates only the subfolders it needs.
- Features never import each other: share through the shared folders or compose at the route level.
- Imports flow one way: shared folders, then features, then routes. Shared folders never import features or routes.
- Route files only load data, set metadata and render feature components.
- `constants/`: static lists and config objects.
- `helpers/`: pure functions without package imports; anything importing a package goes to `lib/`.
- `lib/`: browser-safe configured library instances (`api.ts`, `query-client.ts`, `utils.ts`). A file that reads a secret, the database, cookies or request headers goes to `server/`; a library with a browser and a server client gets one file in each.
- `schemas/`: Zod schemas, the single source for API functions, forms and types.
- `assets/`: files imported by code; URL-served files go to `public/`.

## Server code

- `server/` holds code that must never reach the browser: database queries, SDKs that use secrets, session reads. Feature code goes to `features/<feature>/server/`; `src/server/` holds only clients built with secrets (database, cache, auth, API), table definitions and session helpers that two features share: no queries, no business logic.
<!-- nextjs:start -->
- Name its files `*.server.ts` and start each with `import "server-only"`.
- Only Server Components, Route Handlers, Server Actions and other `server/` files import `server/`. `api/` files, Client Components, hooks and stores never do: they run in the browser.
<!-- nextjs:end -->
<!-- tanstack:start -->
- Name its files `*.server.ts`: Start's import protection keeps them out of the client bundle. `src/server/` is not `src/server.ts`, Start's server entry.
- Only server function handlers, server routes and other `server/` files import `server/`. Components, hooks, stores and `*.api.ts` files never do.
<!-- tanstack:end -->
- `server/` never imports `api/`, components, hooks or stores.
- With its own database, the project keeps the client and every query in `server/`; nothing else imports the database client. With an external API, the api layer calls it, or `server/` does when the call needs a secret or the session. Never both for one entity.
- `server/` functions authorize the specific record and return only the fields the caller needs, never raw rows.

## Imports

- Use the `@/*` path alias; do not add others.
- Parent-relative imports (`../`) are banned; same-folder `./` is fine.
