# CHING API Reference

Complete endpoint catalog. Base URL: `https://api.ching.co.il/ching/v1`. All endpoints require `Authorization: Bearer <API_KEY>` unless noted.

**Hosted pages:** checkout sessions, setup sessions, and the customer billing portal are all served from `https://secured.ching.co.il`. The `url` field returned by `POST /checkout_sessions`, `POST /setup_sessions`, and `POST /billing_portal_sessions` already points there - just redirect the customer to it.

**Reminders:**
- Amounts are integer **agorot** (100 = 1.00 ILS).
- Currency is `ils` (only option).
- Test keys = `ck_test_*`, live keys = `ck_live_*`.
- For plan signup, always use `/checkout_sessions`; for saving a card, always use `/setup_sessions` (see SKILL.md Two Golden Rules).

## Response Envelope

All successful responses:
```json
{ "success": true, "data": { ... } }
```

Errors:
```json
{
  "success": false,
  "error": {
    "status": 400,
    "code": "price_archived",
    "message": "This price is archived and cannot be used..."
  }
}
```

Common error codes: `NO_ACCESS_ERROR` (401), `NOT_FOUND_ERROR` (404), `LIVE_KEY_INACTIVE_ERROR` (401), `price_archived` (400), validation codes per resource.

## Idempotency

Send `Idempotency-Key: <uuid>` on any `POST` (charges, subscriptions, refunds...). The first request runs; a retry with the same key and body within 24 hours returns the saved response with `Idempotent-Replayed: true` and does not run again - safe to retry after a timeout. Same key with a different body: `400 idempotency_key_reused`. First request still running: `409 idempotency_key_in_use` (retry shortly). Keys are per project and mode.

## Testing failures

- Card `4000 0000 0000 0002`: declined on the sandbox form, nothing saved.
- Card `4000 0000 0000 0341`: saves fine, every later charge declines (start, renewal, dunning retry, upgrade). Also `POST /payment_methods/test-card` with `card_index: 3`.
- `POST /subscriptions/{id}/simulate_renewal` (test keys only): runs the renewal - or the next dunning retry for a `past_due` subscription - now, through the same code as the cron. Returns `{ outcome, charge, failure_message, subscription }`; `outcome`: `renewed` | `declined` | `canceled` | `no_payment_method` | `locked` | `frozen` | `error`. `409 subscription_not_renewable` unless `active` / `trialing` / `past_due`.

## Checkout Sessions

Hosted checkout - redirect the customer here to subscribe or pay.

### `POST /checkout_sessions`

Request:
| Field | Type | Required | Notes |
|---|---|---|---|
| `customer` | string | yes | `cus_...` |
| `price` | string | yes | `price_...` (determines amount, currency, interval) |
| `success_url` | string | yes | Where to redirect after success |
| `cancel_url` | string | yes | Where to redirect on cancel |
| `subscription_data.trial_end` | string | no | Recurring price only. ISO 8601 date-time (up to 730 days ahead): the subscription starts `trialing` and the first charge and billing day are that moment, overriding the price's trial. |

Response:
```json
{
  "id": "co_abc",
  "url": "https://secured.ching.co.il/checkout/co_abc",
  "expires_at": "2026-04-23T10:30:00Z"
}
```

Session TTL: 30 minutes. CHING does not emit `checkout_session.*` webhooks; fulfil from the underlying `charge.succeeded` / `subscription.created` events, or poll this session by id.

### `GET /checkout_sessions/{id}`

Returns the session with its current `status`: `pending` | `succeeded` | `failed` | `expired` | `canceled`.

## Setup Sessions

Hosted card collection - redirect the customer here to save a card without charging.

### `POST /setup_sessions`

Request:
| Field | Type | Required | Notes |
|---|---|---|---|
| `customer` | string | yes | `cus_...` |
| `success_url` | string | yes | |
| `cancel_url` | string | yes | |
| `metadata` | object | no | Arbitrary key/value |
| `subscription` | string | no | `sub_...` of the same customer (`active` / `trialing` / `past_due`). When the session succeeds, the new card becomes that subscription's payment method - a hosted update-card page. |

