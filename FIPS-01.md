# FIPS-01 - FIPS mesh interface

---

**Status: discussion draft. Not a ratified spec.** `FIPS-01` is a placeholder number; the number and
scope may change during review. Nothing here is normative yet.

**Depends on:** [TIP-01](./TIP-01.md), [TIP-02](./TIP-02.md) · **Related:**
[HTTP-01](./HTTP-01.md), [HTTP-03](./HTTP-03.md), [NOSTR-01](./NOSTR-01.md)

## Scope

This spec describes how a customer and a TollGate exchange [TIP-01](./TIP-01.md) events when the path
between them is a FIPS mesh rather than a local network.

It exists because [HTTP-01](./HTTP-01.md) assumes two things a FIPS mesh does not have: an IP address
the customer can reach, and a DNS name with a certificate for it. Neither is required here, and the
customer's identity is established by the transport rather than derived by the seller.

The data model is unchanged. This spec carries [TIP-01](./TIP-01.md) and [TIP-02](./TIP-02.md)
verbatim; only the carriage differs.

## Why an interface and not a medium

FIPS is not a physical link. It runs over whatever the node has — Ethernet, WiFi, a cellular modem, a
serial line — and presents one address space above them. It therefore belongs beside
[HTTP-01](./HTTP-01.md) and [NOSTR-01](./NOSTR-01.md) in the Interface layer, not beside WIFI-01 in the
Medium layer.

**This placement is arguable, and reviewers should overrule it if they disagree.** An earlier draft of
this file argued the opposite — that the mesh is a Medium, by the same reasoning that makes WIFI-01 one,
since WIFI-01 is titled "Beacon Frame Advertisement" and *how a client discovers a gate on a link* is a
capability of the link. The counter-argument, which this draft accepts, is that the README defines the
Interface layer as *"the communication method used for negotiation (advertisement, payment, session
management)"* — and everything normative here is negotiation: `POST /` with a token, `GET /usage`, a
`kind=1022` session. The mesh's physical aspects are out of scope.

