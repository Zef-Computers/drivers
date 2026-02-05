# Rule Sections

Rules are organized into the following categories by filename prefix.

## account- : Account Type Selection and Creation

Rules for choosing and creating connected accounts. Account type is permanent and determines charge flow options, liability model, and onboarding experience.

## charge- : Charge Flow and Routing

Rules for choosing and implementing charge flows (direct, destination, SCT). Covers fund routing, statement descriptors, on_behalf_of, and refund handling.

## onboard- : Onboarding Implementation

Rules for implementing connected account onboarding using Account Links, embedded components, or API. Covers refresh URLs, return URLs, and verification status.

## fee- : Platform Fee Collection

Rules for collecting platform revenue via application fees, transfer amounts, and implicit SCT fees. Covers fee calculation, refunds, and pricing models.

## payout- : Payout Configuration and Monitoring

Rules for configuring payout schedules, handling instant payouts, managing external accounts, and recovering from payout failures.

## webhook- : Webhook Integration

Rules for monitoring Connect events including account updates, payout status, fee collection, and deauthorization.
