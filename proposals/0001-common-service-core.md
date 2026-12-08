# Proposal 0001 — Common service/lease/quote/meter core + transport profiles

**Status:** Draft proposal for discussion. Not a TIP yet. No implementation in this PR.
**Date:** 2026-12-08
**Related:** TIP-01, TIP-02, HTTP-01/02/03, NOSTR-01, WIFI-01; the paid multi-WAN
bonding plan; FIPS exit/ingress; micro-vpn-ansible; SHC VPN; `tg-mptcp-server`.

## Summary

TollGate currently has several working but overlapping models: an L2/MAC captive
portal (`:2121`), a Role B upstream-peer wire (`tollgate-net`, `:4747`), and
Cashu/L402 package flows. They cover router internet access and some peering well,
but they do not express public ingress ports, a service catalog, port leases,
quotes/commitment, per-service/per-leg metering, durable leases/receipts, or
transport-independent identity.

This proposal splits the protocol into:

1. **A common service/lease/quote/meter core** — transport-independent data model,
   identity, service catalog, leases, quotes/commit, meters, receipts, admission,
   discovery, errors.
2. **Transport profiles** — L2 portal, upstream peer, FIPS exit, WireGuard exit,
   public ingress, HTTP/L402. Profiles carry the current wires and deployment
   details; the core carries the semantics.

TIP-01/02 remain valid as the **L2/HTTP portal profile**. `tollgate-net` remains
valid as the **upstream-peer profile**. No existing wire is removed by this
proposal.

## Motivation / use cases

The same protocol family is being asked to cover all of:

1. **Router internet access** — a router/customer buys time/data from a Wi-Fi or
   Ethernet portal.
2. **Paid multi-WAN bonding** — a home/router buys one or more upstream legs from
   a VPS; each leg is metered; the far end reassembles MPTCP; the payer pays per
   byte, with leg attribution and atomic multi-leg purchase.
3. **Paid egress** — a FIPS/WireGuard client sends its internet traffic through an
   exit; the exit sells data packages and meters per client/service.
4. **Public ingress** — an ordinary internet user reaches a public IP/port on an
   exit/gateway, which forwards to an authorized FIPS/WireGuard client; the
   customer buys a port lease/package; the gateway meters and enforces.
5. **Peering/market** — a gateway discovers another, gets a quote, commits to one
   or more legs, receives a leg-attributed receipt, and settles in Cashu.

Today these are separate products/protocols. A single product/control plane could
sell all of them if the protocol had the right core.

## Current models

| Model | Where | Identity | Meter | Payment | Gap |
|---|---|---|---|---|---|
| L2/MAC portal | `tollgate-module-basic-go`, `ndsctl`, `:2121` | MAC/device | time/data | Cashu packages | No VPS, public ingress, per-leg, quotes/leases |
| Role B upstream peer | `tollgate-rs` `tollgate-net`, `:4747` | announced pubkey, address-bound | per-peer directional bytes | Cashu channels | No routing/leg attribution, ports, durability, receipts |
| L402/Cashu packages | micro-vpn-ansible, `fips-exit-gate`, `nostr-vpn` exits | account/npub/source address | package/time/data | L402/Cashu/BTCPay | No common lease/quote, no ingress, no per-leg |
| Paid multi-WAN plan | `ho-work/docs/plans/mptcp-tollgate-paid-bonding-prompt.md` | pubkey Role B | per-leg bytes | Cashu | Open: per-subflow attribution, atomic multi-leg, journaling |
| FIPS exit | `fr34aky/fips-exit`, `fips-exit-gate` | FIPS npub/source address | per-service egress bytes | Cashu packages | Egress only; no public ingress |
| WireGuard ingress | micro-vpn-ansible, SHC VPN | WireGuard key/account | config fee/subscription | L402/Cashu/Blesta | No common port lease/meter; fixed vs per-forward |

## Problems

### Where the current protocol is over-specified

