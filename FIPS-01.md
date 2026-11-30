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

## References

- [TIP-01](./TIP-01.md) — the events carried here
- [TIP-02](./TIP-02.md) — the payment asset
- [HTTP-01](./HTTP-01.md) — the same interface over HTTP; the correspondence is deliberate
- [HTTP-03](./HTTP-03.md) — usage endpoint reused verbatim
- [NOSTR-01](./NOSTR-01.md) — advertisement transport
