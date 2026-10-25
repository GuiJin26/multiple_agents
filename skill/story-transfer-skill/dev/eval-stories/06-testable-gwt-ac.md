# Save a Delivery Address

As a signed-in customer, I want to save a delivery address to my account so that I do not have to re-enter it on every order.

## Description

Customers can add, edit, and delete saved delivery addresses from the account settings page. Each address has a label, a recipient name, a street address, a city, a postal code, and a country. The customer can mark one saved address as the default, which is preselected at checkout.

## Business Rules

- The label is required, must be 1–60 characters, and must be a single line. An empty value shows "Label is required"; a value over 60 characters shows "Label must be 60 characters or fewer"; an embedded line break shows "Label must be a single line".
- The recipient name is required and must be 1–80 characters. An empty value shows "Recipient name is required"; a value over 80 characters shows "Recipient name must be 80 characters or fewer".
- The city is required and must be 1–80 characters. An empty value shows "City is required"; a value over 80 characters shows "City must be 80 characters or fewer".
- The street address is required and must be at most 120 characters. An empty value shows "Street address is required"; a value over 120 characters shows "Street address must be 120 characters or fewer".
- The postal code must be 5–10 alphanumeric characters. Any other value shows "Postal code must be 5–10 letters or digits".
- The country must be one of exactly three supported values: United Kingdom, Ireland, or France. Any other value shows "Select a supported country".

## Acceptance Criteria

- Given a signed-in customer with no saved addresses, when they submit a valid address, then the address appears in their saved address list.
- Given a signed-in customer has a saved address, when they edit the postal code to a valid value and save, then the updated postal code is shown in the address list.
- Given a signed-in customer has two saved addresses and marks the second as default, when they open checkout, then the second address is preselected.
- Given a signed-in customer submits an address with an empty street field, when they save, then the form shows "Street address is required" and the address is not saved.
- Given a signed-in customer deletes their only saved address, when the deletion is confirmed, then the address list shows an empty state and checkout has no preselected address.
- Given a signed-in customer tries to view another customer's saved address, when the request is made, then the system returns an authorization error and no address data.
- Given a signed-in customer enters a label of exactly 60 characters and all other fields valid, when they save, then the address is saved and the 60-character label is shown in the address list.
- Given a signed-in customer enters a label of 61 characters, when they save, then the form shows "Label must be 60 characters or fewer" and the address is not saved.
- Given a signed-in customer enters an empty label, when they save, then the form shows "Label is required" and the address is not saved.
- Given a signed-in customer enters a recipient name of exactly 80 characters and all other fields valid, when they save, then the address is saved.
- Given a signed-in customer enters a recipient name of 81 characters, when they save, then the form shows "Recipient name must be 80 characters or fewer" and the address is not saved.
- Given a signed-in customer enters a recipient name that is empty, when they save, then the form shows "Recipient name is required" and the address is not saved.
- Given a signed-in customer enters a city of exactly 80 characters and all other fields valid, when they save, then the address is saved.
- Given a signed-in customer enters a city of 81 characters, when they save, then the form shows "City must be 80 characters or fewer" and the address is not saved.
- Given a signed-in customer enters an empty city, when they save, then the form shows "City is required" and the address is not saved.
- Given a signed-in customer enters a postal code of exactly 5 alphanumeric characters and all other fields valid, when they save, then the address is saved.
- Given a signed-in customer enters a postal code of 11 alphanumeric characters, when they save, then the form shows "Postal code must be 5–10 letters or digits" and the address is not saved.
- Given a signed-in customer enters a postal code containing a character that is not a letter or digit, when they save, then the form shows "Postal code must be 5–10 letters or digits" and the address is not saved.
- Given a signed-in customer selects a country that is one of the three supported values and all other fields valid, when they save, then the address is saved.
- Given a signed-in customer supplies a country that is not United Kingdom, Ireland, or France, when they save, then the form shows "Select a supported country" and the address is not saved.
