![bug-free-spork model overview](https://github.com/Jan-Ka/bug-free-spork/blob/wiki/wiki/images/bug-free-spork_entities.png)

A `Rechnung` Model represents an invoice:
Its properties are:

- \# Rechungs-UID: string
- \# Rechnungsnummer: string
- \# Rechnungsempfänger: string
- \# Betrag Netto: number
- \# Datum: Date

## Notes

Other Properties might be available on the received Data but are not processed by bug-free-spork.

`Rechnungs-UID` is used as Identity for the `Rechnung`Type

## Sorting

Usually invoices are ordered by a very specific key, this can be either the _Creation Date_ (missing from this model), the _Invoicing Date_ (`Datum`) or an _invoice number_ (`Rechnungsnummer`). _Invoice numbers_ are special because they are part of a continuous number range.

Because the [Client Requirement](https://github.com/Jan-Ka/bug-free-spork/issues/2) does not propose a sorting key (or advice for how `Rechnung` objects are compared) we trust the only intrinsic metric we have access to: _array position_.

As such, the order in which the objects are delivered by the service, dictates the order in which they are presented.