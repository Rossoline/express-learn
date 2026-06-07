# CLAUDE.md — Authoring guide for this course

This repo is **"Express in the Small"**: a project-driven course (9 blocks, ~1.5–2 weeks)
that builds a **typed REST API** with **Express 5** + **Zod**, in strict TypeScript, run
with `tsx` and tested with the built-in **`node:test`** runner. Curriculum: [PLAN.md](./PLAN.md).

Blocks `01` and `02` are the **reference implementation** of the template below. Match
them when generating or editing any block (03–09).

## Block file layout

Every block folder `blocks/NN-name/` contains **exactly** these files:

```
blocks/NN-name/
  README.md                            # theory + the list of exercises
  src/examples.ts                      # runnable worked example (npm run play <file>)
  src/exercises.ts                     # student stubs: throw "Not implemented"
  tests/exercises.test.ts              # student-facing tests  (npm test)
  solutions/exercises.solution.ts      # reference answers
  solutions/exercises.solution.test.ts # solution check (npm run test:solutions)
```

The capstone (block 08) may use several `src/*.ts` files + an `index.ts`; mirror them
under `solutions/`.

## Conventions (follow per file)

- **`src/exercises.ts`** — each task is an `export` (function / router factory / app
  factory) with **fully annotated signatures**; the body is a stub:
  ```ts
  export function createApp(): Express {
    // TODO: build the app
    throw new Error("Not implemented");
  }
  ```
  Use `void x;` for unused params (`noUnusedParameters` is on) and a short `// TODO:` hint.

- **Typed handlers** — type Express handlers with the generics, e.g.
  `RequestHandler<{ id: string }, ResBody, ReqBody, Query>`, and derive body types from
  Zod via `z.infer`. This is a teaching goal, so be explicit.

- **Tests use `node:test` + `node:assert/strict` and real `fetch`.** Mount the app/router,
  `listen(0)` on a random port, fetch it, and `close()` in `after`:
  ```ts
  const server = app.listen(0);
  await new Promise<void>((r) => server.once("listening", () => r()));
  const { port } = server.address() as import("node:net").AddressInfo;
  // ... fetch(`http://localhost:${port}/...`) ...
  // after: await new Promise<void>((res, rej) => server.close((e) => (e ? rej(e) : res())));
  ```

- **Imports carry the `.ts` extension** (`../src/exercises.ts`); tsx resolves the file and
  tsc accepts it via `allowImportingTsExtensions`.

- **`solutions/exercises.solution.test.ts`** duplicates the cases against the solution —
  the author/CI guarantee. Excluded from `npm test` (globs only `blocks/**/tests/*.test.ts`).

- **`src/examples.ts`** — start with `export {};`. Make it runnable (it can `listen(0)`,
  fetch itself, then `close()` and exit).

- **`README.md`** — explain with small code samples and `// ❌` examples, then a numbered
  `## Exercises` list matching `src/exercises.ts`. End by pointing at `solutions/`.
  A `README.uk.md` is added later (English is source of truth).

## Verifying a block (definition of done)

```bash
npm run typecheck          # tsc --noEmit, zero errors (covers blocks/**/*.ts)
npm run test:solutions     # the reference solutions are GREEN
```

`npm test` (student run) shows the new block's exercises **failing** until implemented.

## Config / stack notes (don't regress these)

- Node **22+**; **Express 5** (`express@^5`, `@types/express@^5`); **Zod** (`zod@^3`).
- Express 5 forwards rejected promises from `async` handlers to error middleware
  automatically — no try/catch wrapper needed. Lean on this in block 07.
- `package.json` scripts: `test` / `test:solutions` (node:test globs) / `typecheck` / `play`.
- `tsconfig.json` is strict + `allowImportingTsExtensions`; `types: ["node"]` (Express
  types load on import). `esModuleInterop` is on so `import express from "express"` works.
- HTTP/server tests must `close()` in an `after` hook so the process exits. Tests that
  touch `process.env` must save/restore it.
- If a stub class/app has **given** members the throwing stubs don't call yet, reference
  them with `void x;` to keep `noUnusedLocals` (TS6133) quiet.
- Workflow: commit & push to **`dev`**; the user merges `dev` → `main`. Commits authored
  as the user alone (no Co-Authored-By / AI mention).
