# Customer Self-Service Hub

As a customer, I want a self-service hub so that I can manage my orders and account in one place.

The hub should let customers search their order history, export invoices for a selected date range, and subscribe to delivery notifications. Customers can also update their preferred contact channel from the same page.

## Acceptance Criteria

- Given a customer is signed in, when they enter a term in the order search box, then all orders whose product name or order number contains the term are listed.
- Given a customer selects a date range, when they choose Export, then a CSV file of the matching invoices is downloaded.
- Given a customer enables delivery notifications, when the parcel changes status, then a notification is sent on the customer's preferred contact channel.
- Given a customer changes their preferred contact channel, when they save the change, then subsequent notifications use the new channel.
