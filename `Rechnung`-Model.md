A `Rechnung` Model represents an invoice and has following structure:

- \# Rechungs-UID: string
- \# Rechnungsnummer: string
- \# Rechnungsempfänger: string
- \# Betrag Netto: number
- \# Datum: Date

Other Properties might be available on the received Data but are not processed by bug-free-spork.

`Rechnungs-UID` is used as Identity for the `Rechnung`Type