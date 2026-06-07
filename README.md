# Express in the Small 🚂

> Build a real, **typed REST API** with **Express 5** the hands-on way: 9 **test-driven**
> blocks in strict TypeScript, validated with **Zod**, tested with Node's built-in
> `node:test` runner. ~1.5–2 weeks.

[![Node 22+](https://img.shields.io/badge/Node-22%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express 5](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Zod](https://img.shields.io/badge/validation-Zod-3E67B1)](https://zod.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Use this template](https://img.shields.io/badge/Use%20this%20template-2ea44f?logo=github&logoColor=white)](https://github.com/Rossoline/express-learn/generate)

You don't read about Express — you implement routes, middleware, and handlers, make failing
tests pass, and **type every handler properly**. From block 05 you build a REST API for a
simple domain (**tasks / notes / bookmarks**), in memory, growing to a capstone.

> 🧩 Third in a series:
> **[TypeScript in a Month](https://github.com/Rossoline/typescript-learn)** ·
> **[Node.js in a Month](https://github.com/Rossoline/node-learn)** · **Express in the Small**.

## Why this course

- 🧪 **Test-driven** — every block ships failing tests; you make them green by hitting a
  real app with `fetch`.
- 🔒 **Strict TypeScript** — typed handlers via `RequestHandler<Params, ResBody, ReqBody,
  Query>` and Zod-inferred types.
- 🧱 **Express 5** — modern routing and **automatic async error handling**.
- ✅ **Verified solutions** — every reference answer is itself tested
  (`npm run test:solutions`).
- 🛠️ **Project-driven** — fundamentals lead into a multi-resource REST API.

## Quick start

```bash
git clone https://github.com/Rossoline/express-learn.git
cd express-learn
npm install            # Node 22+ required
npm test               # most fail until you solve the exercises
npm run typecheck
```

Work a block, then run just its tests:

```bash
node --import tsx --test "blocks/01-getting-started/tests/*.test.ts"
npm run play blocks/01-getting-started/src/examples.ts
```

## Curriculum

The full plan is in **[PLAN.md](./PLAN.md)**.

| Part | Blocks |
|------|--------|
| Fundamentals | 01 Getting Started · 02 Routing · 03 Middleware & lifecycle · 04 Request & Response (typed handlers) |
| REST · validation · errors | 05 REST & the tasks resource · 06 Validation with Zod · 07 Error handling |
| Project | 08 Multi-resource API (capstone) · 09 Testing & polish *(stretch)* |

## What's in each block

```
blocks/NN-topic/
├── README.md          # the topic explained, with examples and the exercise list
├── src/examples.ts    # a runnable worked example
├── src/exercises.ts   # practice tasks with // TODO stubs — your job
├── tests/             # node:test tests (real fetch) — make them pass
└── solutions/         # reference solutions (try the exercises first!)
```

## Scripts

| Command | What it does |
|---------|--------------|
| `npm test` | Run every block's tests. |
| `npm run typecheck` | Type-check the whole project. |
| `npm run test:solutions` | Verify the reference solutions all pass. |
| `npm run play <file>` | Run any `.ts` file with `tsx`. |

If this helped you learn Express, please ⭐ the repo. **Happy routing!** 🚂
