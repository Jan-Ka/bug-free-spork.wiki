_bug-free-spork_ will use 2 models defined through customer requirements

```
,-----------------------------------------.
|Rechnung                                 |
|-----------------------------------------|
|#Rechnungs-UID: string                   |
|#Rechnungspositionen: []Rechnungsposition|
|#Rechnungsnummer: string                 |
|#Rechnungsempfänger: string              |
|#Betrag Netto: number                    |
|#Datum: Date                             |
|-----------------------------------------|
`-----------------------------------------'
```

```
,-----------------------------.
|Rechnungsposition            |
|-----------------------------|
|#Produkt Name: string        |
|#Produkt Betrag Netto: number|
|#Lieferstatus: string        |
|-----------------------------|
`-----------------------------'
```