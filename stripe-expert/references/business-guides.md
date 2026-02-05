# Stripe Business-Type Guide

> Identify the right Stripe products for your business model. Each section gives you a prioritized product stack, a phased implementation roadmap, and the gotchas that trip people up.

---

## Table of Contents

1. [SaaS (Software as a Service)](#1-saas-software-as-a-service)
2. [E-Commerce (Online Store)](#2-e-commerce-online-store)
3. [Marketplace / Platform](#3-marketplace--platform)
4. [On-Demand / Gig Economy](#4-on-demand--gig-economy)
5. [Fintech / BaaS (Banking as a Service)](#5-fintech--baas-banking-as-a-service)
6. [Creator Economy](#6-creator-economy)
7. [B2B / Enterprise](#7-b2b--enterprise)
8. [Non-Profit / Donations](#8-non-profit--donations)
9. [Mobile App](#9-mobile-app)
10. [Physical Retail / Omnichannel](#10-physical-retail--omnichannel)
11. [Crypto / Web3](#11-crypto--web3)
12. [Usage-Based / API Company](#12-usage-based--api-company)

---

## 1. SaaS (Software as a Service)

### Description

Software sold on a subscription basis -- monthly or annual plans, often with tiered pricing, per-seat models, or hybrid usage-based components. The subscription lifecycle (trials, upgrades, downgrades, cancellations, dunning) is the central billing challenge.

### Example Companies

Slack, Notion, Figma, Datadog, Linear, Vercel, HubSpot, Zoom, 1Password

### Stripe Product Stack

| Layer | Product | Purpose |
|-------|---------|---------|
| Accept Payments | **Payments** | Process cards, wallets, bank debits |
| Manage Subscriptions | **Billing** | Subscription plans, trials, proration, dunning |
| Checkout Experience | **Checkout** or **Elements** | Hosted or embedded payment UI |
| Self-Service | **Customer Portal** | Let customers manage plans, payment methods, invoices |
| Tax Compliance | **Tax** | Automatic sales tax / VAT calculation and collection |
| Revenue Reporting | **Revenue Recognition** | ASC 606 / IFRS 15 compliant revenue reporting |
| Fraud Prevention | **Radar** | Block fraudulent card testing and abuse |
| Analytics | **Sigma** | Custom SQL queries across all Stripe data |

### Product Priority

| Priority | Products |
|----------|----------|
| **Must Have** | Billing, Payments, Checkout or Elements, Customer Portal |
| **Should Have** | Tax, Radar, Webhooks (dunning + lifecycle) |
| **Nice to Have** | Revenue Recognition, Sigma, Payment Links (for quick signup pages) |

### Recommended Architecture

**MVP (Month 1-2)**
1. Create Products and Prices in Stripe (flat-rate monthly/annual)
2. Integrate Checkout Sessions for subscription signup
3. Handle `customer.subscription.created`, `invoice.paid`, `invoice.payment_failed` webhooks
4. Gate features based on subscription status stored in your database
5. Enable the Customer Portal for self-service plan changes

**Growth (Month 3-6)**
1. Add tiered pricing or per-seat billing
2. Implement proration for mid-cycle upgrades/downgrades
3. Enable Stripe Tax for automatic tax collection
4. Build dunning flows: `invoice.payment_failed` -> retry logic -> grace period -> cancellation
5. Add trial periods with `trial_end` or `trial_period_days`
6. Implement metered/usage-based add-ons if needed

**Scale (Month 6+)**
1. Revenue Recognition for finance team reporting
2. Sigma for custom analytics and churn analysis
3. Multiple currencies with automatic FX conversion
4. Entitlements API for feature gating (if available)
5. Custom invoicing for enterprise customers
6. Migrate to Elements for fully embedded checkout (brand control)

### Key Considerations and Gotchas

- **Proration logic is complex.** Stripe defaults to prorating on plan changes. Decide early whether you want `create_prorations`, `none`, or `always_invoice` behavior. Test upgrade and downgrade scenarios thoroughly.
- **Dunning is your churn lever.** Configure Smart Retries in Billing settings. Set up `invoice.payment_failed` webhooks to email customers and provide a Customer Portal link to update their card. A well-tuned dunning flow can recover 10-30% of failed payments.
- **Webhook reliability matters.** Always use webhook signatures for verification. Implement idempotency -- the same event can be delivered multiple times. Store `event.id` to deduplicate.
- **Customer Portal vs. custom UI.** The hosted Customer Portal gets you 80% of self-service for free. Only build custom plan-management UI if you have unusual requirements.
- **Free tiers.** Do not create a $0 Stripe subscription for free users. Just track them in your own database and only create Stripe customers when they convert to paid.
- **Annual billing discount.** Offering a discount for annual plans (e.g., 2 months free) dramatically improves cash flow and reduces churn.
- **Tax thresholds.** Stripe Tax handles nexus / threshold monitoring. Enable it early -- retroactively collecting tax you should have been charging is painful.

---

## 2. E-Commerce (Online Store)

### Description

Online stores selling physical goods, digital products, or both. Revenue comes from one-time purchases (occasionally with repeat orders or subscriptions for consumables). Key challenges are cart checkout UX, shipping, multi-currency, and fraud prevention.

### Example Companies

Allbirds, Glossier, Shopify merchants, Gumroad (digital goods), Etsy sellers (via platform), Warby Parker

### Stripe Product Stack

| Layer | Product | Purpose |
|-------|---------|---------|
| Accept Payments | **Payments** | Cards, wallets (Apple Pay, Google Pay), BNPL, bank transfers |
| Checkout Experience | **Checkout** | Hosted, optimized conversion page with shipping + tax |
| Quick Sales | **Payment Links** | No-code shareable purchase links |
| Tax Compliance | **Tax** | Automatic sales tax / VAT / GST per jurisdiction |
| Fraud Prevention | **Radar** | ML-based fraud detection, custom rules |
| Dispute Management | **Radar for Fraud Teams** | Advanced rules, manual review queues |
| Recurring Revenue | **Billing** | Subscribe-and-save, replenishment models |
| Analytics | **Sigma** | Sales analytics, refund analysis |

### Product Priority

| Priority | Products |
|----------|----------|
| **Must Have** | Payments, Checkout (or Elements), Tax, Radar |
| **Should Have** | Payment Links, Apple Pay / Google Pay (via Checkout), Link (fast checkout) |
| **Nice to Have** | Billing (for subscribe-and-save), Sigma, Radar for Fraud Teams |

### Recommended Architecture

**MVP (Month 1-2)**
1. Create Products and one-time Prices in Stripe
2. Build a cart in your app, then create a Checkout Session with line items
3. Enable Stripe Tax in the Checkout Session for automatic tax calculation
4. Handle `checkout.session.completed` webhook to fulfill orders
5. Set up Radar with default rules

**Growth (Month 3-6)**
1. Add shipping rate calculation (Stripe Checkout supports shipping options natively)
2. Enable multi-currency pricing (price per currency or automatic conversion)
3. Implement Payment Links for social media, email campaigns, and QR codes
4. Add Apple Pay, Google Pay, and Link for one-click checkout
5. Enable BNPL options (Klarna, Afterpay) based on your market
6. Customize Radar rules (e.g., block high-risk countries, velocity checks)

**Scale (Month 6+)**
1. Migrate to Elements for fully custom checkout (embedded in your site)
2. Add subscribe-and-save with Billing for repeat-purchase products
3. Advanced Radar rules and manual review for high-value orders
4. Sigma for sales analytics, refund rates, geographic performance
5. Multi-store or multi-brand via separate Stripe accounts or Products

### Key Considerations and Gotchas

- **Checkout converts better than custom forms.** Stripe Checkout is heavily optimized. Only switch to Elements if you have a strong brand/UX reason. Even then, use the Payment Element.
- **Tax jurisdiction complexity.** Physical goods + shipping = complex tax nexus rules. Enable Stripe Tax from day one. Retroactively filing taxes in states where you had nexus is expensive.
- **Shipping and fulfillment.** Stripe Checkout supports shipping address collection and shipping rate options. Integrate with your fulfillment provider via the `checkout.session.completed` webhook.
- **Disputes eat margin.** E-commerce has higher dispute rates than SaaS. Provide tracking numbers (reduces disputes significantly), send order confirmation emails, and respond to every dispute with evidence. Radar rules can block risky orders preemptively.
- **Inventory management.** Stripe does not manage inventory. You must track stock yourself and prevent overselling in your Checkout Session creation logic.
- **Refund policies.** Decide your refund flow early. Stripe refunds are straightforward (`refunds.create`), but partial refunds, exchanges, and store credit require your own logic.
- **Payment method mix.** Different markets prefer different methods. In Europe, enable SEPA and iDEAL. In APAC, consider Alipay. In LATAM, consider OXXO or boleto. Stripe Checkout auto-surfaces relevant methods by geography.

---

## 3. Marketplace / Platform

### Description

Two-sided or multi-sided platforms that connect buyers with sellers (or service providers). The platform facilitates transactions, takes a fee, and handles payouts to sellers. Onboarding sellers, managing charge flows, and compliance (KYC) are the main challenges.

### Example Companies

Uber, Airbnb, DoorDash, Etsy, Fiverr, Thumbtack, Instacart, StockX

### Stripe Product Stack

| Layer | Product | Purpose |
|-------|---------|---------|
| Seller Onboarding | **Connect** (Standard, Express, or Custom) | KYC, identity verification, account creation |
| Accept Payments | **Payments** (via Connect) | Charge buyers on behalf of sellers |
| Platform Fees | **Connect** (application fees) | Take a cut of each transaction |
| Seller Payouts | **Connect** (payouts) | Automatic or manual payouts to seller bank accounts |
| Instant Payouts | **Instant Payouts** (Connect) | Same-day payouts for sellers (premium feature) |
| Tax Compliance | **Tax** | Buyer-side tax; 1099 reporting for US sellers |
| Fraud Prevention | **Radar** | Block fraudulent buyers |
| Identity | **Identity** | Additional seller verification beyond Connect KYC |

### Product Priority

| Priority | Products |
|----------|----------|
| **Must Have** | Connect (with appropriate account type), Payments, Payouts |
| **Should Have** | Tax, Radar, Identity (for high-risk verticals) |
| **Nice to Have** | Sigma, Instant Payouts, Payment Links (for seller-generated links) |

### Recommended Architecture

**MVP (Month 1-2)**
1. Choose your Connect account type:
   - **Standard**: Sellers have full Stripe dashboards. Simplest to build but least control.
   - **Express**: Stripe-hosted onboarding, you control the experience. Best for most marketplaces.
   - **Custom**: Full control over everything. Only if you have strong compliance/UX needs.
2. Build seller onboarding flow using Connect Account Links
3. Implement your first charge flow:
   - **Direct charges**: Money goes to seller, you take an application fee. Best for standard accounts.
   - **Destination charges**: Money goes to your platform, you transfer to seller. Best for Express.
   - **Separate charges and transfers**: Full control. Best for complex splits.
4. Handle `account.updated` webhook to track seller verification status
5. Set up automatic payouts (Stripe default) or manual payout schedules

**Growth (Month 3-6)**
1. Implement `payment_intent.succeeded` and `transfer.created` webhooks for reconciliation
2. Add multi-party payment splits (e.g., marketplace fee + seller + delivery driver)
3. Enable Tax for buyer-side sales tax collection
4. Implement 1099 reporting for US sellers ($600+ threshold via Connect)
5. Add refund flows (who pays -- platform, seller, or split?)
6. Build seller dashboards using Connect embedded components or your own UI via the API

**Scale (Month 6+)**
1. Offer Instant Payouts as a premium feature for sellers
2. Cross-border payments with automatic currency conversion
3. Advanced fraud rules for buyer-side abuse (chargebacks, returns abuse)
4. Custom payout schedules per seller tier
5. Identity verification for high-risk sellers or regulated verticals
6. Sigma for platform-wide analytics (GMV, take rate, seller performance)

### Key Considerations and Gotchas

- **Account type choice is hard to reverse.** Standard vs. Express vs. Custom is a foundational decision. Express is the right choice for 80% of marketplaces. Custom only makes sense if you have a compliance team.
- **Charge flow determines money movement.** Direct charges, destination charges, and separate charges + transfers each have different implications for disputes, refunds, and reporting. Understand the tradeoffs before building.
- **Onboarding drop-off is real.** Seller KYC requires personal information and bank details. Minimize friction by using Connect Account Links (hosted onboarding) and only requesting what is strictly required at each stage. Allow sellers to start using the platform before full verification when possible.
- **Disputes are your problem.** On destination charges, the platform is the merchant of record and handles disputes. On direct charges, the connected account is responsible. Choose your charge flow accordingly.
- **Negative balances cascade.** If a seller has a negative balance (from refunds or disputes) and leaves the platform, you (the platform) may be liable. Implement reserve requirements or delayed payouts for new sellers.
- **1099 / tax reporting.** In the US, platforms must issue 1099s to sellers earning $600+. Stripe Connect handles this, but you must collect the right information (SSN/EIN) during onboarding.
- **Application fees vs. transfers.** Application fees are the cleaner way to take your platform cut -- they are visible in the Dashboard, reportable, and refund-aware. Avoid manually calculating and transferring fees.

---

## 4. On-Demand / Gig Economy

### Description

Platforms that match customers with workers for immediate or near-immediate service delivery -- rides, deliveries, home services, freelance tasks. Pricing is often dynamic or variable, determined after service completion. Fast payouts to workers are critical for retention.

### Example Companies

Uber, Lyft, DoorDash, Instacart, TaskRabbit, Handy, Postmates, Shipt

### Stripe Product Stack

| Layer | Product | Purpose |
|-------|---------|---------|
| Worker Onboarding | **Connect** (Express or Custom) | Worker identity verification, bank account setup |
| Accept Payments | **Payments** (via Connect) | Charge customers with holds and captures |
| Split Payments | **Connect** (transfers) | Split between platform, worker, tips |
| Worker Payouts | **Instant Payouts** | Same-day or real-time payouts to worker bank/debit card |
| Card Issuance | **Issuing** | Branded debit cards for workers (expense cards, earnings access) |
| Fraud Prevention | **Radar** | Prevent payment fraud from customers |
| Tax Compliance | **Tax** + **Connect** | Sales tax + 1099 for US workers |

### Product Priority

| Priority | Products |
|----------|----------|
| **Must Have** | Connect (Express), Payments, Instant Payouts |
| **Should Have** | Tax, Radar, Issuing (for worker cards) |
| **Nice to Have** | Sigma, Identity (additional worker screening), Treasury (worker wallets) |

### Recommended Architecture

**MVP (Month 1-2)**
1. Set up Connect with Express accounts for workers
2. Implement authorization holds: create a PaymentIntent with `capture_method: manual` when a job is requested
3. Capture the final amount (which may differ from the hold) when the job is completed
4. Set up destination charges or separate charges + transfers to split between platform and worker
5. Enable standard payouts (T+2) for workers

**Growth (Month 3-6)**
1. Enable Instant Payouts to worker debit cards (huge retention driver)
2. Implement tipping: add tip amount post-capture via a separate charge or metadata
3. Build dynamic pricing logic in your app, sending the calculated price to Stripe
4. Implement surge/variable pricing with authorization hold adjustments
5. Handle multi-party splits (platform + worker + taxes + tips)
6. Add cancellation fee logic (capture a partial amount or a separate charge)

**Scale (Month 6+)**
1. Issuing: provide workers with Stripe-issued debit cards for instant earnings access
2. Treasury: create worker wallets for storing earnings before payout
3. Advanced fraud: velocity checks on rider/customer accounts, device fingerprinting
4. Cross-border expansion with multi-currency Connect
5. Sigma for operational analytics (average job value, payout frequency, fraud rates)
6. Custom payout schedules (daily, weekly) per worker preference

### Key Considerations and Gotchas

- **Authorization holds have a 7-day window.** You must capture (or void) within 7 days for card payments. For rides/deliveries, capture promptly after completion. Expired holds cannot be captured.
- **Instant Payouts cost more but drive retention.** Workers on gig platforms expect fast access to earnings. The fee for instant payouts (typically 1% with a minimum and cap) is often passed to the worker or subsidized by the platform as a retention tool.
- **Variable pricing and post-hold adjustments.** You can capture less than the authorized amount, but you cannot capture more (on most card networks). If the final price exceeds the hold (e.g., longer ride, extra items), you need a strategy: overestimate the hold, create an additional charge, or absorb the difference.
- **Tipping is complex.** Tips added after the initial charge require either: (a) a separate charge, (b) adjusting the capture amount (if not yet captured), or (c) a transfer to the worker funded by a platform charge. Decide your tipping architecture early.
- **Worker classification.** Stripe Connect treats connected accounts as separate entities (1099 contractors). If your workers are W-2 employees, Connect is not the right tool for paying them -- use payroll software instead.
- **Negative balance exposure.** If a customer disputes a charge after the worker has been paid out (especially with instant payouts), the platform bears the loss. Mitigate with delayed payouts for new workers and fraud scoring on the customer side.
- **Card network rules for holds.** Different card networks have different rules for authorization holds in different merchant categories. Restaurants and hotels have special over-capture allowances; ride-sharing does not.

---

## 5. Fintech / BaaS (Banking as a Service)

### Description

Companies embedding financial services into their product -- bank accounts, debit cards, lending, money movement. These are heavily regulated products that require careful compliance planning. Stripe provides the infrastructure so you do not need banking licenses directly.

### Example Companies

Mercury, Brex, Ramp, Found, Relay, Arc, Novo (neobanks); Shopify Balance, DoorDash DasherDirect (embedded finance)

### Stripe Product Stack

| Layer | Product | Purpose |
|-------|---------|---------|
| Bank Accounts | **Treasury** | FDIC-insured accounts, money movement (ACH, wires) |
| Card Programs | **Issuing** | Create and manage physical/virtual debit or prepaid cards |
| User Onboarding | **Connect** (Custom) | KYC/KYB verification, regulatory compliance |
| Identity Verification | **Identity** | Document verification, selfie matching, SSN validation |
| Accept Payments | **Payments** | Inbound payments to fund accounts |
| Fraud Prevention | **Radar** | Transaction monitoring |
| Compliance | **Financial Connections** | Verify external bank accounts, retrieve balances |

### Product Priority

| Priority | Products |
|----------|----------|
| **Must Have** | Treasury, Issuing, Connect (Custom), Identity |
| **Should Have** | Financial Connections, Radar, Payments |
| **Nice to Have** | Sigma, Billing (for platform fees), Webhooks (all the webhooks) |

### Recommended Architecture

**MVP (Month 1-3)**
1. Apply for Treasury and Issuing access (requires Stripe review and approval)
2. Implement Connect Custom accounts for user onboarding with full KYC/KYB
3. Integrate Identity for document verification during onboarding
4. Create Treasury financial accounts linked to Connect accounts
5. Issue virtual cards (Issuing) linked to Treasury accounts
6. Implement basic money movement: inbound ACH to fund accounts, outbound ACH/wire

**Growth (Month 3-9)**
1. Issue physical cards with custom branding
2. Implement spending controls (per-transaction limits, merchant category restrictions, velocity limits)
3. Add Financial Connections for external bank account linking and balance verification
4. Build transaction monitoring and suspicious activity detection
5. Implement account statements and transaction history
6. Add inbound payment methods (check deposit simulation, push-to-card)

**Scale (Month 9+)**
1. Multi-currency Treasury accounts
2. Advanced card programs (virtual cards for specific use cases, employee expense cards)
3. Lending/credit features (requires additional compliance and potentially a lending partner)
4. Real-time transaction notifications via webhooks + push notifications
5. Custom authorization logic via Issuing real-time authorization webhooks
6. Regulatory reporting automation (BSA/AML, SAR filing integration)

### Key Considerations and Gotchas

- **Access is not instant.** Treasury and Issuing require an application and review by Stripe. This can take weeks. Start the application process early in your planning.
- **Compliance is your responsibility.** Even though Stripe provides the infrastructure, you are responsible for your compliance program: BSA/AML policies, suspicious activity monitoring, customer due diligence, and regulatory reporting. Budget for a compliance officer or consultant.
- **FDIC insurance has limits.** Treasury accounts are FDIC-insured up to $250K per depositor through Stripe's partner banks (pooled across multiple banks for higher coverage). Understand and communicate the limits to your users.
- **Real-time authorization is powerful but demanding.** Issuing lets you approve/decline card transactions in real-time via webhooks. Your endpoint must respond within 2 seconds. Build for extreme reliability (redundancy, low latency, graceful degradation to approve).
- **KYC friction kills conversion.** Fintech onboarding requires collecting sensitive information (SSN, government ID, proof of address). Use progressive KYC: collect the minimum to open an account, then request more as the user increases usage.
- **Money transmission laws vary by state.** Depending on your model, you may need money transmission licenses. Stripe Treasury operates under Stripe's licenses in many cases, but consult legal counsel for your specific model.
- **Custom accounts are the only option.** For fintech use cases, you must use Connect Custom accounts -- Standard and Express do not provide enough control over the user experience and compliance flow.

---

## 6. Creator Economy

### Description

Platforms enabling content creators to monetize through subscriptions, tips, pay-per-view, digital product sales, and fan engagement. Low-friction onboarding for creators and flexible monetization options are critical. Creators expect simple payout experiences.

### Example Companies

Patreon, Substack, Buy Me a Coffee, Gumroad, Ko-fi, Teachable, Podia, Ghost (memberships)

### Stripe Product Stack

| Layer | Product | Purpose |
|-------|---------|---------|
| Creator Onboarding | **Connect** (Express) | Simple creator signup with Stripe-hosted onboarding |
| Subscriptions | **Billing** (via Connect) | Fan memberships, subscription tiers |
| One-Time Payments | **Checkout** | Digital product sales, pay-what-you-want |
| Quick Monetization | **Payment Links** | No-code links creators can share anywhere |
| Creator Payouts | **Connect** (payouts) | Automatic payouts to creator bank accounts |
| Fraud Prevention | **Radar** | Prevent card testing and stolen card abuse |
| Tax Compliance | **Tax** | Handle sales tax on digital goods |

### Product Priority

| Priority | Products |
|----------|----------|
| **Must Have** | Connect (Express), Billing or Checkout, Payment Links |
| **Should Have** | Tax, Radar, Customer Portal (for subscriber management) |
| **Nice to Have** | Instant Payouts, Sigma, Invoicing (for brand deals) |

### Recommended Architecture

**MVP (Month 1-2)**
1. Set up Connect with Express accounts for creators (minimal onboarding friction)
2. Create Checkout Sessions for one-time purchases (digital products, tips)
3. Generate Payment Links for creators to share on social media, YouTube, etc.
4. Implement destination charges with application fees for platform revenue
5. Enable automatic weekly payouts to creators

**Growth (Month 3-6)**
1. Add subscription tiers using Billing (free, basic, premium fan memberships)
2. Implement Customer Portal so fans can manage their subscriptions
3. Build pay-what-you-want pricing using Checkout with custom amounts
4. Enable Tax for digital goods (required in EU, expanding globally)
5. Add multiple pricing tiers per creator with different benefits
6. Implement trial periods for subscription tiers

**Scale (Month 6+)**
1. Offer Instant Payouts as a creator perk
2. Build creator analytics dashboard (subscriber count, revenue, churn)
3. Implement multi-currency support for global creators and fans
4. Add gifted memberships / subscriptions
5. Sigma for platform-level analytics
6. Custom payout schedules (daily for top creators, weekly for others)

### Key Considerations and Gotchas

- **Express Connect is the right choice.** Creators are not businesses with compliance teams. Express onboarding gets them verified and earning in minutes. Do not use Custom unless you absolutely must control the onboarding UI.
- **Payment Links are underrated.** Creators live on social media. A Payment Link they can drop in a YouTube description, Instagram bio, or Twitter post is extremely high-converting. Generate them via API for each creator automatically.
- **Fan churn is high.** Creator economy subscriptions have higher churn than SaaS. Implement robust dunning (Smart Retries, failed payment emails with update-card links). Consider grace periods before cutting off content access.
- **Pay-what-you-want is powerful.** Checkout supports custom amounts with minimums. This works well for tips, donations, and "name your price" digital products. Set a sensible minimum to cover transaction fees.
- **Content access gating.** Stripe does not manage content access. You must build the logic: check subscription status via webhooks or API before serving premium content. Cache subscription status to avoid API latency on every page load.
- **Platform fee transparency.** Creators care deeply about take rates. Be transparent about your application fee percentage. Consider tiered pricing (lower take rate for higher-earning creators).
- **Tax on digital goods.** Many jurisdictions (EU VAT, US state sales tax) require tax on digital goods. Enable Stripe Tax early -- creators will not handle tax compliance themselves.

---

## 7. B2B / Enterprise

### Description

Businesses selling to other businesses, typically with large deal sizes, long sales cycles, net payment terms (Net 30/60/90), and diverse payment methods (ACH, wire transfers, checks). Invoicing and accounts receivable automation are central.

### Example Companies

Salesforce, Snowflake, AWS (enterprise contracts), DocuSign, CrowdStrike, Atlassian (enterprise tier)

### Stripe Product Stack

| Layer | Product | Purpose |
|-------|---------|---------|
| Invoicing | **Invoicing** | Professional invoices with net terms, auto-reminders |
| Accept Payments | **Payments** (ACH, wire, card) | Multi-method payment acceptance |
| Subscriptions | **Billing** | Annual contracts, auto-renewal, usage + committed spend |
| Tax Compliance | **Tax** | B2B sales tax (exempt? taxable? depends on jurisdiction) |
| Revenue Reporting | **Revenue Recognition** | Multi-year contract revenue scheduling |
| Analytics | **Sigma** | AR aging, payment trends, customer health |
| Fraud Prevention | **Radar** | Primarily for card payments on smaller deals |

### Product Priority

| Priority | Products |
|----------|----------|
| **Must Have** | Invoicing, Payments (ACH + wire), Billing (for contracts) |
| **Should Have** | Tax, Revenue Recognition, Sigma |
| **Nice to Have** | Radar, Payment Links (for quick invoice payment), Customer Portal |

### Recommended Architecture

**MVP (Month 1-2)**
1. Create Invoices via the Stripe API with net terms (Net 30, Net 60)
2. Enable ACH Direct Debit and wire transfer as payment methods on invoices
3. Set up automatic payment reminders (Stripe Invoicing has built-in reminder emails)
4. Handle `invoice.paid` webhook to activate/provision service
5. Implement basic Billing for straightforward annual subscriptions

**Growth (Month 3-6)**
1. Add tax-exempt handling (collect customer tax IDs, validate exemption certificates)
2. Implement Revenue Recognition for multi-year contracts
3. Build usage-based billing components alongside committed-spend contracts
4. Create custom invoice templates with your branding
5. Implement credit notes for partial adjustments
6. Add auto-collection: automatically charge the payment method on file when invoice is due

**Scale (Month 6+)**
1. Sigma for AR aging reports, DSO calculation, payment pattern analysis
2. Multi-currency invoicing for international customers
3. Custom net terms per customer (negotiate payment terms per deal)
4. Integrate with your CRM (Salesforce, HubSpot) for quote-to-cash flow
5. Implement consolidated invoicing (multiple subscriptions on one invoice)
6. Wire transfer reconciliation automation

### Key Considerations and Gotchas

- **ACH is slow but cheap.** ACH payments take 3-5 business days to settle and can be returned for up to 60 days (unlike card chargebacks at 120 days). The cost savings over card processing (often 0.8% capped vs. 2.9% + 30 cents) are significant for large B2B invoices.
- **Wire transfers require manual reconciliation.** Stripe can generate unique virtual bank account numbers per invoice, but wire reconciliation is still more manual than card or ACH. Plan for this operationally.
- **Net terms create cash flow risk.** Offering Net 30/60/90 means you deliver service before getting paid. Monitor AR aging closely. Consider offering early payment discounts (e.g., 2/10 Net 30) to incentivize faster payment.
- **Tax exemption is common in B2B.** Many B2B transactions are tax-exempt (resale, government entity, non-profit). Collect tax exemption certificates and store the customer's tax ID on their Stripe Customer object.
- **Revenue Recognition is not optional at scale.** If you have multi-year contracts, prepaid annual deals, or usage-based components, ASC 606 compliance requires proper revenue scheduling. Stripe Revenue Recognition automates this.
- **Enterprise customers want custom terms.** Large customers will negotiate everything: payment terms, pricing, SLAs, invoice format. Build flexibility into your billing system from the start.
- **Purchase orders.** Enterprise procurement often requires PO numbers on invoices. Stripe Invoicing supports custom fields -- use the `custom_fields` parameter to include PO numbers.

---

## 8. Non-Profit / Donations

### Description

Organizations accepting one-time and recurring donations, fundraising campaigns, and membership dues. Tax receipts, donor management, and low transaction costs are key priorities. Simplicity is paramount -- donors should be able to give in as few clicks as possible.

### Example Companies

Wikipedia, Red Cross, local churches, university alumni funds, GoFundMe (platform), charity: water

### Stripe Product Stack

| Layer | Product | Purpose |
|-------|---------|---------|
| Accept Donations | **Checkout** | Hosted donation page with custom amounts |
| Quick Donations | **Payment Links** | Shareable links for fundraising campaigns |
| Recurring Giving | **Billing** | Monthly/annual recurring donations |
| Donor Self-Service | **Customer Portal** | Donors manage recurring gifts, update payment methods |
| Tax/Receipts | **Payments** (metadata + receipts) | Generate tax-deductible receipts |
| Fraud Prevention | **Radar** | Block card testing (non-profits are common targets) |

### Product Priority

| Priority | Products |
|----------|----------|
| **Must Have** | Checkout (or Payment Links), Payments |
| **Should Have** | Billing (recurring), Customer Portal, Radar |
| **Nice to Have** | Sigma, Invoicing (for large institutional donors) |

### Recommended Architecture

**MVP (Month 1-2)**
1. Create Payment Links for each fundraising campaign (zero code required)
2. Set up Checkout Sessions with custom donation amounts and suggested presets ($25, $50, $100, custom)
3. Handle `checkout.session.completed` to send thank-you emails with tax receipt information
4. Store donor information (name, email, amount, date) for your records

**Growth (Month 3-6)**
1. Add recurring donations with Billing (monthly, quarterly, annual)
2. Enable Customer Portal for donors to manage their recurring gifts
3. Implement donation tiers/levels with named giving circles
4. Set up Radar rules to combat card testing (non-profits are heavily targeted)
5. Build a donor management system tracking lifetime giving
6. Add employer matching gift integration (informational -- link to matching gift databases)

**Scale (Month 6+)**
1. Fundraising campaign pages with progress bars and goals (your UI, Stripe backend)
2. Peer-to-peer fundraising (supporters create their own donation pages)
3. Event-based fundraising (galas, auctions) with Checkout or Payment Links
4. Sigma for donor analytics (retention, average gift size, seasonal patterns)
5. Large donor invoicing (for institutional grants and major gifts)
6. Multi-currency support for international donors

### Key Considerations and Gotchas

- **Non-profit pricing.** Stripe offers discounted processing rates for registered 501(c)(3) non-profits in the US (and equivalent in other countries). Apply for non-profit pricing in your Stripe Dashboard.
- **Card testing is a major problem.** Non-profit donation pages are prime targets for card testers (fraudsters testing stolen card numbers with small charges). Enable Radar, set minimum donation amounts ($5+), add CAPTCHA, and implement velocity checks.
- **Tax receipts are your responsibility.** Stripe does not generate tax-deductible donation receipts. You must build this: capture donor name and address, calculate the tax-deductible amount (donation minus fair market value of any goods/services received), and send a receipt. Store everything for audit purposes.
- **Recurring donation retention.** Recurring donors are 5-10x more valuable than one-time donors. Optimize for recurring: make it the default option, offer modest monthly amounts alongside large one-time amounts, and nurture recurring donors with updates.
- **Suggested amounts boost revenue.** Pre-filling donation amounts ($25, $50, $100, $250) with a custom option significantly increases average gift size compared to a blank amount field.
- **Customer Portal reduces support.** Donors updating payment methods, changing amounts, or canceling recurring gifts can self-serve via the Customer Portal instead of emailing your staff.
- **Compliance with state solicitation laws.** Most US states require non-profits to register before soliciting donations from residents. Online donations mean you may need to register in many states. This is separate from Stripe -- consult legal counsel.

---

## 9. Mobile App

### Description

Native iOS and Android applications monetizing through in-app purchases, subscriptions, or services. The key challenge is navigating app store payment policies while using Stripe where permitted. For non-digital-goods transactions (physical goods, services, ride-sharing, food delivery), Stripe is the standard choice.

### Example Companies

Uber, DoorDash (services via mobile), Shopify (mobile commerce), Instacart, TaskRabbit, mobile SaaS with web-first billing

### Stripe Product Stack

| Layer | Product | Purpose |
|-------|---------|---------|
| Accept Payments | **Payments** (Mobile SDK) | Native iOS/Android payment sheet |
| Wallet Payments | **Apple Pay / Google Pay** | One-tap native wallet payments |
| Fast Checkout | **Link** | Save and reuse payment details across Stripe merchants |
| Subscriptions | **Billing** | Manage subscriptions server-side |
| Fraud Prevention | **Radar** | Mobile-specific fraud patterns |
| Revenue Reporting | **Revenue Recognition** | Subscription revenue accounting |
| Identity | **Identity** (Mobile SDK) | In-app document verification |

### Product Priority

| Priority | Products |
|----------|----------|
| **Must Have** | Payments (Mobile SDK), Apple Pay, Google Pay |
| **Should Have** | Billing, Radar, Link |
| **Nice to Have** | Revenue Recognition, Identity, Sigma |

### Recommended Architecture

**MVP (Month 1-2)**
1. Install the Stripe iOS SDK (`stripe-ios`) and/or Android SDK (`stripe-android`)
2. Create PaymentIntents server-side, pass the client secret to the mobile app
3. Use the Mobile Payment Sheet (pre-built UI) for card entry + Apple Pay + Google Pay
4. Handle payment confirmation client-side and `payment_intent.succeeded` webhook server-side
5. For subscriptions: create subscriptions server-side, use the Payment Sheet to collect the first payment

**Growth (Month 3-6)**
1. Enable Link for returning customer fast checkout
2. Implement subscription management (upgrade/downgrade) via your API
3. Add biometric authentication before payment confirmation
4. Build push notification flows for failed payments (dunning)
5. Implement Radar for mobile-specific fraud rules
6. Add saved payment methods (list customer's cards for one-tap reuse)

**Scale (Month 6+)**
1. Revenue Recognition for subscription accounting
2. Custom payment flows with individual Elements (CardField, etc.) instead of Payment Sheet
3. Multi-currency support for international users
4. A/B test payment flows for conversion optimization
5. Identity SDK for in-app verification (fintech, age-gated, regulated use cases)
6. Offline payment support (queue transactions when connectivity is poor)

### Key Considerations and Gotchas

- **App store policies.** Apple and Google require in-app purchases (IAP) for digital content consumed within the app and take a 15-30% commission. You CANNOT use Stripe for digital subscriptions or virtual goods sold in iOS/Android apps in most cases. Stripe is for physical goods, services, and out-of-app consumption. Recent regulatory changes (especially in the EU) are shifting this -- stay current on the rules.
- **Payment Sheet is the fastest path.** The Stripe Mobile Payment Sheet handles card entry, Apple Pay, Google Pay, Link, and saved payment methods in a single pre-built UI. Use it unless you have a strong reason to build custom.
- **Server-side is the source of truth.** Always create PaymentIntents and Subscriptions on your server. The mobile app should never be trusted as the source of truth for pricing, plan selection, or payment status. Verify via webhooks.
- **Apple Pay requires merchant setup.** You need an Apple Developer account, a Merchant ID, and a payment processing certificate. Configure this in the Stripe Dashboard under Apple Pay settings.
- **Deep linking for 3D Secure.** Some payments require 3D Secure authentication (SCA in Europe). The mobile SDKs handle this via in-app browser or redirect. Ensure your app handles the return URL correctly.
- **Test on real devices.** Apple Pay and Google Pay only work on real devices with real wallet credentials (test mode cards are fine). Emulators/simulators have limited payment testing support.
- **React Native / Flutter.** Stripe has official SDKs for React Native (`@stripe/stripe-react-native`) and Flutter (`flutter_stripe`). These wrap the native SDKs and provide the same Payment Sheet experience.

---

## 10. Physical Retail / Omnichannel

### Description

Businesses with physical retail locations that also sell online. The challenge is unifying in-person and online payments into a single system for reporting, customer profiles, and inventory. Stripe Terminal provides the in-person hardware; Stripe Payments handles online.

### Example Companies

Warby Parker, Allbirds, Bonobos, Apple (retail + online), local retail shops going omnichannel

### Stripe Product Stack

| Layer | Product | Purpose |
|-------|---------|---------|
| In-Person Payments | **Terminal** | Card readers for physical retail |
| Online Payments | **Payments** | Cards, wallets, BNPL for web/mobile |
| Checkout (Online) | **Checkout** | Hosted online checkout |
| Unified Customers | **Customers** (API) | Single customer profile across channels |
| Fraud Prevention | **Radar** | Online fraud detection (in-person is chip-verified) |
| Tax Compliance | **Tax** | Tax calculation for both channels |
| Analytics | **Sigma** | Cross-channel reporting |

### Product Priority

| Priority | Products |
|----------|----------|
| **Must Have** | Terminal, Payments, Checkout (or Elements) |
| **Should Have** | Tax, Radar, Customers (unified profiles) |
| **Nice to Have** | Sigma, Payment Links (for clienteling), Connect (for multi-location) |

### Recommended Architecture

**MVP (Month 1-2)**
1. Order Stripe Terminal readers (BBPOS WisePOS E for countertop, Stripe Reader M2 for mobile)
2. Set up a Terminal Location in the Stripe Dashboard
3. Implement a server-driven integration: create PaymentIntents server-side, collect payment via Terminal SDK
4. Set up online Checkout Sessions for web orders
5. Use the same Stripe account for both channels (unified reporting from day one)

**Growth (Month 3-6)**
1. Unify customer profiles: link in-store and online customers by email or phone
2. Enable Tax for both channels (in-store tax based on store location, online tax based on shipping address)
3. Implement saved payment methods: save a customer's card in-store for online use and vice versa
4. Add Radar for online transactions (in-person EMV chip transactions have inherently low fraud)
5. Build cross-channel order history (customer can see all purchases regardless of channel)
6. Implement buy-online-pickup-in-store (BOPIS) flow

**Scale (Month 6+)**
1. Multi-location with Terminal Locations and per-location reporting
2. Connect for franchise or multi-store models (each store as a connected account)
3. Sigma for cross-channel analytics (in-store vs. online revenue, customer LTV by channel)
4. Payment Links for clienteling (sales associates send personalized payment links)
5. Tap to Pay on iPhone (use the iPhone as a card reader, no hardware needed)
6. Customer display and receipt customization via Terminal SDK

### Key Considerations and Gotchas

- **Terminal has two integration modes.** Internet (server-driven) and Bluetooth (mobile SDK). Server-driven is more reliable for fixed countertop setups. Bluetooth is for mobile or pop-up retail. Choose based on your physical setup.
- **Offline mode is limited.** Stripe Terminal requires internet connectivity. If your store loses internet, you cannot process payments (unlike some legacy POS systems with store-and-forward). Plan for connectivity redundancy.
- **Hardware lead time.** Order Terminal readers early. Shipping can take 1-2 weeks. Keep spares on hand for replacements.
- **Unified reporting is the killer feature.** Using the same Stripe account for Terminal and online payments gives you a single Dashboard, single set of financial reports, and unified customer data. This is a major advantage over separate POS + online payment providers.
- **EMV liability shift.** In-person chip/NFC payments have a liability shift -- the card issuer (not you) is liable for fraud. This means in-person fraud rates are near zero. Focus your fraud prevention budget on the online channel.
- **Receipts are your responsibility.** Stripe Terminal does not print receipts. You need to handle receipt printing (paper or digital) yourself. Collect customer email for digital receipts to build your customer database.
- **Tipping.** Terminal supports on-reader tipping. Configure tip options (percentage or fixed amounts) in your PaymentIntent creation. This is important for restaurants and service businesses.

---

## 11. Crypto / Web3

### Description

Companies at the intersection of traditional finance and cryptocurrency -- fiat-to-crypto onramps, NFT marketplaces, crypto exchanges, and Web3 applications that need fiat payment rails. Stripe provides fiat infrastructure while you handle the crypto side.

### Example Companies

Coinbase (onramp), OpenSea (NFT marketplace), Moonpay, Ramp Network, Magic Eden, crypto exchanges

### Stripe Product Stack

| Layer | Product | Purpose |
|-------|---------|---------|
| Fiat to Crypto | **Crypto Onramp** | Embedded widget for buying crypto with fiat |
| Accept Fiat | **Payments** | Card/bank payments for crypto purchases |
| User Onboarding | **Connect** | KYC for users transacting in crypto |
| Identity Verification | **Identity** | Document + selfie verification for compliance |
| Payouts | **Payouts** (Connect) | Fiat payouts to users cashing out |
| Fraud Prevention | **Radar** | Block stolen card purchases of crypto |

### Product Priority

| Priority | Products |
|----------|----------|
| **Must Have** | Crypto Onramp (or Payments + custom flow), Identity |
| **Should Have** | Connect, Radar, Financial Connections |
| **Nice to Have** | Sigma, Issuing (crypto-backed debit cards) |

### Recommended Architecture

**MVP (Month 1-2)**
1. Apply for Crypto Onramp access (requires Stripe approval; not available in all regions)
2. Embed the Crypto Onramp widget in your application
3. Configure supported cryptocurrencies and destination wallet addresses
4. Implement Identity verification for users above certain thresholds
5. Handle webhooks for completed onramp transactions

**Growth (Month 3-6)**
1. Add Connect for marketplace models (NFT marketplace with multiple sellers)
2. Implement off-ramp: crypto to fiat payouts via Connect Payouts
3. Build KYC tiers: low-value transactions with minimal verification, higher limits with full KYC
4. Advanced Radar rules for crypto-specific fraud patterns (card testing, stolen card purchases)
5. Support multiple fiat currencies for international onramp
6. Implement transaction monitoring for compliance

**Scale (Month 6+)**
1. Issuing: crypto-backed debit cards (spend crypto balance via Visa/Mastercard)
2. Treasury: hold fiat balances for users (hybrid fiat/crypto wallets)
3. Advanced compliance: travel rule implementation, sanctions screening
4. Multi-chain support with wallet validation per chain
5. Institutional features: higher limits, dedicated accounts, API access
6. Reporting for regulatory compliance (transaction reports, suspicious activity)

### Key Considerations and Gotchas

- **Geographic restrictions are significant.** Crypto Onramp is not available in all US states or countries. Check Stripe's supported regions before building. Your product needs to handle geographic eligibility gracefully.
- **Compliance is paramount.** Crypto businesses face intense regulatory scrutiny. KYC, AML, sanctions screening, and transaction monitoring are not optional. Stripe Identity and Connect handle the basics, but you likely need additional compliance tooling.
- **Fraud rates are extremely high.** Crypto purchases with stolen credit cards are a massive fraud vector because crypto transactions are irreversible. Use Radar with aggressive rules, require 3D Secure for all transactions, and implement velocity limits.
- **Wallet validation matters.** Validate destination wallet addresses on-chain before processing fiat payments. Sending crypto to an invalid or wrong-chain address is irreversible.
- **Chargebacks on crypto purchases.** If a cardholder disputes a crypto purchase, you lose both the fiat (chargeback) and the crypto (already sent and irreversible). This is the highest-risk chargeback scenario in payments. Mitigate with 3D Secure, hold periods before sending crypto, and aggressive fraud screening.
- **Stablecoin payments.** Stripe is expanding stablecoin (USDC) support. This enables near-instant, low-cost B2B payments and payouts. Monitor Stripe's announcements for availability.
- **Regulatory landscape is changing rapidly.** Crypto regulations vary by jurisdiction and are evolving constantly. Build your product to be adaptable: feature flags per region, configurable limits, and modular compliance checks.

---

## 12. Usage-Based / API Company

### Description

Companies that charge based on consumption -- API calls, compute time, storage, messages sent, data processed. Revenue scales directly with customer usage. The billing challenge is accurately tracking usage, aggregating it, and invoicing at the right cadence. This model is increasingly common and often combined with a base subscription fee.

### Example Companies

Twilio, AWS, OpenAI, Snowflake, Vercel, Cloudflare (Workers), SendGrid, Datadog, PlanetScale

### Stripe Product Stack

| Layer | Product | Purpose |
|-------|---------|---------|
| Usage Tracking | **Billing** (Meters) | Report and aggregate usage events |
| Subscriptions | **Billing** | Base plans + metered components |
| Accept Payments | **Payments** | Card, ACH for paying invoices |
| Invoicing | **Billing** (auto-invoicing) | Generate and send usage-based invoices |
| Revenue Reporting | **Revenue Recognition** | Recognize usage revenue correctly |
| Analytics | **Sigma** | Usage patterns, revenue per customer |
| Self-Service | **Customer Portal** | View invoices, update payment methods |

### Product Priority

| Priority | Products |
|----------|----------|
| **Must Have** | Billing (with Meters or usage records), Payments |
| **Should Have** | Customer Portal, Tax, Revenue Recognition |
| **Nice to Have** | Sigma, Invoicing (custom), Payment Links (for quick signups) |

### Recommended Architecture

**MVP (Month 1-2)**
1. Define your usage metric (API calls, compute seconds, storage GB, messages, etc.)
2. Create a Stripe Meter for your usage metric (or use `usage_records` on a metered price)
3. Create a Price with `recurring[usage_type]: metered` and your desired aggregation (`sum`, `max`, `last_during_period`)
4. Build usage reporting: after each billable event, report to Stripe via the Meter Events API
5. Let Stripe automatically invoice at the end of each billing period
6. Handle `invoice.paid` and `invoice.payment_failed` webhooks

**Growth (Month 3-6)**
1. Add committed-spend tiers: base subscription + overage pricing
2. Implement prepaid credits: customers buy credit packs, usage draws down the balance
3. Real-time usage dashboards (track usage in your system, report to Stripe for billing)
4. Set up usage alerts (notify customers at 50%, 80%, 100% of their tier/budget)
5. Enable Customer Portal for invoice viewing and payment method management
6. Add Tax for automatic tax calculation on usage invoices

**Scale (Month 6+)**
1. Revenue Recognition for usage-based revenue (recognize when usage occurs, not when invoiced)
2. Volume discounts: tiered pricing that decreases unit cost at higher volumes
3. Annual committed-spend contracts with monthly true-up billing
4. Multi-dimensional metering (e.g., charge differently for reads vs. writes, or by region)
5. Sigma for deep usage analytics, customer health scoring, and revenue forecasting
6. Custom invoicing with detailed usage breakdowns per line item

### Key Considerations and Gotchas

- **Meters vs. usage_records.** Stripe offers two approaches: the newer Meters API (recommended) and the older `usage_records` on subscription items. Meters are more flexible, support real-time event ingestion, and handle aggregation. Use Meters for new implementations.
- **Usage reporting reliability is critical.** If you fail to report usage, you do not bill for it. Build your usage reporting pipeline with retries, dead-letter queues, and reconciliation checks. Treat it as critical infrastructure.
- **Real-time vs. batch reporting.** You can report usage events in real-time (as they occur) or in batches (e.g., hourly/daily aggregation). Real-time is more accurate but higher volume. Batch is simpler but risks data loss. Choose based on your scale and accuracy needs.
- **Billing period alignment matters.** Metered billing happens at the end of the billing period. Customers who sign up mid-month get a prorated first invoice. Decide whether to align all customers to calendar months or let each customer have their own anniversary billing.
- **Overage pricing is tricky.** "Base plan includes X units, then $Y per additional unit" requires careful price configuration. Use tiered or volume pricing in Stripe Billing. Test the invoicing math thoroughly with different usage scenarios.
- **Prepaid credits.** Stripe does not have a native prepaid credit system. You need to build credit balances in your own database, draw down on usage, and only create Stripe charges for top-ups or overages. Alternatively, use `customer.balance` for simple credit scenarios.
- **Sticker shock prevention.** Usage-based billing can surprise customers with unexpectedly high bills. Implement usage alerts, spending caps, and budget limits. A customer who gets an unexpected $10,000 bill will churn. A customer who gets a warning at $500 can adjust.
- **Aggregation mode matters.** `sum` adds all usage (API calls). `max` takes the peak (concurrent connections). `last_during_period` takes the final value (storage). Choose the aggregation that matches your pricing model.
- **Invoice line item detail.** Enterprise customers want to see detailed usage breakdowns on their invoices. Use invoice line item metadata and descriptions to show what the usage charges are for. Stripe supports adding multiple metered line items to a single subscription.

---

## Quick Reference: Product Selection Matrix

Use this matrix to quickly identify which Stripe products apply to your business type.

| Product | SaaS | E-Com | Market-place | On-Demand | Fintech | Creator | B2B | Non-Profit | Mobile | Retail | Crypto | Usage-Based |
|---------|------|-------|-------------|-----------|---------|---------|-----|------------|--------|--------|--------|-------------|
| **Payments** | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| **Checkout** | Yes | Yes | -- | -- | -- | Yes | -- | Yes | -- | Yes | -- | -- |
| **Elements** | Yes | Yes | -- | -- | -- | -- | -- | -- | Yes | -- | -- | -- |
| **Payment Links** | -- | Yes | -- | -- | -- | Yes | -- | Yes | -- | -- | -- | -- |
| **Billing** | Yes | -- | -- | -- | -- | Yes | Yes | Yes | Yes | -- | -- | Yes |
| **Invoicing** | -- | -- | -- | -- | -- | -- | Yes | -- | -- | -- | -- | -- |
| **Connect** | -- | -- | Yes | Yes | Yes | Yes | -- | -- | -- | -- | Yes | -- |
| **Terminal** | -- | -- | -- | -- | -- | -- | -- | -- | -- | Yes | -- | -- |
| **Treasury** | -- | -- | -- | -- | Yes | -- | -- | -- | -- | -- | -- | -- |
| **Issuing** | -- | -- | -- | Yes | Yes | -- | -- | -- | -- | -- | -- | -- |
| **Identity** | -- | -- | -- | -- | Yes | -- | -- | -- | -- | -- | Yes | -- |
| **Tax** | Yes | Yes | Yes | Yes | -- | Yes | Yes | -- | -- | Yes | -- | Yes |
| **Radar** | Yes | Yes | Yes | Yes | -- | Yes | -- | Yes | Yes | Yes | Yes | -- |
| **Revenue Recognition** | Yes | -- | -- | -- | -- | -- | Yes | -- | Yes | -- | -- | Yes |
| **Sigma** | -- | -- | Yes | -- | -- | -- | Yes | -- | -- | Yes | -- | Yes |
| **Financial Connections** | -- | -- | -- | -- | Yes | -- | -- | -- | -- | -- | -- | -- |
| **Crypto Onramp** | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | Yes | -- |
| **Customer Portal** | Yes | -- | -- | -- | -- | Yes | -- | Yes | -- | -- | -- | Yes |

**Legend:** `Yes` = commonly used, `--` = not typically needed

---

## Decision Flowchart

Use these questions to narrow down your business type:

1. **Are you connecting buyers and sellers (taking a cut)?**
   - Yes -> **Marketplace / Platform** (Section 3)
   - If sellers deliver services in real-time -> **On-Demand / Gig Economy** (Section 4)
   - If sellers are content creators -> **Creator Economy** (Section 6)

2. **Are you selling a subscription to software?**
   - Yes -> **SaaS** (Section 1)
   - If pricing is based on consumption -> **Usage-Based / API Company** (Section 12)

3. **Are you selling physical or digital products?**
   - Physical goods -> **E-Commerce** (Section 2)
   - With physical stores too -> **Physical Retail / Omnichannel** (Section 10)

4. **Are you selling to businesses?**
   - Yes, with invoicing and net terms -> **B2B / Enterprise** (Section 7)

5. **Are you building financial services?**
   - Bank accounts, cards, money movement -> **Fintech / BaaS** (Section 5)
   - Crypto on/off ramp -> **Crypto / Web3** (Section 11)

6. **Are you a mobile-first app?**
   - Yes -> **Mobile App** (Section 9)
   - Remember: digital goods in iOS/Android apps may require in-app purchases

7. **Are you accepting donations?**
   - Yes -> **Non-Profit / Donations** (Section 8)

> **Note:** Most real businesses are hybrids. A SaaS company might have usage-based pricing (Section 1 + 12). An e-commerce company might also have physical stores (Section 2 + 10). A marketplace might have subscription components (Section 3 + 1). Read all relevant sections and combine the product stacks.

---

## Universal Best Practices

These apply regardless of business type:

1. **Start with webhooks.** Every Stripe integration should be webhook-driven. Do not rely on synchronous API responses for critical business logic. Handle at least: `payment_intent.succeeded`, `payment_intent.payment_failed`, `customer.subscription.updated`, `invoice.paid`, `invoice.payment_failed`.

2. **Use idempotency keys.** Every write API call should include an `Idempotency-Key` header. This prevents duplicate charges from network retries.

3. **Store Stripe IDs.** Map Stripe Customer, Subscription, Product, and Price IDs to your internal data models. This is your source of truth for billing state.

4. **Test with Stripe CLI.** Use `stripe listen --forward-to localhost:4242/webhook` during development to test webhooks locally. Use test mode card numbers for various scenarios (success, decline, 3D Secure).

5. **Enable Stripe Tax early.** Adding tax collection retroactively is painful (you may owe back taxes). Enable it from day one even if your volume is low.

6. **Use metadata liberally.** Stripe metadata (key-value pairs on most objects) is your bridge between Stripe and your application. Store your internal IDs, feature flags, and context in metadata.

7. **Monitor the Dashboard.** Set up email alerts for failed payments, disputes, and unusual activity. The Stripe Dashboard is your operational control center.

8. **Plan for international.** Even if you start domestic-only, choose products and patterns that support multi-currency expansion. Changing your billing architecture later is expensive.