| Over-specified | Why it hurts | Where it belongs |
|---|---|---|
| L2/MAC/`ndsctl` in the “protocol” | A public VPS has no L2/MAC; the paid multi-WAN plan explicitly rejects extending the `:2121` path for a bonding server | `l2-portal` profile |
| IP address as payer identity | A multi-address bond is deliberately several addresses; plain-IP identity is a defect for it; any subflow can be shared | Core pubkey/FIPS/WireGuard identity; MAC/IP are aliases |
| Port numbers as protocol constants (`:2121`, `:4747`) | Deployment choices, not semantics | Profile/transport configuration |
| nftables map syntax and `from_payer_weight` defaults | `update @map` is `EOPNOTSUPP` on stock nft; maps are mechanism, not semantics; the weight default has a trap | Core directional per-service/per-leg counters; gateway uses named counters/quotas |
| “TollGate does not influence routing” | Fine for a simple peering meter; wrong for MPTCP bonding, where the product is per-leg price/rate/attribution and leg selection | Core routing intent or a separate routing orchestrator |
| Price/budget outside the channel as a complete design | Leaves no quote → commit → lease handshake for ports/services; no atomic multi-leg | Core quote/commit/lease; price may stay outside the channel |
| Two peer models with no reconciliation | Cashu/HTTP `:2121` and `tollgate-net` differ in identity, wire, pricing unit and settlement | One entitlement/meter core; both become profiles |
| Per-peer session state as the only state | Restart is not a blip; unknown peers are silently dropped; no leases/top-ups/receipts | Core durable sessions/leases, errors, receipts |

### Where it is under-specified

- **Service catalog** — what is sold: egress data, ingress port, bonding leg,
  router access; price/package/availability.
- **Port/ingress lease** — public IP/port/protocol, target FIPS/WireGuard device,
  uniqueness, expiry, DNS/reverse DNS, TLS/ACME, health check.
- **Quotes and commitment** — price/rate/package, availability, quote expiry,
  atomic purchase, rollback, top-up.
- **Per-service/per-leg metering** — ingress vs egress, per port, per subflow/leg,
  post-conntrack, retransmit accounting, durable journaling, receipts.
- **Atomic multi-leg purchase** — several upstream legs, leg attribution, rollover;
  neither the Go nor Rust stack expresses this today.
- **MPTCP participation** — per-upstream byte attribution while the kernel migrates
  bytes mid-flow; the reference says TollGate does not influence routing.
- **Identity proof** — pubkey + transport binding (FIPS/npub, WireGuard, mTLS);
  MAC/IP aliases; multi-address; per-leg.
- **Durability/errors** — restart, lease expiry, exhausted budget, top-up,
  unknown-peer error, replay/idempotency.
- **Discovery/advertising** — capability/service/endpoint/price/package/port-range
  tags; versioned; extension path; the advert parser’s `switch tag[0]` with no
  default is a fragile compatibility point.
- **Abuse/AUP/privacy** — public ingress needs source filtering, rate limits, DDoS,
  exit-host/LAN isolation, logging posture.
- **Settlement** — refunds, receipts, leg-attributed settlement, mint trust, Cashu
  replay/double-spend, offline top-up.

## Proposed split

### Layer 1 — common core (Protocol)

The core is transport-independent. It MUST NOT mention L2/MAC, a specific IP
address as identity, a fixed port, nftables, or one implementation’s wire.

#### Identity

- `payer_id`: canonical payer identity.
  - `nostr`: Nostr pubkey / FIPS npub.
  - `fips`: FIPS npub plus derived `fd00::/8` address.
  - `wireguard`: WireGuard public key.
  - `mtls`: certificate identity.
  - `account`: only where a profile explicitly requires it.
- `identity_proof`: how the transport proves the identity (FIPS source address,
  WireGuard handshake, mTLS, signed event).
- `aliases`: MAC, IP, device label — local aliases, never the payer key.
- `legs`: one payer may have several addresses/legs; all map to the same payer
  budget; per-leg metering is separate.

#### Service

`service` describes what is sold:

```json
{
  "type": "egress | ingress | bonding | portal",
  "endpoint": "<profile-specific>",
  "target": "<FIPS address | WireGuard key | device id>",
  "protocol": "tcp | udp | any",
  "ports": {"public": "443", "target": "8443"},
  "dns": {"name": "example.org", "reverse": "..."},
  "tls": {"mode": "acme | provided | none"},
  "health": {"type": "tcp", "interval": 60},
  "aup": "<profile-specific>"
}
```

