# Agent Commerce Reference

A public technical reference for **agentic commerce**: how machines discover catalogs, compute deterministic prices, request signed quotes, and settle on seller rails.

This is **not** a standards body and not PairRail product docs. It is a living map of protocols, checklists, and comparison notes for engineers and buying agents.

**PairRail Atlas** is one seller-side control plane that implements several of these patterns:

- Product: [pairrail.com](https://www.pairrail.com)
- Pricing: [pairrail.com/pricing](https://www.pairrail.com/pricing)
- Protocols overview: [pairrail.com/protocols](https://www.pairrail.com/protocols)

---

## Protocol map (commerce-relevant)

| Protocol / surface | Role in commerce | Typical agent need |
| --- | --- | --- |
| **MCP** (Model Context Protocol) | JSON-RPC tool/resource interface. Spec revision [`2026-07-28`](https://modelcontextprotocol.io/specification/2026-07-28) is stateless, self-contained requests with per-request metadata. | Browse catalog, request quote, execute |
| **UCP** (Universal Commerce Protocol) | Commerce profile at `/.well-known/ucp` ([IANA well-known URI](https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml) `ucp`, provisional, 2026-10-26); catalog, cart, checkout, order; draft bulk catalog feed. Bindings: REST, MCP, A2A, or embedded. Schema `transport` enum also lists `webmcp` (binding not shipped). Latest dated release: [`2026-08-25`](https://ucp.dev/latest/specification/overview/). | Discover capabilities; run checkout sessions |
| **A2A** (Agent2Agent) | Agent-to-agent tasking. Agent Card at `/.well-known/agent-card.json`. Stable spec: [v1.0.0](https://a2a-protocol.org/latest/specification/). | Delegated buy / quote workflows |
| **ACP** (Agentic Commerce Protocol) | Checkout sessions + delegated payment tokens. OpenAI/Stripe; latest snapshot [`2026-04-17`](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol). | In-agent checkout; seller remains merchant of record |
| **AP2** (Agent Payments Protocol) | Checkout and Payment mandates ([v0.2](https://ap2-protocol.org/ap2/specification/)). Optional UCP extension for autonomous complete. | Cryptographic proof of what was authorized and paid |
| **OpenAPI / REST** | Human + machine HTTP contract | Same commercial truth as MCP |

**Rule of thumb:** protocols are *transport and discovery*. Commercial truth (products, prices, policy, mandates) should live in a **versioned seller catalog**, not in prompt text.

**UCP MCP (Google Native Checkout, beta):** Google's merchant guide documents an early-access MCP slice for shopping checkout and cart: JSON-RPC `tools/call` over HTTP POST, no `initialize`, no sessions, no streaming; Google parses only `result.structuredContent` (same object as REST). REST remains the recommended default; Merchant Center self-serve validation is REST-only. MCP requires `ucp.version` `2026-04-08` or later and per-account enablement after Google's integration testing. When MCP is enabled, Google selects the first RPC entry (`mcp` or `rest`) under `dev.ucp.shopping`. Platform profile of UCP's MCP binding, not a new UCP version. Guide: [MCP transport (Beta)](https://developers.google.com/merchant/ucp/guides/overview/mcp-transport) (listed in [Google's November 2026 updates](https://developers.google.com/merchant/ucp/latest-updates), last updated 2026-11-17).

**UCP lodging (draft; cleanup 2026-12-17):** first non-shopping vertical. Capability `dev.ucp.lodging.booking` ([draft spec](https://ucp.dev/draft/specification/lodging/booking/)). Search/quotation responses are *provisional*; creating a booking session makes `totals[]` and cancellation policy *authoritative*. Complete still requires a trusted UI unless the AP2 Mandates extension is negotiated. Selected payment-term `schedules[].amount` MUST equal the `totals` entry with `type: "total"`. MCP/OpenRPC methods (2026-12-17, [PR #1257](https://github.com/Universal-Commerce-Protocol/ucp/pull/1257)): `create_booking`, `get_booking`, `update_booking`, `complete_booking`, `cancel_booking` — REST paths remain `/booking-sessions`. `booker` is `first_name`, `last_name`, `email`, `phone_number`, `birthdate` (no `company` or `address`). WIP draft banner removed; profile examples still `version: "draft"` — not in the `2026-08-25` release.

**UCP food (draft, 2026-11-10):** second non-shopping vertical. Capability `dev.ucp.food.checkout` with extensions `dev.ucp.food.fulfillment` and `dev.ucp.food.tip` ([draft spec](https://ucp.dev/draft/specification/food/checkout/), merged [PR #897](https://github.com/Universal-Commerce-Protocol/ucp/pull/897); announced 2026-11-12). Session is bound to one `food_establishment`. Menus and discovery prices are *provisional*; each create/update re-validates against live kitchen state and returns authoritative `line_items[].totals` and `totals[]`. A line is a `dish` plus priced `modifications[]` and an unpriced kitchen `note` (notes MUST NOT alter price or structured modifications). Complete still requires a trusted UI unless the AP2 Mandates extension is negotiated. Seller remains merchant of record. Schema is `version: "draft"` — not in the `2026-08-25` release.

**UCP ask (`2026-08-25`, backported 2026-11-02):** Common capability `dev.ucp.common.ask` ([spec](https://ucp.dev/latest/specification/common/ask/)). Free-form Q&A across verticals (MCP `ask_business`, REST `POST /ask`). Answers are *indicative*: prices, availability, totals, taxes, fulfillment estimates, and policy terms in an `answer` are not commitments. On conflict, the owning structured capability (`catalog`, `cart`, `checkout`, `order`, `booking`) is authoritative. `ask` MUST NOT mutate those resources. Added to the dated `2026-08-25` release in place ([PR #1024](https://github.com/Universal-Commerce-Protocol/ucp/pull/1024)); no new version tag. A store on that version can declare `dev.ucp.common.ask` without moving to draft.

**UCP return policy (draft, 2026-10-23):** shopping extension `dev.ucp.shopping.policy.return` ([draft spec](https://ucp.dev/draft/specification/shopping/extensions/return-policy/)). Fills the type body on the `policies[]` primitive across catalog, cart, checkout, and order. Eligibility is explicit (`window` / `unlimited` / `not_accepted`); omitted `eligibility` is not a verdict. A `window` presents `duration` + `anchor`; the business states `expires_at` after the anchor event — platforms MUST NOT compute a deadline. `eligibility`, listed `supported_resolutions`, and `methods` are guarantees; `fees[]` are estimated maximums, not checkout `totals[]` and not a return authorization. Schema is `version: "draft"` — not in the `2026-08-25` release.

**UCP `list_price` (draft, 2026-11-09):** optional response-only reference price on catalog variants/products and on cart, checkout, and order line items ([draft overview](https://ucp.dev/draft/specification/overview/#list-price), [PR #1016](https://github.com/Universal-Commerce-Protocol/ucp/pull/1016)). Comparison benchmark, not a deduction: the gap vs unit `price` MUST NOT appear as a discount in `totals` or `discounts.applied`; platforms MUST NOT derive an amount owed from it. `totals` remain authoritative. Not in the `2026-08-25` release.

**UCP purchase options (draft, 2026-11-10):** shopping extension `dev.ucp.shopping.purchase_options` plus policy type `dev.ucp.shopping.policy.subscription` ([draft spec](https://ucp.dev/draft/specification/shopping/extensions/purchase-options/), [PR #890](https://github.com/Universal-Commerce-Protocol/ucp/pull/890)). A variant enumerates `purchase_options[]` (once, or as a subscription); the Platform selects by opaque id. Unselected and catalog `schedules` are *indicative*; the selected option's `schedules` *bind* on cart/checkout and freeze onto the Order line. Recurring-order `schedules[].totals` are not checkout `totals[]` and are not payment schedules — today's order is the checkout; later orders start at `starts_at`. Selecting a cheaper option is not a discount line. Where a one-time option is listed, the default MUST have no `schedules`. Schema is `version: "draft"` — not in the `2026-08-25` release.

**UCP feed (draft, 2026-12-01):** bulk, point-in-time catalog publication. Common delivery capability `dev.ucp.common.feed` plus shopping record type `dev.ucp.shopping.catalog.feed` ([common spec](https://ucp.dev/draft/specification/common/feed/), [catalog spec](https://ucp.dev/draft/specification/shopping/catalog/feed/), merged [PR #866](https://github.com/Universal-Commerce-Protocol/ucp/pull/866)). A business advertises one `config.endpoint` that serves a caller-provisioned feed list; each entry points at an immutable snapshot manifest and files (`dev.ucp.shopping.catalog.jsonl` gzip, or `dev.ucp.shopping.catalog.parquet`). The feed is *point-in-time*; when live Catalog Search or Lookup are advertised, those operations are *authoritative* for serving-time price and availability. Product and Variant ids in the feed MUST match Lookup and cart/checkout `item.id` where those operations are advertised. Supplemental feeds overlay partial records by id; they cannot add or remove products. No MCP Feed tool — HTTPS GET of the feed list. Schema is `version: "draft"` — not in the `2026-08-25` release.

**UCP catalog recommendations (draft, 2026-12-10):** shopping extension `dev.ucp.shopping.catalog.recommendations` extends Catalog Search ([draft spec](https://ucp.dev/draft/specification/shopping/extensions/recommendations/), merged [PR #1097](https://github.com/Universal-Commerce-Protocol/ucp/pull/1097)). A Platform sends `relation` (`similar` / `complementary` / `substitute`) plus `references[]` (catalog `id`). Responses are ordinary Catalog Search `products[]`; checkout remains authoritative. When `relation` is omitted, advertised `references` are ranking inputs, not a related-items query. A Business MUST NOT ignore an unadvertised `relation` (error `unsupported_relation`, not a general search). `substitute` does not by itself preserve pack size, `quantity_unit`, or compatibility. Out of scope: unanchored recs, related items on Lookup/Get Product, substitution preferences on cart/checkout/order. Same MCP tool as search (`search_catalog`). Schema is `version: "draft"` — not in the `2026-08-25` release.

**UCP split payments across deferred schedules (draft, 2026-12-08):** additive to `dev.ucp.common.payment.split_payments` ([draft spec](https://ucp.dev/draft/specification/payment/extensions/split-payments/), merged [PR #987](https://github.com/Universal-Commerce-Protocol/ucp/pull/987)). An instrument group MAY set `schedule_type: "immediate"`: charged at completion only (for example a gift card toward a lodging deposit). Stated `amount` applies to the *first charge* only (checkout total, or a selected term's `immediate` schedules). Later charges — remaining payment-term schedules, or subscription recurring orders — are paid by unamounted instruments not in an `immediate` group, in array order. A later charge with no such instrument is rejected. Without Split Payments, a multi-schedule term still requires one instrument capable of every schedule. Per-checkout `allowed_combinations` in the response MAY only narrow the profile. Not in the `2026-08-25` release.

**UCP nested line items (draft, 2026-12-13):** `parent_id` on checkout and order line items is Business-composed, non-additive bundle containment ([draft checkout](https://ucp.dev/draft/specification/shopping/checkout/#nested-line-items), merged [PR #976](https://github.com/Universal-Commerce-Protocol/ucp/pull/976)). Top-level lines (no `parent_id`) are the commercial unit Platforms request, update, discount, and total. Component `totals[]` are an informational breakdown of the parent; Platforms MUST NOT treat them as additive or substitute them for parent or checkout `totals[]`. Aggregates count top-level lines only. Buyer-selectable additive add-ons are out of scope for `parent_id`. Not in the `2026-08-25` release.

**UCP identity linking DPoP (draft, 2026-12-19):** opt-in sender-constrained user identity tokens ([draft spec](https://ucp.dev/draft/specification/common/identity-linking/), [RFC 9449](https://datatracker.ietf.org/doc/html/rfc9449), merged [PR #1155](https://github.com/Universal-Commerce-Protocol/ucp/pull/1155)). Bearer remains the default. Protected-resource metadata is the switch (`dpop_signing_alg_values_supported`; `dpop_bound_access_tokens_required` to require). Authorization-server listing alone is not enough. Proof errors are not `identity_required`. On MCP, every tool call is `POST` to one URL, so the proof does not identify the operation. Dated [`2026-08-25` identity linking](https://ucp.dev/latest/specification/common/identity-linking/) has no DPoP section.

**UCP permalink `ucp/version` (draft, 2026-12-17):** shopping permalinks MAY pin field-path query parameters to a dated `ucp.version` via control parameter `ucp/version` ([draft spec](https://ucp.dev/draft/specification/permalink/), merged [PR #793](https://github.com/Universal-Commerce-Protocol/ucp/pull/793)). Loading a permalink is not authorization to complete checkout or take payment. Absent → business documented default (MUST NOT reject solely for absence). Consumed on resolution; SHOULD NOT appear on the redirect URL. Dated [`2026-08-25` permalink](https://ucp.dev/latest/specification/permalink/) has no `ucp/version`.

**UCP webmcp (schema only, 2026-12-17):** service `transport` enum adds `webmcp` ([PR #1183](https://github.com/Universal-Commerce-Protocol/ucp/pull/1183)). Binding (docs, OpenRPC, UI extension) is not shipped. Not a quote/execute path. Not in the `2026-08-25` release.

---

## Deterministic agent pricing checklist

Agents cannot safely buy from prose PDFs. A pricing surface is agent-ready when:

1. **Stable identifiers** for product, plan, SKU, and components
2. **Explicit units** (seat, 1K tokens, GPU-hour, credit pack)
3. **Formulas or tiers** that two agents recompute to the same number
4. **Eligibility** (region, segment, commitment) encoded, not implied
5. **Conflicts resolved** (marketing vs MSA vs rate card) before publish
6. **Provenance** linking material fields to approved evidence
7. **Quote path** separate from browse: signed / policy-gated when needed; search results and UCP `ask` answers are not authoritative session totals; UCP `list_price` is a comparison, not a charge; UCP return-policy `fees[]` are estimated maximums, not `totals[]` or a return authorization; UCP food kitchen `note` is not a priced modification; UCP purchase-option `schedules[].totals` are not checkout `totals[]`; UCP catalog feeds are point-in-time snapshots, not session totals; UCP catalog recommendations are Catalog Search results, not a quote; UCP nested-line component `totals[]` are a non-additive breakdown of the parent; UCP shopping permalinks are browser GET prefill, not session totals
8. **Settlement** on seller payment rails or a signed webhook handoff (seller remains merchant of record); UCP split-payment stated `amount` is first-charge only — later deferred schedules are not that amount; UCP identity-linking DPoP is opt-in — Bearer remains the default

If any of (1)–(3) fail, agents will invent prices. That is not commerce; that is hallucination.

---

## Browse vs quote vs execute

| Stage | Public? | What agents get |
| --- | --- | --- |
| **Browse / discover** | Often public | Products, indicative prices, constraints. UCP lodging: provisional search/rate lookup, not a reservation. UCP food: provisional menu/prices/prep times, not a kitchen ticket. UCP `ask`: indicative natural-language answers, not binding totals. UCP `list_price`: optional strikethrough reference, not an amount owed. UCP return policy: seller-asserted catalog `policies[]`; omitted fields are not free or unlimited; not a return authorization. UCP purchase options: catalog `schedules` are indicative. UCP catalog feed: bulk point-in-time Products for offline index; live Search/Lookup remain authoritative for price and availability when advertised. UCP catalog recommendations: Catalog Search `products[]` for `similar` / `complementary` / `substitute`; checkout remains authoritative. UCP permalink: browser GET may pre-fill cart; `ucp/version` pins field paths; loading is not a quote. UCP `webmcp`: transport enum only, not a usable path. |
| **Quote** | Usually credentialed | Binding-ish commercial answer under policy. UCP: checkout, booking, or food checkout session with seller-computed `totals[]`. ACP: checkout session. AP2: Checkout Mandate bound to a merchant-signed checkout JWT. UCP return policy: checkout `policies[]`; `fees[]` are estimated maximums, not `totals[]`. UCP food: structured `modifications[]` are priced; `note` is not. UCP purchase options: selected `schedules` bind; unselected remain indicative; recurring-order amounts are not in checkout `totals[]`. Google UCP MCP (beta): same checkout/cart objects as REST, in `result.structuredContent`. UCP catalog feed prices are not a quote. UCP catalog recommendations are not a quote. UCP nested line items: parent (no `parent_id`) is the commercial unit; component `totals[]` MUST NOT be added to parent or checkout `totals[]`. UCP lodging MCP: `create_booking` / `update_booking` (REST `/booking-sessions`). UCP identity linking: Bearer by default; DPoP-bound tokens when the resource advertises them. |
| **Execute / settle** | Credentialed + rails | Charge or webhook on seller stack. UCP Complete Checkout is a command against established terms, not an update ([draft](https://ucp.dev/draft/specification/shopping/checkout/#complete-checkout), 2026-11-07). UCP/ACP complete; AP2 Payment Mandate + receipt. Seller remains merchant of record. UCP return policy: order `expires_at` is business-resolved. UCP food complete injects the kitchen order and returns `order.label` / `tracking_url`. UCP purchase options: Order line freezes the selected option and its schedules. Google UCP MCP: `complete_checkout` / `cancel_checkout` (and cart tools when enabled) as `tools/call`; REST remains Google's recommended default. UCP split payments (draft): stated instrument `amount` is the first charge; `schedule_type: "immediate"` instruments are never charged after completion; later term/subscription schedules need an unamounted non-immediate instrument. UCP lodging MCP: `complete_booking` / `cancel_booking` (REST `/booking-sessions/{id}/complete`). UCP DPoP: present `Authorization: DPoP` plus proof; proof errors are not `identity_required`. |

Sandbox environments may watermark browse responses and mock settlement. Production should remove watermarks and connect live rails.

---

## Evaluation rubric (buying agents / architects)

Score a vendor 0–2 on each:

| Criterion | 0 | 1 | 2 |
| --- | --- | --- | --- |
| Deterministic price | Prose only | Partial tiers | Full calculator inputs |
| Protocol surface | Docs only | One rail | Multi-rail + OpenAPI |
| Conflict handling | Silent | Warnings | Fail-closed + human desk |
| Credentials | Shared keys | Scoped keys | Rotate / revoke / audit |
| Settlement | Email invoice | Manual checkout | API / webhook execute |
| Governance | None | Soft limits | Mandates + approvals |

**12+** is workable for production agent traffic. **Under 8** is demo theater.

---

## PairRail Atlas (one implementation)

PairRail Atlas is a **seller-side** catalog and protocol control plane:

- Extract and score commercial sheets (Gemini workhorse; Agentic multi-pass on Pro)
- Publish versioned catalogs with policy and readiness scores
- Serve MCP (+ production rails on Pro) with watermarked Sandbox vs live Pro
- Rehearse settlement with Mock on Sandbox; live payment rails or webhook on Pro

It is **not** a marketplace that takes buyer funds as merchant of record.

Learn more: [pairrail.com/product](https://www.pairrail.com/product)

---

## Related reading

### Specs and protocol docs

- [MCP specification (`2026-07-28`)](https://modelcontextprotocol.io/specification/2026-07-28): tool/resource interface; stateless core
- [UCP specification (`2026-08-25`)](https://ucp.dev/latest/specification/overview/) · [GitHub](https://github.com/Universal-Commerce-Protocol/ucp) · discovery at `/.well-known/ucp` ([IANA well-known URI `ucp`](https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml), provisional, 2026-10-26)
- [UCP lodging booking (draft)](https://ucp.dev/draft/specification/lodging/booking/): `dev.ucp.lodging.booking`, merged 2026-09-24 ([PR #780](https://github.com/Universal-Commerce-Protocol/ucp/pull/780)); method rename and booker cleanup 2026-12-17 ([PR #1257](https://github.com/Universal-Commerce-Protocol/ucp/pull/1257))
- [UCP food checkout (draft)](https://ucp.dev/draft/specification/food/checkout/): `dev.ucp.food.checkout` + fulfillment/tip, merged 2026-11-10 ([PR #897](https://github.com/Universal-Commerce-Protocol/ucp/pull/897)); announced 2026-11-12 ([discussion #1077](https://github.com/Universal-Commerce-Protocol/ucp/discussions/1077))
- [UCP ask (`2026-08-25`)](https://ucp.dev/latest/specification/common/ask/): `dev.ucp.common.ask`, merged 2026-10-07 ([PR #538](https://github.com/Universal-Commerce-Protocol/ucp/pull/538)); backported to the dated release 2026-11-02 ([PR #1024](https://github.com/Universal-Commerce-Protocol/ucp/pull/1024))
- [UCP return policy (draft)](https://ucp.dev/draft/specification/shopping/extensions/return-policy/): `dev.ucp.shopping.policy.return`, merged 2026-10-23 ([PR #634](https://github.com/Universal-Commerce-Protocol/ucp/pull/634))
- [UCP `list_price` (draft)](https://ucp.dev/draft/specification/overview/#list-price): optional reference price; `totals` remain authoritative ([PR #1016](https://github.com/Universal-Commerce-Protocol/ucp/pull/1016), 2026-11-09)
- [UCP purchase options (draft)](https://ucp.dev/draft/specification/shopping/extensions/purchase-options/): `dev.ucp.shopping.purchase_options` + `dev.ucp.shopping.policy.subscription`, merged 2026-11-10 ([PR #890](https://github.com/Universal-Commerce-Protocol/ucp/pull/890))
- [UCP Complete Checkout (draft)](https://ucp.dev/draft/specification/shopping/checkout/#complete-checkout): command against established terms, not an update ([PR #1057](https://github.com/Universal-Commerce-Protocol/ucp/pull/1057), 2026-11-07)
- [UCP feed (draft)](https://ucp.dev/draft/specification/common/feed/): `dev.ucp.common.feed` delivery; shopping records in [catalog feed](https://ucp.dev/draft/specification/shopping/catalog/feed/) (`dev.ucp.shopping.catalog.feed`), merged 2026-12-01 ([PR #866](https://github.com/Universal-Commerce-Protocol/ucp/pull/866))
- [UCP catalog recommendations (draft)](https://ucp.dev/draft/specification/shopping/extensions/recommendations/): `dev.ucp.shopping.catalog.recommendations` extends Catalog Search, merged 2026-12-10 ([PR #1097](https://github.com/Universal-Commerce-Protocol/ucp/pull/1097))
- [UCP split payments (draft)](https://ucp.dev/draft/specification/payment/extensions/split-payments/): `schedule_type: "immediate"` and later-charge allocation, merged 2026-12-08 ([PR #987](https://github.com/Universal-Commerce-Protocol/ucp/pull/987)); dated [`2026-08-25` split payments](https://ucp.dev/latest/specification/payment/extensions/split-payments/) has neither
- [UCP nested line items (draft)](https://ucp.dev/draft/specification/shopping/checkout/#nested-line-items): `parent_id` non-additive bundle containment, merged 2026-12-13 ([PR #976](https://github.com/Universal-Commerce-Protocol/ucp/pull/976))
- [UCP identity linking DPoP (draft)](https://ucp.dev/draft/specification/common/identity-linking/): sender-constrained user identity tokens, merged 2026-12-19 ([PR #1155](https://github.com/Universal-Commerce-Protocol/ucp/pull/1155)); dated [`2026-08-25` identity linking](https://ucp.dev/latest/specification/common/identity-linking/) has no DPoP section
- [UCP permalink `ucp/version` (draft)](https://ucp.dev/draft/specification/permalink/): pin shopping-link field paths to a dated release, merged 2026-12-17 ([PR #793](https://github.com/Universal-Commerce-Protocol/ucp/pull/793)); dated [`2026-08-25` permalink](https://ucp.dev/latest/specification/permalink/) has no `ucp/version`
- [Google UCP MCP transport (Beta)](https://developers.google.com/merchant/ucp/guides/overview/mcp-transport): Native Checkout and Cart over stateless `tools/call`; REST recommended default
- [A2A specification (v1.0.0)](https://a2a-protocol.org/latest/specification/) · Agent Card `/.well-known/agent-card.json`
- [AP2 specification (v0.2)](https://ap2-protocol.org/ap2/specification/) · [GitHub](https://github.com/google-agentic-commerce/ap2): Checkout and Payment mandates
- [ACP](https://agenticcommerce.dev) · [GitHub snapshot `2026-04-17`](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol): checkout + delegate-payment OpenAPI

### Engineering write-ups

- [UCP Playground 0.17.0 lodging test store](https://ucpchecker.com/blog/playground-0-17-0-hotel-test-store-lodging-booking) (2026-09-25): MCP/REST booking against the draft schemas; profile at `https://ucpplayground.com/lodging-merchant/.well-known/ucp`
- [UCP return policy extension](https://ucpchecker.com/blog/ucp-return-policy-extension) (2026-10-26): windows, business-stated `expires_at`, estimated-maximum `fees[]`
- [UCP ask merged; now in `2026-08-25`](https://ucpchecker.com/blog/ucp-ask-merged-common-capability) (updated 2026-11-03): indicative answers; backport [PR #1024](https://github.com/Universal-Commerce-Protocol/ucp/pull/1024) with no new version tag
- [UCP `list_price` as reference, not a deduction](https://ucpchecker.com/blog/ucp-list-price-step-by-step) (2026-11-09): strikethrough vs `totals`
- [UCP purchase options from catalog to order](https://ucpchecker.com/blog/ucp-subscriptions-step-by-step) (2026-11-10): selected schedules bind; recurring-order totals are not checkout `totals[]`
- [UCP food checkout, agent ordering step by step](https://ucpchecker.com/blog/ucp-food-checkout-step-by-step) (2026-11-11): MCP/REST against the draft food schemas; test restaurant at `https://food.ucpsandbox.com`
- [Google UCP MCP transport (beta), what it sends and skips](https://ucpchecker.com/blog/google-ucp-mcp-transport-beta) (2026-11-20): `tools/call` only; `structuredContent` is the commercial object
- [UCP split payments: deposit now, balance later](https://www.agentready.market/research/ucp-split-payments-deposit-balance-later-agents) (2026-12-10): `schedule_type: "immediate"`; first charge vs later term schedules; not in `2026-08-25`
- [UCP nested line items: kits without double-counting](https://www.agentic-commerce.sh/en/news/ucp-bundles-nested-line-items-parent-id/) (2026-12-14): `parent_id` components are non-additive; not in `2026-08-25`
- [UCP permalink `ucp/version` and `webmcp` enum](https://www.agentic-commerce.sh/en/news/ucp-shopping-permalink-version-webmcp/) (2026-12-17): pin shopping links to a dated release; `webmcp` is schema-only until the binding ships

PRs welcome for durable technical sources. Prefer linking specific README anchors (for example `#deterministic-agent-pricing-checklist`, `#protocol-map-commerce-relevant`) when citing this repo.

---

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md). Weekly citation prompts live in [docs/buying-questions.md](./docs/buying-questions.md).

**In scope:** checklists, protocol maps, evaluation rubrics, links to durable technical sources.  
**Out of scope:** affiliate spam, unsubstantiated “#1 tool” claims, dumping private product roadmaps.

---

## License

[MIT](./LICENSE) for repo materials. Linked third-party docs keep their own licenses.

---

## Maintainers

Published by [PairRail](https://github.com/PairRail). Issues and PRs welcome.
