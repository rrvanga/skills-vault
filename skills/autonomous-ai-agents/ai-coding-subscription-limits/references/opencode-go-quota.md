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
- **2026-12-10 12:00 MST** — zen 115→**116** (`gemini-nano-banana-3`, image-gen, not a GO chat SKU); `paid37` **unchanged** → no pricing edits.
  - Free tier still account-quota-dead, now with a **measured reset**: every listed free ID returns `429 FreeUsageLimitError` with `retry-after: 17927` (~5 h → ~17:00 MST). Not a health failure.
  - `free=` list shifted to 11 IDs: `flint-40b-free`→`flint-v1.1-free` (rename), `tinsel-alpha-free` **removed**, `muse-ember-1.1-free` still live.
  - All 6 `FALLBACK_ORDER` candidates re-probed: `nemotron-3-ultra-free`, `hy3-free`, `deepseek-v4-flash-free`, `mimo-v2.5-free`, `laguna-s-2.1-free` → **400 "Model is unavailable"** (permanently delisted); `nemotron-3.5-lightning-free` → 429. So `fallback=ALL-DEAD` is two causes stacked: stale preference order + quota exhaustion.
  - Fallback chain verified healthy, **no config change**: entry 1 paid `deepseek-v4.1-flash` @ zen/v1 → **HTTP 200** this tick; entry 2 = stale local `custom` leg (:8081, not installed).
  - Cleanup escalated from cosmetic to **blocking**: `adaptive_monitor.py FALLBACK_ORDER` still lists 5 permanently-delisted IDs, so even after the ~17:00 reset the free tier cannot win selection until the order is rewritten to live IDs: `nemotron-3.5-lightning-free, deepseek-v4.1-flash-free, flint-v1.1-free, hy4-flash-free, iceman-free, jev-1.13-free, mimo-v2.6-flash-free, seaglass-alpha-free, subq-savant-1.4-free, muse-ember-1.1-free`.
  - Cron-safety note: shell cleanup inside a cron command is blocked as "dangerous (delete in root path)" with no approver present → write probes to the scratch dir and let the 24 h pruner handle them.
- **2026-12-11 09:16 MST** — `fallback=ALL-DEAD` again; zen 116 list rotated (dropped `gpt-5-nano`, added `seedream-5.5` image SKU); `paid37` **unchanged** → no pricing edits.
  - Re-probed **all 11** live free IDs (browser-UA curl, 5 tokens) → **429 `FreeUsageLimitError` on every one**. Account-wide free quota exhausted, not model health.
  - **Reset time is 00:00 UTC, not a rolling 24 h window.** `retry-after: 27784` at 09:16 MST → ~17:00 MST = 00:00 UTC. Yesterday's 12:00 tick showed `retry-after: 17927` → also ~17:00 MST. Two independent ticks, same wall-clock ETA ⇒ daily UTC-midnight free-bucket reset. Practical rule: once the bucket is spent the free tier is dead for the rest of that UTC day; probing cannot fix it mid-window.
  - Fallback chain verified, **no config change**: entry 1 paid `deepseek-v4.1-flash` @ zen/v1 → **HTTP 200** this tick (`finish_reason=length`, 5 completion tokens). `needfix=no`, so `ALL-DEAD` is cosmetic. Entry 2 still stale local `custom` leg (:8081 → connection refused, `llama-server` absent).
  - `adaptive_monitor.py FALLBACK_ORDER` cleanup remains **blocking-but-harmless**: 5 of 6 candidates are permanently delisted (400 "Model is unavailable"); only `nemotron-3.5-lightning-free` still exists and it is quota-dead. Awaiting owner approval to rewrite the order to live IDs.
  - No new free IDs this tick beyond the known set (`muse-ember-1.1-free`, `hy4-flash-free`, `iceman-free`, `jev-1.13-free`, `seaglass-alpha-free`, `subq-savant-1.4-free`).
- **2026-12-11 14:21 MST** — zen 116→**118**: `+gpt-6.3-astra` (LLM, **zen/v1 only**) and `+grok-voice-tts-1.0` (TTS, media). `paid37` **unchanged** → no `GO_RATES` edits.
  - `gpt-6.3-astra` is not on `zen/go/v1`, so no paid rate row is required; add one only if/when it graduates to the go catalog.
  - `fallback=ALL-DEAD` persists: re-probed **all 11** live free IDs (browser-UA curl, 5 tokens) → **429 `FreeUsageLimitError`** on every one. `retry-after: 9539` at 14:21 MST → ~17:00 MST = **00:00 UTC**, third independent tick confirming the daily UTC-midnight free-bucket reset (12-10, 12-11 09:16, 12-11 14:21).
  - **No config change** (correct): fallback chain entry 1 = paid `deepseek-v4.1-flash` @ zen/v1 → **HTTP 200** this tick (`finish_reason=length`). `needfix=no` ⇒ `ALL-DEAD` remains cosmetic. Entry 2 still the stale local `custom` leg (:8081, `llama-server` not installed).
  - RESOLVED 2026-12-11 14:40 MST (see addendum below): the deployed order was already rewritten to live IDs on 2026-12-09; this line's premise was stale. No approval needed.
