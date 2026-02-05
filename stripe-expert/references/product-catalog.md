# Stripe Product Catalog

> Definitive reference for all Stripe products, capabilities, pricing, and integration guidance.

---

## Quick Reference: Pricing Overview

| Product | Pricing Model |
|---------|--------------|
| Payments (US cards) | 2.9% + $0.30 per transaction |
| Payments (international cards) | +1.5% cross-border fee |
| Payments (currency conversion) | +1% on top of cross-border |
| Checkout | Same as Payments (no additional fee) |
| Payment Element | Same as Payments (no additional fee) |
| Payment Links | Same as Payments (no additional fee) |
| Stripe.js / Elements | Free (payment processing fees apply) |
| Billing | 0.7% of recurring billing volume |
| Revenue Recognition | Included with Billing |
| Tax | 0.5% per transaction where tax is calculated |
| Invoicing | Included with Billing for recurring; 0.4% for one-off (capped at $2) |
| Connect (Express) | $2/mo per active account + 0.25% + $0.25 per payout |
| Connect (Standard) | No additional platform fees |
| Connect (Custom) | $2/mo per active account + custom payout fees |
| Treasury | Custom pricing (contact sales) |
| Issuing (virtual cards) | $0.10 per card created |
| Issuing (physical cards) | $3.00 per card created |
| Capital | Revenue share on interest/fees (custom) |
| Payouts | Included (Instant Payouts: 1% with $0.50 minimum) |
| Radar | Included; Radar for Fraud Teams: $0.07/txn ($0.02 add-on to standard) |
| Sigma | Free for first 1M rows/mo, then $0.02 per 1K rows |
| Data Pipeline | Custom pricing based on volume |
| Identity | $1.50 per verification |
| 3D Secure | No additional fee (included with Payments) |
| Terminal (in-person) | 2.7% + $0.05 per transaction |
| Terminal (readers) | Hardware cost varies ($59-$999 depending on model) |
| Stripe CLI | Free |
| Webhooks | Free |
| Stripe Apps | Free to build; Stripe Apps Marketplace takes 15% rev share |
| Crypto Onramp | 1.5% conversion fee (varies by region) |

---

## Core Payments

---

### 1. Payments (Payment Intents, Setup Intents, Payment Methods)

**One-line:** The foundational API for accepting one-time and future payments across 135+ currencies and dozens of payment methods.

#### Key Capabilities
- **Payment Intents API** -- create, confirm, and track the lifecycle of a payment from creation to settlement
- **Setup Intents API** -- collect and save payment method details for future use without charging immediately
- **Payment Methods API** -- unified interface for cards, bank debits, wallets (Apple Pay, Google Pay), BNPL (Klarna, Afterpay), and 40+ local payment methods
- Automatic retries and smart payment routing for higher authorization rates
- Built-in SCA/3D Secure handling when required
- Idempotency keys for safe retries
- Manual or automatic capture (authorize-then-capture flow)
- Multicurrency support with automatic currency conversion
- Metadata attachment for reconciliation
- Incremental authorization (hospitality, car rental)

#### Target Audience
Any business accepting online payments, from startups to enterprises. Developers who need full control over the payment flow and UI.

#### Prerequisites
- Stripe account
- Server-side integration (API keys)
- PCI compliance (SAQ A when using Stripe.js, SAQ D for raw card data)

#### Pricing
- 2.9% + $0.30 per successful card charge (US-issued cards)
- +1.5% for international cards
- +1% for currency conversion
- Volume discounts available for businesses processing $80K+/mo

#### Common Integrations
- **Stripe.js / Elements** -- client-side tokenization and UI
- **Radar** -- fraud scoring on every payment
- **Webhooks** -- `payment_intent.succeeded`, `payment_intent.payment_failed`
- **Billing** -- Payments is the engine underneath subscriptions
- **Connect** -- route payments to connected accounts

#### When NOT to Use
- If you need a prebuilt checkout page with zero frontend work, use **Checkout** or **Payment Links** instead
- If you only need to save a card for later (no immediate charge), use **Setup Intents** specifically rather than Payment Intents with `capture_method: manual`
- Overkill for simple donation pages or one-product stores where Checkout or Payment Links suffice

---

### 2. Checkout

**One-line:** A Stripe-hosted, conversion-optimized payment page that handles the entire payment flow with minimal integration effort.

#### Key Capabilities
- Stripe-hosted payment page (redirect or embedded)
- Prebuilt UI with 40+ payment methods, localized in 30+ languages
- Built-in address collection, tax calculation, and promo code support
- Subscription and one-time payment modes
- Adjustable quantity and line item display
- Embedded mode (renders inside your site via iframe)
- Custom branding (logo, colors, fonts)
- Automatic receipt emails
- Recovery emails for abandoned carts
- Phone number and shipping address collection
- Consent collection for terms of service
- Custom fields (text, dropdown, numeric)

#### Target Audience
Businesses that want a fast, high-conversion payment flow without building custom frontend UI. Ideal for SaaS, e-commerce, and donation platforms.

#### Prerequisites
- Stripe account
- Server-side endpoint to create a Checkout Session
- Products/Prices created in Stripe (or passed inline)

#### Pricing
No additional fee beyond standard Payments processing fees.

#### Common Integrations
- **Billing** -- `mode: 'subscription'` creates subscriptions automatically
- **Tax** -- enable automatic tax calculation on the session
- **Payment Links** -- Payment Links are essentially no-code Checkout Sessions
- **Connect** -- split payments to connected accounts on checkout
- **Coupons/Promotions** -- built-in promo code support

#### When NOT to Use
- When you need a fully custom inline payment experience (use **Payment Element** instead)
- When your checkout flow has complex multi-step logic that cannot be expressed in a single session
- When you need to collect payment details without charging (use **Setup Intents**)
- When you require full control over every aspect of the UI/UX

---

### 3. Payment Element

