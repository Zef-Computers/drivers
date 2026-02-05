---
title: Validate Wallet Addresses Before Creating Onramp Sessions
impact: HIGH
impactDescription: Invalid wallet addresses cause session failures during fulfillment, after the user has already paid
tags: crypto, onramp, wallet, validation
---

## Validate Wallet Addresses Before Creating Onramp Sessions

Always validate wallet addresses before creating an onramp session. An invalid address causes the session to fail during fulfillment -- after the user has already completed payment and KYC. Different networks have different address formats.

**Incorrect (pass address without validation):**
```typescript
app.post('/api/create-onramp-session', async (req, res) => {
  const { walletAddress, network } = req.body;

  // No validation -- invalid address will fail during fulfillment
  const session = await stripe.crypto.onrampSessions.create({
    wallet_addresses: { [network]: walletAddress },
    destination_network: network,
  });

  res.json({ clientSecret: session.client_secret });
});
```

**Correct (validate address format per network):**
```typescript
function isValidWalletAddress(address: string, network: string): boolean {
  switch (network) {
    case 'ethereum':
    case 'polygon':
    case 'avalanche_c_chain':
    case 'base':
      return /^0x[a-fA-F0-9]{40}$/.test(address);
    case 'bitcoin':
      return /^(bc1|[13])[a-zA-HJ-NP-Z0-9]{25,87}$/.test(address);
    case 'solana':
      return /^[1-9A-HJ-NP-Za-km-z]{32,44}$/.test(address);
    default:
      return false;
  }
}

app.post('/api/create-onramp-session', async (req, res) => {
  const { walletAddress, network } = req.body;

  if (!isValidWalletAddress(walletAddress, network)) {
    return res.status(400).json({ error: 'Invalid wallet address for network' });
  }

  const session = await stripe.crypto.onrampSessions.create({
    wallet_addresses: { [network]: walletAddress },
    destination_network: network,
  });

  res.json({ clientSecret: session.client_secret });
});
```

Reference: [Crypto onramp sessions](https://docs.stripe.com/crypto/onramp)
