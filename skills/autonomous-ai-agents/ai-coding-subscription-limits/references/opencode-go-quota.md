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
