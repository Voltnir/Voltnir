<!--
  Draft GitHub org profile README for https://github.com/Voltnir
  (SEO/GEO Phase 4 — off-site entity signal).

  To publish: create a repo named `.github` under the Voltnir org and put this
  file at `profile/README.md` — GitHub then renders it on the org's profile
  page. The same copy works for the Codeberg org description
  (https://codeberg.org/Voltnir) — Codeberg renders an org description and,
  for Forgejo versions that support it, a `.profile` repo README.

  Identity consistency (keep in sync with the site + JSON-LD):
  brand "Voltnir" · legal "Voltnir Technologies B.V." · contact@voltnir.io ·
  https://voltnir.io — same entity the site's Organization JSON-LD `sameAs`
  points at, which is what makes this page an entity-disambiguation signal.
-->

# Voltnir

**Voltnir is self-hosted EPEX SPOT M7 intraday trading middleware for power
trading desks.** It is a single static binary that owns the exchange
connection — session, sequencing, order-book consistency, reconnects — and
exposes a live order book, order management, and real-time position, cash, and
P&L tracking over REST, WebSocket, and gRPC, with an embedded trading
terminal. It runs on your infrastructure, with your EPEX SPOT credentials and
your trading data staying on your side.

## What it does

- **EPEX SPOT M7 connectivity** — intraday continuous, hourly through
  quarter-hour products, maintained as a live order book
- **Three APIs, one contract** — REST, WebSocket, and gRPC with the same
  operations, fields, and permissions
- **Risk built in** — position, cash-limit, and P&L tracking in real time,
  with an append-only audit trail
- **Multi-tenant** — one EPEX SPOT membership, multiple white-label desks
  with per-member limits and role-based access
- **Cross-border (XBID)** — live hub-to-hub transfer-capacity matrix,
  opt-in
- **Self-hosted** — a single binary on your Linux host; no vendor cloud in
  the trading path

## Learn more

- **Site:** [voltnir.io](https://voltnir.io) · **full feature reference:**
  [voltnir.io/features](https://voltnir.io/features)
- **Explainers:** [What is EPEX SPOT M7?](https://voltnir.io/learn/what-is-epex-spot-m7)
  · [What is XBID?](https://voltnir.io/learn/what-is-xbid)
  · [What are quarter-hour products?](https://voltnir.io/learn/what-are-quarter-hour-products)
- **Try it:** free simulator license via the
  [customer portal](https://portal.voltnir.io) — runs against EPEX SPOT SIM,
  no sales call
- **Contact:** [contact@voltnir.io](mailto:contact@voltnir.io)

---

<sub>Voltnir Technologies B.V. · Netherlands</sub>
