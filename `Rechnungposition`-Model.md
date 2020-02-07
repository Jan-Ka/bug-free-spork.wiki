A `Rechnungposition` Model represents an invoice line item and has following structure:

- \# Rechnungs-UID: string
- \# Produkt Name: string
- \# Produkt Betrag Netto: number

`Rechnungs-UID` is used to establish a 1:n relation between `Rechnung` and a Collection of `Rechnungposition`. A `Rechnungposition` can only be related to a single `Rechnung`

This model as described by the [Client Requirements](https://github.com/Jan-Ka/bug-free-spork/issues/2) does not contain a product count. There are some explanations why this might be the case:

* A Collection of `Rechnungposition` contains a `Rechnungposition` for each Unit of Product
  * Unusual but possible if order is indicative of when an item was added
  * A net price is included for each `Rechnungposition` meaning that each Line might represent already aggregated lines and a count is not required
  * Product count might be indicated through `Produkt Name` (example: "Pauschale, 3 Stunden Arbeit")
* A Collection of `Rechnungposition` can ever only contain a single Product of the same type

The implementation does not require to be opinionated about this topic. As such the missing product count is noted but ignored.