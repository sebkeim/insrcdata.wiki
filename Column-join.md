Manage references between tables.


## configuration file

Create table.join in source table with the following field : 

- to = target column of a join, should contain the key referenced by source column
- external= target table for external join, if not defined it will be assumed to be a column in source table, making an inner join.
- allow_null = make the join optional
- reverse = create a method in target table to retrieve all the rows in source that have a reference to the target row.
 
## Rust code
 
If allow_null is set to true, the getter method will return an Option

## C code
 
If allow_null is set to true, the getter method will return true if a join is defined and you will have to provide a pointer as argument  to retrieve the reference to the target row.
 
 
