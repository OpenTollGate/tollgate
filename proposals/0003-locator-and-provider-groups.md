# Proposal 0003 — Locator, endpoint sets, and provider groups

**Status:** Draft proposal for discussion. Builds on Proposal 0001 (common
core + profiles) and Proposal 0002 (public ingress + port lease).
**Date:** 2026-12-08
**Related:** TIP-01/02, HTTP-01/02/03, NOSTR-01; `tollgate-ingress`;
`fips-exit` / `fips-exit-gate`; micro-vpn-ansible; SHC VPN; `tg-mptcp-server`.

## Summary

Proposal 0001 gives the protocol a service/lease/quote/meter core, and
Proposal 0002 adds the public ingress lease. This proposal adds the layer that
makes those leases reachable and resilient:

- an **endpoint set** per service, with health and priority;
- **DNS as a projection** of the lease/endpoint database, not as the source of
  truth;
- an **ingress agent** that keeps independent tunnels to several ingress
  points and carries them over whichever egress currently works;
- a **provider group** for multi-provider bonding and ingress, with a shared
  service name/VIP, health selection, and per-serving-provider settlement.

The proposal is additive. It does not change the FIPS core, the existing
TIP-01/02 portal profile, or `tollgate-net`.

## Problem

A lease says *what* is sold: a public IP, protocol, port or range, target,
expiry, quota and meter. It does not say *where* the public user should connect,
or what happens when that address or the provider behind it is unhealthy.

Three separate failures are currently conflated:

1. **Address change.** The ingress IP moved. DNS should follow it.
2. **Endpoint failure.** One ingress is down; another is healthy. The client
   should be sent to the healthy one.
3. **Transport failure.** The bond is down or not aggregating. Egress should
   fall back to a direct gateway, and the ingress tunnel should reconnect over
   that fallback.

DDNS alone only addresses (1). It is a locator, not a transport. It cannot make
a CGNAT host reachable, and it cannot repair a sick bond.

## Core additions

### Endpoint and endpoint set

`Endpoint` already appears in Proposal 0001:

```json
{
  "ingress_id": "ingress-a",
  "public_ip": "203.0.113.10",
  "path": "direct | bond | fips | shc",
  "health": "up | down | unknown",
  "priority": 100
}
```

A service may have several endpoints. Selection is by health first, then
priority, with a deterministic tie-break. `allow_unknown` is a policy choice for
the first probe before any endpoint is confirmed up.

### Provider group and VIP

A **provider group** is a set of providers that share a service namespace:

```json
{
  "id": "group-eu",
  "name": "EU ingress",
  "providers": ["provider-a", "provider-b"],
  "vip": "203.0.113.10",
  "dns_name": "ingress.example",
  "tiers": ["floating-ip", "dns"]
}
```

The lease/entitlement is tied to the **service name or VIP**, not to a single
server. Each serving provider reports bytes for the receipts it carried. A
failover must not double-charge or invalidate a package.

### DNS projection

```json
{
  "mode": "managed | byo | none",
  "provider": "cloudflare | desec | duckdns",
  "zone": "ingress.example",
  "name": "home-<lease>.ingress.example",
  "ttl": 60,
  "acme": "dns-01 | http-01 | none",
  "reverse": "ptr | none"
}
```

For each active lease:

- `A` for IPv4, `AAAA` for IPv6;
- `TXT` `_lease.<name>` with the lease id, as the ownership marker;
- `PTR` only on dedicated IPs.

The reconciler creates, updates, and deletes only records it owns, after a grace
period. A production adapter reads the TXT marker to mark records as owned.
TLS uses DNS-01 or a wildcard so an IP change does not break issuance.

### Settlement split

A receipt carries `served_by` (the provider that carried the bytes). A group
settles per serving provider. The core records the attribution; the group's
business agreement decides the split. `amount_msat` remains the receipt total.

## Locator contract

1. The lease/endpoint database is the source of truth.
2. DNS is a projection. A record is never the authority for a lease.
3. TTL 30–60 s for failover names, 300 s for stable names. DNS failover is
   1–5 minutes with caches; do not promise instant.
4. PTR is only possible on dedicated IPs. A shared IP cannot promise
   per-customer reverse DNS.
