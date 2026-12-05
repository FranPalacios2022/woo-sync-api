# Architecture

First design. It will change as the project grows — that's expected; record the decisions at the bottom.

## Overview

```
 CSV / API client ──► Woo Sync API (Laravel) ──► queue (Redis) ──► WooCommerce REST API
                            ▲                                            │
                            └──────── order webhooks (signed) ◄──────────┘
```

- The API is the **source of truth for stock**. WooCommerce gets a copy.
- Anything that talks to WooCommerce runs in a **queued job**, so a slow or failing store never blocks an API request.
- Every call to or from WooCommerce writes a **sync log** row.

## Data model

| Table | Main columns | Notes |
| --- | --- | --- |
| `users` | name, email, password, role | role: `admin` or `operator` |
| `products` | sku (unique), name, price, stock, woo_product_id, synced_at | `stock` never below 0 |
| `stock_movements` | product_id, user_id (nullable), delta, reason, source, created_at | source: `api`, `csv`, `woo_order`, `reconcile` |
| `orders` | woo_order_id (unique), status, total, payload (json), processed_at | Unique id makes webhook retries idempotent |
| `sync_logs` | direction, type, status, product_id, message, payload, attempts | direction: `out` / `in`; status: `ok`, `failed` |

## Endpoints (v1)

| Method | Path | Who | What |
| --- | --- | --- | --- |
| POST | `/api/auth/token` | public | Email + password → Sanctum token |
| GET | `/api/products` | any user | Paginated list, filter by SKU, name, low stock |
| POST | `/api/products` | admin | Create product |
| PATCH | `/api/products/{sku}` | admin | Update name or price |
| POST | `/api/products/{sku}/stock` | operator | Stock movement `{ delta, reason }` |
| POST | `/api/imports/stock` | admin | CSV `sku,stock` — validates every row first |
| POST | `/api/webhooks/woocommerce/orders` | WooCommerce | Verifies signature, stores order, discounts stock |
| GET | `/api/sync-logs` | admin | Filter by status, type, date |

## Flows

### Stock change → WooCommerce

1. A movement is saved inside a DB transaction (product row locked with `lockForUpdate`).
2. After commit, dispatch `PushStockToWooCommerce($product)`.
3. The job calls `PUT /wp-json/wc/v3/products/{id}` with the new `stock_quantity`.
4. On failure: retry with backoff (e.g. 3 tries), then log `failed`.

### WooCommerce order → stock

1. WooCommerce sends `order.created` to the webhook URL.
2. Verify the `X-WC-Webhook-Signature` header: base64 of the HMAC-SHA256 of the raw body, using the webhook secret. Reject if it doesn't match.
3. If `woo_order_id` already exists, return 200 and do nothing (WooCommerce retries).
4. Otherwise store the order and queue a job that creates one `stock_movement` per line item.

### Hourly reconciliation

A scheduled command reads stock from WooCommerce in pages and logs every SKU whose stock differs. First version only reports; fixing automatically can come later.

## Local environment

- `docker compose` with: app (PHP 8.3), MySQL, Redis, and a **WordPress + WooCommerce** container to test against a real store.
- WooCommerce REST keys and the webhook secret live in `.env`, never in the repo.

## Decision log

| Date | Decision | Why |
| --- | --- | --- |
| | | |
