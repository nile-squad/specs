# Changelog

Part of the [Nylon Pay SDK Spec](./spec.md).

The changelog records the spec's version history and its current version. The
`Version` field in [spec.md](./spec.md) points here, and the normative
documents describe the contract as it exists today. They do not narrate
superseded behavior. When a version changes, the contract change is recorded
here, not in the spec body.


## Current version

**2.9.1**


## 2.9.1

- `FailureCode` and sandbox `testOutcome` add `"pin_invalid"` (payer entered
  three wrong sandbox PINs) and `"prompt_expired"` (payer did not complete the
  sandbox PIN prompt before it expired).
- An HTTP `200` response whose body is not valid JSON MUST return a single
  non-retryable `INTERNAL` error without treating Nylon Pay as unreachable or
  retrying the request.
- `_responseSignature` verification enforces exactly 64 lowercase hex
  characters (`/^[0-9a-f]{64}$/`), rejecting uppercase or trailing junk.
- SDK releases with this change: TS 2.3.0 (2.3.1 for `node >=22`), Python 0.8.0,
  PHP 0.4.0.


## 2.9.0

- `Currency` includes `"XAF"` for the Republic of Congo (MTN and Airtel).
  Amounts are whole francs.
- Phone normalization maps `XAF` to dial code `242` (preserving the leading `0`
  on 9-digit local Congo numbers: `06 123 4567` becomes `242061234567`) and
  `ZMW` to `260`.
- Client-side amount floors (500 for collections/invoices, 5000 for payouts)
  apply only to `UGX`. Non-UGX markets (`KES`, `TZS`, `RWF`, `CDF`, `XAF`) have
  no Nylon client-side floor (positive integer >= 1).


## 2.8.0

- `collectPayment` and `collectPaymentAndResolve` accept optional
  `sms: { message }` (`CollectSms`) to send custom merchant SMS text to the
  payer when the collection succeeds. The message MUST be 1 to 160 UTF-16 code
  units after trimming, else a synchronous `validation` error. Each SMS costs
  50 UGX from the merchant's main UGX wallet; if funds are short or SMS is
  unavailable, the SMS is skipped without affecting the payment. Sandbox
  collections never send or charge.


## 2.7.0

- `collectPayment`, `collectPaymentAndResolve`, `makePayout`, and
  `makePayoutAndResolve` accept `prompt: "pin"` on sandbox keys only. The
  payment stays pending until the developer types the merchant's customer PIN
  on the dashboard Sandbox page. The PIN is one per merchant, shared by every
  sandbox key of that merchant. Three wrong PINs fail the payment, and no PIN
  within about 2 minutes fails it. When `testOutcome` is also set, `prompt` is
  ignored.
- SDK releases with this change: TS 2.2.0, Python 0.7.0, PHP 0.3.0.


## 2.6.0

- The default `baseUrl` is `https://api.nylonpay.com/api/services`. SDKs
  export the original `https://api.nylonpay.nilesquad.com/api/services` as
  `LEGACY_BASE_URL` and never switch addresses on their own (D24).
- `normalizePhone` gives a 9-digit local number, typed without its `0`, the
  dial code for the payment currency.
- `createInvoice` needs Level 2 verification in every currency; below it the
  backend returns error type `account`.


## 2.5.0

- `SdkError` uses one ALL-CAPS `reason` field. Merchants branch on
  `error.reason` (`AUTH`, `VALIDATION`, `LIMIT`, `RATE_LIMIT`, `ACCOUNT`,
  `PROVIDER`, `DUPLICATE`, `NOT_FOUND`, `INTERNAL`, `NETWORK`,
  `SERVICES_DOWN`, `TIMEOUT`). `NETWORK` means this machine is offline.
  `SERVICES_DOWN` means Nylon Pay did not complete the request.
- `category` and string `code` remain deprecated aliases this release line.
- Wire format is unchanged: lowercase `-- error-type:` plus optional
  `-- error-code:` for clients that listed `error-code`.


## 2.4.0

- `NylonPayConfig.onError` receives final structured operation errors, including
  `code: "unreachable"`. A successful round-trip skips further reachability
  checks for 5 minutes. A check older than 5 minutes is stale: the SDK checks
  again and MUST NOT return `unreachable` from hours-old memory. After a
  failure, the next SDK operation is checked before it is attempted.
