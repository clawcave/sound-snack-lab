# Sound Snack Lab

A playful micro soundboard + beat builder where users drag-and-drop "snacks" (chips, soda fizz, candy pop, cookie crunch) onto a 16-step grid to create looping rhythms and quirky sound collages. Include a small library of built-in synthesized sounds (no uploads required), per-snack volume/pan controls, tempo control, and one-click randomize/mutate for quick inspiration. Projects can be saved/loaded from localStorage with shareable export/import as JSON, and a simple "performance" mode shows an animated grid while it plays.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
