# Proposal 0002 — Public ingress service and port lease

**Status:** Draft proposal for discussion. Depends on Proposal 0001. No implementation in this PR.
**Date:** 2026-12-08
**Related:** Proposal 0001; TIP-01/02; HTTP-01/02/03; NOSTR-01; `fips-exit`, `fips-exit-gate`; micro-vpn-ansible; SHC VPN; `tollgate-net`.

## Summary

TollGate can sell **egress** well (router access, paid exits), but it has no
protocol object for **public ingress**: an ordinary internet user connects to a
public IP/port on a gateway, and the gateway forwards to an authorized
FIPS/WireGuard client that hosts the service.

This proposal adds:

- an **ingress service** type in the common core of Proposal 0001;
- a **port lease** (public IP, protocol, port/range, target, uniqueness, expiry,
  quota, DNS/reverse DNS, TLS/ACME, health);
- per-service ingress/egress metering and Cashu packages/L402;
- the FIPS and WireGuard ingress profiles;
- abuse/AUP controls (source filtering, rate limits, DDoS, exit-host/LAN
  isolation, logging posture).

The FIPS core is unchanged. The public ingress is a **gateway** feature: the FIPS
client is already reachable from other FIPS peers; the ingress gateway adds the
public IP/port and the control plane. For FIPS, this belongs in
`fips-exit`/`fips-exit-gate`; for WireGuard, it belongs in micro-vpn-ansible/SHC
or a common control plane.

## Problem

Current FIPS exits are egress-only:

- `fips-exit`: mesh clients send internet traffic out; the exit's nftables admits
  clients → internet, not internet → clients.
- `fips-exit-gate`: paid SOCKS5 egress (`:1080` clearnet, `:1081` Tor), packages,
  counters; no inbound port forwarding.
- `fips-pub-domains`/`fips-pub-pki` and `fips-blossom-cdn` can serve content over
  the FIPS mesh, but ordinary internet users cannot reach it through the exit.

Current ingress products solve it separately:

- **micro-vpn-ansible**: WireGuard; each client gets a `/30`; deterministic
  1000-port range `1000 + N*1000`; iptables DNAT; fixed public port = internal
  port; Cashu/L402 config paywall; no dedicated IP, reverse DNS, health checks,
  per-port meter, or arbitrary port choice.
- **SHC VPN**: dedicated IPv4 per subscription; per-forward allocation (TCP/UDP,
  public port/range, target device/port), 64 forwards, health checks, reverse
  DNS, API/MCP; managed; no common Cashu/TollGate protocol; private backend.

There is no common object for “a public port leased to an authorized overlay
client, with uniqueness, DNS/TLS, health, meter and payment.”

## Requirements

1. **Public port → authorized client**:
   - FIPS profile: public IP/port → FIPS npub/`fd00::/8` address:target port.
   - WireGuard profile: public IP/port → WireGuard peer address:target port.
   - Public visitors do not need FIPS or WireGuard; they connect to the gateway.
2. **Port lease**:
   - public IP, protocol (TCP/UDP), port or range, target address/port;
   - uniqueness per public IP + protocol + port/range;
   - expiry/quota/state; renewal; revocation;
   - shared IP + disjoint ranges, or dedicated IPs.
3. **Quote/commit**:
   - price/package/availability; quote expiry; atomic purchase; rollback;
   - top-up; commit returns the lease.
4. **Meter**:
   - per-service ingress/egress bytes; per port; per leg where applicable;
   - post-conntrack; durable journaling; receipt; quota cut-off;
   - no mandated nftables map syntax; named counters/quotas, `policy drop`,
     terminal drop.
5. **DNS/TLS**:
   - public DNS name; reverse DNS; ACME/Let’s Encrypt or provided cert;
   - optional mesh names via `fips-pub-domains`/`pki` for FIPS users.
6. **Health**:
   - TCP health check on the public port; up/down/unknown; last check.
7. **Abuse/AUP/privacy**:
   - source filtering/allowlists; rate limits; DDoS; per-lease quotas;
   - never expose the gateway host, its LAN, or other clients;
   - only the mapped client/port; AUP acceptance; logging posture.
8. **Payment**:
   - Cashu packages/L402; per-port/bytes/time; the common core entitlement;
   - refunds/receipts; replay/idempotency.
9. **No FIPS core change**:
   - FIPS is the transport/identity; the gateway is the public ingress.

## Port allocation models

The core lease supports all of these; the control plane/policy chooses:

| Model | Example | Uniqueness | Trade-off |
|---|---|---|---|
| Shared IP + fixed ranges | micro-vpn: client N gets `1000+N*1000 … +999` | disjoint by construction | simple; no arbitrary port; no dedicated IP |
| Shared IP + per-forward | gateway allocates any free port per customer | control-plane uniqueness per IP/protocol/port | flexible; needs a database/lease |
| Dedicated IP + per-forward | SHC: one IPv4 per subscription; 64 forwards | per exit IP + protocol/port | strongest isolation/reverse DNS; IP cost |
| Range lease | a block of ports to one customer | block uniqueness | bulk ports; simpler than per-port |

