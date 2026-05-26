---
tags: [mcp, extensions, citations]
---

# Verbatim citations — the #1848 / #1849 extension versioning + negotiation debate

Exact quotes with permalinks, for citing in WG discussion. Participants: **tulshi** (Atul
Tulshibagwale, proposer), **pja-ant** (Peter Alexander, author of the SEP-2133 extensions
framework), **ragsvasan** (downstream extension author). Issues:
[#1848 Extension Versioning](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1848),
[#1849 Extension Negotiation](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1849).

---

## Theme 1 — Central negotiation doesn't generalize across extension types (pja-ant)

> "one of the reasons I somewhat punted on specifying negotiation approaches for extensions is
> that I'm not sure this really works in general for some of the kinds of extensions we're
> imagining. […] If an extension introduces a new transport type, then this completely breaks
> down because you'd need to figure out the transport before even sending the initialize
> handshake. For auth extensions, this happens outside of the data plane […] For extensions that
> are introducing new post-init features then yes this should work, but what do we do about the
> other extensions? Does this negotiation not apply to them? When do we say that the negotiation
> applies and when it does not?"

— @pja-ant, 2025-11-21, [#1849 comment](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1849#issuecomment-3560868146)

## Theme 2 — Enumerating minor versions is wrong; only majors gate compatibility (pja-ant)

> "doing this would be very tedious if you supported all 1.x versions (which you should, that's
> the whole point of backwards compatibility on minor versions!). The original SEP *only* had
> major versions for this reason: they're the only ones you actually care about."

— @pja-ant, 2025-11-21, [#1849 comment](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1849#issuecomment-3560868146)

## Theme 3 — Server-added extensions break under stateless; require/request/support (pja-ant)

> "A problem with this is that it makes extension negotiation a multiple-round-trip process. In a
> stateless setup, the extensions the server sends back to the client has no value since they'll
> be forgotten by the next message. […] it feels like there's a range of declarations here:
> 1. Client *requires* an extension […] 2. Client *requests* an extension […] 3. Client
> *supports* an extension […] Then the same applies for servers."

— @pja-ant, 2025-11-26, [#1849 comment](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1849#issuecomment-3582077276)

## Theme 4 — pja-ant's conclusion: let each extension define its own negotiation

> "I'm starting to lean back towards my initial position of just letting extensions define their
> own negotiation semantics, i.e. we provide this place in the protocol
> (`capabilities/extensions/...`) for extensions to put any necessary negotiation metadata and
> then the extension itself defines what it means to do negotiation. […] Looking at all this,
> I'm quite worried that the design of the negotiation isn't really fitting with what we're
> seeing from real upcoming extensions."

— @pja-ant, 2025-11-26, [#1849 comment](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1849#issuecomment-3582077276)

## Theme 5 — Version format should align with the spec's own scheme, not invent a second (pja-ant)

> "If we're going to specify a version format, why not https://semver.org? […] We should
> probably first decide how we're going to format versions of the protocol itself and align with
> that for extensions so that we don't end up with multiple versioning schemes."

— @pja-ant, 2025-11-21, [#1848 comment](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1848#issuecomment-3560817235)

---

## tulshi's positions

**Version belongs in the capability key (identifier):**

> "The versions must be specified with their names in the ServerCapabilities and
> ClientCapabilities sections because the implementation will have to be aware of which specific
> version it has implemented."
> ```json
> "extensions": {
>   "com.modelcontextprotocol/greetings/1.1": { "defaultLanguage": "MR-IN" }
> }
> ```

— @tulshi, 2025-11-21, [#1848 comment](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1848#issuecomment-3564789123)

**Concedes statelessness kills negotiation:**

> "There can probably be no negotiation in a stateless protocol, so if we're thinking of going
> stateless (for other reasons), then we will have to assume that there is no ability to
> negotiate extensions."

— @tulshi, 2025-12-01, [#1849 comment](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1849#issuecomment-3598724442)

**Counter-proposal — Server Card + require/request/support, citing OpenID SSF prior art:**

> "We could use the server's Server Card to specify what it supports, and within those, what it
> requires. […] we have a similar capability in the OpenID Shared Signals Framework for events.
> See 'events_supported', 'events_requested', 'events_delivered'. […] the 'tools/list' call
> could potentially specify which extensions are required for each tool."

— @tulshi, 2025-12-01, [#1849 comment](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1849#issuecomment-3598724442)

---

## The question is still live and blocking real work (ragsvasan, 5 months later)

> "This SEP directly depends on the extension negotiation framework proposed here. We've drafted
> a proposal for protocol-level tool execution middleware hooks (ingress/egress interceptors for
> DLP, audit logging, rate limiting, and observability) that would be delivered as a negotiable
> capability extension under the #1849 model. […] Would appreciate any feedback on whether the
> capability declaration shape in that proposal is compatible with where #1849 is heading —
> particularly around **versioning per hook vs. per capability block.**"

— @ragsvasan, 2026-04-21, [#1849 comment](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1849#issuecomment-4289613864)

---

## The arc to point at in the WG

1. **Nov 2025** — tulshi proposes central versioning (#1848) + central negotiation (#1849).
2. **Nov 26 2025** — pja-ant pushes back hard and lands on "let extensions define their own
   negotiation."
3. **Dec 2025** — tulshi concedes statelessness removes negotiation; both threads go quiet.
   #1848 is dormant after this.
4. **Apr 2026** — SEP-2663 (Tasks) is created and goes Final doing exactly the per-extension
   thing: per-request capability in `_meta`, `-32003` for a hard requirement, no central version
   handshake. The debate is settled *by shipping*, in pja-ant's direction.
5. **Apr 2026** — ragsvasan shows the *granularity* question (versioning per hook vs. per block)
   is still open and now blocking a second real extension.

A Tasks-local versioning convention (this RFC) sits exactly in the gap step 5 names: it does not
reopen central negotiation, and it answers "how does one extension version itself and declare its
spec dependency" — the question Tasks already faces and interceptors will next.
