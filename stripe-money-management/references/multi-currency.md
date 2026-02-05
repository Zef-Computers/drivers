# Stripe Multi-Currency Reference

Comprehensive guide to multi-currency operations: presentment currency, settlement currency, automatic conversion, exchange rates, minimum amounts, zero-decimal currencies, and connected account multi-currency.

---

## Table of Contents

- [Currency Concepts](#currency-concepts)
- [Presentment Currency](#presentment-currency)
- [Settlement Currency](#settlement-currency)
- [Automatic Currency Conversion](#automatic-currency-conversion)
- [Exchange Rates](#exchange-rates)
- [Multi-Currency Pricing](#multi-currency-pricing)
- [Currency Amount Formatting](#currency-amount-formatting)
- [Zero-Decimal Currencies](#zero-decimal-currencies)
- [Special Currency Handling](#special-currency-handling)
- [Minimum Charge Amounts](#minimum-charge-amounts)
- [Multi-Currency Bank Accounts](#multi-currency-bank-accounts)
- [Connected Account Multi-Currency](#connected-account-multi-currency)
- [Webhooks and Events](#webhooks-and-events)
- [Common Pitfalls](#common-pitfalls)

---

## Currency Concepts

Stripe works with three currency layers in every transaction:

```
┌────────────────────┐     ┌────────────────────┐     ┌────────────────────┐
│  Payment Method    │     │   Presentment      │     │   Settlement       │
│  Currency          │     │   Currency         │     │   Currency         │
│                    │     │                    │     │                    │
│  Customer's card   │ ──→ │  Currency you      │ ──→ │  Currency your     │
│  or bank account   │     │  charge in         │     │  bank account      │
│  denomination      │     │  (your API call)   │     │  receives          │
└────────────────────┘     └────────────────────┘     └────────────────────┘

If these differ at any step, conversion occurs:
  - Customer's bank may charge FX fee (Step 1→2)
  - Stripe converts automatically (Step 2→3)
```

---

## Presentment Currency

The presentment currency is the currency you specify when creating a charge. This is the currency shown to the customer.

### Charging in Customer's Currency

```typescript
import Stripe from "stripe";
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// Charge a UK customer in GBP (their local currency)
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1999,        // 19.99 GBP
  currency: "gbp",     // Presentment currency
  customer: "cus_uk_customer_123",
  payment_method: "pm_card_gb_visa",
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: "never" },
});

// The customer sees 19.99 GBP on their statement
// If your settlement currency is USD, Stripe converts to USD
```

### Charging in Multiple Currencies

```typescript
// Charge EU customer in EUR
const euPayment = await stripe.paymentIntents.create({
  amount: 2500,        // 25.00 EUR
  currency: "eur",
  customer: "cus_eu_123",
  payment_method: "pm_card_de_visa",
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: "never" },
});

// Charge JP customer in JPY (zero-decimal currency)
const jpPayment = await stripe.paymentIntents.create({
  amount: 3000,        // 3,000 JPY (NOT 30.00)
  currency: "jpy",
  customer: "cus_jp_123",
  payment_method: "pm_card_jp_visa",
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: "never" },
});

// Charge US customer in USD
const usPayment = await stripe.paymentIntents.create({
  amount: 1999,        // 19.99 USD
  currency: "usd",
  customer: "cus_us_123",
  payment_method: "pm_card_us_visa",
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: "never" },
});
```

### Benefits of Local Presentment

- Customers see familiar currency amounts
- Avoids customer's bank FX fees (which reduce satisfaction)
- Higher conversion rates in checkout
- Clearer pricing, fewer "unrecognized" disputes

---

## Settlement Currency

The settlement currency is the currency your bank account receives. Stripe converts from the presentment currency to your settlement currency if they differ.

### Default Settlement

If you have one bank account (e.g., USD), ALL charges are converted to USD regardless of the presentment currency.

```typescript
// You charge in EUR, settle in USD
const euroCharge = await stripe.paymentIntents.create({
  amount: 5000,        // 50.00 EUR charged to customer
  currency: "eur",
  payment_method: "pm_card_de_visa",
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: "never" },
});

// When the charge settles, Stripe converts EUR → USD
// The balance transaction will show the USD amount after conversion
const charges = await stripe.charges.list({ payment_intent: euroCharge.id });
const charge = charges.data[0];

// Retrieve the balance transaction to see conversion
const bt = await stripe.balanceTransactions.retrieve(
  charge.balance_transaction as string
);

console.log({
  chargeAmount: `${charge.amount / 100} ${charge.currency.toUpperCase()}`,  // 50.00 EUR
  settledAmount: `${bt.amount / 100} ${bt.currency.toUpperCase()}`,          // ~54.50 USD
  fee: `${bt.fee / 100} ${bt.currency.toUpperCase()}`,                      // Fees in settlement currency
  net: `${bt.net / 100} ${bt.currency.toUpperCase()}`,
  exchangeRate: bt.exchange_rate,  // e.g., 1.09 (EUR→USD)
});
```

---

## Automatic Currency Conversion

When the presentment currency differs from the settlement currency, Stripe automatically converts.

### Conversion Flow

1. Customer pays in presentment currency (e.g., EUR)
2. Stripe applies the exchange rate at settlement time
3. Stripe deducts fees (in settlement currency)
4. Net amount deposited in your bank account (in settlement currency)

### Conversion Fees

Stripe charges a conversion fee on top of its standard processing fee. The rate varies by plan but is typically around 1-2% of the converted amount.

### Accessing Exchange Rate Data

```typescript
// Get exchange rate from balance transaction
const bt = await stripe.balanceTransactions.retrieve("txn_1ABC123def456");

if (bt.exchange_rate) {
  console.log(`Exchange rate: ${bt.exchange_rate}`);
  console.log(`Original: ${bt.amount / bt.exchange_rate / 100} (presentment)`);
  console.log(`Settled: ${bt.amount / 100} ${bt.currency}`);
} else {
  console.log("No conversion needed (same currency)");
}
```

### Avoiding Conversion

To avoid conversion fees, add a bank account in each currency you frequently charge in. See [Multi-Currency Bank Accounts](#multi-currency-bank-accounts).

---

## Exchange Rates

### How Stripe Determines Rates

- Stripe uses market exchange rates with a conversion spread
- Rates are applied at settlement time, not charge time
- Rates fluctuate in real time
- The exact rate is recorded on the balance transaction

### Rate Visibility

```typescript
// Exchange rate is only available after the balance transaction is created
const transactions = await stripe.balanceTransactions.list({
  type: "charge",
  limit: 10,
});

for (const txn of transactions.data) {
  if (txn.exchange_rate) {
    console.log(
      `${txn.id}: rate=${txn.exchange_rate}, ` +
      `amount=${txn.amount / 100} ${txn.currency}`
    );
  }
}
```

### Rate Timing

- The exchange rate is locked when the balance transaction is created (at settlement)
- There is a gap between charge time and settlement time where rates can move
- For refunds, the exchange rate may differ from the original charge rate

---

## Multi-Currency Pricing

### Strategy 1: Dynamic Conversion

Convert prices at checkout using current exchange rates.

```typescript
// Server-side price conversion based on customer locale
interface PriceConfig {
  baseAmountUsd: number;  // Base price in USD cents
}

async function getLocalizedPrice(
  config: PriceConfig,
  customerCurrency: string
): Promise<{ amount: number; currency: string }> {
  // Use your own exchange rate service or a pricing API
  const exchangeRates: Record<string, number> = {
    eur: 0.92,
    gbp: 0.79,
    jpy: 150.0,
    cad: 1.36,
    aud: 1.54,
  };

  if (customerCurrency === "usd") {
    return { amount: config.baseAmountUsd, currency: "usd" };
  }

  const rate = exchangeRates[customerCurrency];
  if (!rate) {
    // Fall back to USD if currency not supported
    return { amount: config.baseAmountUsd, currency: "usd" };
  }

  // Convert and round to nearest valid amount
  const convertedAmount = Math.round(config.baseAmountUsd * rate);
  return { amount: convertedAmount, currency: customerCurrency };
}

// Usage
const price = await getLocalizedPrice({ baseAmountUsd: 1999 }, "eur");
const paymentIntent = await stripe.paymentIntents.create({
  amount: price.amount,     // 1839 (18.39 EUR)
  currency: price.currency, // "eur"
  payment_method: "pm_card_de_visa",
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: "never" },
});
```

### Strategy 2: Fixed Local Prices

Set specific prices for each currency (common for SaaS products).

```typescript
// Fixed pricing table
const PRICING: Record<string, Record<string, number>> = {
  pro_monthly: {
    usd: 1999,   // $19.99
    eur: 1899,   // 18.99 EUR
    gbp: 1599,   // 15.99 GBP
    jpy: 2980,   // 2,980 JPY
    cad: 2499,   // $24.99 CAD
    aud: 2999,   // $29.99 AUD
  },
  pro_annual: {
    usd: 19900,  // $199.00
    eur: 18900,  // 189.00 EUR
    gbp: 15900,  // 159.00 GBP
    jpy: 29800,  // 29,800 JPY
    cad: 24900,  // $249.00 CAD
    aud: 29900,  // $299.00 AUD
  },
};

function getPrice(plan: string, currency: string): { amount: number; currency: string } {
  const planPrices = PRICING[plan];
  if (!planPrices) throw new Error(`Unknown plan: ${plan}`);

  // Fall back to USD if currency not configured
  const amount = planPrices[currency] ?? planPrices.usd;
  const effectiveCurrency = planPrices[currency] ? currency : "usd";

  return { amount, currency: effectiveCurrency };
}
```

### Strategy 3: Stripe Prices with Multi-Currency

```typescript
// Create a Price with multiple currency options
const price = await stripe.prices.create({
  product: "prod_ABC123",
  unit_amount: 1999,
  currency: "usd",
  currency_options: {
    eur: { unit_amount: 1899 },
    gbp: { unit_amount: 1599 },
    jpy: { unit_amount: 2980 },
    cad: { unit_amount: 2499 },
  },
  recurring: { interval: "month" },
});

// Create subscription in customer's currency
const subscription = await stripe.subscriptions.create({
  customer: "cus_eu_123",
  items: [{ price: price.id }],
  currency: "eur",  // Charges at 18.99 EUR per month
});
```

---

## Currency Amount Formatting

### Standard (Two-Decimal) Currencies

For most currencies, amounts are in the smallest unit (cents, pence, etc.):

```typescript
// $19.99 USD = 1999 (cents)
// 19.99 EUR = 1999 (cents)
// 19.99 GBP = 1999 (pence)

const paymentIntent = await stripe.paymentIntents.create({
  amount: 1999,     // = $19.99
  currency: "usd",
  payment_method: "pm_card_visa",
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: "never" },
});
```

### Helper Functions

```typescript
// Convert display amount to Stripe amount
function toStripeAmount(displayAmount: number, currency: string): number {
  const zeroDecimal = [
    "bif", "clp", "djf", "gnf", "jpy", "kmf", "krw", "mga",
    "pyg", "rwf", "ugx", "vnd", "vuv", "xaf", "xof", "xpf",
  ];

  if (zeroDecimal.includes(currency.toLowerCase())) {
    return Math.round(displayAmount);
  }

  return Math.round(displayAmount * 100);
}

// Convert Stripe amount to display amount
function fromStripeAmount(stripeAmount: number, currency: string): number {
  const zeroDecimal = [
    "bif", "clp", "djf", "gnf", "jpy", "kmf", "krw", "mga",
    "pyg", "rwf", "ugx", "vnd", "vuv", "xaf", "xof", "xpf",
  ];

  if (zeroDecimal.includes(currency.toLowerCase())) {
    return stripeAmount;
  }

  return stripeAmount / 100;
}

// Format for display
function formatCurrency(stripeAmount: number, currency: string): string {
  const displayAmount = fromStripeAmount(stripeAmount, currency);
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: currency.toUpperCase(),
  }).format(displayAmount);
}

// Usage
console.log(toStripeAmount(19.99, "usd"));  // 1999
console.log(toStripeAmount(3000, "jpy"));    // 3000
console.log(formatCurrency(1999, "usd"));    // "$19.99"
console.log(formatCurrency(3000, "jpy"));    // "JP3,000"
```

---

## Zero-Decimal Currencies

These currencies do not use decimal places. The API amount equals the actual charge amount.

### Full List

| Currency | Code | Example |
|----------|------|---------|
| Burundian Franc | `bif` | `amount: 5000` = 5,000 BIF |
| Chilean Peso | `clp` | `amount: 10000` = 10,000 CLP |
| Djiboutian Franc | `djf` | `amount: 1000` = 1,000 DJF |
| Guinean Franc | `gnf` | `amount: 50000` = 50,000 GNF |
| Japanese Yen | `jpy` | `amount: 3000` = 3,000 JPY |
| Comorian Franc | `kmf` | `amount: 5000` = 5,000 KMF |
| South Korean Won | `krw` | `amount: 50000` = 50,000 KRW |
| Malagasy Ariary | `mga` | `amount: 20000` = 20,000 MGA |
| Paraguayan Guarani | `pyg` | `amount: 100000` = 100,000 PYG |
| Rwandan Franc | `rwf` | `amount: 5000` = 5,000 RWF |
| Ugandan Shilling | `ugx` | `amount: 50000` = 50,000 UGX |
| Vietnamese Dong | `vnd` | `amount: 500000` = 500,000 VND |
| Vanuatu Vatu | `vuv` | `amount: 5000` = 5,000 VUV |
| Central African CFA | `xaf` | `amount: 5000` = 5,000 XAF |
| West African CFA | `xof` | `amount: 5000` = 5,000 XOF |
| CFP Franc | `xpf` | `amount: 5000` = 5,000 XPF |

```typescript
// Zero-decimal currency example (JPY)
const jpyPayment = await stripe.paymentIntents.create({
  amount: 3000,        // 3,000 JPY (NOT 30.00 JPY)
  currency: "jpy",
  payment_method: "pm_card_jp_visa",
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: "never" },
});
```

---

## Special Currency Handling

Some currencies have special formatting or rounding requirements.

### Icelandic Krona (ISK)

Represented as two-decimal but the decimal is always `00`. Send `amount: 500000` for 5,000 ISK.

```typescript
// ISK: two-decimal representation, decimal always 00
const iskPayment = await stripe.paymentIntents.create({
  amount: 500000,      // 5,000.00 ISK
  currency: "isk",
  payment_method: "pm_xxx",
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: "never" },
});
```

### Hungarian Forint (HUF)

Treat as zero-decimal for payouts. Amounts must be evenly divisible by 100.

```typescript
// HUF: must be divisible by 100
const hufPayment = await stripe.paymentIntents.create({
  amount: 500000,      // 5,000.00 HUF (divisible by 100)
  currency: "huf",
  payment_method: "pm_xxx",
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: "never" },
});
// WRONG: amount: 500050 (not divisible by 100)
```

### New Taiwan Dollar (TWD)

Same divisibility requirement as HUF. Amounts must be evenly divisible by 100.

```typescript
// TWD: must be divisible by 100
const twdPayment = await stripe.paymentIntents.create({
  amount: 300000,      // 3,000.00 TWD (divisible by 100)
  currency: "twd",
  payment_method: "pm_xxx",
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: "never" },
});
```

### Ugandan Shilling (UGX)

Two-decimal representation with automatic rounding for fractional amounts.

---

## Minimum Charge Amounts

Each currency has a minimum charge amount enforced by Stripe.

| Currency | Minimum | Amount in API |
|----------|---------|---------------|
| USD | $0.50 | `50` |
| EUR | 0.50 EUR | `50` |
| GBP | 0.30 GBP | `30` |
| JPY | 50 JPY | `50` |
| CAD | $0.50 CAD | `50` |
| AUD | $0.50 AUD | `50` |
| CHF | 0.50 CHF | `50` |
| SEK | 3.00 SEK | `300` |
| NOK | 3.00 NOK | `300` |
| DKK | 2.50 DKK | `250` |
| HKD | $4.00 HKD | `400` |
| SGD | $0.50 SGD | `50` |
| MXN | 10.00 MXN | `1000` |
| BRL | 0.50 BRL | `50` |
| INR | 0.50 INR | `50` |
| MYR | 2.00 MYR | `200` |
| PLN | 2.00 PLN | `200` |
| HUF | 175.00 HUF | `17500` |
| NZD | $0.50 NZD | `50` |
| RON | 2.00 RON | `200` |
| THB | 10.00 THB | `1000` |

**Note**: Subscriptions support zero-amount charges for free trials and 100% coupons.

### Validation Example

```typescript
const MINIMUMS: Record<string, number> = {
  usd: 50, eur: 50, gbp: 30, jpy: 50, cad: 50, aud: 50,
  chf: 50, sek: 300, nok: 300, dkk: 250, hkd: 400,
  sgd: 50, mxn: 1000, brl: 50, inr: 50, myr: 200,
  pln: 200, huf: 17500, nzd: 50, ron: 200, thb: 1000,
};

function validateChargeAmount(amount: number, currency: string): boolean {
  const minimum = MINIMUMS[currency.toLowerCase()];
  if (minimum === undefined) {
    console.warn(`Unknown minimum for ${currency}, proceeding`);
    return true;
  }
  if (amount < minimum) {
    console.error(
      `Amount ${amount} below minimum ${minimum} for ${currency.toUpperCase()}`
    );
    return false;
  }
  return true;
}
```

---

## Multi-Currency Bank Accounts

Add bank accounts in different currencies to receive payouts in each currency without conversion.

### Adding Multiple Settlement Accounts

```typescript
// Add a GBP bank account (UK)
await stripe.accounts.createExternalAccount("acct_123", {
  external_account: {
    object: "bank_account",
    country: "GB",
    currency: "gbp",
    account_number: "00012345",
    routing_number: "108800",  // UK sort code
  },
});

// Add a EUR bank account (Germany, IBAN)
await stripe.accounts.createExternalAccount("acct_123", {
  external_account: {
    object: "bank_account",
    country: "DE",
    currency: "eur",
    account_number: "DE89370400440532013000",  // IBAN
  },
});

// Add a JPY bank account (Japan)
await stripe.accounts.createExternalAccount("acct_123", {
  external_account: {
    object: "bank_account",
    country: "JP",
    currency: "jpy",
    account_number: "0001234",
    routing_number: "11000001",  // Bank code + branch code
    account_holder_name: "Taro Yamada",
  },
});
```

### Currency Routing Behavior

```
Charge in EUR ──→ EUR bank account (no conversion)
Charge in GBP ──→ GBP bank account (no conversion)
Charge in JPY ──→ JPY bank account (no conversion)
Charge in USD ──→ USD bank account (no conversion)
Charge in CHF ──→ Default bank account (with conversion)
                  (if no CHF bank account configured)
```

### Setting Default Currency

```typescript
// Set default settlement currency
await stripe.accounts.update("acct_123", {
  settings: {
    payouts: {
      // Charges in currencies without a dedicated bank account
      // convert to this default currency
      default_currency: "usd",
    },
  },
});
```

### Changing Default Currency

You can change the default settlement currency at any time via Dashboard settings. Pending balances in the old default currency will still settle to the original bank account.

---

## Connected Account Multi-Currency

For Stripe Connect platforms, connected accounts have additional currency considerations.

### Platform Currency vs Connected Account Currency

```typescript
// Platform charges in EUR, connected account settles in GBP
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,        // 50.00 EUR
  currency: "eur",
  application_fee_amount: 500,  // 5.00 EUR platform fee
  transfer_data: {
    destination: "acct_connected_gb_seller",
  },
  payment_method: "pm_card_de_visa",
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: "never" },
});

// Platform receives: 5.00 EUR fee (converted to platform's settlement currency)
// Connected account receives: 45.00 EUR (converted to GBP if that's their settlement)
```

### Transfer Currency

```typescript
// Transfer funds to connected account in specific currency
const transfer = await stripe.transfers.create({
  amount: 1000,
  currency: "eur",
  destination: "acct_connected_123",
  description: "Monthly platform payout",
});
```

---

## Webhooks and Events

Multi-currency does not have specific webhook events, but these events carry currency information:

```typescript
// All charge/payment events include currency
async function handleChargeWebhook(event: Stripe.Event) {
  if (event.type === "charge.succeeded") {
    const charge = event.data.object as Stripe.Charge;

    console.log({
      presentmentCurrency: charge.currency,       // Currency customer was charged in
      amount: charge.amount,                       // In presentment currency
    });

    // Get balance transaction for settlement details
    const bt = await stripe.balanceTransactions.retrieve(
      charge.balance_transaction as string
    );

    console.log({
      settlementCurrency: bt.currency,             // Your settlement currency
      settledAmount: bt.amount,                    // In settlement currency
      exchangeRate: bt.exchange_rate,              // Conversion rate (null if same currency)
      fee: bt.fee,                                 // In settlement currency
      net: bt.net,                                 // In settlement currency
    });
  }
}
```

---

## Common Pitfalls

1. **Zero-decimal currency confusion**: Sending `amount: 1999` for JPY means 1,999 yen, NOT 19.99 yen. Always check if a currency is zero-decimal before setting amounts. Using the wrong multiplier results in charges 100x too large or too small.

2. **Below minimum charge amounts**: Each currency has its own minimum. $0.50 USD minimum does not mean 0.50 JPY is valid (minimum is 50 JPY). Validate amounts per currency before creating charges.

3. **Unexpected conversion fees**: If you charge in EUR but only have a USD bank account, Stripe converts and charges a conversion fee. Add bank accounts in your most common currencies to avoid this.

4. **Exchange rate timing**: The exchange rate is applied at settlement (when balance transaction is created), not at charge time. For volatile currencies, the rate may differ from what you expected.

5. **Refund exchange rate mismatch**: Refunds use the exchange rate at refund settlement time, not the original charge rate. You may refund more or less in your settlement currency than you originally received.

6. **HUF/TWD divisibility**: Amounts in HUF and TWD must be divisible by 100. Sending `amount: 17550` for HUF will fail. Round to the nearest 100.

7. **ISK formatting**: ISK is technically two-decimal but the decimal is always `00`. Send `amount: 500000` for 5,000 ISK, not `amount: 5000`.

8. **Customer FX fees**: When you charge a customer in a currency different from their card's currency, their bank may charge them a foreign exchange fee. This is outside your control but affects customer satisfaction.

9. **Not testing all currencies**: Currency handling bugs are common. Test your integration with at least one zero-decimal currency (JPY), one standard currency (EUR/GBP), and one special currency (HUF/ISK).

10. **Default currency fallback**: Charges in currencies without a dedicated bank account fall back to your default settlement currency with conversion. If your default is USD and you receive many GBP charges, add a GBP bank account to save on conversion fees.

11. **Connect platform currency mismatches**: When using Connect, the platform fee currency must match the charge currency. Transferring to connected accounts in a different currency adds conversion complexity.

12. **Subscription currency lock-in**: Once a subscription is created with a specific currency, it cannot be changed. To switch a customer's billing currency, you must cancel and recreate the subscription.

13. **Price object currency_options ordering**: When using Stripe Prices with `currency_options`, ensure you have fallback handling for currencies not in your options list. Stripe will not automatically convert; the API call will fail if the requested currency is not configured.
