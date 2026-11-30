# FIPS-01 - FIPS mesh

---

## Status

Draft proposal. Not referenced by any shipped [recipe](../README.md#recipes) yet.

## Summary

The FIPS mesh is a medium a TollGate can sell over: a peer-to-peer network in
which every participant is addressed by a key, and connectivity to the wider
internet can be sold at any node that has an uplink. This spec describes the
mesh as a medium and the discovery format its exits use, so that a TollGate
operating over FIPS is described by this protocol rather than beside it.

It adds a Medium spec only. TIP-01, TIP-02 and the Interface specs are not
changed by it.

## Why a separate discovery event

A FIPS exit publishes its terms as a NIP-78 application-data event:

```json
{
    "kind": 30078,
    "pubkey": "<the exit's fips key>",
    "tags": [
        ["d", "fips-exit"],
        ["v", "1"],
        ["access", "open"],
        ["expiration", "1764086400"]
    ],
    "content": ""
}
```

`d` = `fips-exit` marks it. Kind 30078 is NIP-78 application data, one per
author and `d`, which is what an exit advert is: a single statement about the
exit that replaces its predecessor.

TIP-01's advertisement (kind 10021) carries the same *kind* of information —
a price, a metric, accepted mints — and could in principle be extended to carry
this one. It is not reused here for two reasons:

- **The tag vocabularies do not map cleanly.** TIP-01 prices per `step_size` of
  a chosen `metric`, with `price_per_step` per mint (TIP-02). A FIPS exit prices
  per gigabyte (`price` in millisatoshi per GB), offers prepaid packages
  (`package`), and offers payment methods other than Cashu (`pay`). A mapping
  exists (§ Mapping) but it is lossy in both directions: packages have no
  TIP-01 equivalent, and `metric`/`step_size` have none here.
- **A client that does not know a word must not list the advert.** An exit
  advertising `access = "allow-list"` is not usable by a client that only
  understands `open` and `paid`, and one advertising a future `v` speaks a
  tunnel contract the client cannot form. A separate `d` keeps that rule local
  to this medium instead of weakening it for every TIP-01 client.

## Why a Medium spec, and not an Interface one

The advertisement above is a Nostr event, and `NOSTR-` names Interface specs
([NOSTR-01](NOSTR-01.md)), so the event could be read as an Interface concern
that belongs beside NOSTR-01. It is filed as a Medium spec for the reason
[WIFI-01](WIFI-01.md) is: WIFI-01 is titled "Beacon Frame Advertisement" and is
classified Medium, because *how a client discovers a gate on this link* is a
capability of the link. Discovery over the mesh has the same shape — the mesh
carries the event, and one of the relays carrying it is reachable over the mesh
alone.

The `FIPS-` prefix is used deliberately: the file describes the mesh and the
exit's contract on it, not a Nostr interface. If the project would rather keep
discovery formats beside NOSTR-01, the advert section splits out cleanly and
this file keeps the medium.

## Tags

| Tag | Required | Meaning |
|---|---|---|
| `d` | yes | `fips-exit`. Identifies the event. |
| `v` | yes | The tunnel contract this advert speaks. A client MUST list only adverts whose `v` it implements. |
| `access` | yes | `open` (any node is served), `allow-list` (only nodes the operator added), or `paid`. |
| `expiration` | yes | NIP-40, unix seconds. An advert without one MUST NOT be listed. |
| `name` | no | The operator's name for the exit, up to 40 characters. |
| `about` | no | A note, up to 200 characters. |
| `country` | no | ISO 3166-1 alpha-2. **An unchecked claim.** |
| `price` | paid only | Millisatoshi per gigabyte (10^9 bytes). 1 to 10^12. |
| `pay` | paid only | Payment methods on offer, one word each, at most 8, none twice: `bolt11`, `cashu`, `onchain`. |
| `port` | paid only | The payment service's TCP port on the exit's fips address. |
| `mint` | paid only | Accepted mint URL, up to 256 bytes. Up to 4, none twice. |
| `package` | paid only | `<id> <bytes> <sat> <days>`. Up to 8, ids distinct. `id` is 1–20 of `A-Z a-z 0-9 . _ -`; `bytes` 1–10^15; `sat` 1–10^11; `days` 1–3660. |

`expiration` MUST be in the future and MUST NOT be more than 31 days ahead: an
advert already over, or valid for longer than that, is not one a client would
list.

Numbers are written one way: digits, no sign, no leading zero. `name` and
`about` are one line each, with no control characters. `content` is empty.

## What an advert proves, and what it does not

An advert is a **hint**. A FIPS identity is a Nostr key, so the event's author
is the exit and the signature proves nothing beyond that.

- **Not the price, not the country, and never a mint.** A client MUST ask the
  exit itself for its terms over the mesh before paying, and MUST use the
  answer, not the advert.
- **`pay` is a capability list, not an invoice.** It names methods the exit
  accepts; it carries no invoice, no address to send to, and no amount. A client
  that paid a method from an advert without asking the exit for terms would be
  trusting the advert, which this section forbids.
- **Not reachability.** An advert may be stale or the exit may be down.
- **Identity is proven by the mesh, not the event.** A client is admitted
  because its source address *is* its key — established by the tunnel handshake
  — never because of a tag.

A client MUST NOT refuse to serve an exit whose advert is absent: discovery is
a convenience, and a customer who knows the exit's address does not need it.

## Where adverts are published

Adverts are published to Nostr relays. One of them SHOULD be reachable over the
mesh alone — addressed by the relay's key rather than by DNS — so that an exit
is discoverable by a client that has a mesh connection and no internet, which
is the state every customer of a paid exit is in before paying.

An operator MAY publish to public relays as well, so that one relay refusing an
advert cannot hide the exit. An operator MUST NOT publish to a single relay
only.

Publishing an advert discloses that an address sells bandwidth, at what price,
and when it is up. It is a disclosure about the operator's location and should
be off by default.

## Constraints this medium imposes

- **The customer MUST be a node.** The mesh routes to keys. A device with no
  identity cannot be addressed, so a customer that speaks only IP is served by
  a gateway that holds an identity on its behalf, not by this medium. Such a
  deployment is a [recipe](#recipes) of this medium with an Interface spec, and
  the gateway's own accounting is outside this spec.
- **`country` is unverified.** Nothing in the mesh binds a node to a place.
- **Pricing is per byte.** The mesh's unit is the gigabyte because the exit
  measures bytes; a per-time price is not expressed here.

## Mapping to TIP-01 / TIP-02

For a translator or a client that speaks both. Every row is a conversion of
*hints*; none of them licenses adopting a value from an advert.

| This spec | TIP-01 / TIP-02 | Condition |
|---|---|---|
| `price` (msat per GB) | `price_per_step` (per `step_size` of `metric`) | Only when `metric` is `bytes` **and** `pay` includes `cashu`: `price × step_size / 10^9` gives the msat for one step, which is that tag's `<price>`. Not convertible for `milliseconds` without a rate, and not convertible at all when `pay` excludes `cashu`, because `price_per_step`'s first field is fixed to `cashu`. |
| `mint` | `price_per_step`'s `<mint_url>` | Both are hints; neither may be adopted from an advert. |
| `pay` | *(none)* | TIP-02 is Cashu-only; this spec may offer Lightning and on-chain. |
| `package` | *(none)* | TIP-01/02 sell steps, not prepaid bundles with an expiry. |
| `access` | *(none)* | TIP-01 assumes any customer may pay. `allow-list` and `open` have no TIP-01 equivalent. |
| — | `metric`, `step_size`, `min_steps`, `tips` | *(none)*: this spec prices one metric with no steps and no minimum. |

## Recipes

| Name | Protocol | Interface | Medium | Description |
|------|----------|-----------|--------|-------------|
| FIPS exit (paid) | TIP-01, TIP-02 | FIPS-01 | FIPS-01 | A mesh node with an uplink sells access to other nodes. Discovery by this spec; payment and metering over the mesh. |
| FIPS gateway (keyless clients) | TIP-01, TIP-02 | HTTP-01, FIPS-01 | FIPS-01 | A router holds a mesh identity, buys upstream, and serves devices that speak only IP. The gateway's own accounting is outside this spec. |

## Open questions

1. Should the two discovery formats be unified instead, with a `medium` tag on
   TIP-01 and this spec's tags folded in as an extension? That is a larger
   change and weakens the unknown-word rule; this spec deliberately does not.
2. Should `v` be per-medium or global? It is per-medium here, so a change to
   the tunnel contract does not invalidate every TIP-01 client.
3. Is a `service` tag needed, for a gate that sells something other than
   internet access?
4. Should the advert section move beside NOSTR-01 as an Interface spec, leaving
   this file to describe the medium alone? See "Why a Medium spec" above.