- The default per-request timeout is 90 seconds. Poll duration and poll count
  have no default cap; merchants can set either cap explicitly.
  See [Configuration](./configuration.md#offline-and-nylon-down) and
  [D22](./decision-records.md#d22-reachability-checks-only-when-there-is-no-recent-success).


## 2.3.0

- `getStatus` returns `id`, `operatorTid`, failure fields, `statusText`, and
  `delayed`, matching the `StatusResponse` type.
- `testOutcome` accepts Nylon failure-code literals as well as `"success"` and
  `"fail"`. Client-side validation MUST use the same set the backend accepts.
- Error messages may carry an optional `-- error-code: <code>` suffix after
  `-- error-type: <category>`. `parseError` reads it onto `SdkError.code`.
- Clients send `x-nylon-features` listing wire additions they can parse. The
  backend withholds unlisted additions. Current value: `error-code`.
- `on_hold` is a non-terminal status. Webhook collections send `type:
  "collection"` plus `legacyType: "charge"` this window.


## 2.2.1

- Phone normalization is per market, not Uganda-only. Local `0…` numbers take
  the payment currency's dial code (UGX `256`, KES `254`, TZS `255`, RWF `250`,
  CDF `243`). International numbers keep the calling code they already carry.
  `verifyPhone` has no currency: local `0…` is Uganda; other markets use
  `+254…` / `254…` (and the other live calling codes).


## 2.2.0

- `Currency` includes `CDF` for DR Congo, next to `KES`, `TZS`, `RWF`, and `UGX`.
- Bank payouts stay on `makePayout` / `makePayoutAndResolve`. Set
  `destination.bankName` and put the account number in `destination.accountNumber`.
- Airtime, data, and bill payments are dashboard-only. They are not SDK
  operations. Do not add `payAirtime` or `payBill` methods.


## 2.1.0

- Signing specified so it can be proven across languages: conformance vectors
  V1–V7 (S19–S21) pin the canonical payload and signatures byte-for-byte, and
  every SDK ships them as a unit test. New implementations must pass them before
  the first live request.
- Optional signing-space documentation added: signing-flow, response
  verification, and webhook verification are each described in pseudocode in
  [Security](./security.md).
- Fingerprint composition pinned: SHA-256 of
  `type|platform|arch|release|hostname` (labels prefixed, joined with `|`),
  lowercase hex, computed once per process.
- `Result<T, E>` shape defined explicitly in [Types](./types.md); transport
  action table completed so each operation maps to exactly one action.
- Build [guide](./build-guide.md) added as the spec's recommended entry point:
  component list, dependency order, and a verify gate per step.
- Spec rebased to describe the current contract only. Superseded behavior and
  version archaeology (old hook shapes, verify-if-present, locale key sort,
  heuristic duplicate detection, `0`-means-off) were removed from the body;
  their reasoning lives in the [Decision Records](./decision-records.md), and
  their history lives here.
- Resolved follow-ups folded in: webhook replay protection, locale-independent
  canonical sort, and cross-language signing proof are now part of the contract
  (see [Follow-Up Work](./follow-up-work.md) for what remains open).


## 1.5

- `wait()` and `*AndResolve` poll until the transaction reaches a terminal
  state by default. The previous default polling cap was removed;
  `maxPollDurationMs` / `maxPollAttempts` now opt in to a bounded wait, and
  `onDelayed: "return"` hands back a still-pending payment once it is flagged
  delayed.


## 1.3.0

- The merchant-supplied `reference` became the only transaction identity and
  idempotency key (D18). Heuristic duplicate detection (same-amount-in-time
  blocks, one-pending-per-customer, post-success cooldown) was removed: a reused
  reference replays the existing transaction with `duplicate: true`, and a taken
  reference that cannot be replayed fails with the `duplicate` category.


## 1.0.8

- Response verification made fail-closed (D15): every authenticated success
  response must carry a valid `_responseSignature`; missing or invalid means the
  SDK returns an `internal` error and exposes no data.
- Webhook verification made replay-protected (D16): the signed-body timestamp
  must fall within the freshness window (default 300s) after the HMAC verifies.
- Canonical payload switched to JCS (RFC 8785) sorting (D17): object keys
  ordered by Unicode code point, language-neutral, so no implementation depends
  on a locale or ICU collation.
- Lifecycle hooks reshaped into `SdkHook<Fn>` wrappers (D10): each hook has a
  required `onError` and is contained, so a throwing hook never bubbles into the
  payment flow and is never silently swallowed.