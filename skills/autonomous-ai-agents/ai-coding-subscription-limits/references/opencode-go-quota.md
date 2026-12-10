# OpenCode Go / Zen quota & free-tier reference

Referenced by the `Go adaptive monitor` cron. (Original path had gone missing — recreated 2026-11-28.)

## Placement rules
- Free models work ONLY on `https://opencode.ai/zen/v1` — never on `zen/go/v1`.
- Fallback config lives in `fallback_providers.*` (~/.hermes/config.yaml). Change only via
  `hermes config set fallback_providers.model <m>`; provider stays `opencode-go`,
  base_url stays `https://opencode.ai/zen/v1`, key_env stays `OPENCODE_GO_API_KEY`.
- Rate tables are the `GO_RATES` dicts (4-tuple: $/1M input, output, cache-read, cache-write) in
  BOTH `~/.hermes/scripts/token_usage_report.py` and `~/.hermes/scripts/morning_context.py`.
  Keep them in sync; mark guessed prices with `# GUESS`.
- Probes: `curl` with a browser User-Agent (python urllib gets HTTP 403). Free SKUs typically answer
  `429 FreeUsageLimitError` ("Free usage limit reached") when the account-wide free quota is exhausted —
  that is account-level, not per-model.

## Free-tier preference order (monitor)
nemotron-3-ultra-free > hy3-free > nemotron-3.5-lightning-free > deepseek-v4-flash-free >
mimo-v2.5-free > laguna-s-2.1-free

## Addendum
- **2026-11-28** — Catalog churn, no action possible:
  - `free=`: `tidepool-alpha-free` removed (also gone from zen/v1); `seaglass-alpha-free` added
    (zen/v1 + free tier only, no paid sibling) → priced $0/# GUESS in both GO_RATES.
  - `paidN=`: `hungerg-free` added, but it appears ONLY on `zen/go/v1` — absent from free tier and
    zen/v1, so it cannot serve as a fallback. Priced $0/# GUESS for meter completeness.
  - zen/v1 gained media SKUs: `gpt-transcribe`, `grok-voice-transcribe-2.0`,
    `grok-imagine-video-1.5`, `grok-imagine-video-1.5-lite` (not LLM candidates, not rate-priced).
  - `fallback=ALL-DEAD` both before and after; probe of all 10 free models → 429 `FreeUsageLimitError`
    on every one (account-wide free quota exhausted). Fallback config intentionally left at the paid
    `deepseek-v4.1-flash`; `needfix=no`. No flip performed.
  - Both meter scripts re-run after edits: exit 0, no unknown-model warnings.
- **2026-11-30** — Only real diff: `kimi-k2.7-code` dropped from `zen/go/v1` (paid 37→36); it is still
  listed on zen/v1, so historical rate rows stay valid — `GO_RATES`/`GO_MODEL_MONTHLY` entries kept.
  - ⚠️ `~/.hermes/config.yaml` line 10 still has model alias `code: kimi-k2.7-code` → a request asking
    for model `code` against go/v1 now hits a vanished model. NOT remapped (routing change needs owner
    approval). Candidates: `kimi-k3` ($3/$15, 15/mo) or `kimi-k3.1-pro` ($2/$10, 15/mo, 110 req/5h).
  - `fallback=ALL-DEAD` again: probed all 10 live `-free` models → 429 `FreeUsageLimitError`
    (account-wide quota still exhausted, unchanged since 11-28). The 5 stale names in
    `go_probe.py` FALLBACK_ORDER (`nemotron-3-ultra-free`, `hy3-free`, `deepseek-v4-flash-free`,
    `mimo-v2.5-free`, `laguna-s-2.1-free`) return 400 "Model is unavailable" → the probe can never
    find a healthy free fallback until that list is refreshed to live names. Left as-is pending approval.
  - Verified active/fallback model `deepseek-v4.1-flash` on zen/v1: HTTP 200. `needfix=no`, no flip.
  - Both meter scripts re-run: exit 0, no unknown-model warnings.
