# Stripe Tax

Comprehensive guide to automatic tax calculation, collection, and reporting with Stripe Tax.

## Table of Contents

- [Overview](#overview)
- [Setup and Configuration](#setup-and-configuration)
- [Tax on Checkout Sessions](#tax-on-checkout-sessions)
- [Tax on Invoices and Subscriptions](#tax-on-invoices-and-subscriptions)
- [Tax on Payment Intents (Custom Flows)](#tax-on-payment-intents-custom-flows)
- [Tax Calculations API](#tax-calculations-api)
- [Tax Transactions API](#tax-transactions-api)
- [Tax Registrations](#tax-registrations)
- [Tax Codes by Product Type](#tax-codes-by-product-type)
- [Tax Exemptions](#tax-exemptions)
- [Tax-Inclusive vs. Tax-Exclusive Pricing](#tax-inclusive-vs-tax-exclusive-pricing)
- [Tax Reporting](#tax-reporting)
- [Stripe Connect and Tax](#stripe-connect-and-tax)
- [Webhooks](#webhooks)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe Tax automatically calculates and collects the correct amount of tax across 100+ countries and all US states. It supports:

- **Payment Links**: No-code tax collection
- **Checkout Sessions**: Low-code integration
- **Invoices and Subscriptions**: Automatic tax on recurring billing
- **Custom payment flows**: Full control via the Tax Calculations API
- **600+ product tax codes**: Accurate classification for different product types
- **Threshold monitoring**: Alerts when approaching registration thresholds
- **Filing integration**: Partner integrations for automated tax filing

---

## Setup and Configuration

### Step 1: Enable Stripe Tax

```typescript
// No API call to enable -- activate in Dashboard:
// Dashboard -> Settings -> Tax -> Enable Stripe Tax

// Verify tax settings are active via API:
const settings = await stripe.tax.settings.retrieve();
console.log('Tax status:', settings.status); // 'active' or 'pending'
console.log('Defaults:', settings.defaults);
```

### Step 2: Set Your Origin Address

Your business origin address determines nexus and tax obligation:

```
Dashboard -> Settings -> Tax -> Origin address
Enter your primary business address.
This is used for origin-based tax jurisdictions.
```

### Step 3: Set Default Tax Behavior

Choose whether prices are tax-inclusive or tax-exclusive by default:

```
Dashboard -> Settings -> Tax -> Default tax behavior
- Tax exclusive: Tax is added on top of your prices
- Tax inclusive: Tax is included within your prices
```

### Step 4: Add Tax Registrations

Register for tax collection in jurisdictions where you have obligations:

```
Dashboard -> Settings -> Tax -> Registrations -> Add registration
Select country/state and registration type (e.g., US State Sales Tax, EU VAT)
```

---

## Tax on Checkout Sessions

The simplest integration -- add one parameter to enable tax:

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [
    {
      price_data: {
        currency: 'usd',
        product_data: {
          name: 'Widget Pro',
          tax_code: 'txcd_99999999', // General tangible goods
        },
        unit_amount: 4999,
      },
      quantity: 2,
    },
  ],
  automatic_tax: { enabled: true },
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/cancel',
});
```

### With Address Collection

Stripe needs the customer's address to calculate tax. Enable automatic address collection:

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  automatic_tax: { enabled: true },
  // Collect shipping address for physical goods
  shipping_address_collection: {
    allowed_countries: ['US', 'CA', 'GB', 'DE', 'FR'],
  },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Subscription Checkout with Tax

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'subscription',
  line_items: [
    {
      price_data: {
        currency: 'usd',
        product_data: {
          name: 'Pro Plan',
          tax_code: 'txcd_10103001', // SaaS
        },
        unit_amount: 2900,
        recurring: { interval: 'month' },
      },
      quantity: 1,
    },
  ],
  automatic_tax: { enabled: true },
  customer_update: { address: 'auto' },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

---

## Tax on Invoices and Subscriptions

### Enable Tax on a Subscription

```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_pro_monthly' }],
  automatic_tax: { enabled: true },
});
```

### Enable Tax on an Invoice

```typescript
const invoice = await stripe.invoices.create({
  customer: 'cus_xxx',
  automatic_tax: { enabled: true },
});

await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  invoice: invoice.id,
  price: 'price_consulting_hourly',
  quantity: 10,
});

// Finalize to calculate tax
const finalized = await stripe.invoices.finalizeInvoice(invoice.id);
console.log('Tax amount:', finalized.tax);
console.log('Total:', finalized.total);
```

### Update Existing Subscription to Add Tax

```typescript
await stripe.subscriptions.update('sub_xxx', {
  automatic_tax: { enabled: true },
});
// Tax will apply starting from the next invoice
```

### Customer Address Requirement

For tax calculation, the customer must have an address:

```typescript
// Set customer address for tax calculation
await stripe.customers.update('cus_xxx', {
  address: {
    line1: '123 Main St',
    city: 'San Francisco',
    state: 'CA',
    postal_code: '94111',
    country: 'US',
  },
});

// Or use shipping address
await stripe.customers.update('cus_xxx', {
  shipping: {
    name: 'Jane Doe',
    address: {
      line1: '123 Main St',
      city: 'San Francisco',
      state: 'CA',
      postal_code: '94111',
      country: 'US',
    },
  },
});
```

---

## Tax on Payment Intents (Custom Flows)

For custom payment flows, use the Tax Calculations API to compute tax, then create the PaymentIntent with the tax-inclusive amount.

```typescript
// Step 1: Calculate tax
const calculation = await stripe.tax.calculations.create({
  currency: 'usd',
  line_items: [
    {
      amount: 4999,
      reference: 'widget_pro',
      tax_code: 'txcd_99999999',
      quantity: 2,
    },
  ],
  customer_details: {
    address: {
      country: 'US',
      state: 'CA',
      postal_code: '94111',
    },
    address_source: 'billing',
  },
});

console.log('Tax amount:', calculation.tax_amount_exclusive);
console.log('Total after tax:', calculation.amount_total);

// Step 2: Create PaymentIntent with total (including tax)
const paymentIntent = await stripe.paymentIntents.create({
  amount: calculation.amount_total,
  currency: 'usd',
  metadata: {
    tax_calculation_id: calculation.id,
  },
});

// Step 3: After payment succeeds, create a tax transaction
// (see Tax Transactions API section)
```

---

## Tax Calculations API

The Calculations API computes tax without creating any records. Use it for previewing tax amounts, displaying tax in your UI, or calculating tax for custom flows.

### Create a Calculation

```typescript
const calculation = await stripe.tax.calculations.create({
  currency: 'usd',
  line_items: [
    {
      amount: 2900,
      reference: 'pro_plan_monthly',
      tax_code: 'txcd_10103001', // SaaS
      quantity: 1,
    },
    {
      amount: 999,
      reference: 'addon_storage',
      tax_code: 'txcd_10103001',
      quantity: 1,
    },
  ],
  customer_details: {
    address: {
      country: 'US',
      state: 'NY',
      city: 'New York',
      postal_code: '10001',
    },
    address_source: 'billing',
  },
  // Optional: include shipping cost
  shipping_cost: {
    amount: 599,
    tax_code: 'txcd_92010001', // Shipping
  },
});

// Response structure
console.log({
  id: calculation.id,
  amount_total: calculation.amount_total,        // Total including tax
  tax_amount_exclusive: calculation.tax_amount_exclusive, // Tax added on top
  tax_amount_inclusive: calculation.tax_amount_inclusive,  // Tax within price
  shipping_cost: calculation.shipping_cost,
  tax_date: calculation.tax_date,
  expires_at: calculation.expires_at,            // Calculation expiry
});
```

### Retrieve Line Items from a Calculation

```typescript
const lineItems = await stripe.tax.calculations.listLineItems(
  calculation.id,
  { limit: 10 },
);

for (const item of lineItems.data) {
  console.log({
    reference: item.reference,
    amount: item.amount,
    amount_tax: item.amount_tax,
    tax_code: item.tax_code,
    tax_breakdown: item.tax_breakdown, // Breakdown by jurisdiction
  });
}
```

### Tax Breakdown by Jurisdiction

Each line item includes a breakdown showing tax by jurisdiction:

```typescript
// Example tax breakdown for a NYC customer:
// item.tax_breakdown = [
//   {
//     amount: 116,
//     jurisdiction: { country: 'US', state: 'NY', display_name: 'New York' },
//     tax_rate_details: { percentage_decimal: '4.0', tax_type: 'sales_tax' },
//   },
//   {
//     amount: 130,
//     jurisdiction: { country: 'US', state: 'NY', county: 'New York',
//                     display_name: 'New York City' },
//     tax_rate_details: { percentage_decimal: '4.5', tax_type: 'sales_tax' },
//   },
// ]
```

### Calculation Expiry

Calculations expire after a set period (typically 24-48 hours). Always check `expires_at` before using a stale calculation.

---

## Tax Transactions API

After a successful payment, create a tax transaction to record the tax for reporting purposes.

### Create a Transaction from a Calculation

```typescript
// After PaymentIntent succeeds
const transaction = await stripe.tax.transactions.createFromCalculation({
  calculation: calculation.id,
  reference: `order_${orderId}`, // Your internal reference
});

console.log({
  id: transaction.id,
  type: transaction.type,          // 'transaction'
  reference: transaction.reference,
  tax_date: transaction.tax_date,
  line_items: transaction.line_items,
});
```

### Create a Reversal (for Refunds)

```typescript
// Full reversal
const reversal = await stripe.tax.transactions.createReversal({
  original_transaction: transaction.id,
  reference: `refund_${refundId}`,
  mode: 'full',
});

// Partial reversal
const partialReversal = await stripe.tax.transactions.createReversal({
  original_transaction: transaction.id,
  reference: `partial_refund_${refundId}`,
  mode: 'partial',
  line_items: [
    {
      original_line_item: 'tax_li_xxx',
      amount: 1500, // Partial amount to reverse
      amount_tax: 131,
      quantity: 1,
    },
  ],
});
```

### Retrieve a Transaction

```typescript
const txn = await stripe.tax.transactions.retrieve('tax_txn_xxx');
console.log('Tax collected:', txn.tax_amount_exclusive);
console.log('Line items:', txn.line_items);
```

---

## Tax Registrations

Manage your tax registrations to tell Stripe where you are obligated to collect tax.

### Add a Registration via API

```typescript
// Register for US State Sales Tax
const registration = await stripe.tax.registrations.create({
  country: 'US',
  country_options: {
    us: {
      state: 'CA',
      type: 'state_sales_tax',
    },
  },
  active_from: 'now', // or a specific Unix timestamp
});

// Register for EU VAT
const euRegistration = await stripe.tax.registrations.create({
  country: 'DE',
  country_options: {
    de: {
      type: 'standard',
    },
  },
  active_from: 'now',
});

// Register for UK VAT
const ukRegistration = await stripe.tax.registrations.create({
  country: 'GB',
  country_options: {
    gb: {
      type: 'standard',
    },
  },
  active_from: 'now',
});
```

### List Registrations

```typescript
const registrations = await stripe.tax.registrations.list({
  status: 'active',
  limit: 100,
});

for (const reg of registrations.data) {
  console.log(`${reg.country} - Status: ${reg.status} - Active from: ${reg.active_from}`);
}
```

### Update or Expire a Registration

```typescript
// Expire a registration (stop collecting tax in this jurisdiction)
await stripe.tax.registrations.update('taxreg_xxx', {
  expires_at: Math.floor(new Date('2025-12-31').getTime() / 1000),
});
```

### Threshold Monitoring

Stripe monitors your sales volume and alerts you when you approach economic nexus thresholds:

```
Dashboard -> Tax -> Monitoring
- View sales by state/country
- See threshold status (approaching, exceeded, safe)
- Get email alerts when thresholds are approaching
```

### Common Registration Types

| Jurisdiction | Type | Notes |
|-------------|------|-------|
| US States | `state_sales_tax` | Per-state registration required |
| EU Countries | `standard` (VAT) | Can use OSS for cross-border B2C |
| EU (OSS) | `oss_union` / `oss_non_union` | One-Stop Shop for EU-wide |
| UK | `standard` (VAT) | Required above GBP 85,000 threshold |
| Canada | `provincial_tax` / `gst_hst` | GST/HST and provincial taxes |
| Australia | `standard` (GST) | Required above AUD 75,000 |

---

## Tax Codes by Product Type

Assign tax codes to products or prices for accurate tax calculation.

### Setting Tax Codes

```typescript
// On a Product
const product = await stripe.products.create({
  name: 'Cloud Storage Pro',
  tax_code: 'txcd_10103001', // SaaS
});

// On a Price (overrides product tax code)
const price = await stripe.prices.create({
  product: product.id,
  unit_amount: 2900,
  currency: 'usd',
  recurring: { interval: 'month' },
  tax_behavior: 'exclusive',
});

// Inline on Checkout Session line items
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{
    price_data: {
      currency: 'usd',
      product_data: {
        name: 'E-book',
        tax_code: 'txcd_10202000', // Electronic publications
      },
      unit_amount: 1999,
    },
    quantity: 1,
  }],
  automatic_tax: { enabled: true },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Common Tax Code Reference

| Category | Tax Code | Description |
|----------|----------|-------------|
| **Software** | | |
| SaaS | `txcd_10103001` | Software as a Service |
| Downloaded software | `txcd_10101000` | Software delivered electronically |
| Custom software | `txcd_10102000` | Custom / bespoke software |
| **Digital Products** | | |
| E-books | `txcd_10202000` | Electronic publications |
| Digital audio/video | `txcd_10401100` | Streaming / downloads |
| Online courses | `txcd_10502000` | Digital educational content |
| Digital images | `txcd_10401200` | Stock photos, graphics |
| **Physical Goods** | | |
| General tangible goods | `txcd_99999999` | Default for physical products |
| Food & beverage | `txcd_40060003` | Prepared food |
| Clothing | `txcd_20010000` | General apparel |
| **Services** | | |
| General services | `txcd_20030000` | Consulting, professional services |
| Cloud infrastructure | `txcd_10103000` | IaaS / PaaS |
| Advertising | `txcd_10301000` | Digital advertising services |
| **Special** | | |
| Nontaxable | `txcd_00000000` | Zero tax in all jurisdictions |
| Shipping | `txcd_92010001` | Shipping and delivery charges |

### Default Tax Code

Set a default tax code in Dashboard -> Tax -> Settings -> Product and prices tax code. This applies to any product/price without an explicit tax code.

---

## Tax Exemptions

### Customer-Level Exemptions

```typescript
// Set a customer as tax exempt
await stripe.customers.update('cus_xxx', {
  tax_exempt: 'exempt', // 'none' | 'exempt' | 'reverse'
});

// 'exempt': No tax charged (e.g., government, nonprofit)
// 'reverse': Reverse charge applies (B2B in EU)
// 'none': Normal tax applies
```

### Tax ID Validation (EU VAT)

```typescript
// Add a customer tax ID for validation
const taxId = await stripe.customers.createTaxId('cus_xxx', {
  type: 'eu_vat',
  value: 'DE123456789',
});

// Check validation status
console.log(taxId.verification);
// {
//   status: 'verified',    // or 'pending', 'unverified', 'unavailable'
//   verified_name: 'Acme GmbH',
//   verified_address: '...',
// }
```

### Supported Tax ID Types

| Type | Description | Example |
|------|-------------|---------|
| `eu_vat` | European VAT ID | DE123456789 |
| `gb_vat` | UK VAT number | GB123456789 |
| `us_ein` | US EIN | 12-3456789 |
| `au_abn` | Australian ABN | 12345678901 |
| `ca_gst_hst` | Canadian GST/HST | 123456789RT0001 |
| `in_gst` | Indian GST | 12ABCDE1234F1Z5 |
| `jp_cn` | Japanese Corporate Number | 1234567890123 |
| `br_cnpj` | Brazilian CNPJ | 01.234.456/5432-10 |

### Exemption Certificates

For US B2B sales, you may need to collect and store exemption certificates:

```typescript
// Store exemption certificate reference in metadata
await stripe.customers.update('cus_xxx', {
  tax_exempt: 'exempt',
  metadata: {
    exemption_cert_id: 'cert_12345',
    exemption_cert_expiry: '2026-12-31',
    exemption_states: 'CA,NY,TX',
  },
});
```

---

## Tax-Inclusive vs. Tax-Exclusive Pricing

### Tax-Exclusive (Default in US)

Tax is added on top of the price:

```typescript
const price = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 2900, // Customer sees $29.00 + tax
  currency: 'usd',
  tax_behavior: 'exclusive',
  recurring: { interval: 'month' },
});

// Customer in CA pays: $29.00 + $2.53 tax = $31.53
// Customer in OR pays: $29.00 + $0.00 tax = $29.00 (no sales tax)
```

### Tax-Inclusive (Common in EU, AU)

Tax is included within the price:

```typescript
const price = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 2900, // Customer always sees EUR 29.00 total
  currency: 'eur',
  tax_behavior: 'inclusive',
  recurring: { interval: 'month' },
});

// Customer in DE pays: EUR 29.00 (includes EUR 4.63 VAT at 19%)
// Customer in FR pays: EUR 29.00 (includes EUR 4.83 VAT at 20%)
// Revenue varies slightly by jurisdiction
```

### Unspecified Behavior

If `tax_behavior` is not set, the price uses your account default:

```typescript
const price = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 2900,
  currency: 'usd',
  tax_behavior: 'unspecified', // Uses account default
  recurring: { interval: 'month' },
});
```

### Mixed Behavior on One Invoice

You can mix inclusive and exclusive prices on the same invoice:

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'subscription',
  line_items: [
    {
      price: 'price_exclusive_plan',  // tax_behavior: 'exclusive'
      quantity: 1,
    },
    {
      price: 'price_inclusive_addon',  // tax_behavior: 'inclusive'
      quantity: 1,
    },
  ],
  automatic_tax: { enabled: true },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

---

## Tax Reporting

### Tax Summary Report

View collected tax by jurisdiction:

```
Dashboard -> Tax -> Reporting
- Filter by date range
- Group by jurisdiction (country, state, city)
- Export as CSV for filing
```

### Tax Transactions Export

```typescript
// List tax transactions for a period
const transactions = await stripe.tax.transactions.list({
  // Filter options as needed
});

// Or generate a report run for bulk export
const report = await stripe.reporting.reportRuns.create({
  report_type: 'tax.transactions.1',
  parameters: {
    interval_start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    interval_end: Math.floor(new Date('2025-04-01').getTime() / 1000),
  },
});
```

### Filing Integration

Stripe partners with tax filing services:
- **TaxJar**: Automated US sales tax filing
- **Avalara**: Multi-jurisdiction filing
- **Lovat**: EU VAT filing

Reports are pre-formatted to match filing requirements for each jurisdiction.

### Monitoring Tax Settings Changes

```typescript
// Webhook for tax configuration changes
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.STRIPE_WEBHOOK_SECRET!,
  );

  if (event.type === 'tax.settings.updated') {
    const settings = event.data.object;
    console.log('Tax settings changed:', settings);
    // Alert your finance team of configuration changes
  }

  res.json({ received: true });
});
```

---

## Stripe Connect and Tax

For platforms and marketplaces using Stripe Connect:

### Calculate Tax for Connected Accounts

```typescript
// Tax calculation on behalf of a connected account
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  automatic_tax: { enabled: true },
  payment_intent_data: {
    application_fee_amount: 500,
  },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
}, {
  stripeAccount: 'acct_connected_xxx',
});
```

### Tax Responsibility

| Connect Type | Who Collects Tax | Configuration |
|-------------|-----------------|---------------|
| Direct charges | Connected account | Connected account's tax settings |
| Destination charges | Platform | Platform's tax settings |
| Separate charges/transfers | Platform | Platform's tax settings |

---

## Webhooks

| Event | Description | Action |
|-------|-------------|--------|
| `tax.settings.updated` | Tax configuration changed | Verify changes, alert team |
| `customer.tax_id.created` | Tax ID added to customer | Log for compliance |
| `customer.tax_id.deleted` | Tax ID removed | Update exemption status |
| `customer.tax_id.updated` | Tax ID validation changed | Check verification status |
| `invoice.finalized` | Invoice finalized with tax | Verify tax amounts |
| `checkout.session.completed` | Checkout completed with tax | Record tax transaction |

---

## Common Pitfalls

### 1. Missing Customer Address

**Problem**: Tax calculation fails or returns zero because the customer has no address.

**Fix**: Ensure customers have an address before enabling automatic tax. Use `customer_update: { address: 'auto' }` in Checkout or collect addresses explicitly.

```typescript
// Check if customer has address before creating taxed invoice
const customer = await stripe.customers.retrieve('cus_xxx');
if (!customer.address?.country) {
  throw new Error('Customer address required for tax calculation');
}
```

### 2. No Tax Registrations

**Problem**: Stripe Tax is enabled but no tax is collected because you have no registrations.

**Fix**: Add registrations for every jurisdiction where you have tax obligations. Without registrations, Stripe will not calculate tax even if `automatic_tax: { enabled: true }`.

### 3. Wrong Tax Code

**Problem**: Physical goods taxed as digital services (or vice versa), leading to incorrect rates.

**Fix**: Assign specific tax codes to each product. Do not rely solely on the default tax code. SaaS (`txcd_10103001`) and tangible goods (`txcd_99999999`) have very different tax treatments.

### 4. Not Creating Tax Transactions for Custom Flows

**Problem**: Using the Tax Calculations API for custom payment flows but forgetting to create tax transactions after payment succeeds. Tax amounts are not recorded for reporting.

**Fix**: Always call `stripe.tax.transactions.createFromCalculation()` after a successful payment.

### 5. Tax-Inclusive Prices with US Customers

**Problem**: Using tax-inclusive pricing for US customers, where exclusive pricing is the norm. Leads to confusion and potentially lower revenue.

**Fix**: Use `tax_behavior: 'exclusive'` for US-facing prices and `tax_behavior: 'inclusive'` for EU/AU-facing prices.

### 6. Ignoring Reverse Charge for B2B EU Sales

**Problem**: Charging VAT to EU business customers who provide a valid VAT ID and should receive reverse charge treatment.

**Fix**: Set `tax_exempt: 'reverse'` on customers with validated EU VAT IDs. Stripe will then apply reverse charge (zero VAT with notation on invoice).

### 7. Not Handling Tax Calculation Expiry

**Problem**: Using a stale tax calculation for payment, where rates may have changed.

**Fix**: Check `calculation.expires_at` and recalculate if expired.

```typescript
if (calculation.expires_at < Math.floor(Date.now() / 1000)) {
  // Recalculate -- the old calculation has expired
  calculation = await stripe.tax.calculations.create({ /* same params */ });
}
```

### 8. Forgetting Tax on Shipping

**Problem**: Shipping charges are not included in the tax calculation, but many jurisdictions tax shipping.

**Fix**: Include `shipping_cost` in your tax calculations or Checkout sessions:

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  automatic_tax: { enabled: true },
  shipping_options: [
    {
      shipping_rate_data: {
        type: 'fixed_amount',
        fixed_amount: { amount: 599, currency: 'usd' },
        display_name: 'Standard shipping',
        tax_code: 'txcd_92010001', // Shipping tax code
        tax_behavior: 'exclusive',
      },
    },
  ],
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```
