![bug-free-spork model overview](https://github.com/Jan-Ka/bug-free-spork/blob/master/wiki/images/bug-free-spork_entities.png)

A `Rechnungposition` Model represents an invoice line item:
Its properties are:

- \# Rechnungs-UID: string
- \# Produkt Name: string
- \# Produkt Betrag Netto: number

## Notes

`Rechnungs-UID` is used to establish a 1:n relation between `Rechnung` and a Collection of `Rechnungposition`. A `Rechnungposition` can only be related to a single `Rechnung`.

This model as described by the [Client Requirement](https://github.com/Jan-Ka/bug-free-spork/issues/2) does not contain a product count. There are some explanations why this might be the case:

* A Collection of `Rechnungposition` contains a `Rechnungposition` for each Unit of Product
  1. Unusual but possible if item order is indicative of when an item was added
  2. A net price is included for each `Rechnungposition` meaning that each Line might represent already aggregated lines and a count is not required.
  3. Product count might be indicated through `Produkt Name` (example: "Pauschale, 3 Stunden Arbeit")
* A Collection of `Rechnungposition` can only ever contain a single Product of the same type

The current implementation does not require to be opinionated about this topic. As such the missing product count is noted but ignored.