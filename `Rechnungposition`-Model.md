A `Rechnungposition` Model represents an invoice line item and has following structure:

- \# Rechnungs-UID: string
- \# Produkt Name: string
- \# Produkt Betrag Netto: number

`Rechnungs-UID` is used to establish a 1:n relation between `Rechnung` and a Collection of `Rechnungposition`. A `Rechnungposition` can only be related to a single `Rechnung`