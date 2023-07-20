There is currently no builtin support for optional values
 
The [optionals exemple](https://github.com/sebkeim/insrcdata/tree/main/examples/optionals) 
show available strategies to handle optional values in your code.


## optional join 
Optional join strategy use [optional join](./Column-join) tables to store the values.

This the most robust approach but has some drawbacks :
- data size may become larger, in the absence of duplicate values
- range indexing become unreasonably complicated

## ad-hoc strategy

Ad-hoc strategy use placeholder to represent 'no value'
 
We must be certain that theses placeholder values will never be needed for real data

