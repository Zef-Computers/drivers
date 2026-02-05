---
title: Monitor Dispute Webhooks and Respond Before Deadline
impact: HIGH
impactDescription: Missing the evidence deadline means automatic loss with no recourse - funds are permanently lost
tags: disputes, webhooks, deadline, evidence
---

## Monitor Dispute Webhooks and Respond Before Deadline

Listen for `charge.dispute.created` webhooks and immediately begin evidence collection. Evidence deadlines range from 7 to 21 days depending on the card network. After the deadline, you cannot submit evidence and automatically lose. Build alerting and tracking systems around the `evidence_details.due_by` timestamp.

**Incorrect (no dispute monitoring):**
```typescript
// No webhook handler for disputes
// Disputes discovered days or weeks later in the Dashboard
// Evidence deadline may already be passed
```

**Correct (automated dispute detection and tracking):**
```typescript
async function handleDisputeCreated(event: Stripe.Event) {
  const dispute = event.data.object as Stripe.Dispute;

  const deadline = dispute.evidence_details.due_by
    ? new Date(dispute.evidence_details.due_by * 1000)
    : null;

  const daysRemaining = deadline
    ? Math.ceil((deadline.getTime() - Date.now()) / (1000 * 60 * 60 * 24))
    : 'unknown';

  // Immediately alert your team
  await alertDisputeTeam({
    disputeId: dispute.id,
    chargeId: dispute.charge as string,
    reason: dispute.reason,
    amount: `$${dispute.amount / 100} ${dispute.currency.toUpperCase()}`,
    deadline: deadline?.toISOString() ?? 'unknown',
    daysRemaining,
  });

  // Begin automated evidence collection
  await beginEvidenceCollection(dispute);

  // Schedule a reminder before deadline
  if (deadline) {
    const reminderDate = new Date(deadline.getTime() - 2 * 24 * 60 * 60 * 1000);
    await scheduleReminder(dispute.id, reminderDate);
  }
}
```

Reference: [Dispute deadlines](https://docs.stripe.com/disputes/responding#respond-to-a-dispute)
