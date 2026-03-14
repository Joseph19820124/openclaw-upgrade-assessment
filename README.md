# OpenClaw Upgrade Assessment: 2026.3.8 -> 2026.3.13

This note records whether upgrading from `OpenClaw 2026.3.8` to `2026.3.13` is worth it for a setup centered on:

- local macOS gateway
- Telegram channel usage
- Gemini / Google Vertex usage
- Control UI access with shared token
- heartbeat / cron automation

## Recommendation

Upgrade is recommended.

This is not mainly because of new features. The stronger reasons are stability, Telegram fixes, Control UI auth fixes, and security patches introduced across `2026.3.11`, `2026.3.12`, and `2026.3.13`.

## Basis For The Recommendation

The releases between `2026.3.8` and `2026.3.13` include:

- `v2026.3.11`
- `v2026.3.12`
- `v2026.3.13`

Across those releases, the visible release-note delta is approximately:

- `29` Changes
- `210` Fixes
- `1` Breaking change
- `1` explicit security advisory

## Why Upgrade

### 1. Control UI and gateway behavior improved

Relevant releases:

- `v2026.3.13`: Control UI insecure-auth fix
- `v2026.3.13`: gateway client pending-request timeout cleanup
- `v2026.3.13`: dashboard chat UI freeze reduction
- `v2026.3.13`: preserve account/thread routing across session reset
- `v2026.3.11`: dashboard auth token handling improvements

Why this matters:

- plain-HTTP Control UI token/password auth had a handshake-path fix
- hanging gateway RPC calls now time out instead of leaking forever
- tool-heavy chat sessions should cause fewer UI freeze/re-render storms
- `/reset` is less likely to break reply routing in threaded/channel workflows

This is directly relevant to setups that have seen token mismatch confusion, UI hangs, or routing weirdness after reset.

## 2. Telegram reliability improved

Relevant releases:

- `v2026.3.11`: outbound HTML send chunking and preview/final delivery fixes
- `v2026.3.12`: model picker persistence fixes
- `v2026.3.13`: inbound media direct/proxy transport-policy fix
- `v2026.3.13`: IPv4 fallback retry for inbound Telegram media
- `v2026.3.13`: webhook secret checked before request body parsing
- `v2026.3.13`: redact Telegram media URLs from errors

Why this matters:

- Telegram is one of the main external surfaces in this setup
- delivery, preview, attachment, and auth-path bugs were actively being fixed
- the webhook and token-redaction fixes are meaningful security improvements

## 3. Gemini / Vertex handling improved

Relevant release:

- `v2026.3.13`: normalize `google-vertex/gemini-3.1-flash-lite` to `gemini-3.1-flash-lite-preview`

Why this matters:

- mixed Gemini / Vertex setups can fail for reasons that look like model/provider issues
- model ID normalization reduces configuration drift and provider-resolution surprises

Important limit:

- the release notes do not prove that Node-to-Gemini network path issues are fixed
- an upgrade should not be treated as a guaranteed fix for local network/runtime-specific Gemini failures

## 4. Security posture is materially better

Relevant releases:

- `v2026.3.11`: WebSocket origin validation hardening in trusted-proxy mode
- `v2026.3.12`: pairing-token changes and plugin auto-load restrictions
- `v2026.3.12` and `v2026.3.13`: multiple exec-approval hardening fixes
- `v2026.3.13`: single-use bootstrap setup codes
- `v2026.3.13`: Telegram webhook auth hardening
- `v2026.3.13`: external-content boundary normalization hardening

Why this matters:

- externally reachable channel setups already carry risk
- Telegram plus elevated tools is exactly the kind of environment where security patches should not be skipped

## What Upgrade Probably Will Not Fix By Itself

The release notes do not provide enough evidence to claim that an upgrade alone will fix:

- local Bun crashes caused by environment-specific runtime issues
- local Node-to-Gemini connectivity failures
- host-network-specific SSH, proxy, or DNS path problems
- risky local security policy choices such as overly open Telegram group settings

## Risk To Watch

There is one notable breaking item in `v2026.3.11`:

- cron delivery was tightened

If older cron notify/delivery metadata is in use, plan to review:

- `openclaw doctor --fix`

## Practical Verdict

Upgrade if your priorities include:

- better Telegram behavior
- safer channel exposure
- fewer dashboard/control-ui auth issues
- fewer gateway request hangs
- better compatibility around newer Gemini / Vertex naming

Hold off only if:

- the current system is extremely fragile
- there is no safe maintenance window
- you are depending on old cron behavior and cannot validate it after upgrade

## Sources

- [OpenClaw v2026.3.11 release](https://github.com/openclaw/openclaw/releases/tag/v2026.3.11)
- [OpenClaw v2026.3.12 release](https://github.com/openclaw/openclaw/releases/tag/v2026.3.12)
- [OpenClaw v2026.3.13 release](https://github.com/openclaw/openclaw/releases/tag/v2026.3.13)
- [OpenClaw compare v2026.3.12...v2026.3.13](https://github.com/openclaw/openclaw/compare/v2026.3.12...v2026.3.13)