- **2026-12-11 14:40 MST** — ✅ **RESOLVED: the `FALLBACK_ORDER` "standing item" was already fixed**; the pending-approval notes above are stale and must not be repeated.
  - Verified statically against the deployed script: `~/.hermes/scripts/adaptive_monitor.py` was edited 2026-12-09 18:19 and now lists 8 IDs, **all of them live**: `deepseek-v4.1-flash-free, nemotron-3.5-lightning-free, mimo-v2.6-flash-free, nemotron-3.5-super-vl-free, flint-v1.1-free, hy4-flash-free, jev-1.13-free, iceman-free`.
  - **Evidence:** AST-parsed `FALLBACK_ORDER` from the script and diffed it against a live `GET https://opencode.ai/zen/v1/models` free-list (11 IDs) → `missing_from_live=NONE`, verdict `ALL_LIVE`.
  - Consequence: `fallback=ALL-DEAD` is now **quota-only** (account-wide `429 FreeUsageLimitError` until 00:00 UTC). Nothing to approve, nothing to rewrite. Stop surfacing it as a standing item.
  - Source of the confusion: the *legacy* `~/.hermes/scripts/go_probe.py` (unmodified since 2026-09-07) still holds the old delisted list (`nemotron-3-ultra-free, hy3-free, nemotron-3.5-lightning-free, deepseek-v4-flash-free, mimo-v2.5-free, laguna-s-2.1-free`). **No cron job or script references `go_probe.py`** (`grep` over `jobs.json` + `~/.hermes/scripts/`) — it is an orphan, safe to archive whenever the owner wants.
  - The 14:21 tick's "blocking" claim was therefore a reference-reading error, not a real regression; no config or script change was needed or made.
- **2026-12-12 13:49 MST** — zen 118→**117**: `seaglass-alpha-free` **removed** from both `free=` (11→10 IDs) and zen/v1. `paidN` **unchanged (37)** → no pricing edits.
  - `seaglass-alpha-free` was free-tier-only (no paid sibling), so its `$0 / # GUESS` rows in `token_usage_report.py:99` and `morning_context.py:123` are now **inert** — left in place deliberately (removing them adds diff risk for zero behavioural gain; both scripts stay import-clean and no unknown-model warnings).
  - `fallback=ALL-DEAD` persists and is again **quota-only**: re-probed **all 10** remaining free IDs (browser-UA curl, 5 tokens) → **429 `FreeUsageLimitError`** on every one. Fourth consecutive tick confirming the daily **00:00 UTC** free-bucket reset.
  - **No config change** (correct): fallback chain entry 1 = paid `deepseek-v4.1-flash` @ zen/v1 → **HTTP 200** this tick (live completion), `needfix=no`. Entry 2 still the stale local `custom` leg (:8081, `llama-server` not installed).
  - Side note re-verified: `deepseek-v4.1-flash` on `zen/go/v1` → 400 `MissingSessionID` (go endpoint requires `x-opencode-session`); this is expected and irrelevant, since the fallback correctly uses `zen/v1`.
  - `FALLBACK_ORDER` cleanup stays resolved (all 8 IDs live); do not re-raise it. Nothing needs owner approval this tick.
- **2026-12-13 08:01 MST** — zen 117→**119**: `kokoro-82m` and `sonic-3` **added** to zen/v1. Neither is a chat LLM — both are **TTS/voice SKUs** (audio output, priced per character/1k-chars, never metered through the chat token path), so **no `GO_RATES` entries are needed and none were added** in either script (deliberate: a 4-tuple $/1M-token row for a TTS SKU would be wrong-by-construction and would only create false meter rows if ever called).
  - `free=` **unchanged** (10 IDs), `paid37` **unchanged** → no pricing edits, no config change.
  - `fallback=ALL-DEAD` is unchanged from the previous tick and still **quota-only**: probed **all 10** live free IDs (browser-UA curl, 5 tokens) → **429 `FreeUsageLimitError`** on every one, `retry-after: 32293` (~8.97 h → **~17:00 MST = 00:00 UTC**), i.e. the same daily UTC-midnight reset window — sixth independent confirmation. Fifth consecutive tick on the same cause; treated as cosmetic, `needfix=no`.
  - Fallback chain re-verified healthy: entry 1 paid `deepseek-v4.1-flash` @ zen/v1 → **HTTP 200** (live completion, `$0.00000612`). Entry 2 still the stale local `custom` leg (:8081, `llama-server` not installed).
  - Note for future ticks: audio/embedding SKUs appearing in `zenN` are **not** pricing events — only new *chat/completion* IDs in `paidN` are. Suppressing those as noise avoids churn in the rate tables.