Response:
```json
{
  "id": "seti_abc",
  "object": "setup_session",
  "customer": "cus_xxx",
  "subscription": null,
  "status": "pending",
  "url": "https://secured.ching.co.il/setup/seti_abc",
  "success_url": "...",
  "cancel_url": "...",
  "metadata": null,
  "livemode": false,
  "expires_at": "2026-04-24T09:00:00Z",
  "created": "2026-04-23T09:00:00Z"
}
```

Session TTL: 24 hours. On success, a `payment_method` (`pm_*`) is attached to the customer. Listen for `setup_session.completed`.

### `GET /setup_sessions/{id}`

Same shape; current `status` of `pending` | `requires_action` | `succeeded` | `failed` | `canceled` | `expired`.

## Customers

### `POST /customers`

| Field | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes | |
| `email` | string | no | |
| `phone` | string | no | E.164 or Israeli format; auto-normalized |
| `locale` | string | no | Defaults to `"he"` |
| `taxId` | string | no | Israeli ID / company number |
| `metadata` | object | no | |

Response: `{ id: "cus_...", object: "customer", ..., livemode, created }`

### `GET /customers/{id}`

Retrieve a customer.

### `GET /customers`

List. Supports pagination via `?limit=` and `?starting_after=`.

### `POST /customers/{id}` (update)

Same fields as create; all optional; unsupplied fields are unchanged.

### `GET /customers/{id}/payment_methods`

Returns `{ data: [ { id: "pm_...", type: "card", card: { brand, last4, exp_month, exp_year, ... }, is_default, status: "active" } ] }`.

### `GET /customers/{id}/payment_methods/inactive`

Same shape for detached cards.

## Products

### `POST /products`

| Field | Type | Required |
|---|---|---|
| `name` | string | yes |
| `description` | string | no |
| `image_url` | string | no |
| `metadata` | object | no |

### `GET /products/{id}`, `GET /products`, `POST /products/{id}` (update)

Update accepts `name`, `description`, `image_url`, `active`, `metadata`.

## Prices

### `POST /prices`

| Field | Type | Required | Notes |
|---|---|---|---|
| `product` | string | yes | `prod_...` |
| `unit_amount` | integer | yes | Agorot |
| `currency` | string | no | Defaults to `"ils"` |
| `type` | string | yes | `"recurring"` or `"one_time"` |
| `tax_mode` | string | no | `"inclusive"` (default) or `"exclusive"` |
| `recurring` | object | if `type=recurring` | `{ interval: "month"|"year", interval_count?: number, trial_period_days?: number }` |
| `metadata` | object | no | |

Once created, price `unit_amount` is immutable for billing - create a new price to change it (use `apply_mode` below for migration).

### `GET /prices/{id}`, `GET /prices?product=prod_...`

### `POST /prices/{id}` (update)

| Field | Type | Notes |
|---|---|---|
| `unit_amount` | integer | New amount |
| `apply_mode` | string | **Required:** `"now"` \| `"new_subscribers_only"` \| `"scheduled"` |
| `effective_date` | string | Required when `apply_mode=scheduled` (ISO timestamp) |
| `trial_period_days` | integer | |
| `tax_mode` | string | |
| `metadata` | object | |

### `DELETE /prices/{id}/pending_migration`

Cancel a scheduled price migration.

## Subscriptions

### `POST /subscriptions`

| Field | Type | Required | Notes |
|---|---|---|---|
| `customer` | string | yes | |
| `payment_method` | string | yes | Must be active `pm_*` on this customer |
| `price` | string | yes | |
| `metadata` | object | no | |
| `trial_end` | string | no | ISO 8601 date-time up to 730 days ahead. The subscription starts `trialing`; nothing is charged now; the first charge and billing day are this moment. Overrides the price's trial. Use when moving subscribers from another provider. |
| `trial_period_days` | integer | no | 1-730, instead of `trial_end`. Sending both: `400 trial_conflict`. |

