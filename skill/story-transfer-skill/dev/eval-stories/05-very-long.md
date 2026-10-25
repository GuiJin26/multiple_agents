# Subscription Plan Change with Proration

As a subscriber, I want to change my subscription plan mid-cycle so that I pay only for what I actually use and can move up or down without contacting support.

## Background

The product currently offers three plans: Starter, Growth, and Enterprise. Subscribers are billed monthly in advance on the anniversary of their signup date. Today, changing plans requires a support ticket, and the support team handles refunds and credits manually in the billing console. This has produced inconsistent outcomes: some customers receive a credit note, others receive a partial refund, and a few are charged twice for the same month. Finance has asked for a deterministic, system-calculated proration model before the next pricing launch.

The subscription platform already stores the current plan, the billing anchor date, and the per-seat quantity. It also emits a `subscription.updated` event whenever a plan changes. The billing service owns invoices and is the only system allowed to create credit notes. The customer portal is a separate frontend that calls the subscription API.

## Scope

This story covers self-service plan changes for individual subscribers who pay by card. It does not cover annual contracts, invoiced enterprise accounts, or changes requested by a sales representative. It also does not cover seat quantity changes, which remain a separate story. Tax handling follows the existing invoice rules and is out of scope for this story, although the proration result must be handed to the tax engine in the same way as a normal invoice line.

## Business Rules

1. A subscriber may change to any other plan at any time.
2. Upgrades take effect immediately. The subscriber is charged the prorated difference for the remainder of the current billing period.
3. Downgrades take effect at the start of the next billing period. No refund is issued for the current period.
4. Proration is calculated by day, using a 30-day month and a 365-day year.
5. The daily rate of a plan is the plan price divided by 30.
6. The prorated amount is rounded to two decimal places using half-up rounding.
7. If the calculated difference is zero, no invoice line is created.
8. If the calculated difference is negative, the amount is issued as an account credit rather than a cash refund.
9. Credits are applied to the next invoice automatically.
10. A plan change is not allowed while an invoice is in a failed payment state.
11. A subscriber may change plans at most three times in a rolling 30-day window.
12. The billing anchor date never changes as a result of a plan change.
13. A plan change must not create a duplicate invoice for the same period.
14. All plan changes must be auditable, including who initiated the change and the calculated amount.
15. A subscriber on a trial may upgrade immediately, but the trial end date is unchanged.

## User Experience

The customer portal shows the current plan and a "Change plan" action. Choosing a plan opens a comparison view with the monthly price, the prorated amount due today (for upgrades), and the effective date (for downgrades). The subscriber must explicitly confirm the change. After confirmation, the portal shows a success message with the effective date and, for upgrades, the amount charged. For downgrades, the portal shows the date the new plan starts and a reminder that the current plan remains active until then.

If a change cannot be made, the portal shows a plain-language reason. Examples include an outstanding failed payment, the three-change limit being reached, or the selected plan being the same as the current plan. The message must not expose internal billing codes.

## Notifications

On a successful upgrade, the subscriber receives an email confirming the new plan, the amount charged, and the next billing date. On a successful downgrade, the subscriber receives an email confirming the new plan and its effective date. Failed attempts do not send an email; the portal message is the only feedback.

## Edge Cases Mentioned by the BA

- Subscriber changes plan twice on the same day.
- Subscriber changes plan on the last day of the billing period.
- Subscriber upgrades and then immediately downgrades.
- Subscriber has a credit balance from a previous change.
- Subscriber's card is declined during the upgrade charge.
- Subscriber's plan is retired while a change is pending.
- Subscriber changes plan during a scheduled price increase.
- Subscriber has multiple seats, although seat changes are out of scope.

## Partial Acceptance Criteria

- Given the subscriber is on Starter and chooses Growth, when the subscriber confirms the change, then the plan changes immediately and the prorated difference is charged.
- Given the subscriber is on Growth and chooses Starter, when the subscriber confirms the change, then the plan changes at the start of the next billing period.
- Given the prorated difference is negative, when the change is processed, then the amount is issued as an account credit.
- Given the subscriber has reached the change limit, when the subscriber tries to change plans, then the change is rejected with a plain-language message.
- Given the payment for an upgrade fails, when the failure is returned by the payment provider, then the plan remains unchanged.
- Given the payment provider has charged the card but the subscription API call times out, when the change is processed, then the charge is reconciled once using its idempotency key, exactly one plan change is applied, and the subscriber sees a confirmation with the effective date — no second charge is made.

## Open Questions from the BA

- Should the change limit count successful changes only, or all attempts?
- What exactly is shown when a downgrade is scheduled and the subscriber changes their mind before the effective date?
- Should the subscriber be able to cancel a scheduled downgrade?
- Is there a grace period for a subscriber whose card fails during an upgrade?

## Non-Functional Notes

The plan change must complete within two seconds under normal load, excluding payment provider latency. The audit record must be retained for seven years. The portal must remain usable on mobile browsers. Any billing adjustment must be traceable from the invoice back to the originating plan change.

## Dependencies

- Subscription API: source of truth for plan and billing anchor.
- Billing service: creates invoices and credit notes.
- Payment provider: charges cards and returns decline reasons.
- Notification service: sends transactional email.
- Customer portal: presents the comparison view and confirmation.

## Out of Scope

- Seat quantity changes.
- Annual contracts and invoiced accounts.
- Sales-assisted changes.
- Refunds to the original card for downgrades.
- Changes to tax calculation rules.
- Migrating historical subscriptions.

## Assumptions the BA Has Made

- The billing anchor date is stored in UTC.
- The payment provider supports partial charges without a new mandate.
- The portal already knows the subscriber's current plan.
- Email templates can be extended without a design change.
- Finance accepts account credit instead of a card refund for downgrades.

## Reporting

Finance needs a monthly report of plan changes that lists:

- The subscriber identifier.
- The previous plan and the new plan.
- The effective date of the change.
- The prorated amount and its direction (charge or credit).
- The invoice or credit note that carries the amount.
- The user who initiated the change.

The report must reconcile against invoices for the same period. Any plan change without a matching invoice line or credit note is an exception and must appear on a separate exceptions tab. Support should be able to look up a single subscriber and see the same information for that subscriber only.

## Rollout

The feature is behind a feature flag. It is enabled for internal accounts first, then for a small cohort of volunteers, then for everyone. If the exception count exceeds the agreed threshold during the cohort phase, the flag is turned off and the previous support-assisted process remains available until the issue is resolved.

## Definition of Done

- The plan change flow works end to end in staging.
- Audit records are written for every change.
- The portal shows the correct amount for upgrades and the correct date for downgrades.
- Emails are sent for successful changes only.
- The change limit is enforced.
- Failed payments leave the plan unchanged.
- The feature is documented for support.
