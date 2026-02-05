---
title: Check Geographic Eligibility Before Showing Onramp Widget
impact: MEDIUM
impactDescription: Users outside supported regions see errors in the widget, creating a poor experience
tags: crypto, onramp, geographic-restrictions
---

## Check Geographic Eligibility Before Showing Onramp Widget

The crypto onramp is only available in the US and EU. Some assets are restricted in New York state due to BitLicense regulations. Check user location before rendering the widget and filter available currencies based on region.

**Incorrect (show widget without checking region):**
```typescript
function CryptoPage() {
  // Renders for all users, even those outside US/EU
  return <CryptoOnramp walletAddress={address} network="ethereum" />;
}
```

**Correct (check eligibility first):**
```typescript
function CryptoPage() {
  const { region, state } = useUserLocation();

  if (!['US', 'EU'].some(r => region.startsWith(r))) {
    return <p>Crypto purchases are not available in your region.</p>;
  }

  // Filter currencies for New York users
  const availableCurrencies = state === 'NY'
    ? ['btc', 'eth', 'usdc'] // BitLicense-approved subset
    : undefined;              // All currencies available

  return (
    <CryptoOnramp
      walletAddress={address}
      network="ethereum"
      availableCurrencies={availableCurrencies}
    />
  );
}
```

Reference: [Crypto onramp availability](https://docs.stripe.com/crypto/onramp#supported-regions)
