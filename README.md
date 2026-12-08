# Indonesian ⇄ English: free/local model exploration + benchmark harness

A survey of AI models for translation between Indonesian (`id`) and English
(`en`): local Ollama and Hugging Face NMT models plus the hosted gateways —
**OpenRouter, DeepSeek official, Cline (free promotions), QwenCloud, Cloudflare
Workers AI** (the deployment target) and **Kagi Translate**. A small Deno
harness scores the models.

- 📊 **[docs/model-survey.md](docs/model-survey.md)** — the survey: candidates,
  licences, published quality, hardware sizing, runtimes, evaluation options and
  the measured results from this repo. It now covers all nine translation roots
  in the [Democratic AI](https://democratic-ai.bevry.me) catalogue, including
  Hy-MT3-30B-A3B and its 1.8B/7B siblings.
- 🇮🇩 **[docs/indonesian-notes.md](docs/indonesian-notes.md)** —
  linguistic/pipeline checklist (register, reduplication, `-nya`, numbers,
  entities, do-not-translate lists).
- 🌐
  **[the results site](https://translation-comparison-en-id.bevry.workers.dev)**
  — the canonical rendered results: per-direction run tables (Quality | Token
  survival toggle), category chrF, the current model recommendation, and the
  verbatim prompts — served from a Cloudflare Worker; data generated at deploy
  time by `cd site && deno task data` from the committed results.
- 📖 **[results/README.md](results/README.md)** — how to interpret the results
  (comparability rules, field dictionary) and how to replicate a run. Read it
  before reasoning about the numbers.

## Quick start

```bash
# 1. optional local models (all free)
ollama pull translategemma:4b        # Google TranslateGemma 4B, ~3.3 GB, needs no HF account
# Hy-MT2-1.8B can be registered into Ollama from a local GGUF (see docs/model-survey.md)

# 2. build the test set (testset-v2: FLORES-101 devtest + Tatoeba + curated probes, 78 segments per direction)
deno run -A eval/deno/build_testset.ts --flores 20 --tatoeba 40 --flores-enid 20 --tatoeba-enid 44 \
  --out data/testset-v2.jsonl

# 3. run any backend
deno run -A eval/deno/run_eval.ts --backend ollama --model translategemma:4b \
  --prompt-style translate_gemma --src id --tgt en --name translategemma-4b

# 4. or run the hosted sweeps (OpenRouter + DeepSeek + Cline free legs, and QwenCloud + Cloudflare + Kagi; needs .env)
bash scripts/run-providers.sh all both           # off-QwenCloud sweep; add `masked` for survival
bash scripts/run-cloud.sh all

# 5. rebuild the site data (site/{src,public}/data/results.json) and deploy
cd site && deno task deploy
```

`scripts/run-bench.sh` runs whichever local Ollama models are pulled and skips
the rest.

## What the harness does

| file                                | purpose                                                                                                                                                                                                                                                                                                |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `eval/deno/build_testset.ts`        | builds `data/testset-v2.jsonl` from FLORES-101 devtest (HF datasets-server), Tatoeba (OPUS) and `data/curated.jsonl` — deterministic via the CPython-exact MT19937 port (`eval/deno/mt19937.ts`)                                                                                                       |
| `eval/deno/build_masked_testset.ts` | builds `data/masked.jsonl`: 10 name-heavy segments per direction with production-style masking — every name wrapped in `[[index]]` bracket markers (the 2026-09-29 identity-spike scheme; the private-use-token era is archived), longest-form-first glossary, exactly patipeaceplace's `protectTerms` |
| `eval/deno/run_eval.ts`             | the benchmark harness: runs a backend over one direction, scores it, dumps every source/reference/hypothesis to `results/*.json`; holds the one-benchmark run lock; per-request timeout with transient-failure retry                                                                                   |
| `eval/deno/prompts.ts`              | the verbatim prompt templates — the single source the site renders                                                                                                                                                                                                                                     |
| `eval/deno/providers.ts`            | the provider manifest: gateway labels, endpoints, key env vars, reasoning switches — one source for the harness, the site data and the replication recipes                                                                                                                                             |
| `eval/deno/metrics.ts`              | corpus chrF / chrF++ / BLEU + per-sentence chrF — a faithful port of sacrebleu 2.x, verified like-for-like against the python-era rows                                                                                                                                                                 |
| `eval/deno/token_survival.ts`       | scores masked-set runs: did every `[[n]]` marker survive, was anything renumbered or left behind, and does every name round-trip after restoration; writes `results/token-survival.json`                                                                                                               |
| `eval/deno/spike_identity.ts`       | the identity spike: which mask scheme survives which provider (see `docs/identity-spike.md`)                                                                                                                                                                                                           |
| `site/tools/build_data.ts`          | renders `results/*.json` + the survival matrix + `docs/recommendation.json` + the prompt catalogue into `site/{src,public}/data/results.json` for the results site                                                                                                                                     |
| `scripts/run-bench.sh`              | builds the test set, runs every pulled local Ollama model, regenerates the site data                                                                                                                                                                                                                   |
| `scripts/run-cloud.sh`              | runs the QwenCloud + Cloudflare Workers AI + Kagi Translate sweeps in both directions, then refreshes the results-site data                                                                                                                                                                            |
| `scripts/run-providers.sh`          | runs the off-QwenCloud provider sweep (OpenRouter + DeepSeek official + Cline free legs, plain or `masked`) in both directions, then refreshes the results-site data                                                                                                                                   |

Design choices worth knowing:

- **Deno-only**: the harness, the site pipeline and the Worker are TypeScript
  run with Deno; npm dependencies (the Cloudflare SDK, fflate, vite, wrangler)
  run through Deno's npm compatibility. There is no python and no node source
  here.
- **prompt-style per family**: `translate_gemma` uses Google's published
  evaluation prompt, `hymt2` uses Tencent's instruction wording, `generic` for
  general LLMs, `none` for dedicated NMT, `engine` mirrors the production
  translator's request shape (a translation-engine system instruction plus the
  raw source text as the user message — the exact contract of patipeaceplace's
  `glmTranslate`), and `engine-preserve` adds an explicit
  keep-the-`[[n]]`-markers-verbatim clause for masked segments.
- **temperature 0, sequential per-segment**: hosted rows time one network round
  trip per segment against already-warm models; local Ollama rows time local
  inference, where the first segment may include model load.
- **per-category chrF**: aggregate scores hide exactly the failures that matter
  (idioms, numbers, do-not-translate entities), so scores are also grouped by
  category.
- **one benchmark at a time**: the harness takes a run lock (see below) so a
  second sweep fails fast instead of stacking gateways and models.

## Run lock

Every run through `eval/deno/run_eval.ts` holds a single-benchmark lock
(`/tmp/indonesian-mt-bench.lock`, override with `MTBENCH_LOCK`). A second
concurrent run fails fast with a pointer to the running pid instead of stacking
another model or gateway on top of one. Stale locks (dead pid or >3 h old) clear
automatically. The hosted backends load no model on this machine, so there is no
RAM fit check — the lock still applies.

Server-side, start Ollama with
`OLLAMA_MAX_LOADED_MODELS=1 OLLAMA_NUM_PARALLEL=1` so it can never hold two
models at once (these are read at server startup only).

## Hosted providers (Cloudflare Workers AI + Kagi Translate + Qwen-MT + off-QwenCloud gateways)

The hosted backends load no model on this machine, so the single-run lock is
their only guard.
`bash scripts/run-cloud.sh [cloudflare|kagi|qwen|qwen-chat|glm|replacement|both|all] [id-en|en-id|both]`
runs each provider's sweep in both directions and refreshes the results-site
data.

- `qwen` — the `qwen-mt` dedicated translation family through
  `translation_options`.
- `qwen-chat` — regular QwenCloud chat models (`qwen-flash`, `qwen3.6-flash`,
  `qwen3.5-flash` — the console-raisable-rate-limit set) through the
  compatible-mode endpoint with the production `engine` prompt.
- `glm` — the production Workers AI chat fallback (`@cf/zai-org/glm-4.7-flash`)
  through the same `engine` prompt.
- `replacement` — the qwen-mt-turbo retirement sweep in one go: `qwen-mt-flash`
  (survivor) + `qwen-mt-turbo` (retiring baseline) + the chat set + glm.

`bash scripts/run-providers.sh [openrouter|deepseek|cline|all] [id-en|en-id|both] [plain|masked]`
runs the off-QwenCloud sweep: twelve open-weight models (qwen3, glm-5,
kimi-k2.5, gemma-4, deepseek-v4 tiers, nemotron) through OpenRouter and DeepSeek
official, plus the four Cline free-promotion ids (zero-metered; no credits held
on any gateway), with gateway reasoning switches disabled where possible.
`masked` runs the same models over the masked-name set with `engine-preserve`
for token-survival scoring. OpenCode Zen is not wired: its free tier rejects
non-OpenCode clients outright, so nothing is servable via API (verified
2026-09-30).

Setup:

```bash
# .env (gitignored) — never commit these
CLOUDFLARE_API_TOKEN=...        # token with Workers AI permission
CLOUDFLARE_ACCOUNT_ID=...       # your Cloudflare account id
KAGI_SESSION=...                # the kagi_session cookie of translate.kagi.com
KAGI_CLIENT_REPO=/path/to/kagi-translate-client   # clone of bevry-vibes/kagi-translate-client
QWENCLOUD_API_KEY=...           # QwenCloud MaaS API key (maas.qwencloudapi.com)
OPENROUTER_API_KEY=...          # openrouter.ai key (the off-QwenCloud sweep)
DEEPSEEK_API_KEY=...            # api.deepseek.com key (the off-QwenCloud sweep)
CLINE_API_KEY=...               # api.cline.bot key (free-promotion ids only)

# one-time bootstrap: materialise node_modules with deno (no npm, no node)
cd site && deno install
```

Direct runs:

```bash
# Cloudflare Workers AI (NMT shape, official `cloudflare` SDK through Deno's npm compat)
deno run -A eval/deno/run_eval.ts --backend cloudflare --model '@cf/meta/m2m100-1.2b' \
  --prompt-style none --src id --tgt en --name cf-m2m100-1.2b

# Kagi Translate through bevry-vibes/kagi-translate-client (uv runtime; deno available via --kagi-runtime deno)
deno run -A eval/deno/run_eval.ts --backend kagi --kagi-runtime python \
  --prompt-style none --src id --tgt en --name kagi

# Qwen-MT dedicated translation models on QwenCloud MaaS
deno run -A eval/deno/run_eval.ts --backend qwen --model qwen-mt-flash \
  --prompt-style none --src id --tgt en --name qwen-mt-flash

# QwenCloud chat models through the production `engine` prompt (raisable rate limits)
deno run -A eval/deno/run_eval.ts --backend openai --model qwen-flash \
  --base-url https://maas.qwencloudapi.com/compatible-mode/v1 \
  --api-key "$QWENCLOUD_API_KEY" --prompt-style engine --src id --tgt en --name qwen-flash

# Workers AI chat fallback (glm-4.7-flash), production request shape
deno run -A eval/deno/run_eval.ts --backend cloudflare-chat --model '@cf/zai-org/glm-4.7-flash' \
  --prompt-style engine --src id --tgt en --name glm-4.7-flash

# Token survival on masked names: does the model eat private-use placeholders?
deno run -A eval/deno/build_masked_testset.ts
deno run -A eval/deno/run_eval.ts --backend qwen --model qwen-mt-lite \
  --prompt-style none --testset data/masked.jsonl --src id --tgt en --name qwen-mt-lite-masked
deno run -A eval/deno/token_survival.ts   # scores every masked run into results/token-survival.json

# OpenRouter model through the production `engine` prompt (reasoning disabled, capped
# completions so the credit preflight passes; results labelled or-*)
deno run -A eval/deno/run_eval.ts --backend openai --model qwen/qwen3-235b-a22b-2507 \
  --base-url https://openrouter.ai/api/v1 --api-key "$OPENROUTER_API_KEY" \
  --chat-kwargs-json '{"reasoning":{"enabled":false}}' --max-tokens 1024 \
  --prompt-style engine --src id --tgt en --name or-qwen3-235b-a22b-2507
```

## The results site

`site/` is a Vite + React + shadcn/ui single-pager served by a Cloudflare Worker
with static assets. Rebuild and redeploy:

```bash
cd site && deno task deploy   # deno task data -> vite build -> wrangler deploy
```

Live at **https://translation-comparison-en-id.bevry.workers.dev** (Workers with
static assets + a small JSON API: `/index.json`, `/runs/<label>.json`,
`/survival/<dir>.json`, `/llms.txt` — for agents; see `site/worker/index.ts`).

