# 📅 The Plan (~1.5–2 weeks)

**Goal:** Build a real, typed **REST API** with Express 5 — routing, middleware, the
request/response lifecycle, REST design, validation with Zod, and proper error handling —
with handlers typed correctly throughout.

**Assumptions:** You know TypeScript and Node basics (see the sibling
[TypeScript in a Month](https://github.com/Rossoline/typescript-learn) and
[Node.js in a Month](https://github.com/Rossoline/node-learn) courses). **Node 22+**.

**Pace:** ~1 block per study day (~2–3 hours). Block 09 is optional/stretch, so the course
flexes between 1.5 and 2 weeks.

**How to measure progress:** A block is "done" when `npm test` passes for it and
`npm run typecheck` is clean. Commit after every block.

**The running project:** from block 05 onward you build a REST API for a simple domain
(**tasks → notes → bookmarks**), kept **in memory**, accreting features each block until
the block 08 capstone.

---

## Part 1 — Express fundamentals

### Block 01 — Getting Started
- What Express is; `express()`, a first route, `res.json`, `app.listen`.
- Running with `tsx`; your first `node:test` hitting the app with `fetch`.
- **Exercises:** an app with `GET /` and `GET /health`.

### Block 02 — Routing
- Route methods; route params (`:id`); query strings; `express.Router`.
- Organizing routes; mounting a router.
- **Exercises:** a `Router` with a param route, a query route, and a method route.

### Block 03 — Middleware & the request/response lifecycle
- What middleware is; `app.use`; `next()`; ordering; built-ins (`express.json()`).
- Writing custom (and parameterized) middleware.
- **Exercises:** a custom middleware + an app that uses `express.json()` and echoes a body.

### Block 04 — Request & Response (typed handlers)
- `req.params` / `req.query` / `req.body`; `res.status` / `res.json`; status codes.
- **Typing handlers** with `RequestHandler<Params, ResBody, ReqBody, Query>`.
- **Exercises:** typed `GET /users/:id` and `POST /users` with correct statuses.

---

## Part 2 — REST, validation, errors

### Block 05 — REST design & your first resource
- REST conventions: collections vs items, verbs, status codes (200/201/204/404).
- Build the **tasks** resource as an in-memory CRUD router.
- **Exercises:** `GET/POST /tasks`, `GET/DELETE /tasks/:id` over an in-memory store.

### Block 06 — Validation with Zod
- Zod schemas; `parse` vs `safeParse`; validating body/params/query.
- A reusable **validation middleware**; inferring types with `z.infer`.
- **Exercises:** a task schema, a `validateBody(schema)` middleware, a guarded `POST`.

### Block 07 — Error handling
- Express error middleware `(err, req, res, next)`; **Express 5 async errors**.
- Custom `HttpError`, a centralized handler, a `404` handler, mapping errors to statuses.
- **Exercises:** `HttpError`, an `errorHandler`, a `notFound`, and an app that uses them.

---

## Part 3 — The project

### Block 08 — Multi-resource API (capstone)
- A generic in-memory `Store<T>`; routers for **tasks / notes / bookmarks**; Zod
  validation and the error handler wired into one composed app; a barrel `index.ts`.
- **Deliverable:** all three resources with full CRUD, validated, all tests green.

### Block 09 — Testing & polish *(optional / stretch)*
- Testing the API end-to-end; a request-logging middleware; typed app config.
- **Exercises:** a logging middleware (recorded for assertions) and a config loader.

---

## After the course
You'll be ready for: persistence (swap the in-memory store for a DB), auth middleware,
Fastify/Nest, and shipping a real service. Keep `strict` on, type your handlers.
