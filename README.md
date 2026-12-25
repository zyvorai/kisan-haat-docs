<img src="docs/assets/hero.svg" width="100%" alt="Kisan Haat: Farmer surplus marketplace.">

**Surplus vegetables find a buyer nearby instead of going to waste.**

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

## How it fits together

```mermaid
flowchart LR
  M([Mobile app<br/>Expo]) --> API[API<br/>Fastify]
  W([Website]) --> API
  O([Operator desk]) --> API
  API --> DB[(PostgreSQL)]
```

## Running it

Running or deploying it needs the private source; to request access, write to sales@zyvor.dev. With access, see [local run](docs/local-run.md) and the [deploy runbook](DEPLOY.md).

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.
