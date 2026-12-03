# UPLINK-01 - Local Uplink Evidence

> **Status: DRAFT — additive proposal.** Not implemented, not approved, not
> required by any existing spec, and not asserted as supported by any
> implementation (FIPS, Rust, or otherwise).

## Scope

UPLINK-01 defines a **local, read-only envelope** of uplink evidence a TollGate
implementation may read before selling connectivity: the JSON object, the
unknown/stale rule, the restart/generation semantic, and the fail-closed rule.

It does **not** define network transport, relay use, wire format between
TollGates, settlement or payments (see [TIP-02](./TIP-02.md)), evidence
production (implementation-local), or customer notice (see [TIP-01](./TIP-01.md)).

## Principle

A seller's own measurement of the **customer path** decides sales. A native
diagnostic of the upstream interface (link state, DHCP lease, default route,
carrier flags) is a different observation, MUST NOT be substituted for it, and
MUST NOT merge with it into one "online" boolean.

## Envelope

A single JSON object read locally by the seller; all fields required.

| Field | Type | Meaning |
|---|---|---|
| `schema_version` | string | Envelope revision, e.g. `"1"`. |
| `source` | object | Producer identity: `{"implementation": "<name>", "version": "<v>"}`. The emitter, not the upstream. |
| `path_id` | string | Stable id of the observed customer path (e.g. sold interface). Not a customer device identifier. |
| `boot_id` | string | Current boot/process lifetime of the producer. |
| `config_generation` | integer | Monotonic counter of uplink-relevant config; bumped on any change invalidating prior evidence. |
| `observed_at` | string | RFC 3339 time of the *last* observation in `customer_path`. |
| `valid_for_ms` | integer | Validity window in ms from `observed_at`. |
| `delivery_state` | enum | `unknown` \| `up` \| `degraded` \| `down`. Derived from `customer_path` only. |
| `customer_path` | object | Independent probe evidence, below. |
| `native_diagnostics` | object | Implementation's own link-layer/driver view. Distinct from `customer_path`. |
| `entitlement` | object \| null | What the seller believes it purchased upstream (package/plan). Not delivery. |
| `settlement` | object \| null | Evidence the upstream was paid (e.g. mint-side proof ref). Separate from both. |

### `customer_path`

The seller's own active measurement toward the customer, independent of any
upstream self-report.

| Member | Meaning |
|---|---|
| `endpoint_class` | What was probed, e.g. `public-http`, `dns-resolver`, `tcp-echo`. A class, not a reusable host. |
| `address_family` | `ipv4` \| `ipv6`. Families are separate observations. |
| `dns` | `{"ok": bool, "time_ms": int}` — resolution payload success and time. |
| `tcp` | `{"ok": bool, "time_ms": int}` — TCP connect payload success and time. |
| `http` | `{"ok": bool, "time_ms": int, "bytes": int}` — app payload success, time to first response byte, bytes. |
| `attempts` | integer — probe attempts folded into this observation. |

`delivery_state` derivation is seller-local but MUST be monotone in `ok`: all of
`dns`/`tcp`/`http` ok → `up`; some ok → `degraded`; none ok but a result obtained
→ `down`; no usable result within `valid_for_ms` → `unknown`.
`native_diagnostics`, `entitlement`, and `settlement` MUST NOT raise
`delivery_state`: a "connected" flag with no successful customer-path payload
is `down` or `unknown`, never `up`.

## Rules

1. **Unknown/stale.** Evidence is *stale* when `now > observed_at + valid_for_ms`,
   `boot_id` differs from the current boot, or `config_generation` differs from
   the current generation. Stale evidence is `unknown`, which is distinct from
   `down` and MUST be reported as such, not coerced.
2. **Restart/generation.** A restart invalidates all prior evidence: a new
   `boot_id` MUST NOT inherit the previous `delivery_state`. A configuration
   change MUST increment `config_generation`; a consumer seeing an unexpected
   generation treats the envelope as `unknown` until a fresh observation.
3. **Fail closed.** A conforming seller MUST NOT start a **new paid sale**
   (issue an allotment, advertise a payable price, or accept payment for a
   session) while independent customer-path delivery is `unknown`, stale, or
   `down`. Existing sessions are not retroactively governed. `degraded` is
   seller policy and MUST NOT be reported to the seller as `up`.
4. **No customer notice as enforcement.** Notifying the customer — a TIP-01
   Notice, a captive-portal page, a log line — is not enforcement and MUST NOT
   satisfy rule 3; withholding sales is the mechanism.
5. **Honest blanks.** Fields the implementation cannot fill are `unknown` /
   `null` with a reason, never a plausible default. `entitlement: null` means
   unknown, not "nothing purchased".

## Example (illustrative; not from any implementation)

```json
{
  "schema_version": "1",
  "source": { "implementation": "example-seller", "version": "0.0.0" },
  "path_id": "uplink-wan0",
  "boot_id": "7f3c1a2e",
  "config_generation": 4,
  "observed_at": "2026-12-02T09:41:03Z",
  "valid_for_ms": 120000,
  "delivery_state": "degraded",
  "customer_path": {
    "endpoint_class": "public-http", "address_family": "ipv4",
    "dns":  { "ok": true,  "time_ms": 24 },
    "tcp":  { "ok": true,  "time_ms": 61 },
    "http": { "ok": false, "time_ms": 4000, "bytes": 0 },
    "attempts": 3
  },
  "native_diagnostics": { "link": "up", "dhcp": "bound", "default_route": true },
  "entitlement": { "package": "example-100mbit", "state": "active" },
  "settlement": null
}
```

The interface reports itself connected and an entitlement is active, yet the
application payload failed: `degraded`, not `up`. New sales stay open only
because seller policy allows `degraded`; under `down`, stale, or `unknown` they
close.

## Conformance

A conforming seller MUST emit all required fields, keep `customer_path`,
`native_diagnostics`, `entitlement`, `settlement` distinct, apply Rules 1–2, and
fail closed per Rules 3–4. Conformance is testable offline; no network needed.