Response:
```json
{
  "id": "sub_xxx",
  "object": "subscription",
  "customer": "cus_xxx",
  "default_payment_method": "pm_xxx",
  "status": "active",
  "currency": "ils",
  "items": [{ "id": "si_xxx", "price": "price_xxx", "quantity": 1 }],
  "billing_cycle_anchor": "2026-04-23T09:00:00Z",
  "current_period_start": "2026-04-23T09:00:00Z",
  "current_period_end": "2026-05-23T09:00:00Z",
  "cancel_at_period_end": false,
  "latest_charge": "ch_xxx",
  "metadata": null,
  "livemode": false,
  "created": "2026-04-23T09:00:00Z"
}
```

Statuses: `active` | `trialing` | `past_due` | `canceled` | `incomplete` | `incomplete_expired`.

A declined renewal moves the subscription to `past_due` and it is retried 3, 7 and 14 days apart, then canceled (`subscription.canceled` with `reason: dunning_exhausted`). The merchant can change the gaps, or keep it `past_due` with no more retries after the last one, in the dashboard (Settings → Failed renewals). `subscription.past_due` carries `next_retry_at` (null when no retry is scheduled).

### `POST /subscriptions/{id}/cancel`

```json
{ "cancel_at_period_end": false }
```

`true` = stays `active` until `current_period_end` then transitions to `canceled`.
`false` (default) = canceled immediately and for good - also on a subscription already scheduled to cancel (it overrides the schedule; it does not undo it). Cancelling an already-canceled subscription is a no-op.

### `POST /subscriptions/{id}/resume`

Undo a scheduled cancellation (`cancel_at_period_end: true`). No body. The subscription keeps its current period and renews as usual - no charge, no new subscription. Returns the subscription and fires `subscription.updated` with `cancel_at_period_end: false`. No-op when nothing is scheduled; `409 subscription_not_resumable` for a `canceled` / `incomplete_expired` subscription.

### `POST /subscriptions/{id}/discounts`

```json
{ "discount": "disc_..." }
```

or `{ "code": "WELCOME" }` (a coupon code; a code shared by several rules attaches every rule that fits).

Attach a discount to a running (`active` / `trialing` / `past_due`) subscription. No charge now: the discount reduces the next renewal(s) per its `duration` - 100% with `duration: "once"` makes the next renewal free, 50% `once` halves it. The discount must be on, inside its active window, under its caps, and target the subscription's product/price in its currency. Intro-by-days discounts are start-only. Errors: `409 subscription_not_discountable`, `404 discount_not_found`, `409 discount_inactive`, `409 discount_max_redemptions_reached`, `400 discount_not_applicable`, `400 discount_not_supported`, `409 discount_already_attached`. Attaching is the redemption: it counts toward the caps now; renewals don't count again and aren't blocked by caps. Returns the subscription (`next_charge_*` reflects the discount, `discounts[]` lists attached discounts with their `di_*` ids) and fires `discount.applied` (`data`: `id` di_*, `subscription`, `customer`, `discount` disc_*, `status`, `charges_applied`).

### `DELETE /subscriptions/{id}/discounts/{applied_id}`

Remove an attached discount (`di_*`). It stops reducing charges from the next renewal; past charges are unchanged. `404 applied_discount_not_found`, `409 applied_discount_not_active` (already completed/removed). Fires `discount.removed`. `discount.expired` fires when a discount's `duration` runs out.

### `POST /subscriptions/{id}/delay_next_charge`

```json
{ "days": 14 }
```

Free days: extends the current period (or trial) by `days` (1-365) and moves `billing_cycle_anchor` by the same amount, so later renewals shift too. Nothing charged or refunded. `active` / `trialing` only (`409 subscription_not_delayable` for `past_due` - attach a discount instead); `409 subscription_renewing` if a renewal is running - retry. Fires `subscription.updated` with `current_period_end` and `previous_period_end`.

### `POST /subscriptions/{id}/payment_method`

```json
{ "payment_method": "pm_..." }
```

Move the subscription onto another saved card of the same customer. Renewals always charge the subscription's own card (`default_payment_method`), never the customer's default card, so this is how a customer changes the card on a running subscription. To collect a brand-new card and attach it in one step, create a setup session with `subscription`. Nothing is charged now. A `past_due` subscription whose retries stopped because it had no usable card is retried on the next renewal run. Errors: `400 payment_method_not_owned`, `400 payment_method_inactive`, `409 subscription_not_updatable` (canceled / incomplete). Returns the subscription and fires `subscription.updated` with `default_payment_method`.

