# The results site

A Vite + React (shadcn/ui) single-pager served by a Cloudflare Worker with
static assets. Data is generated at build time from the committed measurements —
nothing on the site is hand-copied: prompts render from `eval/deno/prompts.ts`,
provider labels from `eval/deno/providers.ts`, rows from `results/*.json`, and
the recommendation card from `docs/recommendation.json`.

## Tasks (Deno only — no npm, no node)

```bash
deno install        # one-time bootstrap: materialise node_modules via Deno's npm compat
deno task data      # results/*.json -> site/{src,public}/data/results.json (tools/build_data.ts)
deno task dev       # data + vite dev server (with the live refresh monitor)
deno task build     # data + vite build (output in dist/, gitignored)
deno task check     # deno check: tools, worker and the harness entrypoints
deno task deploy    # build + wrangler deploy -> https://translation-comparison-en-id.bevry.workers.dev
```

## Layout

- `src/` — the SPA. `lib/data.ts` loads the generated dataset; `components/`
  renders the run tables (quality / token-survival toggle), category chrF, the
  recommendation card, prompts and dialogs.
- `tools/` — the data pipeline (`build_data.ts`) plus the single sources it
  joins (`models.ts` canonical-model collapse rules, `pricing.ts` list prices).
- `worker/index.ts` — the Worker: static assets for humans, JSON routes for
  agents (`/index.json`, `/runs/<label>.json`, `/survival/<dir>.json`,
  `/llms.txt`).
- `public/` — served verbatim: `llms.txt` (the agent map), icons, and the
  generated `data/` payloads.

Generated files (`src/data/results.json`, `public/data/`) are gitignored — run
`deno task data` after any new measurement; `deno task deploy` does it as part
of the build.
