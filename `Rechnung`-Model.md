A `Rechnung` Model represents an invoice and has following structure:

- \# Rechungs-UID: string
- \# Rechnungsnummer: string
- \# Rechnungsempfänger: string
- \# Betrag Netto: number
- \# Datum: Date

Other Properties might be available on the received Data but are not processed by bug-free-spork.

`Rechnungs-UID` is used as Identity for the `Rechnung`Type

## Sorting

Usually invoices are ordered by a very specific key, this can be either the _Creation Date_, the _Invoicing Date_ or an _invoice number_. _Invoice numbers_ are special because they are part of a continuous number range.

Because the [Client Requirement](https://github.com/Jan-Ka/bug-free-spork/issues/2) does not propose a sorting key (or advice for how `Rechnung` objects are compared) we trust the only intrinsic metric we have access to: array position.

As such, the order in which the objects are processed by the service, dictates the order in which they are presented. 