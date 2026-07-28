# hermes-agent OAuth billing fix

A ready-to-apply patch for [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) that stops Claude subscription (Max/Pro) OAuth requests from silently getting billed as "extra usage" (pay-per-token overage) instead of your included plan quota.

**This is a bundle of two already-open, unmerged upstream pull requests, cherry-picked onto current `main` so they apply together cleanly.** All credit for the actual diagnosis and fix goes to the original authors — this repo just packages and documents their work for anyone hitting the same bug in the meantime. Please upvote/comment on the originals so they land upstream and this patch becomes unnecessary.

> **Rebased 2026-07-27** onto `main` @ `202140db53`. The previous revision was based on `44ddc552f5` (2026-06-30) and no longer applies. One of the three original hunks — the `auxiliary_client` credential-pool fallback — has been **dropped**, because upstream landed an equivalent fix in the meantime. See [Changelog](#changelog).

## The bug

If you authenticate Hermes Agent's Anthropic provider via OAuth (`hermes auth add anthropic --type oauth`, backed by a Claude Max/Pro subscription), requests can get classified as third-party/non-Claude-Code traffic and billed against your "extra usage" add-on credits instead of your included subscription quota — even though the OAuth token itself has no spend cap. Symptoms:

- `HTTP 429 "monthly spend limit"` / `"You're out of extra usage. Add more at claude.ai/settings/usage."` on ordinary turns
- `HTTP 400 "Third-party apps now draw from your extra usage, not plan limits"`
- After the first failure, **all** auxiliary Anthropic calls (title generation, vision, compression, skills_hub, mcp) start failing with "no API key found" until a manual `hermes auth reset anthropic`

Tracked upstream at [NousResearch/hermes-agent#40014](https://github.com/NousResearch/hermes-agent/issues/40014), with related reports in [#10575](https://github.com/NousResearch/hermes-agent/issues/10575), [#12905](https://github.com/NousResearch/hermes-agent/issues/12905), [#6475](https://github.com/NousResearch/hermes-agent/issues/6475), and [#47260](https://github.com/NousResearch/hermes-agent/issues/47260).

## Root cause

Two independent, compounding issues, both diagnosed with live-API bisection by upstream contributors:

1. **Tool-choice wire-name mismatch.** [PR #47723](https://github.com/NousResearch/hermes-agent/pull/47723) (already merged upstream) fixed the `tools` array to use Claude Code's double-underscore `mcp__` wire encoding instead of a single-underscore `mcp_` prefix, which Anthropic's classifier flags as non-Claude-Code traffic. But a concrete `tool_choice` name wasn't going through the same transform, so it could still mismatch the encoded `tools` names — [PR #23361](https://github.com/NousResearch/hermes-agent/pull/23361) by **[@aldoeliacim](https://github.com/aldoeliacim)** closes that gap.

2. **System-prompt content, not length.** [PR #53213](https://github.com/NousResearch/hermes-agent/pull/53213) by **[@mguttmann](https://github.com/NousResearch/hermes-agent/pull/53213)** bisected the live API with a real subscription OAuth token, holding the token/model/headers constant and varying only `system`:

   | Request | Result |
   |---|---|
   | Claude Code identity block only | 200 ✅ |
   | + 18.9k chars of *generic filler* | 200 ✅ |
   | + real app system prompt (18.5k) | 429 ❌ |
   | + real app system prompt truncated to 4000 chars | 200 ✅ |
   | + real app system prompt truncated to 4500 chars | 429 ❌ |

   So it isn't `max_tokens`, the `is_oauth` identity block, or raw length — Anthropic's subscription billing classifier flips to the overage lane once the **cumulative amount of app-specific instruction content** (skills, mid-turn steering, Computer Use, etc.) crosses roughly 4–4.5k characters. This is also why prompt-replacement tools in the `opencode-claude-bridge` family stay on subscription billing: they send the genuine Claude Code system prompt instead of their own.

## What this patch does

- Encodes concrete `tool_choice` names with the same `mcp__` transform as the `tools` array (OAuth path only — API-key and third-party Anthropic-compatible providers are untouched). `_to_oauth_wire_name` is hoisted out of its nested closure to module scope so the `tools` pass and the `tool_choice` pass share one implementation.
- Caps non-identity system-prompt content on the OAuth path to a configurable budget (`HERMES_OAUTH_SYSTEM_BUDGET`, default `3000` chars, `0` disables) so requests stay under the classifier's threshold. Tool *schemas* are unaffected — tool calling still works; this only trims prose. Blocks pushed entirely past the budget are **dropped from the `system` list**, not truncated to `""` — see the caveat below.
- Adds 9 regression tests to `TestBuildAnthropicKwargs`: `tool_choice` encoding (bare name, single-underscore promotion, idempotency, non-OAuth passthrough), the system budget cap (trims over budget, byte-for-byte under budget, `0` disables, never applied off the OAuth path), and the empty-cached-block case below.

> **If you are writing your own version of the system-prompt cap, read this.** Hermes' `system` blocks carry `cache_control` markers, and Anthropic rejects any cache-marked block whose text is empty:
>
> ```
> HTTP 400: system.2: cache_control cannot be set for empty text blocks
> ```
>
> A naive cap that sets `block["text"] = text[:budget]` hits this on **every** block after the budget runs out — which is the normal path, not an edge case — and bricks the agent on the first turn with a large system prompt. Drop those blocks instead of emptying them.

No longer included, as of the 2026-07-27 rebase:

- ~~Fixes a secondary bug in `_try_anthropic` where a single transient 429 would mark the only OAuth credential-pool entry "exhausted" and then **not** fall back to `resolve_anthropic_token()`.~~ Upstream shipped its own fix for this; `_try_anthropic` now falls back whenever the pool has no usable entry. Keeping the hunk would only cause a conflict.

**Honest trade-off:** the system-prompt cap is an interim mitigation, not a structural fix — you will lose some of Hermes' tool/skill prose on the OAuth path. The cleaner long-term fix (noted by the PR author) is sending a genuine, classifier-safe Claude Code system prompt on the OAuth path instead of truncating, matching what `opencode-claude-bridge`-style tools do.

## Applying

Requires PR #47723 already merged (it has been, on `main`, as of this writing). The patch records `202140db53` as its base commit, so `git am --3way` can resolve context drift automatically if you are on a later `main`. From a clean `hermes-agent` checkout:

```sh
cd hermes-agent
git am --3way path/to/patches/0001-fix-anthropic-keep-subscription-OAuth-requests-off-e.patch
```

Or apply as a plain diff without preserving the commit:

```sh
git apply --3way path/to/patches/0001-fix-anthropic-keep-subscription-OAuth-requests-off-e.patch
```

If `hermes` is running from an editable install pointed at your checkout (`pip show hermes-agent` / check `which -a hermes`), the fix is live immediately — no reinstall needed. A stock installer-based install puts the checkout at `~/.hermes/hermes-agent`.

> ### ⚠️ Updating hermes silently reverts this patch
>
> `hermes update` does `git checkout main && git pull --ff-only`. If you applied this patch on a side branch, the checkout moves HEAD to `main` and your patched branch is left behind — the commit is still there, but **the code you are running is no longer patched**, with no warning. Because the editable install just follows the working tree, the only symptom is that the 429s come back.
>
> After every update, check:
>
> ```sh
> cd ~/.hermes/hermes-agent
> git branch --show-current                        # main => patch is NOT active
> grep -c HERMES_OAUTH_SYSTEM_BUDGET agent/anthropic_adapter.py   # 0 => patch is NOT active
> ```
>
> To restore it, re-apply onto the new `main` (context drift means the old branch usually will not fast-forward — regenerate rather than merge).

### Verify

```sh
cd hermes-agent
python3 -m pytest tests/agent/test_anthropic_adapter.py tests/agent/test_auxiliary_client_anthropic_custom.py tests/run_agent/test_anthropic_third_party_oauth_guard.py -q
```

The 8 tests this patch adds should pass. Note that `main` @ `202140db53` already ships with 14 unrelated pre-existing failures in `TestResolveAnthropicToken`, `TestResolveWithRefresh`, and `TestRunOauthSetupToken` — record your baseline before applying so you can tell them apart:

```sh
python3 -m pytest tests/agent/test_anthropic_adapter.py -q -k "oauth_concrete_tool_choice or oauth_system or non_oauth"
```

Tuning the system-prompt budget:

```sh
export HERMES_OAUTH_SYSTEM_BUDGET=4000   # chars; default 3000; 0 disables the cap
```

## Changelog

**2026-07-27** — Rebased onto `main` @ `202140db53`.

- **Fixed a bug in the previous revision's system-prompt cap** that made it emit empty `cache_control`-marked system blocks, which Anthropic rejects with `HTTP 400: system.N: cache_control cannot be set for empty text blocks`. Over-budget blocks are now dropped instead of emptied. The old revision failed on the first turn with a real system prompt.
- Dropped the `agent/auxiliary_client.py` hunk: upstream landed an equivalent credential-pool fallback in `_try_anthropic`, so the original hunk no longer applies and is no longer needed.
- Hoisted `_to_oauth_wire_name` to module scope (upstream still defines it as a closure inside `build_anthropic_kwargs`) so the `tool_choice` path can call it.
- Added 5 tests covering the system-prompt budget cap, which the previous revision shipped untested.
- Dropped the `import os as _os` local import — `os` is already imported at module scope.

**2026-06-30** — Initial patch against `main` @ `44ddc552f5`. Superseded; does not apply to current `main`.

## Status

Both source PRs are **open and unmerged** upstream as of this writing. This is a stopgap for people hitting the bug now — once #23361 and #53213 land on `NousResearch/hermes-agent:main`, drop this patch and pull clean.

## License

`hermes-agent` is MIT-licensed (Copyright (c) 2025 Nous Research). This patch is a derivative diff against that codebase and is provided under the same license — see [LICENSE](./LICENSE).
