# ConsentShield Swift SDK (skeleton)

> Status: **Tier 3 — mobile, scaffold only.** No code yet. The API surface design is gated on the ABDM mobile-launch trigger per CLAUDE.md and ADR-1028 §Decision. This repo exists to make the sibling-package boundary uniform per ADR-1029 / ADR-1030.

## Why no code yet

The mobile SDK is a fundamentally different surface from the server-side SDKs (Tier 1 hand-rolled Node/Python/Go; Tier 2 generated Java/.NET/PHP):

- **No `cs_live_*` keys client-side.** Embedding a server-grade API key in a mobile binary leaks it. Mobile SDKs cannot call `/v1/consent/verify` or `/v1/consent/record` with the same auth shape.
- **The mobile SDK renders banners and captures events.** The customer's *backend* is the actual ConsentShield caller, with a delegated mobile-token / device-binding scheme that does not exist yet on the server.
- **Different distribution.** Swift Package Manager + CocoaPods + (eventually) static binary frameworks for ObjC interop. Nothing like npm / pip / Go module proxy.

## When this will be built

The trigger is the ABDM mobile launch path (per CLAUDE.md "ABDM mobile trigger"). Until then, this repo is reserved namespace + Apache-2.0 LICENSE + NOTICE so that:

1. The sibling-repo layout under `aiSpirit/consentshield-packages/` is uniform across all eight SDK targets.
2. When build work begins, there is a clean repo to push to without having to retroactively renumber or re-licence.
3. External signals (RFP responses, partner asks) that mention "Swift SDK" can point at this repo as a roadmap artefact.

## What lands when build starts

A new ADR (ADR-1030 amendment or a successor) will scope:

- Swift Package Manager package definition (`Package.swift` with `swift-tools-version:5.9` baseline)
- The mobile auth model (device-binding + short-lived mobile JWT minted by the customer's backend)
- The banner-render protocol (config fetch + render + event capture)
- The event-capture protocol (queue + flush to customer backend, never directly to ConsentShield)
- iOS 16+ baseline; CocoaPods + SPM dual distribution
- Compliance contract — to the extent it survives the auth-model change (4xx still ALWAYS surfaces; fail-CLOSED default; trace-id round-trip)

## Out of scope for the skeleton

No code, no `Package.swift`, no `Sources/`, no tests. Adding any of those before the mobile auth model is decided would be deleted in the first build commit.

## License

Apache-2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
