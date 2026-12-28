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
| **UCP** (Universal Commerce Protocol) | Commerce profile at `/.well-known/ucp`; catalog, cart, checkout, order. Bindings: REST, MCP, A2A, or embedded. Latest dated release: [`2026-08-25`](https://ucp.dev/latest/specification/overview/). | Discover capabilities; run checkout sessions |
| **A2A** (Agent2Agent) | Agent-to-agent tasking. Agent Card at `/.well-known/agent-card.json`. Stable spec: [v1.0.0](https://a2a-protocol.org/latest/specification/). | Delegated buy / quote workflows |
| **ACP** (Agentic Commerce Protocol) | Checkout sessions + delegated payment tokens. OpenAI/Stripe; latest snapshot [`2026-04-17`](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol). | In-agent checkout; seller remains merchant of record |
| **AP2** (Agent Payments Protocol) | Checkout and Payment mandates ([v0.2](https://ap2-protocol.org/ap2/specification/)). Optional UCP extension for autonomous complete. | Cryptographic proof of what was authorized and paid |
| **OpenAPI / REST** | Human + machine HTTP contract | Same commercial truth as MCP |

**Rule of thumb:** protocols are *transport and discovery*. Commercial truth (products, prices, policy, mandates) should live in a **versioned seller catalog**, not in prompt text.

### UCP at a glance

UCP changes most weeks. "Draft" means merged upstream but not in the `2026-08-25` release. Rules, field names, and sources for each row are in [docs/ucp.md](./docs/ucp.md).

| Topic | Status | What an agent should know |
| --- | --- | --- |
| [Ask](./docs/ucp.md#ask) | In `2026-08-25` | Free-form answers are indicative, never a commitment |
| [Lodging booking](./docs/ucp.md#lodging-booking) | Draft | Search rates are provisional; the booking session sets the total |
| [Food checkout](./docs/ucp.md#food-checkout) | Draft | Menu prices are provisional; a kitchen note never changes the price |
| [Catalog feed](./docs/ucp.md#catalog-feed) | Draft | A point-in-time snapshot; live search and lookup win when offered |
| [Catalog recommendations](./docs/ucp.md#catalog-recommendations) | Draft | Search results, not a quote |
| [Variant condition](./docs/ucp.md#variant-condition) | Draft | Omission is not `new`; not a quote or return verdict |
| [`list_price`](./docs/ucp.md#list_price) | Draft | A comparison price, never an amount owed |
| [Return policy](./docs/ucp.md#return-policy) | Draft | The seller states the deadline; fees are estimated maximums |
| [Purchase options](./docs/ucp.md#purchase-options) | Draft | Only the selected option's schedule binds |
| [Nested line items](./docs/ucp.md#nested-line-items) | Draft | Never add bundle component totals to the parent |
| [Split payments](./docs/ucp.md#split-payments) | In `2026-08-25`; deferred schedules are draft | A stated amount covers the first charge only |
| [Create Checkout sources](./docs/ucp.md#create-checkout-sources) | Draft; breaking vs `2026-08-25` | `cart_id` or `line_items`, never both |
| [Complete Checkout](./docs/ucp.md#complete-checkout) | Draft clarification | A command on agreed terms, not an update |
| [Google MCP transport](./docs/ucp.md#google-mcp-transport) | Google beta | REST is still Google's recommended default |
| [Identity linking with DPoP](./docs/ucp.md#identity-linking-with-dpop) | Draft | Opt-in; Bearer is still the default |
| [Permalink version pin](./docs/ucp.md#permalink-version-pin) | Draft | Loading a link is not a quote or an authorization |
| [WebMCP](./docs/ucp.md#webmcp) | Schema only | Not usable yet |

---

## Deterministic agent pricing checklist

Agents cannot safely buy from prose PDFs. A pricing surface is agent-ready when:

1. **Stable identifiers** for product, plan, SKU, and components
2. **Explicit units** (seat, 1K tokens, GPU-hour, credit pack)
3. **Formulas or tiers** that two agents recompute to the same number
4. **Eligibility** (region, segment, commitment) encoded, not implied
5. **Conflicts resolved** (marketing vs MSA vs rate card) before publish
6. **Provenance** linking material fields to approved evidence
7. **Quote path** separate from browse: signed / policy-gated when needed; search results, catalog feeds, reference prices, and UCP `ask` answers are not authoritative session totals
8. **Settlement** on seller payment rails or a signed webhook handoff (seller remains merchant of record)

If any of (1)–(3) fail, agents will invent prices. That is not commerce; that is hallucination.

---

## Browse vs quote vs execute

| Stage | Public? | What agents get |
| --- | --- | --- |
| **Browse / discover** | Often public | Products, indicative prices, constraints. Search results, menus, catalog feeds, and `ask` answers are provisional. |
| **Quote** | Usually credentialed | Binding-ish commercial answer under policy. UCP: checkout, food checkout, or booking session with seller-computed `totals[]`. ACP: checkout session. AP2: Checkout Mandate bound to a merchant-signed checkout JWT. |
| **Execute / settle** | Credentialed + rails | Charge or webhook on seller stack. UCP/ACP complete; AP2 Payment Mandate + receipt. Seller remains merchant of record. |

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

The maximum is 12. **10 or more** is workable for production agent traffic. **Under 8** is demo theater.

---

## PairRail Atlas (one implementation)

PairRail Atlas is a **seller-side** catalog and protocol control plane:

- Import commercial sheets with AI and check each price against its source; Deep verification runs on every plan, with more on Pro
- Publish versioned catalogs with policy and readiness scores
- Serve live public pricing over MCP on every plan; Pro adds UCP, ACP, A2A, and UAP
- Issue live quotes on Pro; Sandbox quotes are marked as a rehearsal
- Rehearse the billing handoff with Mock on Sandbox; on Pro, approved quotes go to Stripe, Chargebee, or a signed webhook

It is **not** a marketplace that takes buyer funds as merchant of record.

Learn more: [pairrail.com/product](https://www.pairrail.com/product)

---

## Related reading

- [MCP specification (`2026-07-28`)](https://modelcontextprotocol.io/specification/2026-07-28): tool/resource interface; stateless core
- [UCP specification (`2026-08-25`)](https://ucp.dev/latest/specification/overview/) · [GitHub](https://github.com/Universal-Commerce-Protocol/ucp) · discovery at `/.well-known/ucp`
- [UCP notes](./docs/ucp.md) in this repo: drafts, sources, and engineering write-ups by topic
- [A2A specification (v1.0.0)](https://a2a-protocol.org/latest/specification/) · Agent Card `/.well-known/agent-card.json`
- [AP2 specification (v0.2)](https://ap2-protocol.org/ap2/specification/) · [GitHub](https://github.com/google-agentic-commerce/ap2): Checkout and Payment mandates
- [ACP](https://agenticcommerce.dev) · [GitHub snapshot `2026-04-17`](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol): checkout + delegate-payment OpenAPI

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
