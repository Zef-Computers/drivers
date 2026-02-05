---
title: Retrieve Line Items Separately in Webhooks
impact: MEDIUM
impactDescription: The webhook payload does not include line items; assuming they are present causes null reference errors
tags: checkout, webhooks, line-items
---

## Retrieve Line Items Separately in Webhooks

The `checkout.session.completed` webhook payload does NOT include line items. You must call `listLineItems()` separately to get product details for fulfillment.

**Incorrect (assuming line items are in the webhook):**
```typescript
case 'checkout.session.completed': {
  const session = event.data.object;
  // session.line_items is undefined in webhooks!
  for (const item of session.line_items.data) {
    await shipProduct(item.price.product);
  }
  break;
}
```

**Correct (fetch line items separately):**
```typescript
case 'checkout.session.completed': {
  const session = event.data.object;
  const lineItems = await stripe.checkout.sessions.listLineItems(session.id);
  for (const item of lineItems.data) {
    await shipProduct(item);
  }
  break;
}
```

Reference: [Retrieve line items](https://docs.stripe.com/api/checkout/sessions/line_items)
