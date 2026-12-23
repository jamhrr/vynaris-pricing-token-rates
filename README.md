# Vynaris Pricing: Every Plan, Fee, and Per-Token Rate, With the Fine Print You'll Want Before Paying

Vynaris is an OpenAI-compatible LLM gateway with two billing paths: prepaid router credit and fixed monthly plans that convert into API credit. It also privately hosts four reduced-refusal models at published per-token rates, and — unusual for this category — accepts Monero on its two larger plans. This article walks through every price on Vynaris's official pricing page as of late December 2026: the three monthly plans, the routing fee, the top-up amounts, the hosted-model token rates, the Monero surcharge, and the caveats that don't show up in the headline numbers.

If you already know what you want, here's the official page where you can grab an API key and pick a plan: [👉 Vynaris pricing and API signup](https://vynaris.com/?via=i7m8f9h4)

## The plans at a glance

| Plan | Price | What you get | Monero accepted? | Buy |
| --- | --- | --- | --- | --- |
| **S** | $20/month | $20 in monthly API credit, full routed model pool, automatic routing, per-request cost receipts, CSV ledger | No | [ Start on the S plan](https://vynaris.com/?via=i7m8f9h4) |
| **L** | $50/month | $50 in monthly API credit, everything in S, plus access to the privately hosted uncensored models | Yes, at +20% ($60 in XMR for $50 of credit) | [ Start on the L plan](https://vynaris.com/?via=i7m8f9h4) |
| **XL** | $150/month | $150 in monthly API credit, everything in S, plus hosted uncensored model access | Yes, at +20% ($180 in XMR for $150 of credit) | [ Start on the XL plan](https://vynaris.com/?via=i7m8f9h4) |

Three things about this table that matter more than the price column:

**Every monthly payment becomes API credit.** A $50 plan isn't a $50 subscription you lose if you use $12 — the full $50 lands in your normal Vynaris balance at each renewal. Unused credit rolls over, doesn't expire while the account stays open, and remains available after you cancel.

**There are no usage overages.** Requests simply stop when your available balance hits zero. If you're running agents overnight, that's a spending cap by construction, not a feature you configure.

**Hosted uncensored access is tied to the plan, not the balance.** The $50 and $150 plans include it; the $20 plan and one-off top-ups don't, even if your top-up balance is large. If uncensored models are why you're here, plan level is the gate.

## What routed requests actually cost

The monthly plans buy you access; usage is billed separately, and the router's pricing is unusually explicit:

- **Model cost** — the original provider list price for whatever model actually serves your request.
- **Vynaris fee** — 3% on your first $500 of monthly usage, then 1% for the rest of that month.
- **Fast lane** — a single $500 top-up activates the 1% rate immediately for that calendar month.

Every response carries headers and an exportable ledger showing the model that served it, the provider cost, the Vynaris fee, and the final charge, so you can audit the arithmetic against the provider's own list price rather than trusting a blended "savings" claim.

One honest caveat: the fee sits on top of the model price. If routing rarely picks a cheaper model for your workload, you'll end up paying slightly more than calling the provider directly. The economics only work when the router actually moves a meaningful share of your traffic to smaller models — which is exactly what the receipts let you check on your own traffic.

## Top-ups

Prepaid credit starts at $20, in $20/$50/$100/$250/$500 amounts. Credit does not expire. Top-ups are paid by card or stablecoins — Monero is not available for one-off top-ups or the $20 S plan, only for the $50 and $150 monthly plans.

The practical use for top-ups: smoothing out months where you outspend your plan credit, or unlocking the 1% fee tier in a heavy month without upgrading plans.

## The hosted uncensored models

These four models are hosted by Vynaris itself — not proxied to a third party — which is why the company can state a retention policy for them: no prompt or output retention. All run 128K context behind the same OpenAI-compatible API, billed from the same prepaid balance.

| Model | Input / 1M tokens | Output / 1M tokens | Context |
| --- | --- | --- | --- |
| Qwen3.6-35B-A3B-uncensored | $1.00 | $5.00 | 128K |
| Qwen3.8-27B-uncensored | $1.00 | $7.00 | 128K |
| DeepSeek-V4-Flash-uncensored | $2.00 | $11.00 | 128K |
| GLM-5.3-uncensored | $5.00 | $20.00 | 128K |

Vynaris describes these rates as "premium rates for guaranteed anonymity and data security," and that's accurate in both directions — they cost more per token than the cheapest uncensored APIs on the market. AI/ML API, for instance, lists GLM 5.3 Flash Uncensored at $0.11/$0.45 per million tokens. If lowest cost is your only criterion and card payment is fine, that route is cheaper. Vynaris's trade is different: XMR payment straight to its own wallet, first-party hosting with a stated no-retention policy, and the same receipts and refunds as its routed models.

Access is limited to lawful, authorized work — security testing, red teaming, research and evaluation. Exploitative and non-consensual content is explicitly prohibited.

## Paying with Monero

Monero works on the $50 (L) and $150 (XL) plans at +20%, paid from the Billing page directly to Vynaris's own wallet with no payment processor in between, credited after two network confirmations. Per the API documentation, an XMR payment buys one month of credit with no automatic renewal — you'd pay again manually for the next month.

Two asymmetries worth knowing before you pay in XMR:

- **Refunds differ by payment method.** Card-paid balances can be refunded minus payment-processing fees. Monero-purchased credit is final and non-refundable. Failed requests, however, are covered by reliability refunds on both card and XMR accounts.
- **Payment privacy is not usage anonymity.** Monero hides who paid; it does not hide what you send. Your prompts still reach whoever runs the model, and your IP is visible unless you route around it. The no-retention policy on the hosted tier addresses the first part; nothing addresses the network layer unless you handle it yourself.

## Who the pricing works for — and who it doesn't

**Good fit:** developers running agents or automations where a lot of the work (tool calls, extraction, classification) doesn't need a frontier model, and who want per-request proof of what each call cost and what the direct-price baseline would have been. The prepaid structure also suits anyone who wants a hard spend cap without overage risk.

**Think twice if:**

- You need an established vendor with a track record and compliance paperwork. Vynaris is in early beta, and the self-serve service has no uptime SLA.
- You always need one specific frontier model and won't tolerate substitutions. Routing only pays off if you accept that the model serving a request may be smaller than the one you asked for.
- You can't send traffic through a third-party gateway at all. There is a self-hosted enterprise option for larger deployments, but the standard plans route through Vynaris's infrastructure.
- Your requests are Anthropic-shaped natively. The native /v1/messages wire format isn't implemented yet; the documented path is the OpenAI-compatible /v1/chat/completions endpoint with a base-URL swap (the Anthropic Python SDK works via base_url override).
- You want a free tier to trial it. There's no free signup credit — the cheapest entry is the $20 S plan or a $20 top-up.

## Three worked cost checks you can run yourself

**Router economics.** Take a workload that's mostly small-model work: if the router serves 80% of requests on a model at a tenth of frontier list price, the 3% fee is noise. If it serves 95% of requests on the frontier model you named, you've paid 3% extra to be routed to yourself. The response headers make this check a CSV export away.

**Hosted model math.** A common reference workload — 1,000 requests of 2,000 input and 500 output tokens (2M input, 0.5M output) — costs $4.50 on Qwen3.6-35B-A3B-uncensored ($1.00 input × 2 + $5.00 output × 0.5) and $20.00 on GLM-5.3-uncensored. Check any rate against the token table above with the same formula.

**XMR cost.** The +20% means an L plan costs $60 in Monero for $50 of credit. That's the premium for no card, no name, no billing address — decide whether that's worth it for your threat model, not on principle.

## Where to buy

All three plans and the top-up flow are on the same official page: [👉 Compare Vynaris plans and get an API key](https://vynaris.com/?via=i7m8f9h4). Checkout is handled by a merchant-of-record partner, with cards, wallets, bank methods, and stablecoins shown based on your region; Monero goes directly to Vynaris's wallet from the Billing page on the L and XL plans.

One last note on expectations: every figure in this article comes from Vynaris's own pricing page and API documentation, and the receipts system exists precisely so you don't have to take the vendor's word on costs — verify the fee and the served model on your first handful of requests, and you'll know within minutes whether this pricing structure fits your workload.