An immediate upgrade through `change_price` charges the new price for the share of the period left, minus a credit for the unused part of the old plan (capped at what was paid this period; same currency and cycle only, none in a trial). The response carries `charge_amount` and `credit_amount`; pass `credit_unused: false` to skip the credit.

`change_price` never grants the target price's `trial_period_days` (trials apply only when a subscription starts). To give an upgrading customer free time, call `change_price` with `change_timing: "at_period_end"` and/or `delay_next_charge`, or attach a 100% `once` discount.

The `next_charge_*` estimate on `GET /subscriptions/{id}` already uses `pending_price` when a scheduled plan change takes effect at the next renewal.

### `GET /subscriptions/{id}`, `GET /subscriptions`

## Charges

One-time charge on a saved payment method.

### `POST /charges`

| Field | Type | Required | Notes |
|---|---|---|---|
| `customer` | string | yes | |
| `payment_method` | string | yes | Must be active card |
| `amount` | integer | yes | Agorot |
| `currency` | string | no | Defaults `"ils"` |
| `description` | string | no | |
| `installments` | object | no | `{ count: 1-12 }` |
| `metadata` | object | no | |

Response:
```json
{
  "id": "ch_xxx",
  "object": "charge",
  "status": "succeeded",
  "amount": 5000,
  "currency": "ils",
  "installments": { "count": 3 },
  "captured": true,
  "refunded_amount": 0,
  "failure_code": null,
  "failure_message": null,
  "document": null,
  "livemode": false,
  "created": "2026-04-23T09:00:00Z"
}
```

Statuses: `succeeded` | `failed` | `pending` | `processing` | `canceled`.

### `GET /charges/{id}`, `GET /charges`

## Refunds

### `POST /refunds`

| Field | Type | Required | Notes |
|---|---|---|---|
| `charge` | string | yes | |
| `amount` | integer | yes | Agorot, <= remaining refundable |
| `reason` | string | no | `"requested_by_customer"` \| `"duplicate"` \| `"fraudulent"` |
| `metadata` | object | no | |

Response statuses: `succeeded` | `failed` | `pending`.

Refunds carry `document`: `null`, or `{ status: "issued" | "skipped" | "failed", number, pdf_url }` when the project issues refund documents automatically (dashboard Settings → Refund documents, Glance invoicing). Licensed dealer: a credit note for the refunded amount (with its negative receipt). Exempt dealer: receipt cancellation on a full refund, negative receipt on a partial one. A document failure never fails the refund.

### `GET /refunds/{id}`, `GET /refunds`

## Payment Methods

Payment methods are created indirectly via setup sessions or checkout sessions. There is no direct `POST /payment_methods` on the public API.

### `GET /customers/{id}/payment_methods`, `GET /customers/{id}/payment_methods/inactive`

### `POST /payment_methods/{id}/detach`

Removes a card from a customer; it moves to the inactive list.

### `POST /payment_methods/{id}/set_default`

Marks this card as the default for future charges/subscriptions.

## Documents (Israeli Tax Invoices)

Auto-generated when a charge succeeds and invoicing is enabled in the project.

### `GET /documents`, `GET /documents/{id}`

Returns invoice/receipt metadata (type: `invoice_receipt` | `receipt` | `credit_note`), amount, status, and `pdf_url` when available.

## Webhooks

### `POST /webhooks`

| Field | Type | Required | Notes |
|---|---|---|---|
| `url` | string | yes | HTTPS URL |
| `events` | string[] | yes | Specific events or `["*"]` |

Response includes `secret` (`whsec_*`) - store it, it's shown only on creation.

### `GET /webhooks`, `DELETE /webhooks/{id}`

### Event payload

```json
{
  "id": "evt_xxx",
  "type": "charge.succeeded",
  "data": { "...object matching the event's resource..." },
  "livemode": false,
  "created": "2026-04-23T09:00:00Z"
}
```

