# hermes-agent OAuth billing fix

A ready-to-apply patch for [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) that stops Claude subscription (Max/Pro) OAuth requests from silently getting billed as "extra usage" (pay-per-token overage) instead of your included plan quota.

**This is a bundle of two already-open, unmerged upstream pull requests, cherry-picked onto current `main` so they apply together cleanly.** All credit for the actual diagnosis and fix goes to the original authors — this repo just packages and documents their work for anyone hitting the same bug in the meantime. Please upvote/comment on the originals so they land upstream and this patch becomes unnecessary.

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

- Encodes concrete `tool_choice` names with the same `mcp__` transform as the `tools` array (OAuth path only — API-key and third-party Anthropic-compatible providers are untouched).
- Caps non-identity system-prompt content on the OAuth path to a configurable budget (`HERMES_OAUTH_SYSTEM_BUDGET`, default `3000` chars, `0` disables) so requests stay under the classifier's threshold. Tool *schemas* are unaffected — tool calling still works; this only trims prose.
- Fixes a secondary bug in `_try_anthropic` where a single transient 429 would mark the only OAuth credential-pool entry "exhausted" and then **not** fall back to `resolve_anthropic_token()`, breaking every auxiliary Anthropic call until a manual credential reset.

**Honest trade-off:** the system-prompt cap is an interim mitigation, not a structural fix — you will lose some of Hermes' tool/skill prose on the OAuth path. The cleaner long-term fix (noted by the PR author) is sending a genuine, classifier-safe Claude Code system prompt on the OAuth path instead of truncating, matching what `opencode-claude-bridge`-style tools do.

## Applying

Requires PR #47723 already merged (it has been, on `main`, as of this writing). From a clean `hermes-agent` checkout on `main`:

```sh
cd hermes-agent
git am path/to/patches/0001-fix-anthropic-keep-subscription-OAuth-requests-off-e.patch
```

Or apply as a plain diff without preserving the commit:

```sh
git apply path/to/patches/0001-fix-anthropic-keep-subscription-OAuth-requests-off-e.patch
```

If `hermes` is running from an editable install pointed at your checkout (`pip show hermes-agent` / check `which -a hermes`), the fix is live immediately — no reinstall needed.

### Verify

```sh
cd hermes-agent
python3 -m pytest tests/agent/test_anthropic_adapter.py tests/agent/test_auxiliary_client_anthropic_custom.py tests/run_agent/test_anthropic_third_party_oauth_guard.py -q
```

Tuning the system-prompt budget:

```sh
export HERMES_OAUTH_SYSTEM_BUDGET=4000   # chars; default 3000; 0 disables the cap
```

## Status

Both source PRs are **open and unmerged** upstream as of this writing. This is a stopgap for people hitting the bug now — once #23361 and #53213 land on `NousResearch/hermes-agent:main`, drop this patch and pull clean.

## License

`hermes-agent` is MIT-licensed (Copyright (c) 2025 Nous Research). This patch is a derivative diff against that codebase and is provided under the same license — see [LICENSE](./LICENSE).
