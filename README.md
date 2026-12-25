<img src="docs/assets/hero.svg" width="100%" alt="Kisan Haat: Farmer surplus marketplace.">

# Kisan Haat

Farmer surplus marketplace. When harvest outruns the mandi, **kisans list leftover vegetables**, nearby buyers reserve, and everyone settles **cash on delivery (COD) only**.

It is for small farmers with more harvest than the mandi will take, and for buyers near them. This repository holds the public documentation; the application source is private.

## Try it

- **Live site:** [kishanhatt.zyvor.dev](https://kishanhatt.zyvor.dev) ([API readiness](https://kishanhatt.zyvor.dev/api/ready)). It did not respond when this page was last checked.
- **Docs site:** [zyvorai.github.io/kisan-haat-docs](https://zyvorai.github.io/kisan-haat-docs/)
- [Client overview (PDF)](docs/Kisan-Haat-Client-Overview.pdf)

## Payments

**Harvest sales (kisan to buyer):** cash on delivery only, at the gate. Call, WhatsApp or SMS the other party from the listing and deal screens.

**Free for villagers: no plan fees, no commission.** The old daily and monthly plans are switched off; nothing is charged.

## Parts

| Piece | What it is | Docs |
|---|---|---|
| API | Fastify and PostgreSQL: sign-in, listings, reservations, admin | [Server](server.md) |
| Mobile app | Expo, Hindi, Bhojpuri, English and more, offline-first | [Mobile](mobile.md) |
| Operator desk | Moderation UI for staff | [Admin](admin.md) |
| Website | Static site with browsing | [Web](web.md) |

## Running it

Running or deploying it needs the private source; to request access, write to sales@zyvor.dev. With access, see [local run](docs/local-run.md) and the [deploy runbook](DEPLOY.md).

## License

Source-available under the [Zyvor Production Licence v2.0](LICENSE) (SPDX `LicenseRef-Zyvor-Production-2.0`). Copyright © 2026 Zyvor AI Labs Private Limited.

**Free, with no order** ([Kisan Haat Docs Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. Other use needs a paid Order.
