Some implementations in bug-free-spork break Guidelines set up by the [Material Design](https://material.io/design/) definition.

## `RechnungspositionDetailDialog`

Material Design does not provide information about retrieving Details from a Table, the next best thing is the Definition for Lists: https://material.io/components/lists/lists.html#behavior

Instead of opening a Dialog, a Card should open and expand to Fullscreen. Angular Material does not provide support for this Transition and implementing it would be too time-consuming for this project's scope.

A Dialog in Material Design is used to:

> [...] inform users about a task and can contain critical information, require decisions, or involve multiple tasks.

— from [Material Design : Dialogs](https://material.io/components/dialogs/)

but bug-free-spork implements it as a generic Drill-Down User Interface.
