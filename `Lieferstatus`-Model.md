A `Lieferstatus` Model represents the availability of a product and has following structure:

- \# Produkt Name: string
- \# Lieferstatus: string

`Produkt Name` is used to establish a n:n relation between a Collection of `Rechnungposition` and a Collection of `Lieferstatus`. A `Lieferstatus\Produkt Name` can be mapped to zero or more `Rechnungposition\Produkt Name`.

It can be assumed that a Collection of `Lieferstatus` will only contain distinct entries identified by `Produkt Name` as `Lieferstatus` is equal for all `Rechnungposition`.