### Signature verification

Header: `Ching-Signature: <hex>`. Verify HMAC-SHA256 of the **raw request body** against the webhook secret:

```js
const expected = crypto.createHmac('sha256', webhook_secret).update(rawBody).digest('hex')
crypto.timingSafeEqual(Buffer.from(expected, 'hex'), Buffer.from(headerValue, 'hex'))
```

Never compute over the re-serialized JSON - use the exact bytes you received.

### Available event types

- `setup_session.completed` / `.failed` / `.expired`
- `payment_method.attached` / `.detached`
- `charge.succeeded` / `.failed`
- `refund.created` (failed refunds return a synchronous 400 and do NOT emit a webhook)
- `subscription.created` / `.updated` / `.canceled` / `.past_due` / `.trial_will_end`

Not emitted (despite sometimes appearing in older references): `checkout_session.*`, `customer.*`, `payment_method.updated`, `refund.failed`, `document.issued`. For checkout fulfilment, subscribe to `charge.succeeded` / `subscription.created` instead.

## Billing Portal

Customer-facing self-service. You create a session, the customer gets a URL. The portal itself is served from `https://secured.ching.co.il`.

### `POST /billing_portal_sessions`

```json
{ "customer": "cus_xxx" }
```

Returns `{ url, token, expires_at }`. The `url` looks like `https://secured.ching.co.il/portal/<token>`. Redirect the customer to it.

### Customer-scoped portal endpoints (use returned `token`)

These endpoints are used inside the hosted portal, but are documented for completeness:

- `GET /billing_portal/me`
- `GET /billing_portal/me/subscriptions`
- `POST /billing_portal/me/subscriptions/{id}/cancel`
- `POST /billing_portal/me/subscriptions/{id}/resume`
- `GET /billing_portal/me/payment_methods`
- `POST /billing_portal/me/payment_methods/setup` - initiates a setup session
- `GET /billing_portal/me/documents`

## Pagination

List endpoints use cursor pagination:

```
GET /customers?limit=25&starting_after=cus_xyz
```

`limit` is 1-100 (default 100). Lists are newest first. The response includes `has_more: boolean`; pass the last item's `id` as the next `starting_after` until `has_more` is false. An unknown cursor returns `400 invalid_starting_after`. Paginated: customers, charges, subscriptions, refunds, documents, products, prices, discounts.

## Idempotency

The API does not support an `Idempotency-Key` header yet. Before retrying a mutating request after a timeout, check whether the first attempt went through (for example, list the customer's charges).

## Rate Limits

Documented per key in the dashboard. 429 responses include `Retry-After` seconds - back off and retry.

## Quick Endpoint Map

```
Auth
  (header)   Authorization: Bearer ck_(test|live)_...

Checkout / Setup (hosted, redirect-based)
  POST   /checkout_sessions
  GET    /checkout_sessions/{id}
  POST   /setup_sessions
  GET    /setup_sessions/{id}

Customers
  POST   /customers
  GET    /customers
  GET    /customers/{id}
  POST   /customers/{id}
  GET    /customers/{id}/payment_methods
  GET    /customers/{id}/payment_methods/inactive

Catalog
  POST   /products
  GET    /products[/{id}]
  POST   /products/{id}
  POST   /prices
  GET    /prices[/{id}]
  POST   /prices/{id}
  DELETE /prices/{id}/pending_migration

Billing
  POST   /subscriptions
  GET    /subscriptions[/{id}]
  POST   /subscriptions/{id}/cancel
  POST   /subscriptions/{id}/resume
  POST   /subscriptions/{id}/discounts
  DELETE /subscriptions/{id}/discounts/{applied_id}
  POST   /subscriptions/{id}/delay_next_charge
  POST   /subscriptions/{id}/payment_method
  POST   /charges
  GET    /charges[/{id}]
  POST   /refunds
  GET    /refunds[/{id}]

Payment methods
  POST   /payment_methods/{id}/detach
  POST   /payment_methods/{id}/set_default

Webhooks
  POST   /webhooks
  GET    /webhooks
  DELETE /webhooks/{id}

Portal
  POST   /billing_portal_sessions
```