- **2026-11-30 (later tick)** — paid 36→35: `hungerg-free` dropped from `zen/go/v1` (it was already
  unusable — never on the free tier or zen/v1) and `step-5-preview` retired in favour of `step-5`.
  - Priced `step-5` in BOTH meter scripts as `(1.00, 2.70, 0.10, 0.0)` — **`# GUESS`**, carried over from
    the verified 10-15 `step-5-preview` rates (same-family graduation). The docs source
    `raw.githubusercontent.com/anomalycha/opencode/main/packages/web/src/content/docs/go.mdx` returned
    **HTTP 404**, so no live rate check was possible — re-verify when that path moves.
    `step-5-preview` / `hungerg-free` entries kept for historical rows.
  - Free tier still fully down: probed all 10 live `-free` models → 429 `FreeUsageLimitError`
    (account-wide free quota, unchanged). Fallback config untouched — it sits on the paid
    `deepseek-v4.1-flash`, which is the active model and healthy; `needfix=no`, no flip performed.
  - Both meter scripts re-run after the edit: exit 0, no unknown-model warnings.
- **2026-11-30 (third tick)** — zen catalog 109→108: `kimi-k2.7-code` now gone from zen/v1 as well
  (it had already left zen/go/v1); fully retired upstream. `paid35` unchanged, so no rate work —
  `GO_RATES`/`GO_MODEL_MONTHLY` rows for it kept for historical usage. The `code:` alias note above
  stands and is now more urgent (name no longer resolves anywhere).
  - Free tier still fully down: probed all 10 live `-free` models → 429 `FreeUsageLimitError` each
    (account-wide quota, unchanged since 11-28). Fallback config untouched (paid `deepseek-v4.1-flash`,
    verified HTTP 200 on zen/v1 this tick); `needfix=no`, no flip.
