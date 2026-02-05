# Crypto Onramp

Comprehensive reference for Stripe's fiat-to-crypto onramp: widget integration, session management, supported currencies, and embedded component setup.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Integration Methods](#integration-methods)
- [Embedded Widget Integration](#embedded-widget-integration)
- [Stripe-Hosted Onramp](#stripe-hosted-onramp)
- [Session Management](#session-management)
- [Supported Cryptocurrencies](#supported-cryptocurrencies)
- [Payment Methods](#payment-methods)
- [Webhooks](#webhooks)
- [Frontend Integration (React)](#frontend-integration-react)
- [Testing](#testing)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe's crypto onramp allows users to purchase cryptocurrency using fiat currency (USD, EUR) directly within your application. The onramp handles KYC, payment processing, and crypto delivery to the user's wallet.

Three integration approaches are available:
1. **Stripe-hosted** -- redirect to `crypto.link.com` for a standalone checkout
2. **Embedded** -- embed the onramp widget directly in your site or mobile webview
3. **Embedded components (mobile SDK)** -- native Android/iOS integration (private preview)

---

## Prerequisites

1. Submit an onramp application through the Stripe Dashboard
2. Approval typically takes up to 48 hours
3. Use sandbox environment for development before going live
4. Currently available in the **US** and **EU countries** only

---

## Integration Methods

### Comparison

| Method | Setup Effort | User Experience | Customization |
|--------|-------------|-----------------|---------------|
| Stripe-hosted | Minimal | Redirect to stripe | Low |
| Embedded widget | Moderate | In-app iframe | Medium |
| Mobile SDK | Higher | Native UI | High (private preview) |

---

## Embedded Widget Integration

The embedded approach is the most common for web applications. It involves:
1. Creating a session on your backend
2. Mounting the onramp widget on your frontend

### Backend: Create Onramp Session

```typescript
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// POST /api/create-onramp-session
app.post('/api/create-onramp-session', async (req, res) => {
  const { walletAddress, destinationCurrency, destinationNetwork } = req.body;

  const session = await stripe.crypto.onrampSessions.create({
    // Pre-populate the destination wallet
    wallet_addresses: {
      [destinationNetwork]: walletAddress,
      // e.g., ethereum: '0x1234...'
      // e.g., solana: 'ABC123...'
    },

    // Optional: lock specific parameters
    destination_currency: destinationCurrency, // e.g., 'eth', 'usdc', 'btc'
    destination_network: destinationNetwork,   // e.g., 'ethereum', 'solana'

    // Optional: pre-set amounts
    destination_amount: '0.5',     // amount in crypto
    // OR
    // source_amount: '100',       // amount in fiat
    source_currency: 'usd',
  });

  res.json({ clientSecret: session.client_secret });
});
```

### Backend: Session with All Options

```typescript
const session = await stripe.crypto.onrampSessions.create({
  // Wallet addresses keyed by network
  wallet_addresses: {
    ethereum: '0xAbC123...def456',
    solana: 'SoLaNaWaLLeTaDdReSs123',
    bitcoin: 'bc1qxy2kgdygjrsqtzq2n0yrf2493p83kkfjhx0wlh',
    polygon: '0xAbC123...def456', // same as ETH address for EVM chains
    avalanche_c_chain: '0xAbC123...def456',
    base: '0xAbC123...def456',
    stellar: 'GXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX',
  },

  // Lock the destination (user cannot change)
  destination_currency: 'usdc',
  destination_network: 'solana',

  // Lock the source currency
  source_currency: 'usd',

  // Pre-fill amount (user can change unless locked)
  source_amount: '100',

  // Supported destination currencies (filter what's available)
  destination_currencies: ['usdc', 'eth', 'sol'],

  // Supported networks (filter what's available)
  destination_networks: ['ethereum', 'solana', 'base'],

  // Customer email (pre-fills and enables Link)
  customer_email: 'user@example.com',

  // Customer IP for compliance
  customer_ip_address: req.ip,
});
```

### Frontend: Mount the Widget

```html
<!-- Include Stripe.js -->
<script src="https://js.stripe.com/v3/"></script>
<script src="https://crypto-js.stripe.com/crypto-onramp-outer.js"></script>
```

```typescript
// Initialize and mount the onramp widget
async function mountOnramp(clientSecret: string) {
  const stripeOnramp = StripeOnramp(process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!);

  const onrampSession = stripeOnramp.createSession({
    clientSecret,
    appearance: {
      theme: 'dark', // 'light' | 'dark'
    },
  });

  // Mount to a DOM element
  onrampSession.mount('#onramp-container');

  // Listen for events
  onrampSession.addEventListener('onramp_session_updated', (event) => {
    console.log('Session updated:', event.payload.session);
  });

  onrampSession.addEventListener('onramp_ui_loaded', () => {
    console.log('Onramp UI loaded');
  });

  return onrampSession;
}
```

### Frontend: Event Listeners

```typescript
// All available frontend events
onrampSession.addEventListener('onramp_session_updated', (event) => {
  const session = event.payload.session;
  console.log('Status:', session.status);
  // 'initialized' | 'requires_input' | 'fulfillment_processing' |
  // 'fulfillment_complete' | 'rejected' | 'expired'
});

onrampSession.addEventListener('onramp_ui_loaded', () => {
  // Widget is visible and interactive
});

onrampSession.addEventListener('onramp_ui_modal_opened', () => {
  // Modal overlay opened (e.g., ID verification)
});

onrampSession.addEventListener('onramp_ui_modal_closed', () => {
  // Modal overlay closed
});
```

---

## Stripe-Hosted Onramp

The simplest integration redirects users to Stripe's hosted checkout.

### Create Hosted Session

```typescript
const session = await stripe.crypto.onrampSessions.create({
  wallet_addresses: {
    ethereum: '0xAbC123...def456',
  },
  destination_currency: 'eth',
  destination_network: 'ethereum',

  // Redirect URLs for hosted flow
  return_url: 'https://yourapp.com/onramp/complete',
  cancel_url: 'https://yourapp.com/onramp/cancel',
});

// Redirect user to the hosted URL
res.redirect(session.redirect_url);
```

---

## Session Management

### Session Statuses

| Status | Description |
|--------|-------------|
| `initialized` | Session created, awaiting user interaction |
| `requires_input` | User needs to provide additional information (KYC, payment) |
| `fulfillment_processing` | Payment confirmed, crypto purchase in progress |
| `fulfillment_complete` | Crypto delivered to wallet |
| `rejected` | Session rejected (compliance, fraud, etc.) |
| `expired` | Session expired without completion |

### Session Lifecycle

```
initialized → requires_input → fulfillment_processing → fulfillment_complete
     │              │                     │
     └──────────────┼─────────────────────┼──────────▶ expired
                    │                     │
                    └─────────────────────┴──────────▶ rejected
```

### Retrieve a Session

```typescript
const session = await stripe.crypto.onrampSessions.retrieve('cos_xxx');

console.log({
  status: session.status,
  sourceAmount: session.source_amount,
  sourceCurrency: session.source_currency,
  destinationAmount: session.destination_amount,
  destinationCurrency: session.destination_currency,
  destinationNetwork: session.destination_network,
  walletAddress: session.wallet_address,
  transactionDetails: session.transaction_details,
});
```

### List Sessions

```typescript
const sessions = await stripe.crypto.onrampSessions.list({
  limit: 25,
  status: 'fulfillment_complete',
});
```

---

## Supported Cryptocurrencies

### Coins

| Currency | Code | Networks |
|----------|------|----------|
| Bitcoin | `btc` | `bitcoin` |
| Ethereum | `eth` | `ethereum` |
| Solana | `sol` | `solana` |
| Avalanche | `avax` | `avalanche_c_chain` |
| Polygon | `matic` / `pol` | `polygon` |
| Stellar Lumens | `xlm` | `stellar` |

### Stablecoins

| Currency | Code | Networks |
|----------|------|----------|
| USDC | `usdc` | `ethereum`, `solana`, `polygon`, `avalanche_c_chain`, `base`, `stellar` |

### Geographic Restrictions

- **New York**: Some assets may not be available
- **EU**: Subset of assets available
- Use `destination_currencies` and `destination_networks` parameters to filter based on user location

---

## Payment Methods

| Method | Availability | Timing |
|--------|-------------|--------|
| Credit card | US, EU | Instant purchase |
| Debit card | US, EU | Instant purchase |
| Apple Pay | US, EU | Instant purchase |
| ACH bank transfer | US only | 1-3 business days |

### Link Integration

Returning users can use **Link** (Stripe's consumer account) for faster checkout. Pre-fill `customer_email` to enable automatic Link detection:

```typescript
const session = await stripe.crypto.onrampSessions.create({
  customer_email: 'user@example.com', // enables Link
  wallet_addresses: { ethereum: '0x...' },
});
```

---

## Webhooks

Every session status change generates a webhook event.

### Events

| Event | Description |
|-------|-------------|
| `crypto.onramp_session.updated` | Session status changed |
| `crypto.onramp_session.completed` | Crypto successfully delivered |

### Webhook Handler

```typescript
app.post('/webhooks/crypto', express.raw({ type: 'application/json' }), async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.CRYPTO_WEBHOOK_SECRET!
  );

  if (event.type === 'crypto.onramp_session.updated') {
    const session = event.data.object;

    switch (session.status) {
      case 'fulfillment_processing':
        // Payment confirmed, crypto being purchased
        console.log('Purchase in progress...');
        break;

      case 'fulfillment_complete':
        // Crypto delivered to wallet
        console.log('Crypto delivered:', {
          amount: session.destination_amount,
          currency: session.destination_currency,
          network: session.destination_network,
          wallet: session.wallet_address,
        });

        // Update your app state
        await markOnrampComplete(session.id, session.destination_amount);
        break;

      case 'rejected':
        console.log('Onramp rejected');
        break;

      case 'expired':
        console.log('Session expired');
        break;
    }
  }

  res.json({ received: true });
});
```

---

## Frontend Integration (React)

### React Component

```tsx
import { useCallback, useEffect, useRef, useState } from 'react';

interface CryptoOnrampProps {
  walletAddress: string;
  network: string;
  destinationCurrency?: string;
  amount?: string;
}

declare global {
  interface Window {
    StripeOnramp: any;
  }
}

export function CryptoOnramp({
  walletAddress,
  network,
  destinationCurrency,
  amount,
}: CryptoOnrampProps) {
  const containerRef = useRef<HTMLDivElement>(null);
  const [status, setStatus] = useState<string>('loading');
  const [error, setError] = useState<string | null>(null);

  const initOnramp = useCallback(async () => {
    try {
      // Create session on backend
      const response = await fetch('/api/create-onramp-session', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          walletAddress,
          destinationNetwork: network,
          destinationCurrency,
          sourceAmount: amount,
        }),
      });

      const { clientSecret } = await response.json();

      // Initialize Stripe Onramp
      const stripeOnramp = window.StripeOnramp(
        process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!
      );

      const session = stripeOnramp.createSession({
        clientSecret,
        appearance: { theme: 'dark' },
      });

      // Listen for events
      session.addEventListener('onramp_session_updated', (e: any) => {
        setStatus(e.payload.session.status);
      });

      session.addEventListener('onramp_ui_loaded', () => {
        setStatus('ready');
      });

      // Mount widget
      if (containerRef.current) {
        session.mount(containerRef.current);
      }
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to load onramp');
    }
  }, [walletAddress, network, destinationCurrency, amount]);

  useEffect(() => {
    // Load Stripe crypto onramp script
    const script = document.createElement('script');
    script.src = 'https://crypto-js.stripe.com/crypto-onramp-outer.js';
    script.onload = initOnramp;
    document.head.appendChild(script);

    return () => {
      document.head.removeChild(script);
    };
  }, [initOnramp]);

  if (error) return <div className="error">{error}</div>;

  return (
    <div>
      {status === 'loading' && <div>Loading crypto onramp...</div>}
      {status === 'fulfillment_complete' && (
        <div className="success">Purchase complete! Check your wallet.</div>
      )}
      <div ref={containerRef} id="onramp-container" style={{ minHeight: 500 }} />
    </div>
  );
}
```

### Usage

```tsx
<CryptoOnramp
  walletAddress="0xAbC123...def456"
  network="ethereum"
  destinationCurrency="eth"
  amount="100"
/>
```

---

## Testing

### Sandbox Environment

Development and testing use Stripe's sandbox environment:

```typescript
// Use test keys
const stripe = new Stripe('sk_test_xxx');
```

### Test Flow

1. Create a session with test keys
2. Mount the widget (it will show sandbox mode indicators)
3. Use test payment methods provided by Stripe
4. Session will progress through statuses normally

### Simulating Completion

In sandbox mode, the onramp widget provides test controls to advance the session through its lifecycle without real crypto transactions.

---

## Common Pitfalls

1. **Geographic restrictions.** The crypto onramp is only available in the US and EU. Users outside these regions will see an error. Check user location before showing the onramp widget.

2. **New York restrictions.** Some cryptocurrencies are not available to users in New York state due to BitLicense regulations. Use `destination_currencies` to filter appropriately.

3. **Wallet address validation.** Always validate wallet addresses before creating a session. An invalid wallet address will cause the session to fail during fulfillment. Different networks have different address formats (e.g., Ethereum: `0x...`, Bitcoin: `bc1...`, Solana: base58).

4. **Session expiration.** Onramp sessions expire if the user does not complete the purchase within the allowed window. Handle the `expired` status gracefully in your UI.

5. **KYC is per-user, not per-session.** First-time users must complete KYC verification (ID upload, selfie). Returning users authenticated via Link skip this step. The KYC flow happens within the widget.

6. **ACH transfers are not instant.** While card payments complete immediately, ACH bank transfers take 1-3 business days. The session will remain in `fulfillment_processing` during this time.

7. **Amount rounding.** Crypto amounts may be slightly different from the requested amount due to exchange rate fluctuations. The final `destination_amount` on the completed session is the actual amount delivered.

8. **Script loading order.** The Stripe crypto onramp script (`crypto-onramp-outer.js`) must be loaded before calling `StripeOnramp()`. In React, load it dynamically or via a script tag in your HTML head.

9. **Appearance customization is limited.** The embedded widget supports `theme: 'light' | 'dark'` but does not offer full CSS customization. The widget renders in an iframe with its own styles.

10. **Onramp is separate from Treasury.** The crypto onramp is not directly tied to Treasury financial accounts. Funds come from the user's payment method (card, bank) and crypto goes directly to the specified wallet address. There is no Treasury balance involvement in the onramp flow.