#### Lease

`lease` is the missing object for ingress ports and bonding legs:

```json
{
  "lease_id": "...",
  "service_id": "...",
  "payer_id": "...",
  "public_ip": "203.0.113.10",
  "protocol": "tcp",
  "port": 443,
  "port_end": 443,
  "target": "fd...:8443",
  "unique": "ip+protocol+port",
  "issued_at": 0,
  "expires_at": 0,
  "quota": {"bytes": 0, "seconds": 0},
  "state": "quoted | committed | active | expired | revoked"
}
```

A lease is unique per public IP + protocol + port/range (or per dedicated IP).
The core defines the uniqueness constraint; the control plane enforces it.

#### Quote / Commit

- `quote` carries price/rate/package, availability, expiry and the service/lease
  proposal. Price may stay outside the payment channel.
- `commit` atomically purchases one or more services/legs:
  - all-or-nothing for multi-leg;
  - rollback on failure;
  - idempotency key;
  - `commit` returns leases and the first meter/receipt identifiers.
- A `top_up` is a commit against an existing lease/session.

#### Meter / Receipt

- `meter` describes directional counters per service, port and leg:
  - `units_to_payer` / `units_from_payer` for the peer;
  - ingress/egress per port;
  - per `leg_id` / `subflow_id`;
  - post-conntrack so several peers can share one interface;
  - durable across restart; journal before enforcement.
- `receipt` is leg-attributed and replay-safe:
  - payer/service/lease/leg;
  - bytes/time;
  - package/settlement reference;
  - signature/mac.

#### Admission / Error

- `admission` carries access level, rate, remaining budget, top-up requirement.
- Unknown/exhausted/expired peers receive an explicit error or redirect; never a
  silent drop.
- Restart/lease expiry/top-up are defined states.

#### Discovery

- Versioned capability advert:
  - `service` types (egress/ingress/bonding/portal);
  - endpoint(s);
  - packages/prices;
  - supported protocols/ports/ranges;
  - identity/transport profile;
  - version and extension tags.
- Unknown tags must be ignorable **by design**, not by accident; version and
  capability negotiation are explicit.

### Layer 2 — profiles (Interface / Medium)

| Profile | Current implementation | Identity | Wire | Use |
|---|---|---|---|---|
| `l2-portal` | `tollgate-module-basic-go`, `:2121`, `ndsctl` | MAC/device; L2 | HTTP/NOSTR/WIFI | Router internet access |
| `upstream-peer` | `tollgate-rs` `tollgate-net`, `:4747` | announced pubkey + IP binding | `tollgate-net` | Peering/bonding |
| `fips-exit` | `fr34aky/fips-exit`, `fips-exit-gate` | FIPS npub/source | FIPS mesh + SOCKS/exit | Paid egress |
| `wireguard-exit` | micro-vpn-ansible, SHC VPN | WireGuard pubkey/account | WireGuard/AmneziaWG | Paid egress |
| `ingress` | proposed (FIPS/WireGuard) | FIPS/WireGuard target | public port → overlay | Public ingress |
| `http-l402` | micro-vpn, fips-exit-gate | account/source | HTTP 402/L402 | Config/package purchase |

The existing TIP-01/02/HTTP/WIFI documents are the `l2-portal` profile. The
existing `tollgate-net` is the `upstream-peer` profile. New profiles are additive.

## Use-case mapping

| Use case | Core objects | Profile | Notes |
|---|---|---|---|
| Router internet access | Identity, Service, Lease (time/data), Meter | `l2-portal` | Existing TIP-01/02 |
| Paid bond | Identity, Service (bonding), Quote/Commit (multi-leg), Lease, Meter per leg, Receipt | `upstream-peer` | Role B; routing intent; E2-R gate |
| Paid egress | Identity, Service (egress), Quote/Commit, Meter per service, Receipt | `fips-exit`, `wireguard-exit` | Packages; Cashu |
| Public ingress | Identity, Service (ingress), Lease (public port), Quote/Commit, Meter per port, Receipt | `ingress` | New; FIPS core unchanged |
| Peering/market | Quote/Commit, Lease, Meter, Receipt, Discovery | `upstream-peer`, `ingress` | Atomic multi-leg; settlement |

