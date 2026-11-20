# Pill Vocabulary

Attribute pills are a controlled vocabulary, not free text. Every pill on every
card across the site draws from the list below, so a tag means the same thing
wherever it appears. Each card carries at most five pills, so it stays
scannable at a glance.

---

## Canonical vocabulary

### General tier (76 tags)

- jurisdiction (11): `🇺🇸 usa` · `🇨🇦 canada` · `🇨🇭 switzerland` · `🇸🇪 sweden` · `🇩🇪 germany` · `🇳🇱 netherlands` · `🇫🇷 france` · `🇪🇸 spain` · `🇬🇮 gibraltar` · `🇨🇾 cyprus` · `🇮🇳 india`
- platform & distribution (13): `🍎 apple only` · `android only` · `windows only` · `macos only` · `linux only` · `all platforms` · `desktop app` · `web-based` · `browser extension` · `f-droid` · `esim only` · `mvno` · `us only`
- price (4): `free` · `free tier` · `paid` · `one-time purchase`
- source (3): `open source` · `partially open source` · `closed source`
- encryption & protocols (10): `e2ee` · `e2ee always` · `e2ee optional` · `zero-knowledge` · `post-quantum` · `pgp` · `fido2` · `totp` · `wireguard` · `encrypted dns`
- verification (4): `audited` · `audited no-logs` · `no logs` · `ram-only`
- identity & anonymity (8): `anonymous signup` · `no account` · `no identifier required` · `no phone number` · `cash accepted` · `crypto accepted` · `minimal data collection` · `metadata-resistant`
- architecture (10): `federated` · `self-hostable` · `peer-to-peer` · `decentralized` · `onion-routed` · `multihop` · `local-first` · `works offline` · `cloud` · `nonprofit`
- features (9): `ad blocking` · `anti-fingerprinting` · `customizable` · `aliasing` · `reply-from-alias` · `virtual cards` · `real-time collaboration` · `imap/smtp` · `no algorithmic feed`
- engine (4): `chromium` · `gecko` · `webkit` · `openstreetmap`

Jurisdiction tags are open-ended: a new flag enters the vocabulary whenever a
carded service is incorporated in a country not yet listed. Jurisdiction is
priority #2 in the cap order below, and dropping it would hide a core trust
fact, so it's always added rather than skipped.

### Second tier

Scoped to the OS and Encryption categories, where a handful of tools need a
trait no general-tier tag captures:

`immutable` (Secureblue) · `amnesic` (Tails) · `compartmentalized` (Qubes OS) ·
`hidden volumes` (VeraCrypt) · `verified boot` (GrapheneOS) · `sandboxed play`
(GrapheneOS)

Extend this tier only when a future OS or encryption tool needs a
category-specific trait that doesn't fit anywhere in the general tier.

---

## The five-pill cap

No card carries more than five pills. When a service has more qualifying
facts than that, keep them in this order (highest priority keeps its slot):

1. verification/trust (`audited`, `audited no-logs`, `zero-knowledge`; `no
   logs` is treated as part of this family)
2. jurisdiction
3. price model (always keep one)
4. differentiating architecture/identity tags (a trait unique among a
   category's peers outranks one that's standard for the category)
5. gap-fills (see below) — first to drop

Two cards are exempt from the cap by standing exception: Telegram and
IceDrive. Every other card follows the priority order above.

---

## Gap-fills

A gap-fill is a pill inferred from public information about a service rather
than stated outright in its card copy — added to round an entry out when the
explicitly-stated facts don't reach five. Gap-fills sit at the bottom of the
cap's priority order, since they're the least load-bearing tag on a card.

**Exception:** a gap-fill survives ahead of other trims when losing it would
strip the trait that defines the service's category membership. Ente Auth
keeps `totp` even though it's a gap-fill, because TOTP support is the reason
the product exists in the first place.

A related case is the `open source` tag on well-documented open-source
projects (Fedora, Arch, NixOS, Tor, and similar): the tag can be applied on
public record even when a card's own prose doesn't restate it, since the
project's license and source availability are independently verifiable.
