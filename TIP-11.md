# TIP-11 - Reputation tokens at purchase

---

A TollGate can give a buyer a cryptographic receipt for what it paid, so that
the buyer may later report a problem with a weight that cannot be forged by
someone who did not pay, and without publishing the buyer's identity.

The receipt is a **blind RSA signature** (Privacy Pass's publicly verifiable
tokens, RFC 9578 type 2): the TollGate signs a message it cannot link to the
buyer, and only the buyer can turn the signature into a token. The format, the
key encoding, the certificate, the report and the OpenTimestamps proof are the
ones `fips-exit` defines in `docs/reputation.md` (phases 3 and 4); this TIP adds
only the purchase-time exchange to the TollGate protocol.

## Discovery

A TollGate that gives tokens advertises the current 30-day period and its key
set in its kind-10021 advertisement:

```json
["tips", "1", "2", "11"],
["tokens", "<period>", "<key set id>"]
```

- `period`: the period number, unix time divided by 2 592 000.
- `key set id`: the SHA-256 of the five key ids (1, 10, 100, 1000, 10000 sat),
  in that order, in hex; or `none` if it sells without tokens.
- `tips` lists `11` where the TollGate implements this TIP.
- The `tokens` tag is optional. A TollGate without it sells without tokens, and
  a buyer MUST note the purchase as one without tokens.

The keys themselves are **not** in the advert. For each period the TollGate
signs a kind-30078 certificate with the key it signs the advert with:

```json
{
  "kind": 30078,
  "pubkey": "<TollGate identity>",
  "created_at": "<7 days before the period begins>",
  "tags": [
    ["d", "fips-exit-tokens:<period>:<key set id>"],
    ["t", "fips-exit-tokens"],
    ["period", "<period>"],
    ["key", "1", "<SubjectPublicKeyInfo, DER, base64>"],
    ["key", "10", "..."],
    ["key", "100", "..."],
    ["key", "1000", "..."],
    ["key", "10000", "..."]
  ],
  "content": ""
}
```

An exit that sells nothing signs a certificate with no `key` tags and the key
set `none`. A certificate MUST NOT carry an `expiration` tag. One key set is
used for every buyer of that period; a second key set in the same period is
visible to every reader as *changed its token keys*.

## Payment over HTTP

The customer sends the Cashu token as today (HTTP-01's raw body) and adds the
token request as HTTP headers, so an older TollGate ignores them and an older
client ignores the response headers:

```http
POST / HTTP/1.1
Content-Type: text/plain
X-TollGate-Token-Keys: <key set id>
X-TollGate-Token: <key id>:<blinded message, base64>
X-TollGate-Token: <key id>:<blinded message, base64>
```

- One `X-TollGate-Token` header per token; at most 50.
- The customer splits the price into the fewest denominations (10000 down) and
  blinds each message with the key of that denomination. The message is the
  114 bytes `"fips-exit-token-v1" || exit key || report key || nonce`.
- The report key is a key the customer makes for the purchase (or for a
  session, so renewals do not look like many buyers). Its secret never leaves
  the customer.
- A request sent again (a retry, or the same Cashu token again) MUST carry the
  same blinded messages, never new ones.

The TollGate checks, before it redeems the payment:

- the key set is its current one, or the adjacent one within a day of a
  period boundary;
- the number of tokens and their denominations match the price;
- each blinded message is 256 bytes and below the key's modulus;
- no token is shown twice.

The TollGate stores the request durably with the token hash or order id
**before** it redeems the payment, and signs only **after** the payment is
settled. Signing is a side effect of a settled purchase, not part of the money
path: a failure to sign MUST NOT fail the purchase, and the customer may ask
again.

## Session over HTTP

The response body remains the kind-1022 session event. The signatures are
response headers in the request's order:

```http
HTTP/1.1 200 OK
Content-Type: application/json
X-TollGate-Token: <key id>:<blind signature, base64>
X-TollGate-Token: <key id>:<blind signature, base64>
```

The customer unblinds and checks each signature against the key of the
certificate it read **from the relays**, never against a key the TollGate
names only to that customer. Tokens that do not check count as none given; the
purchase is noted as one without tokens.

## Payment over a Nostr relay

Where HTTP-01 is replaced by NOSTR-01, the same request travels as tags on the
payment event and the same signatures as tags on the session event:

```json
["token-keys", "<key set id>"],
["token", "<key id>", "<blinded message, base64>"]
```

```json
["token", "<key id>", "<blind signature, base64>"]
```

The rules are the same: at most 50, same request on a retry, validate before
settlement, sign after settlement.

## Reports and names

A report is a kind-30078 event signed by the purchase's report key, as
`fips-exit` defines it:

```json
["d", "fips-exit-report:<TollGate key, hex>"],
["p", "<TollGate key, hex>"],
["t", "fips-exit-report"],
["problem", "unreachable" | "not-served" | "broken" | "advert-wrong"],
["token", "<key id>", "<nonce, hex>", "<signature, base64>"],
["expiration", "<day + 90 days>"]
```

Its weight is the sum of the denominations of its tokens that check against a
certificate of that TollGate's, of any period. One report per report key: a
later one replaces the earlier. A name is the optional kind-30078 event by the
reporter's own key that points to the report, with a BIP-340 proof by the
report key; it is never required and never the node's key.

Reports only warn. They never make a TollGate *avoid* on their own; the local
history (fips-exit phase 1) decides that.

## Privacy

- **One key set per period for all buyers.** A per-buyer key would let the
  TollGate identify the reporter from the token. The buyer checks the token
  against the certificate on the relays, not against the terms the TollGate
  shows it.
- **No client npub** is in a report, a certificate or a token. The report key
  is per purchase or per session, not the customer's identity.
- **Weight is paid sats**, rounded down to a power of ten unless the reporter
  chooses less. A TollGate can narrow a report to buyers of at least that
  weight in the period; rounding down helps, a small seller cannot hide that.
- **The relay sees the sender's address.** Reports are the user's choice, sent
  with a delay, never through the TollGate they are about; Tor is the user's to
  add.
- **The TollGate signs the tokens**, so it can make good reports for itself; a
  bad report costs the reporter what it weighs, paid to the TollGate.
- **Age is the exit's own key**, proven with OpenTimestamps; it says how long
  the key has been there, not who runs it.

## Compatibility

The `fips-exit-*` `d` and `t` tags are reused verbatim, so a client that
already reads fips-exit reports can read a TollGate's, and the vectors in
`fips-exit/payd/proto/vectors/` are the contract for both. A TollGate that is
not an exit MUST NOT publish a `d=fips-exit` advert: this TIP adds receipts to
the TollGate purchase, not the fips-exit tunnel.