## Metering semantics

- Directional counters per service, port and leg; `units_to_payer` /
  `units_from_payer` for peers.
- Post-conntrack so several peers can share one interface.
- Durable: journal before enforcing; replay-safe receipts.
- No mandated nftables map syntax; gateways may use named counters/quotas,
  `policy drop`, terminal drop.
- MPTCP: per-leg attribution while the kernel migrates bytes; the protocol must
  carry a leg/subflow identity; the E2-R experiment decides the routing model.
- Retransmit accounting: the payer must not pay the server’s retransmissions; the
  meter must be attached on the correct side of NAT/forwarding.

## Routing / MPTCP

The current reference says TollGate does not influence routing. That is too strong
for paid bonding. Two acceptable designs:

1. The core carries a **routing intent** (leg eligibility/weight) and the gateway
   applies it; or
2. Routing stays outside the payment protocol, but the protocol still carries
   per-leg attribution and the atomic multi-leg purchase; a routing orchestrator
   (E2-R) consumes the quote/commit.

The paid multi-WAN plan’s open items remain: per-upstream byte attribution while
MPTCP migrates bytes, atomic multi-leg purchase, leg-attributed receipts, and
durable journaling.

## Durability / errors / settlement

- Leases/sessions survive restart or are re-established idempotently.
- Explicit errors for unknown peer, exhausted budget, expired lease, top-up.
- Receipts and refunds; leg-attributed settlement; Cashu mint trust; replay/
  double-spend; offline top-up.
- No silent drops.

## Compatibility / migration

- TIP-01/02 remain valid; they are the `l2-portal` profile.
- `tollgate-net` remains valid; it is the `upstream-peer` profile.
- Add new profiles/events/tags; do not rewrite existing wires.
- New capability/version tags; implementations advertise what they support.
- Cross-repository impact:
  - `OpenTollGate/tollgate-module-basic-go`: L2 profile; new tags/events; tests.
  - `OpenTollGate/tollgate-rs`: upstream-peer profile; leg attribution; routing
    intent; no silent IP identity for multi-address.
  - `felixfelix-bot/tg-mptcp-server`: bond server; Role B; per-leg; E2-R.
  - `fr34aky/fips-exit` / `fips-exit-gate`: FIPS egress; ingress profile proposed
    separately; no FIPS core change.
  - `micro-vpn-ansible` / SHC VPN: WireGuard ingress; port allocation; Cashu/L402.
  - `OpenTollGate/physical-router-test-automation`: conformance vectors and E2E;
    every core change names its tests.
  - The paid multi-WAN plan/E2-R: no billing until green; advisory until E5.

## Open questions

- Proposal/TIP number and process; this is a proposal, not a TIP.
- Exact event kinds/tags and HTTP endpoints for quote/commit/lease/receipt.
- Whether `quote`/`commit` are Nostr events, HTTP, or profile-specific.
- Port lease representation and uniqueness scope (public IP + protocol + port;
  dedicated IP vs shared ranges).
- Routing intent vs separate orchestrator; MPTCP leg identity.
- Cashu: channel vs package vs L402 per service; mint trust/refunds.
- Identity proof per profile; multi-address/per-leg.
- Discovery/versioning; extension tags; parser compatibility.
- Abuse/AUP/privacy for public ingress.
- Settlement/receipts/refunds; offline top-up.

## References

- TIP-01, TIP-02, HTTP-01/02/03, NOSTR-01, WIFI-01.
- `tollgate-rs` `tollgate-net` (`peering-ip.md`, `tollgate-metering.md`).
- `tollgate-module-basic-go` (L2 portal).
- Paid multi-WAN bonding plan and E2-R.
- `fr34aky/fips-exit`, `fips-exit-gate`.
- micro-vpn-ansible; SHC VPN; `tg-mptcp-server`.