5. DNS tokens are high-value. Scope them per zone and never expose them in the
   lease/API.

### Direct ingress profile

A public dynamic IPv4 or a public IPv6 prefix is a first-class ingress:

- DDNS `A`/`AAAA` plus a firewall pinhole;
- ACME DNS-01;
- no VPS, no third-party ingress.

CGNAT and captive-portal paths cannot use this profile; they need a VPS, FIPS,
or SHC ingress.

## Always-working ingress

The guarantee: a public user reaches the service whenever **at least one egress
gateway** and **at least one ingress endpoint** are healthy.

- The ingress agent maintains independent tunnels to several ingress points.
- Tunnels are normal client connections to public endpoints, routed over the
  current egress. They are **not** pinned inside the bond.
- If the bond fails, egress falls back to a direct gateway; the tunnel
  reconnects; ingress returns.
- Health checks probe the full path: public port → ingress → tunnel → service.
- Ingress points must be in independent failure domains: different provider,
  region, and upstream.
- Egress policy and ingress publishing are separate policy domains. They may
  share physical WANs, but not one default route or one tunnel.

The failure-domain rule: a fallback only helps if it does not share the failed
domain. If home reaches the world only through the bond VPS, DNS pointing at a
second VPS does not help unless that second ingress is reachable independently.

## Provider groups and multi-provider bonding

Cashu makes paid bonding servers interchangeable at the entitlement layer, but
not at the data plane: each server terminates MPTCP and reassembles its own
session. Multiple providers give **failover**, not cross-server aggregation.

| Tier | Mechanism | Failover | Continuity | Scope |
|---|---|---|---|---|
| 1 | Floating IP / VRRP | seconds | new flows; existing flows drop unless state is replicated | one provider/region |
| 2 | Anycast /32 + BGP | seconds–minutes | new flows; a flow may move instance | ASN/IP space/cooperative |
| 3 | Health-checked DNS / rendezvous + reconnect | TTL-bound | reconnect | any providers |

- **Egress** needs a stable source IP for allowlisting: floating IP/VRRP is the
  reliable tier. Cross-provider anycast egress is harder because of NAT and
  return-path symmetry.
- **Ingress** is naturally anycast-friendly: users connect to a VIP and the
  network picks a healthy ingress.
- The lease is tied to the service name/VIP; receipts carry `served_by`; the
  group settles per serving provider.

## Implemented evidence

The `tollgate-ingress` control plane now implements the lease, DNS and endpoint
parts of this proposal:

- SQLite lease store and allocator with `(public_ip, protocol, overlapping
  range)` uniqueness;
- quote/commit, atomic multi-leg commit, directional meters and receipts;
- DNS reconciler with ownership TXT, orphan cleanup, Cloudflare and deSEC
  adapters;
- endpoint health and priority selection;
- HTTP API and Cashu settlement boundary;
- `node_bond` with `socks` and `tproxy` modes on Debian/Ubuntu and OpenWrt.

See `https://github.com/OpenTollGate/tollgate-ingress`.

## Compatibility

- Proposal 0001/0002 remain valid. This proposal adds objects and profiles; it
  does not rewrite the core.
- New profiles: `direct-ingress` and `bonding-market`.
- The L2/portal profile and `tollgate-net` upstream-peer profile are unchanged.
- No FIPS core change. FIPS ingress remains a gateway feature.

## Open questions

- Which DNS providers and TTL policy should be normative?
- How is a provider group governed, and who owns the VIP/anycast address?
- What is the settlement split rule, and how is it attested?
- How should session continuity be described for long-lived flows?
- Which health vantage points are required (control plane, external probe,
  client)?
- How are abuse/AUP controls represented for a shared ingress?
- Should the locator be a new TIP or a section of the ingress TIP?

## References

- Proposal 0001 — common service/lease/quote/meter core + profiles.
- Proposal 0002 — public ingress service and port lease.
- TIP-01, TIP-02, HTTP-01/02/03, NOSTR-01.
- `OpenTollGate/tollgate-ingress` — control plane, `node_bond`, docs.
- `fr34aky/fips-exit`, `felixfelix-bot/fips-exit-gate`.
- micro-vpn-ansible; SHC VPN; `tg-mptcp-server`.
