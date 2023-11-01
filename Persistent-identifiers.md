A [persistent identifier](https://en.wikipedia.org/wiki/Persistent_identifier) is a long-lasting reference (that persists after the end of the software) to a row.

Use persistent identifier when you need to store reference to a particular record in disk or to communicate this reference to another program.

## Identifier as a field  

The first option is to use a specific column of the table to store the identifier

This allows the use of identifiers that are non-numeric and/or managed by a third party database.
  
In [.toml configuration file](https://github.com/sebkeim/insrcdata/blob/main/template.toml), set the `range` flag of the column of the identifier to true will generate [range searching](./Range-searching) methods to retrieve the record from the identifier.

  

## Identifier as index  

The second option is to use the index of the row index associated to each [label](https://github.com/sebkeim/insrcdata/wiki/Column-label) enum as a persistent identifier.

This is more efficient when you need hight performances in speed and space, but also more fragile since you must be certain that the rows will never be reordered or removed.

In [.toml configuration file](https://github.com/sebkeim/insrcdata/blob/main/template.toml), set the `sorted` flag of the table to true to ensure that insrcadata will never rearrange row order.

In this configuration file, set also the  `array` flag of the table to true: this will provide the static method `array()` to get the record from an identifier and the `as_index()` method  to get the identifier from a record . 

  

  