The **customer never competes for the same port** because the control plane
enforces `(public_ip, protocol, port/range)` uniqueness, and/or the IP is
dedicated. The lease is the authoritative record; the data plane is rendered from
it.

## Data-plane profiles

### FIPS ingress (proposed, `fips-exit-gate`)

```text
public user → exit public IP:port → authorized FIPS client fd…:target_port
                                   └─ per-service meter / package / quota
```

- The customer registers a FIPS npub/address and target port; the gateway
  allocates a public port lease.
- The gateway forwards only to that client/port; the exit host/LAN and other
  clients are not reachable.
- The FIPS client's own firewall remains the final control.
- The FIPS exit needs a real public IP; a CGNAT exit cannot provide public
  ingress.
- The public ingress and the existing egress can share the same
  `fips-exit-gate` backend/packages/counters; the FIPS core is unchanged.

### WireGuard ingress (`micro-vpn-ansible`, SHC VPN)

- The customer's WireGuard peer address/target port; public port lease.
- micro-vpn's fixed ranges can be represented as a range lease; SHC's per-forward
  as per-port leases.
- The control plane can be common; the data plane is WireGuard/NAT.

### MPTCP/Shadowsocks (`tg-mptcp-server`)

- Not an ingress data plane; it is the outbound multi-WAN bond.
- It can carry the home client's traffic, but it does not expose a reverse path.
- Public ingress requires a reverse proxy/tunnel (WireGuard/FIPS/FRP) on the VPS;
  the `tg-mptcp-server` remains the bond/egress profile.

## Metering and payment

- Per ingress service: bytes in/out, connections, health; per port; per leg where
  relevant.
- Counters attached post-conntrack in the forward path; durable journaling;
  receipt.
- Cashu package/L402 for the port lease; data/time add-ons; top-up.
- The same entitlement/meter core as egress/bonding; the payment can be Cashu
  everywhere; the wire is profile-specific.
- No billing until the lease/commit and meter are durable and the E2-R/E5 gates
  for bonding are green (the bond is a separate profile).

## DNS/TLS

- Public DNS A/AAAA (or CNAME to the exit), reverse DNS/PTR, ACME HTTP-01 or
  DNS-01.
- TLS termination at the gateway (Caddy/HAProxy) or passthrough to the client;
  SNI routing where multiple names share an IP.
- For FIPS-only names, `fips-pub-domains`/`pki` can provide mesh resolution/TLS;
  for ordinary internet users, public DNS/ACME is the path.

## Abuse/AUP/privacy

- Source allowlists, rate limits, connection limits, DDoS protection.
- Per-lease quotas and cut-offs; health checks; revocation.
- Never expose the gateway host, its management, its LAN, or other clients.
- AUP acceptance at commit; logging posture documented; no payload logging.
- Public ingress makes the gateway a public target: firewall, monitoring,
  incident response and abuse contacts are part of the service.

## Cross-repository impact

- `fr34aky/fips-exit` / `fips-exit-gate`: ingress service, lease, port allocation,
  meter, Cashu package, DNS/TLS, abuse; no FIPS core change.
- `micro-vpn-ansible`: represent its fixed ranges as range leases; add
  per-port/DNS/health/meter; align Cashu/L402 with the common entitlement.
- SHC VPN: per-forward/dedicated-IP leases; add Cashu/L402 if not present;
  expose a common lease API.
- `tollgate-module-basic-go`: consume the core lease/quote/meter where it sells
  router access; keep the L2 profile.
- `tollgate-rs` / `tollgate-net`: use the common identity/lease for upstream
  peers; not the ingress data plane.
- `OpenTollGate/physical-router-test-automation`: conformance vectors for lease
  uniqueness, port forward, meter, Cashu package, DNS/TLS, abuse; E2E with a test
  FIPS/WireGuard client.

## Open questions

- Does the ingress lease belong in the core or a separate ingress TIP/profile?
- Exact event/HTTP wire for quote/commit/lease/health.
- Shared IP + ranges vs dedicated IPs as the default; port range quotas.
- TLS termination vs passthrough; SNI; ACME challenge path.
- Cashu package vs L402 for port leases; per-port vs data/time.
- Identity: FIPS npub/address vs WireGuard pubkey vs account; proof.
- Abuse/AUP policy and logging; DDoS; public IP reputation.
- Interaction with the FIPS egress package/meter and the `fips-exit-gate`
  backend.
- Migration of micro-vpn's fixed ranges and SHC's per-forward to a common lease.

## References

- Proposal 0001 — common service/lease/quote/meter core + profiles.
- TIP-01, TIP-02, HTTP-01/02/03, NOSTR-01.
- `fr34aky/fips-exit`, `fips-exit-gate`; `fips-pub-domains`, `fips-pub-pki`.
- micro-vpn-ansible; SHC VPN; `tg-mptcp-server`.
- Paid multi-WAN bonding plan/E2-R.
