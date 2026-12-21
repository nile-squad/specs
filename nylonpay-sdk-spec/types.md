# Types and Events

Part of the [Nylon Pay SDK Spec](./spec.md).

## Type Definitions

TypeScript types are used below as the reference notation. Each language defines equivalent types using its own type system. The shapes, field names, and value constraints are identical across all implementations.

```typescript
type TransactionStatus =
  | "pending"
  | "processing"
  | "on_hold"
  | "successful"
  | "failed"
  | "cancelled";

/**
 * Lifecycle states a transaction can occupy. Merchants use these to drive
 * fulfillment logic: trigger order completion on "successful", notify
 * customer on "failed", release inventory on "cancelled".
 *
 * Non-terminal statuses: "pending", "processing", "on_hold" (review-stage payouts).
 * Terminal statuses: "successful", "failed", "cancelled".
 */

type TransactionType =
  | "collection"
  | "payout"
  | "transfer"
  | "escrow"
  | "refund"
  | "reversal"
  | "charge"
  | "chargeback";

type PaymentMethod = "mobileMoney" | "bank";

type TransactionMode = "test" | "live";

type FailureCategory = "provider" | "customer" | "internal" | "validation";

type FailureCode =
  | "provider_rejection"
  | "customer_timeout"
  | "insufficient_balance"
  | "invalid_number"
  | "internal_error"
  | "limit_exceeded"
  | "cancelled"
  | "pin_invalid"
  | "prompt_expired";

type PaymentEvent =
  | "processing"
  | "success"
  | "failed"
  | "cancelled"
  | "error";

type UnreachableReason =
  | "host has no internet connection"
  | "Nylon Pay services seem to be down";

type WebhookEventType =
  | "transaction.successful"
  | "transaction.failed"
  | "transaction.processing"
  | "transaction.cancelled";

type Currency =
  | "USD"
  | "EUR"
  | "GBP"
  | "KES"
  | "UGX"
  | "TZS"
  | "RWF"
  | "CDF"
  | "XAF";
```