Notes:

- **Workers AI sweep** lists every model Cloudflare tags "Translation" that
  serves Indonesian — currently only `@cf/meta/m2m100-1.2b`.
  `@cf/ai4bharat/indictrans2-en-indic-1B` is also tagged Translation but covers
  English and the 22 Indic languages; for Indonesian it silently returns Hindi,
  so it is excluded (see the survey for details).
- **Qwen sweep** drives the `qwen-mt` text-translation family
  (`qwen-mt-plus/-turbo/-flash/-lite`) through the OpenAI-compatible endpoint
  with `translation_options`. The LiveTranslate models on the same host are
  realtime and audio-input-only — the offline sibling
  `qwen3.8-livetranslate-flash` does not exist on the API — so they cannot join
  a text benchmark (details in the survey). The **qwen-chat sweep** drives
  regular QwenCloud chat models through the same endpoint's compatible mode with
  the production `engine` prompt; the chat ids accept console rate-limit raises
  where the `qwen-mt` family does not.
- **Cost**: Workers AI bills in neurons; the free tier grants 10,000/day. One
  78-segment m2m100 run costs well under 1,000 neurons. Kagi Translate usage
  draws on your Kagi account's translate allowance (check
  `kagi-translate credits`). Qwen-MT bills per token on your QwenCloud account;
  a full sweep costs cents.
