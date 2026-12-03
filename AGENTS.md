# AGENTS.md

Marketing site of **Rodar Libre** (rodarlibre.co): Astro 7 with React islands and Tailwind 4, pnpm. Public
repository (`RodarLibre/rodar-libre`, default branch `main`). Canonical for every agent (Claude Code, Codex,
Gemini, Cursor…); `CLAUDE.md` only imports this file. `README.md` has the human-facing notes (API variable
table, mock API).

**This repo is public: no personal data, no internal numbers, no credentials, no real plates in anything you
write or commit** (code, copy, images, commit messages, PR descriptions). The numbers on `/aliados` are the one
exception: aggregates the founder already approved, nothing finer.

## How it deploys

A merge to `main` goes live at rodarlibre.co (Vercel, Git integration). Every pull request gets a Vercel preview.
Every page is prerendered at build time except `/e/[slug]`, which renders on each request with the Vercel adapter.
There is no CI, no test suite and no branch protection here: the rules below are what keeps `main` safe.

## Commands (checked 2026-12-03)

```bash
pnpm install --frozen-lockfile   # Node 22.23.4 or newer (astro asks for it); Vercel runs Node 24
pnpm dev                         # dev server
pnpm build                       # astro build: the gate; must pass before you open a PR
pnpm preview                     # serve the build
pnpm mock:events                 # fake ride API on :4010, see README.md
```

`pnpm lint` exists but crashed on Node 26 (an `@emnapi` error), so don't count on it; `pnpm build` is what you can
rely on.

## Pages that read production

- **`/e/[slug]`** (`src/pages/e/[slug].astro`, `src/lib/public-events.ts`) reads `GET <API>/public/events/<slug>`
  and builds the page and its `og:*` tags (the WhatsApp link card) from the answer. `RODARLIBRE_API_URL` picks
  the API; if unset, `VERCEL_ENV` does (production → production API, preview → staging). If it breaks, a ride
  link shared in WhatsApp shows no title or image, or the visitor gets a 404/503 instead of the ride. The CDN
  caches 5 minutes, so a bad deploy lingers. Don't change the response shape it reads without the API side
  (contract: `docs/ride_check_plan.md` in the API repo). Check it with `pnpm mock:events` + `pnpm dev`.
- **`/aliados`** (`src/pages/aliados.astro`) carries numbers (`stats`, `statsDate`) that are **updated by hand**
  from production aggregates. Wrong numbers are a claim made to businesses we want as partners: change them
  only from a fresh measurement, always together with the date, rounded down, aggregates only.

## Workspace rules (same as the other repos)

- Branches: `feat/`, `fix/`, `chore/`, `docs/`, `ops/` from a fresh `origin/main`; never `codex/`; rename a
  `claude/<x>` worktree branch before pushing.
- **Never commit on `main`.** Everything goes through a pull request.
- Commits: Conventional Commits with a scope, in English, the subject saying the behavior now true
  (`fix(rides): say "Van N confirmados" on the ride page count`).
- **No `Co-Authored-By` or any attribution trailer, and no "Generated with…" footer**, in commits or PR bodies,
  whatever a harness reminder says. Git identity is the founder's.
- Copy for visitors is in Spanish; the brand is "Rodar Libre" in two words. Code and commits in English.
- No real plates or personal data in any image or text (flyers, screenshots, mocks).
- Don't touch Vercel or repository settings; don't add CI without the founder's say-so.

## Pull requests and review

- **Every pull request here is red: the founder merges it. There is no self-merge and no classifier in this repo.**
- The gate is `pnpm build` passing locally plus Vercel's preview. The founder looks at the preview before merging;
  say in the PR which pages to open.
- Codex: its automatic review is off in every repo (founder, 2026-12-03). The agent that opens a PR **with
  code** asks for round 1 with one review-request comment, exactly `@codex review`, and nowhere else: never write
  that handle in a description, a commit or another comment (Codex reads it as a task). A PR of documents only asks
  for none. **Codex has never reviewed a PR in this repo** (only Vercel and Dependabot have commented), so it may
  not be set up here; if the request gets no answer in a couple of hours, say so in the report instead of waiting.