`UnreachableReason` is the `message` when `reason` is `NETWORK` or
`SERVICES_DOWN`. See [Offline and Nylon down](./configuration.md#offline-and-nylon-down).

### The `Result` shape

One `Result` type is used everywhere a spec signature reads `Result<T, E>`
(hook callbacks, error results):

```typescript
type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };
```

`ok: true` carries the `value`; `ok: false` carries the structure `SdkError`
(`E` = `SdkError` in most read positions, though hook callbacks spell it
`string`, see [Error Categories](./errors.md)). Sync and blocking operations
return this shape; only `collectPayment`/`makePayout` return a PaymentInstance
and a `wait()` promise instead.

### Hooks

Every hook is wrapped: `fn` is the handler, `onError` (required) receives any
throw/rejection from `fn`, and `enabled` (default true) toggles it off.
The SDK runs `fn` inside a safe boundary so merchant code can never crash the
payment flow. Failures route to `onError` instead of bubbling.

```typescript
type SdkHook<Fn> = {
  enabled?: boolean; // default true
  fn: Fn;
  onError: (error: unknown) => void | Promise<void>;
};

// The input handed to an after* hook: the final wire payload (reference
// resolved, phone normalized, before*-hook mutations applied), plus `raw`
// carrying the untouched original merchant input. This lets a hook log both
// what hit the wire and what the merchant typed.
type AfterHookInput<Input> = Input & { raw: Input };

type SdkHooks = {
  beforeCollect?: SdkHook<
    (
      input: CollectPaymentInput,
    ) => CollectPaymentInput | void | Promise<CollectPaymentInput | void>
  >;
  afterCollect?: SdkHook<
    (
      result: Result<{ reference: string; status: string }, string>,
      input: AfterHookInput<CollectPaymentInput>,
    ) => void | Promise<void>
  >;
  beforePayout?: SdkHook<
    (
      input: MakePayoutInput,
    ) => MakePayoutInput | void | Promise<MakePayoutInput | void>
  >;
  afterPayout?: SdkHook<
    (
      result: Result<{ reference: string; status: string }, string>,
      input: AfterHookInput<MakePayoutInput>,
    ) => void | Promise<void>
  >;
};

type SdkErrorHandler = (error: SdkError) => void | Promise<void>;

type NylonPayConfig = {
  apiKey: string;
  apiSecret: string;
  baseUrl?: string;
  timeoutMs?: number;
  maxRetries?: number;
  maxPollIntervalMs?: number;
  /** Optional cap. When omitted, wait() polls until terminal. */
  maxPollDurationMs?: number;
  /** Optional cap. When omitted, wait() polls until terminal. */
  maxPollAttempts?: number;
  /** When a polled payment reports delayed: true, "wait" (default) keeps polling; "return" resolves with the still-pending payment. */
  onDelayed?: "wait" | "return";
  /** Custom fetch implementation. Defaults to `globalThis.fetch`. Essential for edge runtimes and testing. */
  fetch?: typeof globalThis.fetch;
  /** Force a new instance even if one already exists for this key+secret+url. Defaults to `false`. See invariant 27. */
  force?: boolean;
  hooks?: SdkHooks;
  /** Handle structured errors returned by operations on this SDK instance. */
  onError?: SdkErrorHandler;
};

type Customer = {
  name: string;
  /** Phone number in any common format, normalized to digits with the market's calling code */
  phoneNumber: string;
  email?: string;
};

### Phone Number Normalization

Every `phoneNumber` field accepted by the SDK is normalized to digits with the
market's calling code (no `+`) before it reaches the backend. Uganda is `256…`,
Kenya `254…`, Tanzania `255…`, Rwanda `250…`, DR Congo `243…`, Republic of
Congo `242…`, Zambia `260…`. The
normalization runs at three layers for defense-in-depth:

1. **SDK (client-side):** `normalizePhone(phone, currency)` runs synchronously
   before the request is signed and sent. The wire payload always carries the
   normalized number.
2. **Backend Zod schema:** collect/payout validate the number for the payment
   currency. `verifyPhone` and KYC accept any live market.
3. **Provider formatters:** strip `+`/spaces again before handing the number to
   the provider. They do not force Uganda.

Normalization rules:

| Rule | Example |
|------|---------|
| Strip all whitespace | `+254 710 000 000` → `+254710000000` |
| Strip leading `+` | `+254710000000` → `254710000000` |
| If starts with `0` and length is 10, prepend the **currency's** dial code | UGX `0768499027` → `256768499027`; KES `0710000000` → `254710000000` |
| If it is 9 digits (a local number typed without its `0`, or a Republic of Congo local whose `0` stays), prepend the **currency's** dial code | TZS `712345678` → `255712345678`; XAF `06 123 4567` → `242061234567` |
| International numbers already carrying a calling code pass through | `254710000000` → `254710000000` |

Dial codes: UGX `256`, KES `254`, TZS `255`, RWF `250`, CDF `243`, XAF `242`,
ZMW `260`. Unknown currency uses `256`. `verifyPhone` has no currency: a local
`0…` or 9-digit number is treated as Uganda; other markets must be passed in
international form (`+254…`, `254…`).

The normalized result is what gets stored in the `Transaction.phone` field and sent
to payment providers.

**Accepted input formats (any of these work):**

| Format | Pattern | Example |
|--------|---------|---------|
| Local (10-digit) | `0XXXXXXXXX` | `0768499027` (UGX), `0710000000` (KES) |
| Local without the `0` (9-digit) | `XXXXXXXXX` | `768499027` (UGX), `712345678` (TZS) |
| International with `+` | `+<dial>XXXXXXXXX` | `+256768499027`, `+254710000000` |
| International without `+` | `<dial>XXXXXXXXX` | `256768499027`, `254710000000` |
| With spaces (any format) | n/a | `+256 768 499 027`, `+254 710 000 000` |

Merchants can pass phone numbers in any of these formats. The system handles
normalization. The merchant does not need to format numbers before calling
the SDK. A collect or payout still requires the number to belong to the
payment currency's market.

type Destination = {
  accountHolderName: string;
  accountNumber: string;
  bankName?: string;
  phone: string;
};

type InvoiceItem = {
  name: string;
  quantity: number;
  /** Price per unit, smallest currency unit. Wire field: `unitPrice`. */
  unitPrice: number;
};

type BankDetails = {
  accountNumber: string;
  bankName: string;
};

type CollectSms = {
  /** Custom text sent to the payer on success, 1 to 160 UTF-16 code units after trimming. */
  message: string;
};

type CollectPaymentInput = {
  amount: number;
  currency: Currency;
  customer: Customer;
  description: string;
  reference?: string;
  method?: PaymentMethod;
  bank?: BankDetails;
  tags?: string[];
  metadata?: Record<string, string>;
  sms?: CollectSms;
  testOutcome?: "success" | "fail" | FailureCode;
  prompt?: "pin";
};

type MakePayoutInput = {
  amount: number;
  currency: Currency;
  customer: Customer;
  destination: Destination;
  description: string;
  reference?: string;
  tags?: string[];
  metadata?: Record<string, string>;
  testOutcome?: "success" | "fail" | FailureCode;
  prompt?: "pin";
};

type GetStatusInput = {
  reference: string;
};

type GetTransactionInput = {
  id?: string;
  reference?: string;
};

type VerifyPhoneInput = {
  phoneNumber: string;
  purpose?: "collection" | "payout";
};

type CreateInvoiceInput = {
  amount: number;
  currency: Currency;
  customerEmail: string;
  customerName?: string;
  customerPhone?: string;
  description?: string;
  dueDate?: string;
  items?: InvoiceItem[];
  merchantReference?: string;
  tags?: string[];
  metadata?: Record<string, string>;
};

type ListTransactionsInput = {
  tags?: string[];
  status?: TransactionStatus;
  /** The full TransactionType union. Reproduced verbatim: charge maps to "collection" for merchant-owned charges, but every published value is filterable, matching the reference SDKs. */
  type?: TransactionType;
  limit?: number;   // 1–100, default 20
  offset?: number;  // default 0
  createdAfter?: string;  // ISO 8601
  createdBefore?: string; // ISO 8601
};

type TransactionSummary = {
  id: string;
  reference: string;
  amount: number;
  currency: Currency;
  status: TransactionStatus;
  type: TransactionType;
  method: string | null;
  mode: TransactionMode;
  tags: string[];
  createdAt: string;
  updatedAt: string;
};

type ListTransactionsResponse = {
  transactions: TransactionSummary[];
  count: number;
  limit: number;
  offset: number;
  tags: string[];
};

type VerifyWebhookInput = {
  payload: string | Uint8Array;
  signature: string;
  secret: string;
  /**
   * Replay-protection window in seconds. After the signature is verified, the
   * timestamp carried inside the signed body must be within this many seconds of
   * now, or verification fails. Defaults to 300 (5 minutes).
   *
   * `0` means a tolerance of zero seconds, maximum strictness, which rejects
   * essentially everything. It does NOT disable the check. To opt out, pass the
   * exported `DISABLE_FRESHNESS_CHECK` sentinel deliberately (not recommended;
   * a captured webhook then verifies forever).
   */
  toleranceSeconds?: number;
};

type Transaction = {
  id: string;
  reference: string;
  amount: number;
  currency: Currency;
  status: TransactionStatus;
  type: TransactionType;
  method: PaymentMethod;
  description: string;
  // Present (true) only when this response replayed an existing transaction
  // for a reused reference. No new payment was initiated. See
  // "Reference uniqueness and replay" in operations.md.
  duplicate?: boolean;
  // The underlying operator's (telco's/bank's) own transaction id, what the
  // paying customer sees on their receipt. For cross-validating customer pay
  // claims. Null until the operator reports it (typically at terminal status).
  operatorTid?: string | null;
  /** Normalized digits with the market's calling code, see Phone Number Normalization */
  phone: string;
  email: string | null;
  failureReason: string | null;
  failureCategory?: FailureCategory | null;
  failureCode?: FailureCode | null;
  /**
   * Humanized status description. For `on_hold` statuses, this provides
   * a plain-language explanation (e.g., "This payout is being reviewed and
   * will complete shortly."). For failed transactions, this is typically the same
   * as `failureReason`. Populated by the backend when available.
   */
  statusText?: string;
  metadata: Record<string, string>;
  mode: TransactionMode;
  createdAt: string;
  updatedAt: string;
  /** True when the payment has been in a non-terminal state longer than the delayed threshold (~3 minutes). Not a status value. */
  delayed?: boolean;
};

type StatusResponse = {
  reference: string;
  status: TransactionStatus;
  amount: number;
  currency: Currency;
  id: string;
  operatorTid: string | null;
  failureReason: string | null;
  failureCategory?: FailureCategory | null;
  failureCode?: FailureCode | null;
  /**
   * Humanized status description. For `on_hold` statuses, this provides
   * a plain-language explanation (e.g., "This payout is being reviewed and
   * will complete shortly."). Populated by the backend when available.
   */
  statusText?: string;
  updatedAt: string;
  /** True when the payment has been in a non-terminal state longer than the delayed threshold (~3 minutes). Not a status value. */
  delayed?: boolean;
};

type PhoneVerification = {
  phoneNumber: string;
  customerName: string;
  verified: boolean;
};

type InvoiceResponse = {
  id: string;
  invoiceNumber: string | null;
  paymentLink: string;
  url?: string;
  amount: string;
  currency: string;
  status: string;
};

type WebhookPayload = {
  /** Backend delivery id (`buildDeliveryBody` field name; snake_case on the wire). */
  delivery_id: string;
  event: WebhookEventType;
  payload: WebhookTransactionSnapshot;
  timestamp: string;
};
```

### WebhookTransactionSnapshot

Merchant-facing transaction record delivered inside a webhook payload. Field
names match the wire JSON exactly (camelCase in both TypeScript and Python)
because merchants type their `JSON.parse()` / `json.loads()` output against
this directly, it is NOT passed through the SDK's snake_case ↔ camelCase
wire conversion.

```typescript
type WebhookTransactionSnapshot = {
  transactionId: string;
  reference: string;
  /**
   * Decimal-string amount (matches backend wire JSON). Null only when the
   * backend could not read the transaction record while dispatching.
   */
  amount: string | null;
  currency: string | null;
  status: TransactionStatus;
  previousStatus: TransactionStatus;
  /** Null when the transaction has no stored value for the field. */
  type: TransactionType | null;
  method: PaymentMethod | null;
  mode: TransactionMode | null;
  failureReason: string | null;
  failureCategory?: FailureCategory | null;
  failureCode?: FailureCode | null;
  /** Present on collections this window while `charge` is deprecated. */
  legacyType?: "charge";
  operatorTid: string | null;
};
```

Every key is always present, the backend sends an explicit null rather than
omitting one, so the shape a merchant types against never changes.
`statusText` belongs to the `Transaction` shape, and the statuses it describes
(`on_hold`, `under_review`) emit no webhook at all.

## Transaction Shape

The transaction record returned by `getTransaction`, `wait()`, and event handlers. See `Transaction` type above for the full shape.

## Webhook Event Catalog

Events are delivered as POST requests to the merchant's configured webhook URL. The body carries a `payload` field (not `data`) holding the merchant-facing transaction record. The signature does NOT live in the body, it travels in the `x-nylon-signature` HTTP header.

| Event Type | Trigger |
|------------|---------|
| `transaction.successful` | A transaction reaches `successful` status |
| `transaction.failed` | A transaction reaches `failed` status |
| `transaction.processing` | A transaction is mid-flight (rare; mostly for in-flight dashboards) |
| `transaction.cancelled` | A transaction is cancelled before reaching a terminal state |

**Webhook payload shape:** See `WebhookPayload` and `WebhookTransactionSnapshot` types above.

No other status emits a webhook. A payout parked for review (`on_hold`, `under_review`) stays silent until it resolves to one of the four above. Both collections and payouts use this same catalog, `payload.type` distinguishes them.

**Signature form:** lowercase hex, the one canonical form (see invariant 28). Verification rejects any other spelling.

### Delivery Headers

| Header | Value |
|--------|-------|
| `content-type` | `application/json` |
| `x-nylon-signature` | HMAC-SHA256 over the **raw body bytes**, keyed with the merchant's **webhook secret**, lowercase hex |
| `x-nylon-event` | The event type, mirroring `event` in the body |
| `x-nylon-delivery-id` | The delivery id, mirroring `delivery_id` in the body |
| `x-nylon-timestamp` | The delivery timestamp, mirroring `timestamp` in the body |

Only the body is covered by the signature. The `x-nylon-event`,
`x-nylon-delivery-id`, and `x-nylon-timestamp` headers are conveniences for
routing and logging, and a replay attacker can set them to anything. Never use
the header timestamp for the freshness check, read `timestamp` from the body
after the HMAC verifies (invariants 8 and 23, [D16](./decision-records.md#d16-webhook-verification-is-replay-protected)).

The webhook secret is a **separate credential from `apiSecret`**. Requests and
responses are signed with `apiSecret`; webhooks are signed with the webhook
secret configured on the API key.

### Worked Delivery

`timestamp` is **ISO 8601 in UTC with milliseconds and a trailing `Z`**, freshly
stamped on the first attempt and on every retry. Verifiers also accept epoch
seconds or milliseconds so a merchant's own tooling can re-stamp in tests, but
Nylon Pay emits only this form.

```
POST https://merchant.example.com/webhooks/nylonpay
content-type: application/json
x-nylon-signature: 3407e68b8e3f65fc8a4811f637a60ae16bc2629056f7cdf4057e21bbc2b24b5b
x-nylon-event: transaction.successful
x-nylon-delivery-id: 7c9e6679-7425-40de-944b-e07fc1f90ae7
x-nylon-timestamp: 2026-06-11T09:30:00.000Z

{
  "delivery_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "event": "transaction.successful",
  "payload": {
    "transactionId": "3f9c1a7e-5b2d-48c6-a0e8-f4b1d7c92e50",
    "reference": "ORDER-2026-001",
    "amount": "5000",
    "currency": "UGX",
    "status": "successful",
    "previousStatus": "pending",
    "type": "collection",
    "method": "mobileMoney",
    "mode": "live",
    "failureReason": null,
    "operatorTid": "MP240611.0930.A12345"
  },
  "timestamp": "2026-06-11T09:30:00.000Z"
}
```

Verify the **exact bytes received**, before any JSON parse or re-serialization
(invariants 8 and 29): re-serializing changes key order and whitespace, so a
genuine delivery would fail its own signature. Frameworks that expose only a
parsed body need their raw-body option enabled.

**Delivery guarantees:**
- At-least-once delivery. Five attempts with exponential backoff over roughly fifteen minutes, then one attempt nightly for up to five further nights before the delivery is retired.
- Merchants must respond with 2xx within 10 seconds
- Duplicate delivery is possible, merchants must be idempotent (use `delivery_id` or `reference` for deduplication)

