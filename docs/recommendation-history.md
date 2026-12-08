# Recommendation decision log

The chronological record behind
[docs/recommendation.json](../docs/recommendation.json) (currently `updated`
2026-09-30). Newer entries are appended at the bottom; the site's recommendation
card no longer renders the log — this file is its home.

1. 2026-09-28: qwen-mt-flash recommended on plain chrF alone.
2. 2026-09-29 (morning): superseded by masked-name token survival; qwen-flash +
   engine-preserve picked as the QwenCloud interim.
3. 2026-09-29 (day): off-QwenCloud provider sweep; qwen3-235b-a22b-2507 on
   OpenRouter becomes the primary recommendation.
4. 2026-09-29 (evening): identity spike; an earlier 'destroys masked names 0/10'
   verdict for glm-4.7-flash was a harness parsing bug, and the real finding is
   that the PUA token scheme itself breaks GLM-family and nemotron tokenizers —
   ASCII brackets [[n]] fix them outright (docs/identity-spike.md).
5. 2026-09-29 (night): mask scheme migrated to [[n]]; DeepSeek (both models) and
   glm-5.3-flash pass 10/10 both directions and are reinstated pending the full
   re-sweep; the old DeepSeek disqualification was the PUA scheme plus
   1024-token truncation.
6. 2026-09-30: Cloudflare now hosts deepseek v4-flash/v4-pro; the missing
   provider legs measured within the parity band and same-model runs collapsed
   into single rows (qwen3-30b fp8 excluded); recommendation entries now carry
   list prices and the fp8 qwen3-30b joins the disqualified list.
7. 2026-09-30 (later): the 'Cline black-holes requests' note was a harness
   artifact (no request timeout, fixed); Cline reinstated with free-promotion
   legs only — all four zero-metered models pass 10/10 bracket survival both
   directions, forming a $0 emergency failover tier; OpenCode Zen confirmed
   unusable via API (free tier is app-locked).
8. 2026-09-30 (evening): re-rank. Bracket backfill via free quotas (QwenCloud
   first-party for the qwen family, all 10/10) plus the stale-figure correction
   (the previous primary's 84.66 en->id was testset-v1; the balanced-set truth
   is 73.71) — deepseek-flash becomes primary on best bracket-verified quality
   that fits the cron budget at trivial cost; qwen3-235b demotes to cost pick;
   gemma-4-31b-it, glm-5 and kimi-k2.5 drop off the site entirely (no free-quota
   verification path).
9. 2026-11-14: the eight translation roots the Democratic AI catalogue now
   records joined the candidate set; six were measured on testset-v2 through the
   harness's new `--hypotheses` path (NLLB-600M/1.3B, SeamlessM4T v2, both
   OPUS-MT directions, MADLAD-400-3B). No ranking change: the 2.3-3B NMT tier
   lands mid-field (68.2-68.8 chrF id->en, 66.1-68.0 en->id), 8.3-14.5 behind
   deepseek-flash id->en, and the 3B models run 1.0-2.0 s/segment. Two findings
   are worth keeping: MADLAD-400-3B is the only measured NMT model that passes
   10/10 bracket survival in both directions with no prompt (Apache-2.0, but
   batch/offline only — a 300-segment entry is ~9.5 minutes), and NLLB-3.3B /
   MADLAD-400-10B remain unmeasured (17.6 GB / 42.9 GB weights against a 16 GB
   machine).
10. 2026-12-08: the ninth translation root, Hy-MT3-30B-A3B (Apache-2.0, 102
    languages including Indonesian), joined the candidate set. No ranking
    change and no run: 30B-A3B is ~60 GB bf16 / ~18 GB Q4 against a 16 GB
    machine. Its official 1.8B and 7B siblings are the practical local routes
    and are the next local comparison.
