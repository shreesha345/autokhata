@AGENTS.md

# AutoKhata (Razorpay AI Buildathon, Track 01)

AutoKhata (formerly OrderMitra, copied from `D:\Coding\intova-grp`) is an agentic WhatsApp billing desk for a pharma wholesaler.
Retail pharmacies (humans) order on WhatsApp by text, voice note, photo, PDF or Excel. The AI agent matches items, checks stock, credit
and drug licence, bills with GST, and collects through Razorpay Payment Links with pay-early discounts. Staff only review and dispatch.
See README.md for the full feature list and file layout.

GitHub: https://github.com/shreesha345/autokhata (renamed from `ordermitra` on 2026-12-01).

## Decisions
- **Buyer is a human** (pharmacy on WhatsApp). There is no buyer agent and no agent-to-agent negotiation.
- **AI model: Google** (Google AI Studio key in `.env`). Keep the Nemotron path but don't make it the default.
- **Track 01: AI Growth & Agentic Commerce.** It fits the track's "conversational in-app checkout" direction. The track bar is: every
  money action explainable, bounded and gated, plus an audit trail and one failure handled well.
- The model only reads and decides; prices, stock, GST, discounts and credit decisions are computed by code.
- Stock is reserved only after payment, never when a bill is drafted.
- Free plans only. Razorpay test keys (`rzp_test_`). Never commit `.env*`.
- Product name comes from `APP_NAME` (default `AutoKhata`, `src/lib/brand.ts`). The logo is in `src/lib/logo.ts`, shared by sidebar,
  favicon (`src/app/icon.svg`), `/logo.svg` wordmark and the invoice PDF.

## Razorpay features
| Feature | Status |
|---|---|
| Payment Links + `payment_link.paid` webhook (signature checked) | in the app |
| Payment Link `expire_by` tied to the pay-early discount window | to do |
| Partial refunds for short or damaged delivery | to do |
| Route linked account + transfer `on_hold` until delivery confirmed | to do (check Route is enabled in test mode) |
| Audit trail page of every money action with its reason | to do (agent steps are logged already) |

## 14. To-do (living list: update every session)
- [x] Copy OrderMitra into this folder, rename to AutoKhata, new logo, rename GitHub repo
- [x] Push this folder to github.com/shreesha345/autokhata on top of the OrderMitra history; simplified README with logo
- [x] Back on the Google model (the uncommitted Meta "Muse Spark" switch from intova-grp was dropped; its env is in `.env.meta.bak`)
- [ ] Run the app with the copied `.env`; confirm WhatsApp + Razorpay test webhooks via `npm run dev:tunnel`
- [ ] Reserve stock on the paid webhook, not at billing; full refund if stock ran out
- [ ] Payment Link `expire_by`; on expiry close the bill and tell the retailer
- [ ] Partial refund flow for shortages (WhatsApp: "received 48 of 50")
- [ ] Route on_hold payout released on delivery confirmation (stretch)
- [ ] Audit trail page: every money action, who/what decided, why
- [ ] Demo: one full WhatsApp order to payment, and one failure handled well
- [ ] Public repo README, architecture diagram, 5-minute pitch video
- [x] Repo holds only the project: removed cost breakdown, old plan page and demo-video scripts; test inputs live in `samples/`