**One-line:** A prebuilt, embeddable UI component that dynamically renders the optimal set of payment methods based on the customer's location and your configuration.

#### Key Capabilities
- Single integration for 40+ payment methods (cards, wallets, bank debits, BNPL)
- Automatic payment method ordering based on relevance and conversion data
- Dynamic rendering -- shows/hides methods based on currency, country, and amount
- Built-in validation, error handling, and localization
- Supports both one-time and recurring payments
- Appearance API for deep visual customization (themes, variables, CSS rules)
- Address Element companion for billing/shipping address collection
- Link integration (Stripe's one-click checkout) built in
- Accordion, tabs, or single-method layout options

#### Target Audience
Developers who want a customizable embedded payment form without building each payment method's UI from scratch.

#### Prerequisites
- Stripe account
- Server-side code to create a Payment Intent or Setup Intent
- Client-side Stripe.js loaded
- DOM element to mount the component

#### Pricing
No additional fee beyond standard Payments processing fees.

#### Common Integrations
- **Payments (Payment Intents)** -- the Payment Element confirms a Payment Intent
- **Billing** -- use with Setup Intents for subscription onboarding
- **Radar** -- fraud detection runs on the underlying payment
- **Link** -- one-click checkout automatically available within the element

#### When NOT to Use
- When you want zero frontend work (use **Checkout** for a hosted page)
- When you need a no-code solution (use **Payment Links**)
- When you only accept a single payment method and want a minimal, hand-crafted UI (use individual Elements like `CardElement`)

---

### 4. Payment Links

**One-line:** Shareable, no-code payment pages that let you accept payments via a URL without writing any code.

#### Key Capabilities
- Generate a payment URL from the Dashboard or API
- Supports one-time payments, subscriptions, and donations
- QR code generation for in-person or print use
- Custom branding inherited from Checkout settings
- Adjustable quantities and optional fields
- Tax and shipping address collection
- Promo codes and free trials
- UTM parameter pass-through for attribution
- Embeddable buy buttons for websites

#### Target Audience
Non-technical users, small businesses, creators, and freelancers who need to accept payments without a website or developer.

#### Prerequisites
- Stripe account
- Product/Price created in the Stripe Dashboard

#### Pricing
No additional fee beyond standard Payments processing fees.

#### Common Integrations
- **Checkout** -- Payment Links use Checkout Sessions under the hood
- **Billing** -- recurring Payment Links create subscriptions
- **Tax** -- automatic tax calculation supported
- **Connect** -- can create Payment Links on behalf of connected accounts

#### When NOT to Use
- When you need programmatic control over the payment flow
- When you require dynamic pricing (prices must be predefined)
- When the customer journey requires complex multi-step workflows
- When you need full brand customization beyond what Checkout allows

---

### 5. Stripe.js / Elements

**One-line:** The client-side JavaScript library that securely collects payment details, tokenizes sensitive data, and renders prebuilt UI components.

#### Key Capabilities
- **Stripe.js** -- core library for tokenization, confirming payments, and communicating with Stripe from the browser
- **Elements** -- prebuilt UI components (card input, IBAN, iDEAL bank selector, etc.)
- PCI compliance scope reduction (SAQ A) by keeping raw card data off your servers
- Customizable styling with the Appearance API
- Real-time validation and formatting
- Apple Pay and Google Pay integration via Payment Request Button
- Handles 3D Secure authentication flows
- React bindings via `@stripe/react-stripe-js`
- iOS and Android SDKs for native mobile

#### Target Audience
Frontend developers integrating Stripe into custom UIs on web or mobile.

#### Prerequisites
- Stripe account (publishable key)
- HTTPS-enabled site (required for production)
- Server-side code for creating intents

#### Pricing
Free. Payment processing fees apply when payments are made.

#### Common Integrations
- **Payment Element** -- the recommended Element for most use cases
- **Payments (Payment Intents / Setup Intents)** -- Stripe.js confirms these
- **Checkout (embedded mode)** -- Stripe.js initializes embedded Checkout
- **Connect** -- pass `stripeAccount` to operate on behalf of connected accounts

#### When NOT to Use
- When you have no frontend (use server-side-only APIs or Checkout redirect mode)
- When you want a fully hosted solution (use **Checkout** or **Payment Links**)
- Not needed for Checkout redirect mode (Stripe hosts everything)

---

## Billing & Revenue

---

### 6. Billing

**One-line:** A complete subscription management and recurring payment engine that handles plan logic, proration, invoicing, trials, and revenue lifecycle.

#### Key Capabilities
- **Subscriptions** -- create, update, pause, resume, and cancel
- **Plans/Prices** -- flat-rate, per-unit, tiered, graduated, volume, and metered (usage-based) pricing models
- **Trials** -- free trials with or without payment method upfront
- **Proration** -- automatic proration on mid-cycle upgrades/downgrades
- **Invoicing** -- automatic invoice generation for each billing cycle
- **Customer Portal** -- Stripe-hosted page for customers to manage subscriptions, update payment methods, view invoices
- **Smart Retries** -- ML-optimized dunning to recover failed payments
- **Subscription Schedules** -- pre-plan future pricing changes and phases
- **Entitlements** -- feature gating tied to subscription status (beta)
- **Multi-currency subscriptions**
- **Coupons and promotion codes**
- **Webhooks** for lifecycle events (`invoice.paid`, `customer.subscription.updated`, etc.)
- **Revenue Recovery** via automated emails and smart retry logic

#### Target Audience
SaaS companies, membership platforms, media/content subscriptions, and any business with recurring revenue.

#### Prerequisites
- Stripe account
- Products and Prices defined
- Payment method collection (via Checkout, Payment Element, or Setup Intents)

#### Pricing
0.7% of recurring billing volume (on top of standard payment processing fees).

#### Common Integrations
- **Checkout** -- `mode: 'subscription'` for hosted subscription signup
- **Payment Element** -- collect card details for subscription creation
- **Tax** -- automatic tax on subscription invoices
- **Revenue Recognition** -- ASC 606 revenue scheduling from Billing data
- **Connect** -- create subscriptions on connected accounts
- **Customer Portal** -- self-service management
- **Webhooks** -- subscription lifecycle events

#### When NOT to Use
- One-time payments only (use **Payments** directly)
- Simple invoicing without subscription logic (use **Invoicing** standalone)
- When you need complex ERP-level billing with usage mediation beyond Stripe's models (consider a billing orchestration layer like Lago or Orb on top)

---

### 7. Revenue Recognition

**One-line:** Automated revenue recognition engine that generates ASC 606 and IFRS 15 compliant revenue schedules and journal entries from your Stripe transactions.

#### Key Capabilities
- Automatic revenue waterfall reports
- Deferred revenue tracking
- Multi-element arrangement handling
- Customizable revenue rules and treatments
- Monthly journal entries export
- Accounts receivable and deferred revenue balance sheets
- Support for refunds, disputes, and credit notes
- Integration with accounting systems (QuickBooks, NetSuite, Xero via export)
- Audit-ready reporting
- Custom revenue rules for non-standard arrangements

#### Target Audience
Finance teams at SaaS and subscription companies that need GAAP/IFRS compliant revenue reporting, especially those preparing for audits or scaling past $10M ARR.

#### Prerequisites
- Stripe Billing active (or transaction data in Stripe)
- Understanding of ASC 606 / IFRS 15 requirements

#### Pricing
Included with Billing at no additional charge.

#### Common Integrations
- **Billing** -- primary data source for subscription revenue
- **Invoicing** -- invoice data feeds revenue schedules
- **Sigma** -- custom SQL queries on revenue data
- **Data Pipeline** -- export revenue data to external warehouses

#### When NOT to Use
- If you are not a subscription business and have simple one-time revenue
- If your revenue recognition rules are extremely complex and require a dedicated solution (e.g., Zuora Revenue, NetSuite Advanced Revenue Management)
- If you do not use Stripe for billing (limited value without Stripe transaction data)

---

### 8. Tax

**One-line:** Automatic sales tax, VAT, and GST calculation, collection, and reporting across 50+ countries and all US states.

#### Key Capabilities
- Real-time tax calculation at checkout
- Automatic nexus monitoring and registration threshold alerts
- Tax-inclusive and tax-exclusive pricing support
- Product tax code classification (hundreds of tax categories)
- Reverse charge handling for B2B EU transactions
- Tax ID validation
- Filing-ready reports by jurisdiction
- Support for digital goods, SaaS, physical goods, and services
- Automatic rate updates as tax laws change
- Zero-rate and exempt transaction handling
- Tax registrations management in Dashboard

#### Target Audience
Any business selling across jurisdictions that needs to calculate and collect the correct tax amount. Especially valuable for SaaS companies selling globally and US businesses with multi-state nexus.

#### Prerequisites
- Stripe account
- Tax registrations configured for relevant jurisdictions
- Product tax codes assigned to products
- Customer address collection enabled

#### Pricing
0.5% per transaction where Stripe Tax calculates tax.

#### Common Integrations
- **Checkout** -- `automatic_tax: { enabled: true }` on sessions
- **Billing** -- automatic tax on subscription invoices
- **Payment Links** -- tax calculation on no-code pages
- **Invoicing** -- tax on standalone invoices
- **Connect** -- tax calculation for connected account transactions

#### When NOT to Use
- If you sell in a single jurisdiction with a fixed tax rate (simpler to hardcode)
- If you need tax filing/remittance services (Stripe Tax calculates but does not file; pair with a filing service)
- If you have extremely complex tax scenarios (e.g., excise taxes, tobacco/alcohol) not covered by Stripe's tax engine

---

### 9. Invoicing

**One-line:** Create, send, and track professional invoices for one-time or recurring charges with built-in payment collection.

#### Key Capabilities
- Create invoices via Dashboard or API
- Automatic invoices from Billing subscriptions
- Manual/one-off invoices for custom charges
- Hosted invoice page with online payment
- Customizable invoice templates (logo, colors, fields, memo, footer)
- PDF generation and download
- Automatic payment reminders and past-due notifications
- Credit notes and void support
- Multiple payment methods on invoice page (card, bank transfer, etc.)
- Invoice numbering and sequencing
- Tax line items and tax ID display
- Multi-currency support
- Bulk invoicing via API

#### Target Audience
Freelancers, agencies, B2B businesses, and any company that needs to bill clients via invoices rather than checkout flows.

#### Prerequisites
- Stripe account
- Customer objects with email addresses

#### Pricing
- Recurring invoices (from Billing): included in the 0.7% Billing fee
- One-off invoices: 0.4% per paid invoice (capped at $2.00 per invoice)
- Sending invoices via email: free

#### Common Integrations
- **Billing** -- auto-generated invoices for subscriptions
- **Tax** -- tax line items on invoices
- **Revenue Recognition** -- invoice data feeds revenue schedules
- **Connect** -- invoices on behalf of connected accounts
- **Webhooks** -- `invoice.paid`, `invoice.payment_failed`, `invoice.finalized`

#### When NOT to Use
- For consumer-facing e-commerce (use **Checkout** or **Payment Links**)
- When you need full AP/AR accounting (Stripe invoicing is AR only; pair with accounting software)
- Complex invoice approval workflows (Stripe does not have multi-level approval chains)

---

## Platform & Marketplace

---

### 10. Connect

**One-line:** The platform infrastructure for routing payments between multiple parties, onboarding sellers/service providers, and managing multi-party money flows.

#### Key Capabilities
- **Three account types**: Express, Standard, Custom (see below)
- **Direct charges** -- customer pays connected account directly
- **Destination charges** -- platform collects, splits to connected account
- **Separate charges and transfers** -- platform collects, transfers to one or more accounts
- **Application fees** -- platform takes a cut of each transaction
- **Onboarding** -- hosted (Express/Standard) or custom-built (Custom) KYC/KYB flows
- **Account management** -- identity verification, payout scheduling, 1099 tax reporting
- **Cross-border payouts** -- pay sellers in 40+ countries
- **Connected account Dashboard** -- sellers can view their balance and transactions (Express/Standard)
- **Instant Payouts** for connected accounts
- **Multi-party payment orchestration**

#### Target Audience
Marketplaces, platforms, SaaS with payments, gig economy apps, and any business that facilitates payments between buyers and sellers/providers.

#### Prerequisites
- Stripe account (platform account)
- Understanding of your money flow (who pays whom)
- Compliance readiness (platform is responsible for connected account activity)

#### Pricing
See account type breakdown below. Standard payment processing fees also apply.

#### Common Integrations
- **Payments** -- charge customers, split to sellers
- **Checkout** -- `payment_intent_data.transfer_data` or `payment_intent_data.application_fee_amount`
- **Billing** -- subscriptions on connected accounts
- **Payouts** -- connected account payout management
- **Tax** -- 1099 reporting for US-based connected accounts
- **Issuing** -- create cards for connected accounts
- **Treasury** -- financial accounts for connected accounts

#### When NOT to Use
- If you are a single-merchant business with no multi-party payments
- If you only need to pay contractors/freelancers (consider a payroll/AP solution)
- If your marketplace model does not require holding or splitting funds

---

### 11. Express Accounts

**One-line:** Stripe-hosted onboarding and Dashboard for connected accounts, balancing ease of setup with platform control.

#### Key Capabilities
- Stripe-hosted onboarding flow (identity verification, bank account collection)
- Stripe-hosted Express Dashboard for sellers to view payouts and transactions
- Platform controls payout schedule and fees
- Minimal compliance burden on platform (Stripe handles KYC)
- Supports individuals and businesses
- Customizable onboarding fields
- Platform branding on onboarding pages

#### Target Audience
Platforms that want fast seller onboarding with minimal compliance overhead and are comfortable with Stripe's hosted UI.

#### Prerequisites
- Connect enabled on platform account
- Country support (available in 40+ countries)

#### Pricing
$2.00/month per active connected account + 0.25% + $0.25 per payout to the connected account.

#### Common Integrations
- **Connect** (parent) -- Express is an account type within Connect
- **Payouts** -- Stripe manages payout schedule
- **Identity** -- KYC handled by Stripe during onboarding

#### When NOT to Use
- When you need full white-label control over the seller experience (use **Custom Accounts**)
- When sellers want their own full Stripe Dashboard (use **Standard Accounts**)
- When your sellers are large businesses that expect a full banking relationship with Stripe

---

### 12. Standard Accounts

**One-line:** Connected accounts that are full Stripe accounts, with sellers having their own Dashboard and direct relationship with Stripe.

#### Key Capabilities
- Sellers create or connect their own Stripe account
- Full Stripe Dashboard access for sellers
- Sellers manage their own payouts, disputes, and settings
- OAuth-based connection flow
- Platform can charge application fees
- Lowest platform compliance burden
- Sellers can disconnect from the platform and keep their Stripe account

#### Target Audience
Platforms where sellers are established businesses that want (or already have) their own Stripe accounts. Common for SaaS platforms, app marketplaces, and B2B platforms.

#### Prerequisites
- Connect enabled on platform account
- Sellers must be in a Stripe-supported country

#### Pricing
No additional Connect fees. Standard payment processing fees apply to each connected account.

#### Common Integrations
- **Connect** (parent) -- Standard is an account type within Connect
- **Payments** -- direct charges or destination charges
- **Billing** -- sellers can use Billing independently

#### When NOT to Use
- When you need to control the seller's payout schedule or branding
- When sellers are individuals or small operators who do not want a full Stripe account
- When you need white-label onboarding

---

### 13. Custom Accounts

**One-line:** Fully white-label connected accounts where the platform owns the entire onboarding, Dashboard, and communication experience.

#### Key Capabilities
- Platform builds and owns the entire onboarding flow
- No Stripe branding visible to sellers
- Platform controls payouts, communications, and disputes
- Full API control over account configuration
- Platform responsible for collecting and submitting KYC/KYB information
- Supports all countries and entity types
- Most flexible but highest integration effort

#### Target Audience
Platforms that require full brand control over the seller experience and have engineering resources to build custom onboarding and dashboards.

#### Prerequisites
- Connect enabled on platform account
- Engineering resources for custom onboarding UI
- Compliance team to handle KYC requirements
- Understanding of local regulatory requirements

#### Pricing
$2.00/month per active connected account + custom payout fees (varies by agreement).

#### Common Integrations
- **Connect** (parent) -- Custom is an account type within Connect
- **Identity** -- may be used to supplement platform-side KYC
- **Payouts** -- platform manages all payout logic
- **Issuing** -- issue cards on Custom accounts
- **Treasury** -- embed financial accounts into Custom accounts

#### When NOT to Use
- When you want fast time-to-market (Express is much faster to integrate)
- When you do not have engineering resources for custom onboarding
- When the added compliance burden is not justified by the branding requirements

---

## Financial Services

---

### 14. Treasury

**One-line:** Embedded Banking-as-a-Service that lets platforms offer FDIC-insured financial accounts, money movement, and card issuance to their users.

#### Key Capabilities
- **Financial Accounts** -- FDIC-insured (via partner banks) store-of-value accounts
- ACH, wire, and internal transfers
- Inbound and outbound money movement
- Account numbers and routing numbers for each financial account
- Real-time balance tracking
- Transaction history and reporting
- Integration with Issuing for spend management
- Multi-currency support (limited)
- Automatic sweeping between accounts
- Compliance handled by Stripe and partner banks

#### Target Audience
Platforms building fintech products: neobanks, expense management tools, payroll platforms, and marketplaces that want to offer financial accounts to their users.

#### Prerequisites
- Stripe Connect (Custom accounts required)
- Approved for Treasury (application and compliance review)
- US-based platform (Treasury availability is limited by geography)

#### Pricing
Custom pricing. Contact Stripe sales. Generally based on account volume and transaction count.

#### Common Integrations
- **Connect (Custom)** -- Treasury accounts are attached to Custom connected accounts
- **Issuing** -- fund issued cards from Treasury financial accounts
- **Payouts** -- move money from Treasury to external bank accounts
- **Webhooks** -- `treasury.financial_account.features_status_updated`, etc.

#### When NOT to Use
- If you just need to hold funds temporarily (Connect balance handles this)
- If you are not a platform (Treasury is for platforms embedding finance for their users)
- If you need full banking capabilities (lending, credit lines) beyond what Treasury offers
- If you operate outside the US (limited availability)

---

### 15. Issuing

**One-line:** Programmatically create, manage, and distribute virtual and physical payment cards tied to your platform.

#### Key Capabilities
- **Virtual cards** -- instant creation via API
- **Physical cards** -- customizable design, shipped to cardholders
- Real-time authorization controls (approve/decline per transaction)
- Spending limits (per-transaction, daily, monthly, lifetime)
- Merchant category code (MCC) restrictions
- Real-time transaction notifications via webhooks
- 3D Secure support for online transactions
- Multi-currency cards
- Card replacement and lifecycle management
- Integration with Treasury for funding
- Cardholder management and KYC

#### Target Audience
Expense management platforms, corporate card programs, payroll/disbursement platforms, and any business that wants to issue branded cards to employees, contractors, or customers.

#### Prerequisites
- Stripe account approved for Issuing
- Funding source (Stripe balance, Treasury financial account, or connected bank)
- US or EU based (Issuing availability varies)

#### Pricing
- $0.10 per virtual card created
- $3.00 per physical card created
- No per-transaction fee for standard authorizations
- Additional fees for international transactions (varies)

#### Common Integrations
- **Treasury** -- fund cards from financial accounts
- **Connect** -- issue cards on connected accounts
- **Webhooks** -- `issuing_authorization.request` for real-time auth decisions
- **Radar** -- fraud signals on issued card transactions

#### When NOT to Use
- If you just need to accept payments (Issuing is for sending/spending money, not collecting)
- If you need consumer credit cards (Issuing is for commercial/platform use)
- If your volume is very low (minimum commitments may apply)

---

### 16. Capital

**One-line:** Offer business financing (loans and advances) to your platform's connected accounts, powered by Stripe's underwriting.

#### Key Capabilities
- Pre-qualified loan and advance offers for connected accounts
- Automatic repayment from Stripe processing volume
- Platform earns revenue share on financing
- Underwriting powered by Stripe transaction data
- No manual credit checks required from the platform
- Connected accounts see offers in their Express Dashboard or via API
- Flexible repayment terms
- Reporting and analytics on financing activity

#### Target Audience
Platforms with Connect that want to offer working capital financing to their sellers/merchants as a value-add.

#### Prerequisites
- Stripe Connect with active connected accounts
- Connected accounts with sufficient processing history
- Approved for Capital program (application required)

#### Pricing
Revenue share model. Stripe handles underwriting and risk; platform receives a share of interest/fees. Custom terms negotiated with Stripe.

#### Common Integrations
- **Connect** -- financing for connected accounts
- **Billing/Payments** -- repayment drawn from processing volume
- **Webhooks** -- financing lifecycle events

#### When NOT to Use
- If your connected accounts do not process significant volume through Stripe
- If you need consumer lending (Capital is for businesses)
- If you want to underwrite loans yourself (Capital uses Stripe's underwriting)

---

### 17. Crypto Onramp

**One-line:** An embeddable widget that lets your users buy cryptocurrency with fiat currency using Stripe's payment infrastructure.

#### Key Capabilities
- Fiat-to-crypto conversion (USD, EUR, GBP to BTC, ETH, SOL, USDC, etc.)
- Embeddable widget or redirect flow
- KYC/AML handled by Stripe
- Support for multiple blockchains
- Stripe-hosted identity verification
- Transaction monitoring and compliance
- Customizable appearance

#### Target Audience
Web3 companies, DeFi platforms, NFT marketplaces, and crypto wallets that want to let users buy crypto without leaving their app.

#### Prerequisites
- Stripe account approved for Crypto Onramp
- Integration of the Onramp widget or redirect
- Destination wallet addresses

#### Pricing
Approximately 1.5% conversion fee (varies by region, currency pair, and volume). Custom pricing for high volume.

#### Common Integrations
- **Identity** -- KYC verification during onramp
- **Payments** -- fiat payment processing under the hood
- **Webhooks** -- `crypto.onramp_session.updated` events

#### When NOT to Use
- If you need crypto-to-fiat (offramp) -- Stripe Onramp is fiat-to-crypto only
- If you need to support exotic tokens or chains not in Stripe's supported list
- If your users are in restricted jurisdictions

---

## Money Operations

---

### 18. Payouts

**One-line:** Move funds from your Stripe balance to your bank account or debit card, with support for scheduling and instant delivery.

#### Key Capabilities
- **Standard payouts** -- to bank accounts (2-7 business day settlement depending on country)
- **Instant Payouts** -- to eligible debit cards or bank accounts within minutes
- Automatic payout scheduling (daily, weekly, monthly, or manual)
- Multi-currency payouts
- Payout to multiple bank accounts
- Payout reconciliation with balance transactions
- Connected account payout management (via Connect)
- Minimum payout thresholds
- Payout reversals and failure handling

#### Target Audience
All Stripe users. Every business that processes payments needs payouts to receive their funds.

#### Prerequisites
- Stripe account with verified bank account or debit card
- Positive Stripe balance

#### Pricing
- Standard payouts: included (no additional fee)
- Instant Payouts: 1% of payout amount ($0.50 minimum)

#### Common Integrations
- **Connect** -- manage payouts for connected accounts
- **Treasury** -- move funds between Treasury accounts and external banks
- **Webhooks** -- `payout.paid`, `payout.failed`
- **Sigma** -- analyze payout timing and amounts

#### When NOT to Use
- If you need to send money to people who are not Stripe users (consider a payout platform like Wise or Hyperwallet)
- Instant Payouts are expensive at scale; consider standard timing if speed is not critical

---

### 19. Radar

**One-line:** Machine learning-powered fraud detection and prevention that evaluates every payment in real time.

#### Key Capabilities
- **Radar Scores** -- ML fraud score (0-99) on every payment, trained on billions of Stripe transactions
- **Default rules** -- block high-risk payments automatically
- **Custom rules** -- write rules using Stripe's rule language (e.g., `::riskLevel:: = 'highest'`, `::cardCountry:: != 'US'`)
- **Block/allow lists** -- by email, IP, card fingerprint, etc.
- **3D Secure triggers** -- request 3DS based on risk score or rules
- **Radar for Fraud Teams** (add-on) -- manual review queue, team workflows, advanced rules
- Real-time rule evaluation
- Disputes and chargeback analytics
- Integration with industry fraud databases
- Machine learning continuously updated

#### Target Audience
Any business processing payments through Stripe. Especially valuable for high-volume merchants, businesses in fraud-prone industries, and companies with dedicated fraud teams.

#### Prerequisites
- Stripe Payments (Radar runs on every payment automatically)
- Radar for Fraud Teams requires opt-in and additional pricing

#### Pricing
- **Radar (standard)**: included with Stripe Payments processing
- **Radar for Fraud Teams**: $0.07 per screened transaction, or $0.02 per transaction as an add-on to standard Radar

#### Common Integrations
- **Payments** -- Radar evaluates every Payment Intent
- **Checkout** -- fraud scoring on Checkout payments
- **Connect** -- fraud detection on connected account payments
- **3D Secure** -- trigger 3DS based on Radar score
- **Webhooks** -- `radar.early_fraud_warning.created`

#### When NOT to Use
- You cannot opt out of basic Radar (it runs on all payments)
- Radar for Fraud Teams is overkill if you have very low volume and minimal fraud
- If you need fraud detection beyond payments (e.g., account takeover, bot detection) you need additional tools

---

### 20. Sigma

**One-line:** Write custom SQL queries directly against your Stripe data in the Dashboard, with no ETL or data warehouse required.

#### Key Capabilities
- Full SQL query editor in the Stripe Dashboard
- Pre-joined schema covering payments, subscriptions, customers, invoices, disputes, and more
- Scheduled queries with email delivery
- CSV export of query results
- Query templates and examples
- Real-time data (refreshed frequently)
- Saved queries and sharing within team
- Query history

#### Target Audience
Finance teams, data analysts, and operators who need custom reporting beyond the standard Stripe Dashboard but do not want to maintain a data warehouse.

#### Prerequisites
- Stripe account with data to query
- Basic SQL knowledge

#### Pricing
- First 1 million rows scanned per month: free
- Additional rows: $0.02 per 1,000 rows scanned

#### Common Integrations
- **All Stripe products** -- Sigma has access to data across Payments, Billing, Connect, etc.
- **Revenue Recognition** -- query revenue schedules
- **Data Pipeline** -- use Data Pipeline for warehouse exports; Sigma for ad-hoc queries

#### When NOT to Use
- If you need to join Stripe data with external data (use **Data Pipeline** to export to a warehouse)
- If you need real-time dashboards (Sigma is for ad-hoc queries, not live dashboards)
- If you have very complex analytical needs (a dedicated warehouse with dbt/Looker/etc. is more appropriate)

---

### 21. Data Pipeline

**One-line:** Automatically export your Stripe data to your data warehouse (Snowflake, Redshift, etc.) on a recurring schedule.

#### Key Capabilities
- Automated, scheduled data exports
- Support for Snowflake, Amazon Redshift, and other warehouses
- All Stripe data objects (payments, customers, subscriptions, invoices, etc.)
- Incremental and full-refresh export modes
- Schema documentation and data dictionary
- Change data capture for incremental updates
- Secure data transfer (encrypted in transit and at rest)
- Backfill historical data

#### Target Audience
Data engineering and analytics teams that need Stripe data in their warehouse for BI dashboards, cross-system analytics, and ML models.

#### Prerequisites
- Stripe account with data
- Supported data warehouse (Snowflake, Redshift, etc.)
- Warehouse credentials and configuration

#### Pricing
Custom pricing based on data volume and export frequency. Contact Stripe sales.

#### Common Integrations
- **All Stripe products** -- exports data from across the platform
- **Sigma** -- use Sigma for quick queries, Data Pipeline for warehouse integration
- **Revenue Recognition** -- export revenue data for external analysis

#### When NOT to Use
- If you only need simple reporting (use **Sigma** or the Dashboard)
- If your data volume is very small and ad-hoc CSV exports suffice
- If you do not have a data warehouse

---

## Identity & Security

---

### 22. Identity

**One-line:** Programmatic identity verification using government-issued IDs and selfie matching to prevent fraud and meet compliance requirements.

#### Key Capabilities
- **Document verification** -- capture and verify government-issued photo IDs (driver's license, passport, national ID)
- **Selfie matching** -- compare a live selfie to the photo on the ID document
- **Data extraction** -- extract name, date of birth, ID number from documents
- Fraud detection on submitted documents (tampering, reprints, etc.)
- Global coverage (supports documents from 33+ countries)
- Hosted verification flow (Stripe-hosted UI) or API-driven
- Webhook notifications for verification status changes
- Reusable verification sessions
- PII data access controls
- Consent collection and privacy compliance

#### Target Audience
Fintech companies, marketplaces, age-restricted businesses, and any platform that needs to verify the real-world identity of its users.

#### Prerequisites
- Stripe account approved for Identity
- Client-side integration (web or mobile) for document capture

#### Pricing
$1.50 per verification attempt.

#### Common Integrations
- **Connect** -- verify identity of connected account holders
- **Issuing** -- KYC before issuing cards
- **Treasury** -- identity verification for financial account opening
- **Webhooks** -- `identity.verification_session.verified`, `identity.verification_session.requires_input`

#### When NOT to Use
- If you only need email/phone verification (use a simpler service like Twilio Verify)
- If you need ongoing identity monitoring or background checks (Identity is point-in-time verification)
- If you need to verify business entities (Identity is for individuals; use Connect's built-in KYB for businesses)

---

### 23. 3D Secure / SCA (Strong Customer Authentication)

**One-line:** An authentication protocol that adds a second layer of verification for online card payments, required by regulation in many markets (PSD2 in Europe).

#### Key Capabilities
- **3D Secure 2 (3DS2)** -- frictionless and challenge flows
- Automatic SCA triggering based on regulatory requirements
- Exemption request engine (low-value, trusted beneficiary, low-risk TRA)
- Radar integration -- trigger 3DS based on risk score
- Support for all major card networks (Visa Secure, Mastercard Identity Check, Amex SafeKey)
- Native mobile SDK support for in-app 3DS
- Liability shift on authenticated transactions (chargeback protection)
- Customizable trigger rules

#### Target Audience
Any business accepting card payments from European customers (required by PSD2/SCA), and any business wanting to reduce chargebacks via authentication.

#### Prerequisites
- Stripe Payments integration
- Payment Intents API (3DS is built into the Payment Intents flow)

#### Pricing
No additional fee. Included with standard Stripe Payments processing.

#### Common Integrations
- **Payments (Payment Intents)** -- 3DS is handled automatically within the confirm flow
- **Radar** -- trigger 3DS based on fraud risk score
- **Checkout** -- 3DS handled automatically when required
- **Stripe.js** -- handles the 3DS authentication UI

#### When NOT to Use
- You generally should not disable 3DS where it is legally required (PSD2/SCA)
- Unnecessary for wallets (Apple Pay, Google Pay) as they have their own authentication
- Excessive 3DS triggering on low-risk transactions hurts conversion; use Radar rules to optimize

---

## Developer Tools

---

### 24. Stripe CLI

**One-line:** A command-line tool for local Stripe development, webhook testing, and API interaction.

#### Key Capabilities
- **Webhook forwarding** -- forward Stripe webhook events to your local server
- **Trigger events** -- simulate specific webhook events for testing
- **API requests** -- make Stripe API calls directly from the terminal
- **Log tailing** -- stream real-time API request logs
- **Resource creation** -- create Stripe objects (customers, products, prices) from CLI
- **Stripe Shell** -- interactive API explorer
- **Code generation** -- sample code snippets for common operations
- **Fixture files** -- reusable JSON fixtures for test data
- **Login** -- authenticate with your Stripe account
- **Open** -- quick-open Dashboard pages

#### Target Audience
All Stripe developers, especially during local development, debugging, and CI/CD pipeline setup.

#### Prerequisites
- Stripe account
- Installation via Homebrew, apt, Scoop, or direct download

#### Pricing
Free.

#### Common Integrations
- **Webhooks** -- primary use case is local webhook testing
- **All Stripe APIs** -- interact with any API resource
- **CI/CD** -- automate Stripe operations in deployment pipelines

#### When NOT to Use
- Not a replacement for the Dashboard for non-developer users
- Not suitable for production webhook delivery (use actual webhook endpoints)

---

### 25. Webhooks

**One-line:** Real-time HTTP event notifications that inform your application when something happens in your Stripe account.

#### Key Capabilities
- 200+ event types covering all Stripe resources
- Automatic retries with exponential backoff (up to 3 days)
- Webhook signature verification for security
- Multiple endpoints per account
- Event filtering by type
- Event object contains full resource snapshot
- Test mode and live mode separate endpoints
- API version pinning per endpoint
- Webhook logs and delivery status in Dashboard
- Event search and replay

#### Target Audience
Every Stripe integration that needs to react to asynchronous events (payment success, subscription changes, disputes, etc.).

#### Prerequisites
- Stripe account
- HTTPS endpoint to receive events
- Webhook signing secret for verification

#### Pricing
Free. No per-event charges.

#### Common Integrations
- **Every Stripe product** -- webhooks are the primary async communication channel
- **Stripe CLI** -- forward webhooks to localhost during development
- **Connect** -- receive events for connected account activity

#### When NOT to Use
- For synchronous responses, use the API return value directly
- Webhooks are not guaranteed exactly-once delivery; your handler must be idempotent
- Not a replacement for polling if you need sub-second latency (webhooks typically deliver within seconds but can be delayed)

---

### 26. Stripe Apps

**One-line:** Build custom apps that extend the Stripe Dashboard with new views, actions, and integrations with third-party tools.

#### Key Capabilities
- **Dashboard extensions** -- add custom UI panels, drawers, and modals to the Stripe Dashboard
- **UI toolkit** -- pre-built components matching Stripe's design system
- **API access** -- authenticated access to Stripe APIs from within the app
- **Stripe Apps Marketplace** -- distribute apps to other Stripe users
- **Context-aware** -- apps receive context about the current Dashboard page (customer, payment, etc.)
- **Secret storage** -- secure credential storage for third-party API keys
- **Webhook handling** -- receive events within the app runtime
- **CLI tooling** -- `stripe apps create`, `stripe apps start`, `stripe apps upload`

#### Target Audience
Developers building internal tools for their Stripe workflows, ISVs building integrations for the Stripe Marketplace, and teams that want to bring external context (CRM, support, shipping) into the Stripe Dashboard.

#### Prerequisites
- Stripe account
- Node.js development environment
- Stripe CLI for local development

#### Pricing
Free to build and install your own apps. Marketplace apps: Stripe takes 15% revenue share on paid apps.

#### Common Integrations
- **Dashboard** -- apps live inside the Stripe Dashboard
- **All Stripe APIs** -- apps can read/write Stripe resources
- **Webhooks** -- apps can subscribe to events
- **Third-party APIs** -- common use case is integrating external services (Salesforce, Zendesk, Slack, etc.)

#### When NOT to Use
- If you need a standalone application (Stripe Apps only run within the Dashboard)
- If you need to modify core Stripe functionality (apps can extend, not override)
- If your use case is purely backend logic (apps are primarily frontend extensions)

---

## In-Person

---

### 27. Terminal

**One-line:** Accept in-person payments with Stripe-certified card readers, unified with your online payments in a single platform.

#### Key Capabilities
- **Smart readers** -- Stripe Reader S700 (touchscreen, countertop), BBPOS WisePOS E, BBPOS Chipper 2X BT (mobile)
- EMV chip, contactless (NFC/tap), magstripe, and mobile wallet acceptance
- **Server-driven integration** -- create Payment Intents server-side, collect payment on reader
- **JavaScript SDK** -- for browser-based POS applications
- **iOS, Android, React Native SDKs** -- for native mobile POS
- Internet and Bluetooth connectivity options
- Tipping support (on-reader and post-payment)
- Receipts (email, SMS, printed via external printer)
- Offline mode (limited, for intermittent connectivity)
- Unified reporting with online payments in Dashboard
- Location management for multi-store businesses
- Simulated reader for development and testing

#### Target Audience
Retail stores, restaurants, pop-up shops, service businesses, and any company that wants to unify online and in-person payments on Stripe.

#### Prerequisites
- Stripe account
- Terminal-compatible card reader (purchased from Stripe)
- Server-side integration for Payment Intents
- Client-side SDK integration (JS, iOS, Android, or React Native)
- Internet connection (WiFi or cellular) for most operations

#### Pricing
- 2.7% + $0.05 per in-person transaction (US)
- +1% for international cards
- Hardware costs vary:
  - BBPOS Chipper 2X BT: ~$59
  - BBPOS WisePOS E: ~$249
  - Stripe Reader S700: ~$349-$999 (depending on configuration)

#### Common Integrations
- **Payments** -- Terminal uses Payment Intents under the hood
- **Connect** -- accept in-person payments for connected accounts
- **Radar** -- fraud detection (limited for in-person; EMV chip provides inherent security)
- **Tax** -- calculate tax on in-person transactions
- **Billing** -- collect subscription payments in person

#### When NOT to Use
- If you are online-only (no physical presence)
- If you need a full POS system with inventory management, employee scheduling, etc. (Stripe Terminal is a payment acceptance layer, not a full POS -- pair with a POS system like Lightspeed or Square for full features)
- If you need to accept payments in countries where Terminal is not available

---

## Product Decision Matrix

Use this table to quickly identify which product fits your scenario:

| Scenario | Primary Product | Supporting Products |
|----------|----------------|-------------------|
| Accept one-time online payments | Payments + Payment Element | Radar, Tax |
| Quick payment page, no frontend | Checkout or Payment Links | Tax, Billing |
| SaaS subscriptions | Billing | Checkout, Tax, Revenue Recognition |
| Marketplace / platform payments | Connect | Payments, Payouts, Tax |
| Send money to sellers/providers | Connect + Payouts | Treasury, Issuing |
| In-person retail payments | Terminal | Payments, Connect |
| Verify user identity | Identity | Connect |
| Reduce fraud | Radar | Payments, 3D Secure |
| Offer business financing | Capital | Connect |
| Embed bank accounts in your platform | Treasury | Connect (Custom), Issuing |
| Issue branded cards | Issuing | Treasury, Connect |
| Calculate and collect sales tax | Tax | Checkout, Billing |
| GAAP-compliant revenue reporting | Revenue Recognition | Billing, Sigma |
| Custom analytics on Stripe data | Sigma | Data Pipeline |
| Export data to warehouse | Data Pipeline | Sigma |
| Accept crypto payments | Crypto Onramp | Payments |
| Extend the Stripe Dashboard | Stripe Apps | Webhooks |
| Local development and testing | Stripe CLI | Webhooks |

---

## Account Type Comparison (Connect)

| Feature | Standard | Express | Custom |
|---------|----------|---------|--------|
| Onboarding | Stripe-hosted (OAuth) | Stripe-hosted (Connect Onboarding) | Platform-built |
| Dashboard access | Full Stripe Dashboard | Express Dashboard | None (platform provides) |
| Branding | Stripe | Configurable (Stripe + platform) | Fully white-label |
| Payout control | Account holder | Platform | Platform |
| Compliance burden | Low (Stripe handles) | Low (Stripe handles) | High (platform responsible) |
| Integration effort | Low | Medium | High |
| Additional fees | None | $2/mo + payout fees | $2/mo + custom fees |
| Best for | Established businesses | Gig workers, small sellers | White-label platforms |

---

## Integration Complexity Guide

| Complexity | Products | Typical Timeline |
|------------|----------|-----------------|
| **No code** | Payment Links | Minutes |
| **Low** (< 1 day) | Checkout (redirect), Invoicing (Dashboard) | Hours |
| **Medium** (1-5 days) | Payment Element, Billing, Tax, Radar rules | Days |
| **High** (1-4 weeks) | Connect (Express), Terminal, Identity | Weeks |
| **Very High** (1-3 months) | Connect (Custom), Treasury, Issuing, Capital | Months |

---

*Last updated: February 2025. Pricing and availability are subject to change. Always check [stripe.com/pricing](https://stripe.com/pricing) for the latest information.*
