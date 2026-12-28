# UCP notes for buying agents

Detail behind the [UCP table in the README](../README.md#ucp-at-a-glance): what each part of the Universal Commerce Protocol lets an agent rely on, and what it does not.

- Latest dated release: [`2026-08-25`](https://ucp.dev/latest/specification/overview/)
- "Draft" means merged upstream but not in the `2026-08-25` release
- The profile lives at `/.well-known/ucp`. `ucp` is a provisional [IANA well-known URI](https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml) (2026-10-26)

**Capabilities:** [Ask](#ask) · [Lodging booking](#lodging-booking) · [Food checkout](#food-checkout) · [Catalog feed](#catalog-feed) · [Catalog recommendations](#catalog-recommendations)

**Prices and terms:** [Variant condition](#variant-condition) · [`list_price`](#list_price) · [Return policy](#return-policy) · [Purchase options](#purchase-options) · [Nested line items](#nested-line-items) · [Split payments](#split-payments) · [Create Checkout sources](#create-checkout-sources) · [Complete Checkout](#complete-checkout)

**Access and transport:** [Google MCP transport](#google-mcp-transport) · [Identity linking with DPoP](#identity-linking-with-dpop) · [Permalink version pin](#permalink-version-pin) · [WebMCP](#webmcp)

---

## Ask

**Status:** in `2026-08-25`, backported in place on 2026-11-02 with no new version tag. Capability `dev.ucp.common.ask`.

- Free-form Q&A across verticals: MCP `ask_business`, REST `POST /ask`.
- Answers are *indicative*. Prices, availability, totals, taxes, fulfillment estimates, and policy terms in an `answer` are not commitments.
- On conflict, the owning structured capability (`catalog`, `cart`, `checkout`, `order`, `booking`) is authoritative.
- `ask` MUST NOT mutate those resources.
- A store on `2026-08-25` can declare `dev.ucp.common.ask` without moving to draft.

Sources: [spec](https://ucp.dev/latest/specification/common/ask/) · [PR #538](https://github.com/Universal-Commerce-Protocol/ucp/pull/538) (merged 2026-10-07) · [backport PR #1024](https://github.com/Universal-Commerce-Protocol/ucp/pull/1024) · [write-up](https://ucpchecker.com/blog/ucp-ask-merged-common-capability) (updated 2026-11-03)

## Lodging booking

**Status:** draft, 2026-09-24; cleanup 2026-12-17. Capability `dev.ucp.lodging.booking`. First non-shopping vertical.

- Search and quotation responses are *provisional*, not a reservation. Creating a booking session makes `totals[]` and the cancellation policy *authoritative*.
- The sum of `schedules[].amount` in the selected payment term MUST equal the `totals` entry with `type: "total"`.
- Complete still requires a trusted UI unless the AP2 Mandates extension is negotiated.
- MCP/OpenRPC methods: `create_booking`, `get_booking`, `update_booking`, `complete_booking`, `cancel_booking`. The `_session` suffix was removed on 2026-12-17.
- REST paths remain `/booking-sessions`, for example `/booking-sessions/{id}/complete`.
- `booker` is `first_name`, `last_name`, `email`, `phone_number`, `birthdate`. It has no `company` or `address`.
- The draft banner is gone, but profile examples still use `version: "draft"`.

Sources: [draft spec](https://ucp.dev/draft/specification/lodging/booking/) · [PR #780](https://github.com/Universal-Commerce-Protocol/ucp/pull/780) · [cleanup PR #1257](https://github.com/Universal-Commerce-Protocol/ucp/pull/1257) · [UCP Playground 0.17.0 test store](https://ucpchecker.com/blog/playground-0-17-0-hotel-test-store-lodging-booking) (2026-09-25), profile at `https://ucpplayground.com/lodging-merchant/.well-known/ucp`

## Food checkout

**Status:** draft, 2026-11-10; announced 2026-11-12. Capability `dev.ucp.food.checkout` with extensions `dev.ucp.food.fulfillment` and `dev.ucp.food.tip`. Second non-shopping vertical.

- A session is bound to one `food_establishment`.
- Menus, discovery prices, and prep times are *provisional*. Each create or update re-validates against live kitchen state and returns authoritative `line_items[].totals` and `totals[]`.
- A line is a `dish` plus priced `modifications[]` and an unpriced kitchen `note`. Notes MUST NOT alter price or structured modifications.
- Create Checkout names exactly one source: `cart_id` alone, or `food_establishment` plus `line_items`. Mixed or partial sources are rejected without a session. `fulfillment`, `tip`, and `payment` MAY still accompany `cart_id`.
- Complete still requires a trusted UI unless the AP2 Mandates extension is negotiated. It injects the kitchen order and returns `order.label` and `order.tracking_url`.
- The seller remains merchant of record.

Sources: [draft spec](https://ucp.dev/draft/specification/food/checkout/) · [PR #897](https://github.com/Universal-Commerce-Protocol/ucp/pull/897) · [source exclusivity PR #1052](https://github.com/Universal-Commerce-Protocol/ucp/pull/1052) · [announcement](https://github.com/Universal-Commerce-Protocol/ucp/discussions/1077) · [write-up](https://ucpchecker.com/blog/ucp-food-checkout-step-by-step) (2026-11-11), test restaurant at `https://food.ucpsandbox.com`

## Catalog feed

**Status:** draft, 2026-12-01. Delivery capability `dev.ucp.common.feed` plus shopping record type `dev.ucp.shopping.catalog.feed`.

- Bulk, *point-in-time* catalog publication for offline indexing. Feed prices are not a quote.
- When live Catalog Search or Lookup are advertised, those operations are *authoritative* for serving-time price and availability.
- A business advertises one `config.endpoint` that serves a caller-provisioned feed list. Each entry points at an immutable snapshot manifest and files: `dev.ucp.shopping.catalog.jsonl` (gzip) or `dev.ucp.shopping.catalog.parquet`.
- Product and Variant ids in the feed MUST match Lookup and cart/checkout `item.id` where those operations are advertised.
- Supplemental feeds overlay partial records by id. They cannot add or remove products.
- There is no MCP Feed tool. The feed list is an HTTPS GET.

Sources: [common spec](https://ucp.dev/draft/specification/common/feed/) · [catalog spec](https://ucp.dev/draft/specification/shopping/catalog/feed/) · [PR #866](https://github.com/Universal-Commerce-Protocol/ucp/pull/866)

## Catalog recommendations

**Status:** draft, 2026-12-10. Extension `dev.ucp.shopping.catalog.recommendations` on Catalog Search.

- A Platform sends `relation` (`similar`, `complementary`, or `substitute`) plus `references[]` (catalog `id`). It uses the same MCP tool as search, `search_catalog`.
- Responses are ordinary Catalog Search `products[]`, not a quote. Checkout remains authoritative.
- When `relation` is omitted, advertised `references` are ranking inputs, not a related-items query.
- A Business MUST NOT ignore an unadvertised `relation`. The error is `unsupported_relation`, not a general search.
- `substitute` does not by itself preserve pack size, `quantity_unit`, or compatibility.
- Out of scope: unanchored recommendations, related items on Lookup or Get Product, and substitution preferences on cart, checkout, or order.

Sources: [draft spec](https://ucp.dev/draft/specification/shopping/extensions/recommendations/) · [PR #1097](https://github.com/Universal-Commerce-Protocol/ucp/pull/1097)

---

## Variant condition

**Status:** draft, 2026-12-22. Not in `2026-08-25`.

- Optional `condition` on a Variant: a non-empty array of distinct labels from an open vocabulary. Well-known: `new` (unused), `used` (previously used), `refurbished` (restored to working order), `secondhand` (offered as resale; does not by itself assert prior use).
- Labels combine. `["used", "refurbished"]` is used and restored. `["new", "secondhand"]` is unused resale.
- Omission means *not stated*, not `new`. Do not send an empty array. Platforms MUST NOT reject an unrecognized label or treat it as `new`.
- `filters.condition` is any-of. A variant with no `condition` does not match. A match does not imply other labels are absent.
- It describes the item as sold. It is not a quote, not a discount, and not return eligibility.

Sources: [draft catalog](https://ucp.dev/draft/specification/shopping/catalog/#variant) · [PR #1070](https://github.com/Universal-Commerce-Protocol/ucp/pull/1070) · [write-up](https://www.agentic-commerce.sh/en/news/ucp-product-condition-new-used-refurbished/) (2026-12-24)

## `list_price`

**Status:** draft, 2026-11-09. Optional and response-only.

- A reference price on catalog variants and products, and on cart, checkout, and order line items. Often shown as a strikethrough.
- It is a comparison, not a deduction. The gap to unit `price` MUST NOT appear as a discount in `totals` or `discounts.applied`.
- Platforms MUST NOT derive an amount owed from it. `totals` remain authoritative.

Sources: [draft overview](https://ucp.dev/draft/specification/overview/#list-price) · [PR #1016](https://github.com/Universal-Commerce-Protocol/ucp/pull/1016) · [write-up](https://ucpchecker.com/blog/ucp-list-price-step-by-step) (2026-11-09)

## Return policy

**Status:** draft, 2026-10-23. Extension `dev.ucp.shopping.policy.return`.

- Fills the type body on the `policies[]` primitive across catalog, cart, checkout, and order.
- Eligibility is explicit: `window`, `unlimited`, or `not_accepted`. An omitted `eligibility` is not a verdict, and other omitted fields do not mean free or unlimited.
- A `window` presents `duration` and `anchor`. The business states `expires_at` after the anchor event. Platforms MUST NOT compute a deadline.
- `eligibility`, listed `supported_resolutions`, and `methods` are guarantees.
- `fees[]` are estimated maximums. They are not checkout `totals[]` and not a return authorization.

Sources: [draft spec](https://ucp.dev/draft/specification/shopping/extensions/return-policy/) · [PR #634](https://github.com/Universal-Commerce-Protocol/ucp/pull/634) · [write-up](https://ucpchecker.com/blog/ucp-return-policy-extension) (2026-10-26)

## Purchase options

**Status:** draft, 2026-11-10. Extension `dev.ucp.shopping.purchase_options` plus policy type `dev.ucp.shopping.policy.subscription`.

- A variant lists `purchase_options[]` (once, or as a subscription). The Platform selects one by opaque id.
- Catalog and unselected `schedules` are *indicative*. The selected option's `schedules` *bind* on cart and checkout, and freeze onto the Order line.
- Recurring-order `schedules[].totals` are not checkout `totals[]` and are not payment schedules. Today's order is the checkout; later orders start at `starts_at`.
- Selecting a cheaper option is not a discount line.
- Where a one-time option is listed, the default MUST have no `schedules`.

Sources: [draft spec](https://ucp.dev/draft/specification/shopping/extensions/purchase-options/) · [PR #890](https://github.com/Universal-Commerce-Protocol/ucp/pull/890) · [write-up](https://ucpchecker.com/blog/ucp-subscriptions-step-by-step) (2026-11-10)

## Nested line items

**Status:** draft, 2026-12-13. Field `parent_id` on checkout and order line items.

- `parent_id` is Business-composed, non-additive bundle containment.
- Top-level lines (no `parent_id`) are the commercial unit that Platforms request, update, discount, and total. Aggregates count top-level lines only.
- Component `totals[]` are an informational breakdown of the parent. Platforms MUST NOT add them to, or substitute them for, parent or checkout `totals[]`.
- Buyer-selectable additive add-ons are out of scope for `parent_id`.

Sources: [draft checkout](https://ucp.dev/draft/specification/shopping/checkout/#nested-line-items) · [PR #976](https://github.com/Universal-Commerce-Protocol/ucp/pull/976) · [write-up](https://www.agentic-commerce.sh/en/news/ucp-bundles-nested-line-items-parent-id/) (2026-12-14)

## Split payments

**Status:** the capability `dev.ucp.common.payment.split_payments` is in `2026-08-25`. Deferred schedules, below, are a draft addition from 2026-12-08. The [dated page](https://ucp.dev/latest/specification/payment/extensions/split-payments/) has neither `schedule_type` nor later-charge rules.

- An instrument group MAY set `schedule_type: "immediate"`. Those instruments are charged at completion only, for example a gift card toward a lodging deposit.
- A stated `amount` applies to the *first charge* only: the checkout total, or a selected term's `immediate` schedules.
- Later charges are the remaining payment-term schedules, or subscription recurring orders. They are paid by instruments with no `amount` that are not in an `immediate` group, in array order. With no such instrument, the submission is rejected.
- Without Split Payments, a multi-schedule term still requires one instrument capable of every schedule.
- Per-checkout `allowed_combinations` in the response MAY only narrow the profile.

Sources: [draft spec](https://ucp.dev/draft/specification/payment/extensions/split-payments/) · [PR #987](https://github.com/Universal-Commerce-Protocol/ucp/pull/987) · [write-up](https://www.agentready.market/research/ucp-split-payments-deposit-balance-later-agents) (2026-12-10)

## Create Checkout sources

**Status:** draft, 2026-12-22. Breaking vs `2026-08-25`. The [dated cart page](https://ucp.dev/latest/specification/shopping/cart/) still shows `cart_id` plus `"line_items": []`, with cart contents winning on overlap.

- Create Checkout names exactly one item source: inline `line_items`, or a Cart `cart_id`.
- With `cart_id`, the Platform MUST NOT send checkout-state (`line_items`, `buyer`, `context`, `payment`, or extension checkout state). Request-scoped `signals` and `attribution` MAY accompany it.
- The Business MUST reject a mixed or empty-source create without opening a session. Changes after conversion go through Update Checkout.
- `cart_id` requires negotiated Cart in shopping. Food allows out-of-band `cart_id` without that negotiation, and MAY send `fulfillment`, `tip`, and `payment` with it.
- Schema checks only `cart_id` XOR `line_items`. It does not prove Cart was negotiated or that the cart exists.

Sources: [draft checkout](https://ucp.dev/draft/specification/shopping/checkout/#create-checkout) · [draft cart](https://ucp.dev/draft/specification/shopping/cart/#cart-to-checkout-conversion) · [PR #1052](https://github.com/Universal-Commerce-Protocol/ucp/pull/1052) · [write-up](https://www.agentready.market/research/ucp-cart-to-checkout-conversion-cart-id) (2026-12-25)

## Complete Checkout

**Status:** draft clarification, 2026-11-07.

- Complete Checkout is a command against established terms, not an update. Terms change through Update Checkout, before completion.

Sources: [draft checkout](https://ucp.dev/draft/specification/shopping/checkout/#complete-checkout) · [PR #1057](https://github.com/Universal-Commerce-Protocol/ucp/pull/1057)

---

## Google MCP transport

**Status:** beta, early access. Google's profile of UCP's MCP binding for Native Checkout and Cart, not a new UCP version.

- JSON-RPC `tools/call` over HTTP POST. No `initialize`, no sessions, no streaming.
- Google parses only `result.structuredContent`, which holds the same checkout or cart object as REST.
- Tools include `complete_checkout` and `cancel_checkout`, and cart tools when enabled.
- REST remains the recommended default. Merchant Center self-serve validation is REST-only.
- MCP requires `ucp.version` `2026-04-08` or later, and per-account enablement after Google's integration testing.
- When MCP is enabled, Google selects the first RPC entry (`mcp` or `rest`) under `dev.ucp.shopping`.

Sources: [Google guide](https://developers.google.com/merchant/ucp/guides/overview/mcp-transport) · [Google's November 2026 updates](https://developers.google.com/merchant/ucp/latest-updates) (last updated 2026-11-17) · [write-up](https://ucpchecker.com/blog/google-ucp-mcp-transport-beta) (2026-11-20)

## Identity linking with DPoP

**Status:** draft, 2026-12-19. The [dated page](https://ucp.dev/latest/specification/common/identity-linking/) has no DPoP section.

- Opt-in sender-constrained user identity tokens ([RFC 9449](https://datatracker.ietf.org/doc/html/rfc9449)). Bearer remains the default.
- Protected-resource metadata is the switch: `dpop_signing_alg_values_supported` to support it, `dpop_bound_access_tokens_required` to require it. Listing it only on the authorization server is not enough.
- Present `Authorization: DPoP` plus a proof. Proof errors are not `identity_required`.
- On MCP, every tool call is a `POST` to one URL, so the proof does not identify the operation.

Sources: [draft spec](https://ucp.dev/draft/specification/common/identity-linking/) · [PR #1155](https://github.com/Universal-Commerce-Protocol/ucp/pull/1155)

## Permalink version pin

**Status:** draft, 2026-12-17. The [dated page](https://ucp.dev/latest/specification/permalink/) has no `ucp/version`.

- The control parameter `ucp/version` MAY pin field-path query parameters to a dated `ucp.version`.
- A permalink is a browser GET that can pre-fill a cart. Loading it is not a quote, and not authorization to complete checkout or take payment.
- When `ucp/version` is absent, the business uses its documented default and MUST NOT reject the request for that alone.
- It is consumed on resolution and MUST NOT appear on the redirect URL.

Sources: [draft spec](https://ucp.dev/draft/specification/permalink/) · [PR #793](https://github.com/Universal-Commerce-Protocol/ucp/pull/793) · [write-up](https://www.agentic-commerce.sh/en/news/ucp-shopping-permalink-version-webmcp/) (2026-12-17)

## WebMCP

**Status:** schema only, 2026-12-17. Not in `2026-08-25`.

- The service `transport` enum adds `webmcp`. The binding (docs, OpenRPC, UI extension) has not shipped.
- Not a quote or execute path.

Sources: [PR #1183](https://github.com/Universal-Commerce-Protocol/ucp/pull/1183) · [write-up](https://www.agentic-commerce.sh/en/news/ucp-shopping-permalink-version-webmcp/) (2026-12-17)
