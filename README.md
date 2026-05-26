# Tasks Extension — Versioning & Compatibility (WG prep)

Working material for an internal Agents WG discussion on how the MCP Tasks extension should
version itself and declare its core-spec dependency.

## Contents

- **[tasks-versioning-rfc.md](./tasks-versioning-rfc.md)** — the proposal, in SEP house style.
  Major lives in the identifier (per SEP-2133); minor/patch plus a `requires.spec.min` floor live
  in the Tasks settings object; silent-inactive by default, `-32003` on a hard requirement;
  tracks SEP-1400 so there's no second version scheme.
- **[debate-citations.md](./debate-citations.md)** — verbatim quotes with permalinks from the
  #1848 (versioning) and #1849 (negotiation) threads, plus the proposed → pushback → shipped arc,
  for grounding the conversation.

## Status

Internal prep, **not a submission**. Intended path: open the conversation in the Agents WG
Discord (per the SEP guidelines' discuss-first norm), link the RFC, and gauge whether the
convention should stay Tasks-local or become the general answer to SEP-2133 §"Not Specified".

## Context that's already settled

- **SEP-2133** (Final) — extensions framework. Identifiers are reverse-DNS; breaking changes use
  a new identifier. Extension versioning and cross-version/spec dependencies are explicitly
  deferred (§"Not Specified") — that deferral is the gap this RFC fills.
- **SEP-2663** (Final) — Tasks is now `io.modelcontextprotocol/tasks`, per-request capabilities,
  `-32003` for a missing hard requirement. It already defines its own negotiation, which is the
  direction the #1848/#1849 debate landed.
- **SEP-1400** (Draft) — spec moving to semver; the RFC's spec-floor is written to track it.
- **#1848 / #1849** — central extension versioning + negotiation; stalled Dec 2025, with the
  granularity question still open (see `debate-citations.md`).