The layer question should not be settled by which pull request happened to merge first. If the Medium
reading is preferred, this file splits cleanly: the interface obligations stay, and the medium keeps the
discovery discussion in [Appendix A](#appendix-a--what-a-paid-exit-advertises-today-informative).

## Naming and reachability

A FIPS node is named by its npub. Its mesh address is derived from its public key:

```
fd || sha256(pubkey)[0..15]
```

16 bytes, an IPv6 address in `fd00::/8`. The derivation needs no allocation, no lease and no
negotiation.

A TollGate MUST be reachable at its npub on the mesh, at the port it serves. The port is a dialling
hint, not an identity, and this spec does not fix it.

Where a TollGate advertises its reachability in a [TIP-01](./TIP-01.md) advertisement, it SHOULD do so
with the endpoint tag defined for that purpose rather than with a tag of its own.

## Identity

The outer source address of a FIPS packet **is** the sender's identity. Every packet is encrypted and
authenticated end to end by the mesh handshake, and the address is a deterministic function of the
public key.

The property to state, in the direction that matters: **a node cannot present a source address it does
not hold the key for.** The address is derived *from* the key, so a third party cannot send from another
node's address, and no field of a request needs to assert who the sender is.

Consequently, on this interface:

- A TollGate MUST identify the customer by the **source address of the request**.
- A TollGate MUST NOT require a `device-identifier` tag, and MUST NOT require an
  [HTTP-02](./HTTP-02.md) `/whoami` exchange, for identity.
- A session event SHOULD carry `p` set to the customer's npub. Unlike [HTTP-01](./HTTP-01.md), where
  such a value is merely asserted, here it is authenticated by the source address.
- Where a `device-identifier` is present it is advisory, and MUST NOT be used to grant or deny access.

This is the substantive difference from [HTTP-01](./HTTP-01.md). There, the seller derives a device
identifier from the request's network context and the customer must send it back, because a link-layer
identifier is not something a customer can prove. Here nothing needs proving.

> **Known tension.** [TIP-01](./TIP-01.md) currently lists `device-identifier` as required on the
> session event. This spec cannot satisfy that and still identify the customer by source address. The
> resolution is either a TIP-01 change making the tag conditional, or carrying the FIPS address as the
> tag's value under a new type. This spec does not choose between them; it is a cross-spec decision.

## Payment

A `POST /` carrying a bearer asset token in the request body, as [HTTP-01](./HTTP-01.md), MUST be
accepted when the request arrives over the mesh.

- The body MUST be the token, unmodified, exactly as in [HTTP-01](./HTTP-01.md). No envelope and no
  re-encoding.
- An accepted payment MUST return a `kind=1022` session event.
- A rejected payment SHOULD return a `kind=21023` notice event.
- The `allotment` and `metric` tags are unchanged from [TIP-01](./TIP-01.md).

A TollGate SHOULD serve this with an [HTTP-01](./HTTP-01.md) server bound to its mesh address. That
reuses [HTTP-01](./HTTP-01.md) with no new payment encoding, gives implementers
[HTTP-02](./HTTP-02.md) and [HTTP-03](./HTTP-03.md) for free, and is the composition pattern the
protocol README describes for one interface over different media.

A native FIPS service method carrying the same bodies is **not** specified here. A TollGate MAY define
one; if it does, it MUST carry the same [TIP-02](./TIP-02.md) token and produce the same `kind=1022`
session event. This spec deliberately names no endpoint for it, because no such endpoint exists in any
ratified spec.

### Establishing that a proof is unspent, without the mint

This matters on a mesh, where one side may reach the mint intermittently or not at all.

- **For ordinary (unlocked) proofs, the mint is the only authority.** Offline verification establishes
  that the token decodes, that the keyset is known and that the amounts are well formed; it does not
  establish that the proofs are unspent. [NUT-12](./TIP-02.md) DLEQ proofs additionally show that a
  signature corresponds to a proof the sender blinded, which is a statement about *issuance*, not about
  *spending*. A `NUT-07` `UNSPENT` answer is a snapshot: a second spender can race it, so it never
  substitutes for redemption. Only the mint's acceptance of the spend is final.
- **For proofs locked to the receiver's own key, a receiver may rely on its own spent-stack instead.**
  Under NUT-11 P2PK conditions, the mint requires a signature from the private key named in the proof's
  `Secret.data`. A receiver that is the sole holder of that key, and that durably records every proof
  it has spent, can conclude that a proof absent from that record has not been spent by anyone else:
  nobody else can satisfy the mint's lock. In that case the local check may be answered without a mint
  round trip. A proof merely locked to the *payer* does not have this property for the receiver; it is
  not a proof the receiver can redeem or use for this optimisation.

  This is a **reduced-interaction** mode, not a zero-trust one. It holds only while all of the
  following are true, and an implementation adopting it SHOULD state which it can actually assert:

  1. the lock genuinely restricts spending to key holders (the mint enforces the condition);
  2. the receiver's spent-stack is durable, and is written before the service is granted — a crash
     that loses a spend record turns a paid proof into a free one;
  3. no copy of a proof was ever given to a third party, because a released copy can be spent
     elsewhere and the receiver would not learn of it;
  4. redemption still happens when the mint is reachable, because the local record proves
     *not-spent-here*, never *redeemed*.

  Point 4 is the one that is easy to lose. A local spent-stack lets a receiver begin serving sooner; it
  does not settle the payment. Settlement remains a mint operation, and a receiver that never reaches
  the mint is holding an unredeemed claim, not money.

**Use on the mesh.** A customer can arrive on a network where the mint is unreachable, holding proofs
it prepared in advance and locked to the party it intends to pay. The receiver can then decide whether
to serve without a mint round trip, provided it keeps the record described above. This is the
practical shape of "pay before you have connectivity": the proofs were prepared while the customer did
have it, and the lock plus a local spent-stack is what substitutes for the check that cannot be made.
Where proofs are ordinary rather than locked, none of this applies and the payer must instead rely on
the receiver redeeming at the mint — which is the arrangement [FIPS-01](./FIPS-01.md) assumes elsewhere.

## Usage

A `GET /usage` request over the mesh MUST behave as [HTTP-03](./HTTP-03.md): `200 OK`, body
`[usage]/[allotment]` in the session's metric, and `-1/-1` when there is no active session.

The TollGate MUST derive the customer from the source address rather than from a `device-identifier`.

## Discovery

### A relay reachable over the mesh

A customer on a TollGate's own access network has, by construction, no upstream until it has paid. A
public Nostr relay is therefore unreachable at exactly the moment discovery matters — it cannot
bootstrap a first sale.

A TollGate that publishes advertisements SHOULD therefore name at least one relay reachable **over the
mesh**, addressed as a mesh service rather than by a DNS name or an IP address. Such a relay needs no
certificate, because the mesh already authenticates it.

### Local discovery

The FIPS library publishes and browses the DNS-SD service type `_fips._udp.local.` on the local link,
carrying the npub in its TXT record. It is opt-in, disabled by default, and does not cross routed
boundaries.

Where that is enabled, a TollGate SHOULD be discoverable through it. Where it is not, this spec MUST NOT
depend on it. The advertisement is unauthenticated: a routing hint, never an identity assertion.

## What this interface does not have

Stated plainly, because implementers otherwise assume them. These are the shape of the medium, not
deferred work.

- **No name resolution.** A `.fips` name is resolved by computation from the npub. There is no public
  record to delegate.
- **No certificate authority and no TLS.** Authentication is per packet, from the node's own key. There
  is no certificate to obtain, renew or chain, and none is missing.
- **No cookies and no browser state.** A customer on this path is a program or an app.
- **No captive portal interception.** A mesh peer is not redirected; it addresses the TollGate
  directly. Gating devices that cannot run FIPS is a gateway concern, not an interface concern, and is
  out of scope here.
- **No fixed port.** The port is a dialling hint.

## Conformance

A FIPS-01 conformant TollGate:

- **MUST** be reachable by npub on the mesh.
- **MUST** identify the customer by the source address of the request, and **MUST NOT** require a
  `device-identifier` or a `/whoami` exchange for identity.
- **MUST** accept a `POST /` carrying a bearer [TIP-02](./TIP-02.md) token and return a `kind=1022`
  session event on success, with `allotment` and `metric` per [TIP-01](./TIP-01.md).
- **MUST** answer `GET /usage` per [HTTP-03](./HTTP-03.md).
- **SHOULD** serve `GET /` with a `kind=10021` advertisement when it offers one.
- **SHOULD** publish its advertisement to at least one relay reachable over the mesh.
- **SHOULD** carry `p` set to the customer's npub in the session event.
- **MAY** define a native FIPS service method for payment, carrying the same token and producing the
  same session event.
- **MAY** additionally implement [HTTP-01](./HTTP-01.md) on a physical interface.

Deliberately out of scope, and deferred rather than redefined here:

- A payment-model tag — defer to the TIP that ratifies it.
- Endpoint advertisement and transport naming — defer to the TIP that defines the endpoint tag.
- Session scope (`link` / `e2e`) and a transport identifier — defer to the TIP that defines scope. A
  FIPS exit selling the path to the internet is an end-to-end sale, not a single link.
- Session lifecycle, pause, renewal and exhaustion — defer to the TIP that defines session states.
- The FIPS library's own reachability advertisement, and any exit-side advertisement, as normative
  TollGate events. They advertise reachability for a different layer; they are not
  [TIP-01](./TIP-01.md) events.

## How this was derived

Written from the [TIP-01](./TIP-01.md), [TIP-02](./TIP-02.md), [HTTP-01](./HTTP-01.md) and
[HTTP-03](./HTTP-03.md) texts, from the FIPS library's address derivation and DNS-SD documentation, and
from the published documentation of an existing paid-exit service over FIPS.

**Not verified by test.** No FIPS node and no mesh were available when this was written, so nothing here
was exercised against a running implementation. The claims that most need a lab are: that an
[HTTP-01](./HTTP-01.md) server bound to a mesh address behaves as [HTTP-01](./HTTP-01.md) describes, and
that the mesh-hosted relay is the right bootstrap where mDNS is unavailable.

## Appendix A — what a paid exit advertises today (informative)

**Informative, not normative.** The event in this appendix is published by an existing paid-exit
service over FIPS. It is **not** a [TIP-01](./TIP-01.md) event and nothing in this spec depends on it.
It is recorded here because an implementer that wants an existing exit to be findable by TollGate
clients needs to know what is already on the wire, and because the shape of that event is the argument
for the vocabulary changes in Appendix B.

### The event

Kind **30078** (NIP-78 application data), marked `d` = `fips-exit`:

```json
{
    "kind": 30078,
    "pubkey": "<the exit's fips key>",
    "tags": [
        ["d", "fips-exit"],
        ["v", "1"],
        ["access", "open" | "allow-list" | "paid"],
        ["price", "<millisatoshi per gigabyte>"],
        ["pay", "bolt11", "cashu", "onchain"],
        ["port", "<tcp port on the exit's fips address>"],
        ["mint", "<url>"],
        ["package", "<id>", "<bytes>", "<sat>", "<days>"],
        ["expiration", "<unix seconds>"]
    ],
    "content": ""
}
```

Bounds, read from the exit's canonical tag writer and reader rather than from prose:

| Tag | Required | Bound |
|---|---|---|
| `v` | yes | the tunnel contract; a client MUST list only versions it implements |
| `access` | yes | `open`, `allow-list`, `paid` |
| `expiration` | yes | in the future, and not more than 31 days ahead |
| `name` / `about` | no | 40 / 200 characters, one line each |
| `price` | paid | millisatoshi per 10^9 bytes, 1 to 10^12 |
| `pay` | paid | at most 8 methods, none twice |
| `port` | paid | 1 to 65535 |
| `mint` | paid | at most 4, each at most 256 bytes, none twice |
| `package` | paid | at most 8, ids distinct; id 1–20 of `A-Z a-z 0-9 . _ -`, bytes to 10^15, sat to 10^11, days to 3660 |

Numbers are written one way: digits, no sign, no leading zero. `content` is empty.

### Its own rule, which this spec endorses

The exit's implementation states it plainly: *"An advert is a hint. A client lists exits from it, and
asks the exit itself for its terms, over the mesh, before it pays. Nothing but the author is to be
trusted: not the price, not the country, and never a mint."* That is the same position as this spec's
Discovery section — a routing hint, never an identity assertion — and the same position as
[TIP-01](./TIP-01.md): the advertisement is not the sale.

## Appendix B — vocabulary gaps, and what would close them (informative)

The exit's vocabulary and [TIP-01](./TIP-01.md) / [TIP-02](./TIP-02.md) were designed independently.
Some of the gap is closable by the exit alone; the rest is this protocol's debt. Recording both keeps
the ask directed at the right party.

### Closable by the exit, additively

| This exit | TIP-01 / TIP-02 | Converts? |
|---|---|---|
| `price` (msat per 10^9 bytes) | `price_per_step` per `step_size` of `metric` | **Yes, exactly** — emit `metric=bytes`, `step_size=1000000000` and the rate becomes one step |
| `mint` (≤4) | `price_per_step`'s `<mint_url>` | **Yes** — one row per accepted mint |
| `pay` = `cashu` | `<bearer_asset_type>` fixed to `cashu` | Only when the exit offers `cashu`; the other methods do not convert |
| `price` with no unit | `<unit>` | **Not as written.** "GB" exists only as a source constant, so a reader of the advert alone cannot tell decimal GB from GiB — a 7% error. An explicit unit closes it |

The highest-value change is the first: emit `metric`, `step_size` and `price_per_step` beside `price`.
Every number already exists in the exit; nothing breaks; any TIP-02 client becomes able to read it.

### This protocol's debt, not the exit's

| The exit has | TIP-01 / TIP-02 has | Note |
|---|---|---|
| `package [id, bytes, sat, days]` — volume discounts at a **better rate** | `min_steps` — a purchase **floor** | Not the same incentive, and not expressible by either. `min_steps` sets a minimum; a package lowers the unit price |
| `expiration` (NIP-40) | nothing | The exit is **ahead** here. An advertisement with a TTL is strictly better than one without |
| `access` = `open` / `allow-list` / `paid` | nothing | TIP-01 assumes every gate is sellable to anyone |
| `pay` beyond Cashu | `<bearer_asset_type>` is fixed to `cashu` | TIP-02 cannot express "this gate takes Lightning" at all |
| `country`, `name`, `about` | nothing | Cosmetic; no interoperability value |

**The structural point:** TIP-01 is a linear price plus a floor. This exit is tiered discounts and no
floor. Neither vocabulary expresses the other, and no amount of renaming fixes it — the tier needs a
tag this protocol does not have, and the TTL is a tag the exit already has and this protocol does not.

The honest split is therefore small: **two additive tags asked of the exit** (`metric` / `step_size` /
`price_per_step`, and a unit on `price`), and **three issues owed by this protocol** (an access mode, an
advertisement TTL, and a bearer-asset type that is not hardcoded to Cashu).

### The cheapest interoperability win, needing no agreement

An exit that emits a `kind=10021` advertisement **alongside** its own event — only when `access=paid`
and `pay` includes `cashu` — becomes findable by every existing TollGate client with zero new software
on either side and no change to this spec. Both events are generated from the same terms, so they
cannot drift without the exit noticing.

## References

- [TIP-01](./TIP-01.md) — the events carried here
- [TIP-02](./TIP-02.md) — the payment asset
- [HTTP-01](./HTTP-01.md) — the same interface over HTTP; the correspondence is deliberate
- [HTTP-03](./HTTP-03.md) — usage endpoint reused verbatim
- [NOSTR-01](./NOSTR-01.md) — advertisement transport
