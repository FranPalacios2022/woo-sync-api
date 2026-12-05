# Woo Sync API

> 🚧 **Work in progress.** Built in public as I move from WordPress development into Laravel backend work. Progress is tracked in [PLAN.md](PLAN.md).

A Laravel service that keeps a WooCommerce store in sync with an external inventory: stock and prices go out to WooCommerce, orders come back in through webhooks, and every sync is logged and retried when it fails.

It's based on a real problem I solved inside WordPress at work — connecting WooCommerce stores to an ERP and updating stock from CSV files. This project rebuilds that idea the way I'd design it today: as a separate, tested backend service.

## Planned features

- [ ] Product catalog with SKU, stock and price, exposed as a REST API
- [ ] Token authentication (Laravel Sanctum) and roles (admin / operator)
- [ ] Stock movements with an audit trail, applied in database transactions
- [ ] CSV stock import with validation and an all-or-nothing option
- [ ] Push stock and price changes to WooCommerce through queued jobs, with retries
- [ ] Receive WooCommerce order webhooks, verify their HMAC signature and discount stock
- [ ] Hourly reconciliation job that compares local and WooCommerce stock
- [ ] Sync log endpoint to see what was sent, what failed and why
- [ ] Feature tests, Docker setup and CI

## Stack

PHP 8.3 · Laravel · MySQL · Redis (queues) · Sanctum · PHPUnit/Pest · Docker · GitHub Actions · WooCommerce REST API

## Docs

- [Architecture](docs/architecture.md) — data model, endpoints and sync flows
- [Plan](PLAN.md) — weekly roadmap

## Author

Francisco Palacios — [GitHub](https://github.com/FranPalacios2022) · [LinkedIn](https://www.linkedin.com/in/francisco-palacios-b8077222b)