- **2026-12-13 12:00 MST** — zen 119→**127**: eight **audio/voice** SKUs added (`gemini-3.8-flash-tts`, `gemini-3.8-flash-lite-tts`, `gemini-transcribe-1`, `voxtral-mini-transcribe-3`, `voxtral-small-transcribe-3`, `voxtral-tts-3`, `whisper-large-v3`, `whisper-large-v3-turbo`). All TTS/STT — audio metering, not chat tokens ⇒ **no `GO_RATES` entries added** (per the rule above).
  - `free=` **unchanged** (10 IDs); `paid37` **unchanged (37)** ⇒ no pricing edits in either script. Both scripts re-run after the change: `token_usage_report.py` **exit 0**, no unknown-model warnings (5h 3.5% · 7d 2.5% · 30d 4.1%).
  - `fallback=ALL-DEAD` again **quota-only**, not health: probed all **10** live free IDs (browser-UA curl, 5 completion tokens) → **429 `FreeUsageLimitError`** on every one, `retry-after: 17941` at 19:00 UTC ⇒ ~**23:59 UTC = 00:00 UTC** — seventh independent confirmation of the daily UTC-midnight free-bucket reset. Bucket stays spent for the remainder of each UTC day; probing cannot recover it mid-window, so `ALL-DEAD` here is cosmetic (`needfix=no`).
  - Fallback chain re-verified, **no config change**: entry 1 paid `deepseek-v4.1-flash` @ zen/v1 → **HTTP 200** live completion (`billing_source=balance`, $0.00000636). Entry 2 still the stale local `custom` leg (:8081, `llama-server` not installed).
- **2026-12-15 (Go adaptive monitor)** — `paid37`→**38**: new paid chat SKU **`deepseek-v4.1-flash-fast`** ("DeepSeek V4.1 Flash 1214 Fast", 1M ctx, release 2026-12-15).
  - Priced into **both** scripts from the live go/v1 models API `cost` block: base **$0.30 in / $1.20 out / $0.006 cache-read**, 2× peak multiplier (same 01:00-04:00 & 06:00-10:00 UTC Mon-Fri windows) → 0.792/0.208 blend **0.3624 / 1.4496 / 0.007248**, cache-write 0. `DS_PEAK_TIERS` pair added. Monthly cap **$20** base Go (go-plus $80) per API `go.monthly_usage`.
  - `PER_MODEL_REQ_CAPS` entry `8670` is **# GUESS** (scaled from deepseek-v4.1-flash's 34,670 req/5h by $20/$80; no docs row yet).
  - Both scripts re-run: **exit 0**, no unknown-model warnings (5h 0.4% · 7d 2.7% · 30d 3.7%).
  - `fallback=ALL-DEAD` remains **quota-only**: all 10 live free IDs probed → **429 `FreeUsageLimitError`**. No config change; configured paid `deepseek-v4.1-flash` healthy (`needfix=no`).
- **2026-12-16 18:45 MST (Go adaptive monitor)** — `paid38`→**37**, `zen128`→**129**: **`+gemini-decision-2`** (chat, $0.10 in / output free — verified live go/v1 models API cost block); **`+muse-ember-1.1`** (paid sibling of `muse-ember-1.1-free`, **$0.07 in / $0.35 out / $0.002 cache-read**, cache-write 0, verified live); `muse-ember-1.1-free` and both `muse-spark-1.{2,3}-contributor` dropped from the paid catalog. Both priced into **both** scripts (VERIFIED, no GUESS needed); both re-run **exit 0**, no unknown-model warnings.
  - `fallback=ALL-DEAD` again **quota-only** (9th+ confirmation): all **10** free IDs probed (browser-UA curl, 5 tokens) → **429 `Free usage limit reached`** on every one; free list unchanged (10 IDs). No config change — fallback config entry 1 is paid `deepseek-v4.1-flash` @ zen/v1 and healthy (`needfix=no`).
  - Note: raw go.mdx docs URL returns a 14-byte 404 stub; the **go/v1 models API `cost` block** is the working pricing source.
- **2026-12-16 22:01 MST (Go adaptive monitor)** — `zen129`→**131**: **`+muse-image-2.0`**, **`+muse-video-2.0`** (image/video generative SKUs, zen/v1 only, not chat completions ⇒ **no `GO_RATES` rows needed/added**). `paid37` unchanged (37); `free=` unchanged (10). No pricing edits, no config change.
  - `fallback=ALL-DEAD` again **quota-only**: probed all 12 candidate free IDs (10 live + 2 legacy `nemotron-3-ultra-free`/`hy3-free` → 400 "Model is unavailable"); all 10 live free IDs → **429 `FreeUsageLimitError`**. `retry-after: 3838` at 05:01 UTC ⇒ ~**06:05 UTC** — note this is **not** the previously assumed 00:00 UTC wall-clock reset; the free bucket reset appears rolling/usage-based or shifted, so the "dead for the rest of the UTC day" rule is no longer reliable. Re-probe on later ticks rather than assuming midnight reset.
  - Fallback chain re-verified healthy, **no config change** (correct): entry 1 paid `deepseek-v4.1-flash` @ zen/v1 → **HTTP 200** live completion (`finish_reason=length`). `needfix=no`. Entry 2 still stale local `custom` leg (:8081, `llama-server` not installed). `FALLBACK_ORDER` cleanup stays resolved (all live). Nothing needs owner approval this tick.