- **Latency semantics**: hosted rows time one network round trip per sentence
  against already-warm models, so compare their `s/segment` against local rows
  accordingly.
- **AI Gateway vs Workers AI**: Workers AI is the inference platform; AI Gateway
  is an optional proxy in front of any provider that adds analytics, caching,
  rate limiting and fallbacks. Direct Workers AI calls need no gateway.

## Requirements

- [Deno](https://deno.com) — the only runtime: the harness, the site pipeline
  and the deploy tasks are TypeScript run with Deno (npm tooling runs through
  Deno's npm compatibility; there is no python and no node source here).
- `ollama` only if you want the local LLM backends.
- Hosted: the provider keys in the gitignored `.env` (Cloudflare, Kagi + a local
  clone of
  [bevry-vibes/kagi-translate-client](https://github.com/bevry-vibes/kagi-translate-client),
  QwenCloud, OpenRouter, DeepSeek, Cline).
- The curated set in `data/curated.jsonl` has hand-written references. Treat
  them as a starting point for your own review, not as gold standard. Replace
  them with references from your domain before you make decisions.

<!-- LICENSE/ -->

## License

Unless stated otherwise all works are:

- Copyright &copy; [Benjamin Lupton](https://balupton.com)

and licensed under:

- [Reciprocal Public License 1.5](http://spdx.org/licenses/RPL-1.5.html)

<!-- /LICENSE -->
