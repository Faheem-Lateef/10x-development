# Architecture

This file is the only placement authority. Product facts stay in `memory-bank/`. If a new file fits no rule here, stop and ask. Do not invent a directory.

## Roots

| Path | Owns | Does not own |
|------|------|----------------|
| `src/app` | routes, layouts, `loading`, `error`, `not-found`, route handlers | business rules, authorization, queries, mutations |
| `src/domain` | pure rules and types for one concept | Next.js, React, IO, env, the clock |
| `src/server` | auth, database, mutations, queries, validation of outside input | JSX, rendering |
| `src/components` | UI used by more than one route | loading data, authorization, capacity rules |
| `public` | static files the browser fetches by URL | source |
| repo root | `package.json`, `tsconfig`, `next.config`, ESLint, `.env.example` | application source |

Create a directory when the first file needs it. Do not add empty folders at scaffold time.

## Imports

| From | May import | Must not import |
|------|------------|-----------------|
| `src/app` server modules | `src/server`, `src/domain`, `src/components` | client modules for rules or checks |
| `src/app` client modules | `src/components`, pure values from `src/domain` | `src/server`, secret env |
| `src/components` | `src/domain` pure values, other components | `src/server`, `src/app` |
| `src/server` | `src/domain` | `src/app`, `src/components`, JSX |
| `src/domain` | other `src/domain` modules | `next`, `react`, `src/server`, `src/app`, `fs`, `process.env` |

Components receive data through props. Server Components and route handlers call `src/server`. The client never decides authorization.

## Routes

- `page.tsx` loads through `src/server` and renders. It does not encode rules.
- `route.ts` checks the method, parses input, calls `src/server`, and returns the status code plus the body.
- A private segment’s `layout.tsx` calls the server auth check before rendering children.
- A screen that loads data has `loading.tsx`, `error.tsx`, an empty state, and a success state.
- `not-found.tsx` lives on the segment that can 404.
- `"use client"` only in a file that holds state or browser events. No other file starts with that directive.
- Route-only UI stays in that route’s `_components/` until a second route renders it, then it moves to `src/components`.

## Modules

- One concept, one file under `src/domain/<concept>.ts`, until a second rule needs a sibling file in that concept.
- Queries and mutations for that concept live in `src/server/<concept>.ts`.
- Tests are `<module>.test.ts` beside the domain or server module they protect. A domain test imports `src/domain` only.
- Next reserved filenames stay reserved: `page`, `layout`, `template`, `loading`, `error`, `not-found`, `route`, `default`, `middleware`.
- Every other source file is kebab-case. Exported names use domain language.
- No `Helper`, `Manager`, `Utils`, `Base`, `Impl`, or `I` prefix.
- No `index.ts` barrel.

## Env

- Secrets are read only in `src/server`. `.env.example` lists every key with an empty value.
- `NEXT_PUBLIC_` is only for a value the browser must read.
- `@/` maps to `src/`.
- There is no `pages/` router.

## Forbidden

- `src/lib`, `src/utils`, `src/helpers`, `src/services`, `src/hooks`, `src/types` as catch-alls
- A query, mutation, or auth decision written in `src/app` or a component
- Client-only authorization
- A second data-access path for the same concept
- Placeholder modules, mock data outside tests, and commented-out alternates
- A new directory or package with no current requirement that needs it

## Scaffold

When `stack.md` says the app is not created, scaffold once: Next.js App Router, TypeScript, ESLint, `src/`. Add `src/domain` and `src/server` on the first requirement that needs a rule or a mutation. After `package.json` exists, copy the installed versions into `stack.md`. Do not invent versions.

## Change

A placement change that constrains later work needs a `D-###` in `decisions.md` and an edit to this file in the same change. The tree and this file stay in agreement.
