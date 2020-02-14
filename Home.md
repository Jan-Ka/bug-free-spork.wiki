Welcome to the bug-free-spork wiki!

## About

bug-free-spork is a demonstration of how to implement a set of requirements, plan and document said implementations and make that information available.

> There are no "experts", there is only us

— Roy Osherove

## Implementation framework

Per the [Client Requirement](https://github.com/Jan-Ka/bug-free-spork/issues/2) all models will be using the domain language (German) and the defined names verbatim. As such each name will be treated as singular. A Collection will be indicated by postfixing a meaningful type.

Example:

```typescript
export const RechnungArray = [];
export const StatusCollection = new Collection<Status>();
```

As the domain language is fully supported by UTF-8 no normalization or encoding will be used. This breaks some best practices in typescript such as preferring dot access for objects.

The UI language is english.

`.editorconfig` and `tslint.json` are provided by the requested framework and as such will be kept unchanged.

## Demo Data
A set of random generated demo data is included with bug-free-spork. Tools to prepare demo data from pregenerated JSON files are provided in https://github.com/Jan-Ka/bug-free-spork/tree/master/scripts .
