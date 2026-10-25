# Partial Refund on Returned Items

As a customer who returned part of an order, I want the refund for the returned items to be processed automatically so that I receive my money back without contacting support.

## Refund timing

Refunds for returned items are issued within 3 business days of the warehouse confirming receipt of the parcel.

## Acceptance Criteria

- Given a return has been confirmed by the warehouse, when the refund is issued, then the customer receives the refund within 7 business days.
- Given the customer returned only part of the order, when the refund is calculated, then only the returned items and their proportional tax are refunded.

## Notes

Customers are told at checkout that refunds take 3 business days. Support agents should quote the same timeframe when asked.
