---
title: Always Load Stripe.js from js.stripe.com
impact: HIGH
impactDescription: Self-hosting Stripe.js breaks PCI compliance and prevents automatic security updates
tags: setup, pci, security, stripe-js
---

## Always Load Stripe.js from js.stripe.com

Never bundle or self-host Stripe.js. It must be loaded from Stripe's CDN to maintain PCI SAQ-A compliance and receive automatic security patches.

**Incorrect (bundled or self-hosted):**
```typescript
// Do NOT import from a local copy or bundle
import Stripe from './vendor/stripe.js';
// Do NOT self-host
<script src="/js/stripe.js"></script>
```

**Correct (official sources):**
```typescript
// NPM wrapper (recommended for bundlers)
import { loadStripe } from '@stripe/stripe-js';
const stripePromise = loadStripe('pk_test_xxx');
```
```html
<!-- Or script tag from Stripe CDN -->
<script src="https://js.stripe.com/v3/"></script>
```

Reference: [Include Stripe.js](https://docs.stripe.com/js/including)
