# Logged-in provider coverage

Date: 2026-12-06
Status: proposed for Stage C review
Spine: compound-engineering

## Findings (Stage A)

1. Catalog coverage: OK. Live catalog = `omp models` = 5 providers / 187 models (anthropic, cheaperinference, cursor, opencode-go, xai-oauth). Credentials for openai-codex, devin, kimi-code are deleted, so they are correctly absent. No change.
2. Usage-limit failover misses real quota errors from logged-in providers. `USAGE_LIMIT_PATTERNS` in `core/model-routing.ts` does not match:
   - Anthropic: "Your credit balance is too low…", "would exceed your available credits", "Usage credits are required" / `credits_required`, "monthly spend limit", "out of extra usage".
   - xAI: "…reached its monthly spending limit", `personal-team-blocked`.
   - Cursor: `usage_pricing_required`, "Your prepaid balance is used up".
   - OpenAI-compatible (cheaperinference, opencode-go upstreams): "Insufficient Balance", "balance exhausted", CN 余额不足 / 使用上限 / 用量上限 / 额度已用完.
   OMP already classifies all of these and sets `AssistantMessage.errorId` bit `0x80000` (`Flag.UsageLimit`), plus `errorClassificationMessage` for clean classification text. PiMarg ignores both.
3. Classification: `anthropic/claude-mythos-*` (Anthropic's top tier, live in this catalog) ranks as `general`, below Opus, for A/C. Frontier pattern knows only fable|opus.

## Changes (Stage B) — `core/model-routing.ts` only

1. Add `const OMP_USAGE_LIMIT_ERROR_FLAG = 0x0008_0000;` with a comment naming OMP `Flag.UsageLimit`.
2. `findTerminalUsageLimitFailure`: for the latest assistant message with `stopReason === "error"` and string `errorMessage`, treat as usage limit when
   `(typeof errorId === "number" && (errorId & OMP_USAGE_LIMIT_ERROR_FLAG) !== 0)` OR `isUsageLimitErrorText(errorClassificationMessage ?? errorMessage)`.
   Returned shape unchanged (errorMessage stays the display message so failure keys are stable).
3. Extend `USAGE_LIMIT_PATTERNS` (bounded, no bare "rate limit"):
   - `/credit\s+balance\s+is\s+too\s+low/i` — Anthropic 400 top-up wording; OMP's classifier does not flag it (400 is not a usage-limit status and its credits regex needs exceed/insufficient/not-enough/exhausted).
   - `/\b(?:exceed\w*|insufficient|not\s+enough)\b[^\n]{0,40}\bcredits?\b/i`
   - `/\busage\s+credits\s+are\s+required\b|\bcredits_required\b/i`
   - `/spend(?:ing)?[\s_-]?(?:limit|cap)\b/i`
   - `/out\s+of\s+(?:extra\s+)?usage/i`
   - `/run\s+out\s+of\s+credits?/i`
   - `/personal-team-blocked/i`
   - `/\busage_pricing_required\b|\bprepaid\s+balance\b[^\n]{0,40}\b(?:used\s+up|exhausted|depleted)\b/i`
   - `/insufficient[\s_-]*balance|balance[\s_-]*exhausted/i`
   - No CN pattern here: OMP's errorId flag already covers CN quota wording on OMP; native-CN endpoints (zhipu/minimax) are not in the logged-in set, and a bare 使用上限 match would also catch transient 使用速率上限 text.
4. `FRONTIER_PATTERNS` claude-frontier: `fable|mythos|opus`.

## Tests — `tests/model-routing.test.ts`

- Each provider phrasing above → `isUsageLimitErrorText` true; existing transient cases stay false; add "Rate limit will reset in 30 seconds" and "429 Too many requests per minute" → false.
- `findTerminalUsageLimitFailure`: errorId with 0x80000 and non-matching text → detected; errorId without the bit and non-matching text → undefined; `errorClassificationMessage` match with noisy `errorMessage` → detected.
- `buildModelCatalog`: `anthropic/claude-mythos-5` is tier frontier.

## Verification

`bun test tests` and `bash scripts/validate.sh`.

## Report-only (no code)

- Installed OMP plugin is 1.0.6; repo is 1.0.9. Load changes with `omp plugin link .` (local) or a release + `omp plugin upgrade` (protected).
- opencode-go embedding models and xai `grok-voice-transcribe-2.0` are listed as `chat` by OMP's registry; selecting one for a stage would fail. Upstream registry metadata.
- 95% pause: OMP extension `ctx.models.list()` Model and message `Usage` carry no quota percentage, so the pause cannot trigger on OMP. Unchanged from the 2026-10-26 constraint.

## Out of scope

Push, publish, marketplace upgrade, renaming the persisted `cursor-composer` choice id (xai-oauth grok-composer also maps to it; cosmetic only).
