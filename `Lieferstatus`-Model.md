![bug-free-spork model overview](https://github.com/Jan-Ka/bug-free-spork/blob/master/wiki/images/bug-free-spork_entities.png)

A `Lieferstatus` Model represents the availability of a product.
Its properties are:

- \# Produkt Name: string
- \# Lieferstatus: string

## Notes

`Produkt Name` is used to establish a n:n relation between a Collection of `Rechnungposition` and a Collection of `Lieferstatus`. A `Lieferstatus\Produkt Name` can be mapped to zero or more `Rechnungposition\Produkt Name`.

It can be assumed that a Collection of `Lieferstatus` will only contain distinct entries identified by `Produkt Name` as `Lieferstatus` is equal for all `Produkt Name` in `Rechnungposition`.

It is not established what `Lieferstatus` might contain. It could be an internal enumeration (unknown, available, unavailable) or status text received from a cargo carrier (unknown, 'waiting for package', 'in transit') or a similar information by the wholesaler (unknown, 'available now', 'available in 30 days', 'out of stock').

There is no additional processing of 'Lieferstatus' planned, thus the content will be displayed verbatim.