- **2026-12-01** — zen 108→107 + catalog swap: `beam-free` **retired upstream** (gone from zen/v1,
  zen/go/v1 and the `-free` list — it was the last entry in the monitor's `FALLBACK_ORDER`) and
  `beam-contributor` took its slot on the paid catalog (paid35 count unchanged).
  - Priced `beam-contributor` as `(0.0, 0.0, 0.0, 0.0)` in BOTH meter scripts — **not a guess**: the
    rendered docs (https://opencode.ai/docs/go) state plainly "Beam Contributor: Free". Live probes
    agree it is not usable by us yet: `zen/v1` → 400 "Model is unavailable"; `zen/go/v1` → 400
    `Every provider serving this model trains on request data. Turn on "Allow paid endpoints that
    train on request data"`. That toggle is a **workspace privacy decision** — NOT flipped autonomously.
  - Docs note: the old raw GitHub `go.mdx` path is HTTP **404** (it returns a 14-byte 404 body), so
    price checks now go through the rendered `https://opencode.ai/docs/go` HTML instead.
  - Free tier still fully dead, no change in cause: 5 live `-free` models probed → 429
    `FreeUsageLimitError` (account-wide free quota exhausted). `fallback=ALL-DEAD` therefore persists
    but is cosmetic: the configured fallback is the paid `deepseek-v4.1-flash`, verified HTTP 200 on
    zen/v1. `needfix=no`, no flip.
  - Both meter scripts re-run after the edit: exit 0, no unknown-model warnings.
- **2026-12-04** — paid 35→37: `glm-5.4` and `minimax-m4` added to `zen/go/v1`. zen/v1 count unchanged (107).
  - Priced both by sibling analogy in BOTH meter scripts, each marked `# GUESS`: `glm-5.4` =
    `(1.40, 4.40, 0.26, 0.0)` (~`glm-5.3`), `minimax-m4` = `(0.30, 1.20, 0.06, 0.0)` (~`minimax-m3`).
    Raw `go.mdx` docs path still HTTP 404 → no live rate cross-check; re-verify when docs move.
    `GO_MODEL_MONTHLY`/`PER_MODEL_REQ_CAPS` deliberately NOT filled for these two (tier/cap unknown —
    do not invent request caps); GO_RATES is what the dollar meter uses.
  - `fallback=ALL-DEAD` again: probed all 9 live `-free` models (browser-UA curl, 5 tokens) → 429
    `FreeUsageLimitError` on every one (account-wide free quota, exhausted since 11-28). No flip possible;
    fallback chain untouched — entry 1 is the paid `deepseek-v4.1-flash` on zen/v1 (active model, healthy);
    `needfix=no`. Note entry 2 is the stale local `custom` leg `gemma-4-12b-it-Q4_K_M` on :8081 (not installed).
  - Both meter scripts re-run after the edit: exit 0, no unknown-model warnings.
- **2026-12-04 (later tick)** — zen/v1 107→108: new free-tier ID **`subq-savant-1.4-free`** (free list 9→10).
  Paid catalog unchanged (37) → no new pricing needed.
  - Rule-4 evaluation of the newcomer: browser-UA curl, 1-token completion → **429 `FreeUsageLimitError`**
    (same account-wide free quota exhaustion as every other `-free` model, unchanged since 11-28). Not
    switchable; no fallback flip. Re-probed the whole live free set (10 IDs) — all 429, cause is quota, not health.
  - Fallback chain untouched: entry 1 = paid `deepseek-v4.1-flash` on zen/v1, verified **HTTP 200** this tick
    (so `needfix=no`, and ALL-DEAD is cosmetic). Entry 2 remains the stale local `custom` leg on :8081 (not installed).
  - Standing cleanup candidate (still pending approval, unchanged): monitor `FALLBACK_ORDER` in
    `~/.hermes/scripts/adaptive_monitor.py` still lists retired `glm-5.3-flash-free` / `beam-free` and omits
    5 live free IDs (`hy4-flash-free`, `iceman-free`, `jev-1.13-free`, `seaglass-alpha-free`, `subq-savant-1.4-free`).
    Harmless while quota is exhausted; needs a re-write before the free tier can ever win selection again.
  - No script edits this tick (nothing new to price).
- **2026-12-06** — big catalog rotation, free tier still quota-dead (no new pricing done — see why):
  - `paid37`→`paid38`, zen 108→**109**; free list 10→**11** (`tinsel-alpha-free` new; also live:
    `deepseek-v4.1-flash-free, flint-40b-free, hy4-flash-free, iceman-free, jev-1.13-free,
    mimo-v2.6-flash-free, nemotron-3.5-lightning-free, nemotron-3.5-super-vl-free,
    seaglass-alpha-free, subq-savant-1.4-free`).
  - Probed **all 11** live free IDs (browser-UA curl, 5 tokens) → **429 `FreeUsageLimitError`** on every one.
    Cause unchanged since 11-28: account-wide free quota exhausted, not model health. No flip possible/applicable.
  - Fallback chain untouched: entry 1 = paid `deepseek-v4.1-flash` on zen/v1, verified **HTTP 200** this tick →
    `needfix=no`, so `fallback=ALL-DEAD` is cosmetic. Entry 2 still the stale local `custom` leg (:8081, not installed).
  - Rate tables: **no edits.** `raw go.mdx` = HTTP 404 (14-byte body) again, so no verified source for the
    grown paid catalog; both meter scripts run clean (`exit 0`, **no unknown-model warnings**) → nothing in
    observed usage is being mispriced. Several paid IDs changed this tick (new SKUs + renames); pricing them
    by analogy alone would be guesswork at this volume → deferred, flagged for the owner with a working docs URL.
  - Standing cleanup still pending approval: `adaptive_monitor.py` `FALLBACK_ORDER` lists retired
    `glm-5.3-flash-free` / `beam-free` and omits 6 live IDs (`hy4-flash-free`, `iceman-free`, `jev-1.13-free`,
    `seaglass-alpha-free`, `subq-savant-1.4-free`, `tinsel-alpha-free`). Harmless while quota is dead.
  - Monitor quirk noticed: in `adaptive_monitor.py`, a model that 429s while an *expired* ban entry still
    exists never gets its ban timestamp refreshed ("already banned -> keep"), so `go_fallback_state.json`
    shows month-old ban epochs while every tick re-probes. Cosmetic, no behaviour change.

