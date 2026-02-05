# Financial Addresses

Comprehensive reference for Treasury financial addresses: ABA routing numbers, receiving funds via ACH and wire, address lifecycle, and sharing addresses with external parties.

---

## Table of Contents

- [Overview](#overview)
- [Requesting a Financial Address](#requesting-a-financial-address)
- [Address Types](#address-types)
- [Retrieving Financial Addresses](#retrieving-financial-addresses)
- [Receiving Funds via ACH](#receiving-funds-via-ach)
- [Receiving Funds via Wire](#receiving-funds-via-wire)
- [Sharing Addresses with External Parties](#sharing-addresses-with-external-parties)
- [Address Lifecycle](#address-lifecycle)
- [Building a Bank Details UI](#building-a-bank-details-ui)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Financial addresses provide routing and account numbers that external parties can use to send funds to a Treasury financial account. Currently, Stripe supports **ABA** (American Bankers Association) addresses, which include a routing number and account number for receiving ACH and wire transfers.

A financial address is a feature of a financial account. It must be requested and activated before it becomes available.

---

## Requesting a Financial Address

Financial addresses are requested as a feature when creating or updating a financial account.

### At Account Creation

```typescript
const financialAccount = await stripe.treasury.financialAccounts.create(
  {
    supported_currencies: ['usd'],
    features: {
      financial_addresses: {
        aba: { requested: true },
      },
      // Other features as needed
      inbound_transfers: { ach: { requested: true } },
      outbound_payments: { ach: { requested: true } },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### After Account Creation

```typescript
await stripe.treasury.financialAccounts.updateFeatures(
  'fa_xxx',
  {
    financial_addresses: {
      aba: { requested: true },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Wait for Activation

The feature will transition from `pending` to `active` once the connected account completes any required onboarding. Listen for the webhook:

```typescript
app.post('/webhooks/treasury', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.TREASURY_WEBHOOK_SECRET!
  );

  if (event.type === 'treasury.financial_account.features_status_updated') {
    const fa = event.data.object as Stripe.Treasury.FinancialAccount;

    if (fa.features?.financial_addresses?.aba?.status === 'active') {
      // Address is now available - retrieve it
      const fullFa = await stripe.treasury.financialAccounts.retrieve(
        fa.id,
        { expand: ['financial_addresses'] },
        { stripeAccount: 'acct_xxx' }
      );

      // Store or display the address
      const abaAddress = fullFa.financial_addresses?.find(
        (addr) => addr.type === 'aba'
      );

      if (abaAddress) {
        console.log('Routing:', abaAddress.aba?.routing_number);
        console.log('Account:', abaAddress.aba?.account_number);
        console.log('Bank:', abaAddress.aba?.bank_name);
      }
    }
  }

  res.json({ received: true });
});
```

---

## Address Types

### ABA Address

Currently the only supported address type. Provides:

| Field | Description | Example |
|-------|-------------|---------|
| `routing_number` | 9-digit ABA routing number | `110000000` |
| `account_number` | Account number for the financial account | `000012345678` |
| `bank_name` | Name of the partner bank | `Evolve Bank & Trust` |
| `account_holder_name` | Name on the account | `Acme Corp` |

### Address Object Structure

```typescript
interface FinancialAddress {
  type: 'aba';
  supported_networks: ('ach' | 'us_domestic_wire')[];
  aba: {
    routing_number: string;
    account_number: string;
    bank_name: string;
    account_holder_name: string;
  };
}
```

The `supported_networks` array indicates which transfer methods can use this address. Typically includes both `ach` and `us_domestic_wire`.

---

## Retrieving Financial Addresses

```typescript
const fa = await stripe.treasury.financialAccounts.retrieve(
  'fa_xxx',
  { expand: ['financial_addresses'] },
  { stripeAccount: 'acct_xxx' }
);

// Financial addresses is an array (typically one ABA address)
const addresses = fa.financial_addresses;

if (addresses && addresses.length > 0) {
  const aba = addresses[0];
  console.log({
    type: aba.type,
    routingNumber: aba.aba?.routing_number,
    accountNumber: aba.aba?.account_number,
    bankName: aba.aba?.bank_name,
    accountHolderName: aba.aba?.account_holder_name,
    supportedNetworks: aba.supported_networks,
  });
}
```

> **Important:** You must explicitly expand `financial_addresses` in the retrieve call. It is not included by default.

---

## Receiving Funds via ACH

When an external party sends an ACH credit to the financial address, Stripe automatically creates a `ReceivedCredit` object.

### How It Works

1. External party initiates an ACH credit using the routing + account number
2. Stripe receives the ACH credit (typically 1-2 business days)
3. Stripe creates a `ReceivedCredit` with `network: 'ach'`
4. If successful, a `Transaction` is created and balance is updated
5. Webhook `treasury.received_credit.created` fires

### Handling Incoming ACH

```typescript
app.post('/webhooks/treasury', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.TREASURY_WEBHOOK_SECRET!
  );

  if (event.type === 'treasury.received_credit.created') {
    const credit = event.data.object as Stripe.Treasury.ReceivedCredit;

    if (credit.network === 'ach' && credit.status === 'succeeded') {
      // Funds have arrived via ACH
      const details = credit.received_payment_method_details;

      console.log('ACH credit received:', {
        amount: credit.amount,
        fromBank: details.us_bank_account?.bank_name,
        fromLast4: details.us_bank_account?.last4,
        fromRoutingNumber: details.us_bank_account?.routing_number,
      });

      // Update your app's balance display
      await notifyUser(credit.financial_account, credit.amount, 'ach_credit');
    }
  }

  res.json({ received: true });
});
```

---

## Receiving Funds via Wire

Wire transfers work similarly to ACH but settle faster (typically same-day).

### How It Works

1. External party initiates a domestic wire using the routing + account number
2. Stripe receives the wire (typically same day)
3. Stripe creates a `ReceivedCredit` with `network: 'us_domestic_wire'`
4. `Transaction` created and balance updated
5. Webhook fires

### Wire-Specific Considerations

```typescript
if (event.type === 'treasury.received_credit.created') {
  const credit = event.data.object as Stripe.Treasury.ReceivedCredit;

  if (credit.network === 'us_domestic_wire') {
    // Wire credits cannot be reversed via CreditReversal
    // reversal_details.restricted_reason will be 'network_restricted'
    console.log('Wire received - not reversible via API');

    // To return wire funds, create an OutboundPayment manually
    if (shouldReturnFunds(credit)) {
      await stripe.treasury.outboundPayments.create(
        {
          financial_account: credit.financial_account,
          amount: credit.amount,
          currency: 'usd',
          destination_payment_method_data: {
            type: 'us_bank_account',
            us_bank_account: {
              routing_number: credit.received_payment_method_details.us_bank_account!.routing_number!,
              account_number: '...', // You'd need the full account number
              account_holder_type: 'company',
            },
            billing_details: { name: 'Return Wire' },
          },
          destination_payment_method_options: {
            us_bank_account: { network: 'us_domestic_wire' },
          },
        },
        { stripeAccount: 'acct_xxx' }
      );
    }
  }
}
```

---

## Sharing Addresses with External Parties

To receive funds, you need to share the routing and account numbers with external parties (employers for direct deposit, clients for invoice payments, etc.).

### Building a Shareable Address Card

```typescript
interface BankDetails {
  bankName: string;
  accountHolderName: string;
  routingNumber: string;
  accountNumber: string;
  accountType: string;
}

async function getBankDetails(
  financialAccountId: string,
  stripeAccountId: string
): Promise<BankDetails | null> {
  const fa = await stripe.treasury.financialAccounts.retrieve(
    financialAccountId,
    { expand: ['financial_addresses'] },
    { stripeAccount: stripeAccountId }
  );

  const address = fa.financial_addresses?.find((a) => a.type === 'aba');
  if (!address?.aba) return null;

  return {
    bankName: address.aba.bank_name,
    accountHolderName: address.aba.account_holder_name,
    routingNumber: address.aba.routing_number,
    accountNumber: address.aba.account_number,
    accountType: 'Checking', // Treasury accounts are checking accounts
  };
}
```

### Security Considerations for Sharing

```typescript
// Mask account number for display (show only last 4)
function maskAccountNumber(accountNumber: string): string {
  return '••••' + accountNumber.slice(-4);
}

// Full account number should only be shown on explicit user action
// with copy-to-clipboard functionality
function getFullAccountNumber(
  financialAccountId: string,
  stripeAccountId: string
): Promise<string> {
  // Log access for audit trail
  console.log(`Account number accessed for FA ${financialAccountId}`);

  // Return the full number (for copy-to-clipboard)
  return getBankDetails(financialAccountId, stripeAccountId)
    .then((details) => details?.accountNumber ?? '');
}
```

### Information to Share

When sharing bank details for receiving funds, provide:

| For ACH | For Wire |
|---------|----------|
| Routing number | Routing number |
| Account number | Account number |
| Account type: Checking | Account holder name |
| Bank name | Bank name |
| | Bank address (partner bank) |

> **Wire transfers** typically require additional information like the bank's physical address. The partner bank address is available through Stripe support or the bank's public records.

---

## Address Lifecycle

Financial addresses follow the same activation lifecycle as other financial account features:

```
Feature Requested
       │
       ▼
   ┌────────┐
   │ pending │  (connected account completing onboarding)
   └────────┘
       │
       ▼
   ┌────────┐
   │ active  │  (address available, can receive funds)
   └────────┘
       │
       ▼ (if account verification lapses)
   ┌────────────┐
   │ restricted  │  (address exists but may not receive funds)
   └────────────┘
```

### States

| State | Address Available? | Can Receive Funds? |
|-------|-------------------|-------------------|
| `pending` | No | No |
| `active` | Yes | Yes |
| `restricted` | Yes (numbers persist) | Depends on restriction reason |

### When Address Becomes Restricted

If the connected account's verification status changes (e.g., requirements become past due), the financial address feature may become restricted. The routing and account numbers themselves do not change, but incoming transfers may be rejected.

### Monitoring Address Status

```typescript
// Check feature status
const fa = await stripe.treasury.financialAccounts.retrieve(
  'fa_xxx',
  { expand: ['features'] },
  { stripeAccount: 'acct_xxx' }
);

const addressStatus = fa.features?.financial_addresses?.aba?.status;

switch (addressStatus) {
  case 'active':
    // Address is operational
    break;
  case 'pending':
    // Still being provisioned
    break;
  case 'restricted':
    // Check status_details for resolution
    const details = fa.features?.financial_addresses?.aba?.status_details;
    console.log('Address restricted:', details);
    break;
}
```

---

## Building a Bank Details UI

### React Component Example

```tsx
interface BankDetailsCardProps {
  financialAccountId: string;
  stripeAccountId: string;
}

function BankDetailsCard({ financialAccountId, stripeAccountId }: BankDetailsCardProps) {
  const [details, setDetails] = useState<BankDetails | null>(null);
  const [showFull, setShowFull] = useState(false);
  const [copied, setCopied] = useState<string | null>(null);

  useEffect(() => {
    fetchBankDetails(financialAccountId, stripeAccountId).then(setDetails);
  }, [financialAccountId, stripeAccountId]);

  const copyToClipboard = async (value: string, label: string) => {
    await navigator.clipboard.writeText(value);
    setCopied(label);
    setTimeout(() => setCopied(null), 2000);
  };

  if (!details) return <div>Loading bank details...</div>;

  return (
    <div className="bank-details-card">
      <h3>Bank Account Details</h3>
      <p className="bank-name">{details.bankName}</p>

      <div className="detail-row">
        <label>Account Holder</label>
        <span>{details.accountHolderName}</span>
      </div>

      <div className="detail-row">
        <label>Routing Number</label>
        <span>{details.routingNumber}</span>
        <button onClick={() => copyToClipboard(details.routingNumber, 'routing')}>
          {copied === 'routing' ? 'Copied!' : 'Copy'}
        </button>
      </div>

      <div className="detail-row">
        <label>Account Number</label>
        <span>
          {showFull ? details.accountNumber : maskAccountNumber(details.accountNumber)}
        </span>
        <button onClick={() => setShowFull(!showFull)}>
          {showFull ? 'Hide' : 'Show'}
        </button>
        <button onClick={() => copyToClipboard(details.accountNumber, 'account')}>
          {copied === 'account' ? 'Copied!' : 'Copy'}
        </button>
      </div>

      <div className="detail-row">
        <label>Account Type</label>
        <span>Checking</span>
      </div>
    </div>
  );
}
```

---

## Common Pitfalls

1. **Financial addresses require explicit expand.** Calling `financialAccounts.retrieve()` without `expand: ['financial_addresses']` returns `null` for the addresses array. This is the most common mistake.

2. **Addresses are not instantly available.** After requesting the `financial_addresses.aba` feature, the address is not available until the feature status becomes `active`. This depends on the connected account completing KYC/onboarding.

3. **The routing number is a bank partner number.** It belongs to Stripe's partner bank (e.g., Evolve Bank & Trust), not to your platform. Users may be confused if they look up the routing number and see an unfamiliar bank name.

4. **Wire reversals are not supported via CreditReversal.** If funds arrive via wire, you cannot use the CreditReversal API to return them. You must create an OutboundPayment or OutboundTransfer manually.

5. **Account numbers are sensitive.** Treat financial address account numbers with the same security as any bank account number. Do not log them, expose them in URLs, or store them in insecure locations. Display masked versions by default.

6. **Address does not change.** Once a financial address is provisioned, the routing and account numbers remain the same for the lifetime of the financial account, even if the feature is temporarily restricted and re-activated.

7. **Only one ABA address per financial account.** You cannot request multiple ABA addresses for a single financial account.

8. **Incoming funds arrive as ReceivedCredits.** When someone sends money to the financial address, it appears as a `ReceivedCredit` object, not an `InboundTransfer`. InboundTransfers are pull-based (you initiate them); ReceivedCredits are push-based (external party initiates them).

9. **ACH credits can be reversed but wire credits cannot.** ACH ReceivedCredits can be returned using `CreditReversal` within the deadline. Wire ReceivedCredits have `network_restricted` and must be returned manually.

10. **Bank name disclosure requirement.** When displaying bank details, you must include the partner bank name. Compliance requires that users know which bank holds their funds. Do not hide or replace the bank name with your platform name.
