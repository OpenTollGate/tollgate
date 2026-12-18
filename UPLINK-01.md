# UPLINK-01 — Uplink Evidence and Sales-Safety Contract

**Status:** Proposal for discussion — not implemented or ratified.

## Purpose

A TollGate may sell service while buying its upstream from another network. This
proposal standardises the **router-local evidence** used to decide whether it may
sell, without standardising the tunnel, payment rail, provider CLI or firewall.

It is intended for adapters around fips-exit-client, Go/Rust TollGate uplinks and
future providers. It is not an advert, a customer payment protocol or a claim that
a provider is honest.

## Core rule

A TollGate MUST NOT accept an ordinary new payment for a service path whose
required delivery evidence is failed, stale or unknown. It MUST enforce that at
the payment endpoint; withdrawing an advert or emitting a notice is insufficient
because clients may hold cached adverts.

This rule does not make payment and connectivity atomic. An implementation MUST
journal customer liabilities and define recovery: grant later, preserve unused
credit, or compensate. It MUST NOT silently discard accepted payment after an
upstream outage.

## Snapshot

An adapter writes an atomic local snapshot. Consumers reject malformed snapshots
and unknown major versions. Suggested JSON shape:

```json
{
  "version": 1,
  "path_id": "guest-via-fips-exit",
  "boot_id": "random-per-start",
  "config_generation": "hash-or-monotonic-id",
  "observed_at": "2026-12-02T12:00:00Z",
  "valid_for_seconds": 15,
  "readiness": "ready",
  "measurements": {
    "customer_path": true,
    "dns": true,
    "ipv4": true,
    "ipv6": "unknown",
    "https_payload_bytes": 4096
  },
  "diagnostics": {
    "provider_kind": "fips-exit",
    "provider_status": "reported-ready"
  },
  "reported_entitlement": {
    "state": "reported",
    "remaining_bytes": 1000000000,
    "expires_at": "2026-12-02T13:00:00Z"
  }
}
```

`reported_entitlement` is provider-reported diagnostic data. It MUST NOT override
failed or stale local measurements. `unknown` differs from `false`, and a missing
optional diagnostic adapter does not itself make a healthy non-provider path fail.

`boot_id` and `config_generation` prevent an old snapshot from certifying a new
process or a differently routed customer path. A freshness deadline MUST be bounded
against a monotonic local clock where possible.

## Measurement

Measurements MUST use the path taken by customers, not a router management WAN.
They SHOULD test independent HTTPS destinations, expected response content, DNS
and bounded useful payloads. They MUST distinguish supported address families.

A probe is evidence, not proof: it cannot establish universal reachability or
prevent selective treatment of recognised probe destinations. Implementations
SHOULD bound probe traffic, use timeouts, avoid automatic WAN fallback, and use
hysteresis for failure and recovery.

Counter differences are diagnostics only unless direction, accounting layer, time
window and restart epoch match. A small probe download MUST NOT be divided by all
provider bytes to infer an honesty ratio.

## Provider adapters

A provider may supply local tunnel diagnostics, selected identity, local counters,
and reported entitlement. An adapter MUST preserve provenance: a local observation
is not a remote claim, and a remote claim is not a local measurement.

For fips-exit, the existing client status file may be one input. It does not by
itself certify sale-safe delivery. Purchase commands, bearer proofs, order IDs and
wallet recovery are deliberately outside this read-only contract.

## Customer outputs

When readiness is not `ready`, a TollGate SHOULD publish a machine-readable notice
such as TIP-01's `upstream-error-not-connected`, but notices explain a decision;
they do not enforce it. Existing customer entitlements remain durable and need an
explicit outage policy.

## Non-goals

- no universal provider discovery format;
- no new mint or payment protocol;
- no firewall/routing implementation;
- no guarantee that the provider or probe destination is honest;
- no definition of resale permission or price units.

## Invitation

This proposal is deliberately small. Pull requests are invited for missing states,
units, recovery semantics, compatibility examples and implementation constraints
from any TollGate or FIPS implementation. Please include a concrete wire example,
which side produced each field, and failure/restart behaviour.
