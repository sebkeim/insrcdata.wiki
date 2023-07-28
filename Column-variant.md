Each row in source table can link to a record in a specific table.

 
## configuration file

Create table.variant in source table with the following field: 
- optional = make the join optional
- either = the list of target tables

for each record in either field:
- to = target column of a join, should contain the key referenced by source column
- external= target table for external join, if not defined it will be assumed to be a column in source table, making an inner join.
- reverse = create a method in target table to retrieve all the rows in source that have a reference to the target row.
 

## Rust code
The getter method will return an enum value which contains a field holding a reference to the target row.

If optional is set to true, a None enum value will be created.

## C code
 
The getter function will return a tagged union: the `type` field will contain: an enum value matching the target table; and the corresponding field of the union: a pointer to the row in this table.

If optional is set to true, a None enum variant will be created (with the union row pointer set to NULL)
 
